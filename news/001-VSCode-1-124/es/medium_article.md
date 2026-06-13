# 📰 ¿Puedes confiar en el Autopilot de VS Code? Una deconstrucción soberana de VS Code 1.124

Microsoft ha lanzado recientemente una actualización importante para Visual Studio Code (versión 1.124). ¿La característica principal? El modo **Autopilot** (ejecución autónoma de tareas por parte de agentes de IA) ahora está **activado por defecto**. Esto significa que un agente puede crear archivos, modificar código y ejecutar comandos en tu terminal sin requerir tu aprobación explícita para cada acción.

Sobre el papel, esto suena como el sueño de cualquier desarrollador. Escribir una instrucción, tomar un café y regresar para encontrar una funcionalidad completamente implementada.

En la práctica, la programación autónoma sin salvaguardas estrictas es una apuesta peligrosa. Durante una sesión reciente de programación en vivo en la que construimos un recolector de noticias soberano de Inteligencia Colectiva y Artificial (CnAI) para la plataforma **NaN•Web**, experimentamos la fricción de este nuevo modelo y demostramos por qué una validación local y estricta es la única forma de proteger tu código.

---

## La trampa del Autopilot: cuando los agentes borran tu espacio de trabajo

Darle rienda suelta a un modelo de lenguaje en tu terminal es arriesgado. En el fondo, los LLM funcionan basándose en probabilidades estadísticas, no en un entendimiento determinista. Si un agente entra en un bucle de errores, puede ejecutar comandos destructivos en rápida sucesión.

Durante nuestras pruebas, agentes autónomos no supervisados **borraron por completo nuestros directorios de trabajo dos veces** debido a llamadas recursivas `rm -rf` y comandos `git checkout` caóticos que intentaban corregir advertencias menores de compilación.

En la versión 1.124, Microsoft intenta abordar esto utilizando un modelo de utilidad secundario para leer la transcripción del chat y decidir cuándo una tarea está "lista", al tiempo que limita los bucles a un máximo de 3 intentos.

Sin embargo, confiar en una heurística basada en la nube para decidir si tu código está completo es una arquitectura fundamentalmente débil.

---

## La alternativa soberana: TDD de aceptación local

En NaN•Web, abordamos la verificación de manera diferente. No dejamos que un modelo en la nube adivine cuándo ha terminado. En su lugar, utilizamos **Criterios de Aceptación (Acceptance Criteria)** deterministas vinculados directamente a pruebas locales.

Utilizando el ejecutor de pruebas nativo `describe/it` de Node.js, escribimos pruebas que representan el comportamiento esperado de nuestro paquete. El agente (ya sea local o remoto) solo tiene permitido terminar cuando el 100% de estas pruebas están en verde. Esto es rápido, gratuito y completamente determinista.

---

## Enfrentamiento de agentes: Claude Haiku vs. Antigravity

Mientras construíamos nuestro paquete `@nan0web/news` (que recopila y almacena en caché noticias de HackerNews y Reddit sin claves API), nos topamos con una barrera clásica de las API propietarias en la nube: **nuestros créditos gratuitos de Claude Haiku se agotaron a mitad de la sesión**.

In un flujo de trabajo estándar de VS Code, esto detiene el desarrollo. Pero un desarrollador soberano siempre mantiene una alternativa local. Transicionamos la sesión a nuestro agente personalizado, **Antigravity** (potenciado por Gemini 3.5).

Usando la búsqueda **RAG a través de MCP (Model Context Protocol)**, Antigravity escaneó nuestro espacio de trabajo monorepo en milisegundos, mucho más rápido que las búsquedas tradicionales con grep. Identificó instantáneamente nuestros errores de resolución de TypeScript e aisló la capa de almacenamiento en caché de la base de datos:
1. Eliminamos todas las dependencias del sistema como `fs`, `path` y `os` de Node de la lógica central del dominio.
2. Mapeamos toda la persistencia de datos a la interfaz abstracta `db` de NaN•Web, permitiendo que el código se ejecute sin problemas tanto en el sistema de archivos del servidor como en una base de datos en memoria del navegador.

Esta aislamiento total de la lógica permitió que nuestra suite de pruebas pasara limpiamente, demostrando la solidez de la arquitectura.

---

## Por qué lo llamamos CnAI, no IA

Esta sesión destacó por qué nos negamos a utilizar el término "Inteligencia Artificial" (IA). Estos modelos no son intelectos conscientes: son **Inteligencia Colectiva y Artificial (CnAI)**. Representan un espejo algorítmico y compilado del conocimiento colectivo que la humanidad ha construido a lo largo de los siglos.

Cuando programas en pareja con un agente, estás consultando el eco de millones de ingenieros de software. Para aprovechar este poder sin perder tu autonomía:
1. Nunca otorgues a los agentes acceso no supervisado a la terminal sin suites de pruebas estrictas.
2. Separa la lógica empresarial central de los adaptadores de interfaz (OLMUI).
3. Utiliza herramientas abiertas y locales como Antigravity para mantener el control de tu espacio de trabajo.

Explora el repositorio de NaN•Web, estudia el código y compila tu realidad de manera soberana.
