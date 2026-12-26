# Panorama de proyectos abiertos — Lentes inteligentes con IA

Verificado en GitHub el **26 de diciembre de 2026** (búsqueda por API, ordenado por estrellas).

**Regla de trabajo:** buscar primero repositorios de código abierto con más de 1.000 estrellas relacionados con el tema. En este nicho el umbral **sí se alcanzó**: existe un proyecto por encima de 1.000★ exactamente en el tema.

## Proyecto ancla (>1.000★)

| Proyecto | Estrellas | Qué es |
|---|---|---|
| [Intent-Lab/VisionClaw](https://github.com/Intent-Lab/VisionClaw) | **2.698★** | Asistente de IA en tiempo real para lentes Meta Ray-Ban: voz + visión + acciones. Construido sobre el **SDK oficial Meta Wearables DAT** (iOS/Android) + **Gemini Live API** + OpenClaw (opcional). La cámara de los lentes envía fotogramas a **~1 fps** a la IA para contexto visual, con audio bidireccional en tiempo real. Incluye modo teléfono (probar el sistema con la cámara del teléfono, sin lentes). Licencia: no declarada de forma estándar (NOASSERTION) — **revisar antes de reutilizar su código**. |

**Por qué importa para este diseño:** VisionClaw demuestra en la práctica dos piezas de este papel: (1) el acceso de desarrollador a la cámara de los Ray-Ban Meta existe hoy vía el SDK oficial de Meta, y (2) la visión útil no necesita video continuo: **~1 fotograma por segundo** alcanza para contexto — la misma lógica de eventos y fotogramas clave de la arquitectura aquí propuesta. Lo que VisionClaw usa es Gemini como cerebro; este diseño es agnóstico al modelo de IA.

## Mejores del nicho (<1.000★)

| Proyecto | Estrellas | Qué es |
|---|---|---|
| [Turbo1123/turbometa-rayban-ai](https://github.com/Turbo1123/turbometa-rayban-ai) | 559★ | Asistente de IA para Ray-Ban Meta, en chino. |
| [rayl15/OpenVision](https://github.com/rayl15/OpenVision) | 274★ | App iOS de código abierto que conecta los Ray-Ban Meta con IA — 5 backends, incluido procesamiento en el dispositivo. |
| [meta/meta-wearables-webapp](https://github.com/meta/meta-wearables-webapp) | 263★ | Kit oficial de Meta para desarrollar aplicaciones web en Meta Ray-Ban Display. |
| [straff2002/OpenGlasses](https://github.com/straff2002/OpenGlasses) | 160★ | Asistente privado de IA para iPhone, AirPods, Apple Watch y lentes inteligentes (Ray-Ban incluidos). |

## Adyacente relevante

| Proyecto | Estrellas | Qué es |
|---|---|---|
| [existence-master/Sentient](https://github.com/existence-master/Sentient) | 759★ | Asistente personal de IA que corre en la computadora propia, con memoria de largo plazo — útil como referencia para la capa de «memoria de tarea» del diseño. |
| [Always-On-Intelligence/awesome-always-on-personal-intelligence](https://github.com/Always-On-Intelligence/awesome-always-on-personal-intelligence) | 393★ | Lista de lectura académica sobre «inteligencia personal siempre activa»: papers, benchmarks y productos. |

## Conclusión del panorama

- El umbral de 1.000★ **se alcanzó dentro del nicho** (VisionClaw).
- La ruta técnica «lentes → teléfono → IA en vivo» ya tiene una implementación abierta funcional; el aporte de este diseño es la **arquitectura por eventos con presupuestos de energía**, las **reglas de privacidad por defecto** y el **flujo bilingüe de traducción con límites honestos**, pensados para montarse sobre esos proyectos.
