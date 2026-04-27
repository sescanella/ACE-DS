# ACE Coatings · Design System

Sistema de diseño de **ACE Coatings** — marca premium chilena de revestimientos industriales. Referentes de marca: **Porsche, Vacheron Constantin**.

> Reglas de oro:
> — **Cada elemento debe ganarse su lugar.** Si no comunica algo específico, sobra.
> — **El silencio es un componente.** El espacio en blanco no es vacío, es respiración.
> — **Tipografía antes que imagen.** ACE retrata el oficio, no el producto.

---

## Estructura del kit

```
ace-design-system/
├── tokens.css          → variables canónicas (paleta, tipografía, espaciado)
├── components.css      → clases reutilizables (.ace-table, .ace-callout, etc.)
├── logo/               → 12 SVG del logo (primary, mono, reverse, isotipo)
├── icons/              → 30 SVG de íconos (cert, prop, app, sec, layer, ui)
├── examples/           → piezas signature aplicando todo el DS
│   ├── tds.html + tds.css           → ficha técnica A4 4 páginas
│   └── linkedin.html + linkedin.css → carousel LinkedIn 1080×1080 6 slides
└── README.md           → este archivo
```

**Importar en cualquier pieza nueva:**
```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
```

---

## Paleta — uso real, no decorativo

| Color | Hex | Uso |
|---|---|---|
| **Rojo ACE** | `#C3101D` | Firma · acentos críticos · **máximo 10% del área** |
| **Verde petróleo** | `#18383D` | Atmósfera · backgrounds editoriales · titulares |
| **Beige** | `#EDE1D1` | Tipografía sobre verde · papel premium |
| **Bronce** | `#8B6F47` | Eyebrows · normas · etiquetas técnicas |
| **Paper** | `#F5F4F0` | Background editorial cálido |
| **Tinta** | `#0F0E0C` | Texto principal |

### Reglas estrictas
- **El rojo NUNCA** se usa en nombres de productos, gráficos decorativos o áreas extensas. Solo señalética y acentos.
- **El verde petróleo** es el color de la voz editorial — úsalo cuando la pieza necesita "decir algo importante".
- **El beige** es el blanco de ACE — más cálido, menos clínico que el blanco puro.
- En gráficos, **solo un elemento en rojo** (el protagonista). El resto en grises desaturados.

---

## Tipografía — tres voces, dos pesos

| Familia | Voz | Uso |
|---|---|---|
| **Fraunces** (variable) | Voz de marca | Titulares, números editoriales, leads |
| **IBM Plex Sans** | Voz de trabajo | Cuerpo, UI, listas |
| **IBM Plex Mono** | Voz de laboratorio | Códigos de producto, valores técnicos, eyebrows |

**Solo dos pesos:** Regular 400 y Medium 500. **Nunca** Bold 700, nunca Black.

### Sentence case en todos los titulares
- ✅ `Cuando la línea de producción no puede parar.`
- ❌ `Cuando La Línea De Producción No Puede Parar.`
- ❌ `CUANDO LA LÍNEA DE PRODUCCIÓN NO PUEDE PARAR`

**Excepción:** los eyebrows en Plex Mono van en UPPERCASE con tracking generoso.

### Escala
```
display     64px    — solo hero, una vez por pieza
h1          40px    — titular principal
h2          28px    — sección
h3          20px    — subsección
lead        16px    — párrafo introductorio (serif)
body        14px    — cuerpo (sans)
small       12px    — notas, footnotes
eyebrow     11px    — pre-titular (mono uppercase)
code        13px    — códigos de producto (mono)
```

---

## Cuándo usar cada componente

### `.ace-eyebrow` — pre-titular
Antes de cada h1/h2 en piezas técnicas. Numera secciones (`01 · DESCRIPCIÓN`, `02 · COMPOSICIÓN`).

### `.ace-stat` — cifra editorial
Cuando un número merece protagonismo. Para hero shots de propuestas, casos de estudio, hitos. **No** para listas de datos — para eso usa `.ace-table`.

### `.ace-table` — tabla técnica
Datos densos, jerarquizados. Headers Plex Mono uppercase sobre beige. Valores Plex Mono alineados a la derecha. Normas en bronce. **Sin zebra striping.**

### `.ace-callout` — nota técnica
Información que necesita destacarse del flujo: advertencias, condiciones especiales, observaciones del laboratorio. Barra lateral en verde (default), rojo (alerta) o bronce (acento).

### `.ace-layer-stack` — diagrama de capas
**Componente clave de ACE.** Vista en sección de un sistema. **Las alturas de los bloques son proporcionales a los espesores reales.** Si una capa es 0,2 mm y otra es 2,0 mm, el bloque es 10× más alto.

### `.ace-cert` — sello de certificación
Listas de normas que cumple un producto/sistema. Barra roja vertical + "CUMPLE" en bronce + código de norma en verde.

