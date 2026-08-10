# CLAUDE.md — REVOLUTIVA.TRAVEL

## Qué es este proyecto

**REVOLUTIVA.TRAVEL** es un marketplace curado de experiencias, hospedajes y operadores regenerativos. Es una iniciativa de la **IGTR (Iniciativa Global de Turismo Regenerativo)** con sede en `turismoregenerativo.org`.

Tagline: *"Viajes que regeneran relaciones: contigo, con las comunidades y con la naturaleza."*

El proyecto está implementado como una **Single Page Application en un solo archivo HTML** (`revolutiva-travel.html`) con JavaScript vanilla. No hay framework, no hay build step, no hay dependencias instaladas.

---

## Estructura del proyecto

```
Revolutiva Travel/
├── revolutiva-travel.html      ← toda la app: HTML + CSS + JS + datos
├── CLAUDE.md                   ← este archivo
├── Once/                       ← imágenes de Once Journeys (Oaxaca)
├── Yachaqs/                    ← imágenes de La Tierra de los Yachaqs (Perú)
├── Llama Trek/                 ← imágenes del Llama Trek Olleros-Chavín
├── Malinali/                   ← imágenes de Malinali Travel (México)
├── Cerro Guido/                ← imágenes de Estancia Cerro Guido (Patagonia)
├── KodKod/                     ← imágenes de KodKod Lodge
├── La Baita/                   ← imágenes de La Baita Lodge
├── Amalurra/                   ← imágenes de Amalurra (País Vasco)
├── Selva Bananito/             ← imágenes de Selva Bananito (Costa Rica)
└── Nueva carpeta/              ← imágenes adicionales / WIP
```

Las imágenes sueltas en la raíz son copias de trabajo; las canónicas están en sus subcarpetas.

---

## Arquitectura del archivo HTML

El archivo `revolutiva-travel.html` tiene tres bloques principales:

### 1. CSS (`<style>`)
Variables CSS en `:root` definen todos los tokens de diseño:
- `--forest` / `--forest-2`: verde bosque (primario)
- `--terra` / `--terra-soft`: terracota (acento)
- `--moss`: musgo (secundario)
- `--bg` / `--bg-2`: crema cálido (fondos)
- `--ink` / `--ink-soft`: verde tinta oscuro (texto)
- `--gold`, `--amber`, `--red`, `--green-ok`: estados semáforo

Tipografía: **Fraunces** (serif, para títulos y quotes) + **Inter** (sans-serif, para cuerpo y UI).

### 2. HTML estático
- `<header class="nav">`: barra de navegación sticky
- `<main id="app">`: contenedor SPA — todo el contenido se inyecta aquí
- `<footer>`: pie de página con links a secciones
- `<div class="toast">`: notificaciones temporales

### 3. JavaScript (`<script>`)
La app completa vive en el bloque `<script>` al final del body.

**Función central de navegación:**
```js
go('nombre-de-vista')  // renderiza la vista correspondiente en #app
```

Las vistas disponibles son:
- `home` — página principal con hero, grid de categorías, listados destacados
- `explore` — buscador/filtrador de todos los listados
- `cat-experiencia` — categoría de experiencias y peregrinaciones
- `cat-hospedaje` — categoría de hospedajes
- `cat-guiado` — categoría de operadores guiados
- `principios` — Principios IGTR y las 3 relaciones
- `niveles` — Los 3 niveles evolutivos de un proyecto
- `indicadores` — Las 5 dimensiones R
- `mentoria` — Mentoría IGTR + modelo comercial
- `postular` — Formulario de postulación de proyectos
- `detalle-{id}` — Vista de detalle de un listing (ej. `detalle-e1`)

---

## Conceptos clave del negocio

### Las 3 relaciones (base filosófica)
Todo listing se clasifica por su relación principal:
- `conmigo` — Reconexión personal
- `comunidad` — Comunidad y economía local
- `naturaleza` — Regeneración de la naturaleza
- `integral` — Las 3 relaciones juntas (máxima integración)

### Las 5 dimensiones R
Cada listing es evaluado en 5 dimensiones con estado `inicial | desarrollo | enraizado`:

| Código | Nombre | Pregunta clave |
|--------|--------|----------------|
| R1 | Reconexión personal | ¿Qué cambia o se despierta en el viajero? |
| R2 | Relaciones comunitarias | ¿A quién fortalece esta experiencia en el territorio? |
| R3 | Regeneración de naturaleza | ¿Qué sistema natural cuida o mejora? |
| R4 | Ritmos del lugar | ¿Cuándo y cómo es sano visitar este lugar? |
| R5 | Reciprocidad y evolución | ¿Qué devuelve el proyecto y cómo evoluciona? |

