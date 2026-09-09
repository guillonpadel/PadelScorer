# VISION_REID.md — Visión por cámaras de cancha + Re-identificación de jugadores

> **Handoff de este chat.** Este documento es la fuente de verdad del workstream de
> *visión*: todo lo que se detecta con las cámaras de la cancha y cómo eso llega al
> marcador. Rama de trabajo: `claude/vision-reid-court-cameras-752m6b`.
>
> Estado: **v0 — diseño.** Todavía no hay código de visión en el repo.

---

## 1. Punto de partida (lo que hoy existe)

La app es un marcador de pádel para Android TV, sin ninguna entrada de video:

| Pieza | Archivo | Rol |
|---|---|---|
| Motor de reglas | `app/src/main/java/com/padel/scorer/PadelMatch.kt` | `MatchState` + `PadelMatchEngine` (puntos, deuce, golden point, tie-break, sets, `undoLastPoint()`) |
| Estado de UI + voz | `app/src/main/java/com/padel/scorer/PadelViewModel.kt` | TTS en es-ES, `SpeechRecognizer` para nombrar parejas, `onKeyEvent()` |
| Entrada física | `MainActivity.dispatchKeyEvent` | Botón selfie AB Shutter 3: `VOLUME_UP` = punto A, `VOLUME_DOWN` = punto B, `CAMERA` = deshacer |
| UI | `PadelUI.kt` | Marcador Compose para TV |

Consecuencias de diseño que ya están dadas:

1. **El motor ya es event-driven.** `engine.addPoint(Team)` es el único camino para sumar
   un punto. La visión no necesita tocar `PadelMatch.kt`: sólo tiene que producir
   `Team` con confianza suficiente.
2. **Ya existe `undoLastPoint()`.** Es la red de seguridad para cualquier falso positivo
   de la cámara.
3. **El setup por voz ya captura los nombres de las parejas.** Es el gancho natural para
   el *enrolamiento* de identidades (§5.2).
4. **`minSdk = 26`, sin dependencias de ML ni CameraX.** Nada de esto está preparado hoy
   para correr inferencia.

---

## 2. Alcance: qué se detecta con las cámaras

Se ordena en capas. Cada capa consume la anterior; se puede cortar el proyecto en
cualquier capa y todavía entregar valor.

### L0 — Captura y calibración
- Streams sincronizados de N cámaras (RTSP, 1080p, 50–60 fps para pelota).
- **Homografía cancha→plano**: las 4 esquinas y las líneas de servicio dan la
  transformación píxel→metros. Es la base de toda métrica (posición, velocidad, "out").
- Calibración una sola vez por cancha, persistida; re-verificación automática por
  detección de líneas si la cámara se mueve.

### L1 — Detección por frame
- **Jugadores**: bbox + pose (17 keypoints). La pose sirve para tipo de golpe y para
  la altura del impacto en el saque.
- **Pelota**: objeto chico (≈6 px a 1080p), rápido, con motion blur. Requiere modelo
  específico tipo TrackNet (entrada de 3 frames consecutivos), no un detector genérico.
- **Estructura**: red, líneas de servicio, paredes de vidrio, rejas.

### L2 — Tracking
- **Multi-object tracking** de jugadores (ByteTrack / OC-SORT) → tracklets.
- **Trayectoria de pelota**: interpolación + modelo balístico para tapar los frames
  donde la pelota se pierde (delante del vidrio, contra el público, tapada por un cuerpo).
- **3D**: con ≥2 cámaras, triangulación. Con 1 cámara, altura estimada por modelo físico
  (peor precisión en "bote adentro/afuera" cerca de la línea).

### L3 — Eventos de bajo nivel
Lo que efectivamente "se detecta":

