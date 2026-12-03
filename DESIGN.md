# DESIGN.md — Banca- Rojo

Sistema de diseño de los materiales del curso **Inteligencia Artificial Aplicada al Sector Bancario** (Banamex × Tecnológico de Monterrey, Educación Continua), adaptado para construir una app.

> **Cómo leer este documento**
> - **[Sistema]**: valor exacto del sistema de diseño Banca- Rojo, tomado de los decks M5 S7 y S8.
> - **[Propuesta app]**: no existe en los decks. Lo derivé de los valores del sistema para que la app funcione en pantalla (botones, tablas, sliders, estados, escala web). Revísalo antes de darlo por oficial.

---

## 1. Principios

1. **Un solo acento.** El rojo es el único color de marca. Todo lo demás es tinta, grises y blanco.
2. **Esquinas rectas.** Tarjetas, cajas, tablas y bloques van sin redondeo. Solo son redondos la pastilla, el círculo y el pulgar del slider.
3. **Plano.** Sin sombras, degradados ni transparencias. La jerarquía se marca con color de fondo, tamaño y negrita.
4. **Una idea por pantalla.** Cada pantalla lleva un título que dice la idea, no el tema.
5. **Español de México, tuteo.** «Abre una conversación nueva», «Sube tu archivo». Sin emojis.

---

## 2. Colores

| Token | HEX | Uso |
|---|---|---|
| `rojo` | `#C8102E` | **[Sistema]** El único acento: botón primario, kicker, números, rótulos de caja, íconos, estado activo, pastilla JUNTOS. Texto rojo solo sobre `blanco`, `superficie` o `rojo-tinte`. |
| `rojo-tinte` | `#FDECEE` | **[Sistema]** Fondo de tarjeta destacada: pregunta, entregable, fila seleccionada, aviso. |
| `tinta` | `#1F2937` | **[Sistema]** Títulos y texto principal. Fondo de la tarjeta oscura y de la pastilla EXPLORA. |
| `gris-texto` | `#6B7280` | **[Sistema]** Descripciones, texto secundario, pie y ayudas. ⚠️ Sobre `superficie` (4.4:1) y `rojo-tinte` (4.3:1) queda justo debajo del 4.5:1 recomendado; úsalo a 14 px o más en esos fondos. |
| `gris-borde` | `#9CA3AF` | **[Sistema]** Barra lateral de la caja Prompt alternativo. **[Propuesta app]** Borde de campos de formulario. No es color de texto. |
| `gris-claro` | `#E5E7EB` | **[Sistema]** Texto secundario sobre `tinta`. **[Propuesta app]** Líneas divisorias de tablas y listas. |
| `superficie` | `#F3F4F6` | **[Sistema]** Fondo de tarjetas neutras y de la caja Prompt alternativo. **[Propuesta app]** Encabezado de tabla y botón deshabilitado. |
| `blanco` | `#FFFFFF` | **[Sistema]** Fondo general; texto sobre `rojo` y `tinta`. |
| `azul` | `#1E3A8A` | **[Sistema]** Solo en la caja Solicitud (barra lateral y rótulo). Nunca como acento general ni en enlaces. |
| `azul-tinte` | `#DBEAFE` | **[Sistema]** Fondo de la caja Solicitud. |
| `marino-portada` | `#1E2A4A` | **[Sistema]** Bloque decorativo de portada. En la app, solo en pantalla de bienvenida. |
| `marino-logo` | `#06315B` | **[Sistema]** Azul del logo Banamex (muestreado del PNG). Solo como referencia; no se usa en la interfaz. |

**Colores derivados [Propuesta app]**

| Token | HEX | Uso |
|---|---|---|
| `rojo-hover` | `#A50D26` | Botón primario al pasar el cursor o presionado (rojo 18% más oscuro). |
| `tinta-hover` | `#111827` | Botón secundario oscuro al pasar el cursor. |

**Reglas de color**