### `.ace-list-dash` — lista con guion
Solo para enumeraciones cortas (3-6 items). Guion rojo como viñeta. **No usar bullets redondos.**

---

## Naming — arquitectura de marca de 3 niveles

```
NIVEL 1 — Productos químicos     PU-100 · SOLUFLEX · ACEHARD · ACE FOAM-1K
                                  (los compuestos · prefijo ACE opcional)

NIVEL 2 — Sistemas               Sistema TS-03 · WS-02 · FL-01
                                  (combinación de productos por capas — lo que ACE vende)

NIVEL 3 — Soluciones             ACE totalShield · ACE waterShield · ACE floor
                                  (familias paraguas — prefijo ACE siempre)
```

### Tratamiento de soluciones (doble modo)

**Modo técnico** (TDS, tablas, propuestas):
```html
Solución ACE totalShield
```
"ACE" al 100% peso, Plex Sans.

**Modo editorial** (titulares Fraunces grandes):
```html
Solución <span class="ace-att">ACE</span> totalShield
```
"ACE" atenuado al 50% opacity, hereda Fraunces.

---

## Carruseles de LinkedIn — narrativa probada

Estructura de 6 slides que funciona para casos de estudio:

```
01 · Hero          background verde petróleo · Fraunces grande · hook editorial
02 · Problema      background paper · 3 cifras destacadas · contexto
03 · Solución      background paper · diagrama de capas + nota técnica
04 · Datos         background paper · tabla mini con resultados
05 · Cifra         background verde petróleo · número Fraunces gigante
06 · Cierre        background paper · CTA con dos puntos de contacto
```

**Reglas para LinkedIn:**
- **Solo 2 slides en verde petróleo** (1 y 5). Más se vuelve agresivo.
- **Una cifra editorial por carousel**, no varias. La slide 5 es la que se captura y comparte.
- **Sin imágenes ni renders** mientras no se tenga material a la altura del DS. Tipografía sostiene la marca sola.
- **Ratio 1:1 (1080×1080)**, no 4:5. Funciona como feed y como PDF compartible.

Ver `examples/linkedin.html` y `examples/linkedin.css` para el código completo.

---

## Lo que **NO** hace ACE

- ❌ Stock photo de manager con casco sonriendo
- ❌ Renders 3D fotorrealistas con reflejos plásticos (los renders son **diagramáticos isométricos**)
- ❌ Composiciones saturadas con texto encima
- ❌ Tarros de pintura como producto en blanco
- ❌ Bullets redondos · usar guion rojo
- ❌ Bold 700 · solo Regular 400 y Medium 500
- ❌ Title Case · siempre sentence case
- ❌ Iconos de stock (Material Icons, FontAwesome, emojis) · usar los 30 SVG del kit
- ❌ Esquinas redondeadas en iconos · siempre vivas (linejoin miter)
- ❌ Color como decoración · color como semántica

---

## Iconografía — 30 íconos en 6 familias

```
cert-*    (4)   shield · document · mark · report
prop-*    (8)   chemical · abrasion · uv · temperature · waterproof · flex · hardness · curing
app-*     (4)   roller · brush · spray · trowel
sec-*     (5)   mining · infrastructure · water · industrial · marine
layer-*   (3)   primer · middle · system
ui-*      (6)   download · arrow-right · check · alert · info · pin
```

**Características técnicas:**
- Stroke 1.5 px uniforme
- Esquinas vivas (`linejoin: miter`, `linecap: square`)
- Grilla 24×24 px con padding 2 px
- `fill="none"` siempre
- Color heredado vía `currentColor`

---

## Espaciado — unidad atómica 4 px

Tres niveles de silencio:
- **SP-5 / 32 px** — entre subbloques
- **SP-7 / 64 px** — entre bloques
- **SP-8 / 96 px** — cambio de sección

**Cuerpo de texto en 5-6 columnas** (60-75 caracteres por línea). **Nunca** full width.

---

## Para Claude Design

Cuando se cree una pieza nueva en este DS:

1. **Importar tokens.css y components.css** automáticamente.
2. **Aplicar las clases canónicas** (`.ace-h1`, `.ace-eyebrow`, `.ace-table`, etc.) en lugar de inventar nuevas.
3. **Para piezas signature** (TDS, dossier, propuesta), usar A4 con márgenes 20/18 mm y la estructura de páginas del ejemplo en `examples/tds.html`.
4. **Para social** (LinkedIn, Instagram), seguir la narrativa de 6 slides documentada arriba y usar `examples/linkedin.html` como referencia.
5. **Si el contexto pide algo nuevo** que no está en components.css, derivarlo de los tokens — no inventar paletas, tipografías ni escalas paralelas.

---

© ACE Coatings · Industrial coating systems
