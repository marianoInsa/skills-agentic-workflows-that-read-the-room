# Lecciones aprendidas

## Qué es un workflow agéntico

Un workflow normal es una receta fija: se dispara con un evento, ejecuta pasos y termina. Un agente es un modelo que decide qué hacer y qué herramientas usar. Un workflow agéntico combina las dos cosas: GitHub ejecuta la receta y, dentro de ella, un agente lee el repositorio, busca información, edita archivos y propone cambios.

El agente no escribe directamente en la rama principal. Usa salidas controladas, como abrir un pull request, y una persona revisa el resultado.

## Las piezas

- **Definición en Markdown:** explica el objetivo, cuándo se ejecuta, qué permisos tiene, a qué dominios puede acceder, qué herramientas usa, qué modelo necesita y qué salidas puede producir.
- **Archivo compilado:** la versión que realmente corre en GitHub Actions. Se genera a partir de la definición y no se edita a mano.
- **Motor:** quien ejecuta al agente. Puede ser Copilot, Claude, Codex u otro.
- **Modelo:** el cerebro del agente. No todos los planes permiten elegirlo.
- **Token o secreto:** autentica la inferencia. Se guarda en la configuración del repositorio, nunca en el código.
- **Red:** lista de dominios que el agente puede consultar. Si una fuente no está permitida, el agente no la ve.
- **Salidas controladas:** acciones que el agente puede pedir, como crear un pull request o dejar un comentario.
- **Revisión humana:** el pull request generado no se mergea solo.

## Qué hicimos en el ejercicio

El objetivo era mantener actualizada la página de GitHub Info de Mona. El workflow debía leer las notas del proyecto y el contenido actual, consultar el Blog de GitHub, el Changelog y Awesome Copilot, proponer una actualización y abrir un pull request.

La definición se compiló, los permisos quedaron configurados y el secreto se guardó correctamente. El problema apareció al ejecutar el workflow: el agente no llegó a trabajar porque el modelo no estaba disponible para el plan.

## Por qué falló

Copilot Student, igual que Copilot Free, solo permite el modo automático: el sistema elige el modelo por vos. En cambio, gh-aw necesita un modelo concreto antes de arrancar el agente dentro del entorno aislado. No puede usar el modo automático del CLI porque ese modo no existe en el camino que usa el workflow.

El catálogo mostraba decenas de modelos, pero un catálogo no es un permiso. El plan Student no autoriza modelos concretos para la integración que usa gh-aw. Por eso el CLI funcionaba y el workflow no: el CLI usa el modo automático, el workflow necesita un modelo explícito.

Los errores 400 y 502 cambiaron según la capa que fallaba, pero la causa de fondo fue siempre la misma: el modelo concreto no estaba habilitado para este plan y esta integración.

## Lo que aprendí

1. Un workflow agéntico tiene una parte fija, que controla permisos, red y salidas, y una parte inteligente, que decide el contenido.
2. El modelo se elige antes de que el agente empiece. Si el plan no permite elegirlo, el workflow no arranca.
3. Que un modelo aparezca en un catálogo no significa que puedas usarlo. El acceso depende del plan, del token y de la integración.
4. El mismo token puede funcionar en el CLI y fallar en Actions. No es el token: es el contexto donde se usa.
5. Un error 502 no siempre es una caída de GitHub. Puede ser el proxy del entorno aislado diciendo que no encontró un modelo alternativo.
6. Los secretos se guardan en la configuración de Actions, nunca en el repositorio. El token debe tener el permiso mínimo.
7. Los workflows agénticos no escriben directo: proponen cambios mediante pull request. La revisión humana sigue siendo obligatoria.
8. La red del agente es una lista cerrada. Si una fuente no está permitida, el agente no puede leerla.
9. Reintentar no arregla un problema de permisos. Primero hay que identificar qué capa falla: modelo, integración, red o salida.
10. Documentar las limitaciones también es parte del trabajo. Este ejercicio asumía un plan de Copilot con selección de modelo, pero no lo decía.

## Limitaciones actuales

Con Copilot Student no puedo completar este ejercicio usando el motor Copilot de gh-aw. No hay un workaround gratuito y soportado.

Las opciones reales son:

- Copilot Pro o superior, que permite elegir modelo.
- Una API key propia de otro proveedor, como Claude, Codex o Azure OpenAI, cambiando el motor.
- Ejecutar el CLI de Copilot en local y abrir el pull request a mano. Esto enseña el comportamiento del agente, pero no ejecuta el workflow en Actions.
- Esperar a que GitHub habilite el modo automático en agentic workflows. No hay fecha.

### Prueba con Gemini gratuito

Probé el motor Gemini con una API key gratuita de Google AI Studio. La clave y la configuración funcionaron, pero el free tier no alcanza:

- `gemini-3.8-flash` tiene 20 requests por día; el agente los agotó y recibió 429.
- `gemini-3.5-flash-lite` tiene 5 requests por minuto; el agente entró en reintentos y terminó en timeout sin PR.
- También hubo 503 por capacidad temporal.

Threat detection no usa Gemini aunque se configure; cae a Copilot. Para la prueba hubo que desactivarlo.

Conclusión: Gemini gratis no es una alternativa viable para este workflow. Para usarlo hace falta una cuota mayor, normalmente paga.

No se debe cambiar el identificador de integración ni falsear cabeceras para saltar el filtro de modelos. Viola las políticas de uso y no resuelve el problema.

## Para recordar

- Workflow: orquestación fija.
- Agente: decisiones y contenido.
- Salida controlada: permiso de escritura limitado.
- Modelo: requisito del plan.
- Catálogo: lista de modelos, no autorización.
- Pull request: revisión humana antes de mergear.

## Fuentes consultadas

- Planes de GitHub Copilot: https://docs.github.com/en/copilot/get-started/plans
- Modelos disponibles por plan: https://docs.github.com/en/copilot/reference/ai-models/supported-models
- Cambio a selección automática en Free y Student: https://github.blog/changelog/2026-06-24-changes-to-model-selection-for-free-and-student-plans/
- GitHub Student Developer Pack: https://education.github.com/pack
- Autenticación de gh-aw para repos personales: https://github.github.com/gh-aw/reference/auth/
- Referencia del motor Copilot de gh-aw: https://github.github.com/gh-aw/reference/engines/copilot/
- AWF: Auto nativo no soportado: https://github.com/github/gh-aw-firewall/blob/main/docs/api-proxy-sidecar.md#copilot-cli-native-auto-routing-not-supported
- gh-aw #74814, Free sin workaround: https://github.com/github/gh-aw/issues/74814
- gh-aw #85187, caso Student Auto-only: https://github.com/github/gh-aw/issues/85187
- Ejercicio Skills #35: https://github.com/skills/agentic-workflows-that-read-the-room/issues/35
- Ejercicio Skills #51: https://github.com/skills/agentic-workflows-that-read-the-room/issues/51
- Políticas de uso aceptable: https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies
- Anuncio de MAI Code 2 y MAI Code 2 Flash: https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot/
