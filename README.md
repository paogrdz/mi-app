# Calculadora de iniciativas: VPN, TIR y payback

Herramienta para presentar iniciativas a la dirección. Calcula el valor presente neto (VPN), la tasa interna de retorno (TIR) y el periodo de recuperación (payback), prueba la sensibilidad de los flujos a −20% y +20% y resume todo en un semáforo.

Viene cargada con una iniciativa **ficticia**: automatizar reportes con IA.

## Cómo la abro

1. Abre la carpeta `calculadora-iniciativas`.
2. Da doble clic en `index.html`. Se abre en tu navegador (Chrome, Edge o Firefox).

No hay que instalar nada. Los cálculos se hacen en tu navegador, sin internet. Solo el panel «Consultor estratégico» necesita conexión: envía datos a la API de Claude únicamente cuando presionas «Pedir análisis».

## Qué captura

| Dato | Valor inicial | Notas |
|---|---|---|
| Inversión inicial | $600,000 | Se escribe en positivo; la app la trata como salida en el año 0. |
| Tasa de descuento | 12% | Deslizador de 0% a 40%, o escríbela en la casilla (hasta 100%). |
| Horizonte | 5 años | De 1 a 15 años. Al ampliarlo, los años nuevos copian el último flujo. |
| Flujos netos | 150,000 · 280,000 · 320,000 · 320,000 · 320,000 | Uno por año. Pueden ser negativos. |

El botón **Restablecer valores** regresa a estos datos.

## Qué entrega

- **VPN**: valor que la iniciativa crea hoy, después de pagar la inversión y el costo del dinero.
- **TIR**: rendimiento anual del proyecto; se compara contra la tasa de descuento.
- **Payback simple y descontado**: años para recuperar la inversión, con flujos sin descontar y descontados.
- **Sensibilidad**: los tres escenarios (−20%, base, +20%), con VPN, TIR y payback de cada uno.
- **Semáforo**:
  1. **Rojo** si el VPN es negativo (o cero).
  2. **Amarillo** si el VPN es positivo pero con flujos 20% menores se vuelve negativo.
  3. **Verde** si el VPN es positivo y la TIR supera la tasa de descuento.
  4. **Amarillo (revisar)** en cualquier otro caso, por ejemplo si la TIR no tiene un valor único.

  Las reglas se revisan en ese orden. El amarillo va antes que el verde a propósito: con flujos normales, un VPN positivo casi siempre trae una TIR mayor que la tasa, así que si el verde se revisara primero el amarillo casi nunca aparecería.

## Botón «Copiar para mi consultor»

Arma un texto con tres partes y lo copia al portapapeles:

1. **La instrucción del consultor**: le pide a Claude que actúe como consultor estratégico senior que habla con directores no financieros y entregue 3 hallazgos, 2 riesgos y 3 preguntas para la dirección. Debe usar solo las cifras recibidas, declarar sus supuestos y decir cuándo falta información. La respuesta va en viñetas, en español de negocios de México, con un máximo de 200 palabras, y cierra con «Validar con las cifras de la app».
2. **Los supuestos actuales**: nombre, inversión, tasa, horizonte y flujo de cada año.
3. **Los resultados**: VPN, TIR, payback, semáforo con su motivo, sensibilidad de −20% y +20% y las reglas del semáforo.

Al copiar aparece el aviso «Copiado, pégalo en Claude». Abre una conversación nueva en Claude y pega el texto con Ctrl+V.

- Si faltan datos, el botón no copia y te pide completarlos.
- Si tu navegador no deja copiar automáticamente, aparece el texto seleccionado debajo del título para que lo copies con Ctrl+C.