- Fondo de pantalla: `blanco`. Tarjetas: alterna `superficie` y `rojo-tinte`.
- Máximo **una** tarjeta `tinta` por fila, para el paso actual o el resultado final.
- Texto siempre en `tinta`; secundario en `gris-texto`; nunca texto en `gris-borde`.
- No uses rojo para errores: es el color de marca. Un error se marca con ícono y texto («Falta el archivo de alertas»), no solo con color.

---

## 3. Tipografía

**Familia:** `Arial, "Helvetica Neue", Helvetica, sans-serif` **[Sistema]**. No hay fuente propia que cargar. La tipografía corporativa de Banamex no es pública, por eso se usa Arial.

### 3.1 Escala de láminas [Sistema]
Tamaños en pt sobre el lienzo 16:9 de 720 × 405 pt.

| Estilo | Tamaño | Peso | Interlineado | Uso |
|---|---|---|---|---|
| `break-titulo` | 36 | 700 | 1.1 | Palabra «Break» |
| `numero` | 26 | 700 | 1.1 | Número de tarjeta, cifras grandes |
| `titulo-lamina` | 24 | 700 | 1.2 | Título de lámina |
| `portada-titulo` | 22 | 700 | 1.15 | Nombre del curso |
| `titulo-tarjeta` | 15 | 700 | 1.25 | Título dentro de tarjeta |
| `portada-subtitulo` | 15 | 400 | 1.3 | Módulo y sesión |
| `cita` | 15 | 400 itálica | 1.35 | Petición del caso entre « » |
| `etiqueta-tarjeta` | 13 | 700 | 1.25 | JUNTOS / EXPLORA en tarjeta |
| `cuerpo` | 11.5 | 400 | 1.35 | Texto de caja |
| `descripcion` | 11 | 400 | 1.35 | Descripción de tarjeta |
| `portada-fecha` | 11 | 400 | 1.3 | Mes y año |
| `paso` | 10.5 | 400 | 1.35 | Instrucción de paso |
| `prompt` | 10 | 400 | 1.35 | Cuerpo del prompt CREA |
| `kicker` | 9 | 700 | 1.3 | Sección sobre el título |
| `pastilla` | 9 | 700 | 1 | Texto de pastilla |
| `etiqueta-caja` | 8 | 700, mayúsculas, +0.02em | 1.3 | Rótulos SOLICITUD, PROMPT ALTERNATIVO |
| `pie` | 7.5 | 400 | 1.3 | Pie de lámina |

### 3.2 Escala para la app [Propuesta app]
La escala de láminas es demasiado pequeña para leerla en pantalla. Conservé las proporciones y la llevé a mínimo 12 px.

| Token | Tamaño | Peso | Interlineado | Uso | Equivale a |
|---|---|---|---|---|---|
| `text-display` | 40px | 700 | 1.1 | Pantalla de bienvenida, cifra héroe | `break-titulo` |
| `text-h1` | 28px | 700 | 1.2 | Título de pantalla | `titulo-lamina` |
| `text-number` | 28px | 700 | 1.1 | Número de tarjeta, KPI | `numero` |
| `text-h2` | 20px | 700 | 1.25 | Título de tarjeta o sección | `titulo-tarjeta` |
| `text-quote` | 18px | 400 itálica | 1.4 | Cita o petición | `cita` |
| `text-body` | 16px | 400 | 1.5 | Texto general | `cuerpo` |
| `text-body-strong` | 16px | 700 | 1.5 | Preguntas, énfasis | `cuerpo` negrita |
| `text-small` | 14px | 400 | 1.45 | Descripción, ayuda, celdas de tabla | `descripcion` |
| `text-mono` | 14px | 400 | 1.5 | Prompts (puede ir en Arial o en monoespaciada) | `prompt` |
| `text-kicker` | 12px | 700 | 1.3 | Sección sobre el título, en `rojo` | `kicker` |
| `text-label` | 12px | 700, mayúsculas, +0.04em | 1.3 | Rótulos de caja, encabezados de tabla, pastillas | `etiqueta-caja` |
| `text-caption` | 12px | 400 | 1.4 | Pie, fuente de datos | `pie` |

