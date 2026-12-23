---
title: 'Gemini vs ChatGPT vs Claude: la comparativa real de 2026'
date: '2026-05-28'
updatedAt: '2026-12-23'
description: Gemini, ChatGPT y Claude no hacen lo mismo. Cuándo elegir cada uno según tu caso real, qué pasó con KPMG y Google, y qué dice el benchmark de 53 modelos del podcast.
seoTitle: 'Gemini vs ChatGPT vs Claude: comparativa real (2026)'
seoDescription: Gemini, ChatGPT y Claude no hacen lo mismo. Cuándo elegir cada uno según tu caso real, qué pasó con KPMG y Google, y qué dice el benchmark de 53 modelos.
focusKeyword: gemini vs chatgpt
keywords:
- gemini vs chatgpt
- gemini vs claude
- claude vs chatgpt
- gemini vs chatgpt vs claude
- que ia es mejor
- benchmark modelos ia
- comparativa modelos ia 2026
- fable 5 anthropic
- fable 5 vs opus
- claude vs chatgpt vs gemini
- chatgpt claude o gemini
- chatgpt vs claude vs gemini
relatedEpisodes:
- 30
- 28
- 24
- 23
- 21
- 19
- 18
- 15
- 8
- 13
relatedGuides:
- claude-code
- openclaw
- agentes-de-ia
- ia-local
faq:
- question: ¿Claude, ChatGPT o Gemini, cuál conviene para el trabajo de todos los días?
  answer: 'Para correos, outreach y filtros básicos, los mejores modelos rinden casi igual: en el benchmark de Cristian Tala los 37 primeros quedaron casi empatados (episodio 28). Deciden el costo, la velocidad y las herramientas de cada producto. En el trabajo difícil hay diferencia: en un ERP con diez años de errores, de siete solo Opus los resolvió todos (episodio 25).'
- question: ¿Qué modelos nuevos de Claude, ChatGPT y Gemini salieron entre septiembre y noviembre de 2026?
  answer: 'Los que cubrió el podcast: Fable 5.1 el 1 de septiembre, Gemini 3.8 Flash el 2 y GPT-6 Astra el 3 (episodio 21). Después llegaron Claude Opus 5.5, GPT-6.1 Sol y Gemini 4 Argon (episodios 24 y 25). Fable 5.2 salió media hora antes de grabar el episodio 28.'
- question: ¿Qué es Fable 5 de Anthropic?
  answer: El primer modelo de la línea Mythos de Anthropic, lanzado en junio de 2026 un escalón por encima de Opus. Mythos 5 es el modelo completo para organizaciones aprobadas; Fable 5 es la variación para el público general. Cuesta aproximadamente el doble que Opus 4.8 por token y está incluido en los planes de suscripción solo hasta el 22 de junio de 2026 — después se usa con créditos aparte. Brilla en tareas agénticas complejas; para el día a día, Opus o Sonnet siguen rindiendo de sobra.
- question: ¿Gemini es mejor que ChatGPT en 2026?
  answer: 'Depende del contexto. Si vives en Google Workspace (Gmail, Drive, Meet), Gemini llega sin costo extra y sin configuración adicional — esa fricción cero lo hace mejor para adopción masiva en empresas con ese stack. Si necesitas agentes de código que trabajen en repositorios complejos, Claude Code sigue siendo el estándar. ChatGPT tiene la base de usuarios más grande pero el 90% son gratuitos y con bajo costo de cambio. No hay un ganador universal: hay un mejor candidato para cada trabajo.'
- question: ¿Por qué KPMG y PwC migraron de Anthropic a Gemini?
  answer: 'Por costo de cambio bajo más ecosistema ya instalado. KPMG y PwC viven en Google Workspace. Cuando Gemini llegó como capa de IA gratuita sobre ese mismo ecosistema, el argumento para pagar por Anthropic se debilitó. No fue porque Claude sea peor: fue porque Gemini no requería nueva configuración, nuevo contrato ni convencer a IT. El costo de cambio era casi cero. Cuando el ecosistema ya está capturado, la distribución gana a la calidad marginal.'
