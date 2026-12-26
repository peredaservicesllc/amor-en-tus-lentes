# Diseño en papel: Amor en tus lentes

**Sistema de visión en vivo con IA para lentes inteligentes — arquitectura por eventos**

Autor: Pereda Services LLC (Olney, Texas, EE. UU.) · 26 de diciembre de 2026
Licencia: CC BY 4.0 — uso y adaptación libres con atribución. Al publicarse, este diseño es arte previo: no puede ser patentado ni encerrado por nadie.

> **Nota de honestidad:** las cifras de batería, latencia y costos de este documento son **estimaciones de planificación** para comparar estrategias. No son especificaciones de un producto que exista hoy.

---

## 1. Qué es real hoy y qué todavía no

**Real hoy:**
- Lentes con cámara, micrófono y parlantes (Meta Ray-Ban y otros).
- Conversación manos libres con un asistente de IA en los lentes (enlace oficial de Muse a lentes Meta, en beta; Meta AI integrado).
- Acceso de **desarrollador** a la cámara de los Ray-Ban Meta vía el SDK oficial Meta Wearables DAT — probado en la práctica por el proyecto abierto VisionClaw (ver LANDSCAPE.md), que envía fotogramas a ~1 fps a una IA en vivo.

**Todavía no:**
- Un producto de consumo pulido donde «mi propio asistente» vea en vivo de continuo y opine solo.
- Traducción simultánea perfecta en el oído: existe traducción por turnos (frases cortas) en los propios lentes vía Meta AI; la interpretación continua y fiable, no.
- Batería para video continuo todo el día: físicamente, no da.

**La llave que falta no es «que la IA aprenda»**: es que el acceso en vivo se vuelva producto estable, rápido y barato, y que la batería acompañe. Este diseño prepara la arquitectura para ese día y, sobre lentes/plataformas abiertas, permite construir versiones parciales desde ya.

## 2. La arquitectura por eventos (el corazón del diseño)

El error de diseño sería transmitir video continuo. Este sistema trabaja en **tres modos**:

### Modo 1 — Vigía
- Los lentes capturan **fotogramas sueltos y baratos** (baja resolución, intervalos amplios o por cambio de escena).
- El **teléfono** — el cerebro local — filtra: ¿cambió algo relevante? ¿hay texto, un rostro conocido, un producto, un riesgo?
- Casi nada sale del teléfono. Costo de batería: mínimo. **Nada se graba ni se guarda por defecto.**

### Modo 2 — Consulta
- El usuario activa con la voz: *«Amor, mirá esto»*.
- Recién ahí fluyen fotogramas en alta calidad hacia la IA, que responde **por el oído**.
- Al terminar la respuesta, el sistema vuelve solo a Vigía.

### Modo 3 — En vivo
- Sesión **corta y explícita**, activada por el usuario para una tarea concreta (p. ej., traducción en una reunión).
- Luz indicadora encendida y aviso verbal a los presentes.
- Límite de tiempo por sesión; al vencer, vuelve a Vigía.

**Recorrido completo:** lentes → (fotogramas/audio) → teléfono (filtro local) → IA en la nube (solo lo importante) → respuesta de voz → oído del usuario.

## 3. Cada pieza y con qué se construye

| Pieza | Función | Con qué |
|---|---|---|
| Lentes | Captura (cámara/micrófono) y salida (parlantes) | Ray-Ban Meta vía SDK oficial (ruta Meta) o lentes abiertos (ruta abierta) |
| Teléfono | Cerebro local: filtrado de fotogramas, detección de cambios, gestión de energía | App propia (iOS/Android) con modelos locales pequeños |
| El puente | Transporte eficiente: solo fotogramas clave y audio comprimido | WebSocket/WebRTC; JPEG/WebP por fotograma; audio 16 kHz |
| La IA | Visión, lenguaje, memoria de la tarea, acciones (listas, mensajes, búsquedas) | Modelo multimodal en la nube (agnóstico: el diseño no amarra un proveedor) |
| La voz | Entrada/salida natural, manos libres | Voz sintetizada breve y directa; confirmación antes de acciones con consecuencias |
| Memoria de tarea | Recordar el hilo de la actividad actual sin grabar la vida entera | Resúmenes de sesión en el teléfono, con borrado automático |