| Evento | Señal | Dificultad |
|---|---|---|
| **Bote en suelo** | mínimo local de altura + cambio de signo en velocidad vertical | media |
| **Golpe de pala** | cambio brusco de dirección coincidente con proximidad a muñeca | media |
| **Rebote en vidrio** | inversión de velocidad horizontal en el plano de la pared | media |
| **Toque de red** | pérdida de energía + trayectoria muerta sobre la cinta | alta |
| **Saque** | pose + bote previo propio + altura de impacto < cintura | alta |
| **Pelota fuera** | bote con posición fuera del polígono de cancha (homografía) | media |
| **Salida por 4 metros / puerta** | trayectoria que cruza el plano superior de la reja | alta |
| **Inicio/fin de rally** | secuencia de golpes vs. ausencia de movimiento >2 s | baja |

### L4 — Reglas de pádel
Máquina de estados por rally que consume L3 y decide **quién ganó el punto y por qué**:
doble bote, bote fuera, pelota a la red, saque inválido (falta / doble falta), directa a
la pared, jugador tocado por la pelota, ganador limpio.

### L5 — Marcador
`RallyEnded(winner, reason, confidence)` → `PadelViewModel` → `engine.addPoint(team)`.
El TTS que ya existe canta el score sin cambios.

### Fuera de alcance de este workstream
Highlights/clips automáticos, streaming al público, y estadísticas históricas
multi-partido. Se apoyarán en estos eventos pero viven en otro documento.

---

## 3. Arquitectura

Tres opciones evaluadas:

| | A: todo en el Android TV | B: cabezal de visión en el club | C: nube |
|---|---|---|---|
| Tracking de pelota 60 fps | ❌ imposible en un box TV | ✅ | ✅ |
| Latencia | — | ~100–300 ms | 1–3 s |
| Costo por cancha | bajo | medio (mini-PC / Jetson) | alto (ancho de banda) |
| Funciona sin internet | ✅ | ✅ | ❌ |

**Recomendación: B.**

```
[cam 1..N] --RTSP--> [cabezal de visión: mini-PC/Jetson en el club]
                          L0..L4 (Python + ONNX/TensorRT)
                          |
                          | WebSocket o MQTT sobre LAN, JSON
                          v
                     [Android TV: PadelScorer]
                          VisionEventSource -> PadelViewModel -> PadelMatchEngine
```

Reglas de la integración, no negociables:

- **La visión es una fuente de eventos más, no un reemplazo.** El botón selfie y la voz
  siguen funcionando siempre. Si el cabezal se cae, el partido continúa.
- **Degradación explícita.** Sin conexión al cabezal, la UI muestra el estado
  "visión offline" y nada más; no se bloquea el marcador.
- **La app nunca procesa video.** Sólo consume eventos JSON. Esto mantiene el APK liviano
  y evita pedir permisos de cámara en el TV.

---

## 4. Contrato de datos (borrador)

Este es el contrato que hay que congelar primero: permite trabajar los dos lados en
paralelo. Sketch en Kotlin, del lado de la app:

```kotlin
// ─────────────────────────────────────────────
//  Eventos que publica el cabezal de visión
// ─────────────────────────────────────────────

sealed interface VisionEvent {
    val tsMs: Long          // reloj del cabezal, monotónico
    val confidence: Float   // 0f..1f
}

/** Posición de los 4 jugadores en coordenadas de cancha (metros). */
data class PlayersUpdate(
    override val tsMs: Long,
    override val confidence: Float,
    val players: List<PlayerObservation>
) : VisionEvent

data class PlayerObservation(
    val playerId: String,   // identidad estable, resuelta por ReID
    val x: Float,           // 0..20 m (largo)
    val y: Float,           // 0..10 m (ancho)
    val side: CourtSide,    // NEAR / FAR respecto de la cámara principal
    val trackConfidence: Float
)

data class BallBounce(
    override val tsMs: Long,
    override val confidence: Float,
    val x: Float, val y: Float,
    val inBounds: Boolean,
    val surface: Surface     // FLOOR / GLASS / MESH / NET
) : VisionEvent

data class PlayerHit(
    override val tsMs: Long,
    override val confidence: Float,
    val playerId: String,
    val shot: ShotType       // SAQUE, DERECHA, REVES, VOLEA, BANDEJA, REMATE, PARED
) : VisionEvent

data class RallyEnded(
    override val tsMs: Long,
    override val confidence: Float,
    val winner: Team,           // reusa el enum existente de PadelMatch.kt
    val reason: PointReason,
    val lastHitBy: String?,     // playerId
    val rallyShots: Int
) : VisionEvent

enum class PointReason {
    DOBLE_BOTE, FUERA, A_LA_RED, DIRECTA_A_PARED,
    SAQUE_FALTA, DOBLE_FALTA, TOCADO_POR_JUGADOR,
    GANADOR, ERROR_NO_FORZADO, INDETERMINADO
}

enum class Surface { FLOOR, GLASS, MESH, NET }
enum class CourtSide { NEAR, FAR }
```

