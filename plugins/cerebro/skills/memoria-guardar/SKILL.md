---
name: memoria-guardar
description: Guarda en la memoria compartida una decisión, un aprendizaje, una idea o una nota. Úsala cuando se decida algo, se aprenda algo que valga para otra vez o alguien diga "apunta esto" o "guárdalo".
---
1. Antes de guardar, llama a `buscar` con el tema. Si ya existe algo parecido, propón completarlo en vez de duplicarlo.
2. Elige el tipo: decision, aprendizaje, idea, apunte o nota. Ninguno más. La retro y el estado los escribe la skill cierre.
3. Elige el espacio. Si no está claro, llama a `espacios`. Si no encaja en ninguno, usa "general" para algo suelto o propón crear uno con la skill nuevo-espacio. Nunca inventes un espacio que no esté en la lista.
4. Subcarpeta: por defecto va a la de su tipo (decisiones, ideas, notas...). Si en las rutas de `recientes` de ese espacio ves una carpeta temática que encaje mejor (por ejemplo proveedores), propónla.
5. Etiquetas: como mucho 3 y solo de la lista cerrada del cerebro (`_sistema/etiquetas.md` si tienes el repo; si no, usa las que llevan las notas parecidas que ha devuelto `buscar`). El guardián retiene las notas con etiquetas fuera de la lista.
6. Escribe el cuerpo corto: qué, por qué y qué se descartó. Fechas en AAAA-MM-DD.
7. Enséñale a la persona el título, el tipo, el espacio, la ruta y el texto, y guarda solo cuando diga que sí.
8. Si la nota nueva sustituye a otra, llama después a `superar` con la ruta antigua.
9. Nunca guardes contraseñas, claves, tokens, números de tarjeta ni nada ajeno a este cerebro: si no es de su negocio o proyecto, va en otro cerebro. Datos personales (de clientes, empleados, proveedores): solo si las reglas de este cerebro lo permiten (las instrucciones del servidor o `AGENTS.md` dicen «Datos personales: se guardan»), y solo los que hagan falta para la nota. Los documentos del negocio sí se pueden guardar completos aunque los tengan.