- question: ¿Qué es Gemini Spark?
  answer: 'El agente personalizado 24/7 de Google anunciado en el I/O 2026. Vive en Google Cloud en un espacio asignado solo a ti, tiene acceso a tu contexto de Google (correos, archivos, calendario) y conectores a servicios de terceros con computer use. Partió en los planes Ultra en Estados Unidos y ya está en las cuentas de Gemini Pro de US$20; cada conector se configura a mano (episodio 19). Es la respuesta de Google a Claude Code y ChatGPT Operator: el agente que vive contigo, con tu contexto ya cargado.'
- question: ¿Qué es el benchmark de 53 modelos de Cristian Tala?
  answer: Una calculadora pública en benchmarks.cristiantala.com donde ingresas tu presupuesto mensual, llamadas al mes y caso de uso, y el sistema filtra los modelos que pasan tus criterios. Corre 91 tests — redacción, código, razonamiento, tool use, contexto largo — contra 53 modelos. Cristian lo usó en el episodio 8 cuando Anthropic encareció el acceso a Opus y necesitaba evaluar alternativas con datos propios en vez de confiar en los benchmarks de marketing de cada laboratorio.
- question: ¿Por qué Claude Code es distinto de Claude.ai?
  answer: 'Claude.ai es la interfaz web: chateas, copias la respuesta, no toca tu sistema de archivos. Claude Code es un agente que opera en tu terminal: lee el árbol de archivos de tu proyecto, ejecuta comandos del sistema, modifica archivos reales y encadena tareas de varios pasos sin supervisión continua. Si le dices ''analiza este repositorio y genera tests para todas las funciones que no los tengan'', lo hace solo. Es para trabajo técnico en contexto de proyecto, no para conversación general.'
- question: ¿El prompting que aprendo en ChatGPT sirve para Gemini y Claude?
  answer: En gran medida, sí. Los tres son transformers que responden a contexto. Las habilidades de dar contexto relevante, construir instrucciones claras y estructurar el output esperado se transfieren entre plataformas. Lo que cambia son los detalles de implementación — cómo se manejan los archivos adjuntos, cómo se configuran los agentes, qué conectores están disponibles — pero la mecánica central del prompting es la misma.
---

Google I/O 2026 tuvo más de 100 anuncios en un día. En ese mismo ciclo, KPMG y PwC migraron parte de sus operaciones de Anthropic a Gemini. Y Andrej Karpathy — cofundador de OpenAI, diseñador del sistema de conducción autónoma de Tesla — anunció que se sumaba a Anthropic. Una semana bochornosa para el análisis de tendencias.

Este artículo no pretende decirte cuál modelo es "el mejor". Pretende responderte la pregunta real: **¿cuál te conviene para qué?** Esa es la comparativa que importa.