### 4.1 Política de confianza

Nunca escribir el marcador a ciegas. Tres bandas, configurables:

| Confianza | Comportamiento |
|---|---|
| `≥ 0.90` | suma el punto automáticamente y lo canta por TTS |
| `0.60 – 0.90` | lo **propone** en pantalla ("Punto para {equipo} — confirmá") y espera el botón; timeout de 5 s lo descarta |
| `< 0.60` | sólo se registra en el log, no toca la UI |

Todo punto de origen visión se marca en el historial como tal, para poder auditar
después qué tan seguido hubo que deshacer.

---

## 5. Re-identificación (ReID)

El problema: mantener "este cuerpo es Nacho" a lo largo de todo el partido, a través de
oclusiones, cruces, cambios de lado y cortes de tracking.

### 5.1 Por qué en pádel es más fácil de lo que parece

- Son **exactamente 4** jugadores. Es un problema cerrado, no de vigilancia abierta.
- **La red parte el mundo en dos equipos.** El lado de la cancha da la pertenencia a
  pareja casi gratis. Lo difícil es sólo distinguir a los dos compañeros entre sí.
- Los jugadores **no se van** de la cancha. Un track que aparece de la nada es un error
  de tracking, no una persona nueva.

### 5.2 Enrolamiento

Al inicio, aprovechando el setup por voz que ya existe en `PadelViewModel.startVoiceSetup()`:

1. La app pide (TTS) que la pareja A se pare del lado izquierdo, la B del derecho.
2. El cabezal captura ~2 s por jugador y calcula el embedding de apariencia.
3. Se asocia `playerId ↔ nombre ↔ Team`. Los nombres pueden venir de la misma voz.
4. Si el enrolamiento falla, se cae a identidades anónimas (`A1`, `A2`, `B1`, `B2`):
   el marcador funciona igual, se pierden sólo las estadísticas por jugador.

### 5.3 Asociación track → identidad

Costo combinado, resuelto con Hungarian por frame-batch:

```
cost = α · (1 - cos_sim(embedding_track, embedding_enrolado))
     + β · distancia_en_cancha(última_posición_conocida)
     + γ · penalización_de_equipo(lado_de_la_red)
     + δ · penalización_por_asignación_duplicada
```

- `embedding`: modelo ReID liviano (OSNet-x0.25 o similar) + histograma de color de
  camiseta como respaldo cuando el embedding es débil.
- `γ` es la señal más fuerte y la más barata: dos jugadores del mismo equipo están del
  mismo lado de la red. Un candidato que viole eso se descarta casi siempre.

### 5.4 Cambio de lado

Cada juego impar las parejas cambian de lado. **La app ya sabe cuándo pasa**: es
derivable de `MatchState.gamesA + gamesB + sets`. Este es el único flujo de datos que va
*de la app hacia el cabezal*, y evita el peor modo de falla de ReID (todo el mapeo
lado↔equipo invertido durante un juego entero).

→ Publicar `MatchStateUpdate { gamesA, gamesB, currentSet, servingTeam }` hacia el
cabezal en cada punto.

### 5.5 Métrica de aceptación

- **≤ 1 swap de identidad por set**, medido contra etiquetado manual.
- Un swap entre compañeros del mismo equipo no debe afectar nunca al marcador
  (sólo a las estadísticas individuales). Verificable por construcción.