**Reglas:** títulos como oración con mayúscula inicial; rótulos en MAYÚSCULAS; jerarquía con tamaño y peso, nunca con un color nuevo.

---

## 4. Espaciado

### 4.1 Láminas [Sistema] (pt)

| Token | Valor | Uso |
|---|---|---|
| `space-barra` | 4 | Ancho de la barra lateral de las cajas |
| `space-hueco` | 12 | Separación horizontal entre tarjetas |
| `space-fila` | 14 | Separación vertical entre filas |
| `space-relleno` | 18 | Relleno interior de tarjeta |
| `space-margen` | 32 | Margen lateral de lámina |

### 4.2 App [Propuesta app] (px, base 4)

| Token | Valor | Uso |
|---|---|---|
| `space-1` | 4px | Barra lateral, separación ícono-texto mínima |
| `space-2` | 8px | Separación dentro de botones y pastillas |
| `space-3` | 12px | Hueco entre tarjetas (= `space-hueco`) |
| `space-4` | 16px | Separación entre filas, relleno de celdas |
| `space-5` | 20px | Relleno de tarjeta (≈ `space-relleno`) |
| `space-6` | 24px | Separación entre bloques |
| `space-8` | 32px | Margen lateral de pantalla (= `space-margen`) |
| `space-12` | 48px | Separación entre secciones grandes |

Ancho máximo de contenido: **1120px**, centrado.

---

## 5. Bordes y radios

| Token | Valor | Uso |
|---|---|---|
| `radius-ninguno` | 0 | **[Sistema]** Tarjetas, cajas, bloques, tablas, campos, botones rectangulares |
| `radius-pastilla` | 9999px (en lámina: 11 pt) | **[Sistema]** Pastillas JUNTOS / EXPLORA / EQUIPO, chips de estado |
| `radius-circulo` | 50% | **[Sistema]** Círculo de paso numerado, círculo de break, pulgar del slider |

**Bordes**

- **[Sistema]** El acento de la caja es una **barra lateral de 4 px**: `azul` en Solicitud, `gris-borde` en Prompt alternativo. Solo en esas dos cajas.
- **[Sistema]** El círculo de paso lleva un borde de **1.25 pt** en `rojo`.
- **[Propuesta app]** Campos de formulario: borde 1px `gris-borde`; con foco, 2px `tinta`.
- **[Propuesta app]** Divisores de tabla y lista: 1px `gris-claro`.
- **[Propuesta app]** Anillo de foco en todo elemento interactivo: `outline: 2px solid #1F2937; outline-offset: 2px`.

---

## 6. Sombras

**[Sistema] Ninguna.** El sistema es plano: no hay sombras en tarjetas, botones, modales ni menús.

- Para separar capas usa color de fondo (`superficie` sobre `blanco`) o un borde de 1px `gris-claro`.
- **[Propuesta app]** Única excepción, si la app tiene menús flotantes o modales: un borde de 1px `gris-borde` en lugar de sombra.

---

## 7. Componentes

### 7.1 Botones [Propuesta app]
Los decks no tienen botones. Los derivé de la pastilla y de las tarjetas.

| Variante | Fondo | Texto | Borde | Uso |
|---|---|---|---|---|
| **Primario** | `rojo` | `blanco` | — | Una sola acción principal por pantalla: «Analizar», «Generar dictamen» |
| **Secundario** | `tinta` | `blanco` | — | Acción fuerte que no es la principal: «Explorar» |
| **Contorno** | `blanco` | `tinta` | 1px `tinta` | Acciones neutras: «Cancelar», «Descargar» |
| **Texto** | transparente | `rojo` | — | Acciones menores dentro de tarjetas: «Ver detalle» |

