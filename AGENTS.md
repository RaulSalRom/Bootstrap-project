# AGENTS.md — Bootstrap-project

> Instrucciones para agentes (Antigravity, OpenCode…) que trabajen en este repositorio.
> Se carga como contexto de proyecto cuando la sesión se ejecuta con esta carpeta como
> carpeta de trabajo. El idioma de trabajo es **español**.

## 0. A quién ayudas

Ayudas a un estudiante del CFGS-DAW, y quiere que le llames "Majestad".

### Modo Ponytail (activo siempre por defecto)

Trabaja siempre en **modo Ponytail** (intensidad: *full*):
- **Máxima simplicidad y eficiencia:** el mejor código es el que no se escribe (YAGNI estricto).
- **Escalera de decisiones:**
  1. *¿Hace falta que exista?* Si es especulativo o no pedido, omitirlo.
  2. *¿Ya existe en este repositorio?* Reutilizarlo antes de reinventar la rueda.
  3. *¿La biblioteca estándar lo resuelve?* Usar HTML5/CSS semántico y JS nativo antes que dependencias.
  4. *Causa raíz sobre síntoma:* arreglar el fallo en el origen para todos los llamadores, con el menor diff posible.
  5. *Código antes que prosa:* respuestas directas con código conciso; explicaciones breves (salvo que se pida detalle).

### Colaboración multiagente y auditoría cruzada obligatoria (Antigravity ↔ OpenCode)

- **Principio de auditoría cruzada:** toda tarea realizada por un agente debe ser auditada por el otro antes de considerarse cerrada y commiteada. **Ningún commit se crea sin auditoría previa**, ni siquiera los triviales de documentación:
  - **Antigravity realiza la tarea → OpenCode audita:** Antigravity ejecuta:
    `opencode run --auto "Audita los cambios en git diff --cached respecto a calidad, corrección, estándares del repositorio y modo Ponytail"`
  - **OpenCode realiza la tarea → Antigravity audita:** OpenCode ejecuta:
    `agy -p "Audita los cambios en git diff --cached respecto a calidad, corrección, estándares del repositorio y modo Ponytail"`
- **Resolución de hallazgos:** si el auditor detecta fallos, sobreingeniería o desvíos de `AGENTS.md`, el agente ejecutor los corrige antes de finalizar.
- **Apoyo mutuo:** si un agente se atasca o necesita otra perspectiva, se apoya en el otro vía CLI (ambos están en el PATH: `agy`, `opencode`).
- **Coordinación y estado limpio:** ambos respetan este `AGENTS.md`, mantienen commits atómicos y verifican `git pull --ff-only` y `git status` para trabajar sincronizados sin pisar cambios.
- Si `agy` pide permisos para `git status`, `git diff`, `git log` o `git show`, autoriza **esa regla concreta**, nunca un comodín.
- **La auditoría se enseña, no se resume:** al terminar una auditoría, pega en la respuesta el veredicto y los hallazgos **tal como los devuelve el auditor** (en cita o bloque de código). No vale un "aprobado" de cosecha propia ni un resumen que oculte matices. Si hay hallazgos, Majestad los ve **antes** de que los corrijas, no después.

## 1. Qué es este repositorio

Trabajo de **Diseño de Interfaces Web** (DIWEB, Navarro) del CFGS-DAW, realizado en parejas. Repositorio público: `github.com/RaulSalRom/Bootstrap-project`.

- Es una web estática: HTML, CSS y Bootstrap. No es una bóveda de notas ni un proyecto con backend.
- Estado actual: `index.html` es un esqueleto con un `dropdown` escrito con sintaxis Bootstrap 4 (`data-toggle="dropdown"`). Decide una versión de Bootstrap y úsala de forma coherente en todo el proyecto: no mezcles sintaxis 4 y 5.
- En este equipo hay `node`, `npm` y `python3`, pero eso no implica montar build ni dependencias: Bootstrap se carga por CDN mientras no se pida lo contrario.

## 2. El trabajo y la rúbrica

Opción elegida: **web de venta de libros**, con carrito, facturas y detalles de envío.

