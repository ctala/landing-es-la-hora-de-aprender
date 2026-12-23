---
term: "Spec Driven Development"
aliases:
  - "SDD"
  - "Desarrollo guiado por especificaciones"
date: "2026-12-23"
updatedAt: "2026-12-23"
description: "Forma de crear software con IA en la que primero se acuerda por escrito qué se va a construir y después el modelo trabaja sobre esa especificación y su lista de tareas."
seoTitle: "Spec Driven Development: qué es y cómo se usa con IA"
seoDescription: "Qué es el Spec Driven Development, en qué se diferencia del modo plan de las herramientas de código y qué cambió al usar OpenSpec en un caso real."
keywords:
  - "spec driven development"
  - "que es spec driven development"
  - "desarrollo guiado por especificaciones"
  - "openspec"
relatedEpisodes: [30]
relatedGuides:
  - "claude-code"
  - "agentes-de-ia"
relatedGlossary:
  - "harness"
  - "agente-de-ia"
---

El **Spec Driven Development** es una forma de crear software con IA en la que primero defines por escrito qué funcionalidad quieres y después el modelo la construye siguiendo esa especificación. El documento, y no la conversación, es lo que guía el trabajo.

## En qué se diferencia de pedirle un plan a la IA

En que la planificación sale de la conversación y pasa a una herramienta dedicada. Cristian contó en el [episodio 30](/episodios/30-premios-ia-2026-mejores-herramientas/) que siempre planificaba antes de desarrollar, pero que con OpenSpec la lista de tareas le queda mucho mejor, y que ya ni siquiera usa el modo plan de Claude. Rodrigo agrega el porqué: con la especificación lista, el modelo parte a trabajar y no tiene que preocuparse de planificar.

## Qué cambia en la práctica

El caso que se discute en el episodio es el de Cristian. Había construido muchos desarrollos propios para que sus agentes funcionaran como él quería, y varios quedaron en el olvido cuando adoptó este método. Hoy tiene un equipo de agentes que crea software con un flujo automatizado en un 80 %, y está seguro de que no lo habría logrado sin OpenSpec o una alternativa del mismo estilo.

## Con qué herramientas se hace

**OpenSpec** es la que usa Cristian, y le ha servido en Codex, MiniMax Code y Claude. También probó **Kiro**, cuya versión del método le pareció muy buena. Le llama la atención que Claude Code y las demás no lo hayan integrado directamente.

## Ver también

Para la herramienta donde se ejecuta la especificación: la guía de [Claude Code](/guias/claude-code/). Para entender por qué el mismo modelo rinde distinto según dónde lo uses: [Harness](/glosario/harness/).
