---
name: Página Cómo empezar · estrategia y copy
description: La página zenet.pro/como-empezar, "Hazle un chequeo a tu restaurante" — EN VIVO desde el 21-dic-2026 (tag v4.14). Sustituye a /demo, que ahora redirige aquí (308). Enseña cómo se empieza con Zenet: el diagnóstico como un chequeo con radiografía animada, que Zenet no es otro sistema que hay que llenar, que para empezar no necesitas nada más que lo que ya tienes, y que si no te sirve lo dejas. Qué trabajo hace, el copy verbatim, qué muestra cada animación, las decisiones con su porqué, las reglas técnicas que salieron y lo que falta. El doc de /demo (v0.2) está en _archive.
type: seo-content
last_updated: 2026-12-22
status: active
version: 0.1.1
owner: Alan Bahena
---

# Página Cómo empezar · estrategia y copy

> **Qué es:** la página que enseña **cómo se empieza con Zenet**. Se abre desde *Cómo empezar* en la barra, junto a *Hablemos*, y desde *Mira cómo funciona →* en la pestaña 01 de *Cómo empiezas* en la landing.
>
> **Estado:** ✅ **EN VIVO en `zenet.pro/como-empezar`** (2026-12-21 · tag `v4.14` · PR #4 del repo `zenet-landing`). **Sustituye a `/demo`:** `/demo` y `/demo.html` redirigen aquí con 308, así que los enlaces que ya se mandaron siguen funcionando. El doc de `/demo` v0.2 quedó en `_archive/2026-12-21_00-estrategia-y-copy-demo-v0.2.md`.
>
> **Frontera:** aquí viven **el copy, las decisiones y las reglas de la página**. El registro del build vive en `01-landing-page/02-prototipo-y-diseno.md` (*Build v4.14*). El artefacto vivo es `como-empezar.html` en el repo `zenet-landing`; el lab con el que se construyó, `lab/v13-chequeo.html`.

---

## 1. El trabajo de la página

`/demo` había dejado de ser una demo: era la antesala del análisis, con instrucciones de qué juntar. El fundador pidió una página nueva que contara **cómo se empieza**, con cinco ideas:

1. **Zenet da resultados.** No es otra herramienta en la que tienes que subir todo a mano.
2. **Empiezas desde el día 1.** En días, no en meses.
3. **Sin instalación**, sin costos ni mantenimiento en sitio.
4. **Si no te gusta, lo dejas.**
5. **El diagnóstico se presenta como un chequeo con el doctor:** los exámenes y la radiografía. Animaciones limpias, que se lean, con poco texto.

La página hace tres trabajos, en orden:

1. **Quitar el miedo a empezar.** El operador cree que un sistema nuevo es meses, instalación y su equipo capturando. La página le enseña lo contrario con imágenes, no con párrafos.
2. **Enseñar qué recibe primero.** El chequeo: cómo está hoy y por dónde empezar.
3. **Llevarlo a pedir su chequeo.** El botón va a *Hablemos* con su propia versión (§3.6).

---

## 2. Estructura

| # | Sección (`id`) | Idea | Animación |
|---|---|---|---|
| 1 | `#chequeo` · **Hazle un chequeo a tu restaurante** | El diagnóstico como un chequeo, en cuatro momentos | La radiografía del restaurante (ciclo de ~30 s) |
| 2 | `#tiempo` · **No es otro sistema que hay que llenar** | Qué recibes y cuándo | Una línea de tiempo con tres momentos |
| 3 | `#sin` · **Para empezar no necesitas** | Lo que no necesitas | Cinco cosas que se tachan y el remate |
| 4 | `#cierre` · **Si no te sirve, lo dejas** | Sin riesgo, y el botón | Sin animación |

**Las entradas:** *Cómo empezar* en la barra de la landing (texto, junto al botón *Hablemos*) · *Mira cómo funciona →* al final del texto de la pestaña 01 (*Tu diagnóstico inicial*) de *Cómo empiezas* · `/demo` (308).

---

## 3. El copy, verbatim

### 3.1 Meta

- **`<title>`, og:title y twitter:title:** Hazle un chequeo a tu restaurante — Zenet
- **description, og:description y twitter:description:** Mándale a Zenet tus papeles como los tengas. Te dice cómo está tu operación y por dónde empezar.
- **og:url:** `https://zenet.pro/como-empezar` · **og:image:** la de la landing (`/assets/og-image.png`).

### 3.2 Barra y footer

- **Barra:** logo · **Cómo empezar** (marcado como la página actual) · **Hablemos**.
- **Footer:** el de la landing (v4.11): *El sistema operativo del back-of-house de tu restaurante.* · Hablemos · Términos de uso · Aviso de privacidad · *© 2026 Zenet® · Marca registrada ante el IMPI*. **Sin el ícono de Instagram** (§5, #13).

### 3.3 Sección 1 · el chequeo

> **Hazle un chequeo a tu restaurante.**
> Mándale a Zenet tus papeles como los tengas. Te dice cómo estás y por dónde empezar.

**Los cuatro pasos** (debajo de la escena; se iluminan con la animación y, al tocarlos, saltan a ese momento):

1. Mandas lo que tienes
2. Zenet lo ve por dentro
3. Te pregunta, no supone
4. Te dice por dónde empezar

**Lo que se lee dentro de la animación:**

| Momento | Textos |
|---|---|
| 1 · Mandas lo que tienes | Los papeles: **Tu libreta · Tu menú · Tus facturas · Tu Excel**. Vuelan al núcleo de Zenet |
| 2 · Zenet lo ve por dentro | La radiografía del restaurante. Leyenda: **Por escrito** (teal) · **En la cabeza de alguien** (durazno, con una cabeza). Por escrito: *Recetas · Inventario · Costos · Ventas*. En la cabeza de alguien: *Compras · Procesos* |
| 3 · Te pregunta, no supone | Chat: **Zenet** *El cierre de cocina, ¿lo tienes por escrito?* · **Tú** *Sí, en una libreta.* → la etiqueta pasa a **✓ Procesos · lo dijiste tú** |
| 4 · Te dice por dónde empezar | Tarjeta **Tu diagnóstico:** **Food cost 34.6 %** · *Arriba del rango* · *Unos **$9,600 al mes** arriba del máximo* · **El mismo insumo, dos precios** · *Aguacate: $48 y $57 el kilo* · **Tus compras viven en la cabeza de alguien** · *Hoy se pasan a mano, factura por factura*. Abajo, en teal: **1 · Por dónde empezar · Empieza por tus compras** · *Mándale tus facturas por WhatsApp* |

En la escena: **Ejemplo · datos ficticios**.

### 3.4 Sección 2 · el tiempo

> **No es otro sistema que hay que llenar.**
> Tú revisas, no capturas.

| Cuándo | Qué | Lo que se ve |
|---|---|---|
| **El mismo día** | **Tu diagnóstico** | La tarjeta del chequeo en chico: *Food cost 34.6 % · Arriba del rango* y *1 · Empieza por tus compras* |
| **La primera semana** | **Tus compras al día** | Una burbuja **Tú** con la foto de una factura → Zenet la lee → **Tus precios**: *Aguacate $57 / kg · Limón $32 / kg · Aceite $41 / L* → **✓ Revisado por ti** |
| **Después** | **Tu operación en orden, área por área** | El restaurante se pone en orden en seis áreas: *Compras · Recetas · Inventario · Costos · Ventas · Procesos*. Compras va primero y empieza en durazno, como en el chequeo |

Pie: **Ejemplo · datos ficticios**.

### 3.5 Sección 3 · lo que no necesitas

> **Para empezar no necesitas**
> ~~Instalar programas~~ · ~~Cambiar tu POS~~ · ~~Comprar equipo~~ · ~~Pagar instalación~~ · ~~Esperar meses~~
>
> **Solo lo que ya tienes.**
> *Tus papeles y tu celular.*

### 3.6 Cierre

> **Si no te sirve, lo dejas.**
> Tus datos son tuyos.
>
> **[Quiero mi chequeo]** → `/hablemos?desde=chequeo`
> Te contesta Alan, el fundador.

**La versión de Hablemos que abre este botón** (el copy completo está en `01-landing-page/03-hablemos-estrategia-y-copy.md` §3.7): *Empecemos tu chequeo.* · *Cuéntanos de tu restaurante. Te responde el fundador — no un equipo de ventas.* · *Volver* regresa a esta página · el correo llega con el asunto *Nuevo interesado — Chequeo (página Cómo empezar)* y el campo `vino_de`.

---

## 4. Las animaciones

| Sección | Cómo corre | En celular | Se repite |
|---|---|---|---|
| **1 · El chequeo** | Ciclo de **~30 s**: los papeles vuelan al núcleo → el núcleo abre la radiografía hacia los dos lados → el chat → la tarjeta. Al salir *Por dónde empezar*, la etiqueta de Compras late una vez. Los pasos se iluminan en su momento | Igual, en una sola columna | Siempre, mientras está en pantalla |
| **2 · El tiempo** | La línea avanza como el tiempo; cada momento corre su escena (~11 s en total) | La línea va vertical y cada momento corre cuando se ve | En computadora: ~4.5 s quieta al final → se desvanece → vuelve a correr (ciclo de ~17 s). En celular: cada momento vuelve a correr cuando regresas a él |
| **3 · Lo que no necesitas** | Se tachan una por una. Después, en tiempos: la lista se atenúa → *Solo lo que ya tienes* sube despacio → el subrayado la recorre de izquierda a derecha → aparece *Tus papeles y tu celular* (~2.5 s) | Igual (la sección cabe en una pantalla) | ~5 s quieta → se desvanece → vuelve a tachar. También en celular |
| **4 · Cierre** | Sin animación | — | — |

Todas empiezan al entrar a la pantalla y se reinician al salir. Con *reduced motion* se ven en su estado final, quietas.

---

## 5. Decisiones

| # | Decisión | Por qué |
|---|---|---|
| 1 | **Se llama *Cómo empezar*** (21-dic, decisión del fundador) | *"Onboarding"*, la primera idea, es palabra interna y en inglés. *Cómo empezar* es la pregunta del operador y deja claro que la página es para él |
| 2 | **Sustituye a `/demo`, con redirección permanente** (21-dic, decisión del fundador) | `/demo` ya no era una demo. Run-sheets y mensajes ya enviados la enlazan: el 308 los trae aquí. `demo.html` sale del repo |
| 3 | **El diagnóstico es un *chequeo*** | Como ir con el doctor: exámenes y radiografía. *Chequeo*, no *consulta*: a consulta se va enfermo (misma decisión que la pestaña 01 de la landing, v4.10) |
| 4 | **El restaurante en radiografía: por escrito (teal) y en la cabeza de alguien (durazno)** | Enseña el problema sin decir *"no tienes sistema"*: su sistema existe y vive en personas. Nunca *falta de X*. El durazno marca la tensión; el teal es solo de Zenet |
| 5 | ***Tus facturas* es un montoncito de facturas en papel, no un celular** | El celular se leía como un ticket y como *"necesitas una app"* |
| 6 | **El núcleo aparece cuando vuelan los papeles, más chico y sin anillo** | Al principio parecía un botón de reproducir y tapaba a una persona |
| 7 | **El chat dice quién habla** | *Zenet* con su foto de WhatsApp; *Tú* en beige, junto a la persona. Sin eso, no se sabía quién preguntaba |
| 8 | **La tarjeta: food cost con su cifra en pesos, el mismo insumo a dos precios y las compras en la cabeza de alguien. Sale nómina** | Las tres cosas salen de sus documentos. La cifra en pesos es *lo que hoy estás arriba del techo*, la regla del diagnóstico v2 (§1 · §3). Ventas ficticias de $600K |
| 9 | ***Hoy se pasan a mano, factura por factura*, sin número de horas** | Ni el spec del diagnóstico ni el onboarding v3 preguntan cuánto tiempo toma. Si el onboarding agrega esa pregunta, entra *"unas 6 horas al mes · lo dijiste tú"* |
| 10 | ***Por dónde empezar* = tus compras, por WhatsApp** | Es una instrucción, y Compras por WhatsApp ya funciona. Regla de `/demo` que sigue viva: **la narrativa puede describir el camino; las instrucciones solo pueden pedir lo que ya funciona** |
| 11 | **Los plazos *El mismo día · La primera semana* y *Esperar meses* se publicaron tal cual** (21-dic, decisión del fundador) | El fundador los dejó así al publicar. **Sin *"menos de 10 minutos"*** hasta medirlo con el onboarding v3 |
| 12 | ***Tus datos son tuyos*, sin *"y te los llevas"*** | La app todavía no deja descargarlos. Se agrega cuando lo haga |
| 13 | **Sin el ícono de Instagram por ahora** | El fundador lo pidió para hacer comunidad. Recomendación: ponerlo cuando `@zenetpro` tenga publicaciones; una cuenta vacía resta. Está hecho en el lab. **Abierto** |
| 14 | **El botón dice *Quiero mi chequeo* y lleva a *Hablemos* con su versión del chequeo** | El operador pide lo que acaba de ver. *Hablemos* de la barra no cambia |
| 15 | ***Te contesta Alan, el fundador*** | La misma promesa de *Hablemos* (decisión #5 de ese doc): se cae el día que deje de ser cierta |
| 16 | **Las secciones 2 y 3 se repiten** (a pedido del fundador) | Quien llega a media animación la alcanza a ver completa. En celular la sección 2 corre por partes, porque dos partes reiniciándose a destiempo se veía revuelto |
| 17 | **Cada escena con números dice *Ejemplo · datos ficticios*** | Misma regla de la landing. Cero colores de alerta |
| 18 | **Las dos animaciones del restaurante llevan las seis áreas** (22-dic, idea del fundador · PR #5) | Son las mismas de la portada del tríptico v0.2. En la radiografía entra *Ventas*, por escrito: ya está en el reporte de su POS. En *Tu operación en orden* entran *Ventas* y *Procesos*. Procesos todavía no corre en Zenet: ahí describe el camino (*Después*), no pide nada |

---

## 6. Reglas técnicas que salieron

- **El restaurante se pinta una sola vez en un `<canvas>` y solo se animan `transform` y `opacity`.** Con el SVG animado la escena se trababa (45 repintados por segundo); así baja a 7.
- **Los cuadros por segundo en Chrome sin pantalla no prueban fluidez:** dieron 60 y el fundador lo vio trabado. Se miden los repintados, con DPR 2.
- **Un SVG que se pasa a imagen debe ser XML válido** (serializado con `XMLSerializer`). Si no, el lienzo queda vacío sin avisar.
- **Toda clase nueva va acotada a su sección.** Pasó dos veces: `velo` (un velo absoluto encogía la página; ahora se llama `apaga`) y `.foto` (encogió la capa de la foto de la sección 1 a un cuadrito y dejó ver la radiografía desde el paso 1; ahora es `.burb .foto`).
- **Después de tocar CSS se recaptura toda la página, no solo la sección.**
- **Cada animación con sus propios temporizadores**, y un IntersectionObserver que la arranca al entrar y la limpia al salir.
- **Captura sin pantalla con la ventana normal.** `captureBeyondViewport: true` cambia lo que ve el IntersectionObserver y la captura sale en otro estado.
- **Para probar las redirecciones en local** hace falta un servidor que imite `cleanUrls` y `redirects` de Vercel.

---

## 7. A vigilar

- **Los plazos.** La página sale del **onboarding v3** (Task 68 del repo de producción), que al 19-dic no estaba en producción. Cuando corra con operadores, revisar que *El mismo día* y *La primera semana* sigan siendo ciertos.
- **El rango de margen.** Con el onboarding v3 pasa a 3–12 %; la pestaña 01 de *Cómo empiezas* en la landing dice 8–12 %. Esta página no lo muestra.
- **La cifra de *Unos $9,600 al mes*** depende de las ventas ficticias ($600K). Si cambia el ejemplo, se recalcula.

---

## 8. Pendientes y decisiones abiertas

| # | Pendiente | Cuándo |
|---|---|---|
| 1 | **El ícono de Instagram** en el footer | Falta la decisión del fundador. Recomendación: cuando `@zenetpro` tenga publicaciones |
| 2 | **Los labs `lab/v13-chequeo.html` y `lab/v13-hablemos.html`** no están en git | Decidir si se guardan en `lab/` o se borran |
| 3 | **La rama `como-empezar`** sigue en GitHub | Se puede borrar: ya está en `main` |
| 4 | **Un número en *Hoy se pasan a mano*** | Si el onboarding agrega la pregunta de tiempo (§5, #9) |
| 5 | ***Y te los llevas*** en el cierre | Cuando la app deje descargar los datos |

---

## 9. Cross-references

| Doc | Relación |
|---|---|
| `_archive/2026-12-21_00-estrategia-y-copy-demo-v0.2.md` | La página que esta sustituye (`/demo` v0.1 y v0.2) |
| `01-landing-page/01-copy.md` **v0.20** · v4.14 | *Cómo empezar* en la barra y *Mira cómo funciona →* en la pestaña 01 |
| `01-landing-page/02-prototipo-y-diseno.md` **v4.14** · *Build v4.14* | El build, la verificación en producción y las reglas |
| `01-landing-page/03-hablemos-estrategia-y-copy.md` **v0.2** · §3.7 | La versión de *Hablemos* que abre *Quiero mi chequeo* |
| `Product Strategy/_context/06-experience-y-roadmap/01-diagnostico-v2-spec.md` | De dónde sale la tarjeta del chequeo: cifras en pesos, el mismo insumo a dos precios, *por dónde empezar* |
| `Branding/_context/04-voice-and-tone/vocabulario.md` | *Chequeo*, *a mano*, sin *falta de* |
| Repo `zenet-landing` · `como-empezar.html` · `vercel.json` | El artefacto vivo y las redirecciones |
