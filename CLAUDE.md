# CLAUDE.md — Zenet Strategic Operations

## 1. Project Overview

This is the **founder strategic operations workspace for Zenet**. It centralizes brand foundation, market research, product strategy, go-to-market operations, capital planning, content templates, standard operating procedures, and Claude Code skills that automate recurring strategic and marketing work — organized by discipline into three layers: **Foundation** (brand · research) · **Strategy** (product strategy + GTM + capital) · **Execution** (marketing channels).

This is **not** a software project. It contains documentation, templates, and slash-command skills. The Zenet production software (Next.js + FastAPI + Supabase) lives in a separate repository (see section 9, Data Connections).

**Designed for collaboration between humans and AI agents.** The workspace is structured so that any contributor — Alan, a freelancer, or a Claude Code agent starting from zero — can pick up a strategic or marketing task and execute it consistently with Zenet's brand, voice, and strategy. Every doc declares its purpose in frontmatter; every department follows the same pattern; every strategic decision is documented with a pointer to its source.

**Why "strategic operations" not "marketing":** pre-PMF, founder roles collapse — Alan operates as founder + CEO + product strategist + marketing lead simultaneously. The workspace reflects that reality. At Series A+ when dedicated heads of product / marketing / sales exist, this workspace may split. For now, single source of truth wins over organizational orthodoxy.

**Disciplines this workspace supports (or will support via skills):**

**Foundation layer:**
- Brand strategy, story, voice and tone
- Market research and analysis (industry · customer · competitive · trends · insights)

**Strategy layer:**
- Product strategy (VP design · features · scope · pricing · offer)
- Go-to-market operations (sales motion · outreach · partner ecosystem)
- Capital planning and fundraising (milestone-anchored roadmap · investor pipeline · narrative arc)

**Execution layer:**
- Analytics and reporting
- Email and CRM campaigns
- SEO and content
- Social media content creation

If you're an AI agent reading this for the first time, jump to section 12 ("How to use this project") for a fast start.

---

## 2. Most Recent Work

**As of 2026-12-24:**

