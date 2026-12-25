---
name: Landing page · prototipo y diseño
description: Build v4.15 (24-dic) = La realidad de hoy con tres tarjetas, íconos propios animados y el 40 % que cuenta. Build v4.14 (21-dic) = la página nueva Cómo empezar (zenet.pro/como-empezar, el chequeo con la radiografía animada) sustituye a /demo, que redirige con 308 · Cómo empezar en la barra y Mira cómo funciona → en la pestaña 01 · Hablemos con la versión ?desde=chequeo. Builds v4.11 → v4.13 (29/30-nov, ya en zenet.pro) = footer con Hablemos · Términos de uso · Aviso de privacidad y Zenet® (v4.11) · definición nueva del hero (v4.12) · Cómo empiezas sin reinicios ni parpadeo y con las hojas que se van (v4.12.1) · íconos de la app y la foto de WhatsApp de Zenet en el chat (v4.13). Build v4.10 (2026-10-16) = Cómo empiezas: cinco pestañas animadas sin el plano. Build v4.9 (2026-10-14) = fuera El momento, El camino y Demo de la barra. Build v4.8 (2026-10-14) = La solución con el video «Zenet en acción» (horizontal y vertical 4:5) justo después de La realidad de hoy. v4.0 (2026-09-10) = el spec de diseño de la landing v4, **EN VIVO en zenetapp.com (tag v4.0)**, como bloque arriba; debajo, intacto, el spec v3.3 de lo que está EN VIVO. v4 — 10 secciones · pantallas reales donde existe la pantalla · el dominó como gráfica en §2 con micro-motion · el trato sin capturas (§4 promete, §5 prueba) · Etapa 1 = Compras + Zenet en WhatsApp · puntos de progreso en las tres escenas del camino · la consulta se conserva como cierre de §5 · §6 En concreto en acordeón móvil · presupuesto de peso · plan de lab/ · QA y deploy gate v4. Anterior — El spec de diseño de la landing v3 de Zenet — EN VIVO en zenetapp.com (v3.0 landing 2026-08-07 · v3.1 /demo · v3.2 hablemos 3 pasos 2026-08-20 · **v3.3 pasada de copy del fundador + la animación del dominó en la Etapa 3, 2026-09-02**). 9 secciones, regla "los componentes hablan", pieza estrella = El camino (3 etapas animadas + la consulta), hero sólido con colores compuestos, esquema SVG canónico anti-WebKit, tokens :root teal, Onest+Hanken, grid 12-col 1280. Workflow de edición (scripts python + asserts) y QA (harness lab/_qa.html + Chrome headless). Fuente de verdad del diseño. Agent-readable.
type: seo-content
last_updated: 2026-12-24
status: active
version: 4.15
owner: Alan Bahena
---

# Landing page · prototipo y diseño

> El **spec de diseño** de la landing: cómo está construida y con qué reglas. La estructura vive en `00-estrategia-y-estructura` (v0.3); el copy en `01-copy` (v0.4); **aquí el diseño**.
>
> **Artefacto vivo:** el repo **`zenet-landing`** (GitHub privado `Alanbahena/zenet-landing` · en `02_Producto-y-Tech/` · fuera de este workspace) desplegado por **Vercel**.
>
> Estado: ✅ **EN VIVO en producción** · tag **`v3.3`** (2026-09-02 · copy v0.4 del fundador + la animación del dominó). Antes: `v3.0` (landing v3, 2026-08-07). El gate original (onboarding + análisis real) fue **levantado por decisión explícita del fundador** el 2026-08-07 — los tags "En construcción" se consideraron honestidad suficiente. ⚠️ El copy habla en presente: **shipear onboarding + análisis real quedó como deuda de producto con prioridad alta.**

---

# — DISEÑO v4 (v4.0-draft · 2026-09-10 · en construcción) —

> **Qué es este bloque:** el spec de diseño de la **landing v4** antes de abrir `lab/` — el papel que precede a la construcción, como en v2 y v3. Aplica `00-estrategia` **v0.4** (10 secciones · dos entradas · D1) y `01-copy` **v0.5** (copy cerrado sección por sección el 9-sep). **Debajo de este bloque sigue el spec v3.3, intacto: es lo que está EN VIVO** y la referencia técnica (repo · workflow · esquema SVG canónico · QA) que la v4 hereda sin cambios.
>
> **Estado:** draft — se cierra con el fundador sección por sección y se convierte en el spec v4.0 cuando la v4 se despliegue. **Método:** papel → `lab/` por componente (móvil primero para lo nuevo) → checkpoint visual con Alan → integración a `index.html` en branch `v4` → QA → deploy gate → tag `v4.0`.

## v4 · A. Decisiones de diseño v4