- Tamaño: alto **40px**, relleno horizontal **16px**, `text-label` (12px, 700, mayúsculas) o `text-body-strong` en botones grandes.
- Forma: rectangular (`radius-ninguno`) en formularios y barras de acción; **pastilla** (`radius-pastilla`) solo para filtros y chips de modo.
- Ícono opcional a la izquierda, 16px, en `blanco` sobre fondos oscuros.
- Estados: hover → `rojo-hover` / `tinta-hover`; foco → anillo `tinta` 2px; deshabilitado → fondo `superficie`, texto `gris-texto`, sin cursor.
- Contraste: blanco sobre `rojo` 5.9:1 ✔; blanco sobre `tinta` 14.7:1 ✔.

### 7.2 Tarjetas [Sistema, adaptado]

**Tarjeta numerada** (rutas, pasos, pendientes)

- Fondo `superficie` o `rojo-tinte`, alternados; esquinas rectas; relleno `space-5`.
- Número en `text-number` `rojo` → título `text-h2` `tinta` → descripción `text-small` `gris-texto`.
- Filas de 3 o 4 tarjetas de igual ancho, separadas `space-3`.
- **Variante oscura:** fondo `tinta`, número y título en `blanco`, descripción en `gris-claro`. Una por fila como máximo.
- **Variante cifra / KPI:** rótulo `text-label` `rojo` arriba («CASO 1 · LAURA MÉNDEZ»), cifra en `text-number` `tinta`, descripción debajo.

**Tarjeta de concepto** (ficha del caso, modo de trabajo)

- Ícono rojo de 28–32px a la izquierda, rótulo `text-label` `rojo`, texto `text-body` o `text-small`.
- DE y ARCHIVOS en `superficie`; ENTREGABLE en `rojo-tinte`.

**Pregunta para el grupo / aviso**

- Fondo `rojo-tinte`, ícono `foco` + rótulo `text-label` `rojo`, pregunta en `text-body-strong`.

**Caja Solicitud / Prompt** (para mostrar texto que el usuario escribe y el prompt generado)

- Solicitud: fondo `azul-tinte`, barra izquierda 4px `azul`, rótulo `text-label` `azul`.
- Prompt: fondo `superficie`, barra izquierda 4px `gris-borde`, rótulo `text-label` `gris-texto`, cuerpo `text-mono`; cada letra CREA en negrita al inicio de su párrafo.

**Reglas para todas las tarjetas:** sin sombra, sin borde, sin redondeo; la tarjeta completa puede ser clicable con hover que oscurece el fondo un paso (`superficie` → `gris-claro`).

### 7.3 Tablas [Propuesta app]
Los decks no tienen tablas como componente; esta propuesta sigue la lógica plana del sistema.

- Contenedor sin borde exterior ni redondeo; ancho completo del contenido.
- **Encabezado:** fondo `superficie`, texto `text-label` (12px, 700, mayúsculas) en `tinta`, relleno 12px × 16px.
- **Filas:** fondo `blanco`, texto `text-small` (14px) en `tinta`, alto mínimo 48px, divisor inferior 1px `gris-claro`.
- **Números:** alineados a la derecha, con `font-variant-numeric: tabular-nums`; montos con formato `$8,579.00`.
- **Fila destacada o seleccionada:** fondo `rojo-tinte`.
- **Hover:** fondo `superficie`.
- **Estado en celda:** chip pastilla con texto (nunca solo color): «PROPONER», «SOLICITAR INFO», «DESCARTAR». Primario en `rojo`/`blanco`, neutro en `superficie`/`tinta`.
- **Columna clave** (nombre, folio): `text-body-strong`.
- Sin rayado cebra por defecto; si la tabla tiene más de 12 filas, alterna `blanco` y `superficie`.

### 7.4 Sliders [Propuesta app]