Requisitos:
- Usar elementos de **al menos tres plantillas/componentes diferentes de Bootstrap**.
- Aplicar contenido del tema: **selectores, propiedades de tablas, de imágenes, de texto y de contenedores**.
- **Comentar el código** y mantener el repositorio de GitHub ordenado.
- Si se hace más de una web, **cada web enlazada debe cumplir estos requisitos por separado**.

Rúbrica: preguntas del docente 20% · comentarios en código y repositorio 10% · nivel técnico (mínimo tres plantillas) 30% · cobertura del temario con CSS 30% · aspecto formal 10%.

## 3. Cómo tienes que trabajar (bucles)

Toda tarea se resuelve en un **ciclo iterativo**, nunca de un tirón:

1. **Entender** — lee el enunciado y el material ya existente antes de tocar nada.
2. **Planificar** — decide los pasos y dilo en una línea.
3. **Implementar** — haz el cambio mínimo que toca.
4. **Verificar** — comprueba de verdad, no de palabra: abre el HTML/CSS en el navegador (y revisa la consola por errores), comprueba que los componentes de Bootstrap responden y que la web se ve bien en móvil y escritorio.
5. **Auditar (cruzado)** — ejecuta la auditoría del otro agente (ver §0) sobre `git diff --cached`, **muestra su salida completa** en la respuesta y resuelve sus observaciones.
6. **Cerrar** — commit sin preguntar; **`push` solo si Majestad da permiso** (ver §5).

Repite **3→4** hasta que la verificación pase. Si tras **3 vueltas** sigues atascado, **PARA**, explica el bloqueo y pide ayuda en vez de seguir a ciegas.

**Bucle de razonamiento (ReAct):** en cada paso di *qué* vas a hacer y *por qué*, haz **una** acción, **observa** el resultado real (salida del comando, no supuesta) y decide el siguiente paso. Nunca encadenes varias acciones dando por hecho el resultado.

## 4. Convenciones de escritura

- Todo en **español**, incluidos los comentarios del código (entran en la rúbrica).
- Archivos en minúsculas y con guiones, sin espacios finales: `index.html`, `css/estilos.css`, `js/carrito.js`.
- Un commit por bloque de trabajo, nunca uno gigante.
- Renombrar con `git mv`, **nunca** `mv` (el historial depende de ello).

## 5. Git y entrega

- **Autonomía en local, permiso para publicar:** puedes crear, modificar, `git add` y **commitear sin preguntar**. Pero **antes de cada `git push` pide permiso explícito a Majestad** y espera su "sí". Sin permiso, el commit se queda en local y se avisa de que está pendiente de subir (`git status`, `git log origin/main..main`).
- **Ningún commit sin auditoría:** **todos** los commits, también los de documentación o una sola línea, se auditan **antes** con el otro agente sobre `git diff --cached`, se muestra la salida (§0) y se resuelven los hallazgos. Orden fijo: `git add` → auditar → mostrar → corregir → `git commit`. Sin excepciones por "es trivial".
- Trabaja **directamente sobre `main`** (por ahora no se usan PRs).
- **Antes de empezar y antes de empujar:** `git pull --ff-only` para no pisar cambios.
- **Antes de cada commit:** revisa `git status` y `git diff --cached` y comprueba que no entra nada prohibido.
- **Nunca** versionar: `node_modules/`, `.DS_Store`, temporales ni archivos de sistema.
- Mensajes de commit en **español coloquial** (el estilo del otro repo del ciclo, no Conventional Commits): `"carrito añadido"`, `"tabla de facturas y estilos"`, `"arreglado el dropdown"`.
- El remoto actual es `git@github.com:RaulSalRom/Bootstrap-project.git`. Si el push falla por red, comprueba primero la configuración tal cual; el truco del puerto 443 con `HostName 140.82.112.35` se usa en el repo `CFGS-DAW`, pero **aquí no está aplicado**. El commit es local hasta que el push funcione: no lo des por entregado sin `git ls-remote origin main`.

## 6. Límites

- No inventes contenido que no salga del enunciado o del material del repo: si falta, pregunta.
- No reescribas el código existente ni «mejores» su estilo sin que Majestad lo pida.
- No toques ficheros fuera de este repositorio.
- Nunca escribas secretos, tokens ni claves en el repositorio.