**Cambiar la instrucción del consultor:** abre `index.html` en un editor de texto, busca `INSTRUCCION_CONSULTOR` y reemplaza el texto entre las comillas invertidas (`` ` ``). Guarda y recarga la página.

## Panel «Consultor estratégico» (Paso 5)

El consultor responde dentro de la app. El panel envía a la API de Claude la instrucción del consultor más los supuestos y resultados que ves en pantalla, y muestra la respuesta ahí mismo.

1. Pega tu clave de API de Claude en el campo «Clave de API de Claude». Lo que escribes se oculta.
2. Presiona **Pedir análisis**. Suele tardar entre 10 y 40 segundos.
3. Lee el análisis en el recuadro de la derecha. Debajo aparece qué modelo lo generó, a qué hora y cuántos tokens usó.

Si la llamada falla, el panel explica el motivo: clave no válida, sin permiso, modelo no encontrado, límite de uso o saldo, servicio saturado, sin conexión o tiempo agotado.

**Cambiar el modelo:** abre `index.html` en un editor de texto. En las primeras líneas está `const MODELO_CLAUDE = "claude-opus-5-5";`. Cambia el texto entre comillas, guarda y recarga.

Para este panel sí necesitas internet. El resto de la app sigue funcionando sin conexión.

Cómo se maneja la clave: ver la sección [Seguridad](#seguridad).

## Resultado con los valores iniciales

| Indicador | Base | −20% | +20% |
|---|---:|---:|---:|
| VPN | $369,854.92 | $175,883.93 | $563,825.90 |
| TIR | 31.90% | 22.01% | 40.97% |
| Payback simple | 2.53 años | — | — |
| Payback descontado | 3.07 años | — | — |
| Semáforo | **Verde** | | |

Lectura: la iniciativa crea unos $370 mil de valor, rinde casi 32% anual contra un 12% exigido y sigue siendo rentable aunque los ahorros salgan 20% por debajo de lo previsto.

## Cómo verifico los cálculos

La sección **Paso 4 · Cómo verifico los cálculos** de la app muestra, con los datos que tengas capturados, el flujo, el factor de descuento, el valor presente y los acumulados de cada año. Con eso puedes rehacer cada número.

### 1. VPN a mano

Fórmula: `VPN = −Inversión + Σ Flujo_t ÷ (1 + r)^t`

| Año | Flujo | Factor 1 ÷ 1.12^t | Valor presente | Acumulado simple | Acumulado descontado |
|---:|---:|---:|---:|---:|---:|
| 0 | −600,000.00 | 1.000000 | −600,000.00 | −600,000 | −600,000.00 |
| 1 | 150,000.00 | 0.892857 | 133,928.57 | −450,000 | −466,071.43 |
| 2 | 280,000.00 | 0.797194 | 223,214.29 | −170,000 | −242,857.14 |
| 3 | 320,000.00 | 0.711780 | 227,769.68 | 150,000 | −15,087.46 |
| 4 | 320,000.00 | 0.635518 | 203,365.79 | 470,000 | 188,278.32 |
| 5 | 320,000.00 | 0.567427 | 181,576.59 | 790,000 | **369,854.92** |

El último acumulado descontado es el VPN: **$369,854.92**.

### 2. TIR

La TIR es la tasa que deja el VPN en cero. La app la busca por bisección: prueba una tasa, ve si el VPN queda arriba o abajo de cero y parte el intervalo a la mitad hasta llegar a una precisión de 0.0001%.

Prueba rápida: escribe **31.899** en la tasa de descuento. El VPN debe quedar prácticamente en $0. Si escribes una tasa menor, el VPN sale positivo; si escribes una mayor, sale negativo.

### 3. Payback

- **Simple:** el acumulado simple pasa a positivo en el año 3. Al final del año 2 faltan $170,000 y el año 3 aporta $320,000: `2 + 170,000 ÷ 320,000 = 2.53 años`.
- **Descontado:** el acumulado descontado pasa a positivo en el año 4. Al final del año 3 faltan $15,087.46 y el año 4 aporta $203,365.79 en valor presente: `3 + 15,087.46 ÷ 203,365.79 = 3.07 años`.

### 4. Sensibilidad

Multiplica cada flujo por 0.8 (o 1.2) y repite el paso 1. Como el VPN depende en línea recta de los flujos, también puedes comprobarlo así: valor presente de los flujos base = $969,854.92; × 0.8 = $775,883.93; menos $600,000 = **$175,883.93**.

### 5. En Excel (versión en español)

| Celda | Contenido |
|---|---|
| B1 | `-600000` |
| B2:B6 | `150000`, `280000`, `320000`, `320000`, `320000` |
| VPN | `=VNA(12%, B2:B6) + B1` → 369,854.92 |
| TIR | `=TIR(B1:B6)` → 31.90% |

`VNA` descuenta desde el año 1. Por eso la inversión se suma fuera de la función y no se incluye en el rango. En Excel en inglés las funciones son `NPV` e `IRR`.

### 6. Desde la consola del navegador (opcional)

Abre las herramientas de desarrollador (F12), pestaña Consola, y escribe:

```js
Calculadora.vpn(0.12, 600000, [150000, 280000, 320000, 320000, 320000])  // 369854.92…
Calculadora.tir(600000, [150000, 280000, 320000, 320000, 320000])         // 0.31899…
```

## Límites que conviene saber

- Los flujos se tratan como si llegaran al final de cada año.
- Si los flujos cambian de signo más de una vez (por ejemplo, una reinversión en el año 3), puede haber más de una TIR; la app lo avisa y en ese caso conviene decidir con el VPN.
- El payback no considera lo que pasa después de recuperar la inversión; por eso se lee junto con el VPN.

## Seguridad

### La clave de API nunca se guarda en archivos

La app no lee la clave de ningún archivo ni la escribe en ninguno. La pegas tú cada vez que abres la app, en el campo del panel «Consultor estratégico».

- **Dónde vive:** solo en el `sessionStorage` de la pestaña del navegador. Se borra al cerrar la pestaña. El botón **Borrar clave** la quita de inmediato.
- **Dónde nunca está:** en `index.html`, en este README, en un `.env` ni en el texto que copia «Copiar para mi consultor». La app no necesita ningún archivo de configuración con secretos.
- **No la guardes tú:** no la pegues en un documento, un correo, un chat ni un archivo dentro de esta carpeta. Si alguna vez la escribiste en un archivo, revócala en la consola de Anthropic y crea una nueva.
- **A dónde viaja:** únicamente a `https://api.anthropic.com`, en el encabezado `x-api-key`, cuando presionas «Pedir análisis». La app no tiene servidor propio.

### Riesgo de llamar a la API desde el navegador

La API de Claude bloquea por defecto las llamadas que salen de un navegador. La app envía el encabezado `anthropic-dangerous-direct-browser-access: true` para permitirlas. Se llama «peligroso» porque, mientras la pestaña está abierta, la clave queda al alcance de cualquier código que corra en la página y de quien use esa computadora.

- Usa una clave de prueba propia, con un límite de gasto bajo, y revócala al terminar la sesión del curso.
- Envía solo datos ficticios. La app nunca debe recibir nombres, folios ni montos reales de clientes.
- Para uso real con la dirección, la llamada debe pasar por un servidor del banco que guarde la clave. El navegador no debe tenerla.
- La respuesta del consultor se muestra como texto: el panel nunca inserta HTML que venga de la API, así una respuesta no puede ejecutar código en la página.

### Qué excluye el `.gitignore`

Si subes esta carpeta a un repositorio (GitHub, GitLab o el del banco), el archivo `.gitignore` evita que se suban por accidente:

| Qué | Patrones |
|---|---|
| Variables de entorno | `.env`, `.env.*` (se permite `.env.example`, que no debe llevar valores reales) |
| Llaves y certificados | `*.key`, `*.pem`, `*.p12`, `*.pfx`, `*.crt`, `*.secret` |
| Carpetas de secretos | `secrets/`, `credenciales/`, `credentials/` |
| Carpetas de datos reales | `datos-reales/`, `datos_reales/`, `datos reales/`, `datos/reales/`, `real-data/`, `real_data/`, `data/real/`, `privado/`, `private/`, `confidencial/` y cualquier carpeta que termine en `-reales` o `_reales` |
| Exportaciones de datos | `*.xlsx`, `*.xls`, `*.csv` (se permiten los `.csv` de una carpeta `ejemplos/`) |

Si necesitas trabajar con datos reales, guárdalos en una carpeta como `datos-reales/`. El `.gitignore` la deja fuera del repositorio, pero no la protege dentro de tu computadora ni en OneDrive: el `.gitignore` solo actúa en Git.

Antes de subir cambios, revisa qué se va a subir:

```powershell
git status
```

Si ves un archivo con secretos o datos reales, no lo subas.

## Sistema de diseño

La interfaz aplica el sistema **Banca- Rojo** (`DESIGN.md`): Arial, rojo `#C8102E` como único acento, esquinas rectas, sin sombras ni degradados, tablas planas y sliders según la propuesta para app.

Única excepción: las luces del semáforo usan verde (`#15803D`) y amarillo (`#CA8A04`), porque así lo pide la regla del semáforo. Ese color vive solo dentro de los tres círculos y siempre va con texto («Verde», «Amarillo», «Rojo» y el veredicto), así que el estado se entiende sin ver el color. En la tabla de sensibilidad los chips usan los colores del sistema y dicen «Conviene», «Revisar» o «No conviene».

## Archivos

```
calculadora-iniciativas/
├── index.html   La calculadora completa (HTML, CSS y JavaScript en un solo archivo)
├── README.md    Este documento
├── DESIGN.md    Sistema de diseño Banca- Rojo que aplica la interfaz
└── .gitignore   Archivos y carpetas que nunca deben subirse a un repositorio
```
