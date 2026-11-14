# cerebro-kit

Kit común de los cerebros: la **forma de trabajar** con la memoria compartida de un negocio, empaquetada como plugin de Claude Code.

No contiene datos de ningún negocio. El conocimiento de cada cliente vive en su propio cerebro (su servidor y su repositorio privado) y se consulta por el conector, entrando con la cuenta de Google. Nadie necesita acceso al repositorio de un cerebro para usarlo: solo el mantenedor técnico.

## Qué trae

| Skill | Cuándo | Qué hace |
| --- | --- | --- |
| `/cerebro:arranque` | «Vamos con X» | Lee el estado del área y lo reciente, y pregunta el objetivo de hoy |
| `/cerebro:memoria-consultar` | «¿Qué decidimos…?» | Busca, prioriza lo vigente, cita ruta y fecha, cifras solo con consulta |
| `/cerebro:memoria-guardar` | «Apunta esto» | Busca duplicados, elige tipo, espacio y etiquetas, guarda con un sí |
| `/cerebro:cierre` | «Haz el cierre» | Retro, decisiones como notas propias y estado nuevo del área |
| `/cerebro:nuevo-espacio` | «Empezamos algo nuevo» | Crea un área o proyecto con un sí |
| `/cerebro:revision-semanal` | «Revisa la memoria» | Higiene de la memoria; propone sin cambiar nada |
| `/cerebro:guardar-documento` | Al trabajar un documento | Pregunta si merece la pena que el cerebro lo recuerde |
| `/cerebro:configurar-mi-ia` | «Configura mi IA» | Conecta a una persona con su cerebro desde cualquier IA, sin repositorio |

Las skills se activan solas cuando la conversación lo pide; el comando con `/` es opcional.

## Instalar (una vez por persona)

Dentro de Claude Code:

```
/plugin marketplace add borgesinmas/cerebro-kit
/plugin install cerebro@cerebro-kit
```

O desde la terminal:

```
claude plugin marketplace add borgesinmas/cerebro-kit
claude plugin install cerebro@cerebro-kit
```

Después, conecta tu cerebro (la URL te la da el mantenedor) y entra con Google:

```
claude mcp add --transport http --scope user <nombre-del-cerebro> <URL del servidor>
```

y en Claude Code `/mcp` → el conector → autenticar.

## Actualizaciones

- Activa la actualización automática una vez: `/plugin` → pestaña **Marketplaces** → `cerebro-kit` → **Enable auto-update**.
- O a mano: `claude plugin update cerebro@cerebro-kit`.

Para publicar una versión nueva: cambia las skills aquí, sube `version` en `plugins/cerebro/.claude-plugin/plugin.json` y súbelo a `main`. Sin cambiar la versión, nadie recibe el cambio. **Se edita este origen, nunca las copias.**

## Claude y ChatGPT (chat)

No necesitan este kit: el servidor de cada cerebro envía sus reglas a la IA al conectarse (buscar antes de responder, citar, lo vigente, ofrecer el cierre). Basta con pedirlo con palabras.