Todo lo que sigue está basado en lo que se habló en el podcast *Es la Hora de Aprender* — tres founders y practicantes usando estos modelos en producción y en empresas reales — más el benchmark público de 53 modelos que Cristian Tala publica en [benchmarks.cristiantala.com](https://benchmarks.cristiantala.com/).

---

## La pregunta directa: ¿cuál es mejor?

**Para las tareas de todos los días, los mejores modelos rinden casi igual.** En el benchmark de Cristian Tala los 37 primeros quedaron casi empatados: para escribir correos, hacer outreach o aplicar filtros básicos, el resultado es parecido ([episodio 28](/episodios/28-escandalo-jensen-huang-ia-politica/)). Entre Gemini, ChatGPT y Claude deciden tres cosas: cuánto pagas, qué tan rápido responde y qué herramientas trae el producto. Rodrigo Rojo lo dice así: a esta altura el modelo importa menos que el arnés, las herramientas con que lo empaquetas.

La diferencia aparece en el trabajo difícil. Cristian refactorizó un ERP con diez años de errores acumulados y probó varios modelos: de siete errores, solo Opus los resolvió todos ([episodio 25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)). Según Rodrigo, Claude destaca eligiendo la herramienta correcta y orquestando, y GPT-6 Astra usando el computador ([episodio 21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/)).

Si vives en Google Workspace — Gmail, Drive, Meet, Docs — Gemini llega gratis y masificado. No tienes que instalar nada, no tienes que convencer a un departamento de IT. Está ahí.

Si necesitas agentes de código que modifican repositorios completos, crean tests, refactorizan y razonan sobre arquitecturas complejas, Claude Code (de Anthropic) es el estándar actual. Las empresas que más rápido adoptaron programación asistida hoy le piden Claude, no ChatGPT.

Si eres la primera persona de tu equipo en usar IA y necesitas una interfaz sin fricción con la mayor base de usuarios del mundo, ChatGPT sigue siendo la puerta de entrada más amplia — cerca de mil millones de usuarios ya la conocen.

El error más común es buscar "el mejor modelo" en abstracto. La pregunta correcta es: ¿dónde se va a producir el output? ¿Código? ¿Texto largo? ¿Análisis de datos? ¿Agentes que operan solos? Eso define el candidato.

---

## Cómo juega cada laboratorio en 2026

En el episodio 13 de *Es la Hora de Aprender* los tres hosts mapearon la estrategia de cada laboratorio con bastante claridad. Vale la pena entenderlas porque explican por qué cada plataforma tiene las fortalezas que tiene.

### Google y Gemini: el playbook del ecosistema

Google no está jugando a tener el mejor modelo. Está jugando a estar en todas partes. Si tienes Gmail, Android y YouTube, Gemini te llega gratis y masificado — sin que lo hayas pedido. Es el mismo manual con el que Chrome se volvió el navegador número uno: distribución gratuita sobre una base de usuarios ya capturada.

En el I/O 2026 presentaron **Gemini Spark**: un agente personalizado 24/7 que vive en Google Cloud, en un espacio asignado solo a ti, con acceso a tu contexto de Google (correos, archivos, calendario) y conectores a servicios de terceros. Tiene computer use — puede operar dentro de una máquina virtual. Partió limitado a los planes Ultra en Estados Unidos. La dirección es clara: Google quiere que cada persona tenga su propio agente con su propio contexto, sin tener que configurar nada. Esa promesa llegó a medias: Spark ya está en las cuentas de Gemini Pro de US$20 y funciona, pero cada conector hay que configurarlo a mano, según la prueba de Rodrigo ([episodio 19](/episodios/19-primer-empleado-digital-20-dolares-mes/)).

También lanzaron **Gemini 3.5 Flash**, mejorado en tool use y computer use — las dos palancas que faltaban para entrar al mundo agéntico. Y la suite **Antigravity**, que agrupa su IDE, CLI y SDK.

Después llegaron Gemini 3.8 Flash ([episodio 21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/)) y Gemini 4 Argon, que ya está en la aplicación desde las cuentas Pro de unos US$20 ([episodio 25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)).

> "Google no reinventó la rueda. Lo que tiene es un ecosistema rentable que hace ver chico a todo el resto." — Cristian Tala, EP13

La lectura de fondo: cuando el gigante de 3.500 millones de usuarios valida una tendencia, esa tendencia deja de ser apuesta. Google llegó tarde a los agentes, pero su confirmación les da aire a los que ya estaban construyendo en esa dirección.

### OpenAI y ChatGPT: el líder incómodo

ChatGPT inauguró la categoría. Tiene cerca de mil millones de usuarios — un número que ningún competidor tiene cerca. Pero el 90% de esos usuarios son gratuitos y tienen un bajo costo de cambio: si mañana Gemini o Claude ofrece algo mejor en el tier gratuito, muchos se van sin drama.

Eso obliga a OpenAI a defender su posición con cuidado. No puede romper nada. Y al mismo tiempo tiene que innovar. Es el líder incómodo: lo más grande no es necesariamente lo más ágil.

En el podcast el episodio 8 documentó lo que pasó cuando Anthropic cambió sus condiciones de uso con agentes externos: OpenAI y sus modelos GPT-5.x ganaron espacio en los setups de los tres hosts por defecto — no porque sean los mejores en todo, sino porque la API sigue siendo predecible y bien documentada.

En septiembre salió GPT-6 Astra, disponible desde los planes de US$20 ([episodio 21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/)). En el DevDay 2026 llegaron los Dots, el agente persistente dentro de ChatGPT ([episodio 24](/episodios/24-ponle-limites-ia-antes-delegarle/)). Los anuncios van en el plan gratuito y en ChatGPT Go ([episodio 23](/episodios/23-jev-typesafe-probamos-noticias-reales/)).

### Anthropic y Claude: el nicho obsesivo

Anthropic eligió un carril específico y lo está ejecutando bien: empresa, productividad y código. No tiene modelos de imagen, no tiene modelos de video ni música. Creó las skills, los MCP y Claude Code como categoría nueva. Es el más chico en usuarios, pero el que más rápido innova dentro de su foco.

Después sumó piezas fuera del código: 43 flujos en Claude for Small Business ([episodio 23](/episodios/23-jev-typesafe-probamos-noticias-reales/)), la fusión del chat de Claude con Cowork ([episodio 25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)) y Claude dentro de las reuniones ([episodio 29](/episodios/29-alucinaciones-ia-como-evitarlas-nod-n8n/)).

Rodrigo Rojo dicta cursos de ChatGPT, Gemini y Claude en Platzi. El dato que tiró en el episodio 13 es elocuente: hoy le piden mucho más el de Claude. Las empresas que viven en el ecosistema de Microsoft preguntan por Claude. Las que están en Google Workspace preguntan por Gemini. Las personas independientes siguen llegando con ChatGPT — pero cuando necesitan agentes serios, terminan en Claude Code.

El fichaje de Andrej Karpathy para armar un equipo de preentrenamiento dice mucho del rumbo. Cuando el talento apunta en una dirección, suele tener razón.

---

## Qué cambió desde junio: lo que probamos entre agosto y noviembre de 2026

Lo que el podcast cubrió, con su episodio:

| Lanzamiento | Qué se dijo en el podcast | Episodio |
|---|---|---|
| **Fable 5.1** (Anthropic, 1 de septiembre) | Sigue arriba en varios rankings. Está desde los planes de US$100. | [21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/) |
| **Gemini 3.8 Flash** (Google, 2 de septiembre) | Muy rápido y muy barato. Según Rodrigo, compensa con fuerza bruta. | [21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/) |
| **GPT-6 Astra** (OpenAI, 3 de septiembre) | Está desde los planes de US$20. Destaca usando el computador y necesita menos iteraciones por tarea. | [21](/episodios/21-gpt-6-astra-fable-5-1-grok-bot-muse/) |
| **Claude Opus 5.5** (Anthropic) | Número uno en casi todos los rankings. Rodrigo armó el mismo sitio con Opus 5.5 y con Astra, y se quedó con Claude. | [24](/episodios/24-ponle-limites-ia-antes-delegarle/) |
| **GPT-6.1 Sol y los Dots** (OpenAI, DevDay 2026) | Los Dots partieron en los planes de US$200. | [24](/episodios/24-ponle-limites-ia-antes-delegarle/) |
| **Gemini 4 Argon** (Google) | Llegó a la aplicación desde las cuentas Pro de unos US$20. | [25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/) |
| **GLM 5.3** | Primero en el benchmark de Cristian: 100% en pruebas agénticas y en tests en español. | [28](/episodios/28-escandalo-jensen-huang-ia-politica/) |
| **Fable 5.2** (Anthropic) | Salió media hora antes de grabar el episodio. | [28](/episodios/28-escandalo-jensen-huang-ia-politica/) |

Dos ideas se repiten:

- **El más barato puede ser el que mejor te funciona.** En agosto, el modelo que mejor le funcionaba a Cristian en su agente principal era el más barato de todos los que probó: Qwen 3.7 Flash. Con los datos de su benchmark cambió el modelo de las noticias de Ecosistema Startup y pasó de unos US$400 semanales a unos US$50, sin bajar la calidad ([episodio 20](/episodios/20-stripe-openrouter-modelo-mas-barato-gana/)).
- **La velocidad cuenta.** En las pruebas de Cristian, Claude Opus 5.5 entrega unos 80 tokens por segundo en un proyecto de código y Qwen 3.8 en Cerebras llega a 1.200. Rodrigo matiza: llega primero quien sabe aprovechar esa velocidad ([episodio 28](/episodios/28-escandalo-jensen-huang-ia-politica/)).

---

## Diciembre de 2026: Astra 6.3, Opus 5.6 y Gemini Neon

Lo que los tres contaron en el [episodio 30](/episodios/30-premios-ia-2026-mejores-herramientas/), después de un mes de lanzamientos:

- **Claude Opus 5.6** estaba primero en el índice de Artificial Analysis al grabar, con 65 puntos. Lo seguían Claude Fable 5.2 con 62 y GPT-6.3 Astra con 61.
- **GPT-6.3 Astra** entiende video y música de forma nativa, algo que hasta entonces solo tenía Gemini. A Cristian le resolvió cosas que Opus 5.5 no había podido. Rodrigo lo encuentra demasiado extenso en sus respuestas.
- **Gemini** pasó a nombres de elementos químicos: Helium es el liviano, Neon el intermedio y Carbon el más pesado. Rodrigo destaca a Neon para optimizar procesos, y que Gemini puede ver videos de YouTube.

Rodrigo partió el año sin creer en Gemini y hoy lo usa más que ChatGPT para ofimática, para buscar en YouTube y para analizar video y audio. Aun así, cuando tuvieron que salvar una sola IA, la elegida fue Claude.

---

## Fable 5 y Mythos 5: el nuevo techo de Anthropic (junio 2026)

*Foto de junio de 2026. Lo posterior (Fable 5.1, Claude Opus 5.5 y Fable 5.2) está en la sección anterior, «Qué cambió desde junio».*

En junio de 2026 Anthropic estrenó una línea nueva por encima de Opus: **Mythos**, el modelo más grande, y **Fable 5**, la variación disponible para el público general con suscripción. Mythos era el modelo que se había filtrado semanas antes bajo el proyecto Glasswing, donde grandes compañías recibieron acceso anticipado para ciberseguridad. El episodio 15 del podcast se dedicó casi entero a destriparlo.

Los datos duros que importan para decidir:

- **Cuesta el doble que Opus 4.8** por token. Cristian hizo la cuenta en el episodio: replicar por API el uso de una suscripción Max de $200/mes costaría unos $18.500 con Opus 4.8 — y unos $36.000 con Fable. El matiz de Rodrigo: Fable resuelve la misma tarea con menos tokens, así que el costo neto real está más cerca de 1.8x que de 2x.
- **Está en los planes de suscripción solo hasta el 22 de junio**; después se usa con créditos aparte mientras Anthropic calibra qué límites puede dar por plan.
- **Dónde se nota:** tareas agénticas complejas (Claude Code, repositorios grandes). En la prueba de Cristian — Fable 5 contra Opus 4.8 revisando sus más de cien workflows productivos de n8n en busca de bugs y vulnerabilidades — Fable encontró más, demorándose casi lo mismo. El detalle completo está en [su blog post](https://cristiantala.com/probe-fable-5-vs-opus-4-8/).
- **Dónde no se justifica:** en el benchmark aplicado para emprendedores (casos reales en español, costo ponderado), [Opus 4.8 le sigue ganando a Fable 5 en score global](https://benchmarks.cristiantala.com/fable-5-vs-opus-4-8/) — porque cuando el precio entra en la ecuación, el flagship más caro deja de ser la respuesta automática.

La heurística que dejó el episodio 15 para elegir modelo dentro de cualquier suscripción:

1. **Si no llegas a los límites de tu plan**, usa el modelo más poderoso disponible con razonamiento activado — son tus tokens de mayor inteligencia, y si no los ocupas los pierdes.
2. **Si llegas a los límites**, baja a Sonnet 4.6 (o GPT-5.5 ajustando el esfuerzo) para el día a día y reserva el flagship para tareas complejas.
3. **Si pagas por API** — automatizaciones, soporte, clasificación — los modelos baratos o abiertos (Haiku, Qwen, MiniMax) suelen dar la misma calidad por una fracción del precio.

> "Si la calidad es igual de buena, ¿por qué vas a usar el flagship?" — Cristian Tala, EP15

---

## Comparativa práctica: qué hace bien cada uno

Esta tabla está basada exclusivamente en lo discutido en los episodios 8 y 13 del podcast, con la columna de riesgos actualizada según los episodios 23, 25 y 26, más lo que el benchmark de Cristian mide. No se inventaron datos ni se extrapolaron claims que no aparecen en los episodios.

| Modelo | Fortaleza principal | Cuándo elegirlo | Riesgo a vigilar |
|---|---|---|---|
| **Gemini (Google)** | Integración ecosistema Google, agente personalizado, distribución masiva | Vives en Google Workspace; quieres el menor costo de adopción para un equipo grande | Nomenclaturas confusas (Gemini Spark / Flash / Pro / Lite); Gemini para empresas sigue varios modelos atrás ([EP25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)) |
| **ChatGPT (OpenAI)** | Mayor base de usuarios, interfaz sin fricción, API predecible | Primera herramienta en el equipo; tareas generales de texto; integración con herramientas Microsoft | Bajo costo de cambio para el 90% gratuito; no innova tan rápido en nicho de código y agentes; anuncios en el plan gratuito y en ChatGPT Go ([EP23](/episodios/23-jev-typesafe-probamos-noticias-reales/)) |
| **Claude (Anthropic)** | Código y agentes de alta complejidad, Claude Code, razonamiento sobre repositorios | Programadores, founders técnicos, empresas que dependen de agentes de código | El más chico en distribución; Opus se encareció para agentes externos (~15x vs plan Max), aunque las suscripciones ahora incluyen créditos de API ([EP26](/episodios/26-un-agente-muchas-skills-o-muchos-agentes/)); nicho = también su límite |

### Casos de uso concretos

**Para redacción larga y copy:** los tres modelos son capaces en 2026. La diferencia está en la consistencia del tono. Claude tiende a respetar mejor las instrucciones de estilo por sesión; ChatGPT tiene más variedad de templates disponibles en la web; Gemini acelera si ya tienes el contexto en Drive.

**Para código:** Claude Code es el estándar actual en 2026 para trabajo agéntico sobre repositorios. Para completado rápido en el editor, GitHub Copilot (que usa GPT de fondo) sigue siendo el más adoptado. Gemini integra en el IDE de Google.

**Para agentes que operan solos:** los tres laboratorios tienen su versión — Claude Code, ChatGPT Operator, Gemini Spark. Ninguno está completamente maduro para uso sin supervisión en procesos críticos; todos están mejorando tool use en idiomas distintos al inglés. Desde septiembre existe otra categoría, el agente personal 24/7 que viene listo para usar: Grok Bot, Muse de Meta y los Dots de OpenAI ([episodio 25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)).

**Para uso en empresa:** el contexto de adopción importa más que la calidad del modelo. Si el stack de productividad es Google, Gemini parte con ventaja. Según Rodrigo, Gemini para empresas sigue varios modelos atrás, y para las pymes que trabajan sobre Google eso significa pagar IA en otro lado ([episodio 25](/episodios/25-grok-bot-vs-hermes-que-agente-sirve-negocio/)). Conectar Claude o ChatGPT a Gmail, Drive o Workspace funciona sin problemas ([episodio 19](/episodios/19-primer-empleado-digital-20-dolares-mes/)). Si es Microsoft, Claude o Copilot. Si no hay stack definido, la pregunta es qué problema se quiere resolver primero.

---

## Gemini Spark vs ChatGPT Operator vs Claude Code: la batalla de los agentes

Los tres laboratorios lanzaron o mejoraron sus agentes personales en el mismo ciclo de 2026. Vale la pena entenderlos por separado.

**Gemini Spark** (Google I/O 2026): vive en Google Cloud, en un espacio asignado a ti. Tiene computer use sobre una máquina virtual, conectores a servicios de terceros y acceso nativo a tu contexto de Google. Partió en los planes Ultra en Estados Unidos y ya está en las cuentas de Gemini Pro de US$20 ([episodio 19](/episodios/19-primer-empleado-digital-20-dolares-mes/)). La apuesta de Google es que el agente personal sea algo que llegue por default, no que el usuario configure. Todavía no se cumple: los conectores hay que configurarlos a mano, uno por uno ([episodio 22](/episodios/22-desempleo-agentes-24-7-carta-dario-amodei/)).

**ChatGPT Operator** (OpenAI): el modo agente de ChatGPT para navegar web y ejecutar tareas en el navegador. Útil para automatizar flujos que ocurren en interfaces web sin API. Aún con limitaciones en contexto largo y en operaciones que requieren lógica compleja multi-paso.

**Claude Code** (Anthropic): el más maduro para trabajo en código y repositorios. Opera en la terminal, lee el árbol de archivos del proyecto, ejecuta comandos del sistema y encadena tareas sin supervisión continua. En el podcast los hosts lo usan para armar equipos de agentes que conversan entre ellos dentro del mismo orquestador.

### Por qué KPMG y PwC migraron de Anthropic a Gemini

Este dato vale porque desnuda el argumento del costo de cambio. KPMG y PwC no son startups de dos personas: son organizaciones con miles de usuarios. Y aun así migraron.

La razón, según lo discutido en el episodio 13, es la combinación de dos factores: el ecosistema ya instalado de Google en sus organizaciones y el encarecimiento del uso de Opus de Anthropic para agentes externos. Cuando una empresa ya vive en Google Workspace — correo, reuniones, documentos — y Gemini llega gratis como capa de IA sobre ese contexto, el incentivo para pagar por otra plataforma baja drásticamente.

No significa que Claude sea peor. Significa que el costo de cambio para quien ya está en Google es muy bajo. Y eso es una ventaja competitiva difícil de ignorar.

---

## ¿Cómo medir qué modelo te conviene?

La comparativa en papel es un punto de partida. Lo que de verdad importa es correr el modelo contra tus propias tareas.

### El benchmark público de 53 modelos × 91 tests

Cristian Tala publica en [benchmarks.cristiantala.com](https://benchmarks.cristiantala.com/) una calculadora donde ingresas tu presupuesto mensual, el número de llamadas al mes y el caso de uso, y el sistema filtra los modelos que pasan tus criterios.

El benchmark corre 91 tests — redacción, código, razonamiento, tool use, contexto largo — contra 53 modelos. No es una comparativa de marketing: es lo que usó Cristian para decidir qué modelos usar en su propio stack cuando Anthropic encareció el acceso a Opus.

El resultado que salió en el episodio 8: varios modelos (Qwen 3.5, MiniMax 2.7, Kimi K2) igualaron o superaron a Sonnet en las tareas del benchmark con precios 20 a 100 veces menores. Eso no significa que Sonnet sea malo; significa que Sonnet es el modelo equivocado para tareas donde otro rinde igual a una fracción del costo.

### La regla de no perseguir lo último

Rodrigo Rojo la enunció en el episodio 13 y vale citarla:

> "No persigas lo último por perseguirlo. Identifica un dolor real de tu día a día, busca la herramienta que lo resuelva y aprende resolviéndolo."

Saltar de ChatGPT a Gemini a Claude cada vez que sale un anuncio no consolida nada. Lo que consolida es elegir un modelo para una tarea específica, usarlo hasta que lo dominas, y solo cambiar cuando hay evidencia concreta de que otro resuelve mejor ese dolor concreto.

La forma de obtener esa evidencia concreta es exactamente lo que hace el benchmark: correr los mismos inputs en varios modelos y medir el output. No leer el comunicado de prensa.

---

## Lo que cambia si eres una empresa vs. si eres solo

El episodio 13 también mapeó algo importante: la estrategia cambia según el tamaño.

Si eres una persona sola (founder, freelancer, profesional independiente), el criterio es eficiencia personal. Qué modelo te ayuda más en el menor tiempo posible. Ahí vale experimentar, cambiar y comparar — tu tiempo es el único costo real.

Si eres una empresa con equipos, el criterio es adopción masiva con el menor costo de mantención. Y ahí el ecosistema ya instalado pesa más que la calidad marginal del modelo. Una empresa en Google Workspace que adopta Gemini no necesita convencer a IT, no necesita nueva configuración de seguridad, no necesita nuevo contrato. Gemini llega con el paquete que ya pagan.

Eso explica el dato de KPMG y PwC. Y explica por qué la respuesta a "¿cuál es mejor?" siempre termina en "¿mejor para quién?".