- **Landing v4.15 EN VIVO (24-dic · tag `v4.15` · PR #7 de `zenet-landing`, mergeado por el fundador):** *La realidad de hoy* se rehízo como en el tríptico v0.2: tres tarjetas con íconos propios animados, *El mercado está cambiando · Hasta 40%* (CANIRAC, con fuente) y el cierre *Este es el trabajo que Zenet carga contigo*. Salen las escenas isométricas (guardadas en `lab/_secciones-retiradas-v4.14.html`). Docs: `00-estrategia` **v0.4.1** · `01-copy` **v0.21** · `02-prototipo-y-diseno` **v4.15**.

**As of 2026-12-22:**

- **Cómo empezar con las seis áreas (22-dic · PR #5 de `zenet-landing`, mergeado por el fundador, sin tag):** *Ventas* en la radiografía, y *Ventas* y *Procesos* en *Tu operación en orden*. Doc `02-como-empezar` v0.1.1.
- **Tríptico v0.2 (21-dic · `_templates/triptico-fase-a_v02-borrador.html` → `_export/triptico/triptico_v02.pdf`):** las dos caras nuevas, con `zenet.pro`. Interior: *La solución* y *Cómo funciona* (la radiografía · compras desde el día 1 · finanzas, mes por mes · inventario y pedidos, *En construcción* · el núcleo).

**As of 2026-12-21:**

- **Landing v4.14 EN VIVO: la página *Cómo empezar* sustituye a `/demo` (21-dic · tag `v4.14` · PR #4 de `zenet-landing`, mergeado por el fundador).** `zenet.pro/como-empezar`, *Hazle un chequeo a tu restaurante*: el diagnóstico como un chequeo con la radiografía animada del restaurante (por escrito / en la cabeza de alguien) → *No es otro sistema que hay que llenar* (el mismo día · la primera semana · después) → *Para empezar no necesitas* (cinco cosas tachadas · *Solo lo que ya tienes*) → *Si no te sirve, lo dejas* con el botón **Quiero mi chequeo**. `/demo` y `/demo.html` redirigen con 308. Entradas desde la landing: ***Cómo empezar* en la barra**, junto a *Hablemos*, y *Mira cómo funciona →* en la pestaña 01 de *Cómo empiezas*. *Hablemos* tiene una versión del chequeo (`?desde=chequeo`, con su propio asunto de correo). Sin el ícono de Instagram hasta que `@zenetpro` tenga publicaciones (falta la decisión del fundador). **Docs:** `02-demo/` pasó a **`02-como-empezar/`** con su doc nuevo **v0.1**; el de `/demo` v0.2 quedó en su `_archive/` · `01-copy` **v0.20** · `02-prototipo-y-diseno` **v4.14** · `03-hablemos` **v0.2**. Los labs `v13-chequeo.html` y `v13-hablemos.html` no están en git.

**As of 2026-11-30:**

- **The landing moved to `zenet.pro` (27-nov · domain session, Task 64)** — `zenetapp.com` redirects (308) with the same path; company email is `@zenet.pro`; the app will live at `mi.zenet.pro` (cut at Task 64.7). The other session also pushes to `zenet-landing` `main`: **`git fetch` before touching it.**
- **Landing v4.11 → v4.13, all live on `zenet.pro` (29/30-nov · tags `v4.11` · `v4.12` · `v4.12.1` · `v4.13`):** footer with *Hablemos · Términos de uso · Aviso de privacidad* and *© 2026 Zenet® · Marca registrada ante el IMPI* · **new hero definition** (→ §4) · *Cómo empiezas* tab 1 no longer restarts or flickers, and the diagnosis pages fade out when the cards appear · the app's icons (favicon + apple-touch) and Zenet's real WhatsApp profile photo as the chat avatar. Docs: `01-copy` **v0.19** · `02-prototipo-y-diseno` **v4.13**. The first-touch flyer no longer carries the same definition: align it when it is reprinted with `zenet.pro`.

**As of 2026-11-22:**

- **Since 2026-10-26: no field activity.** The founder is focused on finishing the Zenet software: the sales section, the onboarding, and **preparations (sub-recetas) in the onboarding** as the base for Estandarización — the first product request from a perfil ③ owner (Jonathan Buelna, 23-oct). The Fase A plan for 26-oct–1-nov did not happen (visit to Jonathan · message to Javier González · last messages to Mike, Betuccini and Ana); **Notion has not been updated since 26-oct**. Last retro: `09-bitacora` v0.14 (19–25 oct) · `10-scorecard` v0.11.
- **Dominio decidido: `zenet.pro`** (22-nov · decisión del fundador; respaldo sugerido `zenetai.com`). **Migrated 27-nov** (see above): `zenetapp.com` is now a permanent redirect and `go.zenetapp.com` stays alive for the printed QR codes. → §4 *Ventas* · memory `dominio-y-marca-zenet`.

**As of 2026-10-26 (17-sep → 26-oct, registered late):**

- **Landing v4.1 → v4.10, all live (5–16 oct · tags `v4.1`…`v4.10`):** the demo video instead of the five steps · *La realidad de hoy* in three problems (the flyer's) · hero isométrico animado · ***La solución*** with the video «Zenet en acción» (vertical 4:5 on phones) · out go *El momento*, *El camino* and *Demo* from the nav (kept in `lab/`) · ***Cómo empiezas*** with five animated tabs. Docs: `01-copy` **v0.18** · `02-prototipo` **v4.10**. → §4 *Identidad visual* (v4.1–v4.10 entries).
- **Three videos (`SEO and Content/_context/03-video-demo/`, NEW):** video demo v1.0 (71 s · 3-oct) · pitch v1.0 (2:02) · «Zenet en acción» v0.3 (54 s · in the landing since v4.8).
- **The offer, in three steps:** fixed price $2,000 + IVA from month 1 (5-oct) → list price $4,000 (8-oct) → **paquete fundador** (21-oct: 3 users per sucursal or CEDIS · extra user $250 · lo de hoy no sube · lo nuevo, a la mitad). **Sales kit up to date:** kit de bienvenida **v0.3** (4 pages, 16 clauses, third person, signature) · flyer SF **v0.3** (carta) · script **v0.2** · `12-proceso` **v0.1.2** · **tríptico v0.1** (informative, no price) · flyer de primer toque v0.22 · tarjeta.
- **Fase A:** **Alma Verde** — the strongest session (demo 7-oct), the Cacho documents arrived complete, **the Cacho diagnosis was done with real documents**, but the owners did not show up at the 23-oct brunch (next step: write to Carlos) · **IDEA MX brunch (23-oct)** → two possible Socios Fundadores, declared interest: **Jonathan Buelna** (mariscos) and **Javier González** (restaurante-bar, Ensenada) · **CFDI confirmed** by the accountant. **N = 1 (Miguel) · perfil ③ at zero for 16 weeks · 0 paid Socios Fundadores.**
- **Diagnóstico v2 spec v1.4.1** (28-sep · pág. 4 rediseñada) — the sales example is the first-month mock.

**As of 2026-09-16:**

- **`04-go-to-market/12-proceso-de-ventas-fase-a.md` v0.1 CERRADO (15-sep) — el tríptico completo: ICP (doc 11) → landing v4 → ventas (doc 12).** Escrito sección por sección sobre la estructura del fundador: **script ensayable** (Discovery · Pitch · Cierre · Navegar el final · Objeciones, cada uno con *Qué busco / Lo que digo / Qué escucho*) + **pipeline de 9 etapas y 9 conteos** (contactados → respondieron → sesiones → discovery→pitch → ofertas dichas → síes → pagados → diagnósticos → activos al mes 2). **La oferta Socio Fundador (retro 13-sep):** mes 1 **$2,500 + IVA** (diagnóstico de la operación + Compras con sus facturas + Alan semanal) · desde el mes 2 **$1,500 + IVA por sucursal, fijo para siempre** · **5 lugares** · sin compromiso · precio no negociable · única concesión: se paga hoy y, el día de la entrega, si el diagnóstico *"no te dice nada que te sirva"*, se regresa el mes 1 completo. **Guión ≠ doc 12:** el guión v0.6 conoce al ICP con el Mom Test; el doc 12 vende — dos instrumentos, no se fusionan.
- **El kit físico de venta (16-sep · `Product Strategy/_templates/*.html` → `_export/*.pdf` vía Chrome headless `--print-to-pdf`):** **`script-sesion-de-venta-fase-a`** (5 páginas, formato run-sheet con beats y cheat-sheet) · **`flyer-socio-fundador`** (media carta · logo charcoal · precio $2,500/$1,500 · QR con `segno` · pie *"© 2026 Zenet® · Marca registrada ante el IMPI · Programa limitado a los primeros Socios Fundadores"*) · **`kit-bienvenida-socio-fundador`** (2 páginas: fechas · qué mandar · cómo se paga · *"Lo que acordamos"* con las **reglas de tiempo y cobro** — el mes 1 corre desde la entrega · fecha de corte mensual · pago por adelantado con 5 días · pausa sin recargos · 30 días → lugar liberado). Logo vectorizado del EPS del brandbook → `Branding/_context/assets/logos/zenet-imagotipo-teal.svg`. CLABE/beneficiario y facturación quedan `[Provisional]` hasta el banco y el contador.
- **`mensajes-outreach-fase-a` v0.3** — el diagnóstico se paga, así que **el primer toque (#9) lleva el diagnóstico de ejemplo ADJUNTO y pide el café de 20 minutos** (*"cómo se vería el tuyo"*); el #7 (cinco facturas gratis) se acota a conseguir material del ejemplo — **supersede el ask #1 del 10-sep**. **`10-scorecard` v0.5** — **§2.2 el embudo de ventas** como tabla propia (9 conteos + Σ desde el 14-sep; validación y venta en el mismo doc, tablas distintas); la skill del domingo pide los nueve. **`02-programa` y `01-modelo` v0.1.1** — nota de campo con las **cinco desviaciones** de la oferta al canon (la 5ª: el acuerdo es el kit + *"va"* por WhatsApp, no MSA + DocuSign); gradúan a v0.2 con el primer SF pagado.
- **Marca: el registro de Zenet ante el IMPI fue OTORGADO (14-sep)** → `Zenet®` permitido en materiales (flyer y kit ya lo llevan; la landing cuando se toque). **Archivados 16-sep** en `_templates/_archive/`: `criterios-icp-y-design-partner-fase-a` · `guion-pitch-deck-v0.1` · `guion-reunion-canirac-fase-a`; la edición de campo del ICP salió de git a `_export/`. Bitácora **v0.8** (13-sep · sesión paralela). **Pendiente:** push del workspace · PDF del diagnóstico de ejemplo (dependencia del #9) · link Dub · CLABE.

**As of 2026-09-10:**

- **Landing v4 ✓ EN VIVO en `zenetapp.com` (tag `v4.0`) 2026-09-10** — 10 secciones en `index.html` (merge `--no-ff` v4→main · verificado en producción: `/` · `/demo` · `/privacidad` · `/hablemos` · OG = 200). Las nueve piezas de `lab/` se integraron en la página: **§2 El momento** sube desde §7 con el dominó, los dos datos y la gráfica de compras · **§3** cinco tarjetas + remate · **§4** copy nuevo, sin capturas (variante C: *§4 promete, §5 prueba*) · **§5 El camino** con **Etapa 1 nueva** (factura al chat → tus precios, 4 beats), **Etapa 2 nueva** (7 beats: análisis → hallazgos → recetas → inventario → equivalencias → sucursales), **Etapa 3** con el dominó y **puntos de progreso en las tres escenas** (defecto que hoy existe en producción: nadie sabe en qué beat va), y **la consulta CONSERVADA** como cierre · **§6 En concreto** (nueva, 5 tarjetas) · **§7** recalibrada al ICP (*Recuperas tu cabeza* entra, *Creces sin multiplicar el caos* sale) · §8-10 sin cambio. **284 KB la página completa** (todas las escenas son SVG + CSS, cero capturas), móvil verificado a 390 px y en el teléfono del fundador, meta/OG al marco de la v4, CSS muerto y `app-catalogos.png` fuera. **Gate levantado con una condición (10-sep):** el **PDF ya corre**; **Compras y WhatsApp no todavía** (el fundador los está terminando). **Decisión canónica: la narrativa puede describir el camino; las instrucciones solo pueden pedir lo que ya funciona** — la landing se publica tal cual (si preguntan en la mesa, *"eso entra esta semana"*), y **`/demo` paso 04 lleva la píldora *En construcción*** porque ahí se le pide al operador que mande una factura. **v4.1 pendiente:** retirar esa píldora · las capturas reales (entran sin mover el layout) · refrescar el caché de OG.
- **`/demo` v0.2 — re-encuadrada para la v4** (`SEO and Content/_context/02-demo/00-estrategia-y-copy.md`). Dejaba de ser cierto que fuera *"la primera etapa del camino"* (la Etapa 1 es ahora Compras + WhatsApp). **Corrección de secuencia del fundador:** Compras **no es la puerta del demo, es lo primero que se toca ya dentro** — así que entra como **paso 04** del proceso (*"le mandas tu primera factura por WhatsApp, el mismo día"*), no como bloque antes del ask de documentos. El reloj se acota a *"del primer documento a tu análisis: menos de 10 minutos"* · el **PDF que se lleva** entra en el paso 03 y en *Qué vas a ver* · la letra honesta pasa de *"primera etapa"* a **qué corre hoy / qué todavía no** · hero nuevo (**"Verás los números reales de tu operación — y qué te está costando no verlos"**, titular del fundador; se descartó *"cómo mejorarlos"* por el veto *Zenet extrae, nunca propone*) · y en la landing el enlace *"Mira cómo funciona →"* **baja de la Etapa 1 a la Etapa 2**.
- **Docs de la landing al día:** `00-estrategia` **v0.4** (D0 dos entradas · D1 cifras de contexto · arquitectura de 10 secciones) · `01-copy` **v0.5** (10/10 secciones, escritas y aprobadas una por una) · `02-prototipo-y-diseno` **v4.0** con **§G-bis, el build registrado**. **`mensajes-outreach-fase-a` v0.2**: el ask #1 pasa de *una llamada* a **"mándame fotos de tus últimas 5 facturas"** · **#7 nuevo** (el ask de la factura, con su regla: se paga en 48 h o no se manda) · **#8 nuevo** (conocido de conocido, doble ask) · **#5 redactado** (seguimiento de hilo frío · variante viva para Juanjo) · **#4 LinkedIn reencuadrado**: refuerzo o insiders, **nunca primer toque** con el perfil ③.
- **La fuente del 40% VERIFICADA — y corregida.** *"Restaurantes absorben alzas de hasta 40%…"* — **El Imparcial · Dinero · 12-ago-2026 · Diyeth Arochi**; la cifra la da **Ignacio Alarcón Rodríguez Pacheco, presidente de CANIRAC**, y es **NACIONAL, no de Tijuana** (nuestra atribución decía Tijuana: era falsa). Primer semestre 2026, sobre carne de res, lácteos, verduras, jitomate y **aguacate**. La nota además regala el mecanismo que §2 quería enseñar —*el menor consumo impide subir los precios del menú, así que el alza la absorbe el restaurante*— y tiene gemela local (El Imparcial Tijuana, 22-mar-2026). **Retirado por falta de fuente publicada: el *"6-20% de costos operativos"*** — la nota de CANIRAC Tijuana que lo respaldaría existe (Uniradio, 18-ago-2026, Rebeca Aguilar) y confirma lo cualitativo, pero no publica el porcentaje.
- **Tres reglas nuevas que salieron del build** (en el spec §G-bis y §H): **(1)** en las secciones de tarjetas (§3 · §4 · §6) **el cuerpo va corto y el remate en negritas** — cuando una tarjeta se ve "grotesca" o "muy junta", el problema es el texto, no la caja; **(2)** al mover CSS entre `lab/` y el index se copia **por bloque, nunca filtrando por selector** — el filtro pierde los `@media` y los `@keyframes` (un `@media (prefers-reduced-motion)` desenvuelto mató la animación del chat sin dar error); **(3)** `lab/_shot.html` = harness de captura del index (`?sel=#seccion` o `?full=1`), y en headless los estados finales se capturan con `--force-prefers-reduced-motion` — el movimiento solo se juzga en navegador real.

**As of 2026-09-08:**

- **El ICP de la Fase A se redefine — `04-go-to-market/11-icp-hipotesis-fase-a.md` v0.1 NEW (draft) + su edición de campo (PDF de 12 páginas).** Escrito desde el borrador del fundador con los aprendizajes de las 5 sesiones (jul-ago) y pulido bloque por bloque contra el canon. **Es un experimento, no el ICP canónico**: los docs de research (`04-segmentacion` · `05-perfil-de-cliente-ideal` · `00-customer-profile`) quedan intactos hasta que el experimento gradúe. **La apuesta:** operador **chico (1-2 sucursales · 3 aceptable), que carga la operación él mismo, joven y abierto a lo digital** — early adopters primero, restaurantes tipo Alma Verde después con disparador medible (2-3 SF del perfil ③/② con retención al Mes 3). **El eje de segmentación es el nivel de estandarización previa:** perfil ③ sin estandarizar = centro · ② alta cocina y ②b cafetería *con cocina propia* = adyacentes · ① estandarizado = carril de producto, no suma al N. **Separa dónde buscar (targeting: joven · canales tibios · CETYS · conocidos de conocidos · LinkedIn no como primer toque) de quién califica (fit: 3 eliminatorios + 6 calificadores).** **Regla de conteo §2.3:** suma al N quien pasa los 3 eliminatorios y ≥4 de 6 calificadores; el gerente/chef valida H1-H4, **solo el que paga valida H6 e intent**; N por cuenta. Aplicada: **Miguel entra (5/6) · Alma Verde sale (perfil ①) · JP fuera (formalidad)**. §7 = cómo se valida en la mesa (preguntas *"última vez"* por problema — dos del fundador: insumo que subió + qué hizo · rotación · el orden de 25 min · **el precio se dice, no se pregunta**, con el punto y no en el primer café · el ask · registro en H canon). Ventas $200K-2M/mes `[Hipótesis]` con H6 bajo vigilancia < $300K.
- **`10-scorecard-fase-a` v0.3** — recontado contra el ICP de Fase A: **1 conversación · 0 compromisos · 0 intent** (antes 1·1·1 con Alma Verde) · fila nueva del experimento *"hay de dónde extraer"* (0 de 0) · **H6 se lee en dos partes: pozo y precio** · intent-to-join = *conociendo el precio* · §1.1 con columna *qué hipótesis mide* · decisiones #1 y #2 cerradas. La skill `/scorecard-fase-a-semanal` sincronizada (regla §2.3 · H6 partida · pregunta por el precio).
- **Pipeline de producción de PDFs sin motor:** pandoc → HTML con CSS de marca (Onest/Hanken · teal) → **Chrome headless `--print-to-pdf`**. La edición de campo (`11-…_edicion-de-campo.md` → `_export/…pdf`) se regenera con dos comandos documentados en su cabecera; el PDF vive en `_export/` (gitignored).
- **Pendiente que este bloque deja escrito (`11` §8.3):** ~~realinear `_templates/guion-conversacion-y-demo-fase-a.md` a §7~~ ✅ **v0.6 (9-sep)** · `criterios-icp-y-design-partner` superseded para la Fase A **(sigue pendiente)** · `plantilla-runsheet` con los 9 checks **(sigue pendiente)** · ~~`mensajes-outreach` al ICP nuevo~~ ✅ **v0.2 (10-sep)**. Y la retro fijó el orden: **doc 11 → copy v0.5 / landing v4 → proceso de ventas v0.1.**

**As of 2026-09-02:**

- **Landing v3.3 ✓ EN VIVO (`zenetapp.com` · tag `v3.3`)** 2026-09-02 — **pasada de copy del fundador, sección por sección** (11 cambios + 1 retiro) + **animación nueva**. §3 pasa del mercado al costo humano: *"Lo más caro de tu operación no se compra. **Se carga.** / Nadie te ayuda a construir tu sistema, a mantenerlo ni a ejecutarlo."* · las 4 tarjetas reescritas (t1 cierra en *"corre con tu energía"* · t2 *"Todo se sostiene, pero nada se conecta"* · t3 *"años y dinero"* · t4 absorbe *"se lleva lo que sabía"*) · figuras con **brecha punteada** (§3 c3 y §6 c2 = la pérdida dibujada, sin signo de pesos). §5 **El camino baja a 3 etapas ciertas y CERO tags**: la Etapa 3 deja de ser automatización y pasa a **mantenimiento ante el cambio — el dominó** (5 beats: entra un cambio → turbulencia → Zenet recompone → "Al día"; el pill rota entre los 4 cambios del copy; **las piezas se sacuden y el núcleo no se mueve**). La automatización sale de §5 y sobrevive solo en el paso 04 del trato, con su tag — **el reloj del día se conserva en `lab/etapa3.html`**. §7 abre con el cambio de mercado, **sin una sola cifra**. Docs sincronizados: `00-estrategia` **v0.3** · `01-copy` **v0.4** · `02-prototipo-y-diseno` **v3.3**.
- **Landing v3.1 y v3.2 (registradas con retraso):** **`/demo` EN VIVO** 2026-08-11 (tag `v3.1` · antesala del análisis = Etapa 1 del camino · acceso cerrado · doc propio `SEO and Content/_context/02-demo/00-estrategia-y-copy.md` v0.1) · **`/privacidad`** · **Hablemos v0.4** 2026-08-20 (tag `v3.2` · formulario de 3 pasos con split panel de marca · 3 pasos escalados por intimidad · el reto en sus palabras = oro de VoC pre-conversación · QA con envío real).
- **Producto: la demo terminada, desktop y móvil** (semana 24-30 ago · Tasks 26/27/28 cerradas y verificadas contra producción) — el flujo de onboarding + análisis corre de punta a punta. **La deuda que dejó el gate de agosto quedó saldada**; falta correrlo con documentos reales de un operador.
- **Fase A — dos sesiones nuevas y dos bitácoras:** sesión **#4 Miguel Bahena** (12-ago · perfil 2 dueño-payer · la carga como dolor #1) y **#5 Alfonso Arellano** (27-ago · carril insider/conector · **primera demo completa mostrada a alguien de la industria**). Docs nuevos: `08-learnings-de-validacion` **v0.5** (una entrada por sesión) y `09-bitacora-semanal-fase-a` **v0.5** (retro semanal con scorecard H1-H6 · carril: **Notion ejecuta, la bitácora recuerda**).
- **⚠️ La señal central del track de validación (de la retro 24-30 ago, en palabras del fundador):** *"todo construido, nada validado"*. **El estancamiento es de ENTRADA, no de capacidad** — cinco canales tocados, cero respuestas · **3 semanas consecutivas sin conversaciones con operadores** · scorecard sin movimiento (1-2 de 5-8) · **perfil 3 en cero, 8ª semana**. La landing, la demo, el deck y los guiones están listos; lo que no avanza son las conversaciones.
- **Siguiente recomendado (de la propia retro):** ① **cebar el flujo** — el conocido del brunch de Alfonso (se evapora en días) · Juanjo (el mensaje lleva un mes) · Ana · ② **meter los documentos de Alma Verde a Zenet** (1ª corrida real del producto **y** el contenido del mensaje a Carlos) · ③ **la calculadora del punto** (media hora · para que HV-03 salga completo). **Deudas de doc CERRADAS 2026-09-05:** `06-argumentacion-de-valor-y-precio` **v0.2** (§6.1 reformulada con la raíz corregida — *copiar el criterio sí se puede: cuesta años y el mantenimiento no termina* · §6.6 y §6.7 sincronizadas con las 5 sesiones de campo) · **`01-landing-page/03-hablemos-estrategia-y-copy.md` v0.1 NEW** (el copy de `/hablemos` ya no vive solo en el HTML). La copy de `/demo` ya estaba documentada desde el 11-ago (la nota anterior era imprecisa).


**As of 2026-08-07:**

- **Landing v3 ✓ EN VIVO en producción (`zenetapp.com` · tag `v3.0`)** 2026-08-07 — rediseño completo sobre el copy v0.3 (arquitectura Sinek WHY→HOW→WHAT + raíz emocional "El caos no es el precio de tener un restaurante" + hilo transversal "cargar"). **9 secciones** (v2 tenía 11): Hero bandera · La realidad (5 filas verbo) · El trato (5 puntos HOW) · **El camino = pieza estrella** (3 etapas animadas beat-loop: documentos→análisis · áreas→estrella→sucursales · rutinas+línea del tiempo · + la consulta chat estilo WhatsApp) · Qué cambia · El momento · El fundador · La invitación · Cierre aurora. Sección WHY construida y RETIRADA en pantalla (repetía el hero). Regla v3: "los componentes hablan, la prosa estorba". Hero con colores sólidos compuestos (fix del look "lavado"). QA fase 3 completo (móvil + iPhone Safari + jitter CTA). **Gate de deploy LEVANTADO por decisión explícita del fundador** (los tags "En construcción" en Etapa 3/consulta = honestidad suficiente) — ⚠️ **deuda de producto prioritaria: onboarding + análisis corrido con docs reales** (el copy habla en presente). Docs sincronizados: `01-copy` v0.3 · `02-prototipo-y-diseno` **v3.0** (spec + QA + esquema SVG canónico anti-WebKit) · `00-estrategia-y-estructura` **v0.2** (narrativa v3 + historial v1→v2→v3) · v2 archivadas con date-prefix. Workspace pusheado a GitHub (`zenet-marketing` · 36 commits al día).
- **Lecciones técnicas del QA v3 (en spec §8):** NUNCA `vector-effect: non-scaling-stroke` con `preserveAspectRatio="none"` (WebKit/iPhone descompone la geometría) · esquema SVG canónico = viewBox + strokes en unidades + width/height 100% · harness de QA same-origin (`lab/_qa.html`) con freeze de beats · zoom por-sitio de Chrome/Safari causa falsas diferencias preview-vs-prod · avisar a Alan solo con deploy Ready + pestaña privada.
- **Siguiente recomendado:** Fase A mundo real — recordatorio a Victor por Miguel (kill date ~15-ago) · mensajes a Ana (San Miguel · perfil 3) y Juanjo · follow-up Carlos ~14-ago con análisis de sus docs (alimenta también la deuda del gate) · shipear onboarding + análisis (producto).

**As of 2026-07-22:**

- **Landing v2 ✓ EN VIVO en producción (`zenetapp.com` · tag `v2.0`)** 2026-07-22 — rediseño completo motivado por los learnings de la Sesión #1 de Fase A (Carlos · Alma Verde). Cambios mayores: **acento de marca terracota → teal profundo `#2E6E62`** (hover `#265C52` · diferenciación vs el mar-de-naranja del food-tech · "orden/zen sobre apetito" · decisión canónica en `Branding/03-visual-identity/02-color.md` **v2.0** · terracota v1 archivada) · **copy v2** (`01-copy` v0.2 · hero "Los grandes restaurantes operan con un equipo de especialistas. Ahora el tuyo también." · pains con fragmentación · §4 espejo con "un experto a tu lado") · **§3 partida en 3 movimientos** (El sistema · El equipo · El resultado) con fondos alternos · **animación "Cómo funciona"** (5 beats auto-avanzantes · metáfora ganadora "el tablero que corre solo" vs red-de-nodos · beat 5: el tablero se condensa en el núcleo teal = Zenet + Q&A estilo Jarvis) · **sección NUEVA "En acción"** (Así se ve un día con Zenet · 6 momentos = las 6 áreas · reloj de chips auto-avanzante + núcleo respirando · tag honesto "En construcción — junto a los primeros Socios Fundadores") · área nueva **Mantenimiento y permisos** en el tablero (dolor #1 de Carlos) · stepper de proceso · strip anti-POS ("Tu POS se queda. El caos se va.") · OG image + favicon regenerados en teal (la v1 decía "por el precio de una app" — claim retirado) · QA (hablemos.html seguía terracota → teal) · 11 secciones. Método: branch `v2` + iteración en `lab/` (color · stepper · howworks A/B) + merge `--no-ff` a main. Spec: `02-prototipo-y-diseno.md` **v2.0**.
- **Fase A en ejecución (2026-07-08→15):** Ola 1 enviada · **Sesión #1 presencial con Carlos (gerente · Alma Verde) 2026-07-14** — learnings: dolor #1 = protocolos/procesos internos personalizados + mantenimiento · anti-POS explícito ("No quiero que sea un POS" · V-035 en VoC) · operador sofisticado ya estandarizado = N=1 posible outlier (no pivotar ICP con una muestra) · ofrece intros (Alma + otros departamentos) · kit de validación construido (guión Mom Test · criterios ICP/DP · debrief template · PDFs/Word para iPad) · bitácora nueva `Product Strategy/_context/04-go-to-market/08-learnings-de-validacion.md` · pipeline: Pedro (contador) busca restaurante en su red · Victor → intro a **Miguel Bahena (Madre restaurante)**. Gestión visual en Notion cockpit `🎯 Zenet — Fase A`.
- **Strategic decisions 2026-07-20/22:** acento teal canónico (ver §4) · §4 de la landing sin animación (2 piezas animadas bastan) · disciplina "apilar en el tiempo, no en el espacio" para secciones largas · **gate de Fase A: compartir la landing v2 con Miguel ANTES del outreach** (por eso se construyó v2 primero).
- **Siguiente recomendado:** redactar el mensaje a Miguel (Fase A · vía Victor · la landing v2 ya está lista para compartirse) · Ola 2 de outreach · refrescar `00-estrategia-y-estructura.md` de la landing (v2 añadió "En acción" y partió §3) · variante de logo en teal (open de `02-color` v2.0).

**As of 2026-07-02:**

- **Landing page ✓ EN VIVO en producción (`zenetapp.com`)** 2026-07-02 — pasó de diseño a producción pública. Sitio estático: repo GitHub privado `zenet-landing` (en `02_Producto-y-Tech/`, **fuera de este workspace**) + Vercel (auto-deploy on push) + dominio `zenetapp.com` (Cloudflare · HTTPS) + formulario a **Formspree** (activo · correos llegando) + pulido de producción (OG tags/imagen · favicon · meta). Spec de diseño sigue en `SEO and Content/01-landing-page/02-prototipo-y-diseno` (fuente de verdad); el repo lleva solo el artefacto desplegable.
- **`04-go-to-market/06-plan-de-activacion-y-validacion-fase-a.md` v0.1 NEW** — plan operativo de la **Fase A** del reclutamiento de design partners = **fase de VALIDACIÓN pre-producto**. Dos capas: activación (a quién · canal · mensaje) + validación (**6 hipótesis** H1-H3 propuesta de valor · H4 compromiso · H5 canal · H6 pozo de valor · con test/señal/kill). Frame **Mom Test + revelado>declarado + kill criteria de antemano** · outreach mix digital+presencial-tibio · scorecard · gate a Fase B (V1+legal+validación).
- **Strategic decisions 2026-07-02:**
  - **Fase A = validación (no solo outreach)** · 6 hipótesis · Mom Test · revelado>declarado · gate a Fase B por pre-condición medible (validación + V1 + legal), no calendario · precio exacto diferido a Mes 3.
  - **Landing deploy = estático (Vercel) sobre `zenetapp.com`** · repo separado del producto · Next.js solo con trigger de producto (leads a Supabase / SEO / componentes compartidos).
- **Siguiente recomendado:** ejecutar Fase A (pipeline de prospectos + intros · setup tracking · primeros mensajes) · construir assets de Fase A (tarjeta de fundador con QR · mensajes por canal · scorecard) · O activar otro departamento Execution (Analytics · Email/CRM).

**As of 2026-07-01:**

- **Landing page ✓ DISEÑADA Y CONSTRUIDA (Claude Design · 8/8 secciones + formulario Hablemos)** 2026-07-01 — el workstream `SEO and Content/01-landing-page/` pasó de copy a **producto visual terminado**. Construida en **Claude Design** (MCP · reemplazó a Claude Artifacts) como `.dc.html` self-contained. Funcionalmente completa, conectada, animada — pendiente solo publicar.
  - `Landing.dc.html` — 8 secciones + footer · foto real del fundador · screenshot real de la app · contraste AA corregido.
  - `Hablemos.dc.html` — formulario on-brand (chips · todos los campos obligatorios) conectado a **Formspree** (`f/xrewyvab`) vía AJAX · los 3 botones "Hablemos" enlazan aquí.
  - **Movimiento (cross-browser + `prefers-reduced-motion`):** hero rico · hover en cards §2/§3/§4/§7 (450ms) · §5 línea que se extiende · §6 foto zoom · §8 glow que sigue el cursor.
  - **Eyebrows** de sección (versalitas terracota · patrón tipo Handle · voz Zenet) en §2–§7.
  - **Limpieza:** borrados 11 archivos de exploración en Claude Design (quedan Landing + Hablemos + Hero/Grid-foundation referencia) · NO hay design system formal en Claude Design (tokens embebidos en `:root`).
- **Design system de la landing DOCUMENTADO (spec en markdown) 2026-07-01:**
  - ✅ `SEO and Content/_context/01-landing-page/02-prototipo-y-diseno.md` **v1.0** — spec completo (herramienta + workflow · design tokens `:root` · Onest+Hanken · grid 12-col 1280 · componentes/eyebrows · movimiento · 8 secciones · assets · portabilidad Next.js). El spec markdown = fuente de verdad; el `.dc.html` = artefacto vivo.
  - ✅ **Retroalimentado `Branding/03-visual-identity`:** `02-color` v1.0 · `03-tipografia` v1.0 · `00-marco` v1.0 · `05-aplicacion` v0.2 · `04-iconografia` v0.2 · `01-logo`.
- **Strategic decisions identidad visual 2026-07-01 (confirmadas por la landing):**
  - **Acento = terracota `#CC5536`** (hover `#B84A2F`) · se **descarta `#FF653B`** (saturado + no AA) · acento contenido.
  - **Tipografía = Onest (display) + Hanken Grotesk (body)** · **Geon descartado** (sin licencia webfont).
  - **Glass cálido reservado a momentos clave** (hero · CTA) · resto flat sobrio · motivo = red cálida en el hero.
  - **Deploy en pausa** (decisión de Alan) · caminos: estático Netlify/Vercel o Next.js · Formspree se activa con el 1er envío post-deploy.
- **Siguiente recomendado:** publicar la landing (estático o Next.js · probar el form en vivo) · revisión integral desktop+móvil · O activar otro departamento Execution (Analytics · Email/CRM).

**As of 2026-06-05:**

- **Departamento `SEO and Content/` 🚧 ACTIVADO v0.1 — landing page workstream (3 docs · copy completo 8/8)** 2026-06-05 — **SEGUNDO departamento de la capa Execution activado** (después de Social Media). Primer workstream: la **landing page** como *página de confianza para reclutar los primeros design partners* (pre-PMF · targeted · sin pricing · nombra Zenet · NO conversión masiva).
  - ✅ `_context/01-landing-page/00-estrategia-y-estructura.md` v0.1 — fundamento · 4 decisiones (design-partner trust · targeted 1:1 · conversación-led sin pricing · nombra Zenet sin romper el stealth de LinkedIn) · audiencia · narrativa de 8 pasos · arquitectura de 8 secciones con brief + input por sección · CTA conversación-led.
  - ✅ `_context/01-landing-page/01-copy.md` v0.1 — **copy completo y lockeado 8/8** en voz de marca: ① Hero (agency-as-SaaS "Las grandes cadenas operan con un equipo de especialistas. Ahora tu restaurante también" · "por el precio de una app") · ② El problema (reframe del antagonista · 4 pains) · ③ Qué es Zenet ("lo que vive en tu cabeza… un sistema" · equipo de especialistas · Manual Operativo vivo · "no reemplaza a tu equipo, lo libera… la última palabra es tuya" · **2 estructuras A/B documentadas**) · ④ Qué cambia (4 cambios espejo de los pains · cualitativa sin cifras · cierre emocional) · ⑤ Por qué ahora (posibilidad + industria se profesionaliza · **sin urgencia artificial/miedo**) · ⑥ Por qué Alan (**1ª persona** · "De los sistemas de las grandes industrias, al back-of-house" · "no una herramienta más, sino un sistema") · ⑦ La invitación (**voz de Zenet** · "Forma parte de los primeros Socios Fundadores" · 4 beneficios · honestidad bilateral · sin %) · ⑧ Cierre/CTA ("Si esto suena a tu restaurante, hablemos" · "no es una venta, una conversación").
  - 🚧 `_context/01-landing-page/02-prototipo-y-diseno.md` v0.1-scaffold — fase de diseño pendiente · herramienta = **Claude Artifacts** (acordado) · aplica `Branding/03-visual-identity` · aquí se cierran las decisiones abiertas (estructura A/B de §3 · mecanismo CTA · matiz del acento/glass/tipografía → retroalimenta visual identity).
- **Strategic decisions landing 2026-06-05:**
  - **Landing = página de confianza para design partners** (NO conversión masiva · NO early commercial) · éxito = conversaciones agendadas con ICP, no signups/tráfico · **targeted 1:1** (no broadcast/SEO por ahora) · **nombra Zenet** (superficie nombrada · distinta del LinkedIn de Alan que sigue en stealth · uso dirigido = no rompe el stealth).
  - **Cambio de voz deliberado dentro de la página** — §6 (Por qué Alan) es **Alan en 1ª persona** (el fundador) · §7 + §8 son **voz de Zenet** (la marca invita en "tú" · el fundador en 3ª persona). Driver #1 de confianza pre-PMF = el fundador.
  - **§5 "Por qué ahora" reanclada** — se descartó el ángulo SAT/miedo (chocaba con "sin urgencia artificial" voz §2) → reframe **posibilidad (tecnología) + demanda (industria se profesionaliza)** · se descartó fusionarla con §6.
  - **Disciplina honesta pre-PMF** — sin cifras inventadas (§4 cualitativa · las cifras de la promesa ~28 hrs/~3% mermas son hipótesis) · sin pricing table (conversación-led) · "sistema, no herramienta" blindado · honestidad bilateral en la invitación.
  - **Nuevo tipo de doc `seo-content`** (landing · SEO · content) registrado.
- **Siguiente recomendado:** diseño/prototipo de la landing en Claude Artifacts (`02-prototipo-y-diseno` · aplica `03-visual-identity` · cierra decisiones visuales abiertas + estructura A/B de §3) · luego commit (copy + visual identity + social media siguen sin commitear) · revalidar `origin-story.md` (pendiente).

**As of 2026-06-04:**

- **Sección `Branding/_context/03-visual-identity/` 🟡 BASE v0.1 (6 docs · doctrina + 5 scaffolds)** 2026-06-04 — identidad visual de **marca/marketing** (capa 2) · agent-readable + token-first.
  - ✅ `00-marco-de-identidad-visual.md` v0.1 — doctrina · cómo usar (humano + agente IA · estados ✅ definido / 🟡 base provisional / 🚧 scaffold) · **modelo de 3 capas** (producto `05-design-system` · marketing este folder · Alan personal Social Media) · 5 principios visuales (sobrio sobre llamativo · cálido sobre frío-tech · claro y ordenado · sistema sobre decoración · honesto sobre futurista-hueco) · **base provisional** de marca · relación con el brandbook · decisiones abiertas con triggers.
  - 🟡 `01-logo-y-marca` (isotipo rocas zen/Z/eslabones + wordmark Geon · **motivo reinterpretado de inventario → sistema/orden**) · 🟡 `02-color` (paleta del brandbook **tokenizada** · off-white dominante + naranja `#FF653B` **contenido** como acento + teal secundario) · 🟡 `03-tipografia` (Geon + Roboto) · 🟡 `04-iconografia-e-imagen` (motivo apilado + glass cálido + BoH ilustrado · **food-waste removido**) · 🚧 `05-aplicacion-por-superficie` (crece con la landing).
- **Strategic decisions identidad visual 2026-06-04:**
  - **Brandbook (Cloudgaze · Carlo Gutierrez · 2025) re-anclado, NO rehecho** — esencia se conserva (isotipo · wordmark Geon · filosofía Braun/Dieter Rams "humano sobre frío-tech" · base off-white sobria · glassmorphism cálido · patrón punteado) · mensajería/posicionamiento se actualiza (de "smart inventory · reduce desperdicio · paz mental" → posicionamiento de hoy) · **food-waste/sostenibilidad dropped** (ya no es pilar de marca · CLAUDE.md §3 lo confirma).
  - **Base provisional (confirmar con la landing):** color = off-white + grises/teal sobrios + naranja contenido como acento (matiz/emoción TBD) · futurista = **warm-minimal** (glass cálido · NO cold-tech) · motivo = **óvalos apilados = sistema en capas / orden en una red** (reinterpretado del inventario) · imagen = BoH ilustrado + operador, sin food-waste.
  - **Modelo de 3 capas canonical** — visual de producto (capa 1 · `05-design-system` · portear de production repo) ≠ visual de marketing/marca (capa 2 · `03-visual-identity`) ≠ visual personal de Alan (capa 3 · Social Media · es de Alan, no de Zenet) · core compartido (logo · paleta · tipo · motivo) aplicado distinto por superficie.
- **Siguiente recomendado:** activar `SEO and Content/` con la **landing page** como primer workstream (en paralelo con el pilot de LinkedIn · la landing **confirma las decisiones visuales abiertas**) · O portear el design system de producto (`Branding/05-design-system`) · revalidar `origin-story.md` (pendiente).

**As of 2026-06-03:**

- **Departamento `Social Media Content Creation/` ✓ CONSTRUIDO v0.1 (13 docs · `_context` 6 + `_templates` 4 + `_sop` 2 + README · skills pending)** 2026-06-03 — **PRIMER departamento de la capa Execution activado.** Ejecución táctica de la digital distribution strategy (GTM doc 02). Voz del fundador productizada para LinkedIn.
  - ✅ `README.md` v0.1 — orientación + mapa + constraints (stealth · idioma · voz) + frontera con distribution strategy + herencia de los 2 PDFs previos de Alan (Manual de Marca Personal v1.0 marzo + Digital Framework v0.1 febrero).
  - ✅ `_context/00-marco-y-estrategia.md` v0.1 — doctrina · 5 frames · **doctrina stealth/reveal** (qué se puede/no decir pre-reveal + trigger milestone-anchored: 30-50 comunidad + 1-2 design partners) · decisiones canónicas (idioma ES-primario + EN técnico · founder-led · north star relaciones) · objetivos por fase · métricas no-vanidad operacionalizadas.
  - ✅ `_context/01-manual-marca-personal-alan.md` v0.1 — EL manual · identidad (**builder/innovador primario** · ingeniero que piensa en sistemas = el cómo · arquetipo interno Tony Stark/laboratorio) · arco narrativo enriquecido 5 capítulos (Audi→México→Teradata→lab→hoy · hilos de origin-story) · propuesta de valor · voz principios · audiencias · Alan↔Zenet · reglas inquebrantables.
  - ✅ `_context/02-voz-y-estilo-de-alan.md` v0.1 — **la huella de voz operacional · VALIDADA.** Corpus de 7 posts reales (VE-01..07 · 4 ES + 3 EN) · devices firma ("no es X, es Y" · "the real experience not the theory" · confesión honesta · pregunta abierta de cierre) · registro ES vs EN · reglas de generación · north star (humano · sin hype · que represente a Alan).
  - ✅ `_context/03-perfil-linkedin.md` v0.1 — perfil ancla · **headline + About cerrados e instalados** (EN-primary · About con ángulo cliente/producto NEW = diferenciador ingeniero-que-piensa-negocio) · banner + foto instalados.
  - ✅ `_context/04-pillars-y-sistema-editorial.md` v0.1 — 6 pillars operacionalizados · mapeo idioma · estructura de post por pillar · **calendario 4 core/sem (3-5 · 3 ES + 1 EN · miércoles engagement · flex 5º)** · balance mensual · se calibra con métricas del pilot.
  - ✅ `_context/05-sistema-visual-y-generacion-ai.md` v0.1 — sistema visual personal de Alan (pre-reveal · NO Zenet brand) · **paleta validada** (carbón #14161B + off-white #ECEAE3 + ámbar firma #E2A33C + azul técnico #3E5B7D · modo dual claro/oscuro) · guía Nano Banana Pro · headshot (gris cálido #4A4641 para separar del banner) · banner.
  - ✅ `_templates/` (4) — banco-de-ideas (5 posts starter pack + 10 semillas) · prompts-imagenes-ai (5 prompts validados) · plantillas-post-por-pillar · hooks-y-aperturas. ✅ `_sop/` (2) — produccion-de-contenido (workflow + checklist) · engagement-y-comunidad (priorities + comunidad semilla + ritmo métricas).
  - **Validación en vivo 2026-06-03:** voz confirmada por el fundador ("suena totalmente a mí" en el primer post generado) · paleta validada con 3 pruebas reales en Nano Banana · **POST-02 (técnico EN) publicado en LinkedIn = primer post del sistema en vivo.**
- **Revalidación Branding contra Product Strategy (8 docs · brand-strategy 4/4 + voice-and-tone 3/3 + narrativa · origin-story pending):**
  - `01-brand-strategy/`: `mision-vision-valores.md` v1.1 · `personalidad-y-arquetipo.md` v1.2 · `posicionamiento.md` v1.5 · `promesa-de-marca.md` v1.1.
  - `04-voice-and-tone/`: `vocabulario.md` v1.4 · `voz-y-tono.md` v1.1 · `reglas-de-redaccion.md` v1.1.
  - `02-brand-story/`: `narrativa.md` v1.1. **Pendiente:** `origin-story.md` (revisión del fundador · todavía con framing viejo del antagonista §7).
- **Strategic decisions 2026-06-03:**
  - **Antagonista reframeado canonical** — de *"la ausencia de sistemas"* → *"el sistema atrapado en una sola cabeza: funciona pero no escala"*. Honra el hallazgo #1 de VoC ("yo SOY el sistema" · V-001/V-010): el operador SÍ tiene sistema · *"no tienes sistema"* es ataque percibido. Propagado a misión-visión · personalidad · posicionamiento · promesa · vocabulario · narrativa + el departamento Social Media.
  - **Voz del fundador productizada y validada** — sistema de 2 capas (manual = principios · voz-y-estilo = huella operacional con corpus real) que genera posts en la voz de Alan · validado en vivo.
  - **Stealth-first con reveal milestone-anchored** (Social Media) — Zenet NO se nombra en LinkedIn hasta milestone (design partners validados) · refina distribution strategy §3.4 (a reconciliar en su v0.2).
  - **Idioma ES-primario + EN técnico** mapeado a pillars · **identidad de Alan = builder/innovador primario** (sistemas = el cómo) · **paleta visual personal validada** (carbón + ámbar firma + azul técnico).
- **Siguiente recomendado:** usar el sistema (pilot 4 sem · publicar starter pack) · revalidar `origin-story.md` (pendiente del fundador) · skills Social Media (`/post-linkedin` futuro) · O activar otro departamento Execution (SEO/Content · Analytics · Email/CRM).

**As of 2026-06-02:**

- **Subfolder `Product Strategy/_context/05-capital-y-finanzas/` 🚧 ACTIVE v0.1 (3 docs core + tracking + README)** 2026-06-02:
  - ✅ `00-funding-roadmap-y-milestones.md` v0.1 — 11 secciones · ~11 páginas · documento estratégico de capital structure (NO modelo financiero · funding amounts hipótesis informados Nivel 2 · disciplina anti-ficción) · frame **bootstrap-first bias con pre-seed optionality** · 3 principios (milestone-anchored funding NOT calendar · MX cost structure como capital efficiency moat · capital como aceleración NO supervivencia) · **Path A vs Path B framework formal** (este doc OWNS la decisión que GTM playbook §3 consume · resuelve dependencia abierta GTM): Path A solo bootstrap (personal runway $300-500K MXN Year 1 + opportunity cost $24-48K USD foregone · break-even Mes 15-18 · Phase 1 GA Q4 2026/Q1 2027 slip) vs Path B pre-seed bridge $100-200K USD (MX cost realistic vs $150-300K US-inflated · 12-18 meses bridge · first hire junior CS Mes 6 · break-even Mes 12-15 · Phase 1 GA Q3 2026 on-time) · decision criteria matrix · hybrid path Friends&Family $50-80K · recommended posture bootstrap-first evaluate pre-seed post design partner validation · capital structure PFAE→SAPI + cap table + SAFE instrument · milestone-anchored funding roadmap (1-2 LOI→pre-seed start · cohort 5 + Mes 3 GO/NO-GO→pre-seed close · Phase 1 commercial 25 + retención≥80%→seed · Phase 2 100+ + Enterprise + $3-10M ARR→Series A) · funding stages detail (pre-seed $100-200K SAFE · seed $500K-1.5M · Series A $2-5M · use of funds per stage) · runway requirements · investor narrative arc milestone-anchored (pre-seed design partner validation + MX cost moat + vertical AI category · seed PMF + retention + path to profitability · Series A scale + Enterprise + LATAM + platform vision) · Stage 1→Stage 2 Finance dept split · 8 anti-patterns.
  - ✅ `_tracking/zenet-costos-fase-0.xlsx` v1.0 — tracker de costos Fase 0 generado con openpyxl · 3 hojas (Catálogo de Costos 26 conceptos pre-poblados con Tier framework + Tipo fijo/variable/one-time · Tracking Mensual Jun 2026→May 2027 con fórmulas automáticas subtotales + NET BURN · Dashboard resumen 12m) · pre-poblado con costos canonical (doc 04 viabilidad económica + doc 01 operational readiness) · baseline fijo Phase 0 ~$3,960 MXN/mes · founder llena valores reales mes a mes · activa Tier 2.0 (lawyer/contador/PAC) con LOI gate · editable Excel/Numbers/Sheets (sync iCloud) · feeds eventual `02-financial-model` v0.1.
  - README actualizado con pointer a tracking activo · subfolder ahora tiene los 3 docs core (00 funding roadmap + 01 operational readiness + 02 financial model scaffold) + tracking xlsx + README · docs 03-06 (unit economics · cash flow · IR · treasury) correctamente deferred con triggers.
- **Strategic decisions capital 2026-06-02:**
  - **Path A vs Path B framework formal canonical** · este doc (`05-capital-y-finanzas/00-funding-roadmap`) OWNS la decisión · GTM playbook §3 la consume como INPUT · resuelve dependencia abierta cross-subfolder.
  - **Bootstrap-first bias con pre-seed optionality (recommended posture)** · MX cost advantage hace bootstrap viable (break-even Mes 12-15) · evaluar pre-seed post design partner validation (1-2 LOI + Mes 3 GO/NO-GO) = pitch más fuerte + menos dilución + optionality preserved.
  - **Pre-seed sizing $100-200K USD realistic** (MX cost structure · vs $150-300K US-inflated estimate) · SAFE instrument founder-friendly · use of funds Capa 1 prompt caching + first hire + Tier 2.0 operational + runway bridge.
  - **Milestone-anchored funding canonical** (NOT calendar) · cada round desbloqueado por milestone medible · evidence-based fundraising.
  - **Cost tracking operacional activo** (`_tracking/zenet-costos-fase-0.xlsx`) · founder trackea costos reales mes a mes · burn rate + NET BURN automático · feeds financial model future.
- **Siguiente recomendado:** activar `06-experience-y-roadmap/` formal (import production repo 3-phase UX + integrar CS-as-agents nota) · O activar Social Media Content Creation department (con doc 02 GTM digital distribution LinkedIn ONLY como strategic foundation) · O activar otro departamento (SEO/Content · Analytics · Email/CRM) · `02-financial-model` mantiene pre-draft hasta 3+ design partners Mes 3+ data.

**As of 2026-06-01 (later · GTM subfolder closure):**

- **Subfolder `Product Strategy/_context/04-go-to-market/` ✓ CERRADO v0.1 (6/6 docs · ~59 páginas)** 2026-06-01:
  - ✅ `00-marco-de-go-to-market.md` v1.0 — foundational frame · 7 frames estratégicos invariables (founder-led sales · in-person primary · multi-threading 68% · peer reference > paid · WhatsApp post-firma NOT pre-firma · 95% adoption/coexistence · GTM bidireccional con capital · platform vision context light-touch) · framework stack canonical (9 PRIMARY incluyendo NEW Customer Health Score #9 + 5 secondary + 5 anti-canonical PLG/Challenger/MEDDIC/BANT/Solution Selling) · **framework theatre anti-pattern** (frameworks son REFERENCE NOT daily checklists · 3-4 máximo daily) · 18 decisiones canónicas (10 heredadas + 8 nuevas incluyendo NEW sales-led canonical Phase 1 + hybrid Phase 2+ trigger #17 + NEW Customer Health Score canonical #18) · **§4.3 flag CS-as-Agents vision** (futuro · pointer a nota 06-experience) · v0.2 refinement trigger post Mes 3 data.
  - ✅ `01-gtm-playbook-phase-1.md` v0.1 — master strategy · **Path A vs Path B GTM scenarios** (capital integration como INPUT · solo bootstrap vs pre-seed bridge $100-200K USD) · phase progression 4 stages (Phase 0 cohort 5 → Phase 1 commercial 25 → Phase 1.5 growth 50 → Phase 2 scaling 100+) con cohort + ICP + channels + team per phase · transition triggers · **cross-phase KPIs framework** (6 leading + 23 lagging canonical SaaS + Zenet-specific + 8 investor benchmark Phase 1.5+ Rule of 40/Magic Number/NRR-GRR/CAC payback/LTV-CAC/burn multiple/Quick ratio) · geographic-product alignment · 9 anti-patterns.
  - ✅ `02-digital-distribution-strategy.md` v0.1 — **LinkedIn ONLY Phase 1** (validated stress-test 6 platforms · LinkedIn gana 5/5 dimensions) · founder Alan personal brand productized · building in public LinkedIn-native (vs Twitter/X canonical histórico · April Dunford/Justin Welsh/Sahil Bloom validated) · **6 content pillars** (Founder journey 20% · Industry insights 20% · **Technical AI/ML/Architecture NEW 20%** · Operator vernacular 15% · Behind-scenes 10% · Case studies post-Mes 6 15%) · cadence 3-5 posts/sem (4 core + flex · sustainable) · engagement quality > vanity · defer Twitter/X+IG+YouTube+FB+TikTok Phase 1.5+/2+ · boundary stronger con future Social Media Content Creation department (strategic WHAT/WHY aquí · tactical execution allá) · 11 anti-patterns.
  - ✅ `03-outreach-strategy.md` v0.1 — direct outbound prospecting 1-to-1 (distinct de inbound distribution doc 02) · priority hierarchy 5 tiers (network referrals > warm intros > in-person > LinkedIn DM warm > cold selective NEVER spam) · multi-stakeholder sequencing (Owner entry → Manager → Chef → Contable parallel) · messaging anclado VP §6 + voice/tone · funnel + conversion expectations per channel · 6 channel-specific playbooks · WhatsApp NOT cold outreach (post-firma canonical) · 9 anti-patterns.
  - ✅ `04-sales-motion-three-session-demo.md` v0.1 — doc más denso (~13 pág) · sales cycle 8 stages · **three-session demo FLEXIBLE** (NO mandato rígido · insight load-bearing es multi-stakeholder engagement · comprime Fast lane warm 1-2 sesiones Phase 0 · expande Slow lane cold 3+) · per-session playbooks (Manager + SPIN · Chef augmentar criterio · Owner ROI+cierre) · **pricing en sales motion = deep-dive + justificación + cierre (NO reveal secreto · landing ya muestra público cf doc 03 §4.6)** · Contable parallel silent veto mitigation · LAER MX-adapted (9 disarming + 7 anti-patterns + 8 objection categorías + identity "yo SOY el sistema") · 3-lane timing · cierre → handoff onboarding · sales enablement materials · 12 anti-patterns.
  - ✅ `05-channel-partner-strategy.md` v0.1 — channel ecosystem **re-ranked por value exchange + aligned incentives** · 3 principios (value exchange · **demand-side first · supply-side con leverage** · phase timing disciplina) · Tier 1 demand-side (**Consultor partners #1** modelo extensión Zenet SoftRestaurant+SYCA · Anna/Victor/Algira pre-validated · **Contadores/despachos #2 NEW** convierte silent veto en channel ally · 20-50+ restaurant clients per despacho · value exchange data limpia) · Tier 2 institutional (CANIRAC Bootcamp Enero 2026 · CANACO · eventos · awareness NO revenue) · Tier 3 supply-side (**La Canasta/distribuidores REFRAME** de #1 asimétrico a Phase 2+ con leverage · leverage inversion · Uber Eats B2B procurement · platform vision) · multi-plaza 3 models · 9 anti-patterns.
- **Nota nueva fuera de subfolder:** `Product Strategy/_context/06-experience-y-roadmap/00-cs-as-agents-vision-nota.md` v0.1-nota (draft) — captura estratégica de visión CS-as-Agents (automatizar customer service con AI agents · misma arquitectura agency-as-SaaS + human escalation layer) · explorada conversacionalmente · frame layered + tier-based (premium = more human · preserva valor #3 "Acompañar no abandonar") · NO Phase 1 · hybrid 1.5-2 · AI-primary 2-3+ · retomar al activar subfolder 06 formal.
- **Strategic decisions GTM 2026-06-01:**
  - **LinkedIn ONLY digital distribution Phase 1** · single channel deep · building in public LinkedIn-native · defer otros channels Phase 1.5+/2+ · 6 pillars con technical pillar NEW (founder = engineer differentiator).
  - **Three-session demo FLEXIBLE (NO rígido)** · insight load-bearing es multi-stakeholder engagement pre-cierre · structure comprime/expande por lane · Phase 0 cohort warm = Fast lane comprimido (NO over-engineer).
  - **Pricing en sales motion = deep-dive + justificación + cierre** (NO reveal secreto) · landing muestra pricing público (doc 03 §4.6) · sales contextualiza arbitraje + cierra · excepción honest rango si preguntan directo · NUNCA evasión total (MX SMB trust).
  - **Channel re-ranked por value exchange + aligned incentives:** Consultor partners #1 (extensión Zenet) · Contadores/despachos #2 NEW (silent veto → channel ally · 20-50+ restaurantes per despacho) · institutional awareness · distribuidores Phase 2+ supply-side con leverage.
  - **Demand-side first · supply-side con leverage (two-sided marketplace bootstrapping):** Zenet adquiere restaurantes PRIMERO (consultor + contador + direct) · distribuidores/suppliers se unen Phase 2+ CUANDO Zenet tiene base = leverage para value exchange invertido ("recibe demanda agregada" NO "promueve Zenet") · Uber Eats B2B procurement con Zenet cognitive nucleus.
  - **Customer Health Score canonical NEW** (framework #9 primary) · Mes 6 cliff prevention · scoring behavioral + qualitative + payment · AI puede powerar eventualmente (CS-as-agents nota).
  - **Sales-led canonical Phase 1 · hybrid Phase 2+ trigger** · Esencial semi-self-serve · Multi-Sitio + Enterprise mantienen sales-led.
  - **Framework theatre anti-pattern** · frameworks son REFERENCE NOT daily checklists · 3-4 máximo daily execution.
  - **CS-as-Agents vision capturada** (nota 06-experience + flag doc 00 §4.3) · NO Phase 1 · layered + tier-based + human escalation · línea NO cruzar "te abandonamos a un robot".
- **Siguiente recomendado:** redactar `05-capital-y-finanzas/00-funding-roadmap-y-milestones.md` v0.1 (Path A vs B framework formal · referenciado heavily en GTM playbook) · O activar `06-experience-y-roadmap/` formal (import production repo 3-phase UX + integrar CS-as-agents nota) · O activar Social Media Content Creation department (ahora con doc 02 GTM digital distribution como strategic foundation).

**As of 2026-06-01 (earlier · oferta-y-pricing subfolder closure):**

- **Subfolder `Product Strategy/_context/03-oferta-y-pricing/` ✓ CERRADO v0.1 (6/6 docs)** 2026-06-01:
  - ✅ `04-viabilidad-economica-y-cogs.md` v0.1 — 15 secciones · ~17 páginas · Nivel 2 sanity check estructurado (NO Nivel 3 unit economics formal · defer a `05-capital-y-finanzas/02-financial-model`) · costos fijos Phase 1 sintetizados con founder real data (software paid tier baseline $333 USD/mes · founder dev tools Anthropic Max + Figma + Notion + Adobe $186-201 USD/mes · lawyer amortized $170 + contador $25 USD/mes · MacBook amortized 12 meses $250-333 USD/mes · total Scenario A free tier $637 · Scenario B paid tier baseline $964 USD/mes) · costos variables breakdown per componente (Anthropic dominante · WhatsApp Business · Supabase · PAC · Stripe) · 4 user profiles canónicos (Light 30% · Medium 50% · Heavy 18% · Aggressive 2%) · DOS escenarios COGS canónicos con realistic MX salaries ($10-25K MXN/mes CS junior NOT US-inflated · onboarding amortized $4-17 USD/cliente · CS ongoing $13-31 USD/cliente 50 ratio mature) · sensitivity matrix 16 cells (4 tiers × 2 COGS × 2 architecture states) · per-customer unit economics · break-even analysis (14-21 clientes mixed Scenario B) · margin floor + ceiling honest tightness · architecture mitigation 5 capas cuantificadas (Capa 1 P0 prompt caching prerequisite Phase 1.5 · -50% a -90% Anthropic) · WhatsApp ventana 10 hrs Esencial cost differential · scale projections informational 4 stages (5/25/50/100 clientes · path to profitability Mes 12-15 hipótesis) · 3 hallazgos load-bearing + 6 sustainability levers (incluyendo NUEVO MX cost structure discipline) · **NUEVA §14 MX cost structure como competitive advantage** (5-10x cost arbitrage vs US vertical AI · LATAM expansion preserves moat · pre-seed need $100-200K USD realistic vs $150-300K US-inflated) · 11 anti-patterns + founder time opportunity cost framed correctly.
  - ✅ `05-wtp-validation-plan.md` v0.1 — 11 secciones · ~10 páginas · methodology canonical de cómo Zenet valida pricing hipótesis con design partners · **3-methodology triangulation framework** (Van Westendorp PSM 15% directional + Qualitative interviews 35% context + Behavioral data 50% revealed preference · small N=3-5 requires qualitative + behavioral weighted over PSM stats) · PSM detail (4 preguntas canónicas · 4 intersection points PMC/PME/OPP/IPP · willingness ladder $1,000-$2,100 Esencial baseline) · qualitative interview 60-90 min structure + sample script + multi-stakeholder considerations · behavioral metrics canonical Phase 1 (10 métricas: active users · interactions · WhatsApp window utilization · upgrade triggers · annual prepay take-rate · churn signals · etc.) · **multi-stakeholder validation framework** (Owner paga · Manager usa · Chef adopta · Contable autoriza · multi-threading 68% load-bearing) · execution plan timeline Months 1-6 cadence (PSM ejecutado Mes 3 GO/NO-GO checkpoint dentro Tier 1 Programa Active SF) · triangulation framework con conflict resolution matrix · 5 trigger framework (anchor maintain · upside activation · downside activation · Heavy Usage Pack launch · pivot signal · evidence-based decision) · outputs feeds v0.2 cross-docs · 14 anti-patterns + cross-doc dependencies con customer-development workspace.
- **Strategic decisions Phase 1 commercial structure 2026-06-01 (acumuladas iterations sobre doc 04 cost analysis + doc 05 validation methodology):**
  - **MX cost structure como competitive advantage canonical** — 5-10x cost arbitrage vs US vertical AI competitors (Harvey · Hippocratic) · CS junior MX $500-1,250 USD/mes vs US equivalent $2,500-4,000 USD/mes · LATAM expansion preserves arbitrage (Colombia · Chile · Peru similar cost structures con USD pricing growth potential) · path to profitability ~6 meses faster con MX-cost discipline · pre-seed need recalculated $100-200K USD realistic (vs $150-300K US-inflated estimate).
  - **Anti-pattern hire discipline canonical** — NO copy US salary brackets for MX talent · NO use "global remote" framing as excuse · NO premature founder draw inflation pre-seed · preserve MX cost arbitrage as strategic moat layer cross-phase.
  - **Capa 1 P0 prompt caching prerequisite estructural Phase 1.5** — 1-2 días eng effort · -50% a -90% Anthropic costs en cached tokens · system prompts 3-34 KB highly cachable (production repo Explore agent analysis confirmed) · NO opcional · prerequisite para Multi-Sitio sustainability post-seed.
  - **Production repo architecture analysis confirmó architecture mitigation gaps:** Anthropic Sonnet 4.6 default sin model routing · NO prompt caching · NO context truncation · full conversation history loaded each turn · NO response caching · NO batch processing · WhatsApp Business NOT YET implemented (critical gap pre-Phase 1 launch · Tier 1.5 investigation needed).
  - **3-methodology triangulation canonical para WTP validation Phase 1** — Behavioral data weighted 50% (revealed preference dominates) · Qualitative interviews 35% (multi-stakeholder context) · Van Westendorp PSM 15% (directional only · N=3-5 statistical weak) · disciplina anti-overinterpretation small N.
  - **Multi-stakeholder validation framework canonical** — Owner WTP final decision PERO informed by Manager (operational value) + Chef (adoption stickiness) + Contable (silent veto risk · CFDI/LFPDPPP) signals separately captured + reconciled via conflict resolution matrix.
  - **5 trigger framework canonical para pricing changes** — anchor maintain (most likely · 5 criteria) · upside scenario activation ($1,800-2,000 NEW customers · 6 criteria incluyendo NPS≥40 + behavioral retention >90%) · downside scenario activation ($1,200 last resort · 4 criteria adverse selection) · Heavy Usage Pack launch (Phase 1.5+ · 3 criteria) · pivot signal (NO viability · múltiples red flags).
  - **PSM execution Mes 3 GO/NO-GO checkpoint integration** — PSM 4 preguntas dentro 90-min Owner interview · multi-stakeholder interviews separate cadence (Manager 45min · Chef 45min · Contable 30min) · behavioral data 90-day comprehensive review · triangulation → preliminary v0.2 pricing decision input alimentando doc 03 + doc 04 + Adendum SF + financial model scaffold trigger.
  - **Operational execution boundary clarification** — methodology canonical lives en doc 05 · operational tactical (cohort management · interview scheduling · CRM tracking) vive en `08_Estrategia-Producto/_context/05-customer-development/methodology/programa-design-partners.md` v1.1 · WHAT vs HOW separation preserved.
  - **6 sustainability levers cross-phase** — (1) Capa 1 P0 prompt caching Phase 1.5 prerequisite · (2) Cohort mix shift bias Multi-Sitio + Enterprise · (3) Add-ons revenue streams Phase 1.5+ · (4) Annual prepay aggressive push design partners + early commercial · (5) Enterprise tier productización Q3-Q4 2027 · (6) **MX cost structure discipline cross-phase (NEW · structural moat).**
  - **3 hallazgos load-bearing path-to-viability** — (1) Modelo NO break-even hasta ~25-50 clientes Mes 12-15 hipótesis (con MX structure faster than US-equivalent) · (2) ARPA actual $75-180 USD LOW para B2B SaaS sustainable · path requires Multi-Sitio + Enterprise mix bias over time · (3) Enterprise tier productización Phase 2 estructuralmente critical · 1 Enterprise cliente $400+ ACV = 5-6 Esencial revenue equivalent.
- **Subfolder closure totals 03-oferta-y-pricing/ CERRADO v0.1:**
  - 6 docs cerrados · ~68 páginas total · decisiones comerciales cohesivas cross-doc
  - Foundational (doc 00) + commercial structure (doc 01) + design partner offer (doc 02) + pricing tiers (doc 03) + viabilidad económica (doc 04) + WTP validation methodology (doc 05)
  - Strategic decisions canonical Phase 1 commercial launch readiness · pricing $1,500/$1,999/$1,799 anchor con disciplina Capa 1 prerequisite · 3 escenarios anti-anchoring premature · MX cost advantage moat documented.
- **Siguiente recomendado:** activar siguiente subfolder Product Strategy `04-go-to-market/` v0.1 (4 docs: GTM playbook · outreach · sales motion three-session demo · channel/partner strategy) · O redactar `05-capital-y-finanzas/00-funding-roadmap-y-milestones.md` v0.1 (Path A solo bootstrap vs Path B pre-seed framework formal) · O activar otro departamento (Social Media LinkedIn productized · SEO/Content · Analytics).

**As of 2026-05-30:**

- **Subfolder `Product Strategy/_context/03-oferta-y-pricing/` 🚧 ACTIVE v0.1 (4/6 docs cerrados)** 2026-05-30:
  - ✅ `01-modelo-comercial-y-terminos.md` v0.1 — 8 secciones · estructura comercial cliente-facing (cómo se compra · qué se firma · qué se cobra · cómo se cancela) · pure subscription canonical · 90-day commitment + annual prepay · **ventana cancelación 7 días + primer cargo Day 8** (reframed de "fase gratuita 30 días" · agency trabajando desde Day 1 cleanup + estandarización · matches MX professional services pattern) · self-serve in-app cancellation Owner role · click-wrap contract Esencial-Pro-Multi + e-signature Enterprise · 12 anti-positions documented · 5 compliance anchors + pointer operational readiness doc.
  - ✅ `02-programa-socio-fundador-offer.md` v0.1 — 9 secciones · deal terms específicos Programa Socio Fundador (Fase 0 design partners) · **3-tier graceful step-down lifecycle** (Tier 1 Programa Active Day 8-90 weekly + founder direct · Tier 2 Estatus VIP Mes 4-12 bi-weekly + founder same-day · Tier 3 Estatus Permanente Year 2+ monthly + founder on-call) · **GO/NO-GO Mes 3 checkpoint** para Phase 1 commercial GA decision · descuento Socio Fundador 20-30% lock-in PERMANENTE · 10 beneficios enhanced honestos · 6 reciprocidades esperadas · **10-step lifecycle flow refinado** (prospecting → intent confirmation email/WhatsApp NO LOI formal upstream → DocuSign signing event Day 1 MSA + Order Form + Adendum Socio Fundador) · 11 anti-patterns · nota terminológica Socio Fundador = Design Partner.
  - ✅ `03-pricing-tiers-hipotesis.md` v0.1 — 11 secciones · doc más denso del subfolder · estructura 4 tiers (Esencial $1,500 · Pro $1,999 · Multi-Sitio $1,799 · Enterprise Custom) · **WhatsApp Esencial = ventana 10 hrs/día customizable** (cliente elige · 3 templates Mañana/Día completo/Tarde-noche · cambio 1x/30 días) · cap users 5/8/10 · internal caps invisibles ~1,200/2,000/2,500 · AI agents Phase 1 full cross-tier · competitive anchoring DUAL · 3 escenarios pricing canónicos · 12+ edge cases + 7 edge cases ventana WhatsApp · add-ons roadmap Phase 1.5+ · 9 decisiones abiertas con triggers · 12 anti-patterns.
  - Pendientes 2 docs (04 viabilidad económica → 05 WTP validation) · effort estimado ~1-1.5 días concentrados.
- **Subfolder `Product Strategy/_context/05-capital-y-finanzas/` 🚧 ACTIVE v0.1 (3 docs)** 2026-05-30:
  - **Renamed:** `05-capital-y-fundraising/` → `05-capital-y-finanzas/` (broader scope · accommodates future financial modeling docs · cross-references updated en 8 docs workspace).
  - ✅ `README.md` v0.1 — subfolder scope + roadmap + triggers Stage 1 (Product Strategy) vs Stage 2 (Finance department externo Series A trigger) · 4 future docs scaffolded (00 funding roadmap · 03 unit economics formal · 04 cash flow · 05 investor relations · 06 treasury) · external resources needed (data inputs · tools · methodology references · external expertise hire) · convention de uso para AI agents + contribuidores.
  - ✅ `01-operational-readiness-y-business-setup-phase-1.md` v0.1 (existing · cross-references updated).
  - ✅ `02-financial-model-y-projections.md` v0.1-pre-draft scaffold — structural placeholder con outline 12 secciones · 5 triggers explícitos para v0.1 construction (3+ design partners Mes 3+ + cost actuals + pricing PSM-validated + Mes 3 GO/NO-GO + pre-seed conversation seria) · data inputs requeridos enumerados · methodology references documentados · cross-references upstream/downstream para future construction · disciplina anti-falsificación premature modeling.
- **Strategic decisions Phase 1 commercial structure 2026-05-30 (acumuladas iterations sobre doc 02 SF + doc 03 pricing tiers):**
  - **Reframe ventana cancelación + activación suscripción** (vs "fase gratuita"): agency trabaja Day 1 · 7-day window cliente puede void · Day 8 primer cargo · 90-day commitment activates Day 8 · Mes 1 high-touch incluido · matches MX professional services pattern (despacho contable · consultor · agencia trabajan + cobran desde firma).
  - **Self-serve in-app cancellation Owner role:** modern SaaS standard · ethical practice · NO email/phone-only · NO dark patterns · CS save POST-cancellation NOT blocking.
  - **Click-wrap contract Esencial-Pro-Multi · e-signature Enterprise:** virtual contracts legalmente válidos MX · click-wrap fast onboarding · e-signature ceremonial Enterprise.
  - **Programa Socio Fundador 3-tier graceful step-down:** corrected mi propuesta inicial 6-12 meses → 3 meses formal programa + Estatus VIP Mes 4-12 + Estatus Permanente Year 2+ · honors ongoing listening value sin saturar founder bandwidth · founder bandwidth math sustainable (10 hrs/sem Tier 1 → 5 Tier 2 → 1.5 Tier 3).
  - **Intent confirmation email/WhatsApp reemplaza LOI formal upstream:** modern B2B SaaS practice (Y Combinator · Stripe/Notion/Linear) · DocuSign signing event ceremonial Day 1 (MSA + Order Form + Adendum Socio Fundador) ES el commitment real · NO LOI document bureaucracy intermedia.
  - **Esencial WhatsApp = ventana 10 hrs/día customizable** (vs fixed 7am-11pm propuesta inicial): operational fit con restaurant variability · match agency framing · MX SMB cultural fit · preserves tier differentiation clean vs Pro 24/7.
  - **Adendum Socio Fundador firmado DocuSign:** corrected mi propuesta intermedia "NO documento formal" — captura lock-in lifetime + reciprocidad bilateral + brand recognition rights + ceremonial signing · DocuSign justified (NOT click-wrap) por commitment lifetime importance.
  - **Subfolder rename Stage 1 → Stage 2 phased approach:** `05-capital-y-fundraising/` → `05-capital-y-finanzas/` permite financial modeling growth dentro de Product Strategy pre-PMF · trigger split a Finance department externo: Series A funding · CFO hire · 10+ employees · multi-currency operations · M&A on horizon.
  - **Doc 04 viabilidad económica REQUIRES Capa 1 P0 prompt caching prerequisite:** Multi-Sitio underwater bajo heavy usage sin architecture mitigation · prompt caching = engineering priority Phase 1.5 NO opcional (3-5 días eng · -50% a -90% Anthropic API costs en cached tokens · system prompts 3-34 KB cachables).
  - **Production repo architecture analysis confirmó:** Anthropic Sonnet 4.6 default · NO Haiku routing · NO prompt caching · NO context truncation · full conversation history loaded cada turn · NO response caching · NO batch processing · WhatsApp Business NOT YET implemented (critical gap Phase 1 launch) · current free tiers Supabase/Vercel/Sentry/PostHog/Langfuse cover · paid tier baseline ~$333 USD/mes Phase 1 expanded · founder dev tools ~$180 USD/mes (Anthropic Max + Figma + Notion + Adobe) · profesional services lawyer $170 + contador $25 USD/mes + MacBook Pro amortized 12 meses $250-333 USD/mes.
  - **Scale modeling honest:** Phase 1 design partners burns $612 USD/mes · early commercial 25 clientes break-even ish sin team · 50 clientes con team burns $2,000+ USD/mes · path to profitability ~50-75 clientes Mes 12-18 · Zenet harder than typical horizontal SaaS (lower ARPA · higher COGS) pero potential bigger (vertical AI moat · LATAM USD pricing future · multiple add-on revenue streams).
  - **Price evolution principles canonical:** grandfather existing customers SIEMPRE · annual inflation adjustments 3-5% on NEW customers · major increases 10-15% tied to product value evolution (TIER 3 launch · Enterprise productization · Phase 2 specialty agents) on NEW customers · Socios Fundadores lock-in permanente FOREVER (rewards commitment + builds lifetime value asset · NEVER recovery posible).
- **Siguiente recomendado:** redactar doc 04 viabilidad económica y COGS v0.1 con todos los inputs cost reales sintetizados (founder data + production repo architecture + estimaciones COGS variables por tier × user profile × Capa 1 mitigation · sensitivity matrix · 3 hallazgos load-bearing · 5 sustainability levers · architecture mitigation impact cuantificado · Capa 1 P0 prerequisite explícito · pointer a `05-capital-y-finanzas/02-financial-model-y-projections.md` para full modeling future).

**As of 2026-05-29:**

- **Subfolder `Product Strategy/_context/03-oferta-y-pricing/` 🚧 ACTIVE v0.1 (1/6 docs cerrados)** 2026-05-29:
  - ✅ `00-marco-de-oferta-y-pricing.md` v1.0 — Foundational doc del subfolder · 8 secciones · 5 frames estratégicos (value-based · pricing arbitrage 70-100x · honestidad founder labor subsidy · agency-as-SaaS · competitive anchoring DUAL framing wallet+category) · 10 decisiones canónicas heredadas · 8 decisiones abiertas con triggers · 8 principios estructurales (dos COGS scenarios · tres pricing scenarios · internal vs visible caps · defensa multi-capa AI inference · tier differentiation ADITIVA NO sustractiva).
  - Pendientes 5 docs (01 modelo comercial → 02 programa Socio Fundador → 03 pricing tiers → 04 viabilidad económica → 05 WTP validation) · effort estimado ~2-2.5 días concentrados.
- **Subfolder `Product Strategy/_context/05-capital-y-finanzas/` 🚧 ACTIVE v0.1 (1 doc cerrado)** 2026-05-29:
  - ✅ `01-operational-readiness-y-business-setup-phase-1.md` v0.1 — 12 secciones · stack 7 identidades formales prerequisite · PFAE Phase 1 → SAPI pre-seed close (canonical sequencing) · Tier framework (Tier 1 NOW ~$8K MXN · Tier 1.5 free preparations 2-3 meses pre-design-partner · Tier 2.0 paid commitments con **LOI gate** ~$30-50K MXN · Tier 3 defer) · validation triggers + 60-day no-LOI pivot signal · lawyer scope $30-50K one-time · despacho contable $60-130K annual · vendor stack (Stripe vs Conekta · WhatsApp Business long-lead 6-12 sem · Anthropic enterprise) · 5 compliance anchors profundizados · cost summary 3 escenarios (Tier 1 only $8K · validation hits $70-120K · aggressive scaling $150-250K) · timeline hipótesis Q3 2026 launch · 8 decisiones abiertas + version triggers.
  - Pendiente doc principal `00-funding-roadmap-y-milestones.md` cuando se redacte · capital structure Path A solo bootstrap vs Path B pre-seed.
- **Strategic decisions Phase 1 commercial structure 2026-05-29 (acumuladas en conversación foundational doc 00 oferta-pricing + operational readiness):**
  - **Estructura 4 tiers v0.1:** Esencial $1,500/sucursal · Pro $1,999/sucursal · Multi-Sitio $1,799/sucursal (mínimo 2) · Enterprise Custom contact sales · `[Hipótesis sin validar]` (anchor) · downside $1,200 + upside $1,800-2,000 documentados.
  - **WhatsApp en todas las tiers diferenciado por service level:** Esencial 7am-11pm response <10 min · Pro/Multi-Sitio 24/7 instant · agency framing preserved cross-tier (NO unbundling del moat #1).
  - **AI agents Phase 1 (E1-E6 + H1-H2) incluidos full cross-tier:** tier differentiation ADITIVA NO sustractiva (NO gating de capabilities del producto core · gating sustractivo rompe agency framing + contradice value-based logic + forza manual workarounds silent churn driver).
  - **Internal capacity caps tracked religiosamente · NO visible al cliente:** soft signaling agency-styled · hard ceiling solo en outlier abuse (2x soft cap) · evita utility-bill anxiety + comparison ChatGPT pricing.
  - **Add-ons (Heavy Usage Pack · Specialty Agent Pack) como roadmap Phase 1.5+:** reactivos post observación design partners · NO fragmentadores de primera venta.
  - **Contable externo siempre incluido cross-tier · NO cuenta hacia cap users:** buying committee load-bearing (multi-threading 68%).
  - **Frame ventana cancelación + activación suscripción** (reframed de "fase gratuita 30 días"): agency trabajando desde Day 1 (cleanup + estandarización + setup) · ventana cancelación 7 días · primer cargo Day 8 · 90-day commitment activates Day 8 · Mes 1 high-touch incluido · matches MX professional services pattern.
  - **Self-serve in-app cancellation:** Owner role only · admin panel · reason capture · post-cancel CS reach-out (NOT blocking · NO dark patterns).
  - **Contrato virtual diferenciado:** click-wrap (Esencial · Pro · Multi-Sitio · standardized MSA + Order Form · legalmente válido MX) · e-signature DocuSign/HelloSign (Enterprise · negotiable MSA · custom Order Form).
  - **5 compliance anchors canonical:** MX governing law + jurisdicción · LFPDPPP 2025 (DPA + Aviso Privacidad + ARCO) · CFDI billing 4.0 (RFC + PAC + auto-generation) · WhatsApp Business API compliance · Anthropic AUP.
  - **Operational readiness sequencing canonical:** Tier 1 NOW (PFAE + bank + dominio + IMPI + website draft · ~$8K MXN · 30 días) · Tier 1.5 free preparations 2-3 meses pre-design-partner (Stripe/Conekta application + WhatsApp Business verification submission + Anthropic enterprise terms + lawyer/despacho identification · ~$0 cash) · Tier 2.0 paid commitments con LOI gate ($30-50K MXN lawyer + $5-10K/mes despacho) · Tier 3 defer (SAPI pre-seed close · insurance Phase 2 · DPO formal post-seed · CFO Series A).
- **Siguiente recomendado:** continuar redacción doc 01 modelo comercial y términos v0.1 en `03-oferta-y-pricing/` con todas las correcciones acumuladas integradas (estructura Day 1-Day 8 · self-serve cancellation · click-wrap contract · 5 compliance anchors documented · pointer a operational readiness doc).

**As of 2026-05-26:**

- **Subfolder `Product Strategy/_context/02-features-y-scope/` CERRADO v0.1 (3/3 docs)** 2026-05-26:
  - ✅ `00-fase-1-mvp-scope.md` v0.1 — Phase 1 canonical MVP scope · 8 capabilities (6 Essential E1-E6 + 2 High value H1-H2) · acceptance criteria · critical path E5→E2→E1→E4 (E2 foundational hub dual-role) · 6 decisions log · launch readiness Go/No-Go criteria.
  - ✅ `01-roadmap-hipotesis-fase-1.5-y-2.md` v0.1 — Phase 1.5 N1-N5 priority ordering + Phase 2 post-research reframe 2026-05-26 (F7 POS API REMOVED · F5 agentes especializados elevated priority #1 · F6 cumplimiento vía CFDI/PAC direct NOT POS API · F8 partner channel strategy NEW parallel track LIMAC + SYCA + PAC providers) · LATAM corrected to Geographic Phase 5 + Series A (decoupled from Product Phase 2) · pricing specifics deferred to subfolder 03.
  - ✅ `02-feature-prioritization.md` v0.1 — methodology unificada cross-phase · TIER + Kano-inspired consolidated · scoring framework 6 dimensiones · unified feature matrix cross-phase (Phase 1 E1-E6+H1-H2 + Phase 1.5 N1-N5 + Phase 2 F1-F6+F8) · stack-ranking logic per phase · tradeoff framework (cuts · additions · acceleration) · validation triggers + Kano recategorization · 4 edge cases ambiguous categorizations.
- **Strategic decisions Phase 2 reframe 2026-05-26 (research-validated):** F7 POS API removed canonical (partner gating + APIs legacy + no public API en POS amigables MX SMB) · F5 agentes especializados priority #1 (agency-as-SaaS full realization · independent POS API) · F6 cumplimiento vía CFDI/PAC direct + F8 partner channel parallel track resilient to technical timeline · F7 reactivation conditional (LIMAC/SYCA partnership OR Cohort 1 ≥4 DPs willingness-to-pay premium).
- **Siguiente recomendado:** arranca subfolder `Product Strategy/_context/03-oferta-y-pricing/` v0.1 — pricing tiers hipótesis + WTP framework + 90-day minimum + annual prepay structure + pure subscription model formalization (outline scope first).

**As of 2026-05-22:**

- **Workspace identity reframed (Opción A):** de "marketing operations" → **"founder strategic operations"**. CLAUDE.md §1 + §3 + §5 + §6 updated. Razón: pre-PMF Alan ejecuta founder + CEO + product strategy + marketing roles colapsados; estructura refleja realidad operativa. Disciplinas agrupadas en 3 layers: Foundation (brand + research) · Strategy (product strategy + GTM + capital) · Execution (marketing channels).
- **Product Strategy department activado 2026-05-22:** scaffolding completo · 6 subfolders + _archive + _sop + _templates + skills creados. Estructura v0.1 esperada: 16 docs · 6.5-7.5 días de trabajo concentrado.
- **Branding Fase A update CERRADO 2026-05-22 (transition checklist Market Research → Branding completada):**
  - ✅ `vocabulario.md` v1.0 → v1.1 — 10 updates Market Research integration.
  - ✅ `posicionamiento.md` v1.1 → v1.2 — 9 updates Market Research integration.
  - ✅ `personalidad-y-arquetipo.md` v1.0 → v1.1 — 6 updates light pass.
- **Pricing model strategic decision aplicada 2026-05-22 (post análisis honesto setup fee vs pure subscription):**
  - **Decisión canónica:** pure subscription + 90-day minimum + annual prepay · NO setup fee · NO project pricing. Razones: preserva agency-as-SaaS framing · preserva pricing arbitrage 70-100x · single commercial decision · Mexican SMB psychology friendly · pure SaaS ARR investor narrative.
  - **Phase 1 launch scope:** TIER 1 (manual vivo + WhatsApp agency 24/7) + TIER 2A (recetario consultable) · ship Q3 2026 · NO POS API integration (manual upload 3 modos).
  - **Phase 1.5 deferred:** TIER 2B training portal · Q4 2026 / Q1 2027 · assessment pendiente.
  - **Phase 2 future:** TIER 3 (process compliance · cumplimiento fiscal) + inventario dinámico + pronósticos + costos + procurement + integración POS API · Q3-Q4 2027.
  - **Docs sincronizados:**
    - ✅ `08_Estrategia-Producto/_context/05-customer-development/methodology/programa-design-partners.md` v1.0 → v1.1 — 20+ updates · §14 rewrite completo · POS integration removal · pricing model nuevo · Mantenimiento deprecated.
    - ✅ `vocabulario.md` v1.1 → v1.2 — NEW §2.8 Modelo comercial cliente-friendly · NEW §4.5 frases modelo comercial obsoleto · ~15 glossary entries añadidas (subscripción · subscripción continua · compromiso mínimo 90 días · annual prepay · descuento Socio Fundador · fase gratuita · high-touch onboarding · setup fee NUNCA · Mantenimiento deprecated · TIER 1/2A/2B/3 · Phase 1/1.5/2 · modos de upload · POS API integration).
    - ✅ `posicionamiento.md` v1.2 → v1.3 — §7 NEW subsecciones "Modelo comercial" + "Producto — Phase 1 vs Phase 2" · anti-position setup fee explícita · diferenciador #2 reframe (manual upload Phase 1 → API Phase 2).
  - **Pendiente Fase C (post Product Strategy v0.1):** `promesa-de-marca.md` v1.0 → v1.1 si oferta/pricing crea nuevas commitments + posible refinamiento post-VP statement.
  - **Pricing exact deferred:** $1,500/mes hipótesis · per-sucursal vs fixed · tiers · annual prepay % · todo a definir en `Product Strategy/_context/03-oferta-y-pricing/01-pricing-tiers-hipotesis.md` futuro.
  - **Siguiente:** arranca Paso 2 Product Strategy (`00-marco-y-metodologia/00-marco-product-strategy.md` v1.0 · methodology choices VPD primary + JTBD overlay + Kano · sin fricción de inconsistencias upstream).
- **Wave 1 cascade audit Perplexity report → research backbone completado 2026-05-23 (3 docs):**
  - ✅ `02-customer-research/07-voice-of-customer.md` v0.1 → v0.1.1 — añadidos 4 verbatim quotes (V-031 Jesús Ramírez Allegra · V-032 identity-aspirational contable · V-033 ContadorMx LFPDPPP · V-034 Rappi Merchants discipline) + NEW §3.2 Operator vernacular contable-specific (11 términos: conciliar · timbrar · póliza · DIOT · balanza · EFOS/EDOS · REP · factura global · tasa efectiva · ADD · despacho) · library total 30 → 34 entries · index §4.1 actualizado.
  - ✅ `02-customer-research/02-jobs-to-be-done.md` v0.1 → v0.1.1 — §6.2 contable rewrite mayor de "admin/contador interno" minimal a stakeholder load-bearing con Jobs/Pains/Gains depth + buying committee role + silent veto pattern + 2-3 sucursales inflection + LFPDPPP 2025 dimension.
  - ✅ `01-industry-and-market/08-entorno-regulatorio.md` v1.0 → v1.0.1 — §2.8 actualizado con SAT 2026 specifics (Comunicado 53/2025 Oct 20 · 16,200 audits planeadas · 12,000 PyME allocation · risk-based algorithmic selection · 4 restaurant-specific risk flags) + NEW §2.9 propinas fiscal treatment unresolved (SAT Criterio 43 vs Tribunal Colegiado 2021 · addenda PROPINAS) + §10.1 LFPDPPP actualizado con INAI dissolution → Secretaría Anticorrupción + contables externos como data processors técnicamente.
- **Wave 2 cascade completado 2026-05-23 (3 docs):**
  - ✅ `02-customer-research/05-buying-process-y-criterios-de-decision.md` v0.6 → v0.7 — añadidas §10.8 Silent veto pattern del contable (NEW critical insight con diagnostic table + mitigation framework anti-silent-veto) + §10.9 Scale dynamics 1/2-3/4-5 sucursales (inflection point al 2-3 sucursales · alinea con beachhead Sub-segmento B · sales motion shift recommendations).
  - ✅ `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` v0.4 → v0.5 — añadida §3.7.5 con 7 contable-specific objections Perplexity-derived (¿XMLs? · ¿CONTPAQi? · ¿catálogos SAT? · cliente no entiende · ¿PAC? · suscripción no incluye contador · LFPDPPP) cada una con quién/trigger/disarming/anti-tactic + §3.7.6 Silent veto dynamic con diagnostic + mitigation framework.
  - ✅ `02-customer-research/03-pains-y-workarounds.md` v0.4 → v0.5 — NEW §2.5 Dolores fiscales/cumplimiento load-bearing del contable heredados al operador (4 sub-pains: CFDI reconciliation manual 25-35% workload · propinas treatment unresolved · LFPDPPP 2025 burden · audit defense stress) + §2.5.5 resumen para sales motion + product roadmap.
- **Wave 3 cascade completado 2026-05-23 (4 docs):**
  - ✅ `Branding/vocabulario.md` v1.2 → v1.3 — 11 contable terms añadidos a §2.6 Cumplimiento y fiscal (conciliar/timbrar/póliza · DIOT/balanza · EFOS/EDOS · REP · factura global · tasa efectiva · ADD · despacho) + entries individuales en §9 glossary alfabéticamente ordenadas.
  - ✅ `01-industry-and-market/06-estructura-y-ecosistema.md` v1.0 → v1.0.1 — §6.7 expandido: CONTPAQi ecosystem (1.2M users · 6K distributors) · Aspel ecosystem · 3 alianzas POS↔CONTPAQi documentadas (Soft Restaurant Nov 2022 · MyBusiness POS May 2025 · CONTPAQi ADD) · distribuidores Tijuana LIMAC + SYCA · implicación strategic Phase 2 CONTPAQi integration gating.
  - ✅ `03-competitive-analysis/04-feature-y-pricing-comparative.md` v0.2 → v0.2.1 — §5.2 SoftRestaurant CONTPAQi cell update con alliance Nov 2022 detail + NEW §5.6 CONTPAQi ecosystem dominance landscape (table comparativa 5 POS vendors · industry standard reference + Zenet Phase 2 architecture spec implication).
  - ✅ `Branding/posicionamiento.md` v1.3 → v1.4 — §3 audiencia secundaria contable enriched: silent veto pattern + 2-3 sucursales inflection point + CONTPAQi stack dominance + Phase 2 competitive gating.
- **Cascade audit COMPLETO post-Perplexity report 2026-05:** 3 waves · 10 docs updated · 1 doc nuevo (customer-profile.md v0.1.1) · workspace state fully synced 2026-05-23. Customer-profile.md insights ahora canonical en research backbone (customer 02-07 · industry 06+08 · competitive 04) + Branding (vocabulario v1.3 · posicionamiento v1.4). Total cascade effort: ~5-6 hrs across the 10 cascade docs.
- **Siguiente recomendado:** continuar Product Strategy department con `01-propuesta-de-valor/01-value-map.md` v0.1 (Value Map component del VPD canvas · 2do doc del subfolder).
- **Subfolder `Market Research and Analysis/_context/03-competitive-analysis/` cerrado v0.1** con 8 docs:
  - 00-marco (v1.0) · 01-mapa competitivo (v0.3) · 02-directos deep dive (v0.2) · 03-indirectos (v0.2) · 04-features-pricing (v0.1) · 05-GTM positioning (v0.1) · 06-adoption/coexistence (v0.1) · 07-defensibility synthesis (v0.1).
  - **5 Perplexity Pro queries integradas** (Q1-Q5 · DeepSearch 2026-05-15/16) · 45 vendors mapped · 14 moats analyzed en doc 07 · 8 matrices comparativas en doc 04 · 11 vendor scripts coexistence/switching en doc 06.
  - **Reframing fundamental v0.1:** moat #1 umbrella reframed como **multi-agent AI specialist agency-as-SaaS** (NOT typical SaaS · NOT pure consulting agency) · 95% Zenet scenarios MX = adoption/coexistence (NOT switching).
- **Subfolders 01-industry-and-market + 02-customer-research** se mantienen v1.0 + v0.1 sin cambios.
- **Draft work pending review:** `_context/05-market-insights/01-vision-plataforma-zenet.md` v0.1 (platform play exploration).
- **Branding** strong v1.0 en tres secciones (strategy, story, voice/tone). Visual identity, design system, examples + guidelines deferred.
- **Brand language update aplicado 2026-05-18:** plural agency framing (*"el producto ES la agencia de agentes especialistas"*) propagado a CLAUDE.md §4 + §7 + §8 + `Branding/_context/01-brand-strategy/posicionamiento.md` (v1.0 → v1.1, §2 Categoría reescrita con 4to componente "Agencia de agentes especialistas" + naming convention). Heredado doc 07 §Apéndice ahora resuelto.
- **Cleanup aplicado 2026-05-18:** frontmatter YAML reparado en `03-competitive-analysis/04-feature-y-pricing-comparative.md` + `05-gtm-y-positioning-comparado.md` (`## name:` → `name:` con cierre `---`).
- **Nuevo doc 2026-05-18:** `05-market-insights/00-por-que-ahora.md` v0.1 — tesis temporal de Zenet (7 secciones: tesis 1 frase + 5 fuerzas cluster narrative · 10 sub-fuerzas + counterfactual histórico 2018/2020/2022 + external validation 4 angles + 6 windows-closing + 6 risks/leading indicators + 7 implicaciones operativas). Síntesis pura sobre research backbone (industry v1.0 + customer v0.1 + competitive v0.1). White space dual-layer framing (global + LATAM) como pivot del argumento. Pendiente v0.2: design partner validation + cifra verification (nearshoring · WhatsApp penetration · vertical AI premium).
- **Other departments** (Analytics, Email/CRM, Product Strategy, SEO/Content, Social Media) remain pending — folders exist, no internal structure yet.

**Next work — pending user decision:** opciones discutidas con Alan 2026-05-18:
- (A) Próximo subfolder Market Research — `04-category-and-trends/` (folder exists empty) o `05-market-insights/` v0.1 draft → v1.0.
- (B) Activar Product Strategy (absorbe Value Proposition).
- (C) Activar SEO/Content o Social Media (aprovecha doc 07 VoC + doc 07 defensibility synthesis + LinkedIn ya activo).
- (D) Activar Analytics and Reporting (foundational pero requiere data sources).
- ~~(E) Aplicar brand language update §Apéndice doc 07~~ ✓ aplicado 2026-05-18.
- (F) Cleanup pendiente restante: decidir destino de `04-category-and-trends/` folder (frontmatter docs 04 + 05 ya reparado 2026-05-18 · `Value Proposition/` folder eliminado 2026-05-26 — VP absorbido por `Product Strategy/_context/01-propuesta-de-valor/`).
- **Recomendación viva 2026-05-18:** activar Social Media (LinkedIn founder voice productizado) como siguiente departamento — research backbone v0.1 + voice principles + 30 verbatims + agency-as-SaaS framing ya disponibles. Validar voz en LinkedIn antes de comprometer a landing/SEO.

---

## 3. Project Status

| Section | Status | Brief |
|---|---|---|
| **— FOUNDATION LAYER —** | | |
| **Branding / 01-brand-strategy** | ✓ Complete · revalidado 2026-06-03 | Mission/vision/values (v1.1), positioning (v1.5), brand promise (v1.1), archetype (v1.2) · revalidados contra Product Strategy (antagonista reframe · agency-as-SaaS · modelo comercial 4 tiers · fase gratuita deprecada) |
| **Branding / 02-brand-story** | ✓ Active · narrativa v1.1 | Strategic narrative v1.1 (antagonista reframeado: "sistema atrapado en una cabeza") · origin story pending revalidación del fundador |
| **Branding / 03-visual-identity** | ✓ v2.0 color 2026-07-22 | **`02-color` v2.0: acento canónico = teal profundo `#2E6E62`** (hover `#265C52` · en producción con la landing v2 · **terracota #CC5536 descartado como acento** — v1 archivada · #FF653B descartado desde v1) · arquitectura térmica invertida (base cálida / acento frío) · `00-marco` v1.0 · `03-tipografia` v1.0 (**Onest+Hanken**) · `04-iconografia` v0.2 · `05-aplicacion` v0.2 · `01-logo` v0.1 · **`assets/logos/`** con el imagotipo vectorizado (teal · desde el EPS del brandbook · 16-sep) + **carbón** (`zenet-imagotipo-carbon.svg` · el logo de los materiales impresos desde el tríptico, 20-oct) + los PNG del brandbook. Opens: refrescar referencias terracota en 00/03/04/05 · ilustración BoH full · modo oscuro · design system de producto |
| **Branding / 04-voice-and-tone** | ✓ Complete · revalidado 2026-06-03 | Voice principles (v1.1), vocabulary (**v1.5** · 5-oct: excepción *inteligencia artificial*, solo en la definición de Zenet), writing rules (v1.1) · revalidados (fase gratuita deprecada · 4 tiers · agency framing · convención MXN/USD) |
| **Branding / 05-design-system** | Pending | To be ported from production repo |
| **Branding / 06-application-examples** | Pending | Needs real published outputs to point at |
| **Branding / 07-guidelines** | Pending | Will codify precedent as it accumulates |
| **Branding** — supporting folders (`_sop`, `_templates`, `skills`, `assets`) | Empty | |
| **Market Research / 01-industry-and-market** | ✓ Complete v1.0 | 8 docs cerrados (ver Reference Table sección 13) |
| **Market Research / 02-customer-research** | ✓ Complete v0.1 | 8 docs (etapas, metodología, JTBD, pains, journey, buying, objeciones, VoC). 19 queries Perplexity integradas. Verbatim library en doc 07 (**v0.1.3** · 7-oct) |
| **Market Research / 03-competitive-analysis** | ✓ Complete v0.1 | 8 docs (marco, mapa, directos, indirectos, features-pricing, GTM, adoption/coexistence, defensibility). 5 Perplexity queries integradas. 45 vendors mapped. 14 moats analyzed en doc 07 synthesis. Agency-as-SaaS framing reframe |
| **Market Research / 05-market-insights** | 🚧 Active v0.1 | 2 docs: `00-por-que-ahora.md` v0.1 (tesis temporal) + `01-vision-plataforma-zenet.md` v0.1 (platform play exploration) |
| **— STRATEGY LAYER —** | | |
| **Product Strategy / 00-marco-y-metodologia** | ✓ Active v1.1 | `00-marco-product-strategy.md` v1.1 cerrado 2026-05-22 — 9 secciones · methodology stack refined (VPD primary + JTBD as input source + TIER framework Kano-inspired + Crossing the Chasm + Default Alive secondary references) · versioning convention con `research_stage` extension · cross-workspace ownership TEMPORARY documented con migration path · doc version vs research stage triggers separados. Foundational doc del departamento |
| **Product Strategy / 01-propuesta-de-valor** | ✓ **Subfolder CERRADO v0.1** — 4 docs completed | 4 docs: `00-customer-profile.md` v0.1.1 + `01-value-map.md` v0.1 + `02-fit-analysis.md` v0.1 + `03-vp-statement-compressed.md` v0.1. **VP statement compressed (último doc cerrado 2026-05-26):** 11 secciones · 3-layer structure (Master canonical · 4 stakeholder variations · 6 channel templates — pitch deck Slide 4 · landing hero · sales scripts opening Sesión 1/2/3 + Stage F · founder LinkedIn template · WhatsApp cold outreach · email per stakeholder) · 7 anti-positions consolidated · Phase 1/1.5/2 honest framing · pricing arbitrage 70-100x frame con cuándo/NO usar guidance · hypothesis labeling. **Subfolder progress: 4/4 docs · 100% cerrado · listo para downstream artifacts (pitch deck · landing · sales motion).** |
| **Product Strategy / 02-features-y-scope** | ✓ **Subfolder CERRADO v0.1** — 3 docs completed | 3 docs cerrados 2026-05-26: `00-fase-1-mvp-scope.md` v0.1 + `01-roadmap-hipotesis-fase-1.5-y-2.md` v0.1 + `02-feature-prioritization.md` v0.1. Phase 1.5 + Phase 2 bridge framework · **F7 POS API REMOVED post-research 2026-05-26** (research-validated structural barriers MX SMB) · F5 agentes especializados elevated priority #1 · F6 cumplimiento vía CFDI/PAC direct · F8 partner channel strategy parallel track · F1-F4 reframed (periodic uploads · NOT real-time pipeline) · investor narrative corrected: product phases ≠ geographic phases · LATAM = Geographic Phase 5 + Series A. Methodology unificada cross-phase (TIER + Kano consolidated · scoring 6 dimensiones · 4 edge cases ambiguous categorizations) |
| **Product Strategy / 03-oferta-y-pricing** | ✓ **v0.1 — 7 docs** (6/6 cerrados + 06 argumentación draft) | 6 docs cerrados 2026-05-29/06-01 (~68 pág): `00-marco` v1.0 · `01-modelo-comercial-y-terminos` v0.1 · `02-programa-socio-fundador-offer` v0.1 · `03-pricing-tiers-hipotesis` v0.1 (4 tiers $1,500/$1,999/$1,799 + Enterprise) · `04-viabilidad-economica-y-cogs` v0.1 (sensitivity matrix · MX cost advantage) · `05-wtp-validation-plan` v0.1 (triangulación Behavioral 50% + Qualitative 35% + PSM 15%). **+ `06-argumentacion-de-valor-y-precio` v0.2 draft (2026-09-05)** — cómo se defiende el costo en dinero sin inventar cifras: mapa de gastos → dónde toca Zenet · costo teórico vs real (**la varianza como lo recuperable**) · **el punto porcentual como unidad de conversación** · frontera honesta. **v0.2: §6.1 reformulada** (*el criterio funciona; copiarlo se puede — cuesta años y el mantenimiento no termina*) + §6.6 (Alma Verde = prueba de la ruta alterna) + §6.7 (evidencia de las 5 sesiones · falta el perfil 3). **+ `01-modelo` y `02-programa` con nota de campo v0.1.1 (16-sep):** las **cinco desviaciones** de la oferta Socio Fundador al canon (precio congelado en vez de descuento · mes 1 $2,500 · sin compromiso · devolución anclada a la entrega · el kit como acuerdo) — el canon no se reescribe; gradúan con el primer SF pagado. **`02-programa` v0.1.2 (21-oct): el paquete fundador** — $2,000 + IVA por sucursal o CEDIS con 3 usuarios (extra $250) · lista $4,000 · lo de hoy no sube · lo nuevo, a la mitad · un lugar = un restaurante con sus sucursales y su CEDIS |
| **Product Strategy / 04-go-to-market** | ✓ **v0.1 — 13 docs** (6 cerrados + Fase A + comunidad + 2 bitácoras + scorecard + ICP de hipótesis + proceso de ventas) | 6 docs cerrados 2026-06-01: `00-marco` v1.0 (7 frames · 9 frameworks · framework theatre anti-pattern · 18 decisiones) · `01-gtm-playbook-phase-1` · `02-digital-distribution-strategy` (**LinkedIn ONLY**) · `03-outreach-strategy` · `04-sales-motion-three-session-demo` · `05-channel-partner-strategy` (consultor #1 · contador #2 · demand-side first). **+ `06-plan-de-activacion-y-validacion-fase-a` v0.1** (6 hipótesis H1-H6 · Mom Test · kill criteria · gate a Fase B). **+ `07-plan-de-comunidad-y-eventos` v0.1 draft** (comidas/eventos curados problem-first en TJ como canal de acceso + peer proof · se formaliza con 2-3 relaciones ancla). **+ `08-learnings-de-validacion` **v0.7**** (una entrada por sesión de campo: dicho vs hecho · scores H1-H6 + fit ICP/DP · learnings N=1 · implicaciones · evidencia). **+ `09-bitacora-semanal-fase-a` **v0.14** (última retro: 19–25 oct)** (retro semanal con formato fijo · carril: Notion ejecuta, la bitácora recuerda · **v0.6: los números se mudan al 10**). **+ `10-scorecard-fase-a` v0.1 NEW (2026-09-05)** — el marcador: **tablero del gate** (H1-H6 acumulado con evidencia citada · las 2 condiciones A→B · cobertura de los 3 perfiles) + **serie semanal** (9 semanas reconstruidas · 7 sin movimiento, 4 consecutivas · perfil 3 en cero · la entrada casi sin medir) · 4 decisiones de conteo abiertas · **v0.3 (8-sep): recontado contra el ICP de Fase A (1·0·0) · H6 en dos partes · #1 y #2 cerradas** · **v0.5 (16-sep): §2.2 el embudo de ventas** (9 conteos + Σ desde el 14-sep) · **v0.11 (26-oct)**. **+ `11-icp-hipotesis-fase-a` v0.1 NEW draft (2026-09-08)** — el ICP que la Fase A valida desde septiembre: experimento con kill criteria · statement · 3 perfiles por estandarización previa · dónde buscar vs quién califica · **regla de conteo** · 5 problemas (la carga primero) · anti-ICP (9) · cómo se valida en la mesa (§7) · qué cambia en el gate · trazabilidad vs research. **+ `11-…_edicion-de-campo.md`** → PDF de 12 páginas para la mesa (desde el 16-sep vive en `_export/`, fuera de git). **+ `12-proceso-de-ventas-fase-a` v0.1 CERRADO (2026-09-15) · v0.1.2 (21-oct: §3-§4 con el paquete fundador y el kit v0.3 con firma)** — la venta, del primer mensaje al Socio Fundador activo: script ensayable en 5 etapas · la oferta SF como se dice en la mesa · 11 objeciones · pipeline de 9 etapas + 9 conteos · artefactos y deuda (kit de venta ✅ 16-sep) |
| **Product Strategy / 05-capital-y-finanzas** | 🚧 **Active v0.1 — 3 docs core + tracking xlsx + README** | **Renamed 2026-05-30** desde `05-capital-y-fundraising`. Docs: `00-funding-roadmap-y-milestones.md` v0.1 (cerrado 2026-06-02 · **Path A vs B framework formal** OWNS la decisión que GTM consume · bootstrap-first con pre-seed optionality · pre-seed $100-200K MX-realistic · milestone-anchored funding · funding stages pre-seed/seed/Series A · investor narrative arc · Stage 1→2 split · 8 anti-patterns) + `01-operational-readiness-y-business-setup-phase-1.md` v0.1 (stack 7 identidades + PFAE→SAPI + Tier framework con LOI gate + vendor stack + 5 compliance anchors) + `02-financial-model-y-projections.md` v0.1-pre-draft scaffold (5 triggers para v0.1 construction · 3+ design partners Mes 3+ data) + `README.md` v0.1 (Stage 1/2 trigger framework + tracking pointer) + **`_tracking/zenet-costos-fase-0.xlsx` v1.0** (tracker costos Fase 0 · 3 hojas Catálogo+Tracking Mensual+Dashboard · 26 conceptos pre-poblados · fórmulas NET BURN automático · baseline ~$3,960 MXN/mes). Futures deferred: 03 unit economics · 04 cash flow · 05 IR · 06 treasury |
| **Product Strategy / 06-experience-y-roadmap** | ✓ **1 spec v1.4 + 1 nota** | **`01-diagnostico-v2-spec.md` v1.4.1 (2026-09-28) — el rediseño del reporte de diagnóstico del onboarding, cerrado con el fundador bloque por bloque:** eje = las preguntas del dueño · **5 págs** (tu operación en una página · lo que sale de tus documentos I y II · tu camino en orden · el mes que viene y el detalle) · **v1.1: el área de Compras (§4.3)** — especialista propio, 5 datos del Excel de compras o facturas, barras *"de cada $100 que compras"* por proveedor, *mismo insumo dos precios*, nunca recomendar proveedor · **§7c onboarding v2** (4 pantallas · tabla de áreas · coordinador + especialistas + conversación + sintetizador) · **dos índices** (el sistema de la cocina · *qué tanto se puede enseñar sin una persona clave*) · regla de tres lecturas y de píldoras · tres orígenes de dato (documento · declarado · sector) · el espejo *"lo que nos dijiste y lo que vimos"* · camino en dos tiempos (capturas · rutinas) + mapa de la 1.0 · línea base y *"lo que se movió"* del mes 2 · plantilla con/sin documento · **§8 contrato de generación para los agentes · §9 el asistente del diagnóstico**. Mocks HTML en `_mock/diagnostico-v2/` (4 versiones: primer mes 5 · mes 2 5 · sin costeo 4 · dos sucursales 5 págs); el de primer mes es el **diagnóstico de ejemplo de venta** (`_export/diagnostico-v2/Diagnóstico de ejemplo · Zenet.pdf`). Handoff al repo de producción. + `00-cs-as-agents-vision-nota.md` v0.1-nota (CS-as-Agents vision · NO Phase 1) |
| **— EXECUTION LAYER —** | | |
| **Analytics and Reporting** | Pending | |
| **Email and CRM** | Pending | |
| **SEO and Content** | ✓ **Landing v4.15 EN VIVO** (`zenet.pro` · tag `v4.15`) 2026-12-24 · 3 subfolders | **`01-landing-page/`** — la v4 se publicó el 10-sep (tag `v4.0`) y del 5 al 16-oct pasó por diez versiones, todas en vivo: **v4.1** el video en vez de los cinco pasos · **v4.2** *La realidad de hoy* en tres problemas (los del flyer) · **v4.3** *En concreto* en pestañas con el plano · **v4.4–v4.6** hero y plano alineados con el flyer de primer toque v0.22 · **v4.7** hero isométrico animado (*todo a mano → Zenet carga el trabajo → tú decides lo importante*) · **v4.8** *La solución* con el video «Zenet en acción» (vertical 4:5 en celular) · **v4.9** fuera *El momento*, *El camino* y *Demo* de la barra (guardadas en el lab) · **v4.10** *Cómo empiezas* con cinco pestañas animadas · **desde el 27-nov en `zenet.pro`** · **v4.11** footer con los enlaces legales y Zenet® · **v4.12** definición nueva del hero · **v4.12.1** *Cómo empiezas* sin reinicios ni parpadeo · **v4.13** los íconos de la app · **v4.14** *Cómo empezar* en la barra y en la pestaña 01 · **v4.15** *La realidad de hoy* como en el tríptico, con el 40 %. Docs: `00-estrategia` v0.4.1 · **`01-copy` v0.21** · **`02-prototipo-y-diseno` v4.15** · **`03-hablemos` v0.2** (la versión del chequeo). **`02-como-empezar/`** (antes `02-demo/`) — la página **Cómo empezar** v0.1, EN VIVO desde el 21-dic: sustituye a `/demo`, que redirige con 308; el doc de `/demo` v0.2 está en su `_archive/`. **`03-video-demo/` NEW** — tres guiones con su build (render CDP → ffmpeg, H.264 Main 4.0): **video demo** v1.0 (71 s, aprobado 3-oct) · **pitch** v1.0 (2:02) · **«Zenet en acción»** v0.3 (54 s, el de la landing desde la v4.8). Artefacto vivo de la landing = repo `zenet-landing` |
| **Social Media Content Creation** | ✓ **Built v0.1** 2026-06-03 | **PRIMER Execution dept activado.** Ejecución táctica de digital distribution strategy · voz del fundador productizada para LinkedIn · 13 docs (_context 6 + _templates 4 + _sop 2 + README) · **voz VALIDADA en vivo** · paleta visual validada · perfil instalado · starter pack 5 posts · POST-02 publicado · stealth-first · LinkedIn ONLY · founder-led |
| **— SHARED —** | | |
| **Root `_context/`** | Empty | For shared cross-department context (TBD) |

**Strategic posture (current):**

- **Branding foundation is enough to operate.** No new branding docs unless real published outputs accumulate (then `06-application-examples`) or visual identity decisions firm up (then `03-visual-identity` + `05-design-system`).
- **Market Research subfolders 01 + 02 + 03 form the research backbone.** Subfolder 01 (industry-and-market) is canonical at v1.0. Subfolder 02 (customer-research) cerró v0.1 — `discovery-pre-PMF` etapa declarada, scaffold honesto con disciplina de gaps + roadmap de primary research desde design partners. Subfolder 03 (competitive-analysis) cerró v0.1 — 45 vendors mapped + 14 moats analyzed con 4-dim framework (durability × defensibility × strategic value × category creation potential). Triangulación externa via 19 + 5 = **24 queries Perplexity Pro integradas**.
- **Verbatim library doc 07 (subfolder 02) es activo de marketing operations.** 30 entries con metadata estructurada — primer artefacto retrievable para copy, landing, social, sales enablement. Crecerá con design partner interviews.
- **Defensibility synthesis doc 07 (subfolder 03) es activo de strategic decisions + investor pitch.** 14 moats stack ranked + anti-fragility audit + transferability matriz (5-phase expansion) + investor Q&A + what NOT to compete on. Moat #1 umbrella: agency-as-SaaS para restaurant BoH (NEW category creation positioning). Pending Alan approval brand language update §Apéndice.
- **Product Strategy departamento activado 2026-05-22.** Segundo departamento operativo después de Branding + Market Research. Scope v0.1: 6 subfolders (marco · VP · features/scope · oferta/pricing · GTM · capital). Methodology: VPD primary + JTBD overlay + Kano feature prioritization. Pendiente: redactar 16 docs estimados 6.5-7.5 días concentrados con checkpoint approval por subfolder. Trigger v0.1 → v1.0: 3-5 design partners corriendo Mes 3+ con behavioral data.
- **Department activation order is user-driven.** Alan decides which department starts next based on what operational constraint needs to be unlocked first.

---

## 4. Key Strategic Decisions Log

Canonical decisions that any agent or contributor should preserve. Each links to its source doc — read the source for nuance, not just the bullet here.

### Brand and positioning

- **Categoría declarada:** "Sistema operativo cognitivo para back-of-house de restaurantes." Not a POS, not inventory, not ERP, not chatbot. → `Branding/_context/01-brand-strategy/posicionamiento.md`
- **Audiencia primaria:** dueños operadores y gerentes operativos de restaurantes independientes con 1-5 sucursales en crecimiento, en MX y LATAM, casual independiente como cuisine focus. → `Branding/_context/01-brand-strategy/posicionamiento.md`
- **Arquetipo:** Sabio (primario) + Cuidador (secundario). Rol externo: "tu mano derecha operativa" (analogía sous chef). → `Branding/_context/01-brand-strategy/personalidad-y-arquetipo.md`
- **Primer valor:** "Aumentar, no reemplazar." Operadores que buscan reemplazar equipo con IA quedan fuera del scope (`02-definicion-y-alcance.md` exclusión cultural #2). → `Branding/_context/01-brand-strategy/mision-vision-valores.md`
- **Voz operativa:** 9 principios invariables (lenguaje del operador, sin tech, sin hype, voz activa, una idea por oración, concreto sobre abstracto, el porqué no solo el qué, honestidad sobre marketing, "si no se entiende, fallamos"). → `Branding/_context/04-voice-and-tone/voz-y-tono.md`
- **Idioma:** español neutro latinoamericano con anclaje mexicano. **"Tú"** por defecto. "Usted" reservado para legal y prensa. → `Branding/_context/04-voice-and-tone/voz-y-tono.md`
- **Nombre:** **Zenet** (Z mayúscula, resto minúsculas). El producto ES la agencia de agentes especialistas — no se nombran "los agentes IA" como entidades separadas. Son la inteligencia interna del sistema. Zenet detecta. Zenet sugiere. Zenet acompaña — como equipo cognitivo coordinado, sous chef especializado en cada dominio del back-of-house. → CLAUDE.md sección 8 + `Branding/_context/01-brand-strategy/posicionamiento.md` §2 (v1.1, agency-as-SaaS framing aplicado 2026-05-18)

### Identidad visual (marca/marketing)

- **Acento de marca = teal profundo `#2E6E62`** (hover `#265C52`), canónico desde 2026-07-22 (landing v2 en producción). Razones: diferenciación vs el mar-de-naranja del food-tech · "orden/zen sobre apetito" (BoH no es food-facing) · sale de la familia teal del brandbook. **Terracota `#CC5536` descartado como acento** (v1 archivada; la calidez de marca vive en la base off-white/peach/glass — arquitectura térmica invertida: base cálida / acento frío). `#FF653B` descartado desde v1 (saturación + no-AA). Acento **contenido** (botones · subrayado · números · eyebrows · núcleo del motivo · chips). → `Branding/_context/03-visual-identity/02-color.md` v2.0
- **Tipografía de marca = Onest (display) + Hanken Grotesk (body)** vía Google Fonts. Se **descarta Geon** (sin licencia webfont · el wordmark conserva el lettering como asset). → `Branding/_context/03-visual-identity/03-tipografia.md`
- **Glass cálido reservado a momentos clave** (hero · CTA); resto flat sobrio. Motivo realizado como **red cálida** (equipo coordinado · sistema en red). → `Branding/_context/03-visual-identity/04-iconografia-e-imagen.md`
- **Landing = fuente de verdad del diseño** en spec markdown (`02-prototipo-y-diseno.md` **v3.3**); el artefacto vivo es el **repo `zenet-landing`** (GitHub + Vercel · producción `zenetapp.com`). Version control: git tags (`v1.0`/`v2.0`/`v3.0`/`v3.1`/`v3.2`/`v3.3`) + `lab/` para experimentos + `_archive/` en los specs. → `SEO and Content/_context/01-landing-page/02-prototipo-y-diseno.md`
- **Hero de la landing v4.0.2 (2026-10-05, decisión del fundador · EN VIVO, tag `v4.0.2`; sustituye al subhead de la `v4.0.1` del mismo día):** el párrafo único se reparte en tres piezas. **Definición** bajo el titular: *"Zenet es un sistema con inteligencia artificial, fácil de usar, para el back-of-house de tu restaurante: desde tus compras y tus procesos hasta tus recetas."* · **tres etiquetas junto a los nodos de la red**: *Analiza lo que ya tienes · Lo pone en orden · Lo mantiene al día* (en celular, debajo de la figura y más chicas: tag `v4.0.3`) · **remate debajo de la figura**: *"Tú decides, Zenet lo carga y tu margen lo nota."* Mismo texto que el flyer de primer toque v0.17. Titular y CTA sin cambio. **Excepción de voz:** *"inteligencia artificial"* solo en la definición de Zenet y pegada a lo que hace (`vocabulario.md` v1.5 §3). Descartados: *"el primero"*, *"autónomo"*, *"inteligente"* a secas, *"maximizando la eficiencia"*, *"hasta el servicio al cliente"* (el piso es del POS), píldoras pegadas al botón (parecían botones). A vigilar: *"lo carga"* leído como *"lo cobra"*. → `01-landing-page/01-copy.md` v0.7 · `02-prototipo-y-diseno.md` build v4.0.2
- **Landing v4.15 · *La realidad de hoy* como en el tríptico (2026-12-24, decisión del fundador · EN VIVO, tag `v4.15`; sustituye las escenas de la v4.7 y los textos de la v4.5):** *Cada restaurante crece con su propia forma de operar. Funciona, pero alguien la carga todos los días.* → *Todo depende de 1 a 3 personas · Todo se hace a mano · Cada cambio se come tu margen* → *El mercado está cambiando: **hasta 40%** subieron algunos insumos en seis meses* → *Este es el trabajo que Zenet carga contigo.* **Regresa el único dato con fuente**, que había salido con *El momento*. Es la pausa entre el hero y el video, que ya usan el restaurante isométrico. Durazno y café solo en el detalle que cuenta el problema; el vidrio sigue reservado al hero y al cierre. **Un dibujo puede repetirse; un dato no**, porque a medio conteo diría algo falso. → `01-copy` v0.21 · `02-prototipo` build v4.15
- **Landing v4.14 · *Cómo empezar* sustituye a `/demo` (2026-12-21, decisión del fundador · EN VIVO, tag `v4.14`):** página nueva `zenet.pro/como-empezar` (*Hazle un chequeo a tu restaurante*) en cuatro secciones: el chequeo con la radiografía animada (*Mandas lo que tienes · Zenet lo ve por dentro · Te pregunta, no supone · Te dice por dónde empezar*) · *No es otro sistema que hay que llenar. Tú revisas, no capturas.* · *Para empezar no necesitas* (instalar programas · cambiar tu POS · comprar equipo · pagar instalación · esperar meses) → *Solo lo que ya tienes* · *Si no te sirve, lo dejas. Tus datos son tuyos.* + **Quiero mi chequeo** → Hablemos con `?desde=chequeo`. `/demo` redirige con 308. *Cómo empezar* entra en la barra junto a *Hablemos* (no *Diagnóstico*, como se pensó en la v4.9: la página cuenta todo el arranque). **Reglas:** la radiografía separa lo que está *por escrito* (teal) de lo que vive *en la cabeza de alguien* (durazno), sin decir *"no tienes sistema"* · *chequeo*, no *consulta* · las instrucciones solo piden lo que ya funciona (*Empieza por tus compras · Mándale tus facturas por WhatsApp*) · sin *"menos de 10 minutos"* hasta medirlo con el onboarding v3 · *Tus datos son tuyos* sin *"te los llevas"* mientras la app no los exporte. Los plazos (*El mismo día · La primera semana · Esperar meses*) se publicaron tal cual por decisión del fundador; a vigilar con el onboarding v3. → `SEO and Content/_context/02-como-empezar/00-estrategia-y-copy.md` v0.1 · `01-copy` v0.20 · `02-prototipo` build v4.14
- **Landing v4.12 · definición nueva bajo el titular (2026-11-29, decisión del fundador · EN VIVO en `zenet.pro`, tag `v4.12`; sustituye a la de la v4.7):** *"El sistema operativo con inteligencia artificial para la cocina y la administración de tu restaurante. Carga el trabajo manual de tus compras, tu inventario, la ingeniería de costos, tus protocolos diarios y más."* Abre con la categoría; *back-of-house* se dice *"la cocina y la administración"* (las dos áreas del plano del flyer); se queda **"carga"**, no *"automatiza"*; sale *"fácil de usar"*. El titular **no cambia**: se descartó *"El caos y el tiempo no son el precio…"* porque es la raíz emocional y pega por ser una sola idea. Descartados: *"inteligente"* a secas · *"ingeniería de menú"* (depende de Ventas, en construcción) · *"costos operativos"* · *"administración trasera"*. *"Ingeniería de costos"* quedó por decisión del fundador; a vigilar en las demos (alternativa: *"el costo de tus recetas"*). El flyer de primer toque se alinea al reimprimirlo. → `01-copy` v0.19 · `02-prototipo` build v4.12
- **Landing v4.10 · *Cómo empiezas* (2026-10-16, decisión del fundador · EN VIVO, tag `v4.10`):** *En concreto* pasa a ***Cómo empiezas*** · *Empieza con lo que ya tienes: tus compras y tus ventas.* · *Sin instalar nada y sin cambiar tu POS. Desde tu laptop, tu tablet o tu celular.* Cinco pestañas, cada una con su animación hecha con piezas del producto (no con el restaurante isométrico, que ya usa el video): **Tu diagnóstico inicial** (chequeo: cómo está hoy · por dónde empezar, con facturas primero) · **Tu operación en orden** (antes → después: el mismo insumo en tres nombres y tres unidades → uno solo en kg) · **Compras y proveedores** (WhatsApp → la pantalla de Precios de la app, tal como es) · **Ventas y lo que vas a necesitar** (*En construcción*: ventas → receta → inventario → orden en borrador, *tú la apruebas*) · **Tu restaurante inteligente** (preguntas a Zenet; se encienden las partes de la operación de donde sale cada respuesta). Sale el plano; *"Tu POS se queda"* vuelve en el subtítulo. Muestra ventas, pronóstico y orden de compra sugerida, que todavía no corren (decisión del fundador). → `01-copy` v0.18 · `02-prototipo` build v4.10
- **Landing v4.9 · una landing más corta (2026-10-14, decisión del fundador · EN VIVO, tag `v4.9`):** salen *El momento* y *El camino* (el camino repetía el video de *La solución*; se guardan en `zenet-landing/lab/_secciones-retiradas-v4.9.html` para volver a ver su información) y sale *Demo* de la barra (`/demo` ya no es una demo; la página sigue en línea porque hay material que la enlaza, y redirigirá a una futura entrada *Diagnóstico*). Con *El momento* se va el único dato con fuente (el 40 % de CANIRAC): es lo primero que vuelve si falta el *"¿por qué ahora?"*. → `01-copy` v0.17 · `02-prototipo` build v4.9
- **Landing v4.8 · *La solución* con el video «Zenet en acción» (2026-10-14, decisión del fundador · EN VIVO, tag `v4.8`):** sustituye a *Cómo trabaja* y va **justo después de *La realidad de hoy*** (problema → solución → por qué ahora). Solo la etiqueta *La solución* y el video, sin titular visible, a pantalla completa en escritorio. El video (54 s, sin sonido) **sustituye al video demo**: el restaurante en calma → *Nada de meses para arrancar, ni instalaciones complicadas* (el día 1, con tus documentos) → *Para una sucursal o para todas* → *Lo que tomaba horas, en minutos* (orden de compra · cotizaciones lado a lado, *tú eliges* · los números de cada sucursal en el celular) → *Misma receta · Mismo proceso · Misma calidad* → el cierre del video demo (*El caos no es el precio de tener un restaurante*). **Horizontal en escritorio y tablet, vertical 4:5 en celular** (el horizontal no se leía a 360 px). Salen el video demo y la caja *"Tu POS se queda. Tu equipo también"*. Muestra órdenes de compra y cotizaciones, que salen en semanas (decisión del fundador). Pendiente: decidir qué pasa con *El camino*. → `03-video-demo/02-guion-zenet-en-accion.md` v0.3 · `01-copy` v0.16 · `02-prototipo` build v4.8
- **Landing v4.7 · hero isométrico animado + *La realidad de hoy* con escenas (2026-10-12, decisión del fundador · EN VIVO, tag `v4.7`):** la red de nodos se sustituye por **el back-of-house de un restaurante en isométrico** (camión → recepción → almacén y cuarto frío → cocina → oficina → salón), en **dos columnas en escritorio** (titular en tres renglones a la izquierda) y animado en tres momentos: *Hoy, todo se hace a mano.* (globos peach sobre quien hace cada tarea) → *Zenet carga el trabajo.* (el teal recorre los muros; los globos pasan a *Cuánto pedir, ya calculado · Órdenes de compra listas · Compras al día · Una foto y listo · Recetas costeadas*) → *Tú decides lo importante.* Definición nueva: *"…que carga el trabajo manual del back-of-house de tu restaurante: desde tus compras, costos e inventario hasta tus protocolos diarios y más."* Sale el remate *"Tú decides, Zenet lo carga…"*. *La realidad de hoy*: tres mini-escenas del mismo restaurante (la oficina de noche · Costos ↑ / Margen ↓ · el gerente con la fila). **Reglas de la escena:** el teal es solo de Zenet; lugares y objetos reales, no iconos. **Se publicó sabiendo que dos "después" aún no corren** (órdenes de compra: semanas; pronóstico de demanda: en construcción) — decisión del fundador. → `01-copy` v0.15 · `02-prototipo` build v4.7
- **Landing v4.6 · plano de *En concreto* = el del flyer v0.22 (EN VIVO, tag `v4.6`):** Cocina *Recetas · Estandarización · Protocolos* · Administración *Compras · Proveedores · Almacén · Costos*. **Con esto la landing y el flyer de primer toque dicen lo mismo** (definición, tres problemas y plano). → `01-copy` v0.13 · `02-prototipo` build v4.6
- **Landing v4.5 · *La realidad de hoy* pasa a ser la sección 2 (decisión del fundador · EN VIVO, tag `v4.5`):** orden hero → La realidad de hoy → El momento (primero el reconocimiento, después los datos; el orden del flyer). Subtítulo: *"Detrás de cada restaurante, la administración se hace a mano, cambia todo el tiempo y depende de unas cuantas personas."* Tres problemas del flyer v0.22: *Todo se hace a mano* (dibujo nuevo) · *Cada cambio se come tu margen* (cierre: *"Te enteras hasta el cierre, y toca rehacerlo todo"*) · *Todo depende de 1 a 3 personas clave* (*"Puede ser tu administrador, tu gerente, tu chef o tú…"*). (Plano de §6: hecho en la v4.6.) → `01-copy` v0.12 · `02-prototipo` build v4.5
- **Landing v4.4 · hero alineado con el flyer de primer toque (decisión del fundador · EN VIVO, tag `v4.4`):** definición *"…para el back-of-house de tu restaurante: desde tus compras, tu inventario y tus procesos hasta tus recetas."* + una 4ª etiqueta en la figura, *"Con menos trabajo a mano"* (responde al problema #1 nuevo del flyer, *"Todo se hace a mano"*). (Los tres problemas: hechos en la v4.5; queda §6.) → `01-copy` v0.11 · `02-prototipo` build v4.4
- **Landing v4.3 · *En concreto* = cinco pestañas con el plano del restaurante (2026-10-06, decisión del fundador · EN VIVO, tag `v4.3`):** de cinco tarjetas a pestañas que se abren al hacer clic; a la derecha, el plano del flyer (Cocina · Administración · Piso *"Tu POS se queda"*) enciende las áreas donde entra Zenet y abajo aparece lo que ve el operador. Orden del video: *Tu operación en orden* · *Tus recetas, escritas y costeadas* · *Tus compras y tus proveedores* · *El manual que el nuevo consulta solo* · *Tu mano derecha, que conoce todo* (todo el plano encendido, el núcleo debajo y *"¿Por qué mi food cost está en 35%?"*; Zenet explica, no aconseja). *"Copiloto"* descartado por *"mano derecha"*; *"optimizar"* por *"te dice dónde puedes ajustar"*. → `01-landing-page/01-copy.md` v0.10 · `02-prototipo-y-diseno.md` build v4.3 · `lab/v5-concreto-plano.html`
- **Landing v4.2 · *La realidad de hoy* en tres problemas (2026-10-05, decisión del fundador · EN VIVO, tag `v4.2`):** de cinco tarjetas a tres, **las mismas del flyer de primer toque v0.18**: *Todo depende de 1 a 3 personas clave* · *Cada cambio se come tu margen* · *Trabajo pesado y alta rotación*. Flyer, video y landing dicen ahora los mismos tres problemas. La del dinero no va como cuarta: ya vive en *El momento* y en el cierre de la sección. **Subtítulo nuevo (tag `v4.2.1`):** *"Muchos restaurantes sobreviven buscando más ventas, cuando lo que necesitan es una operación rentable y eficiente."* (*"eficiente"* por decisión del fundador, en tercera persona). → `01-landing-page/01-copy.md` v0.9 · `02-prototipo-y-diseno.md` build v4.2
- **Landing v4.1 · *Cómo trabaja* = el video demo (2026-10-05, decisión del fundador · EN VIVO, tag `v4.1`):** los cinco pasos y su introducción salen; entra el video demo (71 s, sin sonido, con *"Ejemplo · datos ficticios"* en el propio video) con un botón *"Ver cómo funciona · 1 min"*. Las dos líneas de cierre se funden en una: *"**Tu POS se queda. Tu equipo también.** Zenet trabaja detrás: en tus costos, tus compras y tu operación, y le quita a tu equipo el trabajo de cargar el sistema. **La última palabra siempre es tuya.**"* Razón: la landing tenía mucho texto; el video enseña lo que los pasos explicaban. El video muestra partes que todavía se terminan (WhatsApp, cotizaciones): el fundador decidió dejarlo así. **Regla técnica:** todo video de la landing va en H.264 Main nivel 4.0 (el High 5.0 no arrancaba en iPhone). A vigilar: que *El camino* no se sienta repetido justo debajo. → `01-landing-page/01-copy.md` v0.8 · `02-prototipo-y-diseno.md` build v4.1
- **Reglas de contenido de la landing (canónicas desde 2026-09-02 · cifras actualizadas 2026-12-24):** **cifras de impacto de Zenet = nunca** hasta la primera curva real de un Socio Fundador · **cifras de contexto del sector = solo en *La realidad de hoy*, máx. 2-3, con fuente y año, que eduquen el mecanismo del operador** (24-dic: antes, solo en *El momento*, que salió en la v4.9; hoy la única es el 40 % de CANIRAC; la regla se reabrió por D0: la landing pasa a ser primer contacto digital sin Alan presente — `00-estrategia` bloque v0.4) · **cero colores de alerta en las superficies de marketing** — landing · `/demo` · edición de campo — (la tensión se marca con peach `#F4DED0` y se apaga al volver la calma teal; **acotada 2026-09-09:** no gobierna la app — su design system vive en el repo de producción — y las pantallas del producto se muestran en la landing tal como son, sin retocar) · **nunca "falta de X"** (su sistema funciona: se sostiene con él; decirle inestable/desordenado/ineficiente es ataque a identidad) · **los agentes no se nombran** (Zenet es uno, también en las animaciones). → `SEO and Content/_context/01-landing-page/00-estrategia-y-estructura.md` §4

### Scope and ICP

- **Filtro de formalidad mínimo:** RFC con actividad empresarial + CFDI 4.0 regular + 1+ año operando. Sin esos tres, el operador no es ICP. → `Market Research/_context/01-industry-and-market/02-definicion-y-alcance.md`
- **Scope core categórico:** casual independiente formal con BoH propio + identidad propia + cocina protagonista. Modelos operativos equivalentes (gastropub/brewpub con cocina, microcadena profesionalizada, grupo multimarca chef-driven, restaurante chef-driven concesionado en hotel boutique) entran al scope. → `02-definicion-y-alcance.md`
- **Beachhead pre-PMF:** Sub-segmento B = 2-3 sucursales en consolidación operativa, dueño-operador hands-on con gerente, recién abrieron 2da sucursal y la operación se rompió. → `04-segmentacion-de-mercado.md`
- **ICP arquetípico:** Carlos Mendoza, dueño-operador 42 años, mariscos en Zona Río Tijuana, 12 años operando, 2 sucursales, abre WhatsApp 60 veces al día. → `05-perfil-de-cliente-ideal.md`
- **Buying committee:** "El chef adopta, el dueño paga, el contador autoriza." Los tres deben estar cubiertos antes del cierre o la venta entra en limbo. → `08-entorno-regulatorio.md` §12

### Geografía y expansión

- **5 fases declaradas:** Fase 1 TJ → Fase 2 BC completa (Mexicali, Ensenada, Rosarito, Tecate, Valle de Guadalupe como caso especial) → Fase 3 operativa (Sonora, Querétaro, Puebla) → Fase 3 bis (Mérida, modelo remoto + partnership obligatorio) → Fase 4 (GDL, MTY, CDMX) → Fase 5 (LATAM con Serie A). → `07-geografia-y-expansion.md` §2
- **Tres modelos operativos de expansión:** Modelo 1 periferia accesible (BC, equipo TJ + viajes Alan), Modelo 2 plaza con consultor partner local (Fase 3 operativa), Modelo 3 plaza remota con partnership obligatorio (Fase 3 bis Mérida y futuro Fase 5). → `07-geografia-y-expansion.md` §16
- **Valle de Guadalupe:** caso especial activable desde Año 1 con regla "abrir la puerta, no salir a tocarla". → `07-geografia-y-expansion.md` §8.2
- **Disciplina de avance entre fases:** por pre-condición medible, no por calendario. (5 design partners + NPS≥40 → Fase 2; 15-25 clientes activos + retención ≥80% → Fase 3 operativa; etc.) → `07-geografia-y-expansion.md` §16.5

### Pricing y comercial

- **Pricing uniforme dentro de MX.** $1,500 MXN/mes/sucursal en Fase 1. Descuentos por etapa (Fase 0 design partners 20-30%), no por plaza. LATAM se evalúa con Serie A. → `07-geografia-y-expansion.md` §17

### Equipo, capital y estructura (Fase A · 2026-08-30)

- **NO contratar ingeniería ahora.** El cuello de botella no está en producto (V1 va adelante, la validación va atrás). 1-2 ingenieros = 10-30× el burn actual, con cero LOI. Se revisa cuando la validación desbloquee, no antes. → `Product Strategy/_context/04-go-to-market/09-bitacora-semanal-fase-a.md`
- **NO cofundador ahora — escalera en su lugar.** Cuesta 20-50% (más que una ronda pre-seed completa, 10-20%), es la decisión más irreversible, y el hueco real —las conversaciones— es founder-led por naturaleza. → misma fuente
- **Asesor: Juanjo Gutiérrez es el candidato.** Construyó tech de logística en TJ y la escaló a España, **y vendió software B2B a restaurantes y cafés en Tijuana** — la motion exacta que hoy no avanza. → misma fuente


### ICP y validación (Fase A · 2026-09-08)

- **El ICP de la Fase A es un experimento explícito, no el canon.** Operador chico (1-2 sucursales · 3 aceptable) que carga la operación él mismo, joven y abierto a lo digital · perfil ③ sin estandarizar como centro, ② y ②b (cafetería con cocina propia) adyacentes, ① estandarizado fuera (carril de producto). Los docs de research no se editan hasta que gradúe (5-8 conversaciones registradas). → `Product Strategy/_context/04-go-to-market/11-icp-hipotesis-fase-a.md` §0 · §1 · §10
- **El eje de segmentación es el nivel de estandarización previa, no el número de sucursales.** → `11` §1.2
- **Dónde buscar ≠ quién califica.** Joven/abierto/canal es targeting — necesario para entrar, no suficiente para contar. Fit = 3 eliminatorios (formal · cocina propia · problema estructural) + 6 calificadores (carga · siente el número · hay algo que extraer · delega la carga no el criterio · ventas $200K-2M · decide solo). → `11` §2
- **Regla de conteo del N:** 3 eliminatorios + ≥4 de 6 calificadores + *quién valida qué* (gerente/chef valida H1-H4; solo el que paga valida H6 e intent) · N por cuenta · lo no sondeado cuenta como ausente. Umbrales = hipótesis, se afinan con 3 sesiones. → `11` §2.3
- **"Hay algo que extraer" es calificador, no eliminatorio** — es la hipótesis que el experimento prueba; su falla repetida (3×) es kill signal, no exclusión silenciosa. → `11` §0.3 · §2.3
- **El precio se dice, no se pregunta.** No en el primer café · nunca se evade · siempre con el argumento del punto. H6 se lee en dos partes: *pozo* (¿le cuesta hoy?) y *precio* (¿acepta el ancla al oírlo?). Un *"pagaría"* sin precio dicho no es dato. → `11` §7.7 · `10-scorecard` §1.2
- **Anti-ICP de campo (3 nuevos):** números conformes · nada que extraer · dice que sí y no da. → `11` §6
- **Cuándo subir de segmento:** 2-3 Socios Fundadores del perfil ③/② activos con retención al Mes 3 — pre-condición, no fecha `[umbral por fijar]`. → `11` §0.4
- ~~**El ask #1 de campo son las facturas por WhatsApp, no la reunión**~~ **(2026-09-10 · superseded 2026-09-16 — ver bloque *Ventas*: el diagnóstico se paga, así que el primer toque no pide facturas).** Es lo único que un operador del perfil ③ puede dar **sin preparar nada** —ya existen en su teléfono— y devuelve un número suyo (*qué subió y cuánto pesa al mes*). Regla dura: **se paga en 48 h o no se manda**; un ask que no se paga quema la relación. Cinco facturas, no *"tus facturas"*: un número cerrado se cumple hoy, un pedido abierto se posterga. → `Product Strategy/_templates/mensajes-outreach-fase-a.md` v0.2 #7 · `11` §7.8
- **`/demo` no se nombra como una etapa del camino** (2026-09-10). Es la **antesala del análisis** y la puerta a la app; nombrar etapas ahí obliga a re-sincronizar la página cada vez que el camino se reordena — pasó con la v4 (el análisis se movió de la Etapa 1 a la 2). Y **Compras no es la puerta del demo: es lo primero que se toca ya dentro** — va como paso 04, no antes del ask de documentos. → `SEO and Content/_context/02-como-empezar/_archive/2026-12-21_00-estrategia-y-copy-demo-v0.2.md` decisiones #9 y #12 *(desde el 21-dic `/demo` redirige a `/como-empezar`; la regla "las instrucciones solo piden lo que ya funciona" sigue viva ahí)*

### Ventas (Fase A · 2026-09-15/16)

- **La oferta Socio Fundador es un experimento sobre el canon comercial, con cinco desviaciones registradas:** (1) $1,500 = precio de lista **congelado para siempre**, no 20-30 % de descuento · (2) mes 1 a **$2,500 + IVA** con el diagnóstico, por adelantado — no es setup fee, es el mes con Alan adentro y el compromiso revelado que H4 pedía · (3) **sin compromiso** de 90 días — el candado es el precio de fundador, que se pierde al salir · (4) **devolución sin plazo, anclada a la entrega** del diagnóstico, no a una ventana de 7 días · (5) **el acuerdo es el kit de bienvenida** con *"va"* por WhatsApp o firma en papel, no MSA + DocuSign. El canon no se reescribe; cada desviación se lee en una columna del embudo y gradúan a v0.2 con el primer SF pagado. → `03-oferta-y-pricing/02-programa-socio-fundador-offer.md` y `01-modelo-comercial-y-terminos.md` (nota de campo) · `12-proceso-de-ventas-fase-a.md` §3
- **Paquete fundador y la regla de la mitad (21-oct, decisión del fundador · sustituye los 5 usuarios del 8-oct):** lista **$4,000** + IVA por sucursal con **3 usuarios** (usuario extra $500) · Socio Fundador **$2,000** + IVA por sucursal con **3 usuarios** (usuario extra **$250**): todo exactamente la mitad. **Paquete fundador, congelado:** diagnóstico inicial · Estandarización y Manual Operativo · Compras (incluye órdenes de compra y cotizaciones cuando salgan) · Ventas (con la orden sugerida, cuando salga) · el asistente · el acompañamiento del fundador. **Regla:** lo que entra hoy no sube mientras siga activo, aunque Zenet cambie sus paquetes · lo nuevo, siempre a la mitad del precio de lista · si un modelo nuevo le conviene más, se cambia y paga la mitad · cada sucursal o CEDIS que agregue entra al precio de fundador; el CEDIS se cobra como una sucursal; un lugar = un restaurante con todas sus sucursales y su CEDIS. Candado en el kit: se pierde si cancela (el de costos de terceros se retiró). **Kit de bienvenida v0.3 (21-oct):** 4 páginas carta, en tercera persona (Zenet / Alan, el fundador), bienvenida + qué mandar y el pago + *Lo que acordamos* en 16 cláusulas por bloques A-G. → `02-programa` (actualización 21-oct) · `_templates/kit-bienvenida-socio-fundador.html`
- **Precio fijo de Socio Fundador (5-oct, decisión del fundador · sustituye las desviaciones 1 y 2 de abajo):** lista ~~$3,000~~ **$4,000** (8-oct: el fundador la sube; Zenet se compara con el trabajo manual y las soluciones de back-of-house para cadenas, no con un POS; el fundador queda en la mitad) + IVA por sucursal al mes · fundador **$2,000** + IVA por sucursal **desde el primer mes**, congelado para siempre mientras siga activo · ~~desde la 3ª sucursal $1,500~~ **(8-oct: sale; entran 5 usuarios incluidos por sucursal + usuario extra $250 + IVA al mes, a precio fijo; sin descuento por volumen, los grupos se cotizan aparte; el contador del cliente no cuenta como usuario — regla interna)** · sin mínimo de sucursales · se paga el día del sí; el mes 1 corre desde la entrega; devolución del primer mes si el diagnóstico no le sirve. Se descartaron $1,500/$2,500 (menos margen) y la propuesta de mínimo 2 sucursales y congelado 12 meses (deja fuera al ICP de 1 sucursal y quita el atractivo principal). Riesgo vigilado: al operador chico (< $300K/mes) $2,000 se acerca a un punto entero → si lo rechazan por precio se anota como dato de H6, no se baja. → `02-programa` y `01-modelo` (actualización 5-oct) · `12` §3 · flyer, kit y script
- **El diagnóstico se paga antes de recibirse → el primer toque no pide facturas ni promete un número gratis.** Manda el **diagnóstico de ejemplo adjunto** y pide el café de 20 minutos (*"cómo se vería el tuyo"*). Pedir facturas gratis regala lo que se cobra. → `_templates/mensajes-outreach-fase-a.md` v0.3 #9 · `12` §1
- **Guión ≠ proceso de ventas.** El guión (`guion-conversacion-y-demo` v0.6) conoce al ICP con el Mom Test — dolores y aspiraciones, sin venta; el doc 12 vende. Dos instrumentos; no se fusionan ni se apuntan como continuación. → `12` §0.3
- **Validación y venta viven en el mismo scorecard, en tablas distintas:** §2.1 la serie de hipótesis (H1-H6) · §2.2 el embudo (9 conteos + Σ). **Conteos, no porcentajes** — con cinco lugares una tasa es ruido; lo que informa es en qué columna se para la gente. → `10-scorecard-fase-a.md` §2 · `12` §6.3
- **Reglas de tiempo y cobro del Socio Fundador:** el mes 1 corre desde la entrega del diagnóstico · fecha de corte mensual · pago por adelantado con 5 días de margen · si no llega, pausa sin recargos · 30 días → el lugar se libera y el precio de fundador se pierde. Facturación `[Provisional]` hasta el contador. → `12` §4 · kit de bienvenida p.2
- **Marca registrada:** el IMPI otorgó el registro de Zenet (2026-09-14) → `Zenet®` en materiales. **Dominio nuevo decidido: `zenet.pro`** (2026-11-22, decisión del fundador: el nombre intacto, corto de dictar, sin la confusión IA/AI de `zenetai.com` y *pro* = profesionalizar la operación; riesgo vigilado: `.pro` es poco común en México). Respaldo sugerido: `zenetai.com`. **Migrado el 27-nov** (sesión del dominio, Task 64): la landing vive en `zenet.pro`, `zenetapp.com` redirige con la misma ruta, el correo es `@zenet.pro` y la app va a `mi.zenet.pro`; `go.zenetapp.com` sigue vivo por los QR impresos. → memoria `dominio-y-marca-zenet`

### Diagnóstico v2 (producto · 2026-09-21 · Compras 2026-09-23)

- **El reporte de diagnóstico se organiza por las preguntas del dueño, no por los módulos de Zenet**, con dos índices (cocina · gente), tres orígenes de dato y sin gramática de déficit. Cifras en pesos = *lo que vale un punto* y *lo que hoy estás arriba del techo*; nunca una "brecha $0". → `Product Strategy/_context/06-experience-y-roadmap/01-diagnostico-v2-spec.md` §1 · §3
- **Solo se numera lo que ya corre en Zenet**; la 1.0 completa se muestra como mapa narrativo "en construcción con los primeros Socios Fundadores", sin fechas. Misma regla que la landing. → spec §5
- **"Lo que se movió desde tu línea base", nunca "ahorros con Zenet"**; solo desde la 2ª corrida y nunca en el ejemplo de venta. **La comparación con el precio de Zenet no va en el documento**: la dice Alan en la mesa. → spec §3.5 · §6
- **El asistente del diagnóstico** aclara y no propone (no precios, no proveedores, no menú); no inventa; no se nombra como agente. → spec §9
- **Compras es un área propia del reporte, con su especialista en el onboarding** (23-sep): lee el Excel de compras o las facturas del dueño y muestra cobertura · concentración por proveedor (*"de cada $100 que compras"*) · lo que se movió en % y en pesos al mes · *mismo insumo, dos precios* · quién subió más. **Es dato, nunca recomendación de proveedor**; con un solo mes no hay variación. Con todos los documentos el reporte pasa a 5 páginas; sin compras ni números sigue en 4. → spec §4.3 · §8.2 · §8.3 regla 9
- **Con varias sucursales, el total arriba y el desglose en su área** (26-sep): *Tus números* de la pág. 1 es el total ponderado de las sucursales juntas (nunca promedio de porcentajes, nunca un total con una sucursal faltante); Costos y resultados lleva la tabla por sucursal con una columna *Juntas* que cuadra al peso con la pág. 1. Bajo el food cost va una línea por sucursal solo cuando una está dentro del rango y otra fuera, porque ahí el total esconde lo importante. Hoy solo se desglosa Costos. → spec §3.3 · §4.4 · §4.7

### Canal y ecosistema

- **La Canasta como apuesta de canal upstream #1.** Distribuidora con cobertura BC + BCS + Sonora, discurso comercial alineado con ICP, institucionalizada en CANACINTRA Ensenada. → `06-estructura-y-ecosistema.md` §4.4
- **CANIRAC TJ como touchpoint institucional accionable más concreto.** Liderazgo Rebeca Aguilar Santuario; Bootcamp GastronomIA con 40 marcas / 203 restaurantes participantes en enero 2026. → `06-estructura-y-ecosistema.md` §7.3
- **Modelo "consultor partner como extensión Zenet":** replica al revés el modelo SoftRestaurant + SYCA TJ. Consultor local entrena, implementa y monetiza su servicio sobre Zenet. Anna Palazuelos, Victor Murguía, Algira Garzón ya validaron cualitativamente. → `06-estructura-y-ecosistema.md` §14, `07-geografia-y-expansion.md` §16.3
- **Fase A del reclutamiento de design partners = fase de VALIDACIÓN (no solo outreach).** 6 hipótesis canónicas: H1-H3 propuesta de valor · H4 compromiso revelado · H5 fit de canal · H6 pozo de valor/must-have (el "QUE pagarían", no el cuánto). Disciplina: **Mom Test** · **revelado > declarado** · kill criteria de antemano · bajo N = cualitativo. Outreach **mix digital + presencial-tibio** (in-person primary MX). **Gate a Fase B = validación pasada + V1 demostrable + legal listo** (pre-condición medible, NO calendario). Precio exacto diferido a Mes 3. → `Product Strategy/_context/04-go-to-market/06-plan-de-activacion-y-validacion-fase-a.md`

### Competitivo

- **Espacio AI-native + BoH-first es defendible mientras Zenet sea primero y más profundo.** No competir frontalmente con POS+inventario (Tier 1 saturado: PoloTab, Parrot, Fudo). Zenet se posiciona como capa cognitiva sobre POS existente. → `02-definicion-y-alcance.md` §4.4
- **Doctrina de plazas grandes:** entrar tarde con caso ancla demostrado, no temprano sin diferenciación. CDMX como última plaza grande, no primera. → `07-geografia-y-expansion.md` §14

### Regulatorio

- **Zenet califica como encargado del tratamiento bajo LFPDPPP 2025** (vigor 21 mar 2025). Tiene obligaciones propias frente a autoridad y titulares — no se escuda en contrato con cliente. → `08-entorno-regulatorio.md` §10
- **Frame de cumplimiento:** Zenet es **facilitador, no certificador**. No es PAC, no es despacho contable, no es UV de Distintivo H, no es asesor legal. → `08-entorno-regulatorio.md` §8.4
- **Fiscalización digital SAT 2026 = palanca #1 de mensajería.** "Data limpia y reconciliada entre POS, inventario y CFDI es defensa frente a auditoría exprés." → `08-entorno-regulatorio.md` §2.8 y §9.4

### Customer research — findings load-bearing (subfolder 02 v0.1)

- **El TRUE incumbent de Zenet NO es Excel ni SoftRestaurant — es "no system at all":** cuaderno + cabeza + balance bancario al cierre como unified financial control system. Verbatim gold de Jaume Romagosa (cliente): *"Yo veo si a final de mes queda dinero en la cuenta, quiere decir que estoy haciendo dinero"*. Reframes positioning entirely: Zenet NO se vende a operadores que "necesitan software" — se vende a operadores que YA tienen un sistema mental y necesitan extenderlo a la sucursal donde no están. → `02-customer-research/07-voice-of-customer.md` V-001 + doc 06 §2.4.1
- **Financial Control Identity ("Yo SOY el sistema"):** el operador NO percibe ausencia de sistema — percibe que él ES el sistema. Cualquier mensaje que implique *"tu negocio no tiene sistema"* es perceived attack on identity. Mensaje correcto: *"Zenet extiende tu sistema a donde tú no estás."* → `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` §2.4.1 + doc 07 V-010
- **Data maintenance collapse es el dominant post-firma failure mode** — Bruce Nelson: *"The software isn't broken. The discipline is."* Frame foundational para CS playbook: discipline NO se institucionalizará automáticamente; requires intentional habit formation support (WhatsApp reminders, visual data freshness indicators, scheduled audit calls). → `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` §4.6
- **4-stage decay model con Mes 3-6 como hidden risk window:** Novelty Engagement (Mes 1-2) → Routine Degradation (Mes 2-4, el window crítico menos observado) → Silent Coasting (Mes 4-8) → Pre-Cancellation Drift (Mes 8-12). Restaurant BOH cliff es **Mes 6, NO Day 90 SaaS genérico**. CS cadence debe ser bi-weekly Meses 1-2 + Mes 3 full review + monthly thereafter. → `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` §4.0
- **Multi-threading 68% vs single-thread 23% (3x conversion lever):** owner + manager + chef + *contable* MUST estar engaged desde Day 1. Single-thread con dueño solo = structural underperformance, NOT optimization preference. → `02-customer-research/05-buying-process-y-criterios-de-decision.md` §10 + doc 06 §5.7
- **Three-session demo structure como sales motion canónica:** Sesión 1 Manager 60-90min (workflow demo) → Sesión 2 Chef 30-45min separada (recetario + augmentar criterio) → Sesión 3 Owner+Manager 20-30min (ROI + cierre). *Contable* parallel track desde Stage C. → `02-customer-research/05-buying-process-y-criterios-de-decision.md` §3
- **Sales cycle 8 stages declarado:** Lead → Discovery → Demo 1 (Manager) → Demo 2 (Chef) → Demo 3 (Owner) → *Contable* engagement (parallel) → Negociación + pilot agreement → Cierre + onboarding kickoff. 3-lane timing model: Fast 4-8 sem / Standard 8-16 sem / Slow 16-30+ sem. → `02-customer-research/05-buying-process-y-criterios-de-decision.md` §3 + §8.4
- **Pricing $1,500 MXN positioned as lower premium tier mexicano** (Bistrosoft Pro $1,599, PoloTab $1,490, Fudo Pro $1,050). Tiered structure Fase 1: Básico $1,200 / Pro $1,500 / Multi-Sitio $1,800 +IVA. Mexican negotiation ritual: 5-10% discount expected pero NO heavy discounting (Year 1 churn lever). → `02-customer-research/05-buying-process-y-criterios-de-decision.md` §5.2 + §5.4
- **Zenet Fase 1 manual POS upload (NOT API):** Modo 1 CSV/Excel/PDF batch + Modo 2 manual capture + Modo 3 photo + OCR. POS API integration es Fase 2+. Demo strategy operativa: pedir 1 día antes — *"Mándame foto de 5 facturas + lista de tus 10 recetas más vendidas"* — converts demo de generic show-and-tell a his-numbers-displayed. → `02-customer-research/04-customer-journey-detallado.md` §3.6.7
- **Industria restaurantera como adoption laggard estructural (10-15% globally, 10% Mexico):** 6 structural drivers (economic, operational, talent, cultural, vendor-market, Mexico-specific). 4 industry analog breakthroughs (Clip / Toast / AgTech / Construction). 7 imperativos GTM: zero-training UX, industry fluency, founder visibility, peer evidence, WhatsApp-first CS, multi-threading, in-person evaluation. → `02-customer-research/03-pains-y-workarounds.md` §5.10
- **Mexican-specific retention levers son structurally diferentes:** in-person visits > automated email; founder/senior personal attention > price discount; WhatsApp Business > email; peer reference (operador conocido TJ/BC) > feature demo; CFDI/SAT compliance framing > cost-efficiency. Generic US SaaS playbook will underperform en Mexican context. → `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` §4.9
- **LAER framework adaptado a Mexican high-power-distance + non-confrontational + collectivist context.** 9 disarming techniques codificadas + 7 anti-patterns documented (pressure tactics, argument-winning, premature ROI math, vendor self-defense — cf. MarketMan G2 case study). NO peer-reviewed head-to-head data on objection technique effectiveness; benchmark más citable: sistemático vs ad-hoc 10-20% conversion lift (Re:Work). → `02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` §5
- **Verbatim library — 30 entries v0.1 con metadata estructurada** (V-001 → V-030, 10 gold 🌟 / 13 load-bearing ⭐ / 7 illustrative •). Anti-falsificación rules explícitas (NO inventar, NO compuestos, traducción ES marked NOT replacement). Indices por persona / theme / stage / marketing use-case. Activo declarado: 80%+ de authentic operator language vive en closed channels — design partner interviews TJ/CDMX producirán literatura primaria. → `02-customer-research/07-voice-of-customer.md`
- **5-stage research maturity model declarado para sección 02:** discovery-pre-PMF → design-partner-validation → early-customer-evidence → PMF-and-segmentation → scale-research. Etapa actual: `discovery-pre-PMF`. Trigger de salida hacia etapa 2: 5+ design partners activos + Mes 2 retention signal positivo. → `02-customer-research/00-etapas-y-marco-de-investigacion.md`

### Competitive analysis — findings load-bearing (subfolder 03 v0.1)

- **White space declarado:** AI-native ∩ BoH-first ∩ MX/LATAM active = ∅. Ningún vendor de los 45 mapped combina las 3 dimensiones hoy. → `03-competitive-analysis/01-mapa-competitivo-y-categorias.md`
- **Moat #1 umbrella = Multi-agent AI specialist agency-as-SaaS.** NOT typical SaaS · NOT pure consulting agency · ES "agencia de especialistas AI entregada via SaaS". Cada AI agent = specialist con domain expertise + operator-language fluency. Together forman agency at SaaS pricing power. Esta es la categoría que Zenet crea (NOT competing en POS+AI feature SaaS lane). → `03-competitive-analysis/07-diferenciacion-zenet-y-defensibility.md` §4.1
- **Pricing arbitrage agency-vs-human-team:** $1,500 MXN/mes vs $105K-185K MXN/mes equivalent human specialist team (procurement + costing + forecasting + operations + analytics + compliance + supplier + recipes) = **70-100x discount**. Frame for investor pitch + sales messaging. → doc 07 §4.1.3
- **95% adoption/coexistence vs 5% switching framing (doc 06 reframing fundamental v0.1):** Zenet positioning core = pure BoH AI layer · hardware-agnostic · POS-agnostic · *"trabajamos sobre tu POS, no lo reemplazamos"*. Sales motion debe partir de **additive framing** (NOT replacement). Discovery question primary: *"¿qué sistema usas hoy?"* → identifies scenario (A pure adoption / B POS coexistence / C true switching rare / D *contable* coexistence) → customizes approach. → `03-competitive-analysis/06-switching-dynamics-y-incumbente.md`
- **Asymmetric competitive barriers twin-lens:** Foreign vendor MX entry friction 24-36 meses per country (7-layer language + cultural decoder + GTM rebuild + regulatory + integration + distributor + peer references) + Mexican legacy AI rebuild 3-5 años (capital + talent + architecture constraints). Zenet head start at intersection ÚNICA = **18-36 meses minimum cumulative**. → doc 07 §4.13
- **7-layer language moat (deeper than translation):** (1) Product UI Spanish-MX · (2) Marketing/sales Spanish-MX · (3) Customer support Spanish-MX · (4) Spoken dialect/code (*"hablamos pronto"* · *"mano derecha"*) · (5) Cultural codes (*confianza* · *apechugar* · *cuaderno mental*) · (6) Operator vernacular fluency (VoC library compound asset) · (7) Voice principios operativos + brand authority. Foreign vendors fail layers 4-7 incluso con Spanish toggle. → doc 07 §4.2.2
- **WhatsApp Business uso #3 operational interface como Zenet differentiator unique.** Uso #1 (CS) + uso #2 (sales) son commodities. **Uso #3 (operator interacts con AI agency via WhatsApp — upload facturas · query agents · receive alerts) es novel application MX-native.** Uso #4 (FoH customer-facing chatbot · Fudo) = different lane. → doc 07 §5.4 + `04-feature-y-pricing-comparative.md`
- **Pure BoH AI layer architecture (coexistence-positioned):** hardware-agnostic + POS-agnostic + lives ON top of existing POS. Enables 95% coexistence scenarios. Diferenciador estructural vs POS-first competitors (Toast · PoloTab · Parrot · SoftRestaurant · Sistemas Sierra) y vs hardware-locked (PoloTab terminal · Parrot Pay · Wansoft/Clip ecosystem). → doc 07 §4.3
- **Brand language update aplicado 2026-05-18:** plural agency framing *"el producto ES la agencia de agentes especialistas"* propagado a CLAUDE.md §4 + §7 + §8 + `Branding/_context/01-brand-strategy/posicionamiento.md` §2 (v1.0 → v1.1). El producto ES la agencia de agentes especialistas — cada agente AI es un especialista (procurement, costing, forecasting, supplier relations, recipes, operations, analytics, compliance) entregado al precio de SaaS. → doc 07 §Apéndice (heredado, ahora resuelto)

### Correcciones documentales relevantes

- **K'u'uk (Pedro Evia) cerró sus puertas** — no es referente activo Mérida. El referente activo de la nueva cocina yucateca es Néctar/Huniik (Roberto Solís). → `07-geografia-y-expansion.md` §13.2
- **Mochomos confirmado de origen sonorense** (no cadena CDMX como asumió originalmente doc 02). Modelo "grupo regional escalando nacional" como referencia narrativa. → `07-geografia-y-expansion.md` §10.1

---

## 5. Project Structure

```
claude_code/                                # Root of this workspace
├── CLAUDE.md                               # This file
├── README.md
├── .claude/commands/                       # /update-claude — audita este archivo contra el filesystem
│
├── _context/                               # Shared cross-department context (root-level, currently empty)
│
# ═══════════════════════════════════════════════════════════════════
# FOUNDATION LAYER — brand foundation + market research
# ═══════════════════════════════════════════════════════════════════
│
├── Branding/                               # Brand foundation
│   ├── _context/
│   │   ├── 01-brand-strategy/              ✓ v1.0
│   │   │   ├── mision-vision-valores.md
│   │   │   ├── posicionamiento.md
│   │   │   ├── promesa-de-marca.md
│   │   │   └── personalidad-y-arquetipo.md
│   │   ├── 02-brand-story/                 ✓ v1.0
│   │   │   ├── origin-story.md
│   │   │   └── narrativa.md
│   │   ├── 03-visual-identity/             ✓ v1.0 (color+tipo) — 6 docs
│   │   ├── 04-voice-and-tone/              ✓ v1.0
│   │   │   ├── voz-y-tono.md
│   │   │   ├── vocabulario.md
│   │   │   └── reglas-de-redaccion.md
│   │   ├── 05-design-system/               pending
│   │   ├── 06-application-examples/        pending
│   │   ├── 07-guidelines/                  pending
│   │   └── assets/                         logos/ (imagotipo teal + carbón SVG + PNGs del brandbook)
│   ├── _sop/                               empty
│   ├── _templates/                         empty
│   └── skills/                             empty
│
├── Market Research and Analysis/
│   ├── _context/
│   │   ├── 01-industry-and-market/         ✓ v1.0 — 8 docs
│   │   │   ├── 01-panorama-de-la-industria.md
│   │   │   ├── 02-definicion-y-alcance.md
│   │   │   ├── 03-tamano-de-mercado.md
│   │   │   ├── 04-segmentacion-de-mercado.md
│   │   │   ├── 05-perfil-de-cliente-ideal.md
│   │   │   ├── 06-estructura-y-ecosistema.md
│   │   │   ├── 07-geografia-y-expansion.md
│   │   │   └── 08-entorno-regulatorio.md
│   │   ├── 02-customer-research/           ✓ v0.1 — 8 docs
│   │   │   ├── 00-etapas-y-marco-de-investigacion.md
│   │   │   ├── 01-metodologia-y-fuentes.md
│   │   │   ├── 02-jobs-to-be-done.md
│   │   │   ├── 03-pains-y-workarounds.md
│   │   │   ├── 04-customer-journey-detallado.md
│   │   │   ├── 05-buying-process-y-criterios-de-decision.md
│   │   │   ├── 06-objeciones-y-fricciones-de-adopcion.md
│   │   │   ├── 07-voice-of-customer.md
│   │   │   └── _archive/
│   │   ├── 03-competitive-analysis/        ✓ v0.1 — 8 docs
│   │   │   ├── 00-marco-y-disciplina-competitive.md
│   │   │   ├── 01-mapa-competitivo-y-categorias.md
│   │   │   ├── 02-competidores-directos-deep-dive.md
│   │   │   ├── 03-competidores-indirectos-y-adyacentes.md
│   │   │   ├── 04-feature-y-pricing-comparative.md
│   │   │   ├── 05-gtm-y-positioning-comparado.md
│   │   │   ├── 06-switching-dynamics-y-incumbente.md
│   │   │   ├── 07-diferenciacion-zenet-y-defensibility.md
│   │   │   └── _archive/
│   │   ├── 04-category-and-trends/         empty (folder exists)
│   │   └── 05-market-insights/             🚧 active v0.1 — 2 docs
│   │       ├── 00-por-que-ahora.md             (v0.1 tesis temporal)
│   │       └── 01-vision-plataforma-zenet.md   (v0.1 platform play draft)
│   ├── _sop/                               empty
│   ├── _templates/                         empty
│   └── skills/                             empty
│
#
# ═══════════════════════════════════════════════════════════════════
# STRATEGY LAYER — product strategy + GTM + capital planning
# ═══════════════════════════════════════════════════════════════════
│
├── Product Strategy/                       # 🚧 Scaffolded 2026-05-22 — pending v0.1 content
│   ├── _context/
│   │   ├── 00-marco-y-metodologia/         pending v1.0 — methodology choices (VPD + JTBD + Kano)
│   │   │   └── _archive/
│   │   ├── 01-propuesta-de-valor/          pending v0.1 — 4 docs (customer profile · value map · fit analysis · vp statement)
│   │   │   └── _archive/
│   │   ├── 02-features-y-scope/            pending v0.1 — 3 docs (MVP scope · Phase 2 roadmap · feature prioritization)
│   │   │   └── _archive/
│   │   ├── 03-oferta-y-pricing/            ✓ v0.1 — 7 docs (00-05 cerrados + 06 argumentación de valor y precio · draft) + _export/
│   │   │   └── _archive/
│   │   ├── 04-go-to-market/                ✓ v0.1 — 13 docs (00-06 + 07 comunidad · 08 learnings · 09 bitácora · 10 scorecard · 11 ICP de hipótesis · 12 proceso de ventas) + _tracking/ + _export/ (edición de campo)
│   │   │   └── _archive/
│   │   ├── 05-capital-y-finanzas/          🚧 ACTIVE v0.1 — 3 docs core (00 funding roadmap · 01 operational readiness · 02 financial model scaffold) + README + _tracking/zenet-costos-fase-0.xlsx
│   │   │   └── _archive/
│   │   └── 06-experience-y-roadmap/        ✓ 1 spec v1.4.1 (diagnóstico v2 · con Compras · handoff a producción) + _mock/diagnostico-v2/ + 1 nota (CS-as-agents vision)
│   │       └── _archive/
│   ├── _sop/                               empty
│   ├── _templates/                         10 (guión · mensajes · plantilla-runsheet · script de venta v0.2 · flyer SF v0.3 · kit de bienvenida v0.3 · tríptico v0.1 · tarjeta · flyer de primer toque + una cara) + _assets/ + _archive/ (versiones anteriores con fecha) + _export/ (PDFs, gitignored)
│   └── skills/                             empty
│
# ═══════════════════════════════════════════════════════════════════
# EXECUTION LAYER — marketing channels
# ═══════════════════════════════════════════════════════════════════
│
├── Analytics and Reporting/                # pending — mismo patrón: _context/ · _sop/ · _templates/ · skills/
├── Email and CRM/                          # pending — mismo patrón
│
├── SEO and Content/                        # ✓ ACTIVO
│   ├── _context/
│   │   ├── 01-landing-page/                ✓ v4.15 EN VIVO en zenet.pro — 4 docs (00 estrategia v0.4.1 · 01 copy v0.21 · 02 prototipo v4.15 · 03 hablemos v0.2)
│   │   │   └── _archive/
│   │   ├── 02-como-empezar/                ✓ v0.1 EN VIVO — 1 doc (la página Cómo empezar, que sustituye a /demo) + _archive/ (el doc de /demo v0.2)
│   │   └── 03-video-demo/                  ✓ 3 guiones (video demo v1.0 · pitch v1.0 · «Zenet en acción» v0.3, en la landing) + build/ (render) + _export/ (MP4)
│   ├── _sop/ · _templates/ · skills/       empty
│
└── Social Media Content Creation/          # ✓ v0.1 — _context/ 6 docs · _templates/ 4 · _sop/ 2 · skills/ empty
```

### The department pattern

Every department — across Foundation, Strategy, and Execution layers — follows the same internal structure:

| Subfolder | Purpose | What goes inside |
|---|---|---|
| `_context/` | Reference material the department needs | Markdown documents organized by topic, often in numbered subsections (`01-`, `02-`, ...) |
| `_sop/` | Standard operating procedures | Step-by-step guides for recurring department tasks |
| `_templates/` | Reusable output templates | Briefs, decks, copy frameworks, post structures |
| `skills/` | Claude Code slash commands | Markdown files defining `/command-name` workflows |

The `_` prefix marks these as supporting/meta folders. They sort to the top alphabetically and are clearly differentiated from primary content (when primary content exists).

### Three-layer architecture

The workspace organizes work into three layers, each serving a distinct purpose:

| Layer | Departments | Lens |
|---|---|---|
| **Foundation** | Branding · Market Research and Analysis | Strategic ground truth — *who we are* + *what the market is* |
| **Strategy** | Product Strategy (includes GTM + capital planning) | Decisions about *what we build · how we sell · how we fund* |
| **Execution** | Analytics · Email/CRM · SEO/Content · Social Media | Channel-specific operational work — *how marketing reaches customers* |

Pre-PMF, layers blur — Alan operates across all three simultaneously. At Series A+ when dedicated heads exist, layers may correspond to org boundaries.

---

## 6. Conventions

### File naming

- **kebab-case** for filenames: `mision-vision-valores.md`, `posicionamiento.md`.
- **Spanish** for content filenames (since content is in Spanish).
- **Numbered prefixes** when sequence matters (`01-brand-strategy`, `02-brand-story`).

### Frontmatter

Every primary document begins with this YAML frontmatter:

```yaml
---
name: [Document Title in Spanish]
description: [One-line description — used to decide relevance]
type: [brand-strategy | brand-story | voice-and-tone | market-research | etc.]
last_updated: YYYY-MM-DD
status: active | draft | deprecated
version: X.Y
owner: [Name of document owner]
---
```

### Language

| Element | Language |
|---|---|
| Document content (body) | Spanish |
| Frontmatter field names | English (`name`, `description`, etc.) |
| Frontmatter field values | Mixed — names/descriptions in Spanish, type/status in English |
| Folder names | English |
| File names | Spanish (kebab-case) |
| Code, conventions, technical metadata | English |
| CLAUDE.md (this file) | English with Spanish quotes when citing canonical brand text |

### Document types (current `type` field values)

- `brand-strategy` — strategic foundation docs (mission, positioning, etc.)
- `brand-story` — biographical and mythological narrative docs
- `voice-and-tone` — voice principles, vocabulary, writing rules
- `market-research` — industry, market, segmentation, ICP, ecosystem, geography, regulatory docs
- `customer-research` — JTBD, pains, journey, buying process, objections, voice-of-customer docs (subfolder 02 de Market Research)
- `competitive-analysis` — competitive mapping, vendor deep dives, feature/pricing comparison, GTM/positioning comparison, adoption/coexistence dynamics, defensibility synthesis (subfolder 03 de Market Research)
- `product-strategy` — VP design (Strategyzer/VPD), features/scope, offer/pricing, GTM operational, capital/fundraising roadmap docs (Product Strategy departamento)
- `social-media` — marco/estrategia de contenido, manual de marca personal, voz y estilo (corpus), perfil LinkedIn, pillars/sistema editorial, sistema visual + generación AI, templates y SOPs de contenido (Social Media Content Creation departamento)
- `visual-identity` — marco de identidad visual, logo/marca, color (tokens), tipografía, iconografía/imagen, aplicación por superficie (Branding · sección 03-visual-identity)
- `seo-content` — landing page (estrategia/estructura · copy por sección · prototipo/diseño), SEO y content docs (SEO and Content departamento)

New types will be added as new departments come online (`content-template`, `campaign-brief`, etc.).

### Cuándo crear subfolder nuevo vs nuevo doc vs version bump

Three patterns that govern how content evolves over time:

- **Subfolder nuevo** cuando: dominio genuinamente nuevo · 3+ docs eventuales · ownership dedicada · SOPs/templates propios eventualmente
- **Doc nuevo dentro de subfolder existente** cuando: extensión natural de un dominio · adición complementaria al playbook existente
- **Version bump in-place + `_archive/`** cuando: mismo doc evoluciona con madurez (hypothesis → evidence-based · Fase 1 → Fase 2 → Fase 3). Old version moves to `_archive/` con date prefix; new version reemplaza in place
- **Nunca crear**: folders chronological (`*-fase-2/` · `*-2027/`) · filename versioning (`logo-v2.md`) · duplicación cross-departmental — usa referencias en lugar de duplicar

### Extended frontmatter for customer-research docs

Docs en `02-customer-research/` add un campo extra al frontmatter — `research_stage` — para declarar honestamente la madurez de la evidencia:

```yaml
research_stage: discovery-pre-PMF | design-partner-validation | early-customer-evidence | PMF-and-segmentation | scale-research
```

Default actual para toda la sección: `discovery-pre-PMF`. Transición disciplinada por pre-condición medible (cf. doc 00 §3 + §5).

### Versioning

The marketing project is a git repository. Three layers of version control:

1. **Git** — full history, diffs, rollback (the foundation).
2. **Frontmatter metadata** — `last_updated`, `version`, `status` so each file is self-describing without reading git history.
3. **`_archive/` folders** — for *major* version changes (rebrands, repositioning, visual identity overhauls). Old version moves to `_archive/` with date prefix (`2026-10-15_color-palette.md`); new version replaces in place; section's `_changelog.md` notes why.

Small edits live in git history. Major shifts get archived. No filename versioning (`logo-v2.md`).

### Markdown style

- Sentence case in headings (matching `Branding/_context/04-voice-and-tone/reglas-de-redaccion.md`).
- Tables for structured data and comparisons.
- Block quotes for principles, central statements, or canonical text.
- Numbered sub-sections within long documents (1, 1.1, 1.2, 2, 2.1...).

---

## 7. Working Principles

Meta-rules that apply across all work in this workspace. AI agents and human contributors should treat these as defaults — deviate only with explicit reason.

### On honesty and rigor

- **Mark `[SIN FUENTE PUBLICADA]` rather than invent.** When data isn't available in public sources, declare the gap honestly with a suggestion of how to close it. Never fabricate cifras, dates, or names.
- **Distinguish between estimation, hypothesis, and fact.** Use source labels: `[OFICIAL]`, `[Dato MX casual independiente]`, `[Dato MX sector restaurantero]`, `[Dato local plaza X]`, `[Estimación cualitativa]`, `[SIN FUENTE PUBLICADA]`.
- **Cite source and year inline** — `(Fuente, año)` — for any cifra, date, or named claim. Build the full source list at the end of each doc.

### On scope and depth

- **Don't inflate docs for completeness.** Secondary topics get secondary treatment. A 200-line section on a marginal plaza is not better than a 30-line section on the same plaza.
- **Prefer pointers over duplication.** If information lives in another doc of the workspace, reference it; don't restate it. The exception is canonical summaries (like CLAUDE.md section 8 — Brand quick reference).
- **Hipótesis abiertas y triggers de actualización** are first-class sections in long docs. Declare what you didn't resolve and what would dispatch revisiting it.

### On collaboration

- **Step-by-step approval with Alan.** Never advance to next document or major section without explicit user confirmation. Carryover from production repo: Alan prefers step-by-step approval over autonomous progression.
- **Never auto-commit.** Alan decides when to commit. AI agents propose; Alan disposes.
- **Spanish-language pre-publish check** before any final document is saved: voice principles · vocabulary · mechanics · narrative tests (the four-layer checklist in `reglas-de-redaccion.md` section 8).

### On voice and content

- **Read voice/tone docs before writing user-facing copy.** The voice is operative, not decorative — applying it consistently is the difference between Zenet content and generic SaaS content.
- **Vocabulario.md governs word choice.** Words to use, words to avoid, glossary. Trumps personal preference.
- **El producto ES la agencia de agentes especialistas.** Zenet detecta, sugiere, acompaña — como equipo cognitivo coordinado. No nombramos "los agentes IA" como entidades separadas; son la inteligencia interna del sistema.

### On geographic and market scope

- **Disciplina de avance por pre-condición medible, no calendario.** Don't activate next phase by date — activate by demonstrable PMF, retention, or other concrete trigger (see section 4 decisions log).

---

## 8. The Zenet Brand (quick reference)

Tight summary so any contributor or agent gets oriented in 60 seconds. **Full strategic foundation lives in `Branding/_context/01-brand-strategy/` and `02-brand-story/`. This is a pointer, not a replacement.**

### Categoría

> **Sistema operativo cognitivo para back-of-house de restaurantes.**

Not a POS. Not an inventory app. Not an ERP. Not a chatbot.

### Audiencia primaria

Dueños operadores y gerentes operativos de restaurantes independientes con 1-5 sucursales, en crecimiento, en México y LATAM. Casual independiente como cuisine focus.

### Visión

> *"Que cualquier restaurante en crecimiento opere con la claridad, el orden y la inteligencia que antes solo tenían las grandes cadenas — sin la complejidad ni el costo."*

### Misión

> *"Construir el sistema operativo que convierte el caos diario del back-of-house en operaciones claras, estandarizadas e inteligentes — acompañando al operador en cada paso, amplificando su criterio sin reemplazarlo."*

### Valores (4)

1. **Aumentar, no reemplazar**
2. **Sistema, no herramienta**
3. **Acompañar, no abandonar**
4. **Simplicidad radical**

### Diferenciadores (5)

1. Sistema, no herramienta
2. Interpretación, no solo medición
3. Acompañamiento, no software pasivo
4. Estandarización como punto de entrada
5. Modular, no monolítico

### Promesa central

> *"Convierte el caos diario de tu operación en claridad, orden y acompañamiento. Lo que antes tomaba días, ahora toma horas."*

Cuatro promesas específicas: **tiempo recuperado · dinero ahorrado · tranquilidad operativa · escalamiento ordenado.**

### Arquetipo y rol

- **Arquetipo interno (Jung):** Sabio (primario) + Cuidador (secundario).
- **Rol externo (cliente):** *Tu mano derecha operativa* — anclado en la analogía del **sous chef**: conoce la cocina tan bien como el chef ejecutivo, ejecuta sin pedir crédito, hace ver bien al operador, nunca aspira a ser el chef.

### Antagonista narrativo

- **Causa estructural:** el sistema atrapado en una sola cabeza: funciona, pero no escala *(reframe canónico 2026-06-03 — el operador SÍ tiene sistema: "yo SOY el sistema"; nunca decir "no tienes sistema")*.
- **Efecto observable:** el caos operativo.
- **Capa cultural:** la creencia silenciosa de que el caos es el precio inevitable de tener un restaurante.

### Voz — 9 principios invariables

| Dimensión | Principios |
|---|---|
| Palabras | Lenguaje del operador · Sin vocabulario tech · Sin hype |
| Estructura | Voz activa · Una idea por oración · Concreto sobre abstracto |
| Postura | El por qué (no solo el qué) · Honestidad sobre marketing · Si no se entiende, fallamos |

### Tono base (espectros de personalidad)

Profesional · Serio con calidez ocasional · Calmado · Honesto/cauteloso · Directo · Por encima de la pelea · Humor ocasional y seco.

### El nombre Zenet

> **Zen** (orden) **+ net** (red) — orden en una red.

Siempre escrito **Zenet** (Z mayúscula, resto minúsculas). El producto ES la agencia de agentes especialistas. No se nombran "los agentes IA" como entidades separadas — son la inteligencia interna del sistema. Zenet detecta. Zenet sugiere. Zenet acompaña — como equipo cognitivo coordinado, sous chef especializado en cada dominio del back-of-house.

### Idioma y mercado

- **Idioma base:** español neutro latinoamericano con anclaje mexicano.
- **Mercado inicial:** Tijuana → Baja California → Noroeste de México → LATAM.
- **Trato por defecto:** "tú" en producto y marketing. "Usted" reservado para legal y prensa.

For the full sources behind this summary, see Reference Table (section 13).

---

## 9. Data Connections

### Zenet production repository

**Path:** `/Users/alanbahena/Library/Mobile Documents/com~apple~CloudDocs/Zenet/02_Producto-y-Tech/Production-software/Zenet/`

The production repo has its own `CLAUDE.md` with full technical and business context: tech stack (Next.js + FastAPI + Supabase + Anthropic Claude), data model (17 tables), product architecture (8 AI agents, 3-phase user experience), business strategy, and the Zenet business context document (`docs/project-strategy/business-context/zenet-business-context-production.md`).

**When marketing work needs technical or product accuracy** (feature names, pricing, capability claims), the production repo is the source of truth — not this workspace.

### Notion (TBD)

Marketing operations live partly in Notion: campaign tracking, content calendar, customer research, market intelligence. Specific URL and access details to be added when Alan documents them.

When relevant Notion content needs to inform marketing tasks here, the practice is to export or summarize it into the appropriate department's `_context/` folder so Claude can reference it without fetching Notion each time.

### LinkedIn

Alan's LinkedIn profile is currently the active marketing channel for Zenet. Founder posts and brand-voice posts (when established) will draw from `Branding/_context/04-voice-and-tone/voz-y-tono.md` section 2.2 for tone modulation guidance.

### Anthropic API

This project uses Claude (Anthropic) for any AI-assisted marketing work. Default model: Claude Sonnet 4.6 (`claude-sonnet-4-6`). Complex strategic reasoning: Claude Opus 4.6 (`claude-opus-4-6`).

---

## 10. Working Agreements

### When to update this CLAUDE.md

Update when:

- A section reaches `✓ Complete` status (move from pending to complete).
- A new department starts (mark as 🚧 In progress).
- A new convention is established that affects how future docs are written.
- A new document type is introduced (add to the `type` field values list).
- A new strategic decision is made that should appear in the decisions log (section 4).
- A new data connection is established (Notion link, etc.).
- A new working principle or working agreement is adopted.

Don't update CLAUDE.md for routine document edits — frontmatter metadata + git history handle those.

### Commits

- **Alan decides when to commit.** Never auto-commit.
- Commit messages: imperative mood, concise. *"Add brand strategy section"*, *"Update positioning with field validation insights"* — not *"Updated some files"*.
- Don't commit `.env` files, credentials, or sensitive client data.
- Don't skip pre-commit hooks (if any get added).

### Adding a new department

1. Create the four standard subfolders inside it: `_context/`, `_sop/`, `_templates/`, `skills/`.
2. If the department needs sub-sections in `_context/`, use numbered prefixes (`01-`, `02-`, ...).
3. Each `_context/` subsection gets an `_archive/` subfolder for major version changes.
4. Update CLAUDE.md status table (department → 🚧 In progress).

### Adding a new document

1. Use kebab-case in Spanish for the filename.
2. Apply standard frontmatter at top (name, description, type, last_updated, status, version, owner).
3. Use the `type` value from the established list (or add a new one and document it here).
4. Write content in Spanish; metadata field names in English; folder names in English.
5. Apply voice/tone rules from `Branding/_context/04-voice-and-tone/`.
6. Sentence case in headings.

### Confirmation behavior

- Always wait for explicit user confirmation before advancing to the next document or section.
- Never mark tasks complete without user confirmation.
- Carryover from the production repo's behavior — Alan prefers step-by-step approval over autonomous progression.

### Spanish-language pre-publish check

Before any final document is saved, it should pass the four-layer checklist in `Branding/_context/04-voice-and-tone/reglas-de-redaccion.md` section 8: voice principles · vocabulary · mechanics · narrative tests.

---

## 11. Available Skills (slash commands)

This section tracks Claude Code slash commands implemented in `<department>/skills/` folders across the workspace.

**Current state (2026-09-05):** **2 skills implementados** — ambos viven en `.claude/commands/` (los `skills/` de departamento son placeholders; Claude Code solo lee `.claude/commands/`). Contrato común: **proponen y esperan OK explícito** · no corren git ni commitean.

- **`/update-claude`** — audita el filesystem contra este CLAUDE.md, detecta desfases (status · versión · docs nuevos · carpetas · skills) y propone cambios sección por sección. Source: `.claude/commands/update-claude.md`.
- **`/scorecard-fase-a-semanal`** (NEW 2026-09-05) — el ritual del domingo, **después de escribir la retro** en `09-bitacora`. Lee la retro más reciente + las entradas de `08-learnings` de esa semana + el estado de `10-scorecard-fase-a` · extrae sesiones (y propone su clasificación), cambios H1-H6 (traduce mapas V/T al canon H y lo marca), cambios del gate · **pregunta solo lo que falta** (máx. 4: mensajes enviados→respondidos · ¿suma al N? · compromiso cumplido / intent · legal) · propone la fila nueva de §2 + el diff de §1 + la línea `📊` para la bitácora + bumps de frontmatter · aplica solo con OK. **Desde el 8-sep** aplica la regla de conteo de `11-icp-hipotesis-fase-a` §2.3 al preguntar *¿suma al N?*, lee H6 en dos partes (pozo · precio) y pregunta si se dijo el precio. **Desde el 16-sep (scorecard v0.5) propone DOS filas:** la de hipótesis (§2.1) y la del embudo de ventas (§2.2 · los nueve conteos como deltas de la semana + la Σ recalculada); pregunta los nueve en un solo bloque. **Nunca inventa un número:** lo que falta se pregunta; lo que sigue faltando queda `s/r`. Inputs: `$ARGUMENTS` opcional (rango de semana o pista). Source: `.claude/commands/scorecard-fase-a-semanal.md`.

**Planned skill domains** (in approximate order of likely activation):

- `/research-*` skills for Market Research and Analysis (e.g., research a new plaza, build competitive snapshot, update market sizing).
- `/report-*` skills for Analytics and Reporting (KPI digest, monthly performance summary).
- `/campaign-*` skills for Email and CRM and SEO/Content (campaign brief, content calendar, email sequence).
- `/copy-*` skills for content creation aligned with voice/tone (post draft, founder LinkedIn post, landing copy).
- `/strategy-*` skills for Product Strategy (offer design, value proposition canvas, positioning audit).

**When a skill is added, document it here** with: skill name, department, what it does, expected inputs, expected outputs, source path.

---

## 12. How to use this project

### If you're an AI agent (Claude Code) coming in fresh

1. **Read this CLAUDE.md fully** — it gives you orientation in ~5 minutes. Sections 1, 2, 3, 4 give you state and decisions; section 8 gives you brand foundation; section 13 gives you the path to any specific topic.
2. **For any task touching brand strategy, voice, or content style:** consult the relevant doc in `Branding/_context/` before drafting. Brand quick reference in section 8 is summary, not replacement.
3. **For any vocabulary question:** `Branding/_context/04-voice-and-tone/vocabulario.md` first, then `voz-y-tono.md` for principles.
4. **For market research questions** (sizing, ICP, geography, regulatory, ecosystem): start in `Market Research and Analysis/_context/01-industry-and-market/` — all 8 docs at v1.0.
5. **For customer research questions** (JTBD, pains/workarounds, customer journey, buying process, objections, verbatim language): start in `Market Research and Analysis/_context/02-customer-research/` — all 8 docs at v0.1. For copy/landing/social/sales enablement specifically, the **verbatim library is doc 07** (30 entries con metadata). Recordar: etapa actual `discovery-pre-PMF` — hallazgos directionally well-supported pero NOT validated con design partners todavía.
6. **For competitive intelligence questions** (vendor landscape, moat analysis, GTM comparison, switching/coexistence dynamics, defensibility): start in `Market Research and Analysis/_context/03-competitive-analysis/` — all 8 docs at v0.1. **Doc 07 defensibility synthesis es el doc de referencia** para investor pitch + strategic decisions (14 moats + stack ranking + anti-moats + investor Q&A + what NOT to compete on). **Doc 06 es operational sales playbook** (4 scenarios A/B/C/D + 13 triggers + 11 per-vendor scripts + Mexican cultural dynamics). Recordar: 95% scenarios MX son adoption/coexistence (NOT switching).
7. **For format questions:** `reglas-de-redaccion.md`.
8. **Never guess or improvise.** Point to a source of truth or declare `[SIN FUENTE PUBLICADA]` and ask. Working principles in section 7 govern.
9. **Apply the confirmation behavior:** never advance to next section or document without explicit user OK.

### If you're a freelancer or new contributor

1. Start with this CLAUDE.md for orientation.
2. Read the four brand strategy docs in order: misión-visión-valores → posicionamiento → promesa-de-marca → personalidad-y-arquetipo.
3. Read the brand story (origin-story → narrativa).
4. Skim the three voice/tone docs.
5. If your work touches market context (ICP, scope, geography), skim `02-definicion-y-alcance.md` and `05-perfil-de-cliente-ideal.md`.
6. Ask Alan about anything that's unclear before producing work.

### If you're Alan

This CLAUDE.md is the orientation doc you maintain. Update it when section 3 status changes, when a new strategic decision belongs in section 4, when a working principle or agreement evolves. The decisions log in section 4 is what protects the project from drift across conversations.

---

## 13. Reference table — where to find common things

| What you need | Status | Where to find it |
|---|---|---|
| Mission, vision, values | ✓ active | `Branding/_context/01-brand-strategy/mision-vision-valores.md` |
| Positioning + competitive map | ✓ active | `Branding/_context/01-brand-strategy/posicionamiento.md` |
| Brand promise | ✓ active | `Branding/_context/01-brand-strategy/promesa-de-marca.md` |
| Brand personality and archetype | ✓ active | `Branding/_context/01-brand-strategy/personalidad-y-arquetipo.md` |
| Founder origin story | ✓ active | `Branding/_context/02-brand-story/origin-story.md` |
| Strategic brand narrative | ✓ active | `Branding/_context/02-brand-story/narrativa.md` |
| Voice principles + tone modulation | ✓ active | `Branding/_context/04-voice-and-tone/voz-y-tono.md` |
| Words to use / avoid + glossary | ✓ active | `Branding/_context/04-voice-and-tone/vocabulario.md` |
| Grammar + format rules | ✓ active | `Branding/_context/04-voice-and-tone/reglas-de-redaccion.md` |
| Restaurant industry panorama / mapa del sector restaurantero MX | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/01-panorama-de-la-industria.md` |
| Mercado declarado de Zenet / scope (qué entra, qué no entra, FAQ) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/02-definicion-y-alcance.md` |
| Tamaño de mercado (TAM/SAM/SOM con sensibilidad y benchmarks) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/03-tamano-de-mercado.md` |
| Segmentación de mercado (5 sub-segmentos, beachhead, fases de adquisición pre-PMF) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/04-segmentacion-de-mercado.md` |
| Perfil de cliente ideal (ICP del beachhead, día típico, customer journey, anti-ICP, scoring) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/05-perfil-de-cliente-ideal.md` |
| Estructura y ecosistema (cadena de valor BoH, roles internos, capas externas, buying committee, hipótesis de canal) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/06-estructura-y-ecosistema.md` |
| Geografía y expansión (5 fases, criterios de priorización, anatomía TJ, 3 modelos de expansión, pricing uniforme MX) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/07-geografia-y-expansion.md` |
| Entorno regulatorio (SAT, IMSS/laboral, sanitario/NOM-251, municipal BC, distintivos, calendario, riesgo LFPDPPP 2025 e IA) | ✓ active | `Market Research and Analysis/_context/01-industry-and-market/08-entorno-regulatorio.md` |
| Etapas y marco de investigación de cliente (5-stage research maturity model, etapa actual `discovery-pre-PMF`, tags taxonomy) | ✓ active v1.0 | `Market Research and Analysis/_context/02-customer-research/00-etapas-y-marco-de-investigacion.md` |
| Metodología y fuentes de research (inventario de evidencia, gaps explícitos, plan discovery, criterios de saturación) | ✓ active v0.1 | `Market Research and Analysis/_context/02-customer-research/01-metodologia-y-fuentes.md` |
| Jobs-to-be-done del operador (master job + 7 funcionales + 5 emocionales + 3 sociales + secundarias chef/admin + anti-jobs) | ✓ active v0.1 | `Market Research and Analysis/_context/02-customer-research/02-jobs-to-be-done.md` |
| Dolores y workarounds del operador (5 categorías, mapeo dolor→workaround, costo, foundational research industry tech adoption lag §5.10) | ✓ active v0.4 | `Market Research and Analysis/_context/02-customer-research/03-pains-y-workarounds.md` |
| Customer journey detallado (10 fases pre-awareness → advocacy, multi-stakeholder journeys, churn risk windows, three-session demo) | ✓ active v0.7 | `Market Research and Analysis/_context/02-customer-research/04-customer-journey-detallado.md` |
| Buying process + criterios de decisión (sales cycle 8 stages, WTP $1,500 MXN, deal-breakers, 3-lane timing, Mexican buying patterns) | ✓ active v0.6 | `Market Research and Analysis/_context/02-customer-research/05-buying-process-y-criterios-de-decision.md` |
| Objeciones + fricciones de adopción (catálogo 8 categorías, 4-stage decay model, data maintenance collapse, LAER Mexican-adapted) | ✓ active v0.4 | `Market Research and Analysis/_context/02-customer-research/06-objeciones-y-fricciones-de-adopcion.md` |
| Voice of customer verbatim library (30 entries con metadata, top 10 gold-tier, indices persona × theme × stage × use-case) | ✓ active v0.1.3 | `Market Research and Analysis/_context/02-customer-research/07-voice-of-customer.md` |
| Marco y disciplina competitive analysis (refresh cadence, source hygiene, anti-falsificación, evidence tags, classification lens) | ✓ active v1.0 | `Market Research and Analysis/_context/03-competitive-analysis/00-marco-y-disciplina-competitive.md` |
| Mapa competitivo + 45 vendors clasificados (categorías A-E + 3-dim threat framework + white space declarado) | ✓ active v0.3 | `Market Research and Analysis/_context/03-competitive-analysis/01-mapa-competitivo-y-categorias.md` |
| Competidores prioritarios deep dive (11 vendors — 4 Direct OPERACIONAL MX + 7 Direct CATEGORIAL foreign references) | ✓ active v0.2 | `Market Research and Analysis/_context/03-competitive-analysis/02-competidores-directos-deep-dive.md` |
| Competidores indirectos y adyacentes (30+ vendors variable depth — incumbents legacy + accounting-adjacencies + Tier Gamma + Sistemas Sierra + Oracle Simphony + radar) | ✓ active v0.2 | `Market Research and Analysis/_context/03-competitive-analysis/03-competidores-indirectos-y-adyacentes.md` |
| Feature y pricing comparative (8 matrices · 20 vendors · MX Readiness 10-factor · POS integration · *contable* integration · contract/trial/guarantees) | ✓ active v0.1 | `Market Research and Analysis/_context/03-competitive-analysis/04-feature-y-pricing-comparative.md` |
| GTM y positioning comparado (10 GTM dimensions · 20 vendors · 14 channel players · consultor partner como extensión Zenet model · Zenet GTM playbook) | ✓ active v0.1 | `Market Research and Analysis/_context/03-competitive-analysis/05-gtm-y-positioning-comparado.md` |
| Adopción, coexistencia y switching dynamics (95% coexistence vs 5% switching · 4 scenarios · 13 triggers · 11 vendor scripts · 6 Mexican cultural dynamics · *contable* gating Stage F) | ✓ active v0.1 | `Market Research and Analysis/_context/03-competitive-analysis/06-switching-dynamics-y-incumbente.md` |
| Diferenciación Zenet y defensibility (14 moats · 4-dim framework · stack ranking · anti-moats · decay timeline · anti-fragility audit · transferability matriz · investor pitch + Q&A · agency-as-SaaS framing) | ✓ active v0.1 | `Market Research and Analysis/_context/03-competitive-analysis/07-diferenciacion-zenet-y-defensibility.md` |
| Tesis temporal Zenet — por qué ahora (5 fuerzas + counterfactual + external validation + windows-closing + risks + operational implications) | ✓ active v0.1 | `Market Research and Analysis/_context/05-market-insights/00-por-que-ahora.md` |
| Visión platform play / análisis estratégico de expansión vertical | 🚧 draft v0.1 | `Market Research and Analysis/_context/05-market-insights/01-vision-plataforma-zenet.md` |
| Marco de oferta y pricing (5 frames estratégicos + 10 decisiones canónicas heredadas + 8 decisiones abiertas + 8 principios estructurales · estructura 4 tiers Esencial/Pro/Multi-Sitio/Enterprise · WhatsApp service level diferenciado · agents Phase 1 full cross-tier · internal caps invisibles · defensa multi-capa AI inference · tier differentiation aditiva NO sustractiva) | ✓ active v1.0 | `Product Strategy/_context/03-oferta-y-pricing/00-marco-de-oferta-y-pricing.md` |
| Modelo comercial y términos (estructura comercial cliente-facing · pure subscription · 90-day commitment + annual prepay · ventana cancelación 7 días + Day 8 primer cargo · self-serve in-app cancellation · click-wrap/e-signature contract · 12 anti-positions · 5 compliance anchors · **nota de campo 16-sep: las 5 desviaciones de la oferta SF**) | ✓ active v0.1.1 | `Product Strategy/_context/03-oferta-y-pricing/01-modelo-comercial-y-terminos.md` |
| Programa Socio Fundador offer (deal terms Fase 0 design partners · 3-tier graceful step-down lifecycle · GO/NO-GO Mes 3 · descuento 20-30% lock-in permanente · 10 beneficios enhanced · 6 reciprocidades · 10-step flow con intent confirmation + DocuSign signing Day 1 · 11 anti-patterns · **nota de campo 16-sep: la oferta en la calle y sus 5 desviaciones — precio congelado, mes 1 $2,500, sin compromiso, devolución en la entrega, el kit como acuerdo** · **21-oct: el paquete fundador** — 3 usuarios, regla de la mitad, CEDIS como sucursal) | ✓ active v0.1.2 | `Product Strategy/_context/03-oferta-y-pricing/02-programa-socio-fundador-offer.md` |
| Pricing tiers hipótesis (4 tiers Esencial $1,500 + Pro $1,999 + Multi-Sitio $1,799 + Enterprise · WhatsApp Esencial ventana 10 hrs customizable · Pro/Multi 24/7 · cap users 5/8/10 · internal caps invisibles · competitive anchoring DUAL · 3 escenarios pricing · 12+ edge cases · add-ons roadmap Phase 1.5+) | ✓ active v0.1 | `Product Strategy/_context/03-oferta-y-pricing/03-pricing-tiers-hipotesis.md` |
| Viabilidad económica y COGS (Nivel 2 sanity check estructurado · costos fijos paid tier baseline $333 USD/mes · costos variables breakdown per componente · 4 user profiles canónicos · 2 escenarios COGS con MX salaries realistic · sensitivity matrix 16 cells · per-customer unit economics · break-even 14-21 clientes mixed · margin floor honest tightness · architecture mitigation 5 capas cuantificadas Capa 1 P0 prerequisite · scale projections 4 stages path-to-profitability Mes 12-15 · 3 hallazgos load-bearing + 6 sustainability levers · MX cost structure como competitive advantage moat) | ✓ active v0.1 | `Product Strategy/_context/03-oferta-y-pricing/04-viabilidad-economica-y-cogs.md` |
| WTP validation plan (3-methodology triangulation Behavioral 50% + Qualitative 35% + PSM 15% · Van Westendorp PSM detail con 4 preguntas + willingness ladder Phase 1 · qualitative interview 60-90 min structure · 10 behavioral metrics canonical · multi-stakeholder validation Owner+Manager+Chef+Contable framework · execution plan Months 1-6 cadence con Mes 3 GO/NO-GO checkpoint · triangulation framework con conflict resolution matrix · 5 trigger framework para pricing changes · outputs feeds v0.2 cross-docs · 14 anti-patterns) | ✓ active v0.1 | `Product Strategy/_context/03-oferta-y-pricing/05-wtp-validation-plan.md` |
| Argumentación de valor y precio (cómo se defiende el costo de Zenet en dinero **sin inventar cifras** · mapa de gastos del restaurante → dónde toca Zenet · costo teórico vs costo real, **la varianza como lo recuperable** · **el punto porcentual como unidad de conversación** · frontera honesta de lo que NO se promete · **§6.1 v0.2: el criterio se puede copiar — cuesta años y el mantenimiento no termina** · §6.7 con la evidencia de las 5 sesiones) | 🚧 draft v0.2 | `Product Strategy/_context/03-oferta-y-pricing/06-argumentacion-de-valor-y-precio.md` |
| README capital-y-finanzas subfolder (scope + roadmap + Stage 1 vs Stage 2 trigger framework para Finance department split + external resources needed + future docs scaffolded + convention de uso) | ✓ active v0.1 | `Product Strategy/_context/05-capital-y-finanzas/README.md` |
| Funding roadmap y milestones (capital structure estratégico · Path A vs B framework formal OWNS decisión que GTM consume · bootstrap-first con pre-seed optionality · pre-seed $100-200K MX-realistic · capital structure PFAE→SAPI + SAFE · milestone-anchored funding · funding stages pre-seed/seed/Series A + use of funds · runway requirements · investor narrative arc milestone-anchored · Stage 1→2 Finance dept split · 8 anti-patterns · disciplina anti-ficción NO projections multi-year) | ✓ active v0.1 | `Product Strategy/_context/05-capital-y-finanzas/00-funding-roadmap-y-milestones.md` |
| Operational readiness y business setup Phase 1 (stack 7 identidades formales · PFAE→SAPI sequencing · Tier framework con intent confirmation gate · lawyer + despacho + vendor stack · 5 compliance anchors · cost summary 3 escenarios · timeline hipótesis Q3 2026) | ✓ active v0.1 | `Product Strategy/_context/05-capital-y-finanzas/01-operational-readiness-y-business-setup-phase-1.md` |
| Financial model y projections (PRE-DRAFT scaffold · structural placeholder + 5 triggers para v0.1 construction + 12-section outline + data inputs needed + methodology references + cross-doc dependencies) | 🚧 draft v0.1-pre-draft | `Product Strategy/_context/05-capital-y-finanzas/02-financial-model-y-projections.md` |
| Tracking costos Fase 0 (XLSX · 3 hojas Catálogo de Costos 26 conceptos pre-poblados con Tier framework + Tipo · Tracking Mensual Jun 2026→May 2027 fórmulas automáticas subtotales + NET BURN · Dashboard resumen 12m · baseline fijo ~$3,960 MXN/mes · founder llena valores reales · feeds 02-financial-model) | ✓ activo v1.0 | `Product Strategy/_context/05-capital-y-finanzas/_tracking/zenet-costos-fase-0.xlsx` |
| Marco de Go-to-Market (7 frames estratégicos · framework stack 9 PRIMARY incluyendo Customer Health Score NEW + 5 secondary + 5 anti-canonical PLG/MEDDIC/BANT · framework theatre anti-pattern · 18 decisiones canónicas + flag CS-as-Agents vision §4.3 · v0.2 trigger post Mes 3 data) | ✓ active v1.0 | `Product Strategy/_context/04-go-to-market/00-marco-de-go-to-market.md` |
| GTM Playbook Phase 1 (master strategy · Path A vs B GTM scenarios capital integration · phase progression 4 stages Phase 0→1→1.5→2 con cohort/ICP/channels/team · transition triggers · cross-phase KPIs 6 leading + 23 lagging canonical SaaS + 8 investor benchmark Phase 1.5+ Rule of 40/Magic Number/NRR-GRR · geographic-product alignment) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/01-gtm-playbook-phase-1.md` |
| Digital Distribution Strategy (LinkedIn ONLY Phase 1 validated stress-test · founder personal brand productized · building in public LinkedIn-native · 6 content pillars incluyendo technical AI/ML/architecture NEW · cadence 3-5 posts/sem · engagement quality > vanity · defer otros channels Phase 1.5+/2+ · boundary con future Social Media Content Creation department · 11 anti-patterns) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/02-digital-distribution-strategy.md` |
| Outreach Strategy (direct outbound 1-to-1 distinct de inbound distribution · priority hierarchy 5 tiers network referrals > warm intros > in-person > LinkedIn DM > cold selective · multi-stakeholder sequencing Owner→Manager→Chef→Contable · messaging anclado VP §6 + voice/tone · funnel + conversion per channel · 6 channel-specific playbooks · WhatsApp NOT cold outreach · 9 anti-patterns) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/03-outreach-strategy.md` |
| Sales Motion Three-Session Demo (doc más denso · sales cycle 8 stages · three-session FLEXIBLE NO rígido comprime/expande por lane · per-session playbooks Manager+SPIN/Chef/Owner+cierre · pricing deep-dive + justificación + cierre NO reveal secreto landing ya muestra · Contable parallel silent veto · LAER MX-adapted 9 disarming + 7 anti-patterns + identity "yo SOY el sistema" · 3-lane timing · cierre→handoff onboarding · sales enablement materials · 12 anti-patterns) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/04-sales-motion-three-session-demo.md` |
| Channel / Partner Strategy (re-ranked value exchange + aligned incentives · 3 principios value exchange + demand-side first supply-side con leverage + phase timing · Tier 1 consultor #1 extensión Zenet + contador/despacho #2 NEW silent veto→ally · Tier 2 institutional CANIRAC/CANACO/eventos · Tier 3 distribuidores Phase 2+ supply-side con leverage Uber Eats B2B procurement · multi-plaza 3 models · 9 anti-patterns) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/05-channel-partner-strategy.md` |
| Plan de activación y validación — Fase A (plan operativo del reclutamiento de design partners · validación pre-producto · 2 capas activación+validación · 6 hipótesis H1-H6 con test/señal/kill · Mom Test + revelado>declarado + kill criteria de antemano · outreach mix digital+presencial-tibio · scorecard de verificación · gate a Fase B V1+legal+validación · decisiones abiertas · cross-doc deps) | ✓ active v0.1 | `Product Strategy/_context/04-go-to-market/06-plan-de-activacion-y-validacion-fase-a.md` |
| Plan de comunidad y eventos — nota Fase A.5 (comidas/eventos curados problem-first en TJ como canal de acceso + relaciones + peer proof, en paralelo a las conversaciones 1:1 · se formaliza con 2-3 relaciones ancla validadas) | 🚧 draft v0.1 | `Product Strategy/_context/04-go-to-market/07-plan-de-comunidad-y-eventos.md` |
| Learnings de validación — Fase A (registro durable **por sesión de campo**: contexto · **dicho vs hecho** · scores H1-H6 + fit ICP/DP · learnings marcados N=1 · implicaciones a Product Strategy / repo de producción / VoC · decisión · evidencia) | ✓ active v0.7 | `Product Strategy/_context/04-go-to-market/08-learnings-de-validacion.md` |
| Bitácora semanal — Fase A (retro **por semana**, la más reciente arriba, formato fijo: foco previo · logros · qué funcionó · learnings · decisiones · **los números viven en `10-scorecard`** · foco de la semana siguiente · carril: **Notion ejecuta, la bitácora recuerda**) | ✓ active **v0.14** | `Product Strategy/_context/04-go-to-market/09-bitacora-semanal-fase-a.md` |
| Scorecard — Fase A (**los números en un solo lugar** · §1 tablero del gate: H1-H6 acumulado con evidencia por sesión + las 2 condiciones A→B + cobertura de los 3 perfiles · §2 serie semanal, una fila por semana desde el 6-jul · definiciones de columna · 4 decisiones de conteo abiertas (¿Miguel suma al N? · ¿el soft-commit de Carlos es intent? · volver al canon H en los run-sheets · medir la entrada) · ritual del domingo · **regla anti-drift: el tablero se deriva de la serie + `08`** · **v0.5: §2.2 el embudo de ventas — los 9 conteos de `12` §6 como tabla propia, con Σ desde el 14-sep**) | ✓ active v0.11 | `Product Strategy/_context/04-go-to-market/10-scorecard-fase-a.md` |
| ICP de hipótesis — Fase A (**el perfil que la Fase A valida desde sep-2026 · experimento, no canon** · §0 qué apostamos / confirma / tumba / cuándo subimos · §1 statement + 3 perfiles por estandarización previa + tamaño y ventas · §2 dónde buscar vs quién califica + **regla de conteo** · §3 los 5 problemas con la carga primero · §5 lo que quiere + guardarraíl *"tú decides; Zenet lo carga"* · §6 anti-ICP (9) · **§7 cómo se valida en la mesa** (preguntas *última vez* · orden 25 min · el precio · el ask · registro) · §8 qué cambia en el gate · §10 trazabilidad vs research · etiquetas de origen por afirmación) | 🚧 draft v0.1 | `Product Strategy/_context/04-go-to-market/11-icp-hipotesis-fase-a.md` |
| ICP de hipótesis — edición de campo (versión de 12 páginas para la mesa: qué es la Fase A · las 6 hipótesis en plano · el experimento · el ICP · el filtro · dolor y deseo · a quién no · en la mesa I y II · el marcador · cierre · **fuente del PDF** en `_export/icp-fase-a_edicion-de-campo.pdf` · build: pandoc + Chrome headless, documentado en la cabecera) | 🚧 draft v0.1 · fuera de git desde el 16-sep | `Product Strategy/_templates/_export/` (antes en `04-go-to-market/`) |
| Proceso de ventas — Fase A (**la venta, del primer mensaje al Socio Fundador activo** · §0 encuadre: 8 etapas → el ICP que decide solo · orden de entrada red → referidos → cámaras → frío · §1 Discovery (mensaje #9 · apertura de 60 s · 7 preguntas con la *última vez* · paso = 3 de 5 + perfil ③/②) · §2 Pitch (espejo · puente · demo con el diagnóstico de ejemplo · anti-dashboard) · **§3 Cierre (la oferta SF como se dice · el punto · la concesión sin plazo · las 5 desviaciones)** · §4 Navegar el final (pago + docs + fecha en la mesa · reglas de tiempo y cobro) · §5 11 objeciones · **§6 pipeline de 9 etapas + 9 conteos** · §7 artefactos y deuda) | ✓ active v0.1.2 | `Product Strategy/_context/04-go-to-market/12-proceso-de-ventas-fase-a.md` |
| Kit de venta — Fase A (**`mensajes-outreach` v0.3** — #9 primer toque con el ejemplo adjunto · **`guion-conversacion-y-demo` v0.6** — conocer al ICP con el Mom Test · `plantilla-runsheet.html` · **`script-sesion-de-venta-fase-a.html` v0.2** → PDF de 5 páginas (paquete fundador · monto *a su medida* · el punto sin redondear) · **`flyer-socio-fundador.html` v0.3** → carta, una cara (también media carta) · **`kit-bienvenida-socio-fundador.html` v0.3** → 4 páginas carta: bienvenida, qué mandar, el pago y *Lo que acordamos* en 16 cláusulas · **`triptico-fase-a.html` v0.1** → carta horizontal, doblez en C, sin precio (para eventos y presentaciones) · **`flyer-primer-toque`** v0.22 · **`tarjeta-fundador.html`** (impresa, QR a Dub) · build: HTML con tokens de marca → Chrome headless `--print-to-pdf` · PDFs en `_export/`, gitignored · datos bancarios nunca en el HTML) | ✓ 21-oct | `Product Strategy/_templates/` |
| **Diagnóstico v2 — spec del reporte** (el rediseño del reporte de diagnóstico del onboarding · por qué se rediseña (8 defectos del actual) · 10 principios · 5 páginas bloque por bloque con cálculo, origen y copy · dos índices · **§4.3 Compras (v1.1 · 23-sep): 5 datos · gráfica de proveedores · regla 9: nunca recomendar proveedor** · **varias sucursales (v1.2 · 26-sep): total arriba, tabla por sucursal en Costos** · **sub-recetas (v1.3 · 26-sep): se cuentan aparte · preparaciones sin receta propia** · **pág. 4 rediseñada (v1.4 · 28-sep): plano por zonas + tarjetas por área + pasos 1-8 con chip de departamento** · regla de píldoras · el espejo problema↔evidencia · camino en dos tiempos + mapa de la 1.0 · mes 2 "lo que se movió desde tu línea base" · variante sin documentos · 3 preguntas nuevas del onboarding · **contrato de generación para agentes** · **asistente del diagnóstico** · descartes con razón · `[Alan verifica]`) | ✓ active v1.4.1 | `Product Strategy/_context/06-experience-y-roadmap/01-diagnostico-v2-spec.md` · mocks en `_mock/diagnostico-v2/` |
| CS-as-Agents vision nota (captura estratégica · automatizar customer service con AI agents misma arquitectura agency-as-SaaS + human escalation · layered + tier-based premium=more human preserva valor #3 "Acompañar no abandonar" · NO Phase 1 · hybrid 1.5-2 · AI-primary 2-3+ · retomar al activar subfolder 06 formal) | 🚧 draft v0.1-nota | `Product Strategy/_context/06-experience-y-roadmap/00-cs-as-agents-vision-nota.md` |
| Social Media README + marco (orientación + doctrina · stealth/reveal · idioma ES+EN · north star relaciones · métricas no-vanidad · frontera con distribution strategy) | ✓ active v0.1 | `Social Media Content Creation/README.md` + `_context/00-marco-y-estrategia.md` |
| Manual de marca personal Alan (identidad builder/innovador · arco narrativo 5 cap Audi→México→Teradata→lab→hoy · propuesta de valor · voz principios · audiencias · Alan↔Zenet · reglas inquebrantables) | ✓ active v0.1 | `Social Media Content Creation/_context/01-manual-marca-personal-alan.md` |
| Voz y estilo de Alan (huella operacional VALIDADA · corpus 7 posts reales VE-01..07 · devices firma · registro ES/EN · reglas de generación · north star humano/sin hype) | ✓ active v0.1 | `Social Media Content Creation/_context/02-voz-y-estilo-de-alan.md` |
| Perfil LinkedIn Alan (headline + About EN-primary cerrados e instalados · ángulo cliente/producto diferenciador · banner + foto) | ✓ active v0.1 | `Social Media Content Creation/_context/03-perfil-linkedin.md` |
| Pillars y sistema editorial (6 pillars operacionalizados · idioma por pillar · estructura de post · calendario 4 core/sem 3 ES+1 EN · se calibra con métricas del pilot) | ✓ active v0.1 | `Social Media Content Creation/_context/04-pillars-y-sistema-editorial.md` |
| Sistema visual + generación AI (paleta validada carbón+off-white+ámbar firma+azul técnico · modo dual · guía Nano Banana Pro · headshot gris cálido + banner) | ✓ active v0.1 | `Social Media Content Creation/_context/05-sistema-visual-y-generacion-ai.md` |
| Templates + SOPs Social Media (banco-de-ideas 5 posts starter pack + 10 semillas · prompts AI validados · plantillas por pillar · hooks · producción · engagement + ritmo métricas) | ✓ active v0.1 | `Social Media Content Creation/_templates/` + `_sop/` |
| Marco de identidad visual (doctrina + índice · cómo usar humano/IA · modelo 3 capas producto/marketing/Alan · 5 principios visuales · base confirmada con la landing · relación con brandbook · decisiones cerradas + opens con triggers · token-first/agent-readable) | ✓ active v1.0 | `Branding/_context/03-visual-identity/00-marco-de-identidad-visual.md` |
| Logo y marca (isotipo rocas zen/Z/eslabones · wordmark Geon · motivo reinterpretado a sistema/orden · variantes · usos/clear-space scaffold) | 🟡 base v0.1 | `Branding/_context/03-visual-identity/01-logo-y-marca.md` |
| Color de marca (tokens hex · off-white dominante + **acento canónico teal profundo #2E6E62** + hover #265C52 + familia teal-400/mint · **descartados terracota #CC5536 (v2) y #FF653B (v1)** · arquitectura térmica base-cálida/acento-frío · disciplina acento-no-flood · en producción con la landing v2 · opens: variante logo teal · modo oscuro 🚧) | ✓ active v2.0 | `Branding/_context/03-visual-identity/02-color.md` |
| Tipografía de marca (**Onest** display + **Hanken Grotesk** body vía Google Fonts · **Geon descartado** sin licencia web · clamp() fluido · confirmado con la landing) | ✓ active v1.0 | `Branding/_context/03-visual-identity/03-tipografia.md` |
| Iconografía e imagen (motivo realizado como **red cálida** en el hero + figuras Braun line-art en cards · glass cálido **reservado a momentos clave** · BoH ilustrado + operador · food-waste removido · íconos scaffold) | ✓ active v0.2 | `Branding/_context/03-visual-identity/04-iconografia-e-imagen.md` |
| Aplicación visual por superficie (landing ✅ **documentada** con pointer al spec · social Zenet post-reveal · decks · email · otras superficies 🚧) | ✓ active v0.2 | `Branding/_context/03-visual-identity/05-aplicacion-por-superficie.md` |
| Visual identity (logo, colors, typography) — overview | ✓ v1.0 (color+tipo) | `Branding/_context/03-visual-identity/` |
| Design system snapshot | pending | `Branding/_context/05-design-system/` |
| Application examples (real published outputs) | pending | `Branding/_context/06-application-examples/` |
| Brand guidelines (precedent codified) | pending | `Branding/_context/07-guidelines/` |
| Landing page · estrategia y estructura (el trabajo de la página · **D0: dos entradas — primer contacto digital + página de confianza tras la visita en frío** · **D1: cifras de contexto permitidas solo en *La realidad de hoy*, con fuente y año** · audiencia = **ICP de la Fase A** · narrativa Sinek + raíz "el caos no es el precio" + hilo "cargar" · **arquitectura de 10 secciones (v4)** · reglas de contenido (cero cifras de impacto · cero colores de alerta en marketing · nunca "falta de X" · los agentes no se nombran) · historial v1→v4 · decisiones abiertas) | ✓ active **v0.4.1** | `SEO and Content/_context/01-landing-page/00-estrategia-y-estructura.md` |
| Landing page · copy por sección (**v0.21 = la landing v4.15 EN VIVO (24-dic): *La realidad de hoy* como en el tríptico, con el 40 % de CANIRAC** · **v0.20 = la landing v4.14 (21-dic): *Cómo empezar* en la barra y *Mira cómo funciona →* en la pestaña 01** · v0.19 = la landing v4.11 → v4.13 EN VIVO en zenet.pro (29/30-nov): footer legal · definición nueva del hero · íconos de la app · v0.18 = la landing v4.10 (16-oct) · **el copy de la v4 completo arriba — 10/10 secciones, aprobadas una por una** — y la v0.4 (= la v3.3 en vivo) intacta debajo · el porqué de cada cambio y los vetos de vocabulario · los recortes hechos en la integración · la idea "Etapa 4 · Resultados" aparcada con gate) | ✓ active **v0.21** | `SEO and Content/_context/01-landing-page/01-copy.md` |
| Landing page · prototipo y diseño (**build v4.15 EN VIVO (24-dic): tarjetas, íconos animados por turnos y el 40 % que cuenta** · **build v4.14 (21-dic): la página *Cómo empezar*, la redirección de `/demo`, la barra y la versión del chequeo de Hablemos · las reglas: clases nuevas acotadas a su sección, recapturar la página entera, capturas sin `captureBeyondViewport`** · builds v4.11 → v4.13 EN VIVO en zenet.pro (29/30-nov) · las reglas de la v4.12.1: una sola animación por propiedad, sin `filter` animado, y animación de entrada solo la primera vez · spec de diseño · repo `zenet-landing` + Vercel = artefacto vivo · tokens :root teal · Onest+Hanken · grid 12-col 1280 · las 9 secciones · **la pieza estrella: 3 escenas animadas + la consulta** · **la escena del dominó v3.3** · componentes/patrones · inventario de scripts · **QA: harness `lab/_qa.html` + `lab/_shot.html` (encuadra una sección del index) · esquema SVG canónico anti-WebKit · el CSS se mueve por bloque, nunca filtrando por selector · headless con `--force-prefers-reduced-motion` para estados finales, nunca para movimiento ni móvil** · Hablemos v0.4 en 3 pasos · assets · deploy · **§G-bis: el build de la v4 registrado**) | ✓ active **v4.15** | `SEO and Content/_context/01-landing-page/02-prototipo-y-diseno.md` |
| Página /hablemos · estrategia y copy (el destino de los 3 CTA de la landing · EN VIVO v0.4 · tag `v3.2` · **el copy verbatim de los 3 pasos** —panel · etiquetas · placeholders · legal · éxito— + las 8 decisiones canónicas + el payload que llega por correo + cómo se lee un envío contra los criterios de ICP *(propuesta, sin calibrar)* · **§3.7: la versión del chequeo, `?desde=chequeo` (21-dic)** · el diseño vive en `02-prototipo` §9.b) | ✓ active **v0.2** | `SEO and Content/_context/01-landing-page/03-hablemos-estrategia-y-copy.md` |
| Página Cómo empezar · estrategia y copy (**`zenet.pro/como-empezar`, EN VIVO desde el 21-dic, tag `v4.14` · sustituye a `/demo`, que redirige con 308** · *Hazle un chequeo a tu restaurante* · el trabajo de la página · las 4 secciones con el copy verbatim y los textos de cada animación · cómo corre y se repite cada animación · 17 decisiones con su porqué · reglas técnicas (canvas pintado una vez · clases acotadas · capturas) · a vigilar: los plazos contra el onboarding v3 · pendientes: Instagram, los labs fuera de git) | ✓ active **v0.1** | `SEO and Content/_context/02-como-empezar/00-estrategia-y-copy.md` |
| Página /demo · estrategia y copy (**ARCHIVADA 21-dic: `/demo` redirige a `/como-empezar`** · fue la antesala del análisis y la puerta a la app · v0.2 con el tag `v4.0` (antes `v3.1`) · 13 decisiones · los 8 bloques) | deprecated v0.2 | `SEO and Content/_context/02-como-empezar/_archive/2026-12-21_00-estrategia-y-copy-demo-v0.2.md` |
| Video demo · guion (10 escenas · 71 s · 1920×1080 · aprobado 3-oct · estuvo en la landing v4.1–v4.7, sustituido por «Zenet en acción»; fuente y render en `build/`) | ✓ active v1.0 | `SEO and Content/_context/03-video-demo/00-guion.md` |
| Video pitch · guion (2:02 · el acto del problema —personas clave, se va quien lo construyó, cambios de costo, el número tarde— + el demo · `?scene=pitch` en el mismo build) | ✓ active v1.0 | `SEO and Content/_context/03-video-demo/01-guion-pitch.md` |
| Video «Zenet en acción» · guion (54 s, sin sonido · horizontal 16:9 + vertical 4:5 para celular · en *La solución* de la landing desde la v4.8 · el restaurante en calma → el día 1 con tus documentos → una sucursal o todas → lo que tomaba horas, en minutos → misma receta, mismo proceso, misma calidad) | 🚧 draft v0.3 | `SEO and Content/_context/03-video-demo/02-guion-zenet-en-accion.md` |
| Production software context | external | Production repo: `/02_Producto-y-Tech/Production-software/Zenet/CLAUDE.md` |
| Business context / market validation | external | Production repo: `docs/project-strategy/business-context/zenet-business-context-production.md` |

---

*Last updated: 2026-12-24.*
*Next planned update: cuando el prototipo/diseño de la landing (`SEO and Content/01-landing-page/02-prototipo-y-diseno`) cierre las decisiones visuales abiertas (estructura A/B §3 · acento/glass/tipografía → retroalimenta `03-visual-identity`) · cuando se active `06-experience-y-roadmap/` formal (import production repo 3-phase UX + integrar CS-as-agents nota) · cuando `02-financial-model-y-projections.md` mueva de pre-draft a v0.1 (5 triggers cumplidos · 3+ design partners Mes 3+ data) · cuando se active otro departamento (Analytics · Email/CRM) · cuando Path A vs B decision se cierre (post design partner validation · trigger v0.2 funding roadmap) · cuando customer research transitions de `discovery-pre-PMF` a `design-partner-validation` etapa · cuando un new strategic decision belongs en section 4.*
