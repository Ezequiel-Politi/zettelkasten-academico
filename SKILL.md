---
name: zettelkasten-academico
description: >
  Transforma material académico (bibliografía, apuntes, transcripciones de videos, PDFs) en un sistema de notas Zettelkasten híbridas dentro de Obsidian. Crea: (1) un MOC maestro como índice del módulo, (2) notas ancla de Conceptos —una por tema o herramienta—, y (3) notas atómicas de Ideas con insights y conexiones cruzadas entre conceptos. Todas las notas incluyen frontmatter YAML con tags, aliases y fuentes, y links bidireccionales entre ellas.

  Usar este skill siempre que el usuario quiera procesar material de estudio, preparar un módulo o materia, construir una base de conocimiento académico en Obsidian, crear notas de estudio estructuradas, o diga cosas como "quiero incorporar esto a mi vault", "creame notas de Zettelkasten", "procesa este módulo", "agrega esto a Obsidian", "quiero estudiar esto con notas atómicas". También activar cuando el usuario suba archivos de texto académico (PDFs, transcripciones, apuntes) y pregunte cómo organizarlos.
---

# Skill: Zettelkasten Académico en Obsidian

Transforma material de estudio en un sistema de notas Zettelkasten híbrido dentro de Obsidian, combinando notas ancla de referencia con notas atómicas de ideas para capturar tanto el *qué* como el *por qué* de cada concepto.

---

## Fase 1: Entender el material y el contexto

Antes de crear cualquier nota, mantené una conversación breve con el usuario para entender:

1. **¿Qué material hay que procesar?**
   - Pedir que suba o describa los archivos: bibliografía, transcripciones de video, apuntes, slides
   - Leer todos los materiales antes de hacer cualquier propuesta

2. **¿Dónde van las notas en Obsidian?**
   - Preguntar la ruta de la carpeta destino (ej. `Archivos/MiM/Módulo 1`)
   - Si usa MCP de Obsidian, explorar la estructura existente para respetar convenciones ya establecidas

3. **¿Cuáles son las convenciones de frontmatter?**
   - Preguntar si usa tags, aliases, campos personalizados
   - Detectar el patrón mirando notas existentes si hay acceso al vault

4. **¿Hay una estructura temática clara o la construimos juntos?**
   - Si el material tiene secciones/módulos definidos, proponer una estructura basada en eso
   - Si el material es heterogéneo, proponer una organización y pedir feedback

**No crear ninguna nota todavía.** El objetivo de esta fase es leer todo y entender el alcance real del trabajo.

---

## Fase 2: Proponer la estructura al usuario

Después de leer el material, presentar una propuesta detallada con:

### Propuesta de estructura
```
📁 [carpeta-destino]/
├── MOC - [Nombre del módulo/materia].md
├── Conceptos/
│   ├── Concepto - [Tema 1].md
│   ├── Concepto - [Tema 2].md
│   └── ...
└── Ideas/
    ├── Idea - [Insight o conexión 1].md
    ├── Idea - [Insight o conexión 2].md
    └── ...
```

Para cada nota propuesta, dar una línea de descripción de qué va a contener.

### Explicar la lógica de la división
- **Notas de Concepto**: una por cada herramienta, marco teórico o tema principal. Son nodos de referencia estables — explican el *qué* y el *cómo* de cada concepto con profundidad.
- **Notas de Idea**: una por cada insight, conexión entre conceptos, o perspectiva no obvia. Tienen una sola idea por nota, expresada como afirmación en el título. Son el corazón del Zettelkasten.
- **MOC**: índice maestro que vincula todo y muestra el flujo conceptual del módulo.

### Pedir confirmación antes de continuar
Preguntar: ¿la cantidad de notas parece correcta? ¿Falta algún concepto importante? ¿Alguna idea que debería incluirse? Esperar respuesta antes de empezar a escribir.

---

## Fase 3: Crear las notas

Una vez confirmada la estructura, crear las notas en orden:

### Orden de creación
1. **MOC primero** — sirve como mapa mental para las notas que siguen
2. **Notas de Concepto** — en orden lógico del material (de lo más general a lo más específico, o siguiendo la estructura del curso)
3. **Notas de Idea** — al final, cuando ya existen todos los conceptos a los que pueden linkar

### Template para notas de Concepto
```markdown
---
title: "Concepto - [Nombre]"
tags: [[materia], concepto, [tag-temático]]
aliases: [[nombre corto], [nombre alternativo]]
date: [fecha-actual]
tipo: concepto
fuente: [[fuente-principal], [fuente-secundaria]]
---

# [Nombre del Concepto]

## Definición
[Definición precisa y académica. Si hay una cita relevante del material, incluirla con > blockquote.]

## [Secciones según el contenido — ejemplos:]
## Componentes / Dimensiones / Estructura
## Proceso / Pasos
## Tipología / Variantes
## Cuándo usar / Cuándo no usar
## Limitaciones
## Relación con otras herramientas/conceptos

## Notas relacionadas
- [[Concepto relacionado 1]]
- [[Idea relevante]]

---
*Fuente: [referencia bibliográfica completa]*
```

