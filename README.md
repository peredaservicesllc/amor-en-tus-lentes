# Amor en tus Lentes — Live-Vision AI Glasses: An Event-Driven Design

**A design paper (not a product)** for a smart-glasses system in which a personal AI assistant can *see what you see*, comment in real time, and help hands-free — without draining the battery in an hour or recording everything by default.

- **Author:** Pereda Services LLC (Olney, Texas, USA)
- **Status:** Open design paper, published for anyone to build on.
- **License:** [CC BY 4.0](LICENSE) — share and adapt freely, with attribution. Publishing this design also makes it **prior art**: the ideas here cannot later be patented and locked up by anyone.
- **Full design (Spanish, PDF):** [diseno-amor-en-tus-lentes.pdf](diseno-amor-en-tus-lentes.pdf)
- **Full design (Spanish, Markdown):** [DISENO.md](DISENO.md)
- **Existing open-source landscape:** [LANDSCAPE.md](LANDSCAPE.md)

## The problem

Today's AI glasses can hold a *conversation*, but continuous live video to an AI is impractical:

- Streaming full video drains a glasses battery in roughly **1–2 hours** (planning estimate).
- The major platforms do **not** offer a polished consumer feature for "my own AI watches live through my glasses."
- Always-on recording creates serious **privacy and legal** exposure for the wearer and for bystanders.

## The design in one paragraph

Don't stream video. Run **three modes**:

1. **Vigía (Watch)** — the glasses take sparse, cheap keyframes; the **phone** (the local brain) filters what changed. Almost nothing leaves the phone. Battery cost: minimal.
2. **Consulta (Ask)** — the wearer says *"look at this"*; only then do high-quality frames flow to the AI, which answers in the ear.
3. **En vivo (Live)** — a short, explicit, wearer-activated live session (e.g., live translation in a meeting), with the recording light on and a spoken notice.

The phone does the cheap filtering; the cloud AI does the expensive thinking; the wearer controls every escalation. Target: **a full workday per charge**, not one hour.

## What this design adds

- An **event-driven architecture** with explicit power budgets per mode (see DISENO.md).
- A **meeting-translation flow** with an honesty rule: machine translation for everyday conversation; a human interpreter or written channel for legal, medical, or official matters.
- **Privacy by default:** nothing is recorded unless a mode requires it; visible indicator; spoken notice; automatic deletion windows.
- A **buy signal**: three verifiable conditions for when consumer glasses + a personal AI are actually worth buying.

## What already exists

This design does not start from zero. It stands on the open-source projects mapped in [LANDSCAPE.md](LANDSCAPE.md) — most notably **VisionClaw** (2,698★), which already streams ~1 fps frames from Ray-Ban Meta glasses to a live AI using Meta's official Wearables DAT SDK. This paper contributes the architecture, power strategy, privacy rules, and bilingual (EN/ES) use-case design that a builder can combine with those projects.

## Honest limits

Battery, latency, and cost figures in the design are **planning estimates** for comparing strategies — not specifications of an existing product. Platform access can change at the platform owner's discretion.

---

## En español

**Amor en tus Lentes** es un diseño en papel, abierto y gratuito, de un sistema de lentes inteligentes donde un asistente personal de IA puede ver lo que vos ves y ayudarte manos libres — sin fundir la batería ni grabar todo por defecto.

La idea central: **no transmitir video continuo**. El sistema trabaja en tres modos — *Vigía* (fotogramas baratos filtrados en el teléfono), *Consulta* (vista completa solo cuando el usuario la pide) y *En vivo* (sesiones cortas y explícitas, p. ej. traducción en una reunión). El diseño completo está en [DISENO.md](DISENO.md) y en el [PDF](diseno-amor-en-tus-lentes.pdf). El panorama de proyectos abiertos existentes está en [LANDSCAPE.md](LANDSCAPE.md).

Publicado por **Pereda Services LLC** bajo licencia **CC BY 4.0**: cualquiera puede usarlo y construir sobre él, con atribución. Al publicarse, este diseño se convierte en arte previo: nadie podrá patentarlo y encerrarlo.