| Decisión | Detalle |
|---|---|
| **Pantallas reales donde existe la pantalla** | La regla de forma v4: *una pantalla real vale más que una animación abstracta cuando la pantalla existe*. Entran capturas del producto en el trato (§4), el camino (Etapas 1-2) y §6. Donde no hay pantalla, sigue la metáfora (el dominó) o el texto con etiqueta (paso 04). |
| **Jerarquía de animación v4** | **El dominó de la Etapa 3 = la estrella** (única animación compleja, en loop) · **hero = respiración** (loop) · **Etapas 1-2 = secuencias de pantallas** con transiciones simples (crossfade/slide, beat-loop del patrón `.eN-stage`) · **§2 dominó gráfico = micro-motion una sola pasada** (reveal en cadena por IO, sin loop) · resto = reveals. La disciplina *"no sobre-animar"* se conserva: solo dos cosas corren en loop complejo. |
| **Capturas tal como son** | Regla de colores de alerta **acotada a marketing** (`00-estrategia` §4.4): los componentes propios no usan rojo ni ámbar (la tensión va en `--peach-100`); **las capturas del producto traen sus colores** (Compras usa rojo/verde) y no se retocan. Marco uniforme `.shot`. |
| **Datos en las capturas = ilustrativos declarados, o de un SF con permiso** (decisión #8) | Pie fijo bajo cada `.shot`: *"datos ilustrativos"* (o *"operación de un Socio Fundador, con permiso"*). **Ningún nombre real** de restaurante, proveedor ni persona en pantalla pública — ⚠️ la maqueta de Compras del 9-sep muestra **"Alma Verde"** como cuenta: en las capturas de la landing el tenant es ficticio. **Un solo insumo de ejemplo en toda la página: el aguacate** (Hass · +17% · ~$300/mes), coherente entre §2, §5 y §6. |
| **Zenet en WhatsApp: se muestra, no se imita** | El chat se representa con el patrón `.bub-user` / `.bub-zenet` que ya existe (mint / blanco con badge *"● Zenet"*) — **no se pinta el verde de WhatsApp ni se copia su UI** (marca de terceros; y una captura "real" de teléfono en una landing se lee como falsificable). El rótulo dice *"Zenet en WhatsApp"*. El contenido del chat es el de `01-copy` §5 Etapa 1 (4 beats): **Zenet responde, no inicia** — el hallazgo se enseña en la app. |
| **Cifras con fuente visible (D1)** | Componente `.anchor`: cifra grande + una línea de fuente en versalitas (*CANIRAC Tijuana · 2026*). **Solo en §2, máximo 2, nunca sin fuente.** El único número fuera de §2 es el ejemplo ilustrativo del aguacate dentro de las capturas. |
| **Presupuesto de peso** | Hoy `assets/` pesa 812 KB (la foto de `/hablemos` 314 KB · `app-catalogos.png` 282 KB — esta sale con la v4). La v4 suma ~8 capturas: **cada `.shot` ≤ 120 KB** (WebP con fallback PNG · recorte al panel · 2× solo donde se ve grande) · `loading="lazy"` en todo lo que no sea hero · **objetivo: página completa < 2.5 MB, LCP sin capturas** (el hero sigue siendo SVG/CSS). |
| **Móvil primero para lo nuevo** | Las secciones nuevas o crecidas (§2 · §3 · §6) se construyen en `lab/` **a 390 px antes que en desktop**, con teléfono real en el checkpoint. Las cercas de `01-copy` (plegar la captura de §2 · fundir la 5ª de §3 · acordeón y compresión de §6) se deciden ahí. |
| **Lo que se retira** | ~~La consulta~~ **SE QUEDA** (decisión del fundador 9-sep · ver §D) · `app-catalogos.png` (sustituida por las capturas reales) · las escenas `e1` y `e2` de v3.3 (documentos flotando · chips → estrella) se sustituyen — **el panel de análisis del beat 4 de e1 y las dos tarjetas de sucursal del beat 5 de e2 se reutilizan** en la nueva Etapa 2 · el segundo párrafo de *Por qué ahora* (posibilidad tecnológica) sale de la página. Todo se conserva en `lab/` e historial, como el reloj. |
| Heredado sin cambio | Acento teal · arquitectura térmica · glass en hero/CTA · Onest + Hanken · container 1280 · **esquema SVG canónico** (§2 v3.3) · hero sólido · brecha punteada · núcleo inmóvil en las animaciones · un solo `tag-wip` (paso 04). |

## v4 · B. Tokens y utilidades nuevas

Paleta y tipografía **sin cambio** (`:root` actual: `--offwhite-50/100` · `--peach-100 #F4DED0` · `--charcoal-900` · `--teal-700` · `--grey-100/300` · `--accent #2E6E62` / `--accent-hover` · `--teal-400` · `--mint-200 #BFE2D9`). Utilidades nuevas, todas sobre tokens existentes:

| Clase | Qué es | Notas |
|---|---|---|
| `.anchor` | Cifra + fuente (§2) | Cifra en `--font-display` · `clamp(28px, 4vw, 40px)` · fuente en versalitas 12px `--teal-700` · alineada bajo la pieza de origen de cada cadena |
| `.shot` | Marco de captura de producto | Borde 1px `--grey-100` · radio 14px · sombra suave (la de `.eN-stage`) · fondo `--offwhite-50` · pie 12px *"datos ilustrativos"* · `img` WebP + fallback · `loading="lazy"` |
| `.chain` / `.piece` / `.piece-origin` | El dominó gráfico (§2) | Piezas = chips con punto (mismo look que `.d3` pieces) unidas por línea punteada en SVG canónico · `.piece-origin` en `--peach-100` · estado `.is-on` con `transition-delay` escalonado |
| `.quote-card` | La voz (§2) | Blockquote con barra `--accent` · atribución en versalitas · verbatim con cortes |
| ~~`.trato-panel`~~ | — | **Retirado (10-sep):** §4 va sin capturas (variante C · `01-copy` §4) |
| `.concreto` / `<details>` | Tarjetas de §6 | Móvil: acordeón nativo `<details>` cerrado por defecto (sin JS) · desktop: grid |

## v4 · C. Las 10 secciones (v4)

| # | data-screen-label | Eyebrow | Contenido (`01-copy` v0.5) | Componente que la cierra | vs v3.3 |
|---|---|---|---|---|---|
| 1 | Hero | — | Sin cambio: bandera + subhead + `Hablemos` | Motivo red (sólidos) respirando | **Igual** |
| 2 | El momento | El momento | *"Lo que cambia allá afuera, te cae a ti."* + body + **el dominó** (2 cadenas) + 2 `.anchor` + `.shot--compras` (gráfica precios vs llegada) + `.quote-card` + puente | Dominó gráfico · reveal una pasada | **NUEVA** (sube de §6 v3.3, se vuelve gráfica) |
| 3 | El problema | La realidad de hoy | Titular sin cambio + **5 `.pain`** (la 2ª con la brecha punteada · la 5ª con figura nueva) + remate de una línea (por evaluar en pantalla) | 5 tarjetas line-art | De 4 a 5 · reorden |
| 4 | El trato | Cómo trabaja | Headline + subline sin cambio · **5 pasos, sin capturas** (variante C · `lab/` 10-sep) · strip anti-POS nuevo · cierre | Fila de pasos (`.verbs` de producción) + strip | Solo copy (02 · 05 · strip) · **las pantallas se concentran en §5** |
| 5 | El camino | El camino | Headline sin cambio · subline nueva · **Etapa 1 = WhatsApp → Compras** (4 beats) · **Etapa 2 = análisis → Recetas → Inventario → Equivalencias → sucursales** (6 beats) · **Etapa 3 = el dominó** (sin cambio) · **+ puntos de progreso en las tres escenas** · **+ la consulta como cierre** (copy nuevo · 3 preguntas de *por qué*) | La pieza estrella | Etapas 1-2 nuevas · dots nuevos · consulta conservada |
| 6 | En concreto | En concreto | *"Qué te quita de encima."* + subline *mano derecha* + **5 tarjetas** (título · línea en cursiva · cuerpo · `.shot` mini) + cierre | Grid / acordeón | **NUEVA** |
| 7 | Qué cambia | El cambio | Headline sin cambio · **4 `.change`** (tu cabeza · tiempo · tranquilidad · el dinero deja de irse) · cierre intacto | 4 cards + cierre | Textos nuevos · patrón igual |
| 8 | El fundador | El fundador | Sin cambio | Foto + 1ª persona | **Igual** |
| 9 | La invitación | La invitación | Sin cambio (+ opcional *"y el historial de tus compras"* en el piso) | 4 `.benefit` + `.deal` | Igual |
| 10 | Cierre | — | Sin cambio | Card aurora + `Hablemos` | **Igual** |

`section` / `section-alt` siguen alternando; con 10 secciones el hero y el cierre quedan en fondos distintos a los de v3.3 — se verifica en la integración.

## v4 · D. Componentes nuevos o cambiados

- **El dominó gráfico (§2 · `.domino`)** — dos `.chain` horizontales. Cada cadena: `.piece-origin` (peach) → 4-5 `.piece` unidas por una línea punteada dibujada en SVG con el **esquema canónico** (viewBox + dashes en unidades de viewBox + width/height 100%). Bajo la pieza de origen, el `.anchor`. **Movimiento:** IO dispara una vez `.is-on` en la cadena; cada pieza enciende con `transition-delay` escalonado (~120 ms) de izquierda a derecha; la pieza de origen hace un pulso peach único (`@keyframes` de 600 ms); la línea se dibuja con `stroke-dashoffset` en la misma pasada. **Sin loop. `prefers-reduced-motion`: todo encendido desde el inicio.** Móvil: `.chain` en columna (flex `column`), la línea vertical, las piezas a ancho completo. Junto a la cadena 1, `.shot--compras` (desktop a la derecha · móvil debajo, **plegable** — primera cerca). Debajo, `.quote-card`. Todo esto en `lab/v4-momento.html`.
- **Las 5 tarjetas (§3 · `.pain`)** — mismo componente que v3.3. Desktop: a 1280 caben 5 columnas de ~232 px; se prueba contra 3 + 2. La figura de la 2ª (ex-3ª) conserva la **brecha punteada**. **Figura nueva para la 5ª** — *"el mes que avanza y el número que llega tarde"*: una línea base con cuatro marcas de semana en teal y, al final, un pequeño rectángulo (el número) que aparece en peach; line-art, mismo grosor que las otras cuatro. El **remate** (*"Las ventas traen el dinero. La operación decide cuánto se queda."*) se construye como `.section-end` de una línea y **se juzga en pantalla** — misma prueba que mató al WHY.
- **El trato (§4 · `.verbs`) — sin panel.** La fila de 5 pasos de v3.3 se conserva tal cual (número + ícono + título + cuerpo + línea punteada) y **no lleva capturas** (decisión de `lab/` 10-sep · `01-copy` §4). Cambia solo el copy (02 · 05 · strip anti-POS) y el hover del chip; en móvil, riel vertical. Variantes construidas y descartadas: `lab/v4-trato.html` (panel que sigue al paso activo) y `lab/v4-trato-b.html` (miniatura por paso — ilegible a 230 px). La píldora *En construcción* usa el estilo de producción (teal 10% + borde 25%), **no peach**.
- **Etapa 1 v4 (`.e1-stage`)** — reutiliza el teatro `.eN-stage` y el patrón beat-loop. 4 beats: **1** burbuja `.bub-user` con thumbnail de factura (SVG genérico de ticket, no una factura real) · **2** `.bub-zenet` con el texto del copy (*"Listo — guardé 12 insumos de Frutas Pérez…"* — proveedor ficticio) con typing dots antes · **3** `.shot--compras-card` (*Mayor movimiento del mes · Aguacate Hass +17%*) · **4** `.shot--compras-chart` con la línea de *tus precios vs tu llegada* dibujándose (SVG propio con `pathLength="1"`, encima de la captura o sustituyéndola). Captions del copy. Snap-reset como e2/d3. Reduced-motion = beat 4.
- **Etapa 2 v4 (`.e2-stage`)** — 6 beats: **1** el panel de análisis (**reutiliza el beat 4 de la e1 v3.3**: filas + barras que se llenan) · **2** `.shot--recetas` · **3** `.shot--inventario` · **4** `.shot--equivalencias` · **5** las **dos tarjetas de sucursal** conectadas (**reutiliza el beat 5 de la e2 v3.3**) · **6** *"Y la estructura queda hecha"*. Transiciones: crossfade + leve slide; sin coreografía nueva.
- **Etapa 3 (`.d3-*`)** — **sin cambio.** El pill sigue rotando *sube el tomate · proveedor nuevo · se va tu cocinero · menú de temporada*.
- **En concreto (§6 · `.concreto`)** — 5 tarjetas: título (lo que Zenet hace) · línea en cursiva (el problema) · cuerpo 2 líneas · `.shot` mini (thumbnail 4:3 del mismo asset que usa el trato, recortado). **Móvil: `<details>` nativo, cerrado por defecto** — se ve título + cursiva; sin JS. Desktop: grid 3 + 2 o lista con la captura a la derecha (decide `lab/v4-concreto.html`). Cerca: si pesa, 4 tarjetas (la 3ª se funde en la 2ª).
- **Qué cambia (§7 · `.change`)** — patrón intacto; cuatro textos nuevos; figuras: la card 2 de v3.3 (con brecha punteada) pasa a ser la 4ª (*el dinero deja de irse en silencio*) — la brecha sigue teniendo sentido ahí; la 1ª (*tu cabeza*) necesita figura nueva: line-art del núcleo con las piezas de los incendios separándose de él (misma familia que el dominó).
- **Puntos de progreso (`.dots`) — NUEVO en v4, para las tres escenas.** Las tres escenas de v3.3 corren sin decir en qué beat van (*"no sé si estoy viendo la parte 1 o la del final"* — el fundador, 9-sep). Se añade una lista de 4-7 botones-barra abajo de cada `.eN-stage` / `.d3-stage`: `width:22px;height:4px` en teal 22%, el activo `30px` en teal pleno, `aria-current="true"`. **Clic = salta a ese beat** y reinicia el ciclo desde ahí. En la Etapa 3 los dots **leen** el estado del driver de producción sin tocarlo (`MutationObserver` sobre `data-beat`), patrón a repetir al integrar. Es un **defecto que existe hoy en producción**: aplicar también a las tres escenas del index.
- **La consulta (cierre de §5) — se conserva, con el marco de producción verbatim.** `.consulta` = tarjeta `#EDEDE8`, radio 16, 900px, dos columnas (afirmación | chat), sin borde; `.bub-*` + typing dots + swap de 7.2 s, todo igual. **Lo único que cambia es el texto:** entrada en negritas *"No es otra app de dashboards. Es tu operación, contestando."* y los tres intercambios pasan a preguntas de *por qué* (índice · varianza de costo · huecos) — copy en `01-copy` §5. Lab: `lab/v4-etapa3.html`.
- **Se retiran:** `.verb`? — no: las `.verb` de v3.3 son las de §3 *(el spec v3.3 lo corrige en su §4)*; se retiran solo las escenas e1/e2 v3.3 completas (a `lab/`). **La consulta NO se retira** — ver el componente abajo.

## v4 · E. Movimiento / inventario de scripts v4

Reglas invariables: cross-browser (JS timer + CSS transitions + SMIL · nada de scroll-timeline) · `prefers-reduced-motion` en todo · IO para arrancar · beat-loop con snap-reset · **`str.replace` + `assert count==1` por edición, nunca `re.sub` amplio sobre el CSS.**

Scripts inline previstos (orden): **cta-glow** (igual) · **reveal** (generaliza el *verb reveal* de v3.3 a `.pain` · `.concreto` · `.change`) · **domino-reveal** (§2 · IO `once` · añade `.is-on`) · **e1** v4 · **e2** v4 · **d3** (igual) · **dots** (uno por escena · clic → beat, y en d3 un `MutationObserver` que lee `data-beat`) · **consulta** (el driver de producción, sin cambios: solo se reemplazan los textos de los tres intercambios). §6 no lleva script: `<details>`. Al portar a Next.js, cada uno → hook con el mismo patrón.

## v4 · F. Assets nuevos

| Asset | Origen | Dónde se usa | Peso objetivo |
|---|---|---|---|
| `shot-compras-card.webp` · `shot-compras-chart.webp` | Captura del producto (staging · tenant ficticio · dataset ilustrativo con el aguacate) | §2 · §4 paso 03 · §5 Etapa 1 · §6 t5 | ≤ 120 KB c/u |
| `shot-recetas.webp` · `shot-inventario.webp` · `shot-equivalencias.webp` | Captura del producto (Estandarización) | §4 paso 02 · §5 Etapa 2 · §6 t2/t3 | ≤ 120 KB c/u |
| `shot-manual-movil.webp` | Captura del producto en viewport móvil | §4 paso 05 · §6 t4 | ≤ 80 KB |
| `shot-analisis.webp` *(o el panel SVG de e1 v3.3)* | Producto (el análisis) o SVG existente | §5 Etapa 2 beat 1 | SVG preferido (0 KB extra) |
| El chat de WhatsApp | **HTML + CSS** (`.bub-*`), no imagen | §4 paso 01 · §5 Etapa 1 · §6 t1 | 0 KB |
| `og-image.png` v4 | `lab/og-source.html` → Chrome headless 1200×630 · misma bandera; se evalúa sumar *"Le mandas tus facturas por WhatsApp…"* | OG | ≤ 60 KB |
| Sale: `app-catalogos.png` (282 KB) | — | — | −282 KB |

**Cuándo se toman las capturas:** con Compras + WhatsApp en staging (semana del 14-sep). Mientras, `lab/` trabaja con **placeholders del mismo tamaño** para decidir layout y peso; las capturas se cambian al final sin tocar el layout.

## v4 · G. Plan de `lab/` (orden y qué decide cada uno)

| # | Archivo | Qué se construye | Qué se decide (checkpoint con Alan · móvil real + desktop) |
|---|---|---|---|
| 1 | `lab/v4-momento.html` | §2 completa: dominó + anclas + `.shot` + cita | ¿Cabe con la captura a 390 px o se pliega? · ritmo del reveal (120 vs 180 ms) · desktop: captura a la derecha o debajo |
| 2 | `lab/v4-concreto.html` | §6: 5 tarjetas con thumbnails | Acordeón vs abiertas · **5 vs 4** · grid 3+2 vs lista |
| 3 | `lab/v4-problema.html` | §3: 5 `.pain` + figura nueva + remate | 5 columnas vs 3+2 · la figura del mes · **el remate: se queda o se corta** |
| 4 | ~~`lab/v4-trato.html`~~ | ✅ **hecho 10-sep** → variante **C** (`lab/v4-trato-c.html`): sin capturas | Resuelto: §4 promete, §5 prueba |
| 5 | ~~`lab/v4-etapa1.html` · `lab/v4-etapa2.html` · `lab/v4-etapa3.html`~~ | ✅ **hecho 9-sep** — las dos secuencias + la Etapa 3 con dots + la consulta | Resuelto: 4 beats en e1 · **7** en e2 (se sumó el beat de hallazgos: costos y estandarización antes de las pantallas) · crossfade · dots en las tres · la consulta se queda |
| 6 | Integración | Branch `v4` sobre `main` · secciones en orden · `_qa.html` con `?sel=&scene=&beat=` para los nuevos | Peso total · LCP · reduced-motion · fondos alternos con 10 secciones |

Regla heredada: **el lab decide, el index es la verdad** — verificar el index después de integrar, no solo el lab. Orden elegido por riesgo: primero las tres secciones con cercas de móvil (2 · 6 · 3), luego las de producto (4 · 5), que dependen de las capturas.

## v4 · G-bis. El build — ✅ **EN VIVO 2026-09-10 · tag `v4.0`**

Las diez secciones viven ya en `index.html`. **131 KB de HTML · 10 secciones · 9 scripts inline · 47 commits en la rama.** Lo que decidió la integración, más allá de pegar los labs:

| Decisión | Por qué |
|---|---|
| **Nombres propios para lo que colisiona** | §6 llegaba con `.card`, `.grid`, `.num`, `.thumb`, `.foot` y **`.pain`** — los cinco ya existían en el index. Se renombra a `.concreto/.cc/.cc-thumb/.cc-num/.cc-pain/.cc-txt`. El chat de la Etapa 1 igual: `.e1-chat/.e1-bub/.e1-ticket`, porque `.chat`/`.bub` son de la consulta |
| **El CSS se copia por bloque, no por selector** | Se toma del lab desde su primera regla propia hasta antes de `.lab-bar`, **con sus `@media` y `@keyframes` dentro**. Es la cura del bug del 9-sep (ver §H) |
| **Los `id` de sección** | `#momento #problema #trato #camino #concreto #cambia #fundador #invitacion #cierre` — anclas para QA, para el harness y para enlaces futuros |
| **`lab/_shot.html`** | Harness nuevo de captura: `?sel=%23problema&h=1000&off=60` encuadra una sección del index; `?full=1` captura la página entera recortando el hero a 720 px (si no, el hero crece con la ventana y la captura completa es inútil). Necesita `--allow-file-access-from-files` |
| **Estados finales en headless = `--force-prefers-reduced-motion`** | Sin eso, el reveal por IO no alcanza a correr antes del disparo y las tarjetas salen invisibles. **Para juzgar movimiento, sigue siendo el navegador real** |
| **Alternancia de fondos recalculada** | Con 10 secciones: alt · normal · alt · normal… desde §2. Seis secciones cambiaron de fondo |
| **`.e1-*` y `.e2-*` de la v3.3 borrados** | 122 reglas + sus dos drivers. Se rescató a mano la regla móvil `aspect-ratio: 1/1`, que era compartida con `.d3-stage` |

**Recortes de copy hechos en pantalla durante la integración** (todos registrados en `01-copy`): §3 los cinco cuerpos a 4-5 líneas · §4 pasos 01 y 02 (el 02 repetía su propio encabezado) y los dos cierres — el anti-POS a dos líneas y el párrafo final sin *"detecta, sugiere y acompaña"* · §6 tarjetas 02 y 03 · **§2 titular nuevo: "termina en tu día a día"**. La regla que emergió: **en las tres secciones de tarjetas (§3 · §4 · §6), cuerpo corto y remate en negritas**; cuando una tarjeta se ve "grotesca" el problema es el texto, no la caja.

**Deploy ejecutado 2026-09-10:** merge `--no-ff` `v4`→`main` (`eb46e20`) + tag **`v4.0`** + verificación en vivo (`/` · `/demo` · `/privacidad` · `/hablemos` · OG image = 200, y el copy nuevo presente en las tres páginas). **El gate se levantó con una sola condición del fundador:** el **PDF del análisis ya corre**; **Compras y Zenet en WhatsApp no todavía** (los está terminando, días). Decisión: **la landing describe el camino en narrativa y se publica tal cual** —si en la mesa preguntan, la respuesta es *"eso entra esta semana"*, que es una conversación normal de fundador— pero **`/demo` paso 04 lleva la píldora *En construcción*** porque ahí no es narrativa: es una **instrucción** que el operador intentaría el primer día. La distinción queda como regla: **la narrativa puede describir el camino; las instrucciones solo pueden pedir lo que ya funciona.**

**Pendiente para el v4.1:** retirar la píldora del paso 04 · **las capturas reales** de Compras y WhatsApp (hoy ilustraciones SVG del mismo tamaño: entran sin mover el layout) · refrescar el caché de OG en WhatsApp/FB si el preview sale viejo · aplicar los **puntos de progreso** también a las escenas que quedaron en producción de la v3.3 *(ya no aplica: las tres escenas son las nuevas)*.

## v4 · H. QA v4 (añade al §8 v3.3)

- **Móvil real primero** en 2 · 3 · 6 (el lector abre esto en el celular entre dos incendios) · headless solo para estados finales y layout, nunca para ritmo ni viewport móvil (lección v3.3).
- **Peso y LCP:** página completa < 2.5 MB · LCP = hero (sin capturas) · todas las capturas `lazy` · WebP con fallback.
- **Honestidad en pantalla:** cero nombres reales en capturas · pie *"datos ilustrativos"* presente · el aguacate y solo el aguacate · fuentes visibles en los dos `.anchor` · un solo `tag-wip` (04) · **cero rojo/ámbar en componentes propios** (las capturas exentas) · el copy de Etapa 1 y §4 paso 01 con *"por WhatsApp"* **solo si el canal está en producción** (si no, degradación de `01-copy`).
- **`prefers-reduced-motion`:** domino-reveal encendido · e1/e2 en último beat · d3 en beat 5.
- **Al copiar CSS del index a un `lab/` (o de vuelta), el filtro por selector pierde lo que está envuelto.** Los `@media` y los `@keyframes` no sobreviven a un filtro que selecciona reglas por nombre: en `lab/v4-etapa3.html` las tres reglas de `@media (prefers-reduced-motion: reduce)` quedaron aplicándose a todos (`transition:none!important` · `.chat .bub{opacity:1}` · `.chat .typing{display:none}`) y mataron la animación del chat sin error visible; faltaba además `@keyframes tp`. **Checklist al extraer:** contar `@media` y `@keyframes` en origen y destino · buscar selectores huérfanos (un `.motif` suelto se pegó a la primera regla `.consulta`) · verificar el componente **en movimiento**, no en captura fija.
- **Regla de oro** (v3): capturar y mirar el propio trabajo del index antes de pedirle a Alan que mire el suyo · avisar solo con deploy Ready + pestaña privada.

## v4 · I. Deploy gate v4 — esta vez real

La v3 levantó su gate por decisión del fundador y dejó una deuda (el análisis en presente sin correr). **La v4 promete más producto en pantalla, así que el gate no se levanta:**

1. **Compras + Zenet en WhatsApp en producción** para Socios Fundadores (estimado semana del 14-sep) — o la degradación por sección de `01-copy` aplicada antes del merge.
2. **Capturas** con datos ilustrativos declarados o de un SF con permiso · tenant ficticio · sin nombres reales.
3. **Fuentes de §2 confirmadas** (medio del reporte de CANIRAC Tijuana + nombre de la presidenta) — o la ancla alternativa con fuente (Tijuana 2024 · IIEG Jalisco) y la cita sin nombre o fuera.
4. **QA móvil del fundador** en teléfono real (2 · 3 · 6 y el camino).
5. **OG + meta description v4** · refrescar caché de OG (Sharing Debugger).

Branch `v4` → merge `--no-ff` a `main` → tag `v4.0` → verificación en vivo (titular de §2 · `.domino` · los 5 `.verb` con el copy nuevo · Etapa 1 nueva presentes en el HTML servido) → `02-demo` v0.2 en la misma ventana.

## v4 · J. Cross-doc

| Doc | Relación |
|---|---|
| `00-estrategia-y-estructura.md` **v0.4** | Las 10 secciones · D0 · D1 · las cercas (upstream) |
| `01-copy.md` **v0.5** | El copy por sección con sus cercas de `lab/` y las degradaciones por honestidad (upstream) |
| `02-demo/00-estrategia-y-copy.md` v0.1 → **v0.2** | `/demo` deja de ser "la Etapa 1" y crece a demo completo — se actualiza con el deploy v4 |
| `Product Strategy/04-go-to-market/11-icp-hipotesis-fase-a.md` | El lector de la página (§1) · el aguacate y "sientes el número" (§3 · §7) |
| `Branding/03-visual-identity/02-color.md` v2.0 · `04-iconografia-e-imagen.md` | Teal canónico · line-art Braun para las figuras nuevas (§3 t5 · §7 c1) |
| Repo `zenet-landing` (`index.html` 969 líneas · `lab/` · `assets/`) | El artefacto — el bloque v3.3 de abajo documenta cómo se trabaja en él |

---

## 1. Herramienta, repo y workflow

- **Repo:** `zenet-landing` — sitio estático sin build (`index.html` ~950 líneas + `hablemos.html` + `assets/` + `lab/`). HTML+CSS+JS inline, tokens en `:root`.
- **Deploy:** Vercel auto-deploy on push. `main` → producción (`zenetapp.com`) · branches → preview (`zenet-landing-git-<branch>-zenet.vercel.app`). Deployment Protection activa → previews piden auth de Vercel (curl da 302; verificar deploy con `vercel ls` + `vercel inspect <url>` → status Ready).
- **Version control:** git + tags por versión (`v1.0` · `v2.0` · v3 se taggeará al deploy) · branch por versión mayor (`v3` completa en branch · merge `--no-ff` a main al pasar el gate) · specs del workspace usan `_archive/` con date-prefix.
- **`lab/`** — checkpoints de las animaciones (`etapa1` · `etapa2` · `etapa2-b` · `etapa3` · `consulta` · `og-source`) + **`_qa.html`** (harness de QA, ver §8). Patrón: iterar en lab con Alan → la versión ganadora se integra a `index.html` → el lab queda histórico. ⚠️ Los labs pueden divergir del index tras fixes; **el index es la verdad — verificar SIEMPRE el index, no solo el lab.**
- **Workflow de edición (crítico):** scripts Python con `str.replace` + `assert count==1` por edición → commit por sub-paso → push → confirmar Ready → revisión visual de Alan. ⚠️ Lección v3: NUNCA `re.sub` con patrones amplios sobre el CSS (un regex se comió la regla del beat 4 de la Etapa 2 — matcheaba también dentro de otras reglas). `str.replace` exacto con assert, siempre.
- **Al avisar a Alan que revise:** esperar el deploy **Ready ANTES** de avisar, y pedir pestaña privada o `?v=N` (el deploy-lag + caché de Safari causaron dos falsas alarmas de "sigue roto" en el QA de v3).

---

## 2. Decisiones de diseño v3

| Decisión | Detalle |
|---|---|
| **REGLA v3: los componentes hablan, la prosa estorba** | Cada sección cierra en su componente más fuerte; 4 bloques de prosa de remate se eliminaron en el QA. Si un componente ya lo dice, el párrafo sobra. |
| **Sección WHY: construida y ELIMINADA** | Se construyó una sección Why (Sinek) tras el hero, se vio en pantalla y se cortó — repetía el hero. El WHY vive en el hero mismo ("El caos no es el precio…"). Lección: probar en pantalla antes de enamorarse en papel. |
| **Jerarquía de animación** | **El camino = la estrella** (3 etapas + consulta, §5) · hero = respiración · resto = micro-motion (hovers · reveals). Disciplina "2 sistemas animados" heredada de v2: no sobre-animar. |
| **Hero sólido (fix v3)** | Los degradados translúcidos del motivo (alpha .62) se veían "lavados" según tamaño de ventana/zoom. Se reemplazaron por los **colores compuestos** que el ojo veía en prod (la mezcla alpha×fondo calculada): esferas `rgb(247,230,219)` · núcleo `rgb(139,190,177) → rgb(124,161,150)`, alphas .97-.98. Mismo color percibido, estable a cualquier tamaño. |
| **Esquema SVG canónico (lección WebKit)** | Para SVGs de escena estirados: `viewBox` + `preserveAspectRatio="none"` + **strokes/dashes en unidades de viewBox** (p. ej. `stroke-width: 0.3` · `stroke-dasharray: 0.8 1`) + `width/height: 100%` explícitos en CSS. **NUNCA `vector-effect: non-scaling-stroke`** — con escalado no uniforme, WebKit/iPhone descompone la geometría. El esquema de la Etapa 3 (que siempre funcionó) es la referencia. |
| **v3.3 · La tensión no usa color de alerta** | No existe rojo ni ámbar en **ninguna** superficie del producto (verificado: ni `index.html` ni `/demo`). El momento de tensión de la Etapa 3 se marca con **peach `#F4DED0`** —ya en tokens— y **se apaga al volver la calma teal**: el color cuenta el arco. Se evaluó el rojo (petición del fundador) y se descartó: sería el primer color fuera de paleta del producto, y diría *"error"* donde el copy dice *"la vida del negocio"*. |
| **v3.3 · La pérdida se dibuja, no se simboliza** | Las figuras de §2 tarjeta 3 y §5 card 2 llevan una **línea fantasma punteada** (`stroke-dasharray="2 4"` · opacidad .3): la sólida se desploma / se recupera, la punteada muestra a dónde habría ido. **La brecha ES el costo.** Se descartó el signo de pesos: sería el único símbolo literal de la página, es el ícono más gastado del food-tech, y afirmaría una pérdida económica que el copy no mide. |
| **v3.3 · En las animaciones, el núcleo no se mueve** | Las piezas se sacuden; Zenet no. La quietud del núcleo **es** el mensaje — y respeta la regla de agentes: un núcleo, cero entidades. |
| **v3.3 · Cero cifras en la página** | Ni de impacto ni de mercado. Los datos son munición de deck/LinkedIn/venta. Ver `00-estrategia-y-estructura` §4 (Reglas v3.3 de contenido). |
| Acento teal · arquitectura térmica · glass · tipografía | Heredados de v2 sin cambios (cf. `Branding/03-visual-identity/02-color.md` v2.0). |

---

## 3. Design tokens (`:root`)

Sin cambios vs v2 (base off-white cálida · acento `#2E6E62`/`#265C52` · teal-400/mint · Onest+Hanken · container 1280). Adición v3 — colores del motivo del hero ya NO derivan de alphas sobre el fondo; son sólidos calculados:

```css
/* Motivo hero (sólidos compuestos · v3) */
.node      → radial-gradient(rgba(255,255,255,.98), rgba(247,230,219,.97))
.node-core → radial-gradient(rgba(139,190,177,.98), rgba(124,161,150,.97))
```

---

## 4. Las 9 secciones (v3)

| # | data-screen-label | Eyebrow | Contenido |
|---|---|---|---|
| 1 | Hero | — | "**El caos no es el precio** de tener un restaurante." (mark en el subrayado) + subhead equipo-de-especialistas ("…desde lo que ya tienes… Tú decides; Zenet lo carga.") + motivo red (núcleo + 6 nodos, ahora sólidos) |
| 2 | El problema | La realidad de hoy | Titular **"Lo más caro de tu operación no se compra. Se carga."** (mark en *Se carga*) + **4 tarjetas `.pain`** (figura line-art abstracta + número). La figura 3 lleva la **brecha punteada** (v3.3) · *(corrección: versiones previas del spec decían "5 filas .verb" — las 5 `.verb` son de §3)* |
| 3 | El trato | Cómo trabaja | "El trabajo que más esfuerzo te cuesta —" + **5 puntos del trato**: Lo construye desde lo que ya tienes · Lo ejecuta cada día · Lo junta en un solo cerebro operativo · Lo mantiene vivo · Se lo pasa a quien llega |
| 4 | El camino | El camino | **La pieza estrella** (§5): 3 `.chapter` (Etapa 1 · 2 · 3, texto + escena animada en 2 columnas) + **la consulta** como cierre. **v3.3: cero `tag-wip` en toda la sección** — las tres etapas son ciertas hoy. La automatización salió del camino |
| 5 | Qué cambia | El cambio | 4 cards `.change` (figura + número) + cierre emocional |
| 6 | Por qué ahora | El momento | **v3.3: dos párrafos** (`.section-sub + .section-sub`, regla CSS nueva) — el cambio de mercado, luego la posibilidad tecnológica. Sin cifras |
| 7 | Por qué Alan | El fundador | Foto + 1ª persona + link LinkedIn (heredada) |
| 8 | La invitación | La invitación | Intro + 4 `.benefit` + panel `.deal` de **3 columnas** (ancho 1040 alineado a benefits) |
| 9 | Cierre | — | Card aurora + glow cursor-follow (texto en capa de composición propia, ver §8) + botón blanco |

---

## 5. El camino — la pieza estrella

Patrón común de las 3 escenas: **beat-loop** — JS timer cicla `data-beat` en la escena, CSS reacciona por atributo, caption sincronizado, snap-reset sin flash (`.eN-snap` + reflow), IO arranca al entrar, `prefers-reduced-motion` → frame final estático. Escenas cuadradas (`aspect-ratio: 1/1`) en ≤640px.

- **Etapa 1 · "Tu operación, entendida"** — 4 beats (durs 3000/2100/1900/6200): documentos regados (cuaderno · Excel · fotos · recetas) flotan → convergen al núcleo → link → **panel de análisis** (filas + barras que se llenan). Captions: "Mandas tus documentos como están" → "Zenet los lee y los entiende" → "Analiza tu operación" → "Tu análisis honesto — con tus números".
- **Etapa 2 · "Tu operación, estandarizada área por área"** — 5 beats: 6 chips de áreas regadas (drift) → se ordenan en hexágono → núcleo aparece → **estrella** (las 6 líneas se dibujan por dashoffset, delays escalonados) → el conjunto se disuelve y el núcleo sube: **2 tarjetas Sucursal** con mini-red + 3 roles cada una, conectadas por ramas punteadas. SVG con el esquema canónico (§2) — coords `viewBox 0 0 100 75` + `pathLength` para el draw.
- **Etapa 3 · "Tu operación se mantiene viva — aunque todo cambie"** — 🔄 **el dominó (v3.3 · sustituye a la etapa de automatización)**. 5 beats (durs 2800/2400/2400/3800/5000): núcleo + **4 piezas** (Receta · Costo · Pedido · Estándar, las mismas cuatro que nombra el copy) conectadas, en gris → **cae un pill peach** con el cambio y el núcleo lo cacha (`d3-catch`) → **turbulencia**: las piezas se desalinean (translate + rotate), vibran (`d3-wobble`) y las líneas se descosen (`stroke-dasharray`) — **el núcleo no se mueve** → **el pulso sale del núcleo** por cada línea (`pathLength="1"` + `stroke-dashoffset` con delays .05/.45/.85/1.25s) y cada pieza vuelve a su lugar y se enciende en cadena (.55/.95/1.35/1.75s) → todo en teal, núcleo respirando, aparece **"Al día"**. **El pill rota en cada vuelta** entre los cuatro cambios del propio copy: *sube el tomate · proveedor nuevo · se va tu cocinero · menú de temporada*. Clases `.d3-*`. Lab: **`lab/etapa3-domino.html`** (trae barra de beats para congelar cada uno).
- ⚠️ **El reloj del día** (la etapa de automatización de v3 — 3 paneles de rutinas + línea del tiempo 7:50→11:00) **salió de la página en v3.3**, junto con su CSS y su driver. Se conserva íntegro en **`lab/etapa3.html`**, listo para volver cuando la automatización sea verdad.
- **La consulta (cierre del camino)** — strip 2 columnas: afirmación ("Sin cursos, sin capacitaciones… si tu equipo sabe usar WhatsApp, sabe usar Zenet") + **chat rotativo** de 3 intercambios (cierre del día · receta de la casa · permiso de salubridad + servicio de la máquina) con burbujas estilo WhatsApp, **typing dots** entre pregunta y respuesta (pop cubic-bezier al aparecer Zenet) y swap suave entre intercambios (ciclo 7.2s).

---

## 6. Componentes / patrones v3 (nuevos sobre v2)

- **Filas verbo (`.verb`)** — la Realidad como lista numerada de verbos (no cards): número + chip + cuerpo, reveal una sola vez (IO unobserve).
- **Capítulos del camino (`.chapter`)** — texto (kicker "Etapa N" + h3 + prosa) y escena (`.chapter-viz .eN-stage`) en 2 columnas; alternan lados; stack en móvil.
- **Tag WIP (`.tag-wip`)** — pill multilinea "En construcción — con los primeros Socios Fundadores". **v3.3: queda UNO solo en toda la página** — el paso 04 de El trato. Es la única promesa sin construir que la landing hace.
- **Escena del dominó (`.d3-*` · v3.3)** — mismo teatro que `.eN-stage`. Piezas = chips con punto (gris → teal) · `.d3-change` = el pill que cae · `.d3-core` fijo en el centro · **dos SVG superpuestos**: `.d3-net` (líneas estáticas) y `.d3-pulse` (las mismas líneas con `pathLength="1"`, animadas por `stroke-dashoffset` con delays). `.d3-snap` corta transiciones al reiniciar el loop.
- **Brecha punteada en figuras (v3.3)** — segunda `<polyline>` con `stroke-dasharray="2 4"` y opacidad .3 dentro de los SVG de §2 c3 (sigue derecho mientras la sólida cae) y §5 c2 (sigue cayendo mientras la sólida se recupera).
- **Burbujas de consulta (`.bub-user` / `.bub-zenet`)** — usuario mint der. · Zenet blanca izq. con badge "● Zenet"; typing dots en `.slot` (grid superpuesto para el swap typing→mensaje sin brincos).
- **Escenas de etapa (`.eN-stage`)** — panel off-white-50 con borde y sombra suave; el "teatro" de cada animación.

---

## 7. Movimiento / inventario de scripts

Reglas invariables (heredadas + v3): **cross-browser** (JS timer + CSS transitions + SMIL · nada de scroll-timeline) · `prefers-reduced-motion` en todo → frame final estático · **IO** para arrancar al entrar · beat-loop con snap-reset.

6 scripts inline en `index.html` (en orden): **cta-glow** (coordenadas del brillo, ver §8) · **verb reveal** (IO + stagger) · **e1** · **e2** · **d3** (el dominó · v3.3, sustituyó a `e3`) · **consulta** (ciclo de intercambios). El driver de `d3` añade una variable de estado sobre el patrón común: rota el texto del pill al volver al beat 1. Al portar a Next.js: cada uno → hook/componente con el mismo patrón IO + reduced-motion.

---

## 8. QA — método y lecciones técnicas (v3)

- **Harness de QA (`lab/_qa.html` · untracked):** iframe `src="/"` **servido desde localhost** (un padre `file://` con iframe http es cross-origin y los scripts mueren en silencio) · params `?sel=` (scroll a un selector) `&scene=&beat=` (congelar un beat) · congelar = **barridos repetidos** matando timers del iframe (un solo kill pierde la carrera contra el IO). Captura: Chrome headless `--virtual-time-budget` + `--force-device-scale-factor=2` (retina) + PIL para crops. **Regla de oro: capturar y mirar el propio trabajo (del index) ANTES de pedirle a Alan que mire el suyo.**
- **WebKit + SVG (la saga de la Etapa 2):** `vector-effect: non-scaling-stroke` + `preserveAspectRatio="none"` descompone la geometría en iPhone · `pathLength` solo existe como atributo SVG (no CSS) y es poco fiable con coords en % · un SVG **sin** viewBox tiene ratio intrínseco 2:1 y `position:absolute + inset:0` NO lo estira (hace falta `width/height: 100%`). El esquema canónico de §2 evita todo esto.
- **Texto sobre gradiente animado (CTA):** actualizar custom properties en el contenedor en cada `pointermove` invalida estilos del subtree y re-rasteriza el texto (jitter). Fix: variables **solo en el elemento del glow** + throttle `requestAnimationFrame` + el bloque de texto en capa propia (`transform: translateZ(0)`).
- **Chrome headless y el movimiento (v3.3):** `--virtual-time-budget` **adelanta el tiempo**, así que las transiciones CSS aparecen **ya terminadas** en la captura. Sirve para verificar el **estado final de cada beat** y para cazar bugs de layout (así se cazó una flecha SVG que se infló a pantalla completa al perder su regla de `width`), pero **NO** para juzgar ritmo ni escalonado — eso se valida en vivo. Súmalo a la lección de §9.b: tampoco emula viewport de móvil.
- **Falsas alarmas de entorno:** Chrome headless fuerza ~500px de ancho mínimo de ventana (usar iframe para capturas móviles honestas) · el zoom de Chrome/Safari es **por sitio** (el preview puede verse distinto a prod con código idéntico — ⌘0 resetea) · deploy-lag + caché Safari ⇒ avisar solo con deploy Ready + pestaña privada.

---

## 9. Assets

- `assets/zenet-imagotipo.png` · `assets/app-catalogos.png` · `assets/alan-founder.jpg` — heredados.
- `assets/og-image.png` — **v3 (2026-08-06):** "El caos no es el precio / de tener un restaurante." + dash teal + "Nunca lo fue." + zenetapp.com. Fuente: `lab/og-source.html` → Chrome headless 1200×630.
- `assets/favicon.png` + `apple-touch-icon.png` — v2 (teal), vigentes.

---

## 9.b Hablemos v0.4 — formulario en 3 pasos (EN VIVO 2026-08-20 · tag `v3.2`)

**`hablemos.html` rediseñada** de formulario plano de 1 columna → **onboarding de 3 pasos con split panel** (referencia de patrón: Handle). Decisiones canónicas:

- **Split 44/56:** panel de marca izquierdo (foto + layer + logo blanco + la raíz) | formulario derecho (max-width 480px centrado). En móvil (≤820px) el panel colapsa a **banda de ~230px arriba** (foto de fondo · logo · titular chico · sub oculto) y el form apila abajo.
- **Panel:** foto **insumos en cocina real** (cajas de limones/chiles/verduras con campana y cocinero al fondo · Unsplash id `v8tI7dmHUxI` · licencia libre comercial · elegida entre 9 candidatas montadas — criterio de Alan: que se aprecien insumos/inventario). **Tratamiento cálido de marca:** -18% saturación + velo peach-100 al 10% + contraste 1.04 (mismo lenguaje que la portada del deck). Layer: gradiente vertical charcoal (0.55 → 0.38 → 0.82, más denso abajo donde vive el texto). Texto = **variante A, la raíz** ("El caos no es el precio…") + "Te responde el fundador — no un equipo de ventas." **Rechazado:** quote de entrevistado (paráfrasis privadas sin permiso = testimonial inventado; el slot se activa con el 1er SF con permiso). Asset: `assets/hablemos-panel.jpg` + **`assets/zenet-imagotipo-blanco.png`** (logo blanco sobre transparente generado por luminancia — el imagotipo original trae fondo y NO sirve invertido con CSS).
- **3 pasos escalados por intimidad:** ① quién eres (nombre · rol chips con **Contador/a** · correo · celular) → ② tu restaurante (nombre · ciudad · tipo chips · sucursales 1/2-3/4-5/6+) → ③ tu operación (**ventas mensuales en RANGOS, opcional** — sin opción "prefiero no decirlo", la etiqueta "(opcional)" hace el trabajo · **el reto en sus palabras** textarea required = oro de VoC pre-conversación · extra opcional). **País = México fijo** (hidden field · en pantalla solo Ciudad).
- **Lada:** selector 🇲🇽 +52 (default) / 🇺🇸 +1 junto al número · **al enviar se combinan en un solo campo** `whatsapp` ("+52 664 123 4567") y `lada` se elimina del payload. Correo y celular en **filas completas** (no a la mitad — con la lada no cabían).
- **Mecánica:** un solo POST a Formspree (`f/xrewyvab`, mismo endpoint) al final · validación por paso con `reportValidity` · **Atrás conserva lo escrito** (show/hide, el DOM no se destruye) · barra de progreso 3 segmentos · fade+slide entre pasos (respeta reduced-motion) · éxito con **check circular animado** (trazo que se dibuja · aro teal sobre menta) · params QA en prod: `?step=N` y `?done=1`.
- **Sin navbar ni footer** — página enfocada tipo Handle; el panel lleva logo + Volver; el link a `/privacidad` va junto al botón Enviar.
- **QA:** envío de prueba real ejecutado por Alan (correo con los 11 campos + WhatsApp combinado ✓) · móvil verificado en celular real. ⚠️ Lección: headless Chrome a `--window-size=390` **recorta por ancho mínimo de ventana** (falso overflow) — verificar overflow real con iframe same-origin midiendo `scrollWidth` (aquí: 390=390 ✓).
- Lab: `lab/_hablemos3.html` (con params `?foto=2-10` `?txt=b` de la selección — histórico).

---

## 10. Deploy gate y cross-doc

**v3.3 (2026-09-02) — deploy directo, sin gate.** Rama `v3.3-copy` (2 commits: copy + animación) → merge `--no-ff` a `main` → tag `v3.3` → push. Vercel publicó en ~15 s; verificado contra producción (titular nuevo de §2 + `d3-scene` presentes en el HTML servido). QA de móvil e iPhone Safari: ojos del fundador.

**Gate de deploy — LEVANTADO 2026-08-07** por decisión explícita del fundador (opción consciente, no push casual): los tags "En construcción" de la Etapa 3 y la consulta se consideraron honestidad suficiente. Deploy ejecutado: merge `--no-ff` v3→main + tag `v3.0` + verificación en vivo (hero v3 · /hablemos 200 · OG 200). ⚠️ **Deuda que dejó el gate:** onboarding + análisis con docs reales — el copy promete en presente; producto debe alcanzarlo cuanto antes. Recordar refrescar caché de OG en WhatsApp/FB (Sharing Debugger) si el preview sale viejo.

| Doc | Relación |
|---|---|
| `00-estrategia-y-estructura.md` **v0.3** | Estructura (upstream) — ✅ sincronizada 2026-09-02: 9 secciones · narrativa Sinek · **Reglas v3.3 de contenido** |
| `01-copy.md` **v0.4** | Copy por sección (upstream · vetos de vocabulario · log del build · las 12 decisiones de la v3.3) |
| `Branding/03-visual-identity/02-color.md` **v2.0** | Decisión canónica del acento teal — este spec la aplica |
| `Product Strategy/04-go-to-market/08-learnings-de-validacion.md` | Los learnings de Fase A motivaron el reenfoque v3 (el camino · el trato · honestidad WIP) |

Idea estacionada con gate: **"Etapa 4 · Resultados"** (animación de la curva de mejora) — se activa con la primera curva real de un design partner (documentada en `01-copy.md`).

---

*Última actualización: 2026-09-10. **v4.0-draft** (bloque DISEÑO v4 arriba · en construcción) sobre el spec **v3.3 EN VIVO** en zenetapp.com (tags v3.0 landing · v3.1 /demo · v3.2 hablemos · v3.3 copy del fundador + dominó) · v2 del spec archivada en `_archive/2026-08-07_02-prototipo-y-diseno-v2.md`.*

---

**Build v4.0.1 (2026-10-05):** solo el subhead del hero (`01-copy` v0.6 · v4.0.1 · 1. Hero). Rama `hero-subhead` → merge `--no-ff` a `main` → tag `v4.0.1` → Vercel. Verificado en producción: el texto nuevo en `/` · `/`, `/demo`, `/hablemos` = 200. La meta description y el OG **no** repetían el subhead (hablan de facturas por WhatsApp); se quedan. En móvil el subhead ocupa una línea más; la captura headless a 390 px se ve cortada igual que la versión anterior (artefacto conocido del headless, §H): la verificación de móvil es en el teléfono del fundador.

**Build v4.0.2 (2026-10-05):** el hero en tres piezas (`01-copy` v0.7 · v4.0.2 · 1. Hero). Rama `hero-v402` → merge `--no-ff` a `main` → tag `v4.0.2` → Vercel. Verificado en producción: texto nuevo en `/` · `/`, `/demo`, `/hablemos`, `/privacidad` = 200 · captura a 1440 px igual a la aprobada.
- **Marcado:** `.subhead` (definición, mismo estilo de siempre) · `.hero-tag.t1/.t2/.t3` dentro de `.motif` (la figura) · `.hero-tags` (la misma lista en `<ul>`, debajo de la figura) · `.hero-close` (el remate, después de la figura).
- **Posición de las etiquetas:** absolutas respecto a `.motif`, ancladas al borde de su nodo (t1 → n6 · t2 → n2 · t3 → n5) con una línea punteada de 28 px hacia el nodo. Las clases `.l1–.l6` ya existen en la Etapa 2: **no reusar** nombres cortos en el hero.
- **Móvil (≤ 760 px):** las etiquetas se ocultan y `.hero-tags` aparece debajo de la figura (2 + 1 píldoras); el remate gana aire arriba y corta en dos renglones parejos (`text-wrap: balance` · `max-width: 20em`).
- **Accesibilidad:** `.hero-visual` es `aria-hidden`, así que en escritorio `.hero-tags` queda visualmente oculta pero legible para lectores de pantalla.
- **Altura:** `.motif` baja de `42vh` a `38vh` para que el remate quepa sin scroll en 1280×800 (en 1280×720 queda ~30 px abajo: aceptado).
- **Animación:** `.hero-tags` y `.hero-close` entran con `rise` a 340 ms; con *reduced motion*, sin animación.

**Build v4.0.3 (2026-10-05):** en celular las píldoras de `.hero-tags` bajan a `.82rem` con relleno `.28rem .7rem` y `gap: .45rem` (antes `.95rem`, el tamaño de escritorio, se veían pesadas junto a la definición). Siguen 2 + 1. Revisado por Alan en su teléfono con la vista previa de Vercel antes del merge. Escritorio sin cambio.

**Build v4.1 (2026-10-05) · Cómo trabaja = el video demo** (`01-copy` v0.8 · v4.1 · 4. El trato). Rama `trato-video` revisada en tres vistas previas de Vercel → merge `--no-ff` → tag `v4.1`. Verificado en producción: `/`, `/demo`, `/hablemos`, `/privacidad` = 200 · `/assets/zenet-demo.mp4` = `video/mp4` con respuesta por rangos (206) · póster = `image/jpeg`.
- **Archivos:** `assets/zenet-demo.mp4` (1920×1080 · 71 s · sin audio · **H.264 Main nivel 4.0** · `+faststart` · 2.5 MB) y `assets/zenet-demo-poster.jpg` (fotograma del segundo 3).
- **La trampa del celular:** el MP4 original venía en H.264 **High nivel 5.0** (4.8 MB). En iPhone se veía el póster pero el video no arrancaba ni tocándolo. Re-codificado con `libx264 -profile:v main -level:v 4.0 -pix_fmt yuv420p -crf 24 -preset slow -movflags +faststart` funcionó. **Todo video de la landing va en Main 4.0 o menor.** ffmpeg no está en el sistema: se usa `imageio-ffmpeg` en un venv del scratchpad.
- **Comportamiento:** `muted loop playsinline preload="none"`; un IntersectionObserver lo carga y lo reproduce al entrar en pantalla (35 %) y lo pausa al salir. **Botón *"Ver cómo funciona · 1 min"*** encima mientras está detenido: cubre el autoplay bloqueado (Modo de Bajo Consumo de iPhone). Tocar el video pausa/reanuda y recuerda la pausa del usuario. Con *reduced motion* no arranca solo.
- **Marcado y estilo:** `figure.demo-video > .demo-frame#demoFrame > video#demoVideo + button.demo-play` · tarjeta de 18 px de radio (12 px en celular), fondo `#F7F2ED` = el fondo del video, borde y sombra suaves · el bloque final usa `.notpos`.
- **Limpieza:** fuera los estilos `.verbs/.verb*` y su script de aparición (ya no hay pasos). `.cierre` y `.tag-wip` se quedan: los usan otras secciones.
- **Vista previa de Vercel:** está protegida y pide la sesión de Alan; sirvió para revisar en su teléfono antes de publicar.

**Build v4.2 (2026-10-05) · La realidad de hoy en tres tarjetas** (`01-copy` v0.9 · v4.2 · 3. El problema). Rama `problema-tres` revisada en tres vistas previas → merge `--no-ff` → tag `v4.2`. Verificado en producción: tres `.pain` en `/` · `/`, `/demo`, `/hablemos`, `/privacidad`, el video = 200.
- **Grid:** `.pains` pasa de `repeat(5, 1fr)` a `repeat(3, 1fr)` con `gap: clamp(18px, 2.4vw, 28px)` y `max-width: 1080px`. Fuera el quiebre de 1100 px (6 columnas con spans); se queda el de 820 px (una columna).
- **Títulos:** `.pains .pain h3 { min-height: 0; }` — la altura mínima de 2.5em era para títulos de dos renglones en cinco columnas; con tres dejaba un hueco entre título y texto.
- **Dibujos:** se reusan los SVG de la 01, la 02 y la 04 (renumerados 01-03). Los de la 03 y la 05 salen.

**Build v4.2.1 (2026-10-05):** solo el `.section-sub` de `#problema` (`01-copy` v0.9 · v4.2 · subtítulo nuevo). Rama `problema-subtitulo` → vista previa → merge → tag `v4.2.1`. Verificado en producción.

**Build v4.3 (2026-10-06) · En concreto = pestañas + el plano** (`01-copy` v0.10 · v4.3 · 6. En concreto). Prototipo en `lab/v5-concreto-plano.html` (rama `concreto-plano`, siete vistas previas con el fundador) → integrado al index **por bloque** (CSS, marcado y script) → merge `--no-ff` → tag `v4.3`. Verificado en producción: cinco `.cz-tab` en `/` · `/`, `/demo`, `/hablemos`, `/privacidad`, el video = 200.
- **Estructura:** `.cz` = grid 5fr / 7fr · izquierda `.cz-tabs` (`role="tablist"`, cinco `div.cz-tab[role=tab][tabindex=0]` con `.cz-n` · `.cz-t` · `.cz-x` (texto que se abre con `grid-template-rows: 0fr → 1fr`) · `.cz-slot` · `.cz-bar`) · derecha `.cz-side > .cz-stage[data-step]` con `.cz-plano` (las tres zonas y seis `.cz-d[data-k]`: rec · inv · eq · com · cos · man) y `.cz-views` (un `.cz-v[data-for=N]` por pestaña).
- **Cada paso:** `[data-step=N]` apaga las etiquetas (`opacity .38`) y enciende las suyas en teal; `.run` dispara las animaciones (se reinicia quitando la clase y forzando reflow). Las animaciones usan `fill-mode: both`, así que **el estilo base es el estado final** y con *reduced motion* (o `?still=1`) se ve el final sin movimiento. Paso 5: todo el plano se enciende con contorno teal y el núcleo (`.cz-core`, la esfera del hero) va **debajo del plano** con una línea punteada hacia arriba.
- **Avance:** solo cada 7.5 s mientras la sección está a la vista (IntersectionObserver 35 %), con barra de progreso; al primer clic o tecla (Enter · Espacio · flechas arriba/abajo) se detiene. `?step=N` abre en esa pestaña sin avanzar (para QA).
- **Celular (≤ 820 px):** una columna; el escenario se **mueve dentro de la pestaña abierta** (`.cz-slot`) como acordeón; las vistas dejan de ser absolutas; en Compras la burbuja de WhatsApp va arriba de la tabla y la respuesta de Zenet se oculta. Los clics dentro del escenario no cambian de pestaña.
- **Prefijo `cz-`** en todo (no choca con el index). Se retiraron los estilos `.concreto`/`.cc*` de la v4.

**Build v4.4 · hero alineado con el flyer** (`01-copy` v0.11). Rama `hero-v44` (tres vistas previas) → merge `--no-ff` → tag `v4.4`. Verificado en producción.
- `.subhead` con la definición nueva + `.hero .subhead { text-wrap: balance; }` (evita el renglón huérfano).
- **4ª etiqueta** `.hero-tag.t4` *"Con menos trabajo a mano"*: anclada al nodo n3 (abajo a la derecha) con `left: calc(86.4% + 10px); top: 67%` y la línea punteada a la izquierda (`::before`, igual que t2). `.hero-tags` (celular y lectores de pantalla) suma el 4º `<li>`.

**Build v4.5 · La realidad de hoy antes de El momento** (`01-copy` v0.12). Rama `problema-v45` (tres vistas previas) → merge `--no-ff` → tag `v4.5`. Verificado en producción (orden `#problema` → `#momento`).
- **Orden:** los bloques `<section id="problema">` y `<section id="momento">` se intercambiaron; `#problema` pasa a `section-alt` y `#momento` a `section` para conservar la alternancia de fondos.
- **Tarjetas:** texto nuevo; el dibujo de personas clave pasa a la 03; **dibujo nuevo en la 01** (mismo esquema: `viewBox 0 0 100 56`, trazo `#2B3738` a .62): 5 renglones (punto + línea de largo variable + valor corto a .35) y el 4º con fondo `#F4DED0` como el error — sin rojo.

**Build v4.6 · plano de En concreto = el del flyer v0.22** (`01-copy` v0.13). Rama `concreto-v46` → merge → tag `v4.6`. Verificado en producción.

**Build v4.7 · hero isométrico animado + La realidad de hoy con escenas** (`01-copy` v0.15). Rama `hero-iso-v47` → merge `--no-ff` → tag `v4.7` (2026-10-12). Verificado en producción (`/` · `/demo` · `/privacidad` · `/hablemos` = 200).
- **Hero en dos columnas en escritorio (≥ 1025 px):** texto en las columnas 1–5 (titular en **tres renglones** del tamaño de siempre · definición nueva · botón), escena en las 6–12 sin salirse de la cuadrícula (termina alineada con *Hablemos* del navbar). Tablet y celular siguen apilados. Se retiran la red de nodos, sus cuatro etiquetas y el remate *"Tú decides, Zenet lo carga…"*.
- **La escena:** el back-of-house de un restaurante en isométrico (SVG generado con un motor propio de cajas `P(x,y,z)`), estilo *casa de muñecas*: camión del proveedor con caja abierta → recepción → almacén (anaqueles con insumos variados + cuarto frío) → cocina (estufa, campana, refri, isla, dos cocineros) → oficina (cancel de vidrio bajo, pantalla con Excel) → puertas de vaivén al salón (mesa y mesero). Grises cálidos; **el teal se reserva para Zenet**.
- **La animación (~24 s en ciclo · barritas de avance arriba, texto abajo):** **1** *Hoy, todo se hace a mano.* — cinco pasos, un globo peach a la vez sobre quien hace la tarea (*Contar el inventario · Hacer las órdenes de compra* (llega con el camión) · *Dar de alta cada insumo* (camina con el repartidor) · *Pasar datos al sistema* (61 hojas apilándose) · *Costear cada receta*); al pasar al siguiente, el globo se encoge a un puntito peach. **2** *Zenet carga el trabajo.* — una línea teal con halo se dibuja por el canto de los muros (Zenet integrado en la operación) y cada puntito se abre en un globo teal con el después: *Cuánto pedir, ya calculado · Órdenes de compra listas · Compras al día · Una foto y listo · Recetas costeadas*; las zonas pasan a menta, desaparecen los papeles, la pantalla se pone teal con palomita. **3** *Tú decides lo importante.* — calma y vuelve a empezar. Con movimiento reducido se muestra el estado final.
- **La realidad de hoy:** las tres figuras abstractas se sustituyen por mini-escenas del mismo restaurante: **01** la oficina de noche (ventana con luna, reloj sobre el plano de la pared, error *"!"* en la pantalla, post-its, torre de facturas, bote con papel arrugado) · **02** huacal con su factura + globo *Costos ↑*, platillo, monedas redondas con contorno punteado + globo *Margen ↓* · **03** el gerente detrás de su escritorio con el celular y una fila esperándolo (cocinero con huacal vacío, repartidor con factura, inspector con portapapeles). En tablet (641–820 px) las tres tarjetas van en fila.
- **Trampas resueltas (para no repetirlas):** la página ya usa `.dots`, `.bub`, `.row`, `.wrap`, `.slot`, `.halo` → todo el CSS nuevo va con prefijo `#stage`/`.hero` y keyframe propio `iso-dash` · el motor usa `C` (cos 30°) → no redeclararlo · al cortar código por texto, buscar el fin **después** del inicio y correr `node --check`. Labs: `v6`–`v9` + `lab/_dispositivos.html?src=…` (marcos de celular 390 × 844 y tablet 820 × 1180; servir con `python3 -m http.server` para que el iframe haga scroll).
- **v4.7.1 (2026-10-12):** en celular los globos de la cocina (`#p5`, `#a5`) se cortaban en el borde izquierdo → `translateX(52px)`, igual que el del camión (`#p2`, `#a2`, `-46px`) del lado derecho.
- **Lo que el hero promete y todavía no corre (decisión del fundador, 2026-10-12, publicar igual):** *Órdenes de compra listas* (sale en unas semanas) y *Cuánto pedir, ya calculado* (pronóstico de demanda en construcción). Si alguien pregunta en la mesa: *"eso entra en las próximas semanas"*.

**Build v4.8 · La solución con el video «Zenet en acción»** (`01-copy` v0.16 · guion `03-video-demo/02-guion-zenet-en-accion.md` v0.2). Rama `la-solucion-v48` → merge `--no-ff` → tag `v4.8` (2026-10-14). Verificado en producción (`/` · `/demo` · `/privacidad` · `/hablemos` · los dos MP4 y sus pósters = 200).
- **La sección:** `#trato` se mueve justo después de `#problema`, pasa a fondo claro y `#momento` a fondo crema (los fondos siguen alternando). Solo la etiqueta y el video; el `h2` queda oculto (`.sol-sr`). En escritorio (≥ 821 px) ocupa la pantalla menos la barra y el video crece hasta donde cabe completo: `max-width: min(1420px, (100svh − nav − 9rem) × 16/9)`, fuera del ancho de 1280 de la página. Se borró el CSS muerto de `.notpos`.
- **Dos videos:** `assets/zenet-accion.mp4` (1920 × 1080, 4.9 MB) en tablet y escritorio y `assets/zenet-accion-celular.mp4` (1080 × 1350, 4:5, 4.2 MB) con pantallas de 640 px o menos, cada uno con su póster. El `<video>` lleva `data-src`/`data-src-v` y el script elige el archivo antes de reproducir (arranca solo al entrar a la vista, se pausa al salir; botón *"Ver Zenet en acción · 1 min"* mientras no empieza). El horizontal, a 360 px de ancho, dejaba los subtítulos en ~6 px: por eso existe el vertical. Los archivos del video demo (`zenet-demo.mp4`) se quedan en el repo por si hay enlaces directos.
- **La fuente del video:** `lab/v10-video-accion.html` (cinco bloques; `?b=2…5` arranca en un bloque, `?t=fin` congela el cierre, `?embed=1` solo el video, `?fmt=v` la versión vertical diseñada a 432 × 540). La sección se probó en `lab/v11-solucion.html`.
- **El render:** `03-video-demo/build/render-accion.mjs` graba el lab cuadro por cuadro con un **reloj falso** (los temporizadores se disparan al avanzar el reloj, cada animación CSS se pausa al nacer y se coloca en su tiempo, el SVG se fija con `setCurrentTime`): el lab no usa GSAP y no se podía adelantar como el video demo. Salida H.264 Main 4.0 + `+faststart`. ffmpeg no está instalado: se usa `imageio-ffmpeg` en un venv temporal.
- **Build v4.10 · Cómo empiezas (2026-10-16):** `lab/v12-concreto.html` → rama `como-empiezas-v410` → merge → tag `v4.10`. Verificado en producción (página, `/demo`, `/hablemos`, `/privacidad`, los tres JPG del diagnóstico y el favicon = 200). Se reusa el motor de pestañas de `#cz` (mismas clases `.cz-tab`, `.cz-stage`, `data-step`, auto-avance, acordeón ≤ 820 px); sale el plano y las vistas viejas; las nuevas llevan prefijo `.cc-` y todo su CSS va en un bloque. **Duración por pestaña:** 7.5 s, salvo la 2 (9.5 s), la 4 (9 s) y la 5 (20.5 s · tres mensajes de 6.5 s) — el script toma `d` por pestaña y lo pasa a `--cz-dur` para la barra. **Assets:** `diag-ejemplo-p1/p2/p4.jpg` (páginas del PDF de ejemplo a 48 dpi, ~50 KB c/u, solo para el abanico de fondo; las tarjetas son HTML) y `favicon.png` como avatar de WhatsApp. **Reglas que salieron:** los recortes de PDF se ven borrosos y no se leen → las tarjetas se escriben en HTML con los números del ejemplo · el isotipo a 15 px no se lee → en tamaños chicos va la *z* del favicon · el verde de WhatsApp no es de marca → menta `#D3EBE3` · las píldoras que se encienden van en el mismo reloj CSS que el texto (con JS aparte se desfasaban) · el *antes* de una transformación se ve igual de claro que el *después* y marca el problema en durazno, con tiempo para leerse (~3 s). **Celular:** la 1 apila sus dos tarjetas sin el abanico; el chat de la 3 a todo lo ancho.
- **Build v4.9 (mismo día, decisión del fundador):** rama `quitar-momento-camino-v49` → merge → tag `v4.9`. Fuera `#momento` y `#camino` (HTML guardado en `lab/_secciones-retiradas-v4.9.html`; sus estilos y scripts se quedan en `index.html` porque cada script revisa que su sección exista — verificado sin errores de consola; para regresarlas basta con pegar el bloque entre `#trato` y `#concreto`) y fuera el enlace *Demo* de la barra. Los fondos siguen alternando solos (problema crema → solución claro → concreto crema…). Verificado en producción: `/` · `/demo` · `/hablemos` · `/privacidad` = 200; la página ya no tiene `#momento`, `#camino` ni enlace a `/demo`.
- **Trampas resueltas:** el subtítulo grande del bloque 2 se encimaba con el muro → dos renglones y la cámara se abre (`translate(4%, 4.5%) scale(.92)`) · en vertical la etiqueta de Almacén caía bajo el panel de Zenet y las tres sucursales quedaban cargadas a la izquierda y muy arriba → ajustes propios bajo `html.v`.
- `data-k` nuevos: `rec · est · pro` (Cocina) y `com · prov · alm · cos` (Administración). `ON = {1:[est, alm], 2:[cos, rec], 3:[com, prov], 4:[pro], 5:[]}` · `ORDER5` con las siete.
- `.cz-plano` pasa a `grid-template-columns: 2.1fr 1fr` y `.cz-pase` a `left: 67.7%` (Piso más angosto, como el flyer) para que las cuatro de Administración quepan en un renglón en escritorio; en celular la 4ª baja de renglón y la caja crece.
- QA con un harness temporal (copia de `lab/_shot.html` que pasa `?step=N` al iframe; no se commitea).

**Desde el 27-nov la landing vive en `zenet.pro`** (la sesión del dominio, Task 64, PR #1 `ba82d3e`): og/twitter a `zenet.pro`, contactos de `/privacidad` y `/terminos` en `@zenet.pro`, `zenetapp.com` redirige (308) con la misma ruta. **Antes de tocar `zenet-landing`: `git fetch`** — esa sesión también empuja a `main` (pendientes: la línea de Resend en `/privacidad` · `chore/zenet-pro-app`, los botones de `/demo` a `mi.zenet.pro`, en el corte de la 64.7).

**Build v4.11 · footer con los enlaces del sitio** (`01-copy` v0.19 · v4.11). Rama `footer-legal-v411` → merge `--no-ff` → tag `v4.11` (2026-11-29). Verificado en producción: los cuatro footers con `.foot-nav` · `/`, `/terminos`, `/privacidad`, `/demo`, `/hablemos` = 200.
- **Marcado:** dentro de `.foot-inner`, entre `.foot-tagline` y `.foot-copy`, un `nav.foot-nav[aria-label="Enlaces del sitio"]` con tres `<a>`. El de la página actual lleva `aria-current="page"` (en teal). Mismo bloque en `index`, `terminos`, `privacidad` y `demo`; en `demo` sale la regla `.foot-link`.
- **Estilo:** fila centrada, `gap: .2rem 1.75rem`, enlaces en Hanken 500 `.9rem` `--charcoal-900`, subrayado teal al pasar el mouse, `focus-visible` con contorno teal. **≤ 560 px:** columna, un enlace por renglón con `.55rem` de relleno (tocables).

**Build v4.12 · definición nueva del hero** (`01-copy` v0.19 · v4.12). Rama `hero-definicion-v412` → merge → tag `v4.12` (2026-11-29). Solo cambia el texto de `.subhead`, con `&nbsp;` en *Carga el*, *la ingeniería* y *y más*. Con `text-wrap: balance` sola, *"Carga"* quedaba huérfana al final del segundo renglón. En escritorio son 4 renglones (antes 5) y la segunda oración abre renglón; en tablet 3; en celular 5. Verificado en producción en `zenet.pro`, `www.zenet.pro` y `zenetapp.com`: un borde de la CDN sirvió la versión anterior unos segundos, así que hay que verificar con dos pasadas.

**Build v4.12.1 · Cómo empiezas, pestaña 1 sin reinicios ni parpadeo** (`01-copy` v0.19 · v4.12.1). Rama `cz-sin-reinicio` → merge → tag `v4.12.1` (2026-11-30). Reportado por el fundador: la pestaña 1 *"se queda parpadeando varios segundos"*, con las hojas aclaradas y sin tarjetas.
- **Causa 1 · reinicios.** El IntersectionObserver de `#cz` (umbral 35 %) llamaba a `show()` cada vez que la sección volvía a entrar a la pantalla. `show()` reinicia la animación: quita `.run` y la vuelve a poner. Con un scroll corto cerca del borde, la animación se reiniciaba seguido (6 veces en 12 movimientos, medido con CDP). **Arreglo:** bandera `played`. `show()` se llama solo en la primera entrada; las siguientes llaman a `schedule()`, que reanuda el avance sin reiniciar. Medido después: 0 reinicios, tarjetas visibles al volver y avance a la pestaña 2 igual que antes, a 1440, 1280 y 390 px.
- **Causa 2 · parpadeo.** Cada `.cc-pg` tenía **dos animaciones sobre la misma propiedad**, `cc-pg*` (entrar) y `cc-dim` (aclararse), las dos con `fill-mode: both`, más `filter: saturate(.6)` animado. Chrome lo aguanta; WebKit/Safari parpadea con esa mezcla. **Arreglo:** una sola animación por hoja (`cc-pg2d` · `cc-pg4d` · `cc-pg1d`), con los mismos tiempos pasados a porcentajes de keyframe y su `animation-timing-function` por tramo. Sin `filter`. `will-change: transform, opacity` en `.cc-pg`. Sale `@keyframes cc-dim`.
- **Diseño (decisión del fundador, comparado A/B con `?hojas=fuera`, ya retirado):** las hojas terminan en **opacidad 0**, no en .55. También en el estado base de `[data-step="1"]`, que es el que se ve con *reduced motion*.
- **Reglas que salieron:** (1) **nunca dos animaciones sobre la misma propiedad en un elemento, ni animar `filter` junto con opacidad o transform**; (2) una animación que se repite al entrar a la pantalla se reproduce **solo la primera vez**; (3) el servidor local de vista previa debe mandar `Cache-Control: no-store`, o el navegador enseña la versión anterior y la prueba del fundador no sirve.
- **Cómo se midió:** Chrome headless con `--remote-debugging-port` + scripts de CDP en el scratchpad. Graban cuadros del escenario (`Page.captureScreenshot` con `clip` en coordenadas de página: `rect + scrollX/Y`), cuentan reinicios con un MutationObserver sobre la clase `run` y muestrean la opacidad con `requestAnimationFrame`. Safari no se puede automatizar aquí sin activar *Allow Remote Automation*: la prueba en Safari es del fundador.

**Build v4.13 · íconos de la app y foto de WhatsApp de Zenet** (`01-copy` v0.19 · v4.13). Rama `icono-app-v413` → merge → tag `v4.13` (2026-11-30). Verificado en producción: `favicon.ico`, `assets/icon.svg`, `assets/apple-touch-icon.png` y `assets/zenet-whatsapp-perfil.png` = 200, y las cinco páginas con la etiqueta nueva.
- **Archivos, copiados tal cual del repo de producción** (`frontend/src/app/`; md5 igual al que sirve `mi.zenet.pro`):
  - `favicon.ico` en la raíz (32 × 32).
  - `assets/icon.svg`: cuadro negro `#111` redondeado (`rx 14.08/64`) con el isotipo blanco. Con `@media (prefers-color-scheme: dark)` se invierte. Ojo: lo decide el modo del sistema, no el color de la barra de pestañas.
  - `assets/apple-touch-icon.png` = el `apple-icon.png` de la app (180 × 180, cuadro completo; iOS redondea).
- **`<head>` de las cinco páginas**, igual que la app: `<link rel="icon" href="/favicon.ico" sizes="32x32" type="image/x-icon">` · `<link rel="icon" href="/assets/icon.svg" sizes="any" type="image/svg+xml">` · `<link rel="apple-touch-icon" … sizes="180x180" type="image/png">`.
- **Avatar del chat** (`.cc-av`, pestañas 3 y 5 de *Cómo empiezas*): `assets/zenet-whatsapp-perfil.png`, la foto de perfil real de Zenet en WhatsApp. Es `zenet-whatsapp-verde.png` de la Task 59 (isotipo crema sobre `#2E6E62`) reducida a 128 px, con `background-size: cover`.
- **`assets/favicon.png` (la *z* verde) se queda:** lo usan nueve páginas de `lab/`. Si algún día se borra, cambiar antes esas referencias.
- Si el navegador sigue enseñando el ícono viejo, no es la página: guarda los íconos por días. Se verifica en una ventana privada.

**Build v4.14 · la página *Cómo empezar* sustituye a `/demo`** (`01-copy` v0.20 · v4.14 · copy de la página en `02-como-empezar/00-estrategia-y-copy.md` v0.1). Lab `lab/v13-chequeo.html` (19 al 21-dic, revisado por el fundador sección por sección) → rama `como-empezar` (commit `9ba8b9d`) → vista previa de Vercel → **PR #4**, que **mergeó el fundador** (`973222e`; a mí me está bloqueado publicar en `main`) → tag `v4.14` (2026-12-21).
- **Archivos:**
  - `como-empezar.html` **nuevo:** el lab sin `noindex`, con rutas `/assets/`, los íconos de la v4.13, og/twitter propios (`og:url` = `https://zenet.pro/como-empezar`), el script de Vercel Analytics, *Cómo empezar* con `aria-current="page"` en la barra, el botón a `/hablemos?desde=chequeo` y **sin el enlace de Instagram** (sigue en el lab).
  - `demo.html` **sale** del repo.
  - `vercel.json` gana `redirects`: `/demo` y `/demo.html` → `/como-empezar`, permanentes (308). La consulta se conserva: `/demo?x=1` → `/como-empezar?x=1`.
  - `index.html`: `<a class="nav-link" href="/como-empezar">Cómo empezar</a>` antes de *Hablemos* · `.nav-link { white-space: nowrap; }` · `@media (max-width: 420px)`: `.nav-actions` con `gap: .6rem`, `.btn-nav` con relleno `.48rem 1rem`, `.nav-link` y `.btn-nav` a `.9rem`, el logo a 21 px. Sin esto, *Cómo empezar* se partía en dos renglones a 360 px.
  - `index.html`, pestaña 01 de *Cómo empiezas*: `<a class="cz-mas" href="/como-empezar">Mira cómo funciona →</a>` al final del texto (teal, sin salto de renglón, subrayado con borde inferior). El `keydown` de las pestañas empieza con `if (e.target.closest('a')) return;`: sin eso, Enter sobre el enlace lo tomaba la pestaña y no abría la página.
  - `hablemos.html`: un bloque antes de la línea `// QA:` que, con `?desde=chequeo`, cambia el título y el subtítulo del panel, manda *Volver* a `/como-empezar`, cambia el asunto del correo y agrega el campo oculto `vino_de`. Sin el parámetro, la página es la misma de antes. Copy en `03-hablemos` §3.7.
- **Verificado en producción:** `/` y `/como-empezar` = 200 · `/demo?x=1` → 308 a `/como-empezar?x=1` · `/demo.html` → 308 · `zenetapp.com/demo` termina en `zenet.pro/como-empezar` · la barra y la pestaña 01 con sus dos enlaces · *Quiero mi chequeo* con `/hablemos?desde=chequeo` · Hablemos con el bloque del chequeo · sin Instagram · sin desbordes ni errores en computadora y celular.
- **Antes del push**, con un servidor local que imita `cleanUrls` y `redirects` de Vercel: las mismas pruebas, más imágenes sin romper y la página completa en computadora, tablet y celular.
- **La página por dentro:**
  - **Sección 1:** el restaurante se pinta una vez en `<canvas>` (uno para la radiografía y dos para la foto, que se abre como dos puertas) y solo se mueven `transform` y `opacity`; de 45 a 7 repintados por segundo. Ciclo de ~30 s. Los cuatro pasos son `<button>` y saltan a su momento.
  - **Secciones 2 y 3:** cada una con sus temporizadores y un IntersectionObserver que la arranca al entrar y la limpia al salir. Sección 2: umbral `.55` por momento en celular (`const ciclo=()=>corre(i,i);`, cada momento vuelve a correr cuando regresas a él); en computadora corre entera, se queda ~4.5 s, se desvanece (`apaga`), se limpia (`limpio`) y vuelve (ciclo de ~17 s). Sección 3: umbrales `[0, .45]`; tacha a los `350 + i·450` ms, el remate (`fin`) a los 3.2 s y se apaga a los 8.2 s; se repite también en celular. El remate entra en tiempos: la lista baja a `.45` de opacidad en .9 s → la frase sube con .45 s de retraso → el subrayado (`.resalta::before`) se dibuja desde la izquierda a los 1.25 s → *Tus papeles y tu celular* a los 1.95 s.
  - ***Reduced motion*:** todo quieto en su estado final; la regla incluye `.sin *::before` (el subrayado).
- **Reglas que salieron:**
  1. **Toda clase nueva se acota a su sección.** Dos choques en el lab: `velo` (un velo absoluto encogía la página; ahora se llama `apaga`) y `.foto` (encogió la capa de la foto de la sección 1 y dejó ver la radiografía desde el paso 1; ahora es `.burb .foto`).
  2. **Después de tocar CSS se recaptura toda la página**, no solo la sección que se tocó.
  3. **Capturas sin pantalla con la ventana normal.** Con `captureBeyondViewport: true` el IntersectionObserver ve otra cosa y la captura sale en otro estado.
  4. **Los cuadros por segundo sin pantalla no prueban fluidez** (dieron 60 y el fundador lo vio trabado): se miden repintados con DPR 2.
  5. **Un SVG que se pasa a imagen tiene que ser XML válido** (`XMLSerializer`), o el lienzo queda vacío sin avisar.
- **Pendiente:** los labs `lab/v13-chequeo.html` y `lab/v13-hablemos.html` no están en git · la rama `como-empezar` sigue en GitHub · el ícono de Instagram, cuando `@zenetpro` tenga publicaciones.

**Build v4.15 · La realidad de hoy, como en el tríptico** (`01-copy` v0.21 · v4.15). Lab `lab/v14-realidad.html` → rama `realidad-de-hoy` (`83ee397`) → **PR #7**, que **mergeó el fundador** (`8a933be`) → tag `v4.15` (2026-12-24).
- **Archivos:** `index.html` · `lab/v14-realidad.html` (con la versión anterior para comparar) · `lab/_secciones-retiradas-v4.14.html` (las tres escenas isométricas con su CSS y su script). Salen del index `.pains`, `.pain*`, `.section-end` y el script de escenas: 7 KB menos.
- **Marcado:** `section.rh#problema` (se conserva el `id`). Todas las clases nuevas empiezan con `rh-`. Café del dato y de los detalles: `--pe7: #8A5A3C`, el del tríptico, definido solo dentro de `.rh`.
- **Tarjetas:** tres columnas (máx. 1080 px), fondo `--offwhite-50`, borde fino, radio 16 px. **≤ 820 px:** una columna con el ícono a la izquierda. Entre 821 y 1080 px los títulos reservan dos renglones para que los textos arranquen a la misma altura.
- **Íconos:** SVG de 72 px (54 en celular), línea carbón, líneas secundarias en gris y **un solo detalle en durazno: el que cuenta el problema**. Persona con tres puntos conectados · hoja con lápiz y un renglón marcado · moneda mordida. La moneda son dos discos con máscara: al crecer los círculos de la máscara, las mordidas dibujan solas su contorno.
- **Animación de los íconos** (`requestAnimationFrame` sobre atributos del SVG, 2.1 a 2.75 s): al entrar arrancan con .7 s entre una y otra; después se repiten **por turnos, cada una cada 11 s**. Se desvanecen .35 s antes de reiniciar. Se pausan fuera de pantalla y con la pestaña oculta. Con cursor, se repiten al pasar por la tarjeta.
- **El 40 %:** cuenta de 0 a 40 en 2.8 s cuando el número se ve completo. **No se repite solo** (alguien leería *"Hasta 12%"*); vuelve a contar solo si salió de la pantalla y regresa. En el HTML siempre dice 40%. El ancho se reserva mientras cuenta, para que nada brinque.
- ***Reduced motion*:** no corre nada; todo sale en su versión final.
- **Verificado:** antes y después a 1440, 1240, 900, 760 y 390 px, las demás secciones miden lo mismo y no hay desbordes · producción idéntica al PR · `/como-empezar`, `/hablemos`, `/privacidad`, `/terminos` = 200 y `/demo` = 308. **Sin probar por mí:** la fluidez en un celular real.
- **Regla que salió:** un dibujo puede repetirse; un dato, no, si a medio camino dice algo falso.