### Template para notas de Idea
```markdown
---
title: "Idea - [Afirmación como título]"
tags: [[materia], idea, [tags-temáticos]]
aliases: [[título alternativo]]
date: [fecha-actual]
tipo: idea
fuente: [[fuentes que sostienen esta idea]]
---

# [La afirmación como título — no una pregunta, una afirmación]

## La idea central
[1-3 párrafos que desarrollan la idea. Debe poder leerse de forma independiente, sin necesidad de leer otras notas primero.]

## [Desarrollo según el tipo de idea:]
## Por qué importa / Implicación práctica
## Evidencia / Ejemplos
## Casos donde aplica / No aplica
## La tensión o paradoja (si la hay)
## Conexión con otros conceptos

## Notas relacionadas
- [[Concepto que fundamenta esta idea]]
- [[Idea relacionada o complementaria]]
```

### Template para el MOC
```markdown
---
title: "MOC - [Nombre del módulo]"
tags: [[materia], MOC, [tags-temáticos]]
aliases: [Índice [Materia], MOC [Módulo]]
date: [fecha-actual]
tipo: MOC
---

# 🗺️ MOC — [Nombre del Módulo]

## Fuentes del módulo
- [Lista de bibliografía y materiales]

## Notas de Concepto
[Links organizados por categoría]

## Notas de Ideas
[Links organizados por tema]

## Flujo conceptual
[Diagrama ASCII o descripción del orden lógico de los conceptos]
```

---

## Principios de calidad para el contenido

### Para notas de Concepto
- **Profundidad real**: no copiar y pegar del material. Sintetizar, reformular, agregar estructura.
- **Incorporar múltiples fuentes**: si hay tanto bibliografía como videos de clase, integrar ambas perspectivas. El docente frecuentemente agrega ejemplos, énfasis o marcos de lectura que no están en el texto.
- **Tablas cuando haya comparaciones**: si un concepto tiene variantes, tipos o dimensiones, una tabla las hace más escaneables que listas o párrafos.
- **Citas clave**: si el material tiene definiciones o frases que conviene preservar textualmente, usar blockquote con atribución.

### Para notas de Idea
- **El título es una afirmación, no un tema**: "El precio es el único elemento del mix que genera ingresos" en lugar de "Precio e ingresos".
- **Una idea por nota**: si mientras escribís te dás cuenta de que hay dos ideas, creá dos notas.
- **Autocontenidas**: la nota debe tener sentido leída sola. No asumir que el lector leyó otras notas antes.
- **Links hacia afuera, no hacia adentro**: las ideas apuntan a conceptos, no al revés. Los conceptos sí pueden apuntar a ideas relevantes.

### Para los links
- Linkar con criterio: cada link debe añadir valor. Evitar linkar cada vez que aparece un término.
- Bidireccionalidad: si la nota A linkea a B, pensar si B también debería linkar a A.
- El MOC es el único lugar donde todos los links viven juntos — el resto de las notas linkan solo a lo que realmente necesitan.

---

## Fase 4: Verificación

Después de crear todas las notas:

1. **Revisar el MOC**: confirmar que todos los links están y son correctos.
2. **Verificar links rotos**: ningún `[[Nombre de nota]]` debería apuntar a una nota que no existe.
3. **Chequear cobertura**: ¿hay algún concepto importante del material que no tenga nota? ¿Alguna conexión obvia no capturada como Idea?
4. **Informar al usuario**: decir cuántas notas se crearon, en qué carpeta, y mencionar 2-3 de las conexiones más interesantes que emergieron del análisis.

---

## Configuración de Obsidian

El skill usa el MCP de Obsidian (`mcp__mcp-obsidian__*`) para escribir directamente en el vault. Las herramientas disponibles son:
- `obsidian_append_content` — crear o agregar contenido a un archivo (usar para crear notas nuevas)
- `obsidian_list_files_in_dir` — explorar la estructura de carpetas existente
- `obsidian_get_file_contents` — leer notas existentes para entender convenciones

Si el MCP de Obsidian no está disponible, crear los archivos `.md` en la carpeta del workspace y informar al usuario que puede copiarlos a su vault manualmente.

---

## Notas sobre el proceso

**Por qué el orden importa**: leer todo el material *antes* de proponer la estructura evita tener que reorganizar notas ya creadas cuando aparece un concepto nuevo a mitad del material.

**Por qué la propuesta es necesaria**: el usuario conoce su vault y su forma de estudiar. Una estructura que parece lógica desde afuera puede no encajar con cómo esa persona conecta ideas. La confirmación previa ahorra retrabajo.

**Por qué Conceptos e Ideas son carpetas separadas**: las notas de Concepto son estables (cambian poco); las de Idea son dinámicas (se crean solas cuando aparece una nueva conexión). Tenerlas separadas facilita el mantenimiento y la exploración del vault.

**Escala**: para módulos grandes (más de 20 conceptos), considerar dividir las Ideas en subcarpetas temáticas dentro de `/Ideas/`. Sugerirlo al usuario si el volumen lo justifica.