- **Riel:** alto 4px, color `gris-texto` (4.8:1 sobre blanco, visible), esquinas rectas.
- **Tramo seleccionado:** alto 4px, `rojo`.
- **Pulgar:** círculo de 20px (`radius-circulo`), fondo `blanco`, borde 2px `rojo`. Con foco: anillo `tinta` 2px. Al arrastrar: relleno `rojo`.
- **Etiqueta:** arriba a la izquierda en `text-label` `tinta`; valor actual arriba a la derecha en `text-body-strong` `rojo`.
- **Mínimo y máximo:** debajo, en `text-caption` `gris-texto`.
- **Marcas de paso** (opcional): círculos de 6px en `gris-borde`.
- Ejemplo: «DÍAS DE PLAZO» · valor «45» · rango 0 a 60.

### 7.5 Otros elementos del sistema [Sistema]

- **Kicker + título:** kicker `rojo` sobre el título `tinta`, a la izquierda.
- **Pastilla de modo:** alto 22pt (en app, 28px), `radius-pastilla`, ícono blanco de 12pt + texto `pastilla`. JUNTOS en `rojo`; EXPLORA y EQUIPO en `tinta`.
- **Paso numerado:** círculo de 24pt con borde `rojo` 1.25pt, número `rojo` en negrita, instrucción a la derecha.
- **Pie:** cuadro `rojo` de 6pt + texto en `gris-texto`.

---

## 8. Iconografía y logos

- **Íconos:** sólidos (relleno, sin trazo), en `rojo` sobre fondos claros y en `blanco` sobre `rojo` o `tinta`. Un ícono por tarjeta, con función, nunca decorativo.
- **Tamaños en app [Propuesta app]:** 16px en botones, 20px en listas, 28–32px en tarjetas.
- El sistema trae 26 íconos PNG (persona, carpeta, documento Word, equipo, buscar, foco, imagen, tabla, arroba, pluma, varita, lista numerada, conversación, robot, reloj, mazo, escudo, billete, soporte, gráfica, renovar, checklist, taza y versiones blancas). Para la app conviene usar una librería SVG de íconos sólidos del mismo estilo; no mezcles íconos de línea.
- **Logos:** Banamex y Tecnológico de Monterrey · Educación Continua, juntos, en ese orden, solo sobre `blanco`. No los recolores ni los pongas sobre rojo.

---

## 9. Tokens listos para código

```css
:root {
  /* Color [Sistema] */
  --rojo: #C8102E;
  --rojo-tinte: #FDECEE;
  --tinta: #1F2937;
  --gris-texto: #6B7280;
  --gris-borde: #9CA3AF;
  --gris-claro: #E5E7EB;
  --superficie: #F3F4F6;
  --blanco: #FFFFFF;
  --azul: #1E3A8A;
  --azul-tinte: #DBEAFE;
  --marino-portada: #1E2A4A;
  --marino-logo: #06315B;

  /* Color [Propuesta app] */
  --rojo-hover: #A50D26;
  --tinta-hover: #111827;

  /* Tipografía */
  --font-sans: Arial, "Helvetica Neue", Helvetica, sans-serif;
  --text-display: 40px;
  --text-h1: 28px;
  --text-number: 28px;
  --text-h2: 20px;
  --text-quote: 18px;
  --text-body: 16px;
  --text-small: 14px;
  --text-label: 12px;
  --text-caption: 12px;

  /* Espaciado [Propuesta app] */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;

  /* Radios [Sistema] */
  --radius-ninguno: 0;
  --radius-pastilla: 9999px;
  --radius-circulo: 50%;

  /* Sombras [Sistema]: ninguna */
  --shadow: none;

  /* Foco [Propuesta app] */
  --focus-ring: 2px solid var(--tinta);
}
```

---

## 10. Lo que NO se hace

- No agregar colores de acento nuevos (morados, verdes, degradados).
- No redondear tarjetas, tablas ni botones rectangulares.
- No usar sombras.
- No usar `azul` fuera de la caja Solicitud.
- No indicar estados solo con color: siempre con texto o ícono.
- No usar emojis.
- No poner datos reales de clientes del banco: nombres, folios y montos ficticios.
