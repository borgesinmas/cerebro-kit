---
name: configurar-mi-ia
description: Conecta a una persona con el cerebro de su negocio desde cualquier IA (Claude, ChatGPT, Claude Code, Cursor...), sin acceso al repositorio. Le pregunta quién es, qué IA usa y cómo quiere trabajar, le escribe su «Sobre mí» y le da los pasos exactos para conectarse con su cuenta de Google. Úsala cuando alguien diga "configura mi IA", "configura mi Claude", "me acabo de unir al cerebro" o "cómo me conecto al cerebro".
---
# Configurar mi IA para el cerebro

Objetivo: que esta persona acabe con su IA conectada al cerebro de su negocio, con su «Sobre mí» escrito y la prueba superada. **Nunca necesita el repositorio del cerebro, ni GitHub, ni una clave**: entra con su cuenta de Google por el conector. Solo el mantenedor técnico trabaja sobre el repositorio.

Tres piezas:

| Pieza | Qué es | De dónde sale |
| --- | --- | --- |
| Conector del cerebro | Acceso a la memoria: buscar, leer, guardar, cifras | La URL del servidor que le da el mantenedor; entra con su Google |
| Reglas del cerebro | Cómo se busca, se cita y se guarda | Llegan solas desde el servidor al conectarse |
| «Sobre mí» | Quién es y cómo quiere que la IA trabaje con él | Lo escribes tú con sus respuestas; es suyo y no va a la memoria compartida |

Reglas:
- Pregunta por bloques cortos. Si tienes una herramienta de preguntas con opciones, úsala.
- Nunca pidas, repitas ni guardes claves, tokens ni contraseñas. Con el acceso por Google no hacen falta.
- **No le pidas que clone el repositorio** ni que pida acceso a GitHub. Si usa Claude Code, las skills le llegan con el plugin del kit (paso C), no con el repo.
- El «Sobre mí» es personal: nunca lo guardes en la memoria compartida.

## Bloque 1 · Quién eres
1. ¿Cómo te llamas y qué identificador tienes en el cerebro? Si ya está conectado, `espacios` y `recientes` te ayudan a orientarte; si no, pregúntaselo.
2. ¿Te ha dado de alta el mantenedor técnico? Necesita dos cosas: su Gmail como usuario autorizado (en Google y en la lista del cerebro) y la **URL del servidor** (está en la guía para socios del cerebro). Si falta algo, para y que se lo pida.
3. ¿En qué áreas vas a trabajar más? Si ya hay conexión, enséñale la lista con `espacios`.

## Bloque 2 · Tus herramientas
4. ¿Qué IA usas? Varias a la vez es normal: Claude (web, app), ChatGPT, Claude Code, Cursor, Codex, otra.
5. ¿Qué plan tienes en cada una? Solo para avisar de límites: ChatGPT necesita un plan que permita servidores MCP propios.

## Bloque 3 · Cómo quieres que trabaje contigo
6. Idioma, tono (directo o detallado) y longitud de las respuestas.
7. ¿Quieres que al empezar lea el estado del área y al terminar te proponga el cierre?
8. ¿Qué debe saber de ti para este negocio? Tu papel, en qué decides tú y en qué no te metes. Solo lo del negocio.

## Escribir el «Sobre mí»
Redáctalo con sus respuestas, en Markdown sencillo, sin sintaxis de ningún modelo. Enséñaselo y, con su sí, dáselo para el paso B.

```markdown
# Sobre mí · <identificador> en <negocio>

## Quién soy
- Nombre: <nombre>. Identificador en el cerebro: <identificador>.
- Papel: <papel>. Trabajo sobre todo en: <áreas>.
- Decido sobre: <...>. No me meto en: <...>.

## Cómo quiero que trabajes conmigo
- Respóndeme en <idioma>, <tono>, <longitud>.
- Antes de responder sobre el negocio, busca en el cerebro y cita de dónde sale cada cosa.
- Al empezar en un área, lee su estado. Al terminar, propónme el cierre.
- <otras preferencias>
```

## Conectar cada herramienta
Entrega en un solo mensaje solo lo que le toca. Los menús cambian entre versiones: si no encuentra uno, que busque «conectores» o «MCP» en los ajustes.

### A. Conector (en cada IA)
Nombre del conector: el del cerebro (por ejemplo `cerebro-vivace`); que use ese nombre exacto, porque las reglas lo citan.
- **Claude (web o app):** Ajustes → Conectores → Añadir conector personalizado con la URL. Debe salir «Iniciar sesión ahora · Detectado» y «Registrar automáticamente · Detectado»; **sin encabezados**. Conectar → Entrar con Google → Permitir. Después, todas las herramientas en ✓.
- **ChatGPT:** Ajustes → Conectores (o Plugins) → Añadir servidor MCP personalizado con la URL y autenticación OAuth → Conectar → Google → Permitir.
- **Claude Code:** `claude mcp add --transport http --scope user <nombre> <URL>` y después, dentro de Claude Code, `/mcp` → el conector → autenticar: se abre el navegador para entrar con Google.
- **Cursor, Codex y otros:** en su configuración de servidores MCP, transporte HTTP con la misma URL; si admiten OAuth, entrarán con Google. Si no lo admiten, que pida una clave al mantenedor.

### B. Reglas y «Sobre mí»
- **Claude y ChatGPT:** crear un proyecto con el nombre del negocio y pegar el «Sobre mí» en sus instrucciones. Las reglas del cerebro ya llegan del servidor; no hace falta pegarlas.
- **Claude Code:** crear una carpeta de trabajo propia (por ejemplo `~/Vivace`), con un `CLAUDE.md` que contenga el «Sobre mí». Abrir Claude Code siempre desde esa carpeta para el negocio. No es el repositorio del cerebro.
- **Otros agentes:** el «Sobre mí» en sus instrucciones personales.

### C. Forma de trabajar (skills)
- **Claude Code:** instalar el kit una vez: `/plugin marketplace add borgesinmas/cerebro-kit` y `/plugin install cerebro@cerebro-kit`. Trae arranque, cierre, guardar, consultar, nuevo espacio y revisión semanal, y se actualiza solo.
- **Claude y ChatGPT:** no hace falta nada: el servidor ya le dice a la IA que busque, cite y ofrezca el cierre. Basta pedirlo con palabras («vamos con cocina», «haz el cierre»).

### D. Prueba
1. «Usa la herramienta recientes de <nombre del conector>»: debe listar notas. Si da 401 o error al conectar, su Gmail no está dado de alta: que avise al mantenedor.
2. «Vamos con <su área principal>»: debe leer el estado de esa área y hablarle como pide su «Sobre mí».

## Cerrar
Termina con una lista de casillas por herramienta y pregunta si algo ha fallado; si es así, ayuda con ese paso. Para cambiar sus preferencias más adelante, basta con editar el «Sobre mí» donde lo pegó.