### 5.6 Privacidad

Los embeddings de ReID son datos biométricos. Por defecto:

- Se calculan y viven **sólo en el cabezal, en memoria, durante el partido**.
- Se descartan al terminar. Persistir un perfil de jugador entre partidos requiere
  consentimiento explícito y es una decisión de producto, no técnica (§8).
- El video crudo no sale de la LAN del club salvo pedido expreso.
- Cartelería visible en la cancha avisando que hay grabación.

---

## 6. Fases

| Fase | Entrega | Valor sin la fase siguiente |
|---|---|---|
| **F0** | Instalación de 1 cancha, grabación de 10 partidos, dataset etiquetado | ninguno (habilitante) |
| **F1** | L0–L2 sólo jugadores + ReID. Sin pelota. | mapas de calor, distancia recorrida, posición media por jugador |
| **F2** | Pelota + botes + fin de rally, en modo **propuesta** (§4.1) | el marcador se opera con un solo botón de confirmación |
| **F3** | L4 completo: reglas, saque, faltas. Modo automático. | marcador sin intervención humana |
| **F4** | Estadísticas por golpe y por jugador | informe post-partido |

F1 es deliberadamente lo primero: el tracking de jugadores es mucho más robusto que el
de pelota y ya justifica la instalación.

---

## 7. Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| La pelota se pierde contra el vidrio y el público | alto — rompe L3/L4 | 2ª cámara con ángulo distinto; interpolación balística; fondo controlado si el club puede |
| "Bote adentro/afuera" cerca de la línea con 1 cámara | alto — decide puntos | exigir 2 cámaras para F3; con 1 cámara nunca pasar de modo propuesta |
| Falso positivo suma un punto mal | alto — pierde confianza el usuario | bandas de confianza (§4.1) + `undoLastPoint()` + log auditable |
| Iluminación de club (mixta, parpadeo, sombras) | medio | dataset con canchas y horarios variados; no depender de color puro para ReID |
| Costo por cancha del cabezal | medio | evaluar un cabezal por 2 canchas si el modelo entra en el presupuesto de GPU |
| Latencia hace que el TTS cante tarde | bajo | presupuesto de 300 ms punta a punta; el rally ya terminó cuando se canta |

---

## 8. Decisiones abiertas

Bloquean el diseño; hay que responderlas antes de escribir código de visión:

1. **¿Cuántas cámaras y dónde?** 1 cenital detrás del fondo vs. 2 en esquinas opuestas
   vs. 4. Define si F3 es viable. *(Recomendación: 2 mínimo.)*
2. **¿Qué hardware de cabezal?** Jetson Orin Nano / mini-PC con GPU / NUC sin GPU.
   Define qué modelos entran en tiempo real.
3. **¿Una cancha o un club entero?** Cambia si el cabezal es por cancha o compartido.
4. **¿Se graba video, o sólo se procesa en vivo?** Afecta almacenamiento, privacidad y
   la posibilidad de highlights.
5. **¿Perfiles de jugador persistentes entre partidos?** Es la diferencia entre ReID de
   sesión (sin datos biométricos guardados) y un producto con cuentas de jugador.
6. **¿El cabezal habla WebSocket o MQTT?** WebSocket es más simple para un solo
   consumidor; MQTT escala mejor a un club con varias pantallas.

---

## 9. Próximo paso concreto

Congelar el contrato de §4 y meterlo en el repo como código muerto pero compilable:

- `app/src/main/java/com/padel/scorer/vision/VisionEvent.kt` — los tipos de §4.
- `app/src/main/java/com/padel/scorer/vision/VisionEventSource.kt` — interfaz con una
  implementación fake que reproduce un partido grabado desde un JSON, para poder
  desarrollar y testear toda la integración **sin ninguna cámara**.
- Enganche en `PadelViewModel` con la política de confianza de §4.1.

Eso permite validar la integración completa contra el motor de reglas actual antes de
gastar un peso en hardware.