## 4. La batería, con cuentas

- **Video continuo** (referencia de planificación): transmisión + cámara + radio a plena carga ≈ **1–2 horas** por carga en lentes de consumo actuales. Inviable para un día de trabajo.
- **Este diseño** reparte el gasto: Vigía consume una fracción pequeña (fotogramas esporádicos y filtrado local); Consulta y En vivo gastan más, pero duran **minutos**, no horas.
- **Meta de planificación:** un día de trabajo (8–10 h) con uso realista mezclado: ~90% Vigía, ~9% Consulta, ~1% En vivo.

**Las cinco reglas de ahorro:**
1. Nada de video continuo: fotogramas clave, no película.
2. El teléfono filtra primero; la nube piensa después (sube solo lo que importa).
3. Resolución adaptativa: baja en Vigía, alta solo en Consulta.
4. Radio dormida entre eventos; envíos en ráfagas cortas.
5. Todo modo caro tiene límite de tiempo y vuelve solo a Vigía.

## 5. Traducción en una reunión en inglés (caso de uso central)

Flujo: el usuario activa **En vivo** → los lentes captan la voz del interlocutor → el teléfono segmenta por frases → la IA traduce y la reproduce **en el oído del usuario en su idioma** → el usuario responde en su idioma → el sistema la traduce en voz alta por el teléfono o el usuario la repite con apoyo de la traducción.

- **Meta de latencia:** menos de ~2 segundos por frase (estimación de planificación).
- **Límite honesto:** sirve para conversación cotidiana y negocios ordinarios. Para **abogados, oficiales, corte, medicina o firmas**, la regla es intérprete humano o canal escrito. Ninguna traducción automática sustituye eso.

## 6. Privacidad y reglas

- **Nada se graba por defecto.** Vigía no almacena imágenes; Consulta y En vivo procesan en el momento.
- **Indicador visible** siempre que la cámara esté activa en En vivo, más **aviso verbal** a los presentes.
- **Borrado automático:** los resúmenes de sesión se borran en la ventana que el usuario fije (p. ej., 24 h), salvo lo que él guarde a propósito.
- **El usuario manda:** ningún modo se activa solo; toda escalada la pide o la aprueba el usuario.
- Respetar la ley local sobre grabación de audio/video y los lugares donde grabar está prohibido.

## 7. Las dos rutas y costos estimados

| Ruta | Qué es | Costo estimado | Cuándo |
|---|---|---|---|
| **A — Esperar la puerta de Meta** | Lentes Ray-Ban Meta + enlace oficial del asistente cuando la visión en vivo sea producto | ~$300 (lentes) | Cuando se cumplan las condiciones de la sección 8 |
| **B — Construir sobre abierto** | Lentes con SDK abierto o Ray-Ban Meta vía SDK de desarrollador + app propia según este diseño, montada sobre proyectos abiertos existentes (ver LANDSCAPE.md) | $400–$1.500 en equipo y pruebas | Desde ya, por fases |

**Fases (ruta B):** Fase 0 — prototipo con la cámara del **teléfono** (sin lentes): valida los tres modos a costo mínimo. Fase 1 — Vigía + Consulta en lentes. Fase 2 — En vivo con traducción por turnos. Fase 3 — pulido, memoria de tarea y reglas de privacidad completas.

## 8. La señal de compra (cuándo SÍ vale la pena)

Comprar los lentes cuando se cumplan **las tres**, verificables:
1. El asistente propio puede recibir visión en vivo (fotogramas continuos a demanda) de forma oficial y estable.
2. La batería real, en uso mixto, supera el día de trabajo.
3. El precio total (lentes + servicios) se justifica contra el trabajo que ahorra — con números, no con videos de TikTok.

Mientras tanto, el teléfono ya cubre la mayor parte del valor: conversación manos libres con audífonos, fotos analizadas en el momento y traducción por turnos.

---

*Diseño publicado como contribución abierta por Pereda Services LLC, con la intención de que la tecnología llegue antes a la gente — y de que nadie pueda encerrarla.*