### Niveles evolutivos de un proyecto
- **Nivel 1 — En incubación** (terracota): proyecto nuevo, en desarrollo inicial
- **Nivel 2 — En transición** (ámbar): avanzando, con compromisos parciales
- **Nivel 3 — Enraizado** (verde): compromisos maduros y evidencia sólida

---

## Listados actuales en DATA

### Experiencias (`cat: "experiencia"`)

| id | Nombre | País | Territorio | Nivel R |
|----|--------|------|-----------|---------|
| e1 | Once · Viaje de mujeres por Oaxaca | México | Oaxaca | 3 |
| e2 | La Tierra de los Yachaqs · Valle Sagrado | Perú | Valle Sagrado, Cusco | 3 |
| e3 | Llama Trek Olleros–Chavín · Camino al templo | Perú | Cordillera Blanca, Áncash | 2 |
| e4 | Malinali · Viaje biocultural por México | México | Territorios bioculturales | 3 |

### Hospedajes (`cat: "hospedaje"`)

| id | Nombre | País | Territorio | Nivel R |
|----|--------|------|-----------|---------|
| h1 | Estancia Cerro Guido | Chile | Torres del Paine, Patagonia | 3 |
| h2+ | KodKod Lodge | — | — | — |
| h3+ | La Baita | — | — | — |
| h4+ | Amalurra | España | País Vasco | — |
| h5+ | Selva Bananito | Costa Rica | Caribe sur | — |

### Operadores Guiados (`cat: "guiado"`)
Por definir / en construcción.

---

## Cómo trabajar en este proyecto

### Editar contenido de un listing
Los datos viven en el array `DATA` dentro del `<script>`. Cada objeto tiene:
```js
{
  id, cat, nombre, pais, territorio, anfitrion,
  desc, historia, vocacion,
  tipos,          // array de TIPOS_EXP
  rel,            // "conmigo" | "comunidad" | "naturaleza" | "integral"
  duracion, esfuerzo, grupo, precio, modalidadPrecio,
  idiomas, capacidad, temporadas, calendario, viajero,
  nivel,          // 1 | 2 | 3
  R: {R1, R2, R3, R4, R5},  // "inicial" | "desarrollo" | "enraizado"
  vivira, aprendera,
  r_conmigo, r_comunidad, r_naturaleza,
  ritmo, saberAntes, reciprocidad,
  evidencias,     // array de strings (pruebas verificables)
  rDestacados,    // array de códigos R a destacar en la card
  foto,           // path relativo a imagen de portada
  galeria         // array de paths a imágenes de galería
}
```

### Agregar un nuevo listing
1. Preparar las imágenes en una subcarpeta con el nombre del proyecto
2. Agregar un objeto al array `DATA` con `id` único (ej. `e5`, `h6`, `g1`)
3. Probar en el browser abriendo el HTML directamente

### Agregar una nueva vista/página
1. Crear una función `render_NombreVista()` que retorne HTML string
2. Registrar en el `switch` dentro de la función `go()`
3. Agregar el link en el `<nav>` y el footer si corresponde

### Imágenes
- Paths relativos al archivo HTML: `./carpeta/imagen.jpg`
- Formatos soportados: `.jpg`, `.avif`, `.png`
- Las fotos de portada se usan en `aspect-ratio: 4/3` (cards) y como hero de detalle

---

## Convenciones de diseño

- **No usar colores hardcoded** — siempre usar variables CSS (`var(--forest)`, etc.)
- **Clases utilitarias disponibles**: `.wrap`, `.eyebrow`, `.lead`, `.muted`, `.center`, `.serif-it`
- **Botones**: `.btn .btn-primary` | `.btn .btn-terra` | `.btn .btn-ghost` + modificadores `.btn-sm`, `.btn-block`
- **Animaciones de entrada**: agregar clase `.reveal` al elemento; el JS lo convierte en `.reveal.in` al entrar al viewport
- **Toast notifications**: `showToast("mensaje")` para notificaciones temporales

---

## Repositorio GitHub

- **URL**: https://github.com/martinaraneda-creator/Revolutiva-.git
- **Rama principal**: `main`

---

## Contexto de la IGTR

La **Iniciativa Global de Turismo Regenerativo (IGTR)** es la organización detrás de REVOLUTIVA.TRAVEL. Su misión es promover el turismo que va más allá de la sostenibilidad hacia la regeneración activa de las tres relaciones fundamentales: la relación con uno mismo, con las comunidades y con la naturaleza.

Sitio web: [turismoregenerativo.org](https://turismoregenerativo.org/)
