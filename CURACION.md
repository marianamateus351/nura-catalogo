# Guía de curación del catálogo Nura (para retomar en cualquier sesión)

## Qué es
`catalogo.json` (este repo, público, rama `main`) es el catálogo curado que lee la app Nura
en tiempo de ejecución. Cada marca tiene `productos[]` con `nombre` (en español), `barcodes[]`
(códigos EAN exactos) e `inci` (lista oficial completa). **Añadir marcas/productos/fotos NO
requiere build.**

Respaldo empaquetado (mantener en paridad): repo privado `marianamateus351/nura-firebase`,
rama `claude/redesign-v2-wqk1cj`, archivo `src/data/catalogoInci.js` (`CATALOGO_FALLBACK`).
Mismo contenido, formato JS de una línea por producto.

## Reglas (acordadas con Mariana)
1. **Emparejado SOLO por código de barras**: `include: []`, `exclude: []`, `barcodes: [...]`.
   El emparejado por nombre contra Open*Facts colaba falsos positivos; no usarlo.
2. **INCI oficial y completo** (web de la marca `.es`, farmacias españolas, incidecoder,
   incibeauty). Nunca listas cortadas, alfabéticas sin orden real, "y otros ingredientes",
   ni mezclas de dos fórmulas. Si hay reformulación, usar la fórmula actual y solo asignar
   códigos de la serie actual (los envases antiguos se dejan fuera).
2-bis. **Sin INCI no entra.** Un producto solo se añade si se le puede poner su INCI oficial
   completo. Un código de barras suelto, aunque esté identificado y aunque salga en Open*Facts,
   NO se mete en el catálogo: el catálogo existe para poner los ingredientes, así que una
   entrada sin ellos no aporta nada. Si de una marca solo se consiguen los códigos, esa marca
   se queda fuera hasta que haya de dónde sacar el INCI.
3. Fuera: códigos de EE.UU. (0…; salvo los UPC-A `0800897…` de NYX, los `0095008…`/`0884486…`/`0080079…` del essie enamel clásico los `0769915…` de The Ordinary y los `0711221…`/`0850063…`/`0662652…`/`0850073…` de Salt & Stone, los `0840122…` de Rare Beauty, los `0810175…`/`0850055…` de Rhode y los `0818625…` de Medik8 (solo los de sus envases UE), los UPC `0850018…`/`0850045…`/`0850056…`/`0810177…` de Olaplex que venden Druni y Primor, que son los envases de España, ver NYX, Essie, The Ordinary, Salt & Stone, Rare Beauty, Rhode, Medik8 y Olaplex). **Criterio de Mariana (2026-09-25): solo entran los códigos que una consumidora escanea en una tienda o farmacia de España o Portugal**; un código de otro país que no está en los envases de aquí no se pone), Brasil (789…), Turquía (869…), México (750…), EAN-8 raros (salvo los EAN-8 auténticos de Unilever, ver Dove),
   nombres genéricos ("Vichy", "Cicalfate" sin "+", "Hyaluron-filler" sin decir cuál…),
   productos descatalogados, medicamentos. **El maquillaje SÍ interesa.**
4. Nombre en español (con el nombre EN/FR entre paréntesis si ayuda). Un mismo producto en
   varios tamaños = varios códigos en la misma entrada.
5. Foto: la trae Open*Facts al importar; si no hay, `foto` con URL raw de `fotos/<código>.jpg`.
6. Tras subir cambios: Mariana espera ~5 min (caché de GitHub) y reimporta la marca desde la
   app (Ajustes → Revisar contribuciones → botón de la marca). Debe salir "N importados".
7. Commits con el trailer de atribución de Claude Code. Subir siempre a los dos repos.

## Flujo para obtener códigos
- **Primero, la web de la marca** (ver la tabla de más abajo): da EAN e INCI a la vez y cubre
  el catálogo entero, esté o no en Open*Facts.
- La app (build 88+) tiene "Copiar lista" tras importar: da `código | nombre OF | estado | foto`.
- Con internet abierto se puede consultar Open*Facts directamente:
  `https://world.openbeautyfacts.org/cgi/search.pl?search_terms=<marca>&page_size=100&json=1&fields=code,product_name,brands,image_front_small_url`
  (y también `tagtype_0=brands&tag_contains_0=contains&tag_0=<marca>`).
- Identificar un código: buscar `"<código>"` entre comillas (upcitemdb, digit-eyes, farmacias).

## Pendiente por marca (códigos ya identificados, falta INCI oficial)
### Vichy (vichy.es) — CERRADA (2026-09-09)
Curada al completo desde el sitemap de vichy.es (97 fichas oficiales): 98 productos y 111
códigos, con el INCI que publica la propia marca en cada ficha ("Composición").
Resueltas las dudas que quedaban abiertas:
- 3337875596763 NO es el Minéral 89 Sérum: es el **Minéral 89 Gel Ojos** (movido a su entrada).
- 3337875722520 es Collagen Specialist 16 **Crema de Noche** (no la de día).
- 3337871322502 / 3337871323332 son **Hyaluronic Specialist H.A.** (crema de noche y ojos).
- 3337875522748 es Dercos Aminexil Clinical 5 **Hombre** (Mujer = 3337875522786).
- 3337871321581 es un tono de la **Base de Maquillaje Antiarrugas** (5 tonos en una entrada).
Descartados por regla 3 (descatalogados en España / envase de generación anterior / tester),
comprobados uno a uno con la foto de Open Beauty Facts:
- 3337875695176 Capital Soleil matificante 3-en-1 (envase NL/RU antiguo)
- 3337875703413 Normaderm Phytosolution limpiadora (envase DE/IT antiguo)
- 3337875674997 agua micelar 100 ml y 3337871322533 3-en-1 100 ml (uno es "testez-moi, ne peut
  être vendu"; ambos de la serie "sans parabens" anterior)
- 3337875607346 Liftactiv Hyalu Mask 15 ml · 3337875588317 Aqualia Thermal Riche 15 ml
- 3337875489836/489867 Liftactiv Supreme Serum 10 · 3337871311346 Dercos Sebo Control
- 3337875595681 Dercos Nutrients Vitamin A.C.E · 3337875508896/508919/508933 mascarillas PT 75 ml
Pendiente en Vichy: **Capital Soleil Stick Invisible SPF50+ rostro y zonas sensibles** — INCI
oficial ya recogido, pero vichy.es solo publica el SKU interno `30065949`; falta el EAN-13.

### CeraVe (cerave.es) — CERRADA (2026-09-09)
Curada desde el sitemap: 35 productos y 73 códigos (antes 22 y 54).
**Repaso 2026-09-30 (pedido de Mariana; versión 2026-09-30b)**: el sitemap tiene hoy 39 fichas de producto
(38 + 1). Las 38 de antes, bajadas otra vez: **mismos códigos y mismas listas**, ninguna reformulación.
Nueva: **Limpiador Arcilla-Espuma Control Imperfecciones 3337875926836** (EAN reclamado solo por su
ficha, dígito correcto, no está en OBF), entra con la lista de la web. Revisión FP/FN: salta solo
"Embarazo" por su ácido salicílico, bien; sin falsos negativos. Regresión: 0 cambios en las 4.649 fichas
anteriores. CeraVe queda en 35 productos y 74 códigos (el recuento de arriba cuenta las fichas de la web).
**Aviso: el `gtin13` de cerave.es no es de fiar.** Copia el mismo código en fichas distintas
(las 5 recargas comparten uno). El INCI de cada ficha sí es el suyo, así que: se usa el EAN de
la web solo cuando lo reclama UNA sola ficha, y si no, se recupera el código ya curado
emparejando **por nombre**. Por INCI no vale: la Crema Hidratante y la Crema de Manos
Reparadora llevan los mismos ingredientes en otro orden y se confunden.
Corregido: 3337875597449 es la Facial Moisturising Lotion (confirmado en Open Beauty Facts),
no el sérum de retinol, donde estaba mal puesto.
Fuera por la regla 2-bis:
- **Fluido Protector Invisible Oil Control SPF50+ (3337875945622)**: cerave.es le pone el INCI
  del Invisible Hidratante; incidecoder confirma que esa lista es la del Hidratante. Hasta que
  no haya el INCI bueno del Oil Control, no entra.
- Parches Anti-Granos: en el campo de ingredientes hay texto de marketing, no un INCI.
- Limpiador Control Imperfecciones y las 4 recargas: sin código fiable (una recarga es otro
  SKU y no puede heredar el del producto principal).
Siguen pendientes, no están en cerave.es (parecen no venderse en España): SA Loción
3606000537712 · Limpiador Vitamina C 3337875952804 · Champú Hidratante Suave 3606000607019 ·
Solar mineral 3606000514959 · AM Lightweight SPF50 3606000612655 · Night Cream 3606000537606
(Open*Facts lo da como "Skin Renewing Night Cream", no como la crema de péptidos) ·
3337875945738 (177 ml: no está claro si es el fluido o la loción invisible hidratante).

### La Roche-Posay (laroche-posay.es) — CERRADA (2026-09-09)
Curada al completo desde el sitemap: 125 productos y 160 códigos. Resueltos todos los
pendientes que había, incluido el que no tenía código:
- Anthelios UVMune 400 Oil Control Fluido SPF50+ → **3337875847292**
- Cicaplast Lavant B5 → 3337872418532 + 3337875548519 · Lipikar Leche Hidratante →
  3337875552127 + 3337875549608 · Anthelios UVAir Sérum → 3337875932349 (y el de color,
  3337875932301/3337875932264) · Bruma anti-brillos → 3337875549530
- Effaclar H Iso-Biome: la ficha actual es 3337875777797 (el antiguo queda fuera).
Quedan 5 entradas antiguas aparte porque su fórmula ya no coincide con ninguna ficha viva
(Toleriane Sensitive Crème, Hyalu B5 Serum, Toleriane Dermallergo Fluido y Contorno de Ojos,
Cicaplast Labios). "Cicaplast Labios" sigue con el SKU interno 30106659, sin EAN-13.
### SkinCeuticals — BLOQUEADA en la web (2026-09-09)
skinceuticals.es está detrás de un reto de Cloudflare que no se supera ni con navegador
headless (se queda en "Un momento…"). El sitemap sí sale (408 URLs, fichas del mismo motor de
L'Oréal, `/productos/<slug>/S17.html`), así que el día que se pueda pasar el reto la marca
sale entera como Vichy o LRP. Mientras tanto: los 16 productos ya tienen INCI; el hueco son
los códigos de 10 de ellos. Open*Facts no aporta más (sus 8 códigos ya están o son de EE. UU.),
y las farmacias se contradicen (para C E Ferulic 30 ml dan un UPC americano, un EAN interno de
distribuidor y 3606000604643), así que **no se añade ninguno sin escanear el envase**.

### ISDIN (isdin.com) — CERRADA hasta donde llegan los códigos (2026-09-09)
isdin.com publica el INCI de sus 310 fichas (`"completeIngredientList"` en el JSON de la
página; 252 con lista) **pero no el EAN**, así que la marca solo crece con códigos de fuera
(Open*Facts, 18; escaneos). Emparejado a mano, ficha por ficha, con la foto de Open*Facts:
16 productos y 18 códigos (antes 14 y 14). INCI actualizado desde la web en 10 productos.
- Corregido: 8429420135444 es el **Protector Labial SPF 30** (estaba como SPF 50+).
- Nuevos: 8470001594945 Pediatrics Lotion Spray SPF50 200 ml · 8470001549990 Gel Cream SPF30
  250 ml ("nueva fórmula") · 8470003173704 After Sun Lotion 400 ml (unido al de 200 ml) ·
  8429420264106 Transparent Spray Wet Skin 250 ml (unido al 8429420187948).
- **Ojo con las reformulaciones**: el Transparent Spray Wet Skin (8429420187948) y el
  HydroLotion (8429420192232) del catálogo son envases de la generación anterior ("Ginger
  Cell Protect", "Protects & Detox"): se dejan con su INCI antiguo, que es el suyo, y no se
  les pone el actual de la web.
- Fuera: 8470001507983 Reparador Labial tubo 10 ml (isdin.com tiene DOS fichas vivas con
  distinta fórmula y no se puede atar el código a una) · 8470003924801 Nutraisdin Bath
  gel-champú (línea antigua, hoy Babynaturals) · 8429420181021 "loción corporal" (sin foto ni
  nombre) · 8470006896624 Mupirocina (medicamento) · 8470001677013 (sin nombre).

### Avène (eau-thermale-avene.es) — CERRADA (2026-09-09)
Curada desde `product.xml` (149 fichas): 153 productos y 162 códigos (antes 23 y 30).
- **El EAN va en la URL** (`/p/<slug>-<EAN>-<hash>`); el `gtin` del JSON de la página está
  mal (le falta el último dígito), no usarlo. El INCI está en el panel `composition_inci`.
- Avène escribe cada ingrediente como "nombre (común) (INCI puro)", p. ej. "Ricinus Communis
  (Castor) Seed Oil (Ricinus Communis Seed Oil)": se guarda solo el INCI puro.
- El Agua Termal en spray tiene dos ingredientes de verdad (agua termal y nitrógeno): entra
  aunque la lista sea tan corta.
- Fuera: Sunsimed KA y Sunsimed Pigment (productos sanitarios, la ficha no publica INCI).
- Fluido mineral SPF50+, Fluido mineral con color SPF50+ y la Espuma de afeitar MEN tienen
  dos fichas vivas con distinta fórmula (otro envase): se dejan las dos, con "(ref. …)" en
  el nombre para distinguirlas.
Pendientes resueltos: Comedomed SPF30 (3282771001432 = Comedomed+ Fluido intensivo SPF30),
"Cold Cream stick lèvres" (3282770204797 = Bálsamo labial SPF 50+), Lip butter (3282770147261
= Bálsamo hidratación intensa 24h). Siguen fuera por no estar en la web: XeraCalm Aceite
400 ml 3282779405447 · Comedomed 3282770390414 · Ultra Fluid 3282779428897.

### Bioderma — vía incidecoder + foto de Open*Facts (2026-09-09)
bioderma.es NO publica el INCI (ni en la ficha renderizada con navegador, ni en su GraphQL
`/api/graphql`, que devuelve `p_class_phrase_ingredient_reglementaire` vacío en los 108
productos). Se curó por la vía alternativa: 28 productos y 42 códigos (antes 16 y 29).
Método, código a código, sobre los 94 de Open*Facts:
1. Fuera los que no son EAN-13 europeos (3401…/3701…) y los sin foto.
2. Foto de OBF: solo entra el envase actual (marca "Care first · NAOS"). Los "Sans parabens",
   "Cellular Bioprotection", "Skin Protect Complex" son generaciones anteriores y se descartan
   (fueron la mayoría: 26 de 44).
3. INCI de incidecoder. Cuando hay varias versiones del mismo producto, desempata el texto de
   la etiqueta que los usuarios de OBF fotografiaron (`ingredients_text`): se exige que ≥80 %
   de sus ingredientes estén en la versión elegida y que saque 0,25 a la siguiente. Sin texto
   y con varias versiones (Photoderm Brume invisible, Atoderm Crème 500 ml NAOS, toallitas
   Sensibio H2O), fuera. Sensibio H2O AR se queda en 0,67: fuera.
4. Sensibio AR 3401343696245: Mariana lo tenía como AR+ pero la foto de OBF dice "AR" y las
   fórmulas AR/AR+ no se parecen en nada: fuera hasta escanearlo.
Añadidos: Sensibio Defensive · Nodé DS+ · Nodé P · Photoderm Pediatrics Spray y Mineral ·
Hydrabio Mascarilla · Cicabio Lip Repair · Atoderm Gel de Ducha eco-recarga · Atoderm
Intensive Baume 500 ml · Sensibio Gel Moussant (200 y 500 ml) · Photoderm Max Fluide SPF100 ·
Pigmentbio Sensitive Areas. Scripts: `incidecoder.py` (búsqueda + lista completa) y
`bio_pick.py` (desempate con OBF), reutilizables para Sesderma y otras.

### Eucerin (eucerin.es) — CERRADA (2026-09-09)
Curada desde el sitemap: 124 productos y 137 códigos (antes 13 y 20).
- INCI: array ordenado `ingredients[].IngredientTitle.value` dentro del JSON de la página.
  Eucerin traduce al español unos pocos ingredientes clave (Glicerina, Pantenol, Carnitina,
  Creatina, Niacinamida, Ácido glicirretínico/láctico/salicílico/glicólico, "Aceite de semilla
  de ricino communis"), que se devuelven a INCI con una tabla; y arrastra erratas
  ("Arginine HCI", "Titanium Dioxide (nano)", "Laureth-9,4-t-Butylcyclohexanol" pegados).
- **El EAN no está en la ficha del propio producto**, solo en los teasers que lo enlazan desde
  otras páginas (`data-tracking-product-id` + `href`). Se recolectan de todo el sitio y luego
  se cruzan. Así salieron 132 códigos; 4 fichas se quedaron fuera porque ningún teaser las
  enlaza (Aquaphor 220 g, Probiom8, pH5 Loción Ligera, Sun Fluid Sensitive Protect).
Los 9 códigos que quedaban pendientes de esta marca **siguen fuera**: la web cubre ya esos
productos pero con SU propio EAN (otro formato), y no hay forma de confirmar que el código
antiguo sea de la misma fórmula. Son 4005800309854, 4005800264887, 4005800027932,
4005800102363, 4005800066382, 4005800287510, 4005800631702, 9005800352756 y 4005800193705.

### Nivea (nivea.es) — CERRADA (2026-09-09)
Marca entera desde el sitemap: 233 productos y 235 códigos (rostro, cuerpo, sol, desodorantes,
cabello, hombre, niños). Ficha: `"gtin13"`/`"ean"` en el JSON de la página (y el EAN también
va en la URL), INCI en el bloque "Incluye", nombre en el h1.
- 12 minis/formatos de viaje fuera: su URL lleva un código interno corto, no un EAN-13.
- 4 fichas sin INCI (packs y dos sérums), fuera.
- El h1 no distingue las versiones NIVEA MEN de las de mujer (Dry Fresh, Protect & Care):
  se separan por el slug y se anota "(NIVEA MEN)".

### Sesderma (sesderma.com) — NO PUBLICA EL INCI (2026-09-09)
Salesforce Commerce Cloud. Renderizada con navegador, la ficha (p. ej. Bodyses) solo trae
descripción, beneficios y modo de empleo: ni INCI, ni EAN (solo el SKU interno). Open*Facts
tiene 2 códigos. Por la regla 2-bis la marca se queda vacía; si alguna vez interesa, la vía
sería incidecoder producto a producto.

### Deliplus (Mercadona) — CERRADA hasta donde llega OBF (2026-09-10)
**Ampliada el 2026-10-09 con la foto de la etiqueta de tienda.mercadona.es: 246 productos. Ver "Mercadona (tienda.mercadona.es)".**
Resultado: **15 productos y 15 códigos**, de 532 códigos de Deliplus en Open Beauty Facts.
Lo que se comprobó, por orden:
1. **tienda.mercadona.es** — la API JSON funciona sin código postal (`?lang=es&wh=vlc1`):
   `/api/categories/` (árbol), `/api/categories/<id>/` (productos de la subcategoría) y
   `/api/products/<id>/`. La ficha trae **EAN-13, nombre oficial y fotos, pero NO el INCI en
   texto**: `nutrition_information.ingredients` viene vacío en las 646 fichas de cosmética,
   higiene, maquillaje y bebé (categorías 20, 21, 22, 24 y 23). El INCI solo está en la foto
   del envase, y de una foto no se transcribe. Aun así, Mercadona vale como **validador de
   códigos**: solo se acepta un código de OBF si está en el catálogo vivo de Mercadona
   (producto a la venta hoy, nombre oficial). Script: `mercadona.py`.
2. **Open Beauty Facts** — `tag_0=deliplus` (479) + `search_terms=deliplus` (132 más) = 532
   códigos. Solo **147** siguen en el catálogo vivo de Mercadona; el resto son referencias
   descatalogadas. De esos 147, **89 no tienen INCI transcrito** (muchos tienen solo la foto de
   la etiqueta) y de los 58 restantes la transcripción es de calidad OCR: 18 con basura
   ("Lote", "www.mercadona.com RECICLA", "Utilícese preferentemente…"), 17 que no son un INCI,
   y varias con comas perdidas o tramos garbleados. Quedaron 15 listas completas y limpias
   (tres con una coma perdida o una errata evidente, corregidas: "Coco-Glucoside Cocamidopropyl
   Betaine", "Polyquarternium", "Tocopheryl Acetate Citric Acid"). Script: `gen_deliplus.py`.
3. **incidecoder** tiene unas 30 fichas de Deliplus subidas por usuarios; sirvió para el sérum
   de Ácido Hialurónico y Ceramidas (lista limpia, 0,82 con la de OBF).
Entran: Agua de peinado Aqua Styling · Champú Hydra hyaluronic · Champú Natural · Champú Zero ·
Champú protección y brillo · Crema para pies 10 % urea · Desodorantes aqua, power, seda y
pies fresh & dry · Gel de higiene íntima hidratante · Jabón de manos dermoprotector y su
recarga · Toallitas íntimas · Sérum Ácido Hialurónico y Ceramidas.
**Cómo hacer crecer Deliplus**: hay 646 fichas de Mercadona con EAN y nombre oficial ya
descargadas (`mc_det.json`); lo que falta es el INCI. La vía realista es que las usuarias
fotografíen la etiqueta desde la app (OCR) o que se transcriba a mano de la foto de OBF
(`image_ingredients_url`, 89 productos la tienen) — eso ya sería trabajo de persona, no de
script, porque una foto no se transcribe automáticamente sin revisarla.
### Cien (Lidl) — CERRADA hasta donde llega OBF (2026-09-10)
Resultado: **26 productos y 26 códigos** (22 de OBF + 4 con INCI oficial de lidl.de). Recuento del embudo de OBF:
- Open Beauty Facts: `tag_0=cien` 237 + `search_terms=cien` → 366 códigos; con `brands` que
  contiene "cien" (palabra de verdad, no "cien" suelto en el nombre): 344; **EAN-13 reales**
  (fuera los 118 que empiezan por `20…`, código interno de tienda): 214.
- Con INCI transcrito en OBF: 87 de 214. De esos, la criba: 18 con basura de envase, 10 que
  no son un INCI, 9 sin nombre, ~10 con encabezados en varios idiomas ("/Sestavine:/Sastojci:").
- **Criba de erratas de OCR** (nueva, `vocab.py`): cada ingrediente se contrasta con el
  vocabulario de los 1.076 productos ya curados (1.621 nombres). Si un ingrediente no está y
  se parece ≥ 0,88 a uno conocido ("Glyceny Oleate", "Hydrobenzoyl", "arfum", "shea bitter",
  "Seed Dil"…), es una errata y **el producto se descarta**, no se arregla a ojo. Si no está
  pero es un INCI real (Sodium Silicate, Polyglyceryl-3 Caprylate, Citrus Aurantium Amara
  Flower Water…), vale. Así cayeron 17 de los 39 que habían pasado el resto de filtros.
- Solo se han quitado asteriscos y notas al pie ("*Ingrédients issus de l'Agriculture
  Biologique", "**sauf bouchon"); eso es formato, no reconstrucción.
- Nombres: OBF los trae en francés/alemán/italiano (Cien se vende en toda Europa con el mismo
  EAN); se han puesto en español a mano. La cantidad es la de OBF.
- **lidl.es no sirve de validador**: su API de búsqueda (`/q/api/query/<término>` con
  `Accept: application/mindshift.search+json;version=2`) sí devuelve EAN y nombre oficial,
  pero la tienda online solo lista los aparatos CIEN BEAUTY (secadores, afeitadoras, 28
  artículos), ninguna cosmética de tienda. No se puede saber qué Cien está a la venta hoy.
- **lidl.de SÍ publica el INCI oficial** de la poca cosmética Cien que vende online (misma
  API con `locale=de_DE&assortment=DE`; la ficha lleva la lista completa en un `<p>` dentro
  de `content-tabs__tab`). El EAN es el mismo en toda Europa, así que vale para España. Hoy
  solo lista 4 (Cien Sun leche SPF30/SPF50, Kids crema y Kids spray SPF50): entran con INCI
  oficial. Conviene repetir la búsqueda en temporada (la oferta online cambia). lidl.fr, .it
  y .pt no listan cosmética Cien.
Entran: antitranspirantes Extra Dry (roll-on mujer y hombre, spray hombre), Comfort Fresh,
desodorantes roll-on, espuma de afeitar Sensitive, geles de ducha (Sensitive, almendra,
argán y flor de naranjo, aloe vera, 400 ml, sólido), champú y gel melocotón-albaricoque,
champú hombre, jabón de manos Gentle & Pure, limpiador facial hidratante, crema de manos aloe
Bio, crema de día VitalBeauty, crema corporal hidratante, mascarilla capilar regeneradora y
crema solar Active SPF30. Scripts: `gen_cien.py`, `vocab.py`, `final_cien.py`.

### Neutrogena (neutrogena.es) — cerrada 2026-09-10: 50 productos, 56 códigos
**CORRECCIÓN 2026-09-11 · las cremas de manos Fórmula Noruega tienen mal los códigos.**
Mariana escaneó su tubo de la **Concentrada Con Perfume (4012273123009)** y la etiqueta real
lleva **Methylparaben y Propylparaben**; el INCI que le habíamos puesto es el de la fórmula
ACTUAL de neutrogena.es, sin parabenos (Ethylhexylglycerin + Caprylyl Glycol). O sea que a un
tubo de la fórmula ANTIGUA se le pegó la lista de la nueva.
Causa: estas cuatro cremas la web las publica con la lista **traducida al español**, así que el
INCI se reconstruyó cruzando con etiquetas de OBF de otros tamaños **emparejando por nombre, no
código a código**. Y OBF guarda para estos mismos nombres la fórmula antigua con parabenos.
El código delataba el problema: `4012273123009` empieza por `40` (Alemania) mientras el resto
de la gama es `357466…`. **Ya se ha quitado del catálogo** (la entrada se queda sin código,
como el Cicaplast Labios de LRP: sigue siendo buscable por nombre con la fórmula actual).
**Revisión 2026-09-11, código a código contra la FOTO de la etiqueta en OBF (no por nombre):**
- Concentrada Sin Perfume: **8002110383709** (tubo UK/IE de 50 ml, 2022, fabricado en Val de
  Reuil; el prefijo `800…` es de Johnson & Johnson Italia), **3574661685977** (50 ml DE/FR/NL,
  2022) y **3574661685960** (75 ml, 2024). Las tres etiquetas llevan la lista actual con
  Ethylhexylglycerin + Caprylyl Glycol, código de fórmula [PR-0003658], **sin parabenos**, y
  coinciden ingrediente a ingrediente con el INCI del catálogo. Se quedan.
- Rápida Absorción: **3574660239829** (75 ml, etiqueta finlandesa) y **3574661687018** (75 ml
  DE): lista actual [PR-0003707], sin parabenos, idéntica al catálogo. Se quedan.
  **3574660239805** es el EAN que publica la propia ficha de neutrogena.es (no viene de OBF).
- Manos y Uñas **3574660342352** y Anti-Edad SPF20 **3574661210933**: EAN de la propia ficha
  de neutrogena.es, no de OBF; OBF no tiene ficha de ninguno de los dos.
- Concentrada Con Perfume: sin código (el único que tenía, 4012273123009, era de la fórmula
  antigua con parabenos y ya se quitó). Buscable por nombre.
Resultado: **no sale ningún código más**. Lección para el flujo: cuando el INCI se reconstruya
desde OBF, emparejar por INCI idéntico con la etiqueta (texto o foto) del MISMO código, nunca
por nombre; es lo que se hizo después en Sanex y Colgate.
Marca de Kenvue. **neutrogena.es publica EAN-13 e INCI en texto**, así que la marca sale
entera de la web y OBF queda para confirmar tamaños. Cómo va la ficha (Next.js/Contentful):
- Sitemap `/sitemap.xml` (201 URL). Las fichas **no siguen una sola ruta**: la mayoría van en
  `/productos-*/<gama>/<slug>`, pero los solares Ultra Sheer cuelgan de `/proteccion-solar/`,
  y hay fichas sueltas en `/cuerpo/…`, `/rostro/…` y `/lineas-de-productos/…`. No filtrar
  por ruta: descargar todo lo que no sea artículo de consejos y quedarse con lo que traiga EAN
  (52 fichas con EAN; el resto son páginas de gama o FAQ).
- **EAN** en el widget de compra: `data-mm-ids="<EAN>,0<EAN>"` (en Ultra Sheer, sin la coma;
  también en el JSON-LD como `"gtin":"0<EAN>"` con el 0 delante, que hay que quitar).
- **INCI** en `<div data-sb-field-path="product.ingredients">`: normalmente un `<p>` con
  comas, pero Collagen Bank e Hydro Boost crema/contorno traen **un `<p>` por ingrediente**, el
  sérum de niacinamida una lista `<li>` tras "Los ingredientes del … son:", y las fichas nuevas
  (Ultra Gentle, Hydro Boost SPF50) un `<p class="rich-text">` suelto. Llevan pegado el código
  interno de fórmula (`[PR-017060]`, `FPT0793`), que se quita pero **sirve para identificar
  tamaños en OBF**: si la etiqueta de OBF trae el mismo PR-, es la misma fórmula.
- Erratas de la web corregidas contra el vocabulario: `C12-15 Alky Benzoate`, `Tocophero`,
  `Glycreryl Stearate SE`.
Qué se quedó fuera y por qué:
- **Bálsamo Reparación Inmediata Nariz y Labios** (3574660602609): la web acaba la lista en
  `CI 7789` (colorante truncado) y no hay etiqueta en OBF ni ficha en incidecoder → lista
  incompleta, regla 2.
- **Clear & Defend+ Parches** (3574661889085): hidrocoloide, la web no publica ingredientes.
- Las **cuatro cremas de manos Fórmula Noruega** la web las publica con la lista **traducida
  al español** ("Glicerina, Alcohol Cetearílico…"). Entraron con el INCI en inglés porque las
  etiquetas de OBF de los otros tamaños (3574661685977 sin perfume, 3574660239829 rápida
  absorción) coinciden término a término y en el mismo orden; las dos hermanas (con perfume,
  manos y uñas) se pasaron con esa misma correspondencia. Ojo: OBF guarda para esos mismos
  nombres la **fórmula antigua con parabenos/fenoxietanol**, que no es la actual.
- De los 171 códigos de OBF (107 empiezan por `3`, 47 por `0`, 11 por `7`) solo entraron los
  que casan con una ficha actual por código PR- o por lista idéntica (crema de pies ultra
  hidratante 100 ml, limpiador Hydro Boost, cremas de manos). El resto son EE. UU. (`0…`),
  Brasil (`789…`) o gamas ya no publicadas (Visibly Clear, Deep Clean, Nordic Berry, Hydro
  Boost Aqua-Gel de fórmula antigua): regla 3, no entran.
Scripts: `neutrogena.py` (parseo de fichas), `gen_neutrogena.py` (nombres en español y
erratas), `obf_inci.py`, `vocab.py`.

### Dove (dove.com/es) — cerrada 2026-09-10: 22 productos, 28 códigos (de 74 con EAN en la web)
Marca de Unilever. **dove.com/es publica el EAN de todo, pero el INCI solo en una de cada tres
fichas**, y parte de esas listas son fórmulas antiguas. Cómo va la web (AEM de Unilever):
- Akamai devuelve 403 al `curl` pelado: hay que mandar cabeceras de navegador completas
  (`dvcurl.sh`: User-Agent, Accept, Accept-Language, sec-ch-ua, Sec-Fetch-*).
- El `sitemap.xml` solo trae categorías. Las fichas se sacan del listado de `/es/products.html`
  (64 fichas, `data-list-count`), que pagina con el id del componente:
  `<ruta data-productlist-path>?page=productlist-c9e3a36c89~2`, `~3`… (sin el id devuelve vacío).
- Ficha `/es/p/<slug>.html/<GTIN-14>`. El EAN va en la URL y en `data-productvariants`, un JSON
  con **todas las variantes** (tamaños y aromas), cada una con su código, tamaño e
  `ingredientStatement`. Quitar los ceros a la izquierda del GTIN-14: quedan EAN-13 o, en
  roll-on y crema, **EAN-8 auténticos de Unilever** (59095842, 80466437…), que sí entran.
- El acordeón "Ingredientes" del HTML es solo una plantilla (`##…ingredientStatement@@`): si
  el JSON no trae la lista, la ficha no la tiene. 74 códigos con EAN, **23 con INCI**.
Criterios que decidieron qué entra:
- **INCI de la web** solo si es la fórmula vigente: cinco listas de la web (Men+Care aerosol y
  roll-on, crema 50 ml) traen **Butylphenyl Methylpropional** (prohibido en la UE desde 2022)
  o **HICC** (2021): fórmulas antiguas, no entran. Ese filtro (`PROHIBIDO` en `gen_dove.py`)
  vale para cualquier marca: un prohibido en la lista delata una ficha sin actualizar.
- **INCI de OBF solo por el mismo código** (nunca por nombre, por la trampa de fórmula distinta
  por país) y solo si la etiqueta está limpia: gel Nutritivo, gel Hidratación Profunda,
  roll-on Original, jabón en pastilla y autobronceadora medio-oscuro. Cuando la web agrupa
  tamaños del mismo aroma bajo una ficha, la lista de un tamaño vale para los demás (regla 4).
- Fuera: crema de manos Aguacate (la web parte "Calendula, Officinalis Flower" y duplica
  Propylparaben: lista no fiable) y 46 códigos sin INCI en ningún sitio (aerosoles, roll-on
  0 % aluminio, casi todos los geles de ducha): regla 2-bis.
- `wiop.unilever.es` ("What's in our products") existe pero solo cubre hogar (Mimosín, Skip,
  Cif, Domestos). Primor publica el EAN pero no la lista. incibeauty está tras Cloudflare.
  Los códigos de OBF con `en:spain` que no están en la web son latinoamericanos o sin INCI.
Scripts: `dvcurl.sh`, `dove.py` (fichas → `dove_db.json`), `gen_dove.py`, `obf2.py` (OBF con
reintentos), `obf_inci.py`.

## PRODUCTOS DE LIMPIEZA: se curan distinto que la cosmética
Categoría nueva (pedida por Mariana, 2026-09-10). Antes de empezar, lo que cambia:

**1. La etiqueta NO lleva lista de ingredientes.** Un detergente declara *rangos por familia*
("5-15% tensioactivos aniónicos, <5% tensioactivos no iónicos, perfume, Limonene"). Eso NO
sirve para el catálogo: no dice qué conservante ni qué tensioactivo lleva. **No meter nunca
esos rangos en el campo `inci`.**

**2. La lista completa sí existe y es obligatoria.** El Reglamento (CE) 648/2004 de detergentes
(Anexo VII) obliga al fabricante a publicar en una web la **ficha de datos de ingredientes**
con la lista completa. Esa web es la fuente buena, el equivalente al INCI de la cosmética.
El envase suele llevar la URL. Ahí es donde hay que ir: **si una marca no la publica de forma
usable, se queda fuera igual que Sesderma** (regla 2-bis, sin cambios).

**3. Los códigos salen de Open Products Facts**, no de Open Beauty Facts. La app ya consulta
las tres bases (`fetchBrandProducts` en `src/services/products.js`), así que las fotos vienen
solas al importar. La cobertura es más floja que en cosmética: contar con menos códigos.

**4. Merece la pena, y está comprobado.** De los 206 disruptores que detecta Nura, 34 son de
categoría Hogar, y entre ellos están justo los que aparecen en estas fichas: MIT, MCI, BIT y
OIT (isotiazolinonas), cloruro de benzalconio, DDAC, nonilfenol y alquilfenoles etoxilados,
2-butoxietanol, fenoxietanol y los tensioactivos etoxilados. Un detergente escaneado da
resultado de verdad, no un "todo bien" vacío.

**5. El campo `inci` se usa igual** aunque técnicamente no sea un INCI: es el texto de
ingredientes que lee el detector. Nombres en español, como siempre.

### Fairy (P&G) — cerrada 2026-09-10: 6 productos, 11 códigos (de 71 variantes con lista completa)
**P&G publica la ficha del Anexo VII de forma usable y se recorre entera.** Lo que falla es el
emparejamiento con el código, no la lista. Cómo está montado:
- **info-pg.com** es la web del Reglamento 648/2004 para toda Europa. Es una app Next.js con
  selectores país → marca → formato, y los datos salen de **Contentful** (espacio
  `damp14uglyq4`, clave pública de lectura en el propio JavaScript; `cf.py`). Consultas:
  `brandSelector` (`fields.countryId=11` = España), `prodFormSelector` (marca + país),
  `productDetails` (país + formato: `variants`, `paNumber`, `ipms`) e `ingredients`
  (`fields.paNumber` → `ingredientNames`, la lista completa y ordenada). El `sitemap.xml`
  apunta a un host de desarrollo y no lista fichas: no sirve.
- Para España: 20 marcas de P&G, 354 fichas; Fairy tiene 71 variantes en 6 formatos
  (a mano 544, máquina 498, gel 1023, abrillantador 1392, Professional 1573/1661), 62 fórmulas
  distintas (`fairy_pg.json`). **La misma consulta vale para Ariel (50), Don Limpio (140),
  Lenor (218), Ambi Pur (789), Febreze (188)…**: `cf.get({'content_type':'productDetails',
  'fields.countryId':11,...})` y filtrar por `prodFormId` de la marca.
- La lista trae nombres químicos largos con comas dentro ("Alcohols, C9-11-branched and
  linear, ethoxylated"); se quitan las comas internas porque la app trocea por comas.
  "Colorant" y "PARFUM" se dejan como "Colorante" y "Parfum".
**El problema: la ficha no lleva EAN y el envase no lleva la clave de la ficha.** En la foto
del envase (OPF) sale un código de 8 cifras junto al código de barras (90590462, 90794278…),
pero **no coincide** ni con el `paNumber` ni con el `ipms` de Contentful. Así que el
emparejamiento es solo por el **nombre exacto del envase** (leído en la foto de OPF) contra el
nombre de la variante de P&G, y P&G lista **varias fichas con nombres casi iguales** para el
mismo producto comercial: "Original", "Ultra Original", "Ultra Poder Original"; "Lemon",
"Ultra Lemon", "Limón", "Limón / Limão", "Maxi Poder - Limón"; tres fichas distintas para las
cápsulas "Original All in One con aroma a limón". Si el envase casa con una sola ficha, entra;
si caben dos, no (regla de las dos fórmulas).
- Entran (a mano): Ultra Poder Original, Ultra Poder Más Rápido, Ultra Original (4 tamaños),
  Maxi Poder, Limpieza & Cuidado Aloe Vera y Pepino (ficha `91228936007`, cuyo nombre es
  el del envase; la `…004` es otra revisión), Limpieza & Cuidado Rosa y Satén.
- Fuera: cápsulas Todo en Uno y Original All in One (dos y tres fichas posibles), Poder 3 en 1
  (dos listas distintas bajo dos formatos), Fairy Professional 5 L ("Original" no existe en
  la ficha: solo Regular/Classico), Fairy Ultra sin subnombre legible, y el Ultra Lemon con
  envase portugués. OPF solo tiene 15 códigos con `en:spain` de 113 (el resto UK, DE, FR).
- Etiquetas viejas (fotos de 2019-2020) declaran Methylisothiazolinone; las fichas actuales
  de esos mismos productos ya no la llevan (Benzisothiazolinone + Phenoxyethanol): se usa la
  ficha vigente, como manda la regla 2.
Scripts: `cf.py` (Contentful), `opf2.py`/`opf_inci.py` (Open Products Facts), `gen_fairy.py`.

### Sanytol (AC Marca) — cerrada 2026-09-10: 4 productos, 5 códigos (de 36 fichas en sanytol.es)
**AC Marca sí publica la lista completa del Anexo VII, pero no en España.** Lo que hay:
- **sanytol.es** (WordPress, `page-sitemap.xml`, 36 fichas): nombre, formato y aroma, pero ni
  ingredientes ni Anexo VII. **El EAN va en el nombre del archivo de la imagen principal**
  (`og:image` → `…/8411660170231-SANYTOL-…png`); 11 fichas lo traen. Ojo: las imágenes de
  "productos relacionados" arrastran otros EAN, hay que quedarse solo con la principal.
- **sanytol.pt** enlaza "Composição do produto" a **info.grupoacmarca.com** →
  `reach.grupoacmarca.com/public/v2`, el portal REACH/Anexo VII de AC Marca (solo http). La
  **lista** de productos es pública (`/public/v2/ajax?marca=SANYTOL`: 175 entradas con su
  código interno, `sy/sanytol_list.json`), pero la **ficha de ingredientes pide cuenta de
  usuario** (`/productos/<id>` → login). No se ha creado cuenta: es una decisión de Mariana.
- **sanytol.fr/composition-des-produits/** publica 49 PDF "FIC public" (fiche des ingrédients
  du consommateur, Anexo VII, fabricante GRUPO AC MARCA, L'Hospitalet) con el **código de
  fórmula** de AC Marca. Ese código es el mismo que usa el portal español: la ficha
  "Cuisine Dégraissant PURE" lleva `9433639396`, que en el portal es "SANYTOL DESINFECTANTE
  QUITAGRASAS LIMON"; "Salle de Bain PURE" lleva `9433639397` = "DESINFECTANTE LIMPIADOR
  BAÑOS EUCALIPTUS"; "Multi-usages Eucalyptus PURE" cubre `33630000…33630400` = base de
  `9433630000-M` (multiusos) y `9433630000-B` (botella limpiahogar). **Solo entra un producto
  cuando el código de la ficha francesa coincide con el del producto español**; el nombre
  parecido no basta.
- Entran: Multiusos Eucaliptus (pistola + recarga), Suelos y Superficies Eucaliptus (botella),
  Baños Eucaliptus, Quitagrasas Limón. Las listas son cortas (7-8 nombres: DDAC como activa,
  isopropanol, etanolamina, ácido málico, tensioactivo etoxilado, perfume) y el detector ya
  reconoce el cloruro de didecildimetilamonio.
- Fuera: sprays Hogar y Tejidos Menta y Algodón (la ficha francesa es de los códigos
  `33639415`/`33639465` y el producto español es `…416`/`…466`: código distinto, no se asume
  la misma fórmula); Multiusos Manzana y Suelos Limón (dos entradas posibles en el portal y
  ninguna ficha con su código); toallitas, geles de manos, colada, quitamanchas y
  limpialavadoras (sin EAN en sanytol.es ni en OPF). OPF solo tiene 32 códigos de Sanytol y
  27 son franceses (`30…`): aquí el EAN vino de la propia web.
- Cómo seguir si Mariana quiere más: pedir cuenta en reach.grupoacmarca.com (formulario
  público "Solicitar una nueva cuenta"); con ella la ficha de cada código español se lee
  directa y valdría también para Norit, Alex, Denenes y Ecran, que están en el mismo portal.
Scripts: `dvcurl.sh`, `sy/` (fichas, PDF y listas), `gen_sanytol.py`.

### L'Oréal Paris (loreal-paris.es) — cerrada 2026-09-10: 250 productos, 511 códigos
**Sale entera de la web, con EAN + INCI oficiales**, pero con marcado propio (no es el de
Garnier ni el de Vichy):
- `sitemap.xml` con 2075 URL sin distinguir fichas de artículos: se bajan todas (`lp/get.sh`,
  4 en paralelo, ~40 min) y es ficha la que trae un JSON-LD `Product`. **Las páginas de tono
  NO están en el sitemap**: cada ficha lleva `<oap-product-variant-selector :variants='[…]'>`
  con `{value, url, ean, name}` por tono, y hay que bajar esas URL en pasadas sucesivas hasta
  que no aparezcan nuevas (tres pasadas: 2075 → 2501 páginas, 734 fichas con código).
- **EAN**: `gtin13` del JSON-LD (a veces GTIN-14 con ceros delante: quitarlos). Los `30…` de
  8 cifras son **EAN-8 franceses de L'Oréal** (máscaras, eyeliners), auténticos: entran.
- **INCI**: `additionalProperty[name="Ingredients"].value`, precedido del código F.I.L.
  ("G974712 - INGREDIENTS:") y seguido de la nota legal; sinónimos con barra ("Aqua / Water",
  "CI 77891 / Titanium Dioxide": se toma el primero); "[+/- puede contener: …]" se conserva
  como colorantes. Erratas de la web corregidas contra el vocabulario (`TYPOS_LP` en
  `lp_parse.py`: "Cocamidopropul", "Sodium Citrat E", "Catyl Alcohol", "PEG, 30"…).
- **Tonos** (regla 4): los tonos de una ficha con el **mismo INCI** van en una entrada con
  todos sus códigos (Accord Parfait base 26 tonos, Cushion 17, Laque Resistance 13…); si el
  INCI cambia entre tonos, entradas separadas con los tonos en el nombre (Color Riche, Labial
  Infalible 24H, Le Shadow Stick, More Than Concealer…). El nombre base es el prefijo común
  de los nombres de los tonos cortado en el número de tono. Tamaños con INCI idéntico y
  nombre parecido se funden.
Fuera y por qué:
- **Tintes y coloración**: de 128 fichas, **13 traen la caja entera** (marcadores de revelador
  —Hydrogen Peroxide, Phosphoric Acid— y de crema de color —Resorcinol, p-Phenylenediamine,
  m-Aminophenol— juntos, cosa imposible en un solo bote): Age Perfect Nudes (5) y Retoca
  Raíces (6) con los componentes etiquetados en el propio texto ("1252400 K - CREMA
  COLORANTE: … (F.I.L. x). 1152439 - CREMA REVELADORA: …"), y Universal Nudes (2) con los
  componentes separados por "Value2:", "Value3:" sin etiqueta (se etiquetan por marcadores).
  Entran con el formato de componentes de Garnier ("Crema Colorante: … · Crema Reveladora:
  …"). Las otras **115 publican un solo bote** (34 solo revelador, 21 solo crema de color,
  45 solo acondicionador, 12 sin marcadores, 3 vacías), con un único código F.I.L.: no hay
  lista escondida, y no entran (regla de Mariana). Los tintes de cejas Brow Color traen
  "SIN AMONIACO" en vez de lista.
- Ojo con "Value2:"/"Value3:" en fichas normales: son **versiones repetidas de la misma lista**
  (con o sin "/ EAU", con o sin [NANO]); si tras limpiar quedan idénticas se toma una, y si
  son **fórmulas distintas** sin decir cuál va (Clásico contorno de ojos, Le Shadow Stick 290
  y 125, Crema Embellecedora), el producto no entra (5 fichas).
- 96 fichas **sin lista** en la web (Bright Reveal, Clásico, Filler, Glycolic Gloss, varias
  máscaras…): el campo "Ingredients" viene vacío o con texto de marketing.
- 3 listas **traducidas al español** (base en polvo Infalible, sérum Vitamina C…) y 3 con un
  nombre roto ("Alumi", "Sorbate" suelto): fuera, como en Neutrogena.
Scripts: `lp/get.sh`, `lp_parse.py`, `lp_agg.py` (fichas → `lp/db.json` + URL de tonos que
faltan), `gen_lp.py` (agrupación y nombres). OBF no hizo falta.

**Elvive, revisión 2026-09-11 (pedida por Mariana).** La gama SÍ estaba en el catálogo desde el
cierre (54 productos, 67 códigos: Total Repair 5, Color Vive, Hidra Hialurónico, Bond Repair,
Glycolic Gloss, Aceite Extraordinario, Dream Long, Full Resist, Collagen Lifter, Growth Booster,
Violeta), pero **la web publica esos nombres sin la palabra "Elvive"** ("Total Repair 5 Champú
Reparador…"), así que buscando "Elvive" solo salían 5. Arreglado: las 48 entradas de cuidado
capilar llevan ahora "Elvive <gama>" delante. De las 72 fichas Elvive de la web, 20 se habían
caído; se recuperan 8 códigos con fuente fiable y el resto se queda fuera:
- **Con lista traducida en la web y lista INCI en incidecoder que coincide 1:1 al traducirla**
  (es la comprobación que faltó en las cremas de manos de Neutrogena): Bond Repair Champú
  (3600524074685) e Hidra Hialurónico Champú 400 ml (3600524029968).
- **Foto de la etiqueta en OBF del mismo código**, envase ES/PT, código de fórmula 1199633 A:
  Aceite Extraordinario Aceite tratamiento de uso universal 100 ml (3600522215455).
- Lista INCI de la propia web con erratas obvias corregidas ("AMMONIUM· LAURYL SULFATE" partido,
  "COCAMIDOPROPUL", "Potassium, Sorbate"): Color Vive Más que un Champú (3600523970087). La
  Dream Long Más que un Champú (3600523969913) tiene un token fusionado no resoluble ("Sodium
  Hydroxycitronellal") y se queda fuera.
- Lista INCI de la web que el parser había marcado como traducida por la nota de marketing que
  la sigue: Dream Long Mascarilla Rapid Reviver (3600523709823).
- Tamaños de la misma ficha (mismo nombre en la web, solo cambia el ml) sumados a la entrada que
  ya tenía la lista: Glycolic Gloss Champú Boost de Brillo 250 y 300 ml, Acondicionador 300 ml.
Fuera por la regla 2-bis (la web solo trae marketing o una lista traducida sin nada con que
contrastarla; OBF no tiene ni texto ni foto; incidecoder no tiene la ficha o no se puede
comprobar): Full Resist Men champú, Crema Stop Rotura y Power Mask; Violeta Mascarilla
Intensiva; Aceite Extraordinario Color Vive; Glycolic Gloss champú/acondicionador/sérum "Con
Ácido Glicólico" y Tratamiento 5 Min; Hialurónico Pure champú y sérum. Script: `fix_elvive.py`.

### Maybelline New York (maybelline.es) — cerrada 2026-09-10: 81 productos, 455 códigos
Sale entera de la web con los scripts de L'Oréal Paris, con dos diferencias de marcado:
- `sitemap.xml` (758 URL) solo lista **113 fichas**; el resto de fichas de producto se
  recogen de los enlaces `/todos-los-productos/<gama>/<tipo>/<slug>` de las páginas de
  categoría (segunda pasada: 744 páginas, 101 fichas con código).
- **Los tonos van todos en la misma ficha**, sin página propia: `<input
  class="shade-selector__input" data-variant-ean="…" data-name="…">` por tono, y **una sola
  lista de ingredientes por ficha** con los colorantes en "[+/- puede contener]". Así que
  cada ficha es una entrada con todos los EAN de sus tonos (Super Stay Matte Ink 44, Tattoo
  Studio 26, Fit Me Mate 24, Vinyl Ink 22…). Nombre en `<span class="product__header-name">`
  (el JSON-LD trae solo la gama, "FIT ME®").
- La nota legal va **delante** de la lista (en L'Oréal Paris iba detrás), la lista a veces sin
  "INGREDIENTS:" y separada por "●"; el "puede contener" aparece también en francés sin
  corchete ("/PEUT CONTENIR"). Todo eso está en `lp_parse.py` (`NOTA`, viñetas antes de las
  barras de sinónimos) y vale para las dos webs.
- **114 EAN-8 `30…`** (máscaras, eyeliners, gloss): los franceses auténticos, entran.
Fuera: 10 fichas sin lista (calendario de adviento, dos primers, Master Fix, dos Lash
Sensational, paleta Burgundy Bar…), 1 traducida al español (Sky High Green Altitude) y 6
códigos de EE. UU. (`41554…`, UPC de 12 cifras). Scripts: `mb/get.sh`, `mb_parse.py`,
`mb_gen.py`. Detrás, en el mismo grupo y con la misma plataforma: **NYX Professional
Makeup** y **Essie**.

### Eroski — cerrada 2026-09-10: 5 productos, 5 códigos (fuente OBF; la tienda da INCI pero no EAN)
**Comprobado con Mariana desde su navegador** (el dominio entero responde a las máquinas con
el desafío "Comprobando tu navegador" de Google Cloud Armor, un reCAPTCHA interactivo que ni
Chromium headless pasa; ni la Wayback Machine ni Common Crawl son alcanzables desde el proxy;
la web corporativa `www.eroski.es` no tiene catálogo):
- La ficha de `supermercado.eroski.es/es/productdetail/<id>-<slug>/` **sí publica los
  ingredientes en texto**, en `<div class="feature feature-text-ingredients"><span
  class="title">Ingredientes</span><p class="text">…</p>`, montada en el servidor (Tapestry),
  sin API JSON detrás. Para limpieza da la lista real ("Vinagre de alcohol 8%"), no rangos.
- **No publica el EAN**: el único identificador es el interno de la tienda (`25622853`, que
  también nombra las fotos); no hay ningún número de 13 cifras en la página. Es el caso
  inverso de Mercadona (EAN sin INCI).
- **Higiene y cosmética: la ficha NO trae ingredientes.** Comprobado con un script en la
  consola de Chrome de Mariana sobre 42 fichas de gel de ducha (Eroski Basic, Sanex,
  Palmolive): "Características" solo da fabricante y dirección. El bloque "Ingredientes" solo
  aparece en limpieza (vinagre). Las fotos de ficha son miniaturas de 200 px; el código de
  barras de la foto trasera no se lee a ese tamaño (hay una versión grande, `_2_x.jpg`, sin
  probar). **Eroski queda aparcada por decisión de Mariana (2026-09-10)**: la tienda no sirve
  para higiene y el circuito de fotos no compensa. Solo entraría algo por "Buscados" + OBF.
- **El buscador de la tienda acepta un EAN** y devuelve su ficha (probado con 8480010184396 →
  crema de manos Belle). Cada código que se consiga por otro lado se resuelve a su lista en
  un minuto, desde un navegador normal.
Circuito para ir llenando Eroski (no hay forma de sacar la gama entera de golpe):
1. Los códigos llegan de la pestaña **"Buscados"** de la app (escaneos sin resultado, con el
   nombre de Open*Facts si lo hay) o de fotos del código de barras en tienda.
2. Mariana teclea el EAN en el buscador de la tienda y pega aquí el bloque "Características"
   de la ficha, con el código delante.
3. Se limpia, se pasa la criba por vocabulario (`vocab.py`) y se sube.
Lo que hay: 10 códigos en OBF/OPF (`tag_0=eroski` + `search_terms=eroski`), 6 con lista;
entraron los 5 que pasan la criba (crema de manos reparadora y Natural de **Belle**, la línea
de cosmética de Eroski; Belle Men; jabón líquido Basic Dermo; gel íntimo), con tres erratas
de coma corregidas por inequívocas. Los otros 5 (8480010168426, 8480010185195,
8480010191110, 8480010198249, 8480010195552) **ya no existen en la tienda**: descatalogados,
fuera (regla 3). En Open Food Facts hay cientos de Eroski, pero es alimentación.
`gen_eroski.py`, `er/`.

### Sanex (Colgate-Palmolive) — cerrada 2026-09-10: 14 productos, 14 códigos (de 54 fichas con INCI en la web)
Gel de ducha y desodorante. **sanex.es publica el INCI completo pero ningún EAN**, así que los
códigos vienen de Open Beauty Facts (156 códigos, 123 europeos) emparejados con las fichas.
Cómo va la web (AEM tras Akamai, como Dove):
- `curl` pelado → "Access Denied"; en paralelo, errores SSL. Funciona `dvcurl.sh` (cabeceras de
  Chrome completas) **en serie con 1,5 s de pausa**. Sitemap `sitemap.xml` (149 URL, 63 fichas).
- El INCI está en la pestaña "INGREDIENTES" como tabla `INGREDIENTE | PROPÓSITO` (una fila por
  ingrediente); la tabla no lleva marca fija, hay que buscar cualquier `<table>` que contenga
  "INGREDIENTE". 54 fichas la traen (11–22 ingredientes). No hay JSON-LD con `gtin13`, ni
  `data-…` de compra: solo SKU internos.
- **5 fichas traen la lista traducida al español** (Derma Therapy anti-sequedad, aceite de ducha y
  alisar textura, Ultrahidratante Urea, agave revitalizante): "Cocamidopropil Betaína", "Sulfonato
  De Sodio C14-16 Olefinas"… Fuera (regla 2), como las cremas de manos de Neutrogena.
- Erratas de la web corregidas: "Parfumingrediente" → Parfum, "Poloxámero 124" → Poloxamer 124.
- **La web repite la misma lista de 11 ingredientes en las cinco fichas de gel Neutro/Zero%**
  (Family, Hidratación Delicada, Hidratante, recarga, Nutritivo), y la etiqueta española del
  Zero% piel sensible (8718951389519, sin perfume) demuestra que es falso: 8 ingredientes y sin
  Parfum. Esas fichas no son fiables → **ningún gel Neutro/Zero% entra**, aunque OBF tenga 8 códigos.
Cómo se emparejó (por orden de fiabilidad):
1. **INCI idéntico** (Jaccard 1,00 entre la etiqueta de OBF y la lista de la web): 3 códigos con
   texto (Zero% roll-on 50 ml, Natur Protect piedra de alumbre spray 200 ml, Dermo Protector
   stick 65 ml) + 1 leído en la foto (Natur Protect antimanchas roll-on). Vale cualquier país.
2. **Nombre y formato, solo con envase español o portugués** (etiquetados `en:spain`/`en:portugal`
   en OBF y portada comprobada en la foto): 10 códigos (roll-on Dermo+ Invisible/Extra
   Control/Sensitive, Men Invisible y Men Active Control, spray Men Invisible, roll-on Mineral
   Protect piel normal, geles Cuidado Experto Protector, Aceite y Atopiderm Nutri Repair). Cuando
   la etiqueta de OBF trae otra lista (Extra Control roll-on con BHT y ciclopentasiloxano, Men
   Invisible roll-on 2024 sin aloe, Men Active Control con óxido de zinc) es la fórmula anterior:
   se usa la de la web (regla 2, reformulación). No se aceptan emparejamientos por nombre con
   envases de otros países: Sanex cambia fórmula por mercado (los Zero% franceses de OBF tienen
   9 ingredientes; los españoles, 8 u 11).
3. Nombres nuevos de la web: "pH Balance Dermo" ahora es "Dermo+"; "Natur Protect" ahora es
   "Mineral Protect"; "Zero%" gel ahora es "Sanex Neutro" (las URL antiguas `zero-…` siguen).
Fuera y por qué: gama antigua sin ficha (Dermo Protector gel con SLES, Zero% con SLES, Natur
Protect bambú, Men Natur Protect, Men Stress Response, Atopiderm crema de manos, BiomeProtect
loción, Hygiene Protector jabón de manos, Men Dermo Sensitive gel, Dermo Equilibrante), listas de
OBF que difieren en 1–3 ingredientes de la ficha (BiomeProtect gel UK con Polyquaternium-7, Natur
Protect anti-traces con alumbre, Zero% roll-on francés con inulina), 14 códigos `31…` (Francia
antigua) y los `0…`. Las fichas de la web sin código en OBF (Dermo+ sprays, cremas desodorantes
Sensitive/Fresh Defence/Total Freshness, Men Fresh Protect, Zero% sprays, Mineral Protect piel
sensible, Cuidado Experto Pro Hydrate, niños, germen de trigo, Micellar Equilibrante, piel seca
Cuidado Experto +) esperan a que aparezca el código: se entra con la foto o con "Buscados".
Scripts: `sx/get.sh` + `dvcurl.sh` (descarga), `sx_parse.py` (tabla → `sx/db.json`),
`obf2.py`/`obf_inci.py` (`obf_sanex.json`, `sx/obf_inci.json`), `gen_sanex.py` (lista PROD con
el cómo de cada emparejamiento) → `sanex_merged.json`.
Dato ya comprobado y que ahorra tiempo: **la tienda de Eroski NO trae ingredientes de Sanex**
(se miraron 42 fichas de gel de ducha, solo dan fabricante y dirección). No volver por ahí.

**Hueco 2026-10-13 · gama íntima (versión 2026-10-13-sanexintima): +1 producto, +1 código.** Una usuaria aportó el
*Intimate Care Sensitive* `8718951617568` y Mariana lo aprobó a mano. Sanex no tenía nada de higiene íntima.
- **sanex.es no tiene gama íntima**: su sitemap (149 URL) solo trae gel de ducha, desodorante, antitranspirante y jabón
  de manos, y la página de productos tampoco enlaza nada más. Ese día sanex.es respondía a un `curl` normal, sin Akamai.
  Se miraron también los sitemaps de sanex.co.uk, .fr, .nl, .dk y sanex.ch. .pt y .pl redirigen a colgatepalmolive; .it
  y .se cortaron la conexión. **Solo sanex.dk tiene gama íntima, y es un único producto**: *Dermo Intimate Hygiene
  Sensitive* (`/products/intimate/sensitive`), sin EAN.
- **Lista del código `8718951617568`**: Druni (ficha con `gtin13` = ese código, 250 ml) y Que Choisir ("Intimate care
  sensitive – Intimate wash", actualizada el 06-02-2025) dan **la misma lista de 12 ingredientes en el mismo orden**:
  Aqua, Cocamidopropyl Betaine, Sodium C14-16 Olefin Sulfonate, Sodium Lactate, Lactic Acid, Parfum, Poloxamer 124,
  Sodium Benzoate, Sodium Pyruvate, Caprylyl Glycol, Camellia Sinensis Leaf Extract, Chamomilla Recutita Flower Extract.
  Son dos fuentes independientes e idénticas, y la etiqueta la aprobó Mariana: entra. El texto de la aportación está en
  Firestore y no se ha podido leer desde aquí. Si difiere de esta lista, hay que revisarlo.
- **Diferencias con la lista oficial (sanex.dk)**: es otra fórmula, la de base sulfatada.
  - Comunes (7): Aqua, Cocamidopropyl Betaine, Lactic Acid, Parfum, Sodium Benzoate y los extractos de té verde y
    manzanilla.
  - Solo en la danesa (11): Sodium Laureth Sulfate, Sodium Chloride, Glycol Distearate, Cocamide MEA, Sodium
    Salicylate, Citric Acid, Coco-Glucoside, Tetrasodium EDTA, Polyquaternium-7, Glyceryl Oleate y Glyceryl Stearate.
  - Solo en la española (5): Sodium C14-16 Olefin Sulfonate, Sodium Lactate, Poloxamer 124, Sodium Pyruvate y
    Caprylyl Glycol.
  - Además, la web danesa repite "Sodium Benzoate" dos veces (errata).
  - La danesa se parece a la francesa antigua de Que Choisir ("Dermo Active 3", 2018: SLES, Styrene/Acrylates
    Copolymer, Polyquaternium-10, Laureth-4), pero tampoco es igual.
  - Para el detector, la única diferencia es que la danesa también daría "Tensioactivos etoxilados" (por el SLES).
  - **La ficha danesa no entra**: no tiene código (no aparece en tiendas danesas ni en OBF) y no es la fórmula
    española.
- **Revisión de falsos positivos y negativos**:
  - Sale solo "Fragancia no divulgada (parfum)", y es correcto.
  - Categoría: Cuidado personal.
  - Sin falsos negativos:
    - El Poloxamer 124 es un copolímero etoxilado, pero en cosmética los PEG y poloxámeros no se marcan (la entrada
      de PEG es solo de Hogar; en cuidado personal solo laureth y etoxisulfatos). Es el mismo criterio que en el resto
      del catálogo.
    - El Sodium Benzoate y el Caprylyl Glycol no se marcan en ningún producto.
    - El olefin sulfonato no es etoxilado.
  - Regresión sobre 10.088 fichas: 0 cambios, más 1 ficha nueva.
  - No entra en Alternativas, porque lleva perfume.

**Reapertura 2026-10-13 con códigos de tiendas (versión 2026-10-13-sanex2): +9 productos, +13 códigos.** Mariana preguntó si
había más Sanex que meter. Se reabre con su regla nueva: los códigos pueden venir de tiendas online, unidos por nombre a la
lista oficial.
- **Fuentes**
  - sanex.es: 52 fichas vivas, todas con tabla de ingredientes.
  - Akamai bloquea un User-Agent de navegador, pero deja pasar un `curl` normal (sin disfrazar nada), en serie con 1,5 s
    de pausa.
  - Códigos de Druni (53 fichas de Sanex, `gtin13` + lista) y de Primor (42 enlaces; algunas fichas traen varios
    códigos sin decir de qué formato es cada uno).
  - Scripts: `sxtools/parse_web.py`, `cruza.py`, `compara.py`, `addcodes.py`.
- **Criterio** (el de la marca y el de Rexona): entra un código si su nombre y formato coinciden con una ficha de
  sanex.es y nada contradice la lista. La tienda debe dar la misma lista (o el mismo conjunto en otro orden), o no dar
  ninguna y que la lista de la ficha no esté repetida en otra fragancia. **La web repite listas entre fragancias**
  (12 parejas o grupos): una lista repetida solo vale si otra fuente la confirma para ese código.
- **Entran como fichas nuevas (9)**:
  - Con lista de Druni idéntica a la web:
    - Gel de ducha para niños Cuidado Experto `8718951595514`.
    - Crema Sensitive 72h `8718951793026`.
    - Sprays Fresh Defence 72h `8718951791831` y Total Freshness 72h `8718951791749`. La web repite su lista, pero
      Druni la confirma para los dos códigos.
  - Crema Total Freshness 72h `8718951792999`: mismo conjunto en otro orden; se usa la de la web.
  - Roll-on Mineral Protect piel sensible `8718951732704`: Primor da el mismo conjunto. La web repite su lista con la
    del antimanchas, que ya estaba confirmada por etiqueta.
  - Sin lista en la tienda y con lista única en la web: Micellar Equilibrante `8718951586864`, spray Sensitive 72h
    `8718951791718` y crema Fresh Defence 72h `8718951792784`. La de la crema es el mismo conjunto que las otras dos
    cremas, confirmadas por Druni.
- **Códigos añadidos a fichas que ya estaban (4)**:
  - `8718951731448`, roll-on Dermo+ Sensitive XXL: Druni da la misma lista que la ficha y que la etiqueta del
    `8718951731332`.
  - `8718951728585`, roll-on Men Invisible.
  - `8718951254183`, stick Dermo Protector.
  - `8718951732674`, roll-on antimanchas Mineral Protect.
- **Fuera y por qué**
  - **La tienda contradice la web**:
    - Natural piel seca `8718951594609`: Druni añade Urea.
    - Dermo+ Total Protection roll-on `8718951731639`: Druni da aceites y la web aloe, alantoína y sesquiclorhidrato.
    - Men Fresh Protect roll-on `8718951729742`: la web copia la lista del Dermo+ Sensitive, con lactosa y suero de
      leche, y Druni no la trae.
    - Men Active Control stick `8714789828558`: web, Druni y Primor dan tres listas distintas.
    - Natur Protect spray antimanchas `8718951465121`: Primor da la fórmula antigua con Cyclomethicone. Por eso también
      queda fuera el de piel normal, `8718951465091`, sin lista.
    - Zero% roll-on `8718951735224` y `8718951298231`: Primor da Ethylhexylglycerin y no Dimethicone.
  - **Lista de la web repetida en otra fragancia y sin lista para el código**: Dermo+ Invisible spray `8718951465244`,
    Men Active Control spray `8718951464940` y Men Invisible spray `8718951465213`. Ojo: la ficha que ya estaba de Men
    Invisible spray (`8718951068469`, de septiembre, por nombre) tiene ese mismo riesgo.
  - **Nombre dudoso**:
    - Druni "Mineral Protect roll-on piedra de alumbre" `8718951315754`: la descripción es la del Natur Protect bambú.
    - "Experto+ Sensitive" `8718951586802`: en la ficha de la web el título dice "piel seca" y la descripción, "piel
      sensible".
  - **Sin ficha oficial**:
    - Active Freshness spray y roll-on (`8718951564398`, `8718951731608`).
    - Barra `7509546689951` (México).
    - Men Active Protect 3en1 `8718951592131`.
    - Gel rejuvenecedor 12h `8718951721463`.
  - **Códigos de Primor sin formato identificable** (talla o pack): `8718951728646`, `8718951731301`,
    `8718951731417`, `8718951731837`, `8718951246799`.
  - **Neutro SIN hidratante** `8718951591059`: solo lo da Primor, y las listas Neutro de la web no son fiables.
  - **Gama íntima: Primor tiene otro código, "Intimate Care piel sensible" `8718951120839`**, pero su lista solo trae 4
    ingredientes (Aloe Barbadensis Leaf Water, Sodium Benzoate, Potassium Sorbate, Citric Acid). Está incompleta y no
    entra; hace falta una foto de la etiqueta.
- **Revisión de falsos positivos y negativos**:
  - Sale la fragancia en los 9.
  - En el Micellar salen los sulfitos (Sodium Metabisulfite), y es correcto.
  - En el Mineral Protect sale el aluminio (Potassium Alum), igual que en los otros Mineral Protect.
  - El Ceteareth-20 de las cremas no se marca: en cuidado personal solo se marcan laureth y etoxisulfatos.
  - Sin correcciones.
  - Regresión sobre 10.089 fichas: 0 cambios de resultado, 9 fichas nuevas y 4 que solo ganan un código.
  - Ninguna entra en Alternativas, porque todas llevan perfume.

### NYX Professional Makeup (nyxcosmetics.es) — cerrada 2026-09-10: 542 productos, 999 códigos (de 219 fichas vivas)
**No es la plataforma de L'Oréal Paris/Maybelline**: nyxcosmetics.es va sobre Salesforce Commerce
Cloud (URLs `…/NYX_007.html`, `dwsid`, `demandware.store`) y detrás de un **desafío interactivo
de Cloudflare**. Scripts de L'Oréal Paris reutilizados: solo `limpia_inci` (mismo formato de
lista: código de fórmula + "INGREDIENTS:" + viñetas + F.I.L.). El resto, nuevo (`nx/`).
Cómo se pasa Cloudflare (probado):
- `curl` con cabeceras de Chrome → "Just a moment…" (Turnstile) en TODO, sitemap incluido.
  Chromium con Playwright pasa: la **primera navegación** de la sesión se queda en el desafío
  (se resuelve solo en segundo plano) y **las siguientes pasan**. `page.request` no pasa (huella
  TLS distinta); `fetch()` ejecutado DENTRO de la página sí, y es rápido (~5 páginas/s).
- Los endpoints `/on/demandware.store/…` (rejilla de categoría `Search-UpdateGrid`, variantes,
  popin) van desafiados aparte: hay que hacer una navegación (`goto`) a uno de ellos, y a partir
  de ahí el `fetch()` interno también pasa. Scripts: `nx/xfetch.js` (páginas), `nx/popin.js`.
- El sitemap no se puede leer y las categorías pintan la rejilla con JavaScript desde un
  endpoint desafiado, así que **las fichas se sacaron a fuerza bruta por ID**: `/p/NYX_001.html`
  … `/p/NYX_1300.html` (el slug da igual). 348 responden, de las que **219 son fichas vivas**,
  129 redirigen a una categoría (descatalogadas) y 952 no existen.
Cómo va la ficha:
- Los tonos van en la misma ficha: `<option data-js-pid="800897078133">Los Angeles</option>` y
  `<a class="c-swatch" data-js-pid=…>`. **El pid es el UPC-A de 12 dígitos del tono (800897…)**;
  no hay `gtin13` ni JSON-LD `Product` (solo `ProductGroup` y migas).
- La lista de ingredientes es **por tono** y se sirve con
  `Product-Information?cid=pdp-popin-ingredient&pid=<pid>` (~1 KB): 1248 popins bajados. Dos
  formatos: el de L'Oréal ("952049 3 - INGREDIENTS: … (F.I.L. …)", 479 entradas) y uno antiguo
  de NYX sin código ni F.I.L. ("Talc, Mica, … MAY CONTAIN / PEUT CONTENIR (+/-): Titanium
  Dioxide (CI 77891), Iron Oxides (CI 77499, 77491, 77492)", 63 entradas; se normalizan los
  colorantes a "CI nnnnn"). Variantes: "INGREDIENTES:", "INGREDIENTS / INGRÉDIENTS:", bloques
  "Value1:", lista que empieza por viñeta, y dos notas legales que se quitan.
- Paletas y kits: un bloque por grupo de tonos ("SHADES 01, 03, 17 … INGREDIENTS:" o "Shades 01,
  03 & 08 Talc, …") o por componente. **Se funden en una lista sin repetidos** (es la lista de la
  caja, como se acordó con los tintes): 8 popins, la mayor con 31 bloques (The Smokey, 102
  ingredientes). Si se prefiere fuera, es `MULTI` en `nx_gen.py`.
- Tonos con la misma lista → una entrada con todos los códigos (78 entradas con varios códigos);
  labiales, delineadores y sombras cambian de fórmula por tono → una entrada por fórmula con los
  tonos en el nombre (hasta 5 y "y N tonos más"; "01 - Clearly Spicy - Clear" → "01 Clearly Spicy").
**Códigos 0… (regla 3, excepción acordada aquí):** NYX es marca de EE. UU. y **todos** sus
códigos son UPC-A `800897…`, que en EAN-13 es `0800897…`. Son los códigos de los envases que se
venden en España (la web .es los publica tono a tono), así que **entran** con el 0 delante; la
regla 3 sigue valiendo para el resto de marcas (un `0…` en Dove o Maybelline sí es un envase de
EE. UU.). Efecto en la app: Android devuelve el UPC-A con 12 dígitos e iOS con 13, así que el
escáner normaliza los de 12 dígitos anteponiendo el 0 (`App.js`, `BarcodeScanner`); sin eso NYX
no casaría en Android. **Hay que compilar la app para que aplique.**
Fuera y por qué: 70 fichas sin lista en la web (brochas, esponjas, pestañas, sacapuntas, y
también producto real: Powder Blush 23 tonos, Invincible Coverage 14, Rouge Cream Blush, Xtreme
Lip Cream, Roll On Eye Shimmer, eyeliners líquidos, Matte Lipstick Vault, Boudoir mascara…: 213
popins vacíos); 7 tonos con fórmula antigua (CC Cream con HICC, Jumbo Eye Pencil selección con
Isobutylparaben); Shine Loud (22 tonos: la web solo da la lista del top coat, 3 ingredientes);
Studio Finishing Powder (la lista viene en chino: "硅石"). Aviso: la web trae bastantes tonos
que ya no se venden dentro de fichas vivas; entran igual (mismo producto, código válido).
Scripts: `nx/xfetch.js` (fichas por ID → `nx/grp`), `nx_parse.py` (título, pid seleccionado,
tonos), `nx_agg.py` (→ `nx/db.json`, `nx/pids.txt`), `nx/popin.js` (→ `nx/pop/<pid>.html`),
`nx_gen.py` (limpieza, fusión de bloques, agrupación por INCI, `EXCLUIR`) → `nyx_merged.json`.
Detrás de NYX, en el mismo grupo: **Essie** (comprobar plataforma antes: puede ser SFCC como NYX).

### Colgate (colgate.es) — cerrada 2026-09-10: 9 productos, 13 códigos (de 28 fichas con lista en la web)
Mismo AEM de Colgate-Palmolive que sanex.es y mismo acceso (`dvcurl.sh` en serie con 1,5 s; el
sitemap `sitemap.xml` se lee directo: 245 URL, 50 fichas de producto), **pero la lista no va en
tabla**: va en `<meta name="ingredientList" value="…">` (y repetida en el dataLayer), una por
ficha, con cola "Contains: Sodium Fluoride Total Fluoride content: 1450 ppm" que se quita.
Nombre en `<meta name="itemName">`, categoría en `itemCategory`, `itemId` interno: **sin EAN**,
como se esperaba. Parser: `cg_parse.py` → `cg/db.json`. 28 fichas con lista (pastas, 2
colutorios, 2 sérums); sin lista: 13 cepillos, 2 sedas, el kit LED, y 5 pastas reales (Max Fresh
cristales, Max White Ultra Efecto Instantáneo, MaxWhite cristales, Total + Esmalte ×2).
Códigos: OBF `tag_0=colgate` da 366, 156 europeos (143 `87…`, solo 3 `84…`), 57 con texto de
etiqueta. Emparejado por lista (`gen_colgate.py`, con el cómo de cada código):
- **Las listas de la web llevan los alérgenos del aroma** (Limonene, Menthol, Anethole,
  Beta-Caryophyllene, Carvone, Mentha Viridis Leaf Oil…) y muchas etiquetas de OBF no, así que
  la comparación se hace sobre la lista sin alérgenos y tolerando erratas de OCR ("Cl 74160",
  "Flouride", "Xantham"). Entra solo lo que coincide 1:1: Max White One (2 códigos), Purple
  Reveal (2), Ultra Active Foam, Instant, Sensation Blanqueador (2), Max White Carbón (2, uno
  leído en la foto de la etiqueta española), Triple Action (pack 2×75), Total Prevención Activa
  Original (envase 70 ml con la lista actual de fluoruro de estaño) y Sérum Blanqueador Morado
  (envase español).
- **El aviso heredado se cumplió**: la web repite la misma base (sin alérgenos) en cuatro
  fichas de Total (Original, Junior, Dientes Sensibles y el kit de viaje). Solo entra Original,
  que es la que coincide con una etiqueta real. Junior y Dientes Sensibles, fuera aunque tengan
  código.
- Fuera por no coincidir con la etiqueta: Colgate Total Original antiguo (8718951465756, envase
  español con la fórmula de arginina y zinc; la web ya solo tiene la reformulada "Prevención
  Activa" con fluoruro de estaño), Total Advanced Encías Sanas (8718951471603, otra gama), Max
  White Charcoal UK (Mica + CI 77891 de más), Ultimate Radiance (CI 74160 de más), Plax Taze
  Nane turco (lista igual a Plax Soft Mint pero otro aroma: trampa del aroma), Herbal/Dentagard
  (PT y DE difieren de la web), y los envases españoles sin texto ni foto (Herbal Original,
  "blanqueador total", Plax, MaxFresh): no se emparejan solo por nombre en esta marca.
Las 19 fichas con lista y sin código esperan al código (foto o "Buscados"): Total + Cuidado de
encías / Dientes Sensibles / Limpieza / Blanqueador / Junior, Anti-Placa Expert ×2, Max White
For Coffee, Tea & Wine, Herbal, Kids Animal Gang y Bluey, Plax Soft Mint, Max White colutorio,
Sérum Nocturno, Triple Action (tubo suelto).

### Essie (essie.es) — cerrada 2026-09-10: 27 entradas, 125 códigos (de 253 fichas; 141 con lista en INCI)
**Es la plantilla antigua de la plataforma de L'Oréal**, no la de L'Oréal Paris/Maybelline ni la de
NYX: `dvcurl.sh` en serie con 1 s de pausa entra sin problema (sin Akamai ni Cloudflare), el
sitemap `sitemap.xml` lista las 253 fichas (una página por tono, como L'Oréal Paris), pero **no hay
JSON-LD `Product`** (solo migas). De los scripts anteriores solo vale `limpia_inci`.
- Código: `<accordion-panel tab-title="ingredientes e información de seguridad" product-id="0000030189416">`;
  se quitan los ceros → **EAN-8 `30…` (92 códigos, franceses de L'Oréal) o EAN-13 `3600…`**. Solo
  vale el `product-id` del acordeón de ingredientes: el resto de `product-id` de la página son
  los del carrusel "tonos similares".
- Lista: dentro del mismo acordeón, con viñetas ● y "[+/- PUEDE CONTENER …]" largo, que se
  conserva como colorantes. Parser `es_parse.py` → `es/db.json`.
- **La web da la misma lista a toda una gama**: 36 tonos de essie enamel clásico, 17 de gel
  couture, 17 de la colección de invierno… con todos los colorantes en el "puede contener". Es
  la lista de la caja, no cambia entre tonos, así que aquí **sí se agrupa** (lista idéntica de
  verdad): 27 entradas para 125 códigos, con los tonos en el nombre (hasta 5 y "y N tonos más").
  Las listas distintas (Mrs Always Right, Glazed Metal, Serene Slate…) van solas.
- Tratamientos que traen lista: Good As New, Hard To Resist (×3), Top Coat Brillo, Top Coat
  Stay Longer. Sin lista o con "No se requieren": Smooth-E, Here To Stay, Strong Start, All In
  One, Apricot Cuticle Oil, Good As Gone (quitaesmalte), Quick-E, Gel Setter, Good To Go, Matte,
  Speed Setter, Break Fix, On A Roll…: fuera (34 fichas con código y sin lista).
- **10 fichas traen la lista traducida al español** (la colección de verano 2025: rev it up, new
  highs, strut with it, blushed metal, fuel your life, you can-dy it, crushed gold, dopamine
  rush, y On A Roll ×2): "ACETATO DE BUTILO ● NITROCELULOSA…". Fuera (regla 2).
- **essie.fr NO sirve de apoyo**: tiene el mismo `product-id` y la lista en INCI, pero para el
  mismo código da listas distintas de las de essie.es (aruba blue: en .es la base clásica con
  tosylamide y propyl acetate; en .fr una base con alcohol) en 20 de los 22 códigos comunes. Es
  el aviso de las webs que repiten listas, ahora entre países: no se ha usado nada de .fr.
- **Códigos `0…` (misma excepción que NYX):** el essie enamel clásico se fabrica en EE. UU. y 28
  tonos llevan UPC-A (`095008…`, `0884486…`, `080079…`) que essie.es publica como `product-id`
  de 11-12 dígitos. Son los envases que se venden aquí: entran con ceros hasta 13 dígitos. En
  iOS el escáner ya los lee así; en Android hace falta el build del escáner (ver NYX).
- Erratas de la web corregidas: "Cl 77491" → CI, "Butul Acetate", "CI 77510/Ferric Ammonium,
  Ferrocyanide" partido por la coma, sinónimos "CI 77891/Titanium Dioxide" → CI 77891.
Scripts: `es_parse.py` (ficha .es), `fr_parse.py` (solo para el contraste), `gen_essie.py`
(agrupación por lista idéntica, nombres por gama enamel/expressie/gel couture) → `essie_merged.json`.

## PEDIDOS POR LAS USUARIAS (de la pestaña "Buscados" de la app)
Esta lista manda sobre cualquier otra: son códigos que alguien ha escaneado de
verdad y no le hemos devuelto nada. **Al empezar cualquier sesión de curación,
mirar PRIMERO este apartado**: si hay códigos sin tachar, van antes que cualquier
marca de la cola. Se curan por orden de demanda. Cuando uno
entre, se tacha aquí y Mariana lo quita de la pestaña (o se quita solo, a partir
de la build 90).

**Desde 2026-09-15 los pedidos también salen del recuento de rutinas** (panel de
datos → "Huecos del catálogo"): productos que la gente ya tiene metidos en sus
rutinas y de los que no tenemos ingredientes. Pesan MÁS que un escaneo suelto:
un escaneo puede ser curiosidad en el lineal, pero algo guardado en una rutina es
un producto que esa persona usa. Van ordenados por cuánta gente lo lleva.

### ~~2026-10-25 · Aportación con fotos: 8402001033445 (Deliplus Maquillaje Serum Camomila Nº300)~~ — RESUELTO (versión 2026-10-25-camomila): entran los 4 tonos
Una usuaria escaneó el código y subió frente y trasera del frasco ("Maquillaje Serum Camomila Deliplus", tapón "300", 28 ml,
fabricante Wecolors). **La trasera del frasco no trae la lista** (solo descripción, Mercadona y 28 ml): va en la caja.
- **La lista ya la teníamos** de la tienda de Mercadona (ficha 15161, "Maquillaje serum camomila Deliplus 300 beige oscuro"), leída
  el 2026-10-16: Aqua, Cyclopentasiloxane, Cyclohexasiloxane, Dimer Dilinoleyl Dimer Dilinoleate, PEG-10 Dimethicone, Glycerin,
  Polymethylsilsesquioxane, CI 77891, Alcohol, Dimethicone, CI 77492, Caprylyl Glycol, Sodium Chloride, Disteardimonium Hectorite,
  Chlorphenesin, Propylene Carbonate, CI 77499, CI 77491, Boron Nitride, Triethoxycaprylylsilane, Propylene Glycol, Ricinus Communis
  Seed Oil, Zea Mays Oil, Diamond Powder, Chamomilla Recutita Flower Extract, Tocopherol, Quercus Suber Bark Extract. Quedó fuera,
  con los tonos 100, 200 y 210 (8402001033414, …421, …438), porque en Mercadona la lista (foto 3, panel "Nº300") y el código
  (foto 4) están en **fotos distintas**, y la regla de la foto pide los dos en la misma.
- **Pregunta para Mariana:** aquí el código lo confirma además la propia usuaria (escaneó el 8402001033445 con el frasco "300" en
  la mano) y el panel de la lista de Mercadona nombra el tono ("Nº300"). ¿Entra este caso (lista oficial con el tono en el panel +
  código de la misma ficha de Mercadona confirmado por un escaneo real)? Si sí, entrarían también los otros 3 tonos con la misma
  lectura. Avisos que daría: siloxanos D5 y D6, propilenglicol (no iría a Alternativas).
- **Mariana, 2026-10-25: "Sí, que entren los 4 tonos".** Entran en Deliplus como "Maquillaje fluido Serum Camomila Deliplus"
  100 beige muy claro (8402001033414), 200 beige claro (…421), 210 beige medio (…438) y 300 beige oscuro (…445), cada uno con
  su lista (el orden de los pigmentos cambia por tono). Avisos: D5, D6 y propilenglicol. Regresión: 0 cambios.
- **Criterio que queda (decisión de Mariana):** en la tienda de Mercadona vale una lista y un código en **fotos distintas de la
  misma ficha** cuando el panel de la lista nombra el tono o el producto y un escaneo real confirma el código. Sin esas dos
  cosas, sigue la regla de la misma foto.

### ~~2026-10-24 · Buscados: 4068263040917~~ — RESUELTO el mismo día (versión 2026-10-24-q6d): Dentitex Nature sin flúor, ALDI
Captura de Mariana de la pestaña "Buscados" (1 escaneo, "está pero sin ingredientes"). Prefijo 4068263 = ALDI España.
- **Qué es:** **Dentitex Nature Dentífrico sin flúor Menta Fresca** (marca de higiene bucal de ALDI; "con xilitol, extracto
  de cúrcuma, calcio y lactato de zinc", certificado cosmética natural, vegano). Lo dicen las dos fotos de su ficha en Open
  Beauty Facts (creada desde España por otra app, smoothie-app, y completada por una usuaria): las dos son la cara delantera,
  sin lista ni nombre escrito en la ficha. Por eso la app la ve "sin ingredientes".
- **Vías comprobadas:** Open Beauty/Food/Products Facts (solo esas dos delanteras); aldi.es (ficha 598600 leída el
  2026-10-09: solo foto delantera, y además la ficha dice "con salvia" mientras la foto es la Menta Fresca). Ninguna fuente con
  lista y código juntos. Mismo caso que el champú Detox de Lacura (4068263071508): **se queda en Buscados**.
- **Entra (2026-10-24):** Mariana encontró la trasera en un reel de Instagram (cuenta cuidarse_es_vida, la misma del champú
  Lacura Hair) y pasó la captura: "GTIN: 4068263040917" y la lista entera en la misma foto (regla de la foto trasera). Marca
  nueva **"Dentitex (ALDI)"**, "Dentífrico sin flúor Menta Fresca Dentitex Nature". Persona responsable: Swiss Consumer Goods
  GmbH. Lista: Dicalcium Phosphate Dihydrate, Glycerin, Aqua, Xylitol, Hydrated Silica, Malus Domestica Fruit Water*, Curcuma
  Xanthorrhiza Root Extract*, Zinc Lactate, Stevioside, Sodium Coco-Sulfate, Xanthan Gum, Sodium Hydroxide, Aroma**,
  Menthol**, Anethole**, Mentha Piperita Oil**, Limonene**, Mentha Viridis Leaf Oil**, Pinene**, Carvone**,
  Beta-Caryophyllene**, Terpineol**, Camphor** (*agricultura ecológica; **procedente de aceites esenciales; las notas se
  conservan). Aviso: "aroma no divulgado (sabor)", aunque la etiqueta dice que sale de aceites esenciales: es justo la
  **propuesta B** pendiente de la quinta cola (sabor con nota de aceites esenciales); si Mariana la aprueba, el aviso cae.
  Regresión: 0 cambios.
- **Cómo habría entrado si no:** con una foto de la trasera donde se lean la lista entera y el código (regla de la foto trasera, como Lacura
  Body Zero), por "Añadir ingredientes" o de Mariana en tienda. Los otros 4 códigos de la pestaña ya estaban vistos:
  4068263071508 (champú Detox Lacura, sin lista), 8410412000703 (Babaria crema cara y escote SPF50+, sin lista ni código en
  fuente oficial), 8411582242320 (vinagre Asevi, resuelto: no entra) y 8480024554093 (champú Crowe, sin lista oficial).

### 2026-10-10 · W5 (limpieza de Lidl) — marca nueva pedida por Mariana, con fotos de etiqueta — ABIERTA (1 producto; el resto, por fotos)
Mariana fotografió en un Lidl el **W5 Friegasuelos Flor de Cerezo 1,5 L**, EAN **4056489871378**
(prefijo 4056489, el mismo de Cien/Lidl). Fabricante: Iberfrasa S.L., Pol. Ind. Alto Losar,
Quintanar de la Orden (Toledo). UFI SPU3-F0G3-F009-XXDV. Método de PRODUCTOS DE LIMPIEZA
(Reglamento 648/2004, Anexo VII); la etiqueta ya trae la declaración completa del Anexo VII,
transcrita tal cual:

> Composición: Inferior al 5 %: tensioactivos aniónicos, tensioactivos no iónicos. Otros: Perfumes y
> agentes conservantes (METHYLCHLOROISOTHIAZOLINONE, METHYLISOTHIAZOLINONE). Contiene masa de
> reacción de 5-cloro-2-metil-2H-isotiazol-3-ona y 2-metil-2H-isotiazol-3-ona (3:1). Puede
> provocar una reacción alérgica.

- **Esta ficha entra ya** con la etiqueta como fuente (decisión de Mariana del 2026-10-04: la foto
  trasera vale). Categoría Hogar, nombre "Friegasuelos Flor de Cerezo". Deben saltar la 193
  (fragancia, declarada como "Perfumes"), la 194 (MCI) y la 146 (MIT), también por el nombre químico
  "isotiazol-3-ona" que ya reconoce el detector desde el 09-10.
- **Abrir W5 entera**: buscar la hoja de ingredientes del 648/2004 que Lidl o Iberfrasa publiquen en
  web (Lidl suele enlazarla desde lidl.es o lidl-info); si no la hay, la gama se cura con fotos de
  etiqueta como esta, producto a producto. Comprobar en Open Products Facts qué códigos W5 existen.
  Revisión FP/FN al cerrar y versión nueva de catalogo.json.
- **Hecho (versión 2026-10-10-w5):** marca nueva `w5` ("W5 (Lidl)") con el Friegasuelos Flor de Cerezo 1,5 L
  (4056489871378), lista tal cual el Anexo VII de la etiqueta: "Tensioactivos aniónicos < 5 %, Tensioactivos no iónicos < 5 %,
  Perfumes, Methylchloroisothiazolinone, Methylisothiazolinone" (la frase "Contiene masa de reacción de 5-cloro-2-metil-2H-
  isotiazol-3-ona y 2-metil-2H-isotiazol-3-ona (3:1)" es la advertencia CLP de esas mismas dos sustancias, no un ingrediente
  más). Categoría Hogar; avisos: fragancia, MIT y MCI. Cero falsos positivos.
- **Falso negativo arreglado al probarla:** el detector no reconocía la MIT y la MCI con su nombre químico en español, como
  sale en las advertencias CLP de las etiquetas de limpieza. Alias nuevos: "metilisotiazolinona", "2-metil-2H-isotiazol-3-ona",
  "2-metilisotiazol-3(2H)-ona", "metilcloroisotiazolinona", "5-cloro-2-metil-2H-isotiazol-3-ona" y
  "5-cloro-2-metilisotiazol-3(2H)-ona". Regresión sobre las 9.084 fichas: 0 cambios. Necesita build para verse en la app.
- **Búsqueda de la hoja de ingredientes (648/2004, Anexo VII D):**
  - **Lidl** tiene un buscador oficial por EAN, `detergents.lidl-info.com/index.php?cc=es&ean=<EAN>` (lo citan sus páginas de
    atención al cliente de Reino Unido e Irlanda). La portada carga, pero **toda búsqueda devuelve 504** (el servidor de origen no
    contesta: 35 s y error de Akamai, con cualquier código y país, en cinco intentos el 2026-10-10). No es un bloqueo: hay que
    reintentarlo otro día. Es la vía buena para toda la gama si vuelve.
  - **Iberfrasa** (fabricante del friegasuelos) no tiene web con fichas.
  - **detergentdata.com** (SPB Global, Cheste, Valencia, fabricante de parte de W5) publica 42 fichas W5 con código, país y,
    en 11, la lista en PDF; **ninguna es de España** (Alemania, Países Bajos, Bélgica, Francia, Reino Unido, Báltico, Grecia,
    Chequia; Portugal solo en tres sin lista). Mismo EAN = mismo producto en toda Europa, así que servirían si un día aparecen en
    España, pero hoy no se meten: no hay ningún W5 español entre ellas.
  - **Open Products Facts / Open Food Facts:** 62 códigos W5, solo dos de España (20017194 "Ultraconcentrado" y 4056489871330
    "w5 multiusos"), ambos sin lista ni foto trasera.
  - **Conclusión:** de momento W5 España se cura **por fotos de etiqueta** (como esta), producto a producto, hasta que el
    buscador de Lidl funcione.

### 2026-10-09 · 8480024554093, escaneo sin nombre — PENDIENTE: identificar y, si es cosmética con INCI oficial, curar la marca
De la pestaña "Buscados" (foto de Mariana del 09-10), 1 escaneo, dígito de control válido. Prefijo
**8480024 = GS1 España, bloque antiguo (848002x) de una empresa grande**; no coincide con ningún
prefijo de las marcas del catálogo (Mercadona 8480000, Eroski 8480010, Consum 8414807, Veckia/ECI
8433329). La sesión que escribe esto no tiene internet: identificarlo en Open Beauty/Food/Products
Facts y en un buscador. Si es cosmética o hogar con lista oficial, hacer la ficha y valorar abrir
la marca entera (con revisión FP/FN); si es alimentación o no se identifica, anotarlo aquí y Mariana
lo quita de la pestaña. (El 8411582242320 que sigue en Buscados es el vinagre de Asevi, resuelto el
18-09 como "no entra": Mariana puede quitarlo.)

### 2026-10-09 (tarde) · Buscados: 4068263062797 y 4068263071508 — ALDI. **Actualización: 4068263062797 RESUELTO** (Tandil detergente en tiras, por la ficha de Incasa que encontró Mariana; ver "Incasa"). 4068263071508 identificado (Lacura Champú Detox purificante, cabello graso), sin lista oficial
Foto de Mariana de la pestaña "Buscados", 1 escaneo cada uno. Los otros dos de la pestaña ya estaban cerrados:
8411582242320 (vinagre de limpieza de Asevi, 2026-09-18) y 8480024554093 (champú Crowe, hoy).
- **No están** en Open Beauty, Food ni Products Facts, ni en Consum. El buscador no los conoce y go-upc respondió 429
  (no se insiste).
- **Prefijo 4068263 = ALDI.** Open Beauty Facts tiene otros cuatro códigos 4068263…, todos vendidos en España y todos
  de marcas propias de ALDI: crema antiedad Lacura Nature, champú hidratante Lacura Nature, dentífrico Dentitex Nature
  y gel de ducha Lacura Body Zero. Los dos códigos pedidos son cosmética de ALDI, pero no se sabe qué producto
  concreto.
- **aldi.es no da ni código ni lista:** las fichas (Next.js, 2.769 en `sitemaps/.aldi-nord-sitemap-products.xml`) solo
  traen nombre, precio y la foto delantera (scene7).
- **Búsqueda a fondo de una vía para ALDI (pedida por Mariana, "intenta buscar una forma de catalogar Aldi"):**
  - **aldi.es:** 2.769 fichas en el mapa del sitio, 301 de cuidado personal (Lacura 114, Tandil 32, Dentitex 22, Lacura
    Nature 16…). Ninguna trae código ni lista. Las fotos (scene7, `s7g10.scene7.com/is/image/aldinord/…`) son solo la
    delantera o vistas del envase; ninguna es la trasera. Lo mismo en aldi-nord.de, aldi.pt, aldi.fr, aldi.nl, aldi.pl,
    aldi.dk y aldi.be (todas con la misma plataforma de ALDI Nord).
  - **ALDI Süd** (aldi-sued.de, aldi.it, hofer.at, aldi-suisse.ch, aldi.co.uk, aldi.ie): 403 de la protección contra bots.
    No se fuerza.
  - **Fabricantes en la etiqueta:** Swiss Consumer Goods / Mibelle (cremas Lacura Nature) e Iberfrasa (geles). No
    publican fichas de marca blanca.
  - **Open Beauty Facts:** cuatro códigos 4068263… de España. **Entra uno: el gel de ducha Lacura Body Zero eco-recarga
    XXL 1.500 ml (4068263046582)**, porque la foto de la etiqueta trae la lista entera y el "GTIN: 4068263046582" impreso
    en el mismo envase (regla de la foto trasera). Marca nueva "Lacura (ALDI)", versión 2026-10-09-aldi. Avisos:
    perfume y laureth. La crema antiedad Lacura Nature (4068263040788) tiene lista legible pero ninguna foto enseña su
    código: fuera.
  - **Única vía real para el resto: fotos de la etiqueta trasera en tienda** (código + lista en la misma foto), de Mariana
    o de las usuarias con "Añadir ingredientes". Se transcriben con la misma regla que El Corte Inglés y Mercadona.
- **4068263071508 identificado (Mariana, 2026-10-09):** es el **champú Detox purificante Lacura para cabello graso** (ALDI).
  INCI Beauty lo tiene con foto en tienda de España (13-07-2026), pero la lista es la de siempre en esa web: orden
  alfabético y 4 ingredientes tapados con asteriscos. No es la lista oficial ni está completa, así que **no entra**.
  Lo que sí se ve (SLES, cocamide DEA, perfume…) ya daría avisos, pero no se publica una ficha a medias. No está entre
  las fichas de Incasa (ni entre los PDF con contraseña). **Se queda en Buscados**, a la espera de la foto de la
  etiqueta trasera (código y lista en la misma foto) por "Añadir ingredientes" o de Mariana en tienda.
- **Listas de ALDI esperando código (fotos de Instagram que pasó Mariana, 2026-10-09).** Son listas legibles del
  envase español, pero en ninguna foto se ve el código de barras, así que **no entran** hasta tener una foto con lista y
  código juntos:
  - Lacura Nature Champú Cuidado Clásico (almendra): Aqua, Aloe Barbadensis Leaf Juice*, Sodium Coco-Sulfate,
    Coco-Glucoside, Glycerin, Lauryl Glucoside, Lactic Acid, Malus Domestica Fruit Water*, Glyceryl Oleate, Glycerin*,
    PCA Glyceryl Oleate, Arginine, Prunus Amygdalus Dulcis Seed Extract*, Sodium Citrate, Sodium Chloride, Levulinic
    Acid, Hydrogenated Palm Glycerides Citrate, Tocopherol, Parfum**, Sodium Levulinate.
  - Biocura (marca anterior a Lacura Nature) Champú Reparador y Brillo (aguacate): Aqua, Sodium Coco-Sulfate,
    Coco-Glucoside, Sodium Chloride, Citric Acid, Betaine, Hydrolyzed Wheat Protein, Persea Gratissima Fruit Extract*,
    Tocopherol, Glyceryl Oleate, Glycerin, Hydrogenated Palm Glycerides Citrate, Parfum**, Sodium Benzoate.
    Open Beauty Facts tiene el acondicionador de la misma gama (24006026), pero no el champú.
- **Más fotos de Instagram (cuenta cuidarse_es_vida, 2026-10-09):**
  - **Entra: Lacura Hair Champú familiar aloe vera 1000 ml, EAN-8 24027243.** El código ("EAN: 24027243") y la lista
    se leen enteros en la misma foto, con el dígito de control correcto. Fabricante: Perseida Belleza S.L. (Jerez de los
    Caballeros, Badajoz). Versión 2026-10-09-aldi2. Avisos: perfume y laureth.
  - **No entra: Lacura Nature acondicionador y mascarilla hidratante (coco y aloe).** La lista se lee entera, pero del
    código solo se ve "…826?040856" (un rótulo y el dedo tapan el principio y una cifra). Con el prefijo de ALDI
    España sería 4068263040856 y el dígito de control cuadra, pero la regla pide leerlo entero en la foto, no
    completarlo. Lista anotada: Aqua, Cetearyl Alcohol, Glycerin, Malus Domestica Fruit Water*, Cocos Nucifera Oil*,
    Glyceryl Stearate Citrate, Betaine, Helianthus Annuus Hybrid Oil, Polyglyceryl-3 Betainate Acetate, Aloe
    Barbadensis Leaf Juice*, Hydrolyzed Wheat Protein, Sodium Hyaluronate, Citric Acid, Parfum**, Sodium Benzoate.
  - **No entra: Lacura Nature loción corporal té verde y bergamota.** La lista está cortada por los bordes y tapada por
    un círculo, y no se ve el código.
- **Fotos de aldi.es (pista de Mariana, 2026-10-09):** la foto principal de algunas fichas es la trasera entera. Se leyeron
  las 263 fichas de cuidado personal (`aldi/`, 11 lotes; scene7 limita el tamaño, así que el zoom se pide recortado al
  servidor con `crop=`).
  - **Solo 2 traen lista y código:** el gel de baño formato familiar Lacura Body 1000 ml (EAN-8 24027236, versión
    2026-10-09-aldi3; fabricante Iberfrasa) y el champú familiar Lacura Hair (24027243, que ya había entrado).
  - **10 enseñan el GTIN en el lateral, pero la lista se pierde por la curva del bote:** desodorantes Lacura Body y Men
    (4047247813…) y jabones de manos Lacura Body (4070757263…). Ninguno está en Open Beauty Facts.
  - **El resto son solo delanteras.**
- **inkeedecoder (antes incidecoder):** 88 productos Lacura con lista, pero sin código y casi todos de envases alemanes
  o británicos. Es una sola fuente de terceros, así que no basta para que entren. Sirve para contrastar cuando llegue
  una foto con código.
- **Decisión: se quedan en Buscados**, como Crowe, a la espera de que la usuaria use "Añadir ingredientes" con la foto de
  la etiqueta, o de que alguien suba la ficha a Open Beauty Facts. ALDI no se puede abrir como marca por la misma razón.

### ~~2026-10-09 · 8480024554093 — escaneado sin resultado~~ — cerrado 2026-10-09: identificado (Crowe, champú Repair), **no entra: sin lista oficial**
- **Qué es:** **Crowe Champú Repair "Repara & Protege", cabello seco y dañado.** Crowe es la marca propia de cosmética
  del **grupo IFA**, la central de compras de supermercados regionales (Froiz, Gadis, masymas…). El prefijo `8480024`
  es de IFA y lo usa también para alimentación (en Open Products Facts hay unas patatas fritas con ese prefijo).
  Dígito de control válido.
- **Cómo se identificó:**
  - No está en Open Beauty, Food ni Products Facts, y el buscador no da nada con el código exacto.
  - En Open Beauty Facts, los códigos vecinos `84800245…` son de Crowe: body milk, solares, mascarilla y el gel de
    piernas cansadas de Dia.
  - El **listado de marca de INCI Beauty** (`incibeauty.com/brand/crowe`, 7 páginas, 163 productos, sin desafío)
    enlaza `produit/8480024554093` con el nombre "Crowe Champú Repair Repara & Protege Cabello Seco y Dañado". Sus
    vecinos son el acondicionador Repair 8480024554086, la mascarilla Repara y Protege 8480024554079 y los champús
    Classic, Detox, Gold y Familiar (8480024554000-…055).
- **Por qué no entra (regla 2-bis: sin INCI oficial completo no entra):**
  - Crowe **no tiene web propia**.
  - La ficha de INCI Beauty con la lista está tras el desafío de Cloudflare y no se salta. Además es una base de
    terceros, no la fuente oficial.
  - La tienda online de Froiz (`froiz.epreselec.com`) responde 405 con captcha.
  - gadisline.com no tiene buscador accesible.
  - supermercadosmasymas.com da un certificado que no se puede verificar, y no se fuerza.
  - Dia no tiene Crowe en su buscador.
- **Marca entera:** no se puede abrir por lo mismo: no hay ninguna fuente oficial de listas. Las únicas vías son
  fotos legibles de etiqueta en OBF o la aportación manual de la usuaria (como el Mousse Crème Éclat de Sisley).
  Si la usuaria teclea la lista, se aprueba a mano.
- **No es alimentación:** es un champú. Mariana decide si lo quita de la pestaña o lo deja a la espera de una
  etiqueta.
- **Mariana miró la ficha de INCI Beauty (2026-10-09):** está **incompleta a propósito**. Va en orden alfabético y
  tiene 9 ingredientes ocultos con asteriscos ("para obtener la composición exacta, utilice nuestras
  aplicaciones"), así que no sirve ni como segunda fuente. Gadis y Froiz no venden Crowe online. Lo visible ya trae
  Parfum, Linalool, Sodium Laureth Sulfate y Laureth-2/-4: tendría avisos en cualquier caso.
- **Decisión de Mariana (2026-10-09): se queda en Buscados**, porque lo escaneó una usuaria que lo usa. Se espera su
  aportación con "Añadir ingredientes" (foto de la etiqueta), que Mariana aprueba en Revisar.

### ~~2026-10-05 · 3473311525109 "mousse creme eclat" — aportación manual de una usuaria~~ — resuelto (versión 2026-10-05-sisley): Sisley, marca entera
Escaneado sin resultado y, acto seguido, la usuaria tecleó la lista (en Revisar, 05-10). Mariana la
aprueba a mano con el nombre "Mousse Crème Éclat"; cuando el catálogo traiga la marca, Novedades la
sustituye (la clave es el código, así que saldrá como "sustituye aportación manual").

- **Código**: 3473311525109, dígito de control válido, prefijo 347 = Francia. No está en el catálogo
  (167 marcas) ni en CURACION. La sesión que escribe esto no tiene salida a internet: **identificar
  la marca** buscando el código en Open Beauty Facts y en un buscador, y confirmar que el producto es
  la "Mousse Crème Éclat" (limpiador espumoso de peonía, ginkgo y pomelo).
- **Lista tecleada por la usuaria** (coincide con una fórmula real de limpiador espumoso; falta
  contrastarla con la oficial): Water/Eau (Aqua), Coco-Glucoside, Glycerin, Cocamidopropyl Betaine,
  Betaine, PEG-7 Glyceryl Cocoate, Butylene Glycol, Panthenol, Paeonia Officinalis Flower Extract,
  Ginkgo Biloba Leaf Extract, Citrus Grandis (Grapefruit) Fruit Extract, Sodium Chloride, Citric
  Acid, Disodium EDTA, Sodium Hydroxide, Fragrance (Parfum), Phenoxyethanol, Potassium Sorbate,
  Sodium Benzoate. (El "IL#TA" final era el lote leído por el OCR; fuera.)
- **Qué hacer**: (1) identificar la marca; (2) si su web publica el INCI completo, curarla ENTERA con
  revisión de falsos positivos y negativos, como las demás; (3) contrastar esta lista con la oficial
  y anotar diferencias; (4) versión nueva de catalogo.json para que salga en Novedades y tachar aquí.

**Resultado (2026-10-05):**
- **Web oficial:** sisley-paris.com está entera tras el desafío de Cloudflare, así que no se ha podido ver si
  publica el INCI. La marca se cura por la vía de Kérastase y Erborian: Douglas España contrastada con incidecoder.
- **Marca:** **Sisley Paris**. El prefijo `3473311` es el de Sisley, y el producto es su espuma limpiadora Mousse Crème
  Éclat de 125 ml. No está en Open Beauty Facts; el buscador y Douglas España lo confirman.
- **Lista de la usuaria frente a la oficial:** **idénticas**, los 19 ingredientes en el mismo orden: Water/Eau (Aqua),
  Coco-Glucoside, Glycerin, Cocamidopropyl Betaine, Betaine, PEG-7 Glyceryl Cocoate, Butylene Glycol, Panthenol, Paeonia
  Officinalis Flower Extract, Ginkgo Biloba Leaf Extract, Citrus Grandis (Grapefruit) Fruit Extract, Sodium Chloride,
  Citric Acid, Disodium EDTA, Sodium Hydroxide, Fragrance (Parfum), Phenoxyethanol, Potassium Sorbate, Sodium Benzoate.
  - El "IL#TA" con que termina su lista no es un ingrediente: es el código de lista que Sisley imprime en la caja
    (Douglas lo da como "IL#1A"). Se quita.
  - Douglas escribe "PEG-7GLYCERYL COCOATE" sin espacio: es una errata de Douglas, no una diferencia.
  - Incidecoder no tiene este producto; la segunda fuente es la caja de la usuaria.
- **Entra** como "Espuma limpiadora Mousse Crème Éclat", y con ella se abre **la marca entera** (ver su apartado).
- El detector da fragancia no divulgada (5) y fenoxietanol (85), igual que avisaba la app al revisar la aportación.

### 2026-10-24 · Sexta cola de marcas (propuesta de Claude, aprobada por Mariana el 2026-10-24: "ok a tu propuesta de marcas")
Marcas muy compradas en España que no estaban o estaban muy cortas. Mismas reglas que la quinta cola (lista oficial completa;
dos fuentes idénticas solo donde la marca no la publica; anti-bot o captcha = parar y anotar). Por bloques, publicando versión
tras cada bloque:
1. Farmacia, nuevas: Babé, Mesoestetic, Apivita, Galénic, Roc, Neostrata.
2. Maquillaje: Mia Cosmetics, Max Factor, Revlon (había 4).
3. Natural: Natura Siberica, Ziaja.
4. Ampliar: Cantabria Labs (Heliocare 5, Endocare 4, Biretix 5), Sesderma (11), Bioderma (35), Bella Aurora (6), Freshly (11).
   Ojo: se quedaron cortas porque su web no publica el INCI y la vía era "dos fuentes idénticas" con Douglas como una de ellas;
   Douglas da ahora 403 de Akamai. Se comprueba con UNA petición si sus webs publican ya la lista; si no, se quedan como están.

**Bloque 1, farmacia (versión 2026-10-24-q7b1): 4 marcas nuevas, 148 productos, 165 códigos.** Regresión: 0 cambios.
- **Apivita — 0** y **Mesoestetic — 0**: apivita.com, mesoestetic.es y mesoestetic.com con reto de Cloudflare ("Just a moment",
  `cf-mitigated: challenge`) desde la primera petición. No se ha ido a tiendas: las dos marcas sí publican el INCI, solo que tras el
  bloqueo, así que la vía de "dos fuentes idénticas" no aplica. Esperan a que la web se abra o a una decisión de Mariana.
- **Babé — 67 productos, 76 códigos.** laboratoriosbabe.com (babé.es está aparcado), 100 fichas con lista completa: fuera las
  referencias [PIxxxxx], "·" → comas, "MICROCRYS[1]TALLINE" y un paréntesis suelto corregidos. Sin EAN en la web: farmacias europeas
  atadas por gama, producto y tamaño (Pharmacodel BE, Redcare FR, Farmaline BE, Mēness aptieka y Azeta LV, Gintarinė LT, que publica
  lista y coincide con la oficial en 12). Stop AKN reformulado: solo los códigos nuevos (8436571632…). Champú costra láctea: solo la
  fórmula nueva sin ácido salicílico (8437000945758). **Fuera**: 27 sin EAN en ninguna fuente (lanzamientos: sticks y fluidos
  minerales, Color Fit, Lip & Cheek de seis tonos, Lifting Serum…), Loción Anticaída y Lip Balm SPF 50 (tamaño de tienda distinto
  del de la web), y en la revisión **los Bálsamos de labios y mejillas SPF 50 Nude, Rojo y Rosa** (una sola lista para los tres,
  enlazada desde el tono naranja, sin "may contain": regla de tonos). Dosfarma, Mifarma, Farmaciabarata, Sweetcare y Beauty The Shop,
  reto o 403; Arenal, 406.
- **RoC — 44 productos, 45 códigos.** rocskincare.es (35, Shopify, `barcode` de la variante) y rocskincare.fr (9 que solo se venden
  allí). Códigos europeos 121…/122…. Si un producto está en las dos webs, la lista española (más nueva: alérgenos nuevos, "C13-14
  Isoalkane"). Listas francesas pegadas sin espacios, separadas comprobando que las letras son las mismas. **Fuera**: packs, spray
  SPF50 (sin lista en .es, traducida en .fr), bruma SPF30, Derm Correxion Dual Eye (dos listas bajo un código), contorno Line
  Smoothing (tres listas oficiales distintas), sérum Hydra+ francés (le ponen la lista de la crema) y los códigos franceses de la
  fórmula anterior del desmaquillante de ojos y las cápsulas Line Smoothing. rocskincare.eu, 403 (sin reintentar).
- **Neostrata — 27 productos, 27 códigos.** Web oficial irlandesa neostrata.ie (Pharmed; la única de la UE accesible: .es/.fr/.pt
  dan 502, .gr Akamai, .dk 403; neostrata.it y el portal de Cantabria Labs con certificado no válido, no se fuerzan). Códigos UPC
  0732013… (los únicos que usa la marca en Europa, excepción UPC) de millies.ie, cuyo SKU es el UPC y cuyo campo barcode es la
  referencia F30xxx de la ficha oficial; confirmados con shop-apotheke.at/.com, soin-et-nature.com/es y lookfantastic.es. Códigos de
  la serie anterior, fuera. **Fuera**: los 3 con SPF (lista en formato EE. UU./Canadá), 6 sin lista completa en .ie, Glycolic Mousse
  (sin EAN europeo), PHA Facial Cleanser (solo código antiguo) y **7 con lista solo en neostrata.co.uk** (Gel Plus, Problem Dry Skin
  Cream, High Potency Cream, Glycolic Renewal Lotion y Cream, Ultra Moisturizing Face Cream, Pigment Controller): códigos ya
  localizados; entran si Mariana acepta listas del Reino Unido (decisión ya pendiente de la quinta cola).
- **Galénic — 10 productos, 17 códigos.** galenic.com (Shopify; España se sirve desde /en-eu; galenic.es cerrada), lista del
  desplegable "Ingredients and precautions" y `barcode` de la variante. Galénic ya no es marca de farmacia (se ha reposicionado como
  lujo): la web solo tiene 15 cosméticos, y las gamas antiguas que aún se ven en farmacias (Ophycée, Confort Suprême, Aqua Infini…)
  no tienen lista oficial vigente. **Fuera**: N°1 vitamina C 20 % (la ficha lleva la lista de la Esencia, sin vitamina C), Crema
  activa ligera y fondante (la misma lista exacta en las dos, sin segunda fuente: precedente de las lacas Pantene), Micromascarilla
  iluminadora (lista de 11 ingredientes, cortada), miniaturas, cofres y tratamientos de cabina.
- **Detector**: 10 de 148 sin avisos. Todo lo que salta está en la lista (retinol y retinal en RoC, Babé, Neostrata y Galénic;
  aluminio en los Keops y el roll-on de Babé; ácido kójico; clorhexidina; PMMA). Sin falsos positivos ni negativos nuevos.

**Bloque 2, maquillaje (versión 2026-10-25-q7b2): 2 marcas nuevas, 193 productos, 454 códigos.** Regresión: 0 cambios.
- **Mia Cosmetics Paris — 95 productos, 97 códigos.** es.miacosmeticsparis.com (Shopify; 205 fichas, 149 con lista) sin EAN: códigos
  de farma2go.com, perfumesclub.com, farmaciasdirect.eu y farmaten.com atados por nombre exacto de producto y tono (coinciden cuando
  hay varias). Paletas y productos de varias piezas, listas fundidas sin repetidos (precedente NYX/Catrice). Cortes de PDF unidos
  ("Nitro- cellulose"); erratas de letras de la marca, literales. **Fuera**: 29 esmaltes de color a los que la web pone la lista base
  sin colorantes (y Perfumesclub pone a todos la de Jade), 25 fichas sin INCI (Radiant Glow, Perfect Pastels, Eclipse…; las máscaras
  Waterproof Lift y Sensitive Eyes solo dicen "Contiene:"), packs y brochas, 9 sin código, productos que solo están en tiendas (línea
  de Cristina Mitre, Charuca/Jefa…), y en la revisión **12 más**: tonos con una misma lista sin "may contain" (Chiffon Peony y
  Amethyst; Luxury Nudes Honey Bronze y Cinnamon; los 6 Mia Kids normales: regla de tonos; los 7 Mia Kids Fantasy sí, cada uno con
  su lista) y los tratamientos Triple 5 y Hydra Shaker (misma lista exacta, sin segunda fuente: precedente Pantene). nutritienda.com,
  reto de Cloudflare.
- **Max Factor — 98 productos, 357 códigos.** maxfactor.com (Coty; /es-es redirige a /en-gb): GTIN y lista por tono en los datos de
  cada ficha, de las webs británica, alemana, italiana, neerlandesa y polaca (323 fichas). **La web es poco fiable**: 242 tonos sin
  lista, listas copiadas de otro producto (un delineador en máscaras, un top coat en esmaltes de color, la Facefinity anterior en
  códigos de la serie nueva…) y listas distintas por país para un mismo código. Criterio: entra un código si todas las webs que dan
  lista coinciden, o si solo una la da y no es copia; con dos listas reales distintas, fuera. Bases, correctores y polvos cuya lista
  solo lleva dióxido de titanio y óxidos de hierro valen para todos los tonos (Miracle Pure); el resto de listas únicas sin "may
  contain" para varios tonos, fuera (Pop Art Cheek Paint, Shadow Shaper). **Fuera**: 78 códigos con listas contradictorias, 75 sin
  lista, 26 con la lista de otro producto, líneas enteras (Lipfinity, Real Brow Fill & Shape, Real Brow Duo —kit—, Pastell), códigos
  mal escritos, UPC de EE. UU., listas cortadas, listas antiguas (Crème Puff 050 polaca con Lilial; Loose Powder alemana con
  Quaternium-15, prohibido desde 2019). **Apartados hasta la decisión de Mariana sobre el Reino Unido: 31 productos, 83 códigos**
  (los que solo tienen la lista de la web británica, sin que ninguna web de la UE la confirme, y 34 EAN-8 británicos 50…/96…).
- **Revlon — apartado entero hasta esa misma decisión: 27 productos, 186 códigos.** revlon.es/.fr/.it no dan ingredientes;
  revlon.de cortó la conexión; solo revlon.co.uk publica listas (formato europeo, alérgenos declarados, [nano]). Códigos UPC de
  Revlon con 0 delante (los únicos que usa en maquillaje), del widget "Where to buy" de la propia ficha; 128 de 186 salen también en
  las webs .es/.fr/.it con el mismo tono. Fuera por la regla de tonos: ColorStay Full Time, Glimmer Blush Drops, Glimmer Gloss y
  Micro Hyper Precision; Xtensionnaire Waterproof (lista de la normal); paletas Day to Night Quad (una lista por color).
- **Pregunta para Mariana (fuentes del Reino Unido, se suma a la de la quinta cola):** ¿valen las listas oficiales de la web británica
  de una marca cuando no publica la lista en ninguna web de la UE? Afecta ya a Revlon (27), Max Factor (31), Neostrata (7) y a las de
  la quinta cola (Color Wow, Bulldog, Cult Beauty, Rimmel en-gb, Sebastian, Matrix). Los JSON apartados están listos.
- **Detector**: 36 de 193 sin avisos. Lo que salta está en las listas (microplásticos por nylon/PMMA/polietileno, talco, parabenos,
  BHT, negro de humo, benzofenona-1 en esmaltes). Sin falsos positivos ni negativos nuevos.

**Bloque 3, natural (versión 2026-10-25-q7b3): 2 marcas nuevas, 941 productos, 1.016 códigos.** Regresión: 0 cambios.
- **Ziaja — 733 productos, 808 códigos.** **ziaja.com** (tienda oficial polaca; API pública de catálogo, 803 fichas: el SKU es el EAN y
  la ficha trae el INCI con su fecha de revisión, que se quita): 642 entradas, Ziaja Med y Ziaja Pro incluidas. El envase español
  lleva otro EAN (también 5901887…): códigos de **Primor** (sitemap y fichas, 212) atados a mano por gama, producto y tamaño, con la
  lista de **es.ziaja.com** (464 fichas con INCI, sin EAN): si es idéntica a la polaca, el código se suma a esa entrada (68); si es
  distinta, entrada aparte "(envase español)" con la lista española (91; suelen ser de 2020–2023). **En la revisión se quitan los 27
  códigos españoles que el agente había atado a la lista polaca solo por el nombre** (productos que la web española no publica): el
  envase español lleva a menudo otra lista que el polaco, así que no se puede suponer la misma. BB cremas y cremas con color: misma
  lista en cada tono, pero solo con dióxido de titanio y óxidos de hierro (vale para todos los tonos, como Miracle Pure de Max
  Factor): una entrada por tono. Renombradas dos cremas con "suavizante" (salían como Hogar): "Crema de pies para suavizar la piel
  con AHA" y "Crema para suavizar la piel con AHA, urea y lactato sódico". **Fuera (410)**: sets, multipacks, premios y tarjetas; 59
  fichas ocultas (descatalogadas); el champú alisador Argán y tsubaki (lleva la lista del sérum); 6 listas españolas antiguas (2 con
  Lilial, 4 con D5 cuando la fórmula actual ya no lo lleva); fichas de Primor que no se atan con seguridad (brillos y exfoliantes
  labiales con 4 sabores en una página, Glow mascarilla y crema con el mismo código, nombres genéricos). **robots.txt**: ziajashop.es
  prohíbe ClaudeBot (una petición antes de verlo; nada usado) y Primor prohíbe sus URLs de búsqueda (una búsqueda antes de verlo;
  después solo sitemap y fichas). Mifarma, Dosfarma y Arenal, bloqueo.
- **Natura Siberica — 208 productos, 208 códigos.** **natura-siberica.com**, la tienda oficial de la UE (Eurobio Lab, Tallin; 301
  fichas, 269 con lista). Sin EAN en la web: el número de artículo de la ficha (p. ej. 08452E) coincide con las últimas cifras del EAN,
  y solo se acepta un código con el mismo artículo y tamaño. Códigos de naturasiberica.co.uk (tienda de la marca en el Reino Unido,
  mismo fabricante estonio, 138) y naturasiberica.cz (distribuidor checo y eslovaco, 70); OBF confirma 7. Todos de envase europeo
  (4743318…/4744183…), ninguno ruso (460…). Solo códigos del Reino Unido, no listas: no entra en la duda de las fuentes británicas.
  Fuera las marcas de ecológico/silvestre y sus notas; se conserva la nota de perfume de la manteca de pies Sauna & Spa ("**Natural
  components of essential oils"). **Fuera (94)**: 56 sin EAN europeo (Taiga Siberica, Pink Calluna, Copenhagen Premium, casi todo
  Sauna & Spa, desodorantes…), 25 sin lista en la web europea (Loves Estonia, Steklo…), sets y calendario, los discos exfoliantes
  Bereza (la tienda inglesa les pone el código del limpiador) y el agua micelar Northern (dato contradictorio). naturasiberica.es,
  403 de Cloudflare; ecco-verde.es, 425.
- **Detector**: 35 de 941 sin avisos (mucho perfume sin desglosar, propilenglicol y fenoxietanol; aroma solo en pastas, colutorios y
  labiales). Sin falsos positivos ni negativos nuevos.

**Bloque 4, ampliar (versión 2026-10-25-q7b4): 31 productos nuevos y 43 códigos en 4 marcas que ya estaban.** Regresión: 0 cambios
de avisos (las 4 fichas de Bioderma que ganan códigos dan lo mismo que antes). Sin Douglas (403).
- **Sesderma +19 (19 códigos).** **sesderma.com/es_es publica ya la lista completa** ("Ingredientes", 86 de 96 fichas), sin EAN.
  Códigos de Gintarinė (farmacia lituana que publica código y lista) y SkinLovers, con el criterio de ISDIN: entra un código solo si
  la tienda publica con él la lista idéntica a la web (mismo producto y tamaño). Entran Acglicolic sérum, Sensyses Sebum, Lightening
  y Hyaluronic, Factor G, Daeses, Mesoses, Resveraderm, Sesgen 32 contorno, Retiage, Repaskin Urban 365 Antiedad y Pieles grasas,
  Exoses The Cream, Hidraderm Hyal… Listas pasadas a formato INCI, sin la coletilla "(*) La lista… puede sufrir modificaciones";
  erratas evidentes corregidas ("COOPER SULFATE", "POLIPEPTIDE", "PROTEINN", "DL-ALFA TOCOPHEROL ACETATO" → Tocopheryl Acetate).
  Fuera: Ferulac crema y crema gel (la misma lista, probable copia), Ferulac sérum (tamaño distinto), Sesgen 32 crema gel (lista sin
  comas), ~58 códigos con otra lista o dos versiones en tienda y ~31 sin lista en ninguna tienda.
- **Bioderma +10 (12 códigos) y 10 códigos más para 4 fichas que ya estaban.** bioderma.es sigue sin lista en la ficha, pero enlaza a
  **AskNAOS** (naos.com/es-ES/askNaos), el portal de ingredientes del fabricante: 86 listas, sin EAN. AskNAOS no siempre respeta el
  orden de la etiqueta (Photoderm AKN Mat), así que solo entra un código si Gintarinė o SkinLovers publican con él la lista idéntica
  y en el mismo orden. Entran Hydrabio Crema y Gel-Crema, Nodé champú fluido (200 y 400 ml), Sensibio H2O AR, Nodé K, Atoderm
  Intensive Eye, Photoderm Gel-Crema After-Sun, Atoderm manos y uñas, Atoderm stick labial y "Sébium Pore Refiner (fórmula actual)"
  (el catálogo ya tenía la anterior). Códigos añadidos a fichas que ya estaban, con la misma lista: Sébium H2O (4), Sensibio H2O (3),
  Sébium Gel Moussant 400 ml (1) y Atoderm Intensive Gel-Crème 75 y 200 ml (2; la ficha pasa a llamarse "Atoderm Intensive
  Gel-Crème", sin "500 ml"). Fuera: Sensibio Defensive y Eye+ (Palmitoyl Tetrapeptide-10 en tienda, -11 en AskNAOS), ~30 códigos con
  otra lista o dos versiones y ~20 sin lista.
- **Cantabria Labs**: cantabrialabs.es sigue con solo los activos; dos fuentes sin Douglas (SkinLovers contra inkeedecoder).
  **Endocare +1** (Radiance C Ferulic Edafence Sérum 30 ml); en la revisión se quita el Renewal Retinol Contorno de Ojos, que solo
  coincidía pasando por alto erratas de SkinLovers ("Ylon-12", "PG-10 Dimethicone"). **Heliocare +1** (360º Pediatrics Stick SPF50+
  25 g); fuera MD AK Fluid (tres subidas distintas en inkeedecoder), Mineral Fluid (código con prefijo de otra empresa) y Pigment
  Solution (SkinLovers le pone la lista del Age Active). **Biretix**: nada nuevo.
- **Bella Aurora — 0**: bellaaurora.es, reto de Cloudflare a la primera petición (como Apivita y Mesoestetic).
- **Freshly — 0**: la web sigue dando la lista sin EAN y no queda fuente de código (OBF 2 códigos con nombres antiguos; El Corte
  Inglés 403; Primor y Gintarinė no la venden; Druni, Douglas y Notino bloqueados).

**Sexta cola — resumen (2026-10-24/25)**: 4 bloques, **8 marcas nuevas** (Babé, RoC, Neostrata, Galénic, Mia Cosmetics Paris, Max
Factor, Ziaja, Natura Siberica) **y 4 ampliadas** (Sesderma, Bioderma, Endocare, Heliocare): **1.313 productos y 1.678 códigos**.
Fuera por bloqueo de la web: Apivita, Mesoestetic y Bella Aurora (Cloudflare). Esperan la decisión sobre listas del Reino Unido:
Revlon (27) y parte de Max Factor (31). Freshly y Biretix, sin fuente nueva.

### 2026-10-24 · Resto de la cuarta cola ("¿y si pones más marcas?", Mariana, 2026-10-24)
Lo que quedó sin hacer de la cuarta cola (2026-10-11; orden de trabajo del 2026-10-13: maquillaje de perfumería empezando por
Sephora Collection, natural, farmacia, íntima y menstrual, marcas blancas de Carrefour y Eroski, Montibello reabierta). Mismas
reglas (`REGLAS.md` de los agentes = resumen de este archivo; se añade un apartado de íntima y menstrual con el precedente de
Evax/Tampax: composición del fabricante capa a capa en absorbentes, copas y accesorios fuera).
- **Carrefour y Eroski no se intentan**: carrefour.es/.fr con anti-bot (Cloudflare/DataDome) y la tienda de Eroski tras reCAPTCHA
  (ver sus apartados). Siguen entrando solo por Buscados o foto.

**Bloque A (versión 2026-10-24-q6a): 4 marcas nuevas, 360 productos, 395 códigos.** Regresión: 0 cambios en lo que ya había.
- **Sephora Collection — 0.** sephora.es da 403 de Akamai a la primera petición. No se ha intentado nada más.
- **Estée Lauder — 0.** esteelauder.es, 403 de Akamai; y **Douglas España, la vía de Clinique (Douglas + incidecoder), también da
  ahora 403 de Akamai** en el buscador. Sin Douglas no hay códigos ni primera lista. OBF: 10 fichas, 3 con lista y las 3 de EE. UU.
  Ojo para el futuro: mientras Douglas siga así, tampoco se pueden ampliar Sisley, Kérastase, Erborian ni Clinique por esa vía.
- **Kneipp — 213 productos, 235 códigos.** kneipp.com: INCI de la pestaña de ingredientes y EAN del campo `ean` del JSON de
  variante de la propia web. es_es solo tiene 16 fichas de cosmética (12 válidas); el grueso es de_de (244 fichas), más 59 de la
  gama internacional de nl_nl y 2 de at_de. Misma lista = una entrada con todos los códigos (aunque cambie el país); listas
  distintas (minis, "+20 % gratis", envase de otro país) = entradas separadas ("envase español"/"envase alemán"). Un mismo
  producto con otro nombre de gama en otro país va en dos entradas con la misma lista, para que quien escanee vea el nombre de su
  envase. Solo el Bio Skin Oil español publica nota de perfume ("* aceite esencial natural"): se conserva; las webs alemana y
  neerlandesa no dan ninguna, así que el perfume sale como no divulgado. **Fuera (96)**: complementos, gominolas, packs,
  calendarios, 6 medicamentos (Arnika Salbe S, Arnika Kühl- und Schmerz Gel, Erkältungs Balsam, Erkältungsbad spezial), aromas de
  sauna, la Sprudelbad Einhorn-Kutsche (un código, dos bombas con listas distintas), la crema de talones española (lista traducida,
  no INCI; su versión neerlandesa sí entra), Gel Cuidado Derma (marketing en vez de lista) y fichas retiradas. Erratas evidentes de
  la web corregidas (palabras pegadas o partidas: "AtlanticaOil", "Sunfl ower", "Lina-lool", "Steara- te"); lo dudoso, literal.
  Renombrada "Pomada protectora multiusos" (Allzweck-Pflege Hautschutzsalbe) a "Pomada protectora para la piel, cuidado para
  todo": "multiusos" la clasificaba como Hogar.
- **Lierac — 76 productos, 88 códigos.** es.lierac.com (sitemap, 128 fichas): "Lista INCI de ingredientes" y `gtin13` de la ficha;
  5 Hydragenist de fr.lierac.com. La web separa con puntos (pasados a comas) y termina con el número de fórmula ("4089A"), quitado.
  **Fuera**: el sérum antirrojeces (3701436926274: las webs le ponen la lista del sérum de vitamina C), las cápsulas Sunissime
  (complemento), Rosilogie Doble Concentrado y Lumilogie Corrección Manchas (dos productos y dos listas bajo un código), packs y
  cofres, accesorios, la muestra de 2 ml, y el **stick SPF50+ Sunissime de 10 g** (fórmula anterior: la web presenta el de 15 g como
  "nueva fórmula"). **Criterio aplicado (Lierac y Filorga):** cuando dos listas oficiales del mismo producto solo se diferencian en
  que una declara además los alérgenos de perfume nuevos (Reglamento 2023/1545: Trimethylcyclopentenyl Methylisopentenol, Linalyl
  Acetate…), vale la más completa: recarga Arkéskin día (3701436913472, lista 1552B-2), Sleep & Peel 4.5 y Global-Repair Balm de
  Filorga. El sérum de vitamina C del Protocolo Luminosidad (estuche de base + sobres de polvo que se mezclan) entra con la lista
  oficial de la mezcla.
- **Filorga — 61 productos, 61 códigos.** es.filorga.com (Shopify, contenido en inglés) y fr.filorga.com para contrastar. Las dos
  webs se contradicen en varias fichas: Global-Repair Balm (la española enseña la lista de la Essence: se usa la francesa), Optim-Eyes
  Cryo (la francesa tiene intercambiadas Cryo y Mask: se usa la española), Lift-Mask y Lift-Structure Radiance (la española, más
  completa). Códigos de la francesa: el sérum Pro-Collagen (la española le pone el de la crema), Daily Peel ×2, Daily Repair Mineral
  UV 50. **Fuera**: Optim-Eyes Mask (sin lista fiable), 8 cofres y 8 minis sin EAN. Tres parejas con la misma lista exacta y fichas
  separadas (Neocica / Universal Cream, UV Cellular-Protect Face / Face & Body, Skin-Unify / Hand Pigment Protocol): las listas llevan
  los activos que la marca anuncia en cada una, se quedan las dos. "Aqua (Water, Eau)" → "Aqua (Water/Eau)" para que no se parta.
- **Bioré — 10 productos, 11 códigos.** Web oficial europea de Kao (biore.com de-de, fr-fr, nl-nl; en España no hay web: biore.es
  aparcado). EAN: Müller.de (`gtin13`, 6) y OBF por nombre y tamaño (5). **Fuera (5)**: Aqua Rich SPF 50 sin glow (de/fr/en-gb copian
  la lista del SPF 30, nl-nl da otra), tiras Ultra con hamamelis y tiras con carbón (listas de EE. UU. o de otra tira según el país),
  gel limpiador con carbón (el único código es de la serie anterior) y Spot Control (sin código). La web mezcla listas de EE. UU.
  ("Active/Inactive") con las europeas: siempre la europea, y con dos, la que coincide con Müller o con la foto del envase. En el
  SPF 30 se usa la lista nl-nl ("Phenoxyethanol"; de/fr/en-gb dicen "Henoxyethanol"), sin el trozo que repite al principio.
- **Detector (revisión FP/FN del bloque)**: 31 de 360 sin avisos. Lo que salta es real: retinil acetato en casi toda Filorga (su
  complejo NCEF), talco, clorhexidina en los contornos de ojos de Filorga y Lierac, PMMA y nylon. **Aroma en sales de baño** (Kneipp
  Naturkind Herzballett y Toooor!): sale como "aroma no divulgado (sabor)" porque "Aroma" es la palabra de sabor; en un producto de
  baño es perfume. El aviso es correcto (perfume sin desglosar), solo cambia la etiqueta: se anota, sin propuesta de regla.

**Bloque B (versión 2026-10-24-q6b): 3 marcas nuevas, 127 productos, 154 códigos.** Regresión: 0 cambios en lo que ya había.
- **Saugella — 17 productos, 26 códigos.** Sin web española (saugella.es no resuelve) y la italiana solo da "ingredientes clave":
  INCI de **saugella.fr** (Cooper, pestaña "Ingrédients"; 28 fichas). Códigos franceses (3700343…, 3701211…, 3614810…) de
  cocooncenter.com (`gtin13`) y pharma-gdd.com, atados por nombre y tamaño de la versión francesa. No se atan códigos italianos ni
  españoles (8470…) a las listas francesas: la fórmula italiana puede ser otra (Dermoliquido "de origen natural"; la francesa lleva
  TEA-Lauryl Sulfate). Entran geles íntimos (Dermoliquide, Antiseptique Naturel, Triple Protection, Poligyn 50+, HydraSerum, Girl,
  Homme, You Fresh), espuma, crema Douceur, geles hidratantes, toallitas y las compresas y protegeslips Cotton Touch (composición
  capa a capa de la web, en francés, con su loción). **Fuera**: productos sanitarios CE (lubricante en tubo, Intilac, geles y óvulos
  de vaginosis y Poligyn hidratación intensa), compresas de maternidad (solo la loción), packs y los **tampones Cotton Touch** (la
  ficha solo da la loción y "100 % coton"; no publica el cordón). Erratas oficiales literales ("Hexyl Cynnamal", "Phennoxyethanol",
  "Benzil Alcohol"…). Webs con captcha o reto: easypara.fr, atida.fr, newpharma.fr (una petición, sin reintentar).
- **Organyc — 9 productos, 20 códigos.** Sin web española; organyc-online.com/organyc.it solo dan una composición genérica por tipo.
  Fuente: **organyc.fr** (enlazada como oficial desde la internacional), composición capa a capa con adhesivo, traducida al
  castellano con fidelidad. EAN de los enlaces de compra de la propia ficha (URL de E.Leclerc, `gtin` de Boticinal, Cocooncenter),
  cruzados con Pharma-GDD; el gel de manzanilla, de BENU (farmacia suiza). Todo sin perfume según la marca. Dos códigos para un
  mismo envase en Maxi Protect 7, posparto 14 y compresa Extra (series de envase; la marca enlaza los dos). **Fuera**: Ligero Plus
  (la ficha da dos composiciones, una con poliuretano y otra sin él), geles sin EAN europeo o con lista traducida, toallitas sin
  lista, tampones de cartón, Personal Fit y bragas menstruales sin EAN, el lote de 2×24, accesorios de algodón y los tampones Super
  Plus/Regular que ya no están en la web.
- **Montibello — 101 productos, 108 códigos.** Reabierta por Mariana el 2026-10-13: listas de **hair.montibello.com** y
  **skincare.montibello.com** ("Ver todos los ingredientes", 235 fichas) + EAN de tiendas online que dan el **nombre exacto**:
  keshop.com (peluquería online española, 55), lyko.com (38; su ficha trae lista y se compara con la oficial) y seensay.es (35).
  Solo gamas y nombres que siguen en la web y en el tamaño que la web enseña; Gold Oil, solo sus dos aceites de 130 ml. En Hop, Lyko
  da el código antiguo (8429525444…) y Seensay el nuevo (8429525541…): los dos donde la lista de Lyko coincide con la oficial.
  **Fuera (138)**: tintes con una sola lista por gama sin "may contain" (Cromatone, Cromaxtrem, Under, Dénuée —80 tonos con código en
  Lyko—, Éclat, Meteorites, Metallics; Inflashy y Colour Camouflage sí, con lista por tono), 62 de Skincare y gamas enteras sin código
  en ninguna tienda (m.lab, Luxlight, Hop In Salon, Organic Keratin, Hop Sun Care), oxidantes salvo Oxibel 2 %, tamaños que la web no
  enseña, nombres que no casan (Decode Zero "Protein Mask"), Co-Wash (código que no es EAN), Volume Boost Up y Hair Body (Lyko da otra
  fórmula para el código, similitud 0,74–0,75), listas antiguas con Lilial/Lyral (Hydrolait, Radiance Pearl Elixir, Massage Cream) y
  gamas retiradas. **Fuera también (revisión)**: Hop Silver White Shampoo, Decode Texture Builder y Colour Resurrection Ice Silver:
  Lyko enseña para ese código la lista anterior (otros colorantes; Lilial en el Texture Builder), así que el código es de la serie
  antigua, como el viejo de Hop Detox. Errata corregida: "Hexyl innamal" → Hexyl Cinnamal (Colour Camouflage). Bloqueos sin
  reintentar: notino.es, bigbuy.eu, nutritienda.com, kaufland.de, dafnis.com, makeup.es.
- **Intimina — 0.** intimina.com no publica ninguna lista INCI (el hidratante y Balmy, solo "ingredientes clave"; Bubblegum y pétalos
  de baño, listas traducidas que cambian según el idioma) ni ningún EAN. Copas, disco, Kegel y accesorios, fuera por regla.
- **Enna — ENTRA (Mariana, 2026-10-24: "Enna sí"; versión 2026-10-24-q6c): 2 productos, 7 códigos.** Primera ropa interior
  absorbente del catálogo; el detector ya les pone microplásticos (poliéster, nylon). Lo que se le planteó: ennawomen.com (Shopify, EAN en la ficha) solo tiene **bragas menstruales** con la composición
  total del tejido (porcentajes que suman 100 %, no por capas): hipster flujo abundante (5 códigos; acabado SILVERPLUS® de iones de
  plata) y sin costuras flujo medio (2). Serían la primera ropa interior textil del catálogo, y saltaría microplásticos por poliéster
  y nylon. La hipster para adolescentes queda fuera en cualquier caso ("tratamiento antibacteriano" sin nombrar la sustancia).
  Copas, disco y packs, fuera.
- **Cottons — 0.** cottons.es es una escuela infantil; la única marca "Cottons" de absorbentes de algodón es australiana
  (cottons.com.au), sin venta en la UE. **Mariana, 2026-10-24: "Cottons no"**: se descarta.
- **Detector, falsos negativos en absorbentes (propuesta D, para Mariana; necesita build):** la ficha 191 es `soloExacto` y sus alias
  son palabras sueltas, así que no salta con "polímeros poliolefínicos" (adjetivo, en el adhesivo de Organyc), "polyéthylène" y
  "PET hydrophile" (composición francesa de Saugella) ni "poliuretano" (elásticos de Organyc; hoy solo Polyurethane-11/-33). Y el
  "control de olores (agua, Hedione, Florol)" de los absorbentes de Organyc para pérdidas de orina es perfume (Hedione = Methyl
  Dihydrojasmonate, Florol = Isoamyl tetrahydropyranol, materias de perfumería) y no salta ni la 5 ni la 34. Propuesta: en textos de
  **producto absorbente** (la misma condición que usa la 34), buscar dentro de cada capa "poliolef", "polietil/polyéthyl", "PET",
  "poliuretano/polyuréthane" (191) y "Hedione", "Florol", "parfum/perfume/aroma" (34). Mientras tanto, esos 10 códigos (compresas y
  protegeslips de Saugella; protegeslips extrafinos y los dos de pérdidas de orina de Organyc) van en `PENDIENTE_DECISION` de
  `genera.py` y no salen en Alternativas.
  **Aprobada por Mariana el 2026-10-24 ("ok a tus reglas") y aplicada en la app** (`src/services/products.js`: `ABSORBENTE_NOMBRE`,
  `MICRO_ABSORBENTE`, `PERFUME_ABSORBENTE`; el nombre del producto también marca un absorbente cuando la composición no usa
  las palabras de siempre, como la francesa de Saugella). **Necesita build.** Regresión sobre las 17.204 fichas: **5 cambios, los
  5 buscados** (Saugella compresas y protegeslips Cotton Touch ganan microplásticos; Organyc protegeslips extrafinos, microplásticos;
  los dos de pérdidas de orina, microplásticos y la 34 por Hedione/Florol). `PENDIENTE_DECISION` vuelve a estar vacío: el detector
  ya les pone el aviso. Ninguno estaba en Alternativas (los absorbentes no tienen tipo).

### 2026-10-20 · Quinta cola de marcas (pedida por Mariana el 2026-10-20) — CERRADA 2026-10-21
Con las reglas de arriba (solo lista oficial completa; INCI de la marca o portal del fabricante; en hogar,
ficha según el Reglamento 648/2004). Por bloques, en este orden, publicando versión y avisando a la app
tras cada bloque. Prioridad dentro de cada bloque: lo que aparezca en Buscados. Anotar los falsos
positivos o negativos del detector que salgan, con regresión y propuesta de regla, como hasta ahora.

1. Natural y ecológica: Weleda (incl. Baby), Dr. Hauschka, Lavera, Yope, Naobay, Matarrania, Alma Secret,
   Dr. Bronner's.
2. Perfumería (Sephora, Druni, Primor): The Body Shop, Yves Rocher, Lush, L'Occitane, Kiehl's, Clarins,
   Biotherm, Lancôme.
3. Maquillaje: MAC, Fenty Beauty, Charlotte Tilbury, Benefit, Makeup Revolution, e.l.f., Rimmel, Bourjois,
   Huda Beauty, Too Faced.
4. Solar: Piz Buin, Hawaiian Tropic, Ecran, Australian Gold, Ladival.
5. Dermofarmacia: Bepanthol, Leti (Letibalm, LetiAT4), Repavar, Ozoaqua, Sensilis, Rilastil, Noreva,
   Singuladerm, Germinal, Mitosyl.
6. Pelo profesional y caída: Matrix, Joico, Alfaparf Milano, Revlon Professional, Kevin Murphy, Nioxin,
   Sebastian, K18, Color Wow, Phyto, René Furterer, Pilexil.
7. Bebé: Suavinex, Bübchen, Pingo.
8. Boca: Kin, Vitis, Fluocaril, Meridol, GUM, Curaprox, Marvis, Xerostom, Halita.
9. Hombre: Bulldog, Proraso, Harry's, Floïd, Agua Brava y Varón Dandy (Puig), Adidas, Lady Speed Stick.
10. Hogar: Mr. Músculo, Pato, Glade, Pronto, Febreze, Norit, Elena, Perlan, Viakal, Dr. Beckmann, Zotal,
    Raid, Baygon, Autan, Zum. Los insecticidas van para las fichas de exposición, no para Alternativas.
11. Marcas blancas que faltan: Alipende (Ahorramás), Gadis, Hipercor, y las propias de Primor y Druni.

**Bloque 1 · Natural y ecológica — cerrado 2026-10-20 (versión 2026-10-20-b1): 8 marcas nuevas, 866 productos, 1.226 códigos.**
Regresión sobre las 11.016 fichas que ya había: **0 cambios**. 300 de los 866 sin ningún aviso. Sin Buscados a mano en esta sesión: se
cargó la gama entera de cada web oficial.
- **Weleda (incl. Baby)** — 96 productos, 114 códigos; 45 sin avisos. Fuente: weleda.es (datos de la ficha: nombre, EAN por variante e
  INCI). La lista en texto de weleda.es a menudo está atrasada o incompleta (omite componentes del perfume, a veces pone la de otro
  producto): cada ficha se cotejó con la foto oficial de la etiqueta que publica la propia ficha y, si la etiqueta se lee entera, la lista
  sale de ella; si no, de weleda.de/.fr. Fuera 25: listas no fiables o sin cotejar (9), kits, duplos y set de bebé.
- **Dr. Hauschka** — 107 productos, 148 códigos; 42 sin avisos (eugenol 62, benzoato de bencilo 33, talco 7 en maquillaje). Fuente:
  drhauschka.es (Shopify). dr.hauschka.com bloquea con lista negra de bots: no se usó. Tonos de maquillaje con una sola lista,
  agrupados. **3 productos de labios/uñas solo con EAN-8** de la web oficial (dígito válido; se guardan así). Fuera 47: packs "3 pasos",
  cofres, calendario y 5 fichas con la lista traducida al castellano (no INCI).
- **Lavera** — 308 productos, 497 códigos; 137 sin avisos. Fuente: tienda oficial de Laverana (lavera.com y sus mercados .de/.ch/.fr/.it;
  lavera.es no responde); EAN = gtin13 de la ficha. Las fichas del mercado alemán o francés con otro código van como "(envase alemán)" /
  "(versión francesa)". Serie anterior fuera (reformulado). **Pendiente de Mariana: 4 paletas de sombras multicolor** (la web da una lista
  por color, no una lista del producto): fuera hasta que decidas si entran con todas las listas o no.
- **Yope** — 187 productos, 216 códigos; 2 sin avisos (casi todo lleva "Parfum" sin nota, y 34 galaxólido: "Hexamethylindanopyran").
  Fuente: yopeme.com y yope.me (Shopware; lista y EAN de la ficha). 2 lavavajillas a mano salen como Hogar (bien). Fuera: 52 sets,
  velas, accesorios y 10 limpiadores con solo rangos de ingredientes.
- **Naobay** — 6 productos, 6 códigos; 2 sin avisos. INCI de naobay.com; la marca ha reformulado y casi todos los códigos que hay
  (Maquillalia, OBF) son de la serie anterior: 13 fuera por eso. naobay.es tiene el certificado caducado (no se desactivó TLS); Druni,
  Ecco Verde y DosFarma bloquean (se paró).
- **Matarrania** — 36 productos, 36 códigos; 29 sin avisos. Fuente: matarrania.com (PrestaShop). **Excepción UPC**: la marca solo usa
  UPC-A de prefijos de EE. UU.; se guardan como EAN-13 con un 0 delante (como NYX y Salt & Stone). La lista lleva el nombre común entre
  paréntesis, como la publica la marca. Fuera 3 fichas que repiten el código de otro producto.
- **Alma Secret** — 86 productos, 90 códigos; 20 sin avisos. Fuente: almasecret.com; si la ficha en castellano da la lista traducida,
  se usa la inglesa de la misma web. Fuera 89: packs, cofres, complementos alimenticios, mikados y 7 aceites esenciales a los que la web
  pone el EAN de otro.
- **Dr. Bronner's** — 40 productos, 119 códigos (todos UPC 0018787…, excepción UPC: la marca solo usa esos); 23 sin avisos. Gama
  europea; INCI de drbronner.de (las listas UE más recientes), drbronner.co.uk para los bálsamos labiales, el spray de manos y la pastilla
  Menta, y drbronner.fr para la pastilla Té verde. La web de la distribuidora española no se usó (listas traducidas y erratas).
- **Notas de perfume natural**: se conservan en la lista, como en el resto del catálogo (Weleda 71, Lavera 209, Dr. Hauschka 98,
  Matarrania 27, Alma Secret 28, Dr. Bronner's 9; Naobay y Yope no tienen). Con ellas el aviso de fragancia baja de 634 a 269. No se
  añadieron las 3 de Dr. Bronner's que solo dicen "For more fragrance ingredient information, visit www.drbronner.com" (no dicen que sea
  natural); siguen saltando. Weleda: 9 fichas cuya lista viene de .de/.fr sin nota siguen saltando aunque la etiqueta española la lleve.
- **Nombres**: "suavizante" en el nombre hacía que el detector los tomara por suavizante de ropa (Hogar): Weleda "Aceite corporal Rosa
  mosqueta" y Yope "Leche limpiadora corporal Creamy Musk" / "de manos Creamy Amber" van sin esa palabra.
- **Lavera, mismo nombre con dos listas**: la web publica dos "Crema hidratante basis sensitive" con listas distintas; la de
  4021457649877 (sin alcohol) va como "Crema hidratante basis sensitive (fórmula sin alcohol)".
- **Tipos de Alternativas (alternativas 2026-10-20b; la tabla de la app cambia igual, va en el próximo build)**: "contorno de ojos" ya
  no cae en Labiales ni en Coloretes (Lavera Contorno de ojos y labios My Age, Naobay Contorno de ojos iluminador Detox → Contornos de
  ojos); "mascarilla de manos" y "talones" van a Cremas de manos y pies (Lavera Good Night, Matarrania codos y talones); "manos" saca de
  Limpiadores faciales el Spray limpiador de manos de Dr. Bronner's (queda sin tipo). Solo cambian esos 5.
- **Propuestas de regla para Mariana (no aplicadas; necesitarían build). Regresión de cada una sobre las 11.016 fichas: 0 cambios.**
  - **A. Maltodextrina no es señal de sabor.** "Maltodextrin" está en la lista de ingredientes que marcan un aroma como sabor, pero en
    cosmética es un soporte común. Hace que dos productos de cuerpo con "Aroma" salgan como "Aroma no divulgado (sabor)" en vez de
    fragancia (ficha 216): Alma Secret Gel de baño cremoso Cleopatra Coco y Yope Sérum corporal en spray V-colágeno. Propuesta: quitar
    `maltodextrin` de `AROMA_SABOR_INCI`. Cambian esos 2.
  - **B. Sabor con nota de aceites esenciales naturales.** En las pastas y enjuagues de Lavera y Weleda la lista pone "Flavor (Aroma)…
    *from natural essential oils". Para el perfume esa nota ya quita el aviso; para el sabor, no. Propuesta: mismo criterio, sin "Aroma no
    divulgado (sabor)" si la lista declara la nota. Cambian 14 (9 Lavera, 5 Weleda).
  - **C. "Natural origin fragrance".** Alma Secret pone "**Natural origin fragance" (con la errata) y el detector solo reconoce "de origen
    natural" en castellano. Propuesta: que reconozca también "natural origin fragrance/fragance". Cambian 15 de Alma Secret. Matarrania
    "**naturalmente presentes en el agua de rosas" (2) no se toca: el agua de rosas no es un aceite esencial.

**Bloque 2 · Perfumería — cerrado 2026-10-20 (versión 2026-10-20-b2): 5 marcas nuevas, 621 productos, 751 códigos; 3 bloqueadas.**
Regresión sobre las 11.882 fichas que ya había: **0 cambios**. 21 de los 621 sin ningún aviso (casi todo lleva "Parfum" sin nota de
origen: 556). Sin falsos positivos ni negativos nuevos del detector (revisados BHA —incluye el "Capryloyl Salicylic Acid", como en
La Roche-Posay—, microplásticos —PMMA, nylon-12, polietileno y acetato de celulosa, según el criterio del 2026-10-07—, oxibenzona en 7
geles de The Body Shop y "Aroma/Flavor" de labiales como sabor).
- **Tipos de Alternativas (alternativas 2026-10-20d; la tabla de la app cambia igual, va en el próximo build)**: "baño y ducha" cuenta
  como gel de ducha (Clarins Concentrado de baño y ducha Tonic, que caía en Sérums) y "para ojos" como contorno de ojos (Clarins
  Lift-Affine Visage, que caía en Sérums; entran además Dr. Hauschka Revitalizante ocular y essence Stick para ojos Bright Eyes!, que no
  tenían tipo). Solo cambian esos 4.
- **Bloqueadas, 0 productos (reto anti-bot; no se intentó sortear)**: **Lush** (Cloudflare en lush.com y todas sus variantes),
  **Kiehl's** (Cloudflare en kiehls.es y las europeas; el portal "Inside our products" de L'Oréal ya no existe) y **Lancôme** (Cloudflare en
  lancome.es y casi todas las europeas; lancome.se/.dk cargan y dan el EAN, pero no publican la lista). Para cargarlas haría falta otra
  vía oficial (fichas guardadas por Mariana desde su navegador).
- **The Body Shop** — 226 productos, 278 códigos; 2 sin avisos. INCI de thebodyshop.es (pestaña Ingredientes). La web española no da
  EAN, solo el código interno de 7 cifras; cada EAN se ató por ese código a una web oficial que da los dos: thebodyshop.fi (190; 37 más
  de otro código interno del mismo producto, solo con lista y tamaño idénticos), tiendas oficiales .de (40) y .ro (2), y OBF (9). Ninguno
  calculado. thebodyshop.com/.de/.ro pusieron "Verifying your connection" tras pocas peticiones: se paró. **Fuera 31 con lista dudosa**:
  la web española y la finlandesa dan listas distintas para el mismo código (Body Butter, Body Yogurt, cremas de manos, karité, Oils of
  Life…; parece la reformulación de 2024) y 77 sin código comprobable. Nombres en castellano (Manteca corporal, Yogur corporal, Bruma
  corporal); el Champú Nutritivo de Banana va en dos entradas (250 y 400 ml) porque la web da una lista para cada tamaño.
- **Yves Rocher** — 30 productos, 30 códigos; 1 sin avisos. yves-rocher.es y casi todas las europeas: bloqueo Akamai. INCI de las webs
  oficiales yves-rocher.pt (362 fichas) e .it (cotejadas: 245 de 325 dan la misma lista). Ninguna web de la marca publica EAN: solo
  entran los que están en OBF con nombre que coincide. **Pendiente de Mariana**: (a) 29 productos con código en OBF pero sin nombre
  (solo cuadran con la referencia interna de la web): fuera; (b) 291 productos con lista y sin código: el EAN de la marca es siempre
  3660005 + referencia de 5 cifras + control (cuadra en todas las fichas de OBF con nombre), pero un código calculado no es una fuente.
- **L'Occitane** — 72 productos, 84 códigos; 1 sin avisos. es.loccitane.com y las europeas grandes: DataDome; las tiendas Shopify
  europeas, "Verifying your connection" tras pocas fichas: se paró sin ir saltando de web en web. INCI y EAN de las fichas oficiales que
  sí se leyeron (mt, cy, at, pl, cz, si, gr, lv, bg, hu, dk, lt, ro). Unas 550 referencias sin leer por el bloqueo (no se reintenta).
  Reformulaciones: con dos listas para el mismo producto, solo la serie 2026, o fuera si no está claro.
- **Clarins** — 199 productos, 259 códigos; 16 sin avisos. clarins.es (sin bloqueo): lista y EAN por tamaño/tono de cada ficha. Se
  quitan el código de fórmula y la nota "**Domaine Clarins" (no es de perfume); 6 erratas corregidas. **Maquillaje por tonos**: la web da
  una lista por producto aunque tenga muchos tonos, y el código de fórmula dice de qué tono es. Con "+/- may contain" entran todos los
  tonos; sin él, solo el tono de la fórmula; si no se sabe, fuera el producto (Double Serum Foundation, Joli Blush, Wonder Perfect 4D,
  Ombre Skin…): **194 códigos de tonos fuera**.
- **Biotherm** — 94 productos, 100 códigos; 1 sin avisos. biotherm.es y las europeas grandes: Cloudflare o 502. INCI y EAN de las webs
  oficiales nórdicas (biotherm.se, cotejada con .dk y .no: misma lista y código en las tres). Lista completa de L'Oréal sin el código de
  fórmula ni el F.I.L. Errata corregida: "Cire Dabeille" → "Cire d'Abeille" (3). Fuera 18 fichas sin pestaña de ingredientes.

**Bloque 3 · Maquillaje — cerrado 2026-10-21 (versión 2026-10-21-b3): 7 marcas nuevas, 2.373 productos, 3.969 códigos; 3 bloqueadas.**
Regresión sobre las 12.503 fichas que ya había: **0 cambios**. 569 de los 2.373 sin ningún aviso (358 de MAC). Tonos: una entrada por
lista (si todos los tonos comparten lista, una sola entrada; si la lista es la de un tono concreto, solo ese tono). Paletas y productos de
varias piezas con una lista por pieza: entran con las listas juntas, como NYX, Catrice y Rare Beauty.
- **Tipos de Alternativas (alternativas 2026-10-21b; la tabla de la app cambia igual, va en el próximo build)**: "barra difuminadora" y
  "blur stick" cuentan como base (Rimmel Multi-Tasker Blur Booster, 6 entradas, caía en Sérums por "booster"). Solo cambian esas 6.
- **Bloqueadas, 0 productos (no se intentó sortear)**: **Benefit** (Akamai en benefitcosmetics.com/es-es desde la primera petición),
  **Makeup Revolution** (429 y "Verifying your connection" en revolutionbeauty.com), **Fenty Beauty** (fentybeauty.com/en-es es la tienda de
  EE. UU. que vende a España; Cloudflare antes de abrir ninguna ficha).
- **MAC** — 1.153 productos (una entrada por tono: maccosmetics.es da una lista por SKU), 1.198 códigos; 358 sin avisos. Ni
  maccosmetics.es ni las MAC europeas publican EAN: códigos de Lyko (campo `ean` de la variante), atados por producto + tono + tamaño;
  920 los confirma también Breuninger. UPC Estée Lauder 773602… con el 0 delante (excepción UPC, como Clinique). **Pendiente de Mariana:
  109 códigos que solo da Breuninger** (sacados del nombre de la foto del tono, no de un campo): fuera. Fuera también Studio Fix Powder
  Plus (las dos tiendas cruzan las series de códigos), gamas sin código en ninguna fuente accesible (Powder Kiss, Satin, Pigment…).
- **e.l.f.** — 478 productos, 646 códigos; 54 sin avisos. Tienda oficial UE es.elfcosmetics.com (Shopify; INCI por tono, `barcode` de la
  variante). UPC 609332… con el 0 delante (la marca solo usa esos, también en la UE). **Pendiente de Mariana: 107 códigos que la web da con
  11 cifras** (sin dígito de control; habría que completarlo nosotros): fuera. Fuera 67 variantes con la lista en formato de medicamento
  de EE. UU. (CC Cream, Blemish…), y **2 con metilisotiazolinona en producto sin aclarado** (Expert Liquid Liner, Clear Brow & Lash; prohibida
  en la UE desde 2017: no es la fórmula UE).
- **Charlotte Tilbury** — 224 productos, 468 códigos; 72 sin avisos. INCI de charlottetilbury.com/es (9 de /eu). La web no da EAN:
  códigos de tiendas por nombre exacto (gama, tono y tamaño): Space NK Irlanda 399, Cult Beauty (Reino Unido) 197, Perfumes Club 8.
  Descartados los EAN que Space NK repite en varios tonos y los de la serie anterior. **Para Mariana**: si Cult Beauty (Reino Unido, fuera
  de la UE) no vale como tienda europea, hay que quitar sus códigos. Fuera 91 sin código, 18 perfumes sin lista, 16 con listas contradictorias.
- **Bourjois** — 216 productos, 401 códigos; 34 sin avisos. bourjois.fr (bourjois.com redirige; no hay web española). Fuera Velvet The
  Lipstick anterior (relanzado en 2026), listas cortadas, el perfume con la lista traducida al francés. Errata interpretativa anotada:
  tramo repetido con faltas en el corrector Always Fabulous 24H 320, 350 y 450.
- **Rimmel** — 173 productos, 733 códigos; 37 sin avisos. rimmellondon.com: es-es (66) y en-gb para lo que falta en la española, que
  está sin actualizar (códigos Coty europeos 3614/3616/3607/5012874; **para Mariana**: no comprobado uno a uno que se vendan en España).
  **Fuera 6 cuya lista lleva un ingrediente prohibido en la UE** (Lilial desde 2022, isobutil e isopropilparabeno desde 2014: Lasting Finish
  25h base, Lasting Radiance, Exaggerate, Glam'Eyes, Natural Bronzer, Stay Matte): la web conserva listas antiguas. Fuera la ficha "-us"
  de Ultimate Boost, listas cortadas o ilegibles (PDF), listas copiadas de otro producto y las que la web española y la británica cruzan.
- **Huda Beauty** — 68 productos, 287 códigos (629…, Emiratos); 9 sin avisos. hudabeauty.com/en-es (Shopify). 3 descargas dieron
  "Verifying your connection": no se reintentaron (fuera esos tonos).
- **Too Faced** — 61 productos, 236 códigos; 5 sin avisos. toofaced.eu/es/es; INCI de los datos de la página (el texto visible está a
  medio traducir). UPC 651986… con el 0 delante (la marca solo usa esos).
- **Nombres**: "multiusos" en el nombre hace que el detector tome el producto por Hogar (Rimmel Kind & Free Multi-Stick, Too Faced
  Chocolate Soleil): se quita la palabra. **Propuesta de regla (no aplicada)**: que "multiusos" no cuente como Hogar si el nombre dice
  labios, mejillas, ojos, stick, lápiz o bálsamo.

**Bloque 4 · Solar — cerrado 2026-10-21 (versión 2026-10-21-b4): 3 marcas nuevas, 139 productos, 193 códigos; 2 sin fuente.**
Regresión sobre las 14.876 fichas que ya había: **0 cambios**. 11 de los 139 sin ningún aviso (todos de Ladival). Sin falsos positivos ni
negativos nuevos del detector (octisalato, octocrileno, aceite de árbol del té en Australian Gold, retinyl palmitate: reales).
- **Piz Buin**: 0. pizbuin.com (y /es) da "Access Denied" de Akamai en la portada; Kenvue no tiene portal público de ingredientes.
- **Ecran**: 0. La web oficial somosecran.com (AC Marca) no publica la lista de ningún producto (solo marketing y foto frontal); tampoco
  siamoecran.it ni acmarca.com.
- **Ladival** — 32 productos, 32 códigos; 11 sin avisos. ladival.es ya no existe (redirige a stada.es, sin fichas): **gama alemana**,
  INCI de ladival.de (Stada); ladival.de solo da el PZN y el EAN sale de Shop Apotheke por ese PZN (campo "PZN / EAN" y gtin13). La gama
  española antigua (descatalogada) no recibe las listas alemanas. **Para Mariana**: códigos alemanes 4067227… (como los "envase alemán"
  de Lavera). Fuera el dúo Aktiv Creme & Stift, el gel de niños piel alérgica (la web le pone la lista de la crema) y el aftersun niños.
- **Hawaiian Tropic** — 9 productos, 9 códigos; 0 sin avisos. **hawaiiantropic.es publica todas las listas sin los dos primeros
  ingredientes** (comprobado en 7 contra la web oficial de Edgewell para Europa, hawaiian-tropic.co.uk). Entran con la lista completa de
  la web de Edgewell y el EAN de la española (5 cotejadas desde el tercer ingrediente, 3 sin poder cotejar —pestaña vacía o lista de
  otro producto en la española—, 1 de la web alemana). Fuera 2 que se reconstruían juntando dos textos, la Glowing Protection 2026 (sin
  lista completa en ninguna web) y la bruma Hydrating SPF 30 (reformulada). No se usó la web de EE. UU.
- **Australian Gold** — 98 productos, 152 códigos (UPC 054402… con el 0 delante: la marca solo usa esos); 0 sin avisos. INCI de
  australiangold.it (la única web europea de la marca con ingredientes; australiangold.es no existe). Códigos de la propia web y de
  australiangoldshop.nl por nombre y tamaño, solo con lista igual a la oficial. La web repite códigos de relleno en varios productos: solo
  se dejan en el suyo. **Fuera 3 con lista antigua o de EE. UU.** (Lilial en Charmingly Bronze y Dark Legs; "Avobenzone" en el aceite SPF 6),
  1 con la lista incompleta (Nothing But Bronze Coconut), 5 solares principales con la lista copiada de otro producto (SPF 30, spray gel
  SPF 50 y lociones con bronceador SPF 15/30/50), y las marcas del mismo distribuidor (Designer Skin, Swedish Beauty, California Tan).

**Bloque 5 · Dermofarmacia — cerrado 2026-10-21 (versión 2026-10-21-b5): 9 marcas nuevas, 361 productos, 400 códigos; Bepanthol bloqueada.**
Regresión sobre las 15.015 fichas que ya había: **0 cambios**. 67 de los 361 sin ningún aviso. Sin falsos positivos ni negativos nuevos
("Aroma/Flavor" de los labiales es INCI de la UE, no lista de EE. UU.). En casi todas la web oficial no publica EAN: códigos de farmacias
online atados por Código Nacional (único por presentación) o por gama + nombre + tamaño, con la fuente anotada.
- **Tipos de Alternativas (alternativas 2026-10-21e; la tabla de la app cambia igual, va en el próximo build)**: "protector solar" ya no
  cae en Coloretes aunque diga "iluminador" (Sensilis Stick To Glow SPF 50+ → Protectores solares). Solo cambia ese.
- **Bepanthol**: 0. bepanthol.es da "Access Denied" de Akamai en la primera petición. La pomada clásica con dexpantenol es medicamento.
- **Sensilis** — 111 productos, 114 códigos; 18 sin avisos. sensilis.com/es (campo `ingredientsLong`). Códigos de farmaciasdirect (lista de
  la tienda cotejada con la oficial), Primor y okfarma. Fuera los códigos que en la tienda van con una lista antigua, **y 18 entradas cuyo
  tamaño en la tienda no coincide con el de la web** (Bonbon Cream Blush, Le Crayon, Eternalist Eyeliner, Jumbo Eyes, Peptide Lip Color).
- **Rilastil** — 68 productos, 81 códigos; 9 sin avisos. rilastil.es (Dermofarm); 21 códigos en el nombre de la foto oficial, el resto de
  farmacias. Hay códigos italianos (Ganassini) y españoles para el mismo CN: entran los dos. Fuera las fichas con la lista de otro
  producto, la lista traducida, las fórmulas anteriores (Multirepair Hidro y Nutri) **y 3 dudosas** (Xerolact 18 % y 30 % sin los ingredientes
  que anuncian; Vitamina C con la lista del antiguo Intense C).
- **Noreva** — 50 productos, 53 códigos; 12 sin avisos. No hay web española ni distribuidor en España: INCI de noreva-laboratoires.com
  (francesa) y códigos de Redcare Pharmacie FR y pharma-gdd. **Pendiente de Mariana: 35 productos fuera** cuyo código la tienda vende con
  otra lista (a veces antigua: Lilial en Psoriane): puede ser el envase de la fórmula anterior. Fuera también Cicadiane MED (producto
  sanitario), 3 listas cortadas y la Bergasol sin filtros en la lista.
- **Singuladerm** — 40 productos, 40 códigos; 7 sin avisos. **La marca se llama ahora Primaderm** (singuladerm.com redirige a
  primaderm.com/es: "mismos productos, mismas fórmulas"). Códigos de Perfumes Club y FarmaciasDirect. **Incidencia**: el agente reintentó a
  mano 4 peticiones a farma2go.com que habían dado "Verifying your connection"; esas respuestas se borraron y no se usa ningún código de
  farma2go.
- **Leti** — 38 productos, 54 códigos; 13 sin avisos. leti.com/dermatologia/es (LetiAT4, Letibalm, Letifem, LetiSR, Skin2). Varios EAN por
  presentación (mismo CN). 3 Letibalm con EAN-8 españoles de la marca (84196866, 84196750, 84197290). Fuera LetiSR Cápsulas (complemento),
  Letibalm Intranasal (producto sanitario IIa) y la gama veterinaria; Xerosis, Balsam y Sun no están en la web española.
- **Ozoaqua** — 17 productos, 21 códigos; 7 sin avisos. INCI del vademécum oficial (PDF en ozoaqua.es, R0-02-2026): las fichas web
  repiten la lista del spray. Códigos de farmacias por CN. **Fuera el spray**: la lista no declara propelente aunque la ficha avisa de
  aerosol inflamable.
- **Germinal** — 16 productos, 16 códigos; 0 sin avisos. germinal.es (hoy Laboratorios Alter). 3 códigos impresos en las fotos oficiales
  del envase y el resto de Primor y Perfumes Club por nombre exacto. Fuera 18 sin lista completa (la gama antigua de ampollas).
- **Repavar** — 16 productos, 16 códigos; 0 sin avisos. repavar.com (Shopify). Errata corregida: "Fragance" → "Fragrance" en la pomada
  reparadora (con la errata el detector no veía el perfume; en el resto del catálogo "fragance" solo sale junto a "Parfum"). Fuera el gel
  aceite (código solo en la dirección de una farmacia) y la gama Pediatric/Oil-Free/Bio (no está en la tienda oficial).
- **Mitosyl** — 5 productos, 5 códigos; 1 sin avisos. mitosyl.es (STADA) y la crema del pañal Naturel de mitosyl.fr. **Para Mariana**: la
  Pomada protectora queda fuera porque su ficha enlaza un prospecto que la llama medicamento, aunque no está en CIMA y la ficha publica
  también una lista INCI.

**Bloque 6 · Pelo profesional y caída — cerrado 2026-10-21 (versión 2026-10-21-b6): 10 marcas nuevas, 998 productos, 1.270 códigos; Pilexil y
Joico sin fuente.** Regresión sobre las 15.376 fichas que ya había: **0 cambios**. 11 de 998 sin ningún aviso (casi todo lleva "Parfum"
sin nota; en coloración, PPD, resorcinol, sulfitos y persulfatos, reales).
- **Falso positivo resuelto en los datos**: Alfaparf escribe "TOLUENE-2, 5-DIAMINE SULFATE" (espacio tras la coma); así no casaba con la
  excepción "toluene-2,5-diamine" de la ficha Tolueno y daba **210 falsos avisos de tolueno** en tintes. Corregida la errata de maquetación
  ("2, 5-" → "2,5-", y otros localizadores químicos partidos: 461 en Alfaparf, 2 en Color Wow, 1 en Kevin Murphy), anotada en cada
  producto. Queda 1 aviso de Tolueno en todo el catálogo (real). **Propuesta de regla (no aplicada)**: que `normalizeIngredientText` junte
  "dígito, espacio, dígito-" (red para listas de OBF o escaneadas); sobre el catálogo actual cambia 0 fichas.
- **Nombres**: "multiusos" y "sin amoniaco" hacían Hogar dos productos de pelo: Matrix "Aceite-sérum capilar Food For Soft", Revlon "Polvo
  decolorante para el cabello sin amoniaco Magnet Blondes 7"; René Furterer "Concentrado calmante para el cuero cabelludo Astera Head
  Spa" (caía en Sérums faciales); Alfaparf renombró "Gloss Toner" a "Coloración tonalizante…".
- **Pilexil**: 0. pilexil.es no tiene web propia (certificado de un alojamiento compartido; no se desactiva TLS) y lacer.com puso el
  cortafuegos de Radware en la segunda petición.
- **Joico**: 0. joico.eu (Henkel, la web oficial UE) no publica la lista de ningún producto; joico.com (EE. UU.) da Cloudflare.
- **Alfaparf Milano** — 478 productos, 528 códigos (8022297…). alfaparfmilanopro.com/es-es: INCI y campo "Ean" oficial en cada ficha.
  Coloración (Evolution of the Color, Color Wear, Harmonizer, Pigments) una entrada por tono. Fuera 206 referencias sin ficha (Precious
  Nature, Revolution JC, BB Bleach…), el after-sun con el código estropeado en la web y Color Wear 9UV (lista sin comas).
- **Revlon Professional** — 137 productos, 168 códigos. Web oficial española; listas traducidas sustituidas por la versión internacional
  en inglés del mismo dominio; Color Sublime por tono de los PDF oficiales. Códigos de tiendas (Perfumes Club, Farma2go, Lyko, Cosmética
  Click, Primor, Delauz) por gama + producto + tamaño. Fuera Colorsmetique (reformulada en 2022; códigos de tienda de la versión anterior),
  The Balancer (zinc pyrithione: lista antigua), Orofluido Radiance Argan (relanzado en 2026).
- **Phyto** — 88 productos, 99 códigos. es.phyto.com (gtin13 de la ficha). Phytocolor una entrada por tono con las tres listas de la caja
  (como Garnier). Fuera 4 complementos y 4 fichas con la lista de otro producto o cortada.
- **René Furterer** — 62 productos, 77 códigos. renefurterer.com/es-es (JSON-LD y "Composición detallada"; pausa de 5 s del robots.txt).
  Aceite seco 5 Sens con la lista francesa (la española omite componentes del perfume). Fuera Vitalfan y Triphasic Caps (complementos) y la
  Triphasic Progressive anterior.
- **Matrix** — 55 productos, 60 códigos. matrixprofessional.eu (fr, it, en) y matrixhaircare.co.uk; las webs tienen muchas fichas con la
  lista o el código de otro producto: solo entra lo que cuadra entre versiones. 15 UPC 0884486… de L'Oréal USA con el 0 delante (como
  Redken). Fuera las listas con Lilial o metilparabeno antiguas, coloraciones sin EAN por tono e Instacure clásico (código dudoso).
- **Kevin Murphy** — 52 productos, 83 códigos. kevinmurphy.com.au (/es/en/ y tienda UE), solo códigos marcados como comprables en la UE.
  30 productos tienen dos listas vigentes ("Made in U.S.A." y "Made in EU") con el mismo código: entran los 21 en los que el detector da
  lo mismo con las dos (con la lista UE); **fuera los 9 en que difiere** (Rough.Rider con oxibenzona en la de EE. UU., Repair-Me con
  sulfitos…). Fuera Doo.Over (Lilial).
- **Sebastian Professional** — 52 productos, 101 códigos. La web española da la lista traducida: INCI de la misma ficha en inglés
  (en-BE/en-FI; 8 de en-GB), comprobado ingrediente a ingrediente. Códigos de las fichas oficiales (es-ES, serie europea y en-GB). Fuera
  Cellophanes (misma lista con colorantes para los 10 tonos).
- **Color Wow** — 40 productos, 71 códigos (5060150…). uk.colorwowhair.com (no hay web UE que responda). Root Cover Up por tono.
- **Nioxin** — 26 productos, 71 códigos. nioxin.com/es-ES (+ GTIN de de-DE y el-GR con lista idéntica). Las fichas sueltas de champú y
  acondicionador System repiten una sola lista: para 6 se usa la lista oficial del componente en la ficha del kit. Fuera Scalp Recovery
  (formato EE. UU.; la griega con zinc pyrithione).
- **K18** — 8 productos, 12 códigos (UPC 858511… con el 0 delante). k18hair.es. Fuera 3 con la lista solo traducida.
- **Para Mariana — fuentes del Reino Unido**: Color Wow (todo), 8 listas y varios códigos de Sebastian, parte de Matrix (además de Cult
  Beauty en Charlotte Tilbury y la web británica de Rimmel). Si no valen, se quitan.
- **Incidencias de acceso**: K18 — k18hair.es dio "Verifying your connection" en una petición dentro de un bucle que no se paró (el resto
  llegó sin reto; no se usó la respuesta del reto). Revlon Professional — Cosmética Click cortó conexiones; no se reintentó.

**Bloque 7 · Bebé — cerrado 2026-10-21 (versión 2026-10-21-b7): 3 marcas nuevas, 51 productos, 53 códigos.** Regresión sobre las 16.374 fichas
que ya había: **0 cambios**. 6 sin ningún aviso (cremas de pañal, bálsamo SOS, pomada de zinc, toallitas Aqua Touch y baño SOS de Bübchen).
- **Bübchen** — 45 productos, 47 códigos (envase alemán: bubchen.es no responde). INCI de la tienda oficial buebchen.de (bloque
  "INHALTSSTOFFE"); códigos del `barcode` de cada variante, 34 confirmados en dm.de. 4 EAN-8 de la marca (serie 4242…). Fuera los 4 con un
  código que la web repite en varias fichas, el Bade-Labor (3 frascos con un código), packs, calendario y productos que solo vende dm. Los
  Pokémon con su nombre en España. El robots.txt de la web trae instrucciones dirigidas a agentes: se ignoraron.
- **Suavinex** — 5 productos, 5 códigos. suavinex.com casi nunca publica la lista completa (solo "ingredientes principales"): entran el
  aceite de masaje perineal, el spray hidroalcohólico de manos y 3 Kids (champú acondicionador, gel-champú, spray desenredante: su lista
  sale de las fichas oficiales de los packs). Fuera 40: sin lista (geles, cremas, colonias, toallitas, CICA…), productos sanitarios
  (sprays nasales, antipiojos) y biocidas (repelente).
- **Pingo** — 1 producto, 1 código: pañales ecológicos ultrasoft talla 0 (bolsa suelta), con la composición de materiales del PDF
  oficial de Hyga AG (como Evax/Tampax; solo avisa de microplásticos). **Pendiente de Mariana**: los demás códigos son cajas de 4 o 6 bolsas
  del mismo producto (pañales tallas 1–7 y braguitas pants 4–6), fuera como los packs hasta que se decida si entran los packs de un solo
  producto (como el dúo de Parodontax). Las toallitas no tienen lista publicada.

**Bloque 8 · Boca — cerrado 2026-10-21 (versión 2026-10-21-b8): 5 marcas nuevas, 76 productos, 114 códigos; 4 sin fuente.** Regresión sobre
las 16.425 fichas que ya había: **0 cambios**. 1 sin avisos (gel bálsamo Vitis Baby); 75 llevan "Aroma no divulgado (sabor)", como decidió
Mariana para boca y labios. Sin falsos positivos ni negativos nuevos.
- **Tipos de Alternativas (alternativas 2026-10-21j; la tabla de la app cambia igual, va en el próximo build)**: "encías" queda fuera de
  Bálsamos y cremas reparadoras (el gel bálsamo para encías Vitis Baby es de boca: queda sin tipo). Solo cambia ese.
- **Sin fuente (0 productos)**: **Kin** (kin.es: Cloudflare en la primera petición), **Fluocaril** (fluocaril.es y .fr: Akamai), **Xerostom**
  y **Halita** (xerostom.com, biocosmetics.es, dentaid.es y halita.es solo publican los activos con su porcentaje, nunca la lista completa;
  los EAN de Halita quedan anotados en su `fuera`). Para Xerostom se podría pedir la lista a Biocosmetics (info@biocosmetics.es).
- **Marvis** — 22 productos, 31 códigos. INCI de marvis.com/spain (idéntico a la italiana); códigos de tiendas por nombre y tamaño
  (Primor, PerfumesClub, Moquer, Farma2go, Redcare FR, VanityStock IT, De Online Drogist, OBF). Las pastas clásicas de 85 ml se
  reformularon con el mismo código (hidróxido de aluminio → carbonato cálcico): el detector da lo mismo con las dos listas.
- **Curaprox** — 22 productos, 29 códigos. curaprox.es (PrestaShop de Curaden): INCI y gtin13 de la ficha. Perio Plus con clorhexidina
  (0,05–0,2 %; el gel Focus 0,5 %, por encima del máximo cosmético: probablemente producto sanitario, entra porque publica la lista INCI
  completa, con nota). Fuera el chicle (lista de alimento) y los limpiadores de prótesis BDC.
- **Meridol** — 16 productos, 34 códigos. **No tiene web ni distribución oficial en España** (meridol.es no responde; se vende importado):
  INCI y códigos de las webs oficiales europeas de Colgate-Palmolive/GABA (de, at, ch, be, fr, it, pl, cz, hu, hr, si). Tres generaciones
  de fórmula con códigos compartidos: se queda la de 2025. Variantes por país cuando el envase publica otra lista. Fuera los colutorios
  con clorhexidina (medicamento o producto sanitario sin INCI).
- **Vitis** — 9 productos, 13 códigos. Ninguna web de Dentaid publica la lista en texto: **leída de las fotos oficiales del estuche** en
  alta resolución de dentaid.es (la URL va en la nota). Códigos de shop.dentaid.es y farmaciasdirect. Fuera los colutorios y los que solo
  tienen foto frontal o pixelada. Comprimidos Xeros con registro AEMPS de dentífrico (no medicamento).
- **GUM** — 7 productos, 7 códigos. Solo la web italiana (AftaClear e Hydral, productos sanitarios con INCI completo publicado) y la
  finlandesa (gel Ortho) dan la lista; el resto de la gama, sin lista en ninguna web oficial. Códigos de farmaciasdirect y Campoamor. El de
  Ortho es 0070942… (Sunstar Americas), el que GUM usa en Europa: excepción UPC.

**Bloque 9 · Hombre — cerrado 2026-10-21 (versión 2026-10-21-b9): 3 marcas nuevas, 63 productos, 74 códigos; 5 sin fuente.** Regresión
sobre las 16.501 fichas que ya había: **0 cambios**. 1 sin avisos (bálsamo labial Bulldog Original). Sin falsos positivos ni negativos
nuevos. Bulldog marca su perfume con la nota "A blend of natural ingredients": se conserva en la lista, pero no habla de aceites
esenciales y no se propone reconocerla como perfume natural declarado (sigue saltando el aviso de fragancia).
- **Sin fuente (0 productos)**: **Proraso** (reto anti-bot de SiteGround en proraso.com), **Agua Brava** (sin web propia; puig.com con
  Cloudflare), **Varón Dandy** (sin web oficial: varondandy.com es una web de afiliados de un particular; según Druni, hoy es de Coty),
  **Adidas** (adidasbodycare.com, de Coty, en mantenimiento; Coty no publica listas por producto) y **Lady Speed Stick** (no se vende
  oficialmente en la UE: la única web es la mexicana, con formato de EE. UU.).
- **Bulldog** — 54 productos, 59 códigos. Tienda oficial británica bulldogskincare.com (no hay tienda UE; la versión /es traduce la lista
  automáticamente y la estropea: se usa la ficha en inglés). Códigos de la web (serie británica) y 4 de OBF de series europeas por nombre y
  tamaño. **Para Mariana: fuente del Reino Unido.** Erratas corregidas (lsopentane, Glucuronica acid…).
- **Harry's** — 7 productos, 11 códigos. Sin web española: gel de afeitar de de.harrys.com (EAN alemanes) y 6 geles de ducha de
  gb.harrys.com (EAN 506…). **Fuera 7 que solo tienen UPC de EE. UU.** en la tienda británica (crema de afeitar, limpiador, lociones,
  bálsamo, bruma, tónico): la marca usa EAN europeos en otros productos, así que la excepción UPC no aplica.
- **Floïd** — 2 productos, 4 códigos: The Genuine (envases español e italiano) y gel de baño Citrus Spectre. INCI de floid.com/es (Ludovico
  Martelli); floid.es/.net sirven un certificado de otro dominio (no se desactiva TLS). **Fuera 9** cuyo código la tienda (VanityStock) vende
  con otra lista, en el desodorante con triclosán (posible fórmula anterior), como en Noreva. Fuera la gama antigua de Vijuber.

**Bloque 10 · Hogar — cerrado 2026-10-21 (versión 2026-10-21-b10): 4 marcas nuevas, 28 productos, 31 códigos; 11 sin fuente.** Regresión
sobre las 16.564 fichas que ya había: **0 cambios**. Listas de la ficha del Reglamento 648/2004 de cada fabricante (nunca los rangos de
la etiqueta); códigos por nombre exacto del envase, con la foto trasera cotejada cuando la había.
- **SC Johnson, 0 (Mr. Músculo, Pato, Pronto, Glade, Raid, Baygon, Autan)**: whatsinsidescjohnson.com, scjohnson.com/es-es, raid.es y
  baygon.es siguen detrás del "Vercel Security Checkpoint" (comprobado con una petición, igual que el 2026-10-03 y el 2026-10-12);
  autan.es no conecta.
- **Febreze, 0**: info-pg.com da 6 listas completas (descargadas), pero ningún código español atable (Consum, Mercadona y Dia no la
  venden; en OPF solo envases de otros países). Se atarán si aparece un código español con foto del envase.
- **Perlan, 0**: portal 648/2004 de Henkel (mysds.henkel.com), 4 fichas. El único código (Consum, Renueva Lana y Delicados
  8410020380891) tiene la foto trasera de 2024 con metilisotiazolinona y fosfonatos, que la ficha vigente de 2025 ya no lleva: fuera por
  el criterio de la auditoría de Hogar. **Para Mariana**: con Fairy se aceptó la ficha vigente sobre etiquetas viejas con MIT; si se
  acepta aquí, la lista está preparada.
- **Norit, 0**: es de AC Marca (como Sanytol). norit.es no publica la ficha y **el portal 648/2004 de AC Marca cambió**: ahora pide
  cuenta (reachgallery.servireach.com) y la consulta pública da vacío también para Sanytol (antes 175 fichas). Con una cuenta se
  desbloquean Norit y Sanytol.
- **Zum, 0**: no es una marca de detergentes, sino la gama de insecticidas, raticidas y repelentes de Quimiopen (Arganda del Rey); sus
  fichas solo dan la sustancia activa y "excipientes c.s.p.". La ficha 648/2004 del fregasuelos Come Malos Olores habría que pedirla.
- **Dr. Beckmann** — 22 productos, 22 códigos. Portal oficial de fichas 648/2004 (dr-beckmann.com/ingredients, PDF por país; la versión
  más reciente por lote); 4 con la ficha de otro país del mismo portal, cotejada con la etiqueta española. Códigos leídos en la foto
  oficial de la trasera del envase español de cada ficha.
- **Zotal** — 4 productos, 6 códigos: quitagrasas, limpiador de baños, eliminador de olores (zotalhogar.com) y el roll-on Parasital
  (cosmético, ficha de 2023 de zotal.com). Ningún desinfectante, insecticida ni rodenticida: solo publican la activa y "excipientes".
  Códigos del campo EAN/GTIN de tiendas por nombre y tamaño; fuera el del eliminador de 75 ml (solo en la dirección de una tienda).
- **Elena** — 1 producto, 2 códigos: detergente en polvo Limpieza Total Blancos y Colores. Hoy es de Vestacy (venta de Reckitt Essential
  Home, 2025); fichas en rbeuroinfo.com (Salesforce Apex; los parámetros ahora van en `paramsJson`). Códigos leídos en la foto trasera
  (Alcampo, Marvimundo, Anta y Jesús), etiqueta cotejada con la ficha. Fuera 5 fichas sin código atable.
- **Viakal** — 1 producto, 1 código: Antical Clásico líquido 500 ml (info-pg.com; código de Consum, etiqueta cotejada). Fuera el spray
  Clásico (la foto del envase, de 2020, no coincide con la ficha vigente).
- **Nombres**: "Limpia hornos", "Limpia frigoríficos", "Limpia alfombras", "Descalcificador", "Súper Blanco", "Spray antimanchas de
  desodorante", "Limpiabaños" y "Eliminaolores" hacían que el detector tomara el producto por Cuidado personal (la categoría sale del
  nombre). Renombrados con las palabras de Hogar ("Limpiador de hornos…", "Quitamanchas en spray…", "Eliminador de olores…"). **Propuesta
  de regla (no aplicada)**: añadir "limpia (frigoríficos|hornos|alfombras|baños)", "limpiabaños", "eliminaolores" y "descalcificador" a
  las palabras de Hogar del detector; en el catálogo actual no hay ningún otro caso.

**Bloque 11 · Marcas blancas — cerrado 2026-10-21 (versión 2026-10-21-b11): 2 marcas nuevas, 125 productos, 129 códigos.** Regresión sobre
las 16.592 fichas que ya había: **0 cambios**. Método de Mercadona, Consum y Dia: la tienda del distribuidor es la fuente oficial; lista y
código en la misma foto de la etiqueta (o lista de la ficha cotejada con la foto). MIT/MCI solo en productos de aclarado (permitido).
- **Bodyplus (Ahorramás)** — 70 productos, 71 códigos (8421691…). **Alipende es solo alimentación** en ahorramas.com; la marca propia de
  cuidado personal de Ahorramás es Bodyplus ("para AHORRAMÁS S.A."). Lista y código de la foto oficial de la etiqueta (lector zxing-cpp
  y cifras impresas a mano). Fuera 56 no cosméticos (compresas, pañales, accesorios), 10 con lista y código en fotos distintas, 2 sérums
  sin código, el champú familiar 1,25 l (dos listas), el repelente (biocida sin lista). Su marca de limpieza parece ser Lanta (no mirada).
- **IFA Unnia (Gadis)** — 55 productos, 58 códigos (8480012…). La marca propia de cuidado personal de Gadis es la de su central de
  compras IFA. Lista de la ficha de gadisline.com (campo "Información de peligro adicional", con las palabras pegadas separadas) o de la
  foto; código de la foto trasera. Fuera 3 con ficha y foto distintas, 22 sin código (solo foto frontal), productos sanitarios y
  antisépticos. IFA Sabe (limpieza) entera fuera: solo rangos y frases de peligro; grupoifa.com no publica fichas 648/2004.
- **Sin productos**: **Hipercor** (elcorteingles.es/supermercado: Akamai en la primera petición), **Druni** (su marca propia es DRN; el
  cortafuegos de druni.es dio 406 a mitad del listado, antes de abrir ninguna ficha; el bucle del listado siguió pidiendo páginas tras el
  primer 406, sin reintentar ninguna) y **Primor** (la marca propia "Primor"/Beauty Sun son 11 cosméticos de Polyflame sin lista
  publicada en ninguna ficha).

**Quinta cola — resumen (2026-10-20/21)**: 11 bloques, **59 marcas nuevas, 5.701 productos y 8.210 códigos** (de 11.016 a 16.717 fichas).
Regresión de cada bloque sobre todo lo anterior: 0 cambios. Alternativas: de 1.643 a 2.541 productos limpios (2026-10-21m).
- **Marcas sin fuente oficial accesible (34)**: reto anti-bot o bloqueo: Lush, Kiehl's, Lancôme, Benefit, Makeup Revolution, Fenty
  Beauty, Piz Buin, Bepanthol, Pilexil, Kin, Fluocaril, Proraso, Agua Brava, Hipercor, Druni y SC Johnson (Mr. Músculo, Pato, Pronto,
  Glade, Raid, Baygon, Autan); sin lista publicada: Ecran, Joico, Xerostom, Halita, Adidas, Varón Dandy, Zum, Primor; sin código atable o
  fuente cerrada: Febreze, Perlan, Norit; no se vende en la UE: Lady Speed Stick. Vía posible: la regla de "dos fuentes independientes
  idénticas" para la lista (tiendas), o fichas guardadas por Mariana desde su navegador.
- **Decisiones pendientes de Mariana** (en los bloques): propuestas de detector A (maltodextrina), B (sabor con nota de aceites
  esenciales), C ("natural origin fragrance"), normalizar "2, 5-" y palabras de Hogar; paletas de Lavera; Yves Rocher (29 códigos de OBF
  sin nombre y 291 por el patrón 3660005+ref); The Body Shop (31 con dos listas); criterio de tonos de Clarins; MAC (109 códigos solo de
  Breuninger); e.l.f. (107 códigos de 11 cifras); fuentes del Reino Unido (Color Wow, Bulldog, Cult Beauty, Rimmel en-gb, Sebastian,
  Matrix); códigos alemanes de Ladival; Noreva y Meridol (sin distribución en España; 35 códigos de Noreva con otra lista); Pomada
  protectora Mitosyl; packs de un solo producto (Pingo, Parodontax); Perlan con etiqueta antigua; cuenta en el portal de AC Marca.

Pendiente también de la cola anterior: Parodontax Original (pasta de dientes) con lista oficial de
parodontax.es y sus códigos (2026-10-16).

### 2026-10-11 · Cuarta cola de marcas (pedida por Mariana el 2026-10-11)
(No confundir con la "Cuarta cola, grupo 1" del 2026-10-04, ya cerrada.) Orden de trabajo: primero los bloques 1, 2 y 5
(los que más cambian lo que ve la gente), luego 3, 4, 6, 7, 8, 9 y 10. Una marca cada vez, cerrada antes de la siguiente;
lo que salga en Buscados o en Huecos del catálogo va siempre antes. Se tacha al cerrar cada marca.

Reglas de esta cola (las de siempre, recordadas por Mariana):
- Fuente oficial: web de la marca (tienda española si la hay). Solo con INCI completo; en limpieza, la hoja del 648/2004 del
  portal del fabricante. Sin lista oficial no entra, y se le dice a Mariana.
- Códigos: `gtin` de la web o, si no lo publica, tiendas que lo publiquen (Druni, Primor, Sephora, farmacias, Amazon) u Open
  Beauty Facts, anotando la fuente. Contraste con etiquetas de OBF del mismo código.
- Tamaños y recargas con la misma lista: una entrada con todos los códigos. Tonos: una entrada por producto salvo que la lista
  cambie. Variantes de concentración: productos distintos. Fuera sets, cofres y minis en pack.
- Avisos por bloque: desodorantes (aluminio, alumbre, triclosán y fragancia solo cuando toca; lo "sin perfume", limpio de
  verdad); hogar (193 solo en lo perfumado; isotiazolinonas, DDAC y etoxilados con los nombres de cada portal); coreanas (INCI de
  la web = envase europeo).
- Al cerrar cada marca: revisión FP/FN con regresión sobre el catálogo entero (cero cambios no intencionados; correcciones con
  excluyeSi o soloExacto, nunca quitando el ingrediente; sustancias nuevas, con evidencia y decisión escrita para Mariana antes
  de meterlas), versión nueva de catalogo.json, alternativas.json regenerado, y una línea con productos, códigos, reglas que saltan
  y correcciones. Si se toca el detector, se avisa aparte (necesita build).

0. Antes que nada: Buscados y Huecos del catálogo (lo que haya en la app en cada momento).
1. DESODORANTES: Nuud · Ben & Anna · Respire · Wild · Corpore Sano · Fussy · Secret.
2. HOGAR, portal de SC Johnson (whatsinsidescjohnson.com): Glade · Pronto · Mr Músculo · Pato · Raid. Después Method · Ecover ·
   Puntomatic (Persán).
5. COREANAS, segunda ola: Skin1004 · Isntree · Round Lab · Torriden · Laneige · Innisfree · Tirtir.
3. PELUQUERÍA PROFESIONAL: Moroccanoil · L'Oréal Professionnel · Wella · Montibello · Tahe · Valquer.
4. MAQUILLAJE DE PERFUMERÍA: Sephora Collection · Fenty Beauty · Charlotte Tilbury · Huda Beauty · MAC · Benefit · Clarins ·
   Lancôme · Estée Lauder · Kiehl's.
6. NATURAL Y ORGÁNICO: Weleda · Dr. Hauschka · Lush · The Body Shop · L'Occitane · Yves Rocher · Kneipp.
7. FARMACIA: Rilastil · Lierac · Filorga · Piz Buin · Hawaiian Tropic · Ecran · Bioré.
8. SALUD ÍNTIMA Y MENSTRUAL: Saugella · Intimina · Enna · Organyc · Cottons.
9. DENTAL: Vitis · Kin · Gum.
10. MARCAS BLANCAS: ampliar Carrefour y Eroski desde las listas de sus webs, como Consum y Dia (decisión R).

Estado (se va rellenando):

- ~~**Nuud**~~ — cerrada 2026-10-12 (versión 2026-10-12-nuud): **2 productos, 2 códigos**, 0 avisos (los dos limpios, entran en
  Alternativas como desodorantes). Fuente: nuudcare.com (Shopify; INCI en la ficha y EAN en la propia página). Entran los sticks
  Rosemary x Geranium (8721008476339) y Lime x Bergamot (8721008476322). Los alérgenos que llevan (citral, linalool, geraniol…)
  salen de los aceites esenciales declarados: el detector trata ese perfume natural desglosado como divulgado (criterio de
  siempre), así que no salta la fragancia, y no hay aluminio, alumbre ni triclosán. **Fuera:** el stick Orange x Ginger (la web
  enseña la lista del Rosemary x Geranium, con Pelargonium y Rosmarinus: lista de otro producto); The Stick sin perfume
  (8721008476186: la web da nombres genéricos, "plant-based wax", "plant-based emollient", no una lista); la **crema** (Starter
  15 ml 8721249990007, Smarter 40 ml 8721249990014, Family 8721249990021): la web oficial da la lista **completa pero en nombres
  comunes en inglés** ("Sunflower Seed Oil, Castor Seed Oil, Zinc Oxide, Strawberry Seed Oil, Hydrogenated Rapeseed Oil,
  Hydrogenated Palm Oil, Arrowroot Root Powder, Candelilla Wax, Tocopherol, Silver"), no en INCI; la de Ecco Verde sí está en INCI
  pero es la fórmula anterior (sin ricino ni aceites hidrogenados). **Decisión de Mariana (2026-10-13): entra** ("desde que el
  detector identifique los ingredientes, no pasa nada"): versión 2026-10-13-nuudcrema, Starter 15 ml `8721249990007` con la
  lista oficial en nombres comunes; el Smarter (2×20 ml) y el Family (4×20 ml) son packs y quedan fuera. Sale limpia. OBF solo tiene 8720726380423 (crema 20 ml, sin lista). Regresión: 0 cambios. Sin cambios
  en el detector.
- ~~**Ben & Anna**~~ — cerrada 2026-10-12 (versión 2026-10-12-benanna): **63 productos, 69 códigos**; 13 sin avisos, **12 de ellos
  desodorantes** (Papertube Persian Lime 40 g y 25 g con sus refills, Pink Grapefruit, Mint no —eugenol—, Coco Mania, Green Fusion,
  Aloe Vera sin perfume, Sensitive Lemon & Lime, Highland Breeze y Cherry Blossom, Deocremes Persian Lime, Pink Grapefruit y Vanilla
  Orchid, PolyPotato) más el Lipbalm Pure. Fuente: ben-anna.de (Shopify; INCI en el acordeón "Inhaltsstoffe", EAN = SKU y `gtin`
  del JSON-LD). Solo códigos propios 4260491…: la tienda vende también Just Love, Greens of Cyprus y Beauty Made Easy (fuera).
  - **Reglas que saltan:** fragancia (pasta de dientes y cosmética con "Parfum/Aroma (Fragrance)" sin origen declarado), fenoxietanol 9,
    eugenol 4, galaxólido 4, propilenglicol 3, salicilato y benzoato de bencilo, isoeugenol, etoxilados (Laureth-7/-10 y SLES en las
    Capsule Cream), lavanda en el Kinderdeo blau. Sin aluminio, alumbre ni triclosán en ningún desodorante (llevan bicarbonato o
    hidróxido de magnesio).
  - **Perfume natural declarado:** sus desodorantes ponen "Parfum**" con la nota "**From Natural Essential Oils"; se conserva la nota en
    la lista (como en las 121 fichas del catálogo que ya la llevan) y el detector no lo cuenta como fragancia oculta. Los dos Kinderdeo no
    traen esa nota en la web: sí saltan.
  - **Correcciones (12, todas erratas evidentes de la web):** "Euge- Nol" → Eugenol; "Limone." → Limonene; "Oryza, Sativa" y "Euphorbia,
    Cerifera" (lipbalms) sin la coma; "Seed Buter", "Cocamidoproppyl", "Theobroma Ccacao"; coma que faltaba tras "Aroma (Fragrance)";
    "Citrus Paradisipeel"; "Mays Starch" → "Zea Mays Starch" (Highland Breeze); "esssential" → "essential" (nota de PolyPotato).
  - **Fuera:** Zahnpasta Tube Black mit Fluorid (4260491223012: "Extract" suelto, falta el nombre); Hair & Body Mist Night y Love (la web
    da la misma lista a los dos aromas); sets, cofres, calendario, Geschenkbox, mixes y accesorios; Badesalz 3er Mix.
  - Mismas listas juntas: Badesalz Kornblume 60 g y 300 g; Rose 60 g y 300 g; Persian Lime papertube 40 g, 25 g, refill y case; Love Me
    refill y case. OBF: 10 de los códigos, sin lista útil o coincidente (OCR).
  - **Detector (necesita build):** la regla de perfume natural declarado reconoce también la nota en alemán ("aus natürlichen ätherischen
    Ölen"). Regresión: 0 cambios. Hasta que salga el build, el Cherry Blossom (4260491222954) queda fuera de Alternativas
    (`HASTA_BUILD` en genera.py), porque la app instalada aún le pondría el aviso.
  - **Tipos de Alternativas:** "Deocreme"/"Deostick" cuentan como desodorante y "Lipbalm" como labial (`tipos.py` y la tabla de la
    app): entran las 3 Deocremes, PolyPotato y el Lipbalm Pure. Alternativas 2026-10-12c: 1.450 productos; **desodorantes 2 → 15**.
- ~~**Respire**~~ — cerrada 2026-10-12 (versión 2026-10-12-respire): **2 productos, 2 códigos**; reglas: fragancia (los dos), eugenol
  (stick) y ácido salicílico (gel); ninguno limpio. Fuente: respire.co (Shopify; la "LISTE INCI" solo aparece al renderizar con el
  navegador, sin ninguna protección de por medio). La web **no publica códigos**: salen de OBF, y solo entra el código cuya etiqueta
  coincide con la lista oficial de hoy: Déodorant stick Fleur de Coton certifié bio 50 g (3760368740730) y Gel Nettoyant Purifiant
  (3760368742550). **Fuera por fórmula cambiada** (la etiqueta de OBF no es la lista actual de la web): sticks Douceur Monoï
  (3760368740747), Menthe Eucalyptus (3760368740754), Rose Pivoine (3760368741577) y mini Fleur de Coton 20 g (3760368741621 y
  3770018642406), que en la web ya son la gama nueva "efficace 48h" con otra lista (y, probablemente, otros códigos que nadie ha subido
  a OBF); dentífrico Blancheur Naturelle (3760368741584: la web añade mentol, carvona, menta y anetol); Gel Crème (3760368740952: otra
  fórmula). Los roll-on y las recargas actuales no tienen código en ninguna fuente. Regresión: 0 cambios. Sin cambios en el detector.
- ~~**Wild**~~ — 2026-10-12: **NO ENTRA** (0 productos). wearewild.com/es no publica lista completa por producto: da una lista
  genérica por gama en nombres comunes y acabada en "plus fragrance" (stick: "Tapioca Starch, Baking Soda (not in the sensitive range),
  Sunflower Seed Wax… plus fragrance"; gel: "Water, Cocamidopropyl Betaine, Sarkosyl… plus fragrance"), sin los alérgenos de cada
  aroma; el roll-on antitranspirante lleva Aluminium Sesquichlorohydrate. Tampoco publica códigos. OBF tiene 7 recambios con lista
  transcrita de la etiqueta (5060968411565, 5065003990708, 5060968410247, 5060968410742, 5065003990692, 5061103351715, 5065003990524),
  todos de envases de Reino Unido, Bélgica, Países Bajos o Polonia: si Mariana quiere, se curan por foto de etiqueta (lista y código en
  la misma foto), como Mercadona; con la regla de esta cola (fuente oficial) no entran.
- ~~**Corpore Sano**~~ — 2026-10-12: **NO ENTRA por ahora** (0 productos). La web oficial no es accesible desde aquí:
  corporesano.es corta la conexión y responde 503; corporesano.com da un certificado que no valida (no se desactiva la
  comprobación); corporesanocosmetics.com redirige a csnatural.co.uk, que el proxy del entorno bloquea por política. Fuera de la
  web solo hay listas de tiendas extranjeras (Watsons Singapur: espray de alumbre y aloe "Aqua, Potassium Alum, 1,3-Propanediol,
  Xanthan Gum, Phenoxyethanol"), una sola fuente y no oficial, y OBF tiene 2 productos de la marca, ninguno desodorante. Reintentar
  corporesano.es otro día.
- ~~**Fussy**~~ — 2026-10-12: **NO ENTRA** (0 productos). getfussy.com (Shopify, tienda de Reino Unido; getfussy.es es un dominio
  aparcado) no publica lista completa por producto ni por aroma: la página "Ingredients" y las fichas (también renderizadas) solo
  enseñan ingredientes destacados en nombre común ("Sunflower Wax, Caprylic Triglyceride, Magnesium Hydroxide, Coconut Oil, Sodium
  Bicarbonate, Probiotic, Shea Butter, Tapioca Starch"), sin perfume ni alérgenos. Ninguna variante tiene código (barcode vacío en
  products.json). OBF tiene 1 recambio con lista de etiqueta (5065010483057, Tropic Tonic, Reino Unido): vía foto si Mariana quiere.
- ~~**Secret**~~ — 2026-10-12: **NO ENTRA** (0 productos). Es marca de P&G para EE. UU., Canadá y México; no se vende en España ni
  Portugal: Druni, Primor y Promofarma no la tienen (Druni responde 406 al buscador; Primor y el buscador web, nada), y lo que aparece
  en "Amazon" es Amazon México. secret.com publica sus listas, pero con UPC de EE. UU., y por el criterio de Mariana (2026-09-25) solo
  entran códigos que se escanean en tiendas de España o Portugal.

**Bloque 1 (desodorantes) cerrado el 2026-10-12**: entran Nuud (2), Ben & Anna (63) y Respire (2); Wild, Corpore Sano, Fussy y
Secret no entran (motivos arriba). Desodorantes limpios en Alternativas: de 2 a 15.

**Bloque 2 (hogar), 2026-10-12** — 1 producto, 1 código (versión 2026-10-12-puntomatic):
- ~~**Glade, Pronto, Mr Músculo, Pato, Raid (SC Johnson)**~~ — **NO ENTRAN**, igual que el 2026-10-03: whatsinsidescjohnson.com,
  scjohnson.com/es-es y raid.es siguen detrás del "Vercel Security Checkpoint" (429, también con el lector web), que es un control
  antibots y no se salta; mrmusculo.es y pato.es no conectan (502 en el túnel). Sin hoja 648/2004 alcanzable, 0 productos.
- ~~**Puntomatic (Persán)**~~ — **1 producto, 1 código**. Códigos: Consum (`ean` de su API) y Dia (foto trasera del envase, leída
  y comprobada a ojo), los dos únicos Puntomatic de las dos tiendas; Open*Facts sigue sin ninguno. Listas: portal 648/2004 de
  Persán (`c4/pm/pq.sh`, búsqueda por EAN exacto).
  - **Entra**: Detergente en cápsulas Fusión Floral (`8410046501355`): una sola ficha (UFI NV6A-F8VU-D00T-WWQV). Saltan
    fragancia (Parfum, va perfumado), propilenglicol y etoxilados (Sodium Laureth Sulfate; C12-18 Pareth-7). No saltan, y es
    lo correcto: Styrene/Acrylates Copolymer (excluido de la 80 desde el 2026-10-03) ni isotiazolinonas (no lleva).
  - **Fuera**: Pastillas Blanco Puro (`8410046500457`): el portal da **dos fichas con listas distintas** para el mismo EAN (una
    con UFI XA03-G0Y0-S00U-3JWN, Terpineol y aceite de eucalipto; otra antigua con Linalool, Hexyl Cinnamal y PEG). La foto de
    Dia no enseña el UFI, así que no se puede saber cuál es: fuera, como el lavavajillas Flota de octubre. (La etiqueta no
    declara alérgenos, lo que apunta a la ficha con UFI, pero no es seguro.)
  - No se ha recorrido el buscador probando códigos al azar (sería forzar el portal): solo códigos vistos en tiendas.
- ~~**Ecover**~~ — **NO ENTRA por ahora**. Las listas oficiales completas están en uk.ecover.com y fr.ecover.com (con UFI), pero
  no hay web española y ningún código español: no está en Consum ni Dia, Open*Facts no tiene ninguno escaneado en España o
  Portugal (sus 36 son de otros países) y El Corte Inglés responde ahora "Access Denied" (Akamai) al buscador. Si Mariana
  fotografía un envase de aquí con el código y el UFI, se ata a la ficha de la web.
- ~~**Method**~~ — **NO ENTRA**. methodhome.com (EE. UU.) y methodproducts.co.uk (Reino Unido); method.es no existe; ni Consum,
  ni Dia, ni Open*Facts con envase de España o Portugal.
- Revisión FP/FN: la ficha nueva, revisada a mano (arriba). Regresión sobre el catálogo entero: **0 cambios** en las 9.152
  fichas anteriores; 0 correcciones del detector.

**Bloque 3 (coreanas, segunda ola), 2026-10-12:**
- ~~**SKIN1004**~~ — **65 productos, 108 códigos** (versión 2026-10-12-skin1004; corregida en 2026-10-12-isntree: fuera el
  Tone Brightening Capsule Cream `8809576261615`, porque Primor (mismo EAN) y Druni (EAN UE `8809913834090`) enseñan las dos
  una lista distinta de la web y nadie confirma la de la web; mismo criterio que en Isntree).
  - **Fuente: la tienda oficial global** `www.skin1004.com` (Shopify). skin1004.es **no es de la marca**: es una "guía
    independiente" que manda a comprar a Tedin. La tienda global tiene **mercado España** en su selector, y con él
    (`/localization`, country_code=ES) el catálogo es el mismo: 107 fichas. Lista: bloque "FULL INGREDIENTS" de cada ficha
    (en inglés, "Water, …"); código: `barcode` de cada variante en `/products/<handle>.js` (EAN coreanos `8809…`).
  - **Contraste con el envase europeo** (aviso de Mariana para coreanas):
    - **Primor** (`gs1:gtin` + pestaña Ingredientes): vende 9 productos **con el mismo EAN de la web y la lista idéntica**
      (Centella Teca Ampoule, Cream y Toner, Hyalu-Teca Firming Cream, Hyalu-Cica First Ampoule y Hydrating Mask, Probio-Cica
      Nourishing Mask, Tea-Trica Relief Ampoule, Tone Brightening Glow Mask; en algunos solo cambian las ppm anotadas).
      En otros 5 enseña **listas antiguas o cruzadas**, traducidas y con el extracto de centella en cabeza (77 %, 60 %, 41 %):
      Tone Brightening Capsule Ampoule, Capsule Cream y Cleansing Gel Foam, y las cremas Centella y Soothing (Primor tiene
      intercambiadas sus listas). **Se deja la web**, como en COSRX: Druni, más reciente, da para la Capsule Ampoule y el
      Cleansing Gel Foam el mismo conjunto que la web.
    - **Druni** (`gtin13` + `itemprop="ingredients"`, 62 fichas): vende sobre todo **envases UE con EAN propio**
      (`88099138…`) y lista "Aqua(Water), …". Esos EAN **se atan al producto de la web cuando la lista de Druni es la misma**
      (idéntica, mismo conjunto en otro orden, o solo erratas/ppm/nombre: "Titanium Oxide", "Kaolin (CI 77004)",
      "Centella Asiatica Leaf" por "…Leaf Water"): 20 códigos UE en 16 productos (Hyalu-Cica Moisture Cream, Blue Serum,
      Brightening Toner y Sleeping Pack, Centella Ampoule, Ampoule Foam, Toning Toner y Cream, Air-Fit Suncream Plus, Tea-Trica
      BHA Foam y Spot Cover Patch, Probio-Cica Bakuchiol Eye Cream, Intensive Ampoule y Nourishing Mask, Hydrating y Glow
      Mask). Primor confirma además 2 EAN UE del Intensive Ampoule.
    - **No se atan** los EAN UE con lista distinta de la web: Air-Fit Suncream Light `8809913831204` y Silky-Fit Sun Stick
      20 g `8809913834083` (sin Tocopherol en Druni), Light Cleansing Oil `8809913830481` y su mini `8809913831150` (sin
      Limonene ni Linalool, o con otra lista), Soothing Cream `8809913831303`, Capsule Cream `8809913834090`, Probio-Cica
      Essence Toner `8809913831273`, Tea-Trica Purifying Toner `8809913831136`, Quick Calming Pad `8809913831174`; ni los
      que Druni enseña con la lista de otro producto o sin lista (Poremizing Fresh Ampoule UE, varias ampollas y mascarillas
      `88099138354…`/`88099138331…`, el Zombie Pack).
    - Open Beauty Facts: solo 2 códigos de la marca, ninguno escaneado en la UE.
  - **Fuera**: sets, dúos, kits de viaje y de ampollas, el Sunsational Kit, los regalos (neceser, bojagi, llavero) y las
    cajas de 5 mascarillas y los "Twin Pack" (se queda el código de la unidad); sin código: Tone Brightening Aurora Mist.
  - **Nombres**: tipo en castellano + nombre de la web ("Ampolla Centella Teca Ampoule"). Tamaños con la misma lista, una
    entrada con todos los códigos.
  - **Revisión FP/FN**: saltan aceite de árbol del té ×7 (Leaf Oil; el "Leaf Water" no, a propósito), ácido salicílico ×10
    (con el capriloil salicílico, como en el resto del catálogo), ácido kójico ×2, D5 ×2 y D6 ×1 (Centella Soothing Cream y
    Air-Fit Suncream Plus), PMMA/metacrilato ×2 (stick solar), retinol ×1, eugenol ×1 (Tea-Trica Spot Cream), lavanda ×1,
    Laureth-7 ×1. Todo está en las listas. Revisado que no faltan avisos: ninguna lista lleva perfume; los alérgenos
    (Linalool, Geraniol, Limonene, Hexyl Cinnamal) vienen de aceites esenciales declarados (lavanda, naranja, bergamota,
    geranio, rosa), así que sin aviso de perfume, como en el resto; el Aluminum Hydroxide del protector no es la regla de
    antitranspirantes; el polisorbato es regla solo de Hogar. 45 de 66 limpios. **0 correcciones del detector.**
    Regresión: **0 cambios** en las 9.153 fichas anteriores.
- ~~**Isntree**~~ — **45 productos, 47 códigos** (versión 2026-10-12-isntree).
  - **Fuente: la tienda oficial global** `isntree-global.com` (Shopify `isntree.myshopify.com`, enlazada con el Instagram
    oficial @isntree; envía a Portugal y al resto de la UE, no a España). isntree.com es la tienda coreana (Cafe24, en
    coreano) e isntree.eu un dominio aparcado. 60 fichas: "Full Ingredients" de la ficha y `barcode` del `.js`
    (EAN coreanos `8809…`/`8806…`). Listas en mayúsculas (GIM PDRN Firming Cream) pasadas a mayúsculas iniciales; erratas:
    coma que faltaba en los parches ("Bulb Extract, 1,2-Hexanediol") y "1,2- Hexanediol".
  - **Contraste con el envase europeo**: ni Druni ni Primor venden Isntree, y Open Beauty Facts no tiene ninguno. Sí
    **Lookfantastic.es** (7 fichas, `barcode` + pestaña de ingredientes): **mismo EAN y misma lista** en Aqua Gel Cream,
    Low-pH Cleansing Foam (solo cambia "Fig" en el nombre del higo) y Watery Sun Gel. **Fuera por lista distinta con el
    mismo EAN**: Hyaluronic Acid Moist Cream `8809686383559` (en Lookfantastic, otra fórmula: sin Cyclohexasiloxane ni
    Hydrogenated Polydecene, con Phytosqualane) y Hyaluronic Acid Water Essence `8809626566431` (sin Tocopherol). El Airy
    Sun Stick de Lookfantastic no está en la web: fuera. Los demás productos no tienen contraste en ninguna tienda española.
  - **Fuera**: los 5 sets y rutinas (además, la web les pone el código de uno de sus productos: Aqua Gel Cream, Deep Sleep
    Mask, Zinc Cooling Pad y Green Tea Cleanser; esos códigos se quedan en el producto suelto, que es su serie); el pack de 4
    Daily Sun Gel y el de 4 Plum Peptide Gel Mask (entra la unidad); **Fresh Sun Serum**, porque la web le pone la lista
    del Daily Sun Gel; Onion Newpair Ampoule Plus (sin lista); Onion Newpair Gel Cream Plus y Yam Root Barrier Cream (la
    ficha no da `.js`, sin código).
  - Tónico Hyaluronic Acid 200 y 400 ml y Powder Wash 15 g y 1 g×25, misma lista: una entrada con los dos códigos.
  - **Revisión FP/FN**: saltan homosalato ×2 y octisalato ×2 (Daily y Watery Sun Gel), D5 ×2 (TW-Real Eye Cream, Watery Sun
    Gel), D6 ×1 (Natural Sun Cream), aceite de árbol del té ×2 (Mugwort Cleansing Balm y Oil), lavanda ×1 (Zinc Cooling
    Pad, Lavender Oil), retinol ×2, ácido salicílico ×2, propilenglicol ×1, PMMA ×1. No saltan, y es lo correcto, los
    extractos (Tea Tree Leaf Extract, Lavender Flower Extract: la regla es solo para el aceite esencial). Ninguna lista
    lleva perfume. 35 de 45 limpios. **0 correcciones del detector.** Regresión: **0 cambios** en las 9.218 fichas
    anteriores (aparte de la ficha de SKIN1004 quitada a propósito).
- ~~**Round Lab**~~ — **10 productos, 12 códigos** (versión 2026-10-12-roundlab).
  - **Fuente**: `roundlab.com` es la **tienda oficial de EE. UU.** ("Round Lab U.S. Official Shop", Shopify
    `hello-3c71.myshopify.com`), sin selector de países; roundlab.co.kr es la coreana (en coreano) y roundlab.eu responde
    403 (no se fuerza). Las listas de la web están **transcritas con errores de OCR** ("Methy|propanediol",
    "XylityIglucoside", "Hydroxypro pyltrimonium") y sus protectores son fórmulas de EE. UU. ("UVLock SPF 45 Broad Spectrum").
  - **Regla aplicada (la de COSRX para lo que solo está en el listado de EE. UU.)**: entra solo el producto que una tienda
    española vende **con el mismo EAN y la misma lista** (Lookfantastic.es en inglés; Druni y Primor traducidas, con el
    mismo número y orden de ingredientes). Entran: 1025 Dokdo Cleanser (las tres tiendas), Cream (Lookfantastic idéntica,
    Druni), Lotion (Druni), Toner 100/200/500 ml (Primor; Lookfantastic añade Tocopherol y cambia el orden), Sleeping Pack
    (Lookfantastic, solo "Maris Aqua"); Birch Moisturizing Serum (Lookfantastic, solo nombres comunes; Druni), Toner (Druni;
    Lookfantastic mismo conjunto en otro orden) y Sheet Mask caja de 10 (Lookfantastic; la unidad no tiene código);
    Soybean Nourishing Cream (Lookfantastic idéntica) y Toner (Lookfantastic, "Black Bean Extract" por Glycine Max).
  - **Erratas de la web corregidas** con las tiendas: "Glycine" → **Glycerin** en Birch Toner y Sheet Mask (Druni y
    Lookfantastic dicen glicerina/Glycerin, y el resto de la lista es igual), "Disostearyl" → Diisostearyl Malate.
  - **Fuera por lista distinta en la tienda**: Birch Juice Cream `8809738600221` (Druni y Lookfantastic sin Melia
    Azadirachta Flower Extract), Mugwort Cream `8809738605721` (Druni 43 ingredientes, la web 42), 1025 Dokdo Cleansing Oil
    `8809738605677` (Lookfantastic con 4 más). Fuera también Mugwort Toner (Lookfantastic le pone la lista de otro
    producto) y todo lo que no vende ninguna tienda española con lista (unos 60 productos de la web, sets y bundles aparte).
    El protector Birch Tree de Primor y Lookfantastic (`8809782551814`) es el envase UE, que no está en la web: fuera.
  - **Revisión FP/FN**: salta solo D6 (Cyclohexasiloxane) en el Birch Serum, que también está en la lista de la tienda.
    El aceite de manzanilla del Dokdo Cleanser no tiene regla (la 211 es lavanda y árbol del té). Sin perfume en ninguna.
    9 de 10 limpios. **0 correcciones del detector.** Regresión: **0 cambios** en las 9.263 fichas anteriores.
- ~~**Torriden**~~ — **12 productos, 14 códigos** (versión 2026-10-12-torriden).
  - **Fuente**: `torriden.us` (Shopify `torriden.myshopify.com`, la tienda de la marca para EE. UU., sin selector de países;
    torriden.eu redirige a ella; torriden.com es la coreana; torriden.es es un dominio aparcado). 71 fichas: lista de la
    ficha y `barcode` del `.js`. Misma regla que Round Lab: entra lo que **Druni o Primor** (las dos venden Torriden, con lista
    en inglés) enseñan **con el mismo EAN y la misma lista** (solo erratas, comas que faltan o nombres: "Macadamia
    Integrifolia" por Ternifolia, "Witch Hazel Extract" por Leaf Extract).
  - **Entran**: DIVE IN Serum, Toner, Cream, Soothing Cream (tarro y tubo), Skin Booster, Multi Pad y Cleansing Foam;
    CELLMAZING Brightening Ampoule, Pore Perfecting Ampoule y Brightening Mask (+ el EAN UE `8809784602187` de Druni y Primor,
    misma lista); BALANCEFUL Serum y Cleansing Gel.
  - **Fuera**: DIVE IN Cleansing Water (las tiendas sin Sodium Hyaluronate Crosspolymer ni Potassium Hyaluronate) y Cleansing
    Oil (las tiendas añaden Linalyl Acetate, Pinene y Alpha-Terpinene); DIVE IN Mask (la web da un código de Amazon,
    X002…, y la tienda otra lista); Solid In Lip Essence (lista distinta); Balanceful Cream y Mask (las tiendas no dan lista);
    los protectores Dive In de Druni y Primor (envase UE que no está en la web); el resto de la web sin tienda española;
    variantes "Duo Set", kits, regalos y fichas de Amazon.
  - **Revisión FP/FN**: salta solo el ácido salicílico (Capryloyl Salicylic Acid) ×3. Los aceites (bergamota, romero,
    jojoba, macadamia, argán) no tienen regla y ninguna lista lleva perfume. 9 de 12 limpios. **0 correcciones del
    detector.** Regresión: **0 cambios** en las 9.273 fichas anteriores.
- ~~**Laneige**~~ — 2026-10-12: **NO ENTRA por ahora** (0 productos).
  - Web oficial: `int.laneige.com` ("Laneige International", Shopify `laneige-international.myshopify.com`, para Asia:
    Singapur, Malasia, Tailandia…) publica la lista de cada producto ("WATER / AQUA / EAU, …"), pero **ningún código**
    (`barcode` vacío). us.laneige.com es la de EE. UU.; laneige.com, la coreana; no hay tienda europea ni española.
  - En España: **Primor** vende 16 (Lip Sleeping Mask por sabores, Lip Glowy Balm, Water Bank, Cica Sleeping Mask) con
    código, pero **sin lista**; Druni y Lookfantastic no la tienen; Sephora y Notino responden 403. Open Beauty Facts: 6
    fichas, ninguna con lista de un envase europeo.
  - Sin ninguna fuente que diga qué lista lleva el envase europeo, no se puede cumplir el aviso de Mariana para coreanas;
    además la web repite listas entre productos (Cream Skin Refiner con la del Mist; Water Bank Eye Cream con la del Essence
    Toner), así que atar por nombre no es seguro. Vía posible: foto de la etiqueta de un envase de Primor o Sephora.
- ~~**Innisfree**~~ — **6 productos, 10 códigos** (versión 2026-10-12-innisfree).
  - **Fuente**: `us.innisfree.com` (Shopify `amorepacificus.myshopify.com`, la tienda oficial de EE. UU.; innisfree.com
    redirige ahí). innisfree.es **no es la marca** (es una editorial); innisfree.eu, int., uk. y global. están tras
    "Just a moment…" (Cloudflare) o aparcados: no se fuerzan. 97 fichas, 41 con lista y 54 con código.
  - **En España** solo la vende **Lookfantastic.es** (18 fichas); Druni y Primor no la tienen y OBF no tiene ninguna
    escaneada en España. Regla de Round Lab: entra lo que Lookfantastic vende **con el mismo EAN y la misma lista**:
    Green Tea Amino Acid Cleansing Foam y Cleansing Oil, Green Tea Ceramide Milk (160 ml, 90 ml y recarga), Green Tea Enzyme
    Vitamin C Brightening Serum (30 y 50 ml) y Toner Pads (60 y 20), Volcanic BHA Pore Cleansing Foam (todas idénticas
    salvo "Water/Aqua/Eau").
  - Lección de extracción: la web cierra cada lista con "For informational purposes only…" pegado al último ingrediente; al
    principio se perdía el último (Acorus Calamus, Ferulic Acid…). Corregido antes de comparar.
  - **Fuera**: Cherry Blossom Glow Jam Cleanser `8809843682259` (Lookfantastic, otra lista), las mascarillas Energy (lista
    de otro sabor), los productos de Lookfantastic que no están en la web (Jelly Cream, Mineral Sunscreen, Retinol Salicylic
    Serum, Hyaluronic Toner, Seed Hyaluronic Cream, Bright-Eye Serum y Clay Mask, con otros EAN), sets y tríos.
  - **Revisión FP/FN**: fragancia ×3 (las dos espumas y el aceite llevan Parfum), propilenglicol ×1 (Ceramide Milk),
    ácido salicílico ×1 (Volcanic). PEG-32, PEG-100 Stearate, Sorbeth-30 Tetraoleate y PPG-13-Decyltetradeceth-24 sin aviso:
    la regla de etoxilados/PEG es solo de Hogar, como en todo el catálogo. 2 de 6 limpios. **0 correcciones del
    detector.** Regresión: **0 cambios** en las 9.285 fichas anteriores.
- ~~**Tirtir**~~ — 2026-10-12: **NO ENTRA por ahora** (0 productos). La web oficial `tirtir.global` es la tienda de EE. UU.
  (Shopify `tirtirus.myshopify.com`; tirtir.co.kr la coreana; tirtir.com un dominio en venta): 131 fichas, 68 con código y
  **solo una con lista**, la del Mask Fit Red Cushion en la ficha de Amazon y solo para el tono 21N. En España solo Primor
  vende Tirtir (Mask Fit Red Cushion y su mini, 11 códigos por tonos) y **sin lista**; Druni y Lookfantastic no la tienen.
  Sin lista por tono ni contraste con el envase europeo, no entra. Vía posible: foto de la etiqueta de cada tono.

**Bloque 3 (coreanas, segunda ola) cerrado el 2026-10-12**: entran SKIN1004 (65), Isntree (45), Round Lab (10), Torriden
(12) e Innisfree (6): 138 productos. Laneige y Tirtir no entran (sin lista del envase europeo). Criterio común: si la web
oficial vende en Europa (mercado España o UE en la propia tienda), su lista con su código, salvo que una tienda española
enseñe otra lista con el mismo EAN y ninguna otra confirme la de la web; si la web es solo de EE. UU., solo entra lo que
una tienda española vende con el mismo EAN y la misma lista.

**Bloque de peluquería profesional, 2026-10-12** (Mariana: "Sigue con peluquería, empezando por Moroccanoil"):
- ~~**Moroccanoil**~~ — **101 productos, 157 códigos** (versión 2026-10-12-moroccanoil).
  - **Fuente: la tienda oficial española** `es.moroccanoil.com` (Shopify de la filial europea, `moil-de.myshopify.com`;
    moroccanoil.com es la de EE. UU. y eu.moroccanoil.com la internacional). 163 fichas: lista del bloque "INGREDIENTES"
    (o "Ingredients") de cada ficha y `barcode` de cada tamaño en el `.js` (EAN `7290…`, Israel). Tamaños con la misma
    lista, una entrada con todos los códigos.
  - **Limpieza de listas**: se quita el código de fórmula que la web pega al final ("… VANILLIN. MOT02"), el aviso
    "Disclaimer…" y el texto de uso; "ALLERGENS:" se une a la lista; mayúsculas pasadas a mayúsculas iniciales;
    "Water/Aqua(/Eau)" → Aqua y "Parfum/Fragrance", "Fragrance/Perfume", "Fragrance (Perfume)", "Parfume" → Parfum.
    Erratas: "PERFUM" → Parfum (Treatment Purple), "TETRAMETHYL, ACETYLOCTAHYDRONAPHTHALENES" y "ACETYLOCTA-
    HYDRONAPHTHALENES" juntados.
  - **Fuera**: sets, dúos, kits de viaje y de descubrimiento, bundles, muestras, adornos navideños y regalos; "Refrescar,
    nutrir, ¡y listo!" (kit: la lista lleva "Moroccanoil Treatment: …" de varios productos); las fichas "be-an-original"
    (sin `.js`); Hair & Body Fragrance Mist genérica (sin lista); Body Lotion Soleil de Tanger 10 ml (sin código);
    cepillos y toallas.
  - **Contraste con OBF**: 7 fichas de la marca; solo 2 con lista y del mismo código (Hydrating Shampoo de México y Moisture
    Repair Shampoo del Reino Unido), transcritas con mucho ruido de OCR y mezcladas con el texto francés: no contradicen la
    web, pero no sirven para comparar línea a línea.
  - **Revisión FP/FN**: fragancia ×98 (todas las que llevan Parfum), fenoxietanol ×75, propilenglicol ×13, galaxólido (HHCB)
    ×13, eugenol ×10, salicilato de bencilo ×8, benzofenona-4 ×6, BHT ×5, ácido salicílico ×4, DDAC ×4 (Didecyldimonium
    Chloride, está en los acondicionadores), benzoato de bencilo ×4, D5 ×6 (también "Cyclomethicone"), D6 ×1, lavanda ×3,
    octinoxato ×3, octisalato ×3, oxibenzona ×2, laureth/sulfosuccinato ×4, nylon-12 ×1, metacrilato ×1. Todo está en las
    listas. Ninguna lista con perfume se escapa sin aviso. 1 de 101 limpio (Aceite de Argán Puro). **0 correcciones del
    detector.** Regresión: **0 cambios** en las 9.291 fichas anteriores.
- ~~**L'Oréal Professionnel**~~ — **70 productos, 124 códigos** (versión 2026-10-12-lorealpro).
  - **Fuente: la web oficial española** `lorealprofessionnel.es` (sitemap, 141 fichas de producto). Igual que L'Oréal Paris:
    JSON-LD `Product` con `gtin13` y `additionalProperty "Ingredients"` ("1239932 B - INGREDIENTS: …" hasta "(F.I.L. …)"),
    sinónimos con barra se queda el primero ("Aqua / Water / Eau" → Aqua, "CI 77499 / Iron Oxides" → CI 77499), mayúsculas
    a mayúsculas iniciales. Los **tamaños y recargas** de cada ficha salen de su selector (`{"EAN": …, "altText": "… 500
    ml"}`): misma lista, una entrada con todos los códigos (EAN-8 `30…` de L'Oréal incluidos, como en L'Oréal Paris).
    Se dejan fuera dos variantes cuyo nombre no es el del producto de la ficha (el acondicionador "Molecular 500 ml" en la
    ficha del Absolut Repair normal y la "Mascarilla Mini 50 ml" en la del sin aclarado).
  - **Fuera**: coloración (Majirel, Inoa, Dia Light, Dia Color: la web no da lista), Steampod (planchas y su sérum, sin
    lista), 9 tratamientos sin lista en la web (Absolut Repair Molecular pretratamiento, Curl Expression champú gel,
    estimulador y acelerador de secado, Metal Detox acondicionador y pretratamiento, Pro Longer mascarilla y concentrado,
    Tecni.Art Liss Control) y **los 4 decolorantes Blond Studio** (ver decisión W; además dos comparten el EAN `30163690`).
  - **Revisión FP/FN**: fragancia ×61, fenoxietanol ×45, salicilato de bencilo ×25, propilenglicol ×20, ácido salicílico
    ×16, clorhexidina ×16 (digluconato y diclorhidrato, en acondicionadores y mascarillas: está), laureth/SLES ×18, HHCB
    ×10, isoeugenol ×7, benzoato de bencilo ×3, lavanda ×2, metilparabeno ×2, BHT, eugenol, octisalato, sulfitos y
    polietileno ×1. Todo está en las listas; ninguna con perfume sin aviso. Salen limpias las tres lacas Infinium (sin
    perfume en la lista), Volume Dust y Volume Savage. **0 correcciones del detector.** Regresión: **0 cambios** en las
    9.392 fichas anteriores.
- **Decisión W para Mariana — persulfatos (no añadido)**: los decolorantes en polvo (Blond Studio y los de cualquier
  marca) llevan **Ammonium Persulfate y Potassium Persulfate** (a veces Sodium Persulfate). Hoy el detector no tiene regla y
  saldrían "limpios", así que no se han metido. Evidencia: el reglamento CLP los clasifica como **sensibilizantes
  respiratorios y cutáneos**; la ANSES (Francia) los señala como la **segunda causa de asma ocupacional por químicos**
  (tras los amonios cuaternarios) y recomienda reducir al mínimo la exposición de profesionales y público; una revisión
  sistemática de 2022 (Int Arch Occup Environ Health) los da como causa principal de rinitis y asma ocupacional en
  peluqueras. Propuesta: regla nueva en "Otros riesgos", "Persulfatos (sensibilizantes respiratorios y de la piel)",
  alias "ammonium persulfate, potassium persulfate, sodium persulfate, persulfato amónico, persulfato potásico, persulfato
  sódico", con nota de que son decolorantes de uso profesional. Si dices que sí, entran los Blond Studio (el que comparte
  EAN con otro, no) con el aviso; necesita build.
- ~~**Wella Professionals**~~ — **68 productos, 72 códigos** (versión 2026-10-12-wella).
  - **Fuente: la web oficial española** `wella.com/professional/es-ES` (sitemap es-ES, 118 fichas de producto). Código: el
    del botón "Dónde comprar" de la ficha (`ProductInfo… data-mm-ids`; los demás EAN de la página son de productos
    relacionados). Lista: sección "Ingredientes" tras el aviso de la ICCS; la web antepone el activo de la gama ("Complejo
    Nourish-In", "Caviar de lima", "Ingredientes principales: AHA, Omega-9…") y se corta en el primer ingrediente real
    (Aqua/Water/Eau, Water, Alcohol Denat., Cyclopentasiloxane, Butane…), y al final en "Beneficios" o "Modo de uso".
    Mayúsculas a mayúsculas iniciales; "Aqua/Water/Eau" → Aqua, "Parfum/Fragrance" → Parfum; ";" → ","; erratas
    "Olymethylsilsesquioxane" y "Phenoxyethamol". Minis de 30 ml con la misma lista, en la entrada del tamaño grande.
  - **EIMI con UPC de 12 cifras** (`070018…`, de Wella EE. UU.): son los códigos que publica la propia web española para
    esos envases; se guardan como EAN-13 con un 0 delante, igual que NYX.
  - **Fuera**: Ultimate Color acondicionador, Miracle Leave-in Mask (y su mini) y Shine Spray (sin lista en la web); EIMI
    Shape Me (la web da "…fragrance components like Limonene & Linalool": no es una lista INCI); Invigo Volume Boost Uplifting
    Hair Mist (lista corrupta en la web, con "Tocopherol.lycol, Tocopherol, 1,2-Hexanediol" repetido); fichas de gama sin
    producto. OBF tiene 24 fichas Wella, ninguna con un código de estas: sin contraste.
  - **Falso positivo de categoría (corregido en el dato, sin tocar el detector)**: "Nutricurls Milky Waves Spray
    Suavizante" salía como **Hogar** porque "suavizante" está en las palabras fuertes de limpieza y el nombre no dice
    "cabello" (la excepción ES_PELO no conoce "rizos/ondas/curls/waves"). Se llama ahora "… Spray Suavizante para el
    cabello". Propuesta para el próximo build (no hecha): añadir `rizo|onda|curl|wave|peinad|styling` a ES_PELO.
  - **Revisión FP/FN**: fragancia ×66 (todas las que llevan perfume; las 2 sin aviso, Scalp Balance Sensitive Shampoo y
    Senso Calm Mask, no lo llevan), metilparabeno ×39, fenoxietanol ×36, propilenglicol ×31, propilparabeno ×21, SLES y
    laureth ×19, salicilato de bencilo ×13, ácido salicílico ×12, octinoxato ×10, MIT ×8 y MCI ×8, BHT ×6, sulfitos ×5,
    D5 ×4, octocrileno ×2, butil y etilparabeno ×2, imidazolidinil urea ×2, D6, HHCB y benzofenona-4 ×1. Todo está en las
    listas. 0 limpios. **0 correcciones del detector.** Regresión: **0 cambios** en las 9.462 fichas anteriores.
- ~~**Montibello**~~ — 2026-10-12: **NO ENTRA por ahora** (0 productos). Las **listas oficiales están**:
  hair.montibello.com y skincare.montibello.com (WordPress/WooCommerce, ~470 URL de producto) dan "Ver todos los
  ingredientes" completo en cada ficha. Pero **ningún código**: ni en la ficha ni en la API de la tienda (las variantes
  llevan referencias internas, "MLSSM1"). Druni, Primor y Lookfantastic no la venden; OBF tiene 1 ficha sin lista. Los EAN
  que aparecen en el buscador (`8429525…`) son de anuncios de eBay, Superdrug y comparadores franceses, casi todos de
  gamas antiguas (Gold Oil, Treat Naturtech): atarlos por nombre a las listas actuales no es seguro. Vía posible: foto del
  envase con el código, o una tienda de peluquería española que publique EAN y nombre exacto.
- ~~**Tahe**~~ — **259 productos, 346 códigos** (versión 2026-10-12-tahe).
  - **Fuente: la web oficial** `tahecosmetics.com/es-es` (tahe.es redirige ahí; tahe.com da un certificado que no valida y
    no se fuerza). Sitemap de productos (403 URL, OpenCart). Lista: bloque "INGREDIENTS:" de la ficha, hasta "Fórmula
    transparente" (la explicación en castellano que la web pone detrás), "También te puede interesar" u "Opiniones". Código:
    el EAN de cada tamaño (`<span title="Ean: 8426827…">`). Tamaños con la misma lista, una entrada.
    "Aqua (Water)" → Aqua y "Parfum (Fragrance)" → Parfum.
  - **Fuera**: packs, kits y programas (la web les pone los EAN de sus componentes: 38 códigos repetidos, todos en packs),
    coloración y tintes (Organic Care, correctores: la web avisa de que los pigmentos cambian por tono y no los da),
    accesorios (peines, capas, bols, secadores, bolsas, camisetas), 24 fichas sin lista, 20 sin código y **8 fichas con
    varias listas en una** (una por variante sin decir qué EAN es cuál: Advanced Barber spray mate, Lipomit crema de manos,
    Infusion A+B Gold y Gold Radiance, lacas Flexible Fix y Clean Fixative, Laser System loción, Intense tónico termal).
  - **Revisión FP/FN**: fragancia ×224, fenoxietanol ×157, propilenglicol ×109, HHCB ×86, salicilato de bencilo ×47,
    laureth/SLES ×64, cocamida DEA ×12, eugenol ×10, MCI ×8 y MIT ×7, octinoxato ×8, D5 ×12, BHT ×7, benzoato de bencilo
    ×7, ácido salicílico ×7, lavanda ×6 y árbol del té ×4 (aceites), octocrileno ×6, benzofenona-4 ×6, octisalato ×5,
    sulfitos ×4, metacrilato de etilo ×3, retinal ×2, PMMA ×2, climbazol, octoxinol-12, tioglicolato, metil y
    propilparabeno ×1. Todo está en las listas. "Gel Hidroalcohólico higienizante de manos DermoProtect" sale como Hogar
    ("higienizante" es palabra fuerte de limpieza): es un biocida de manos, se deja así. 8 de 259 limpios.
  - **Un limpio dudoso, fuera de Alternativas hasta que decidas (decisión X)**: el **Serum capilar Nature**
    (`8426827724820`) no lleva "Parfum" en la lista pero sí Hexyl Cinnamal, Alpha-Isomethyl Ionone, Citral, Limonene y
    Linalool. Los dos primeros son de perfume sintético (no salen de los cítricos que declara), así que lleva perfume sin
    nombrarlo. Hoy en Alternativas no hay ningún producto así (comprobado: 0 de 1.549). Queda en `genera.py`,
    `PENDIENTE_DECISION`. **0 correcciones del detector.** Regresión: **0 cambios** en las 9.530 fichas anteriores.
- **Decisión X para Mariana — alérgenos de perfume sin "Parfum" (no añadido)**: propuesta de que el detector dé el aviso de
  fragancia cuando una lista sin Parfum/Fragrance/Aroma lleve alérgenos que solo vienen de perfume sintético (Hexyl
  Cinnamal, Alpha-Isomethyl Ionone, Butylphenyl Methylpropional, Amyl Cinnamal, Hydroxycitronellal, Isoeugenol, Benzyl
  Cinnamate…), y no cuando son los de un aceite esencial declarado (Limonene, Linalool, Citral, Geraniol…, como hoy).
  Necesitaría build. Mientras, cada caso así que salga limpio se aparta de Alternativas a mano.
- ~~**Valquer**~~ — **293 productos, 338 códigos** (versión 2026-10-12-valquer).
  - **Fuente: la tienda oficial** `valquer.com` (Shopify `valquer-laboratorios.myshopify.com`, española). 423 fichas: lista
    del bloque "Ingredientes +" (hasta "🔎 Descubre más… Cosmile Europe" o "Información Técnica") y `barcode` de cada
    tamaño en el `.js`. Mayúsculas a mayúsculas iniciales. Los dos "Agua Oxigenada 20 vol (6 %)" (75 ml y otro formato, misma
    lista) en una entrada.
  - **Fuera**: 118 packs, sets, kits y regalos (llevan varias listas); 4 fichas con varias listas (Valquer Shake, crema con
    retinal + sérum, SBS Divinity Effect); 2 sin código; las botellas vacías del Valquer Shake ("producto protegido por
    patente" en vez de lista); **los 3 decolorantes con persulfatos** (Decoblue, Decoblue V-Plex, Decolorante sin amoniaco),
    a la espera de la decisión W, como los de L'Oréal Professionnel.
  - **Tintes**: los V-Plex llevan p-fenilendiamina y resorcinol en su propia lista (la crema de color sola; el oxidante es
    otro producto con su código), así que entran: salta PPD ×57 y resorcinol ×61.
  - **Revisión FP/FN**: fragancia ×274, fenoxietanol ×178, propilenglicol ×166, HHCB ×98, laureth/SLES ×99, sulfitos ×79,
    resorcinol ×61, PPD ×57, salicilato de bencilo ×53, BHT ×47, cocamida DEA ×21, MIT ×21 y MCI ×21, benzoato de bencilo
    ×21, octinoxato ×13, eugenol ×10, D5 ×9, oxibenzona ×7, octocrileno ×6, tioglicólico ×4, benzofenona-4 ×4, octisalato
    ×3, lavanda y árbol del té ×4, isoeugenol ×2, retinol/retinyl ×3, negro de humo, acetato de celulosa y ácido salicílico
    ×1. Todo está en las listas. Limpios 11: aguas oxigenadas y oxidantes en crema (sin perfume; `genera.py` ya aparta lo
    corrosivo de Alternativas), aceites puros (rosa mosqueta, Método Curly), exfoliante Aqua-gel y líquido para vendas
    frías. Ninguno con alérgenos de perfume sin Parfum (decisión X). **0 correcciones del detector.** Regresión: **0
    cambios** en las 9.789 fichas anteriores.

**Bloque de peluquería cerrado el 2026-10-12**: entran Moroccanoil (101), L'Oréal Professionnel (70), Wella (68), Tahe (259)
y Valquer (293): 791 productos. Montibello no entra (listas sin códigos). Decisiones abiertas: W (persulfatos) y X
(alérgenos de perfume sin Parfum).
Corrección en Alternativas (2026-10-12p): el "Oxidante en crema 10 vol (3%)" de Valquer salía como sérum facial (el tipo
se deduce del nombre y el agua oxigenada no va la segunda en su lista, así que no lo paraba el filtro de corrosivos).
`genera.py` aparta ahora por nombre los oxidantes de coloración (oxidante, agua oxigenada, revelador, developer,
peróxido). Alternativas: 1.557.

**Decisiones W y X aprobadas por Mariana (2026-10-12: "si a otros riesgos" / "de acuerdo") y hechas** (versión
2026-10-12-decisiones-wx; **necesita build**):
- **W — Persulfatos**: regla nueva en "Otros riesgos" (`ingredients.js`, OTROS_RIESGOS), "Persulfatos (decolorantes)",
  severidad media, etiqueta "Sensibilizante respiratorio y de la piel", solo Cuidado personal; alias ammonium, potassium y
  sodium persulfate/persulphate y sus nombres en castellano. Fuente: CLP (Resp. Sens. 1 · Skin Sens. 1) y ANSES. Entran los
  decolorantes apartados: Blond Studio Platinium Plus y Polvo 9 tonos Bonder Inside (L'Oréal Professionnel; los otros dos
  siguen fuera porque comparten el EAN `30163690`) y Decoblue V-Plex, Decoblue y Decolorante capilar sin amoniaco (Valquer;
  el último se llamaba "Decolorante SIN amoniaco" y salía como Hogar por "amoniaco": ahora lleva "capilar"). 5 productos,
  6 códigos, todos con el aviso.
- **X — Alérgenos de perfume sintético sin "Parfum"**: ficha nueva 215, "Fragancia sin declarar (alérgenos de perfume
  sintético)", solo Cuidado personal (la 193, que salta con cualquier alérgeno, sigue siendo solo de Hogar). Salta cuando
  la lista no tiene Parfum/Fragrance/Aroma, no declara origen natural ni "sin ftalatos", y lleva un alérgeno que **no
  sale de aceites esenciales**: Hexyl Cinnamal, Amyl Cinnamal, Amylcinnamyl Alcohol, Alpha-Isomethyl Ionone, Butylphenyl
  Methylpropional, Hydroxycitronellal, Hydroxyisohexyl 3-Cyclohexene Carboxaldehyde y Methyl 2-Octynoate. Se quedaron
  fuera de la lista, a propósito, los que también traen algunos aceites naturales (Isoeugenol, Benzyl Cinnamate, Benzyl
  Salicylate, Coumarin, Cinnamal): con ellos no se puede saber si hay perfume añadido. Sin categoría conocida se enseña
  solo la 193, para no repetir el aviso.
- **Regresión sobre las 10.082 fichas: 3 cambios, los tres buscados** (ganan la 215): L'Oréal Paris Shirt Protect Roll-on
  (`3600524268503`, la lista oficial no pone Parfum pero lleva Alpha-Isomethyl Ionone y Hexyl Cinnamal), SKIN1004 Centella
  Cream (aceites de lavanda y naranja + Hexyl Cinnamal) y Tahe Serum capilar Nature (que estaba apartado a mano y vuelve a
  `genera.py` sin excepción). Ningún producto con persulfatos estaba en el catálogo antes. 0 cambios no buscados.

**Enlaces de Amazon, tanda del 2026-10-12 (Alternativas 2026-10-12r): de 213 a 301 productos con enlace.**
- Mariana vio productos nuevos de Alternativas sin enlace que sí están en Amazon: desde el 07-10 no se había buscado
  ninguno de los que fueron entrando. Mismo método de la decisión del 07-10: solo el buscador restringido a amazon.es
  (8 agentes en paralelo), nunca se abre Amazon; ficha del producto exacto (otro tamaño vale), sin packs ni importación.
- Se buscaron 179 de los 369 productos que no son maquillaje: **88 ok** (a `amazon_auto.json`), **36 dudosos** (a
  `amazon_auto_dudosos.json`, no se enlazan; dos pasados a dudoso en la revisión: Delial gotas faciales, ficha en onzas,
  y Ben & Anna Persian Lime, el catálogo es el recambio con estuche) y **55 sin ficha** (nuevo `amazon_sin_ficha.json`,
  para no repetirlos).
- El buscador tiene un cupo de **200 búsquedas por turno** compartido entre todos los agentes; se agotó a mitad. La cola
  entera queda en `amazon_pendientes.json` (todos los productos de Alternativas sin enlace y sin buscar, maquillaje
  incluido) y se sigue por turnos.

**Respuestas de Mariana del 2026-10-13** (antes de lanzar el build, para juntar cambios):
- **Rizos/ondas como pelo (hecho, va en el build)**: `products.js`, en guessCategoria la excepción del pelo (ES_PELO) reconoce
  también "rizo", "ondas", "curl" y "wave", salvo que el nombre hable de ropa/colada/laundry/fabric (un suavizante de ropa "Ondas
  del mar" sigue siendo Hogar). Con la categoría por texto y sin base conocida, "suavizante/softener" con palabra de pelo
  tampoco cuenta como Hogar. Regresión: 0 cambios en el catálogo (el spray Nutricurls ya se había renombrado).
- **Crema de Nuud**: entra (arriba).
- **Wild**: Mariana lo tiene en casa y el envase no trae la lista de ingredientes: no hay foto posible. Sigue fuera.
- **Ecover y Montibello**: "sin código español no pasa nada desde que se vendan online", porque la gente los compra. Se
  reabren: listas oficiales + códigos de tiendas online que los vendan (europeas incluidas), atados por nombre exacto.
  Fussy, Laneige y Tirtir siguen como están.
- **Puntomatic Pastillas Blanco Puro**: sin forma de saber cuál de las dos listas es, no se hace nada.
- **Orden de trabajo**: enlaces de Amazon (seguir con los 1.100 pendientes) → cola de marcas (maquillaje de perfumería
  empezando por Sephora Collection, natural y orgánico, farmacia, íntima y menstrual, dental, marcas blancas de Carrefour y
  Eroski) → reintentar las webs que no respondían (Corpore Sano, Lidl para W5).
- **Firestore rules**: lo publica Mariana desde el iPad.

**Enlaces de Amazon, segunda tanda (2026-10-13, Alternativas 2026-10-13b): de 301 a 375 productos con enlace.**
- Los 190 de piel, pelo y hogar que quedaban, en 4 agentes con cupo repartido (48 búsquedas cada uno): **74 ok**, **34
  dudosos** y **82 sin ficha**. Ya no queda ninguno de piel, pelo y hogar sin buscar.
- Pasados a dudoso en la revisión: las marcas blancas de supermercado (Deliplus, Dia Imaqe, Eroski, Facial Clean, Feel
  Free, Cosmia, Natulim: en Amazon las vende un revendedor, no la marca, y no cumple el punto 5), SVR Palpebral Baume (la
  ficha dice "Palpecal") y el Bálsamo Universal BIO de Mustela (la ficha no dice BIO).
- **Pregunta para Mariana**: las mascarillas Anua de colágeno (Heartleaf, Peach, Rice) solo están en caja de 4, y la
  COSRX Glass Glow Hydrogel en caja de 3; la marca no parece venderlas sueltas. Hoy están como dudosas (sin botón) porque
  las cajas de varias unidades no se enlazan.
- Quedan **910 de maquillaje** en `amazon_pendientes.json`.
### 2026-10-03 · Tercera cola de marcas (pedida por Mariana el 2026-10-03)
De una en una, cerrando cada marca (revisión FP/FN + regresión + versión nueva de catalogo.json)
antes de empezar la siguiente. Si aparece algo en "Huecos del catálogo" o en Buscados antes de
empezar una marca, va primero. Avisos de Mariana: en Durex y Control deben saltar nonoxinol-9
(35), propilenglicol (38) y fragancia sin dispararse por error; en Cumlaude, Chilly y Saforelle
(mucosa) la clorhexidina (37) solo cuando esté de verdad; Kiko y Rituals por sitemap; en Rituals,
velas y ambientadores son Hogar; K-beauty: comprobar que el INCI de la web (en inglés) es el del
envase europeo.
1. ~~Durex (lubricantes, geles y preservativos)~~ — **cerrada 2026-10-03** (versión 2026-10-03b): 6 productos, 7 códigos; ver su apartado
2. ~~Control (lubricantes y preservativos)~~ — **cerrada 2026-10-03** (versión 2026-10-03c): 3 productos, 3 códigos (solo las cremas publican INCI); ver su apartado
3. ~~Cumlaude Lab (higiene íntima)~~ — **cerrada 2026-10-03** (versión 2026-10-03d): 30 productos, 31 códigos; ver su apartado
4. ~~Chilly (higiene íntima)~~ — **revisada 2026-10-03: NO ENTRA, la marca no publica INCI en ningún sitio oficial.** chilly-intimate.com/es (14 fichas: geles, sin aclarado, toallitas) y /it (22 fichas, también desodorantes íntimos y mascarillas) solo dan ingredientes destacados (mentol, ácido láctico, pH); ni lista ni código. Igual que en la segunda cola (2026-09-25). Sin versión nueva del catálogo (no cambia nada).
5. ~~Saforelle (higiene íntima)~~ — **cerrada 2026-10-03** (versión 2026-10-03e): 5 productos, 6 códigos; ver su apartado
6. ~~Kiko Milano (maquillaje)~~ — **cerrada 2026-10-03** (versión 2026-10-03f): 1054 productos, 1765 códigos; ver su apartado
7. ~~Rituals (cuerpo, baño y perfumados)~~ — **cerrada 2026-10-03** (versión 2026-10-03g): 498 productos (23 de Hogar), 540 códigos; ver su apartado
8. ~~Beauty of Joseon (K-beauty)~~ — **cerrada 2026-10-03** (versión 2026-10-03h): 16 productos, 18 códigos (lista del envase UE/ROW); ver su apartado
9. ~~COSRX (K-beauty)~~ — **cerrada 2026-10-03** (versión 2026-10-03i): 71 productos, 92 códigos (listados del mercado UE de la tienda oficial); ver su apartado
10. ~~Anua (K-beauty)~~ — **cerrada 2026-10-03** (versión 2026-10-03j): 36 productos, 60 códigos (25 de envases UE, de tiendas y OBF); ver su apartado
11. ~~Uriage (dermocosmética)~~ — **cerrada 2026-10-03** (versión 2026-10-03k): 98 productos, 117 códigos; ver su apartado
12. ~~Nuxe (dermocosmética)~~ — **cerrada 2026-10-03** (versión 2026-10-03l): 127 productos, 147 códigos; ver su apartado
13. ~~Martiderm (dermocosmética)~~ — **cerrada 2026-10-03** (versión 2026-10-03m): 50 productos, 59 códigos; ver su apartado
14. ~~Olaplex (capilar)~~ — **cerrada 2026-10-03** (versión 2026-10-03n): 13 productos, 17 códigos; ver su apartado. **Tercera cola terminada.**

### 2026-10-04 · Cuarta cola, "grupo 1" (pedida por Mariana el 2026-10-04): Axe, Signal, Gillette, La Toja, Mixa, Johnson's
Marcas de súper y droguería que no estaban, por las vías que ya funcionaban. Resultado: **5 marcas nuevas,
55 productos, 63 códigos** (versiones 2026-10-04g a 2026-10-04k). Revisión FP/FN sin falsos positivos ni negativos
nuevos; regresión: 0 cambios en las 7304 fichas anteriores. Scripts en el scratchpad, carpeta `g1/`.
1. ~~**Axe** (Unilever)~~ — **cerrada** (versión 2026-10-04g): **28 productos, 29 códigos.** `axe.com/es`, misma
   plataforma y método que Dove y Rexona (listado paginado `productlist-5aa48564d5~N`, 35 fichas, código y lista de
   la misma variante en `data-productvariants`; `g1/ul.py`, `g1/gen_axe.py`). EAN-8 de Unilever (`59…`) auténticos,
   como en Dove. Contraste con la etiqueta de OBF del mismo código (13 con lista):
   - Entran por OBF, porque la web no trae lista: bodyspray Black Vanilla 150 ml y geles de ducha Black y Dark
     Temptation, con etiqueta limpia y el mismo código.
   - Gel de ducha Apollo: la etiqueta de OBF es la fórmula vieja con Lilial, que no se puede vender desde 2022, así
     que vale la lista de la web.
   - **Fuera:**
     - Bodyspray Black Remixed BZRP: lista cortada en la web.
     - Black Vanilla 35 ml y EDT Dark Temptation: sin lista.
     - Dark Temptation 35 ml: la web da otra fórmula y la etiqueta de España de ese código da la del de 150 ml.
     - Ice Chill 35 ml: misma lista que el Dark Temptation 35 ml.
     - Emerald Geranium: misma lista que Blue Lavender, que sí confirma su etiqueta; regla de Rexona.
2. ~~**Signal** (Unilever)~~ — **cerrada** (versión 2026-10-04h): **3 productos, 3 códigos.** `signal.es` tiene 12
   fichas y ninguna lista en texto. Para 2 códigos publica la **foto oficial de la etiqueta de ingredientes** en
   `assets.unileversolutions.com` (se toma la más reciente): Protección Anticaries 75 ml 8413300284803 y
   Blanqueador Bicarbonato 75 ml 8413300330760. Además, el Infantil 0-6 años fresa 8720181501814 entra por la
   etiqueta de OBF del mismo código (envase con texto en castellano).
   - **Fuera:**
     - Los 100 ml de Anticaries 3014230002090: es un código francés y la etiqueta de OBF da otra fórmula, sin
       anetol ni aceites de menta, así que no se puede dar por hecho que los tamaños comparten lista.
     - El de 100 ml del Bicarbonato, por lo mismo.
     - Integral 8 y Junior: sin lista en ningún sitio.
     - Cepillos.
3. ~~**Gillette** (P&G)~~ — **cerrada** (versión 2026-10-04k): **3 productos, 3 códigos.** gillette.es (y .fr, .de,
   .it, .pt) da el código de cada variante pero **ninguna lista**, igual que Oral-B. Por eso se usa el método de
   Oral-B: dos listas idénticas e independientes, una con el código en la misma ficha (Arenal, dosfarma) y otra de
   incidecoder. Entran:
   - Gel de afeitar Fusion con aceite de almendras 7702018617074 (Arenal = incidecoder).
   - King C. gel limpiador barba y rostro 8001841705637 (dosfarma = Arenal = incidecoder).
   - King C. aceite para barba 8001841705750 (Arenal = incidecoder).

   **Fuera:**
   - Bálsamo King C.: Arenal y el pack de dosfarma dan una lista; incidecoder da otra, con Cetearyl Alcohol y sin
     alcohol isopropílico.
   - Series gel refrescante 8006540765210: Arenal da la lista del de té verde con el código del de eucalipto, y
     dosfarma una lista en orden alfabético.
   - Classic Original y Classic Sensitive: la misma lista en los dos.
   - Labs: las listas no coinciden.
   - Gama SKIN y el resto: una sola fuente o ninguna.
   - Desodorantes: listas traducidas o una sola fuente.
4. ~~**La Toja** (Henkel)~~ — **revisada: NO ENTRA.** latoja.com tiene 13 fichas sin código, y la lista va agrupada
   por origen ("Origen vegetal: …") con un "6 % restante" sin nombrar: no es la lista completa. Henkel no la
   publica en otro sitio (mysds es solo para detergentes). Mismo caso que Syoss. Sin versión nueva.
5. ~~**Mixa** (L'Oréal)~~ — **cerrada** (versión 2026-10-04i): **13 productos, 14 códigos.** mixa.es no es de la
   marca (es una web checa). Mixa se lanzó a la vez en España y Portugal, y **mixa.pt** tiene en cada ficha el
   `gtin13` del JSON-LD y la lista oficial en formato L'Oréal (con F.I.L.); se limpia con el mismo
   `lp_parse.limpia_inci` que L'Oréal Paris. Las lociones Ceramide Protect de 250 y 400 ml comparten lista y van en
   una entrada.
6. ~~**Johnson's** (Kenvue)~~ — **cerrada** (versión 2026-10-04j): **8 productos, 14 códigos.**
   - **Método nuevo, aprobado por Mariana el 2026-10-04 ("Dale a Johnson").** Vale para cualquier marca que publique el
     mismo número de fórmula en dos webs oficiales. johnsonsbaby.es da los códigos de cada ficha (todos los tamaños) y
     la lista **traducida al castellano** ("Agua, Betaína de cocamidopropilo…"), que no vale. Pero cada lista lleva
     el **número de fórmula del fabricante** (`[PR-0006412]`). johnsonsbaby.co.uk publica, con el mismo número, la
     **lista INCI oficial**.
   - Solo entra si las dos cosas cuadran: el mismo número de fórmula, y la traducción española que coincide
     ingrediente a ingrediente, y en el mismo orden, con la lista británica. Las listas son de la marca y el código
     es de la ficha española.
   - Entran: champú clásico (5 códigos), champú Dulces Sueños (2), loción suave (2), baño de burbujas, Top-to-Toe 3
     en 1, Comfort Touch loción, crema de peinado Rizos Definidos y polvos de talco de almidón de maíz.
   - **Fuera:**
     - Loción Dulces Sueños: la ficha española lleva el número de la Comfort Touch y otra lista distinta. Es la
       prueba de que el número solo no basta.
     - Gel de baño y aceite Dulces Sueños: la web británica no da la lista completa.
     - Crema del pañal, champú de camomila y bastoncillos: no están en la web británica.
     - Fichas españolas sin número de fórmula.

### 2026-10-04 · Decisión de Mariana: la foto trasera del súper de El Corte Inglés vale como fuente
**"En la foto trasera, si logramos leer los ingredientes, es una fuente correcta para sacar los ingredientes de ese
mismo envase."** Cómo se aplica:
- **Qué se usa.** Cada ficha de `elcorteingles.es/supermercado/` da el código de barras (`/supermarketStore/<EAN>`) y
  las fotos del envase en `cdn.grupoelcorteingles.es/SGFM/dctm/MEDIA0x/…____N__1200x1200.jpg`; muchas de 2400 px. Se
  abre la foto de la **parte de atrás** y se transcribe la lista.
- **Condiciones:**
  - **El código impreso en la foto manda.** Si coincide con el de la ficha, la lista va a ese código. Si no
    coincide, por ser un envase nuevo o de promoción, la lista va al código **de la foto**, que es el del envase
    fotografiado, y no al de la ficha.
  - **Se lee entero y sin dudas.** Si un nombre no se lee, o la lista da la vuelta al envase y la foto la corta
    (roll-on, botellas redondas), fuera.
  - Se respeta la lista tal cual: duplicados incluidos, "Aqua (Water)" pasa a "Aqua" y "Parfum (Fragrance)" a "Parfum".
- **Hogar no:** la etiqueta de un detergente no lleva la lista completa (648/2004). Para Hogar la web solo sirve como
  fuente de códigos, cruzados con el portal del fabricante (decisión R).
- **Barrido (2026-10-04):** 3395 productos en perfumería, higiene, bebé y droguería, todos con código.
  - 486 ya estaban en Nura.
  - 1346 son cosmética o higiene que falta: 804 de 163 marcas nuevas y 542 de 59 marcas que ya teníamos.
  - 706 son de Hogar.
  - 857 no llevan lista: comida infantil, pañales y utensilios.
  - Inventario producto a producto: `ECI_lo_que_no_tenemos.csv` en el scratchpad (`hg/eci/`). Scripts: `crawl.py`,
    `compare.py`, `clasifica.py`, `fotos.py`.
- **Prueba (versiones 2026-10-04l y m):**
  - **Instituto Español: 5 de 24.** 16 fichas solo tienen la foto delantera; los dos roll-on tienen la lista
    cortada por la curva; el Cremoso de 950 ml tiene la letra ilegible. Entran gel, champú y crema Pieles Atópicas,
    y las cremas de manos Manos Perfectas pantenol y antimanchas SPF 20. Es la primera vez que la marca tiene
    productos: su web sigue tras Cloudflare.
  - **Natural Honey: 13 de 16, marca nueva.** Hoy la distribuye Brandcare/Sodalis, ya no Instituto Español. Dos
    van al código de la foto:
    - Gel Amazonia: la ficha da 8411126047367, un código antiguo; la foto, 8008970061344.
    - Loción Nutritiva Intensa: la ficha da 8008970062600; la foto es el envase de promoción 330 + 70 ml,
      8008970061436.

    Fuera, por tener solo la foto delantera: AdvancedCare Elixir, aceite Oil&Go y desodorante.
  - Revisión FP/FN: sin falsos positivos. "Tris(tetramethylhydroxypiperidinol) citrate" sale en la lista de
    vigilancia por "tris(", pero es un estabilizante de luz y no un organofosforado: no es falso negativo.
    Regresión: 0 cambios en las 7359 fichas anteriores.

### 2026-10-04 · Auditoría de Reckitt: etiqueta del envase frente al portal (pedida por Mariana)
Lo de Flor hizo pensar que el portal de Reckitt (rbeuroinfo.com) puede ir por detrás del envase. Se han revisado los
códigos de Reckitt que entraron por nombre (decisión R): **68 en el catálogo, 44 con foto de El Corte Inglés legible**.
Las fotos de Consum son de 300 px y no se leen.
- **Cómo:** en cada foto se lee la declaración de ingredientes y la frase "Contiene …" de la etiqueta de peligro, y se
  comparan los nombres concretos (alérgenos, conservantes, enzimas) con la lista del catálogo (`hg/audit/`).
- **Criterio:**
  - En **detergentes y lavavajillas** (648/2004 obliga a declarar los alérgenos por encima del 0,01 % y todos los
    conservantes), cualquier diferencia en un sentido o en otro deja fuera la lista.
  - En **ambientadores**, la etiqueta solo nombra lo que pasa del 0,1 % (CLP). Solo cuenta lo que la etiqueta nombra y el
    catálogo no tiene. Que al catálogo le "sobren" alérgenos no lo contradice.
- **Resultado:** 21 códigos contradicen la lista.
  - **Colon:** "NUEVA FÓRMULA" sin Amyl Salicylate ni OTNE en Gel Activo, Vanish Advanced y Sensaciones; en Profesional,
    además, falta Linalool; Polvo Activo declara Linalool; las Powercaps Nenuco y Vanish declaran Benzisothiazolinone.
  - **Finish:** Ultimate Fresh declara Benzyl Benzoate y Geraniol, y su envase lleva el código 8410104914110, que estaba
    puesto como "Ultimate"; Quantum Limón; el ambientador Lima & Limón.
  - **Air Wick:** recambios Flor, Campo de Lavanda, Flor de Cerezo & Frambuesa, Lirio de Luna y Fruta de la Pasión
    (Delta-Damascone en vez de Alpha); Essential Mist Lavanda; Decosphere Magnolia.
  - **Cillit Bang Limpiacristales:** el catálogo trae CMIT/MIT y la etiqueta no declara ningún conservante.
  - **Calgon Pastillas 4en1:** el catálogo trae 2-Benzylideneoctanal y la etiqueta no.
- **Quitados: 26 códigos** (versión 2026-10-04-rb-audit): esos 21 y los 5 que compartían ficha con ellos sin foto propia
  (Colon Vanish Advanced, Gel Activo y Powercaps Vanish de Consum, Lirio de Luna y Calgon pastillas de 15). En Finish
  Ultimate y Quantum solo salen los códigos que fallan, porque los otros sí coinciden.
- **Se quedan:**
  - 11 COINCIDE.
  - 5 ambientadores que solo tienen alérgenos "de más" en el catálogo.
  - 8 sin declaración legible.
  - 18 sin foto que se pueda leer (Consum o web): Freshmatic, Finish Power All in 1 y Essential, Colon Gel Nenuco y
    Powercaps Limpieza Higiénica, Cillit Bang WC…
- **Decisión de Mariana (2026-10-04): "si hay cosas mal no las vamos a poner".** Salen también los 26 sin comprobar
  (versión 2026-10-04-rb-audit2) y el perfumador Flor Lavanda, que había entrado solo por el nombre. De Reckitt por nombre
  quedan **16 códigos, todos comprobados con su etiqueta**. La misma revisión se pasa al resto de Hogar atado por nombre
  (Henkel, P&G, Unilever, KH-7).
- **Precisión de Mariana (2026-10-04): "si la info está validada directamente del fabricante, no quites".** Se lee así:
  cuando es el fabricante quien liga el código al producto (su portal o su web dan el EAN), el código se queda, salvo que la
  etiqueta de ese mismo envase lo contradiga.
  - Vuelven 12 códigos de Reckitt cuyo EAN sale de la web de la marca (finish.es, airwick.es, cillitbang.es) y que se habían
    quitado solo por no tener foto legible (versión 2026-10-04-rb-audit3): Finish Quantum, Power All in 1 (2), Power All in 1
    Limón y Power Essential Limón; Air Wick Lirio de Luna (recambio), Flor de Cerezo y Freshmatic Oasis Turquesa y Delicias de
    Verano; Cillit Bang colgador WC, Power Gel WC y Manchas de Humedad.
  - No vuelven 8410104914110 (su envase es Ultimate Fresh, con otros alérgenos) ni el recambio Air Wick Flor 8410104017026:
    los contradice su propia etiqueta.

### 2026-10-04 · Auditoría de Henkel, P&G, Unilever, KH-7 y Frosch (decisión R)
Misma revisión que en Reckitt, sobre los **122 códigos atados por nombre** (Consum/Mercadona, El Corte Inglés y fotos de Open
Food Facts). Ninguno está ligado por el fabricante. Persán, Frosch (portal), Nuncas, Quicesa, Químicas Oro, Disiclin y HG van
por EAN del fabricante y no entran en la revisión. Se comprobaron 102 con foto legible (El Corte Inglés, Mercadona a tamaño
grande u Open Food Facts); los otros 20 solo tienen foto de Consum (300 px).
- **Resultado:** 34 COINCIDE, 39 NO COINCIDE y 29 ILEGIBLE.
- **Fallos típicos:** fórmulas "nueva" o "novedad" con otros alérgenos:
  - Lenor Aire Fresco, con 12 sustancias que el portal no trae;
  - Ariel Pods;
  - Skip cápsulas y Ultimate;
  - Mimosín Azul Vital, con Sodium Benzoate en vez de Formic Acid;
  - Wipp Express Limpio & Liso e Higiene, con MIT, Linalool y Hexyl Cinnamal;
  - Vernel Lirio, Maldivas y Cielo Azul;
  - Bref Pine sin Limonene;
  - Dixan Gel Total+ y Micolor con MIT sin declarar en el catálogo;
  - KH-7 Sin Manchas, que es otra fórmula con peróxido de hidrógeno.
- **Criterio sobre la ampliación de alérgenos (Reglamento 2023/1545):** si lo único que "sobra" en el catálogo son alérgenos de
  la lista ampliada, la ficha se queda. Los envases tienen plazo hasta 2026-2028 para declararlos, así que no prueba que la
  lista esté mal (Fairy Poder 3 en 1, Wipp Power Caps, Bref Blue Activ Floral y Power Activ Lavender, Dixan Trio-Caps, Somat
  Deo Perls).
- **Quitados: 84 códigos** (versión 2026-10-04-hogar-audit): todos los NO COINCIDE (salvo los de la lista ampliada), todos los
  ILEGIBLE, los 20 de Consum y 2 que coinciden pero con la foto de otro código (Fairy Ultra 4084500183087, Somat
  abrillantador 9000101369236).
  - Se quedan **38**.
  - Ariel, Skip, Don Limpio, Ambi Pur, Micolor, Estrella y Conejo quedan sin productos.
  - Vernel pasa de 9 fichas a 2, Bref de 8 a 3 y Dixan de 5 a 1.


### 2026-10-04 · El Corte Inglés: cosmética por foto trasera y Hogar por decisión R (cerrada)
Mariana pidió seguir marca a marca con la foto trasera y, después, Hogar.

**Cosmética.**
- **Cómo se hace.** Agentes en paralelo leen las fotos con las condiciones de la decisión (`hg/eci/INSTRUCCIONES.md`).
  Se aplica por tandas con `hg/eci/aplica_lote.py`, que:
  - comprueba el dígito de control;
  - quita los códigos que ya están en el catálogo;
  - quita las listas con Lilial o HICC;
  - junta en una entrada los envases con el mismo nombre y la misma lista.

  En cada tanda pasan la regresión, la revisión FP/FN y la clasificación Hogar/Cuidado personal. Además se compara a
  mano una muestra de lecturas con su foto.
- **Reglas añadidas por el camino:**
  - si la trasera no dice la variante, fuera;
  - EAN-8 con 8 cifras;
  - vale una imagen plana de la etiqueta de la misma ficha si el código se ve en la foto del envase;
  - tintes con varios componentes, fuera.
- **Aplicado hasta ahora (versiones 2026-10-04-eci00 a eci03):**
  - **Veckia**, marca propia de El Corte Inglés: 34, marca nueva. Sus fotos son el arte plano de la etiqueta y se leen
    perfectas.
  - **Pantene** +29, **Dove** +20, **Nivea** y **H&S** 18.
  - **Olay** 2 y **Listerine** 1, marcas nuevas.
  - **Maybelline: 0**, porque ninguna ficha tiene foto trasera.
- **Resto de tandas (eci04 a eci16; la 17 no dio nada):**
  - eci04: Colgate +14, Palmolive 14 y Chilly 8.
  - eci05: Herbal Essences 5, OGX 6 y Old Spice 14.
  - eci06: Lactovit y Sanex +9.
  - eci07: Johnson's, Giorgi 5, Ciroa 5; Elvive va dentro de L'Oréal Paris.
  - eci08: Colgate Total, Pardo 9 y Rexona roll-on 4.
  - eci09: Control 1, Chicco 4 y John Frieda 3.
  - eci10: Oral-B, Moussel y Axe +3.
  - eci11: Dodot y Sanex; Original Remedies va dentro de Garnier.
  - eci12: Le Petit Marseillais 5 y Wilkinson Sword 1 (nuevas); Vaseline +5, TRESemmé +4 y Colgate +5.
  - eci13: Denenes 3, Becasan Nature 2, Shakeup 1 y Lida 1 (nuevas); H&S Derma X Pro +3 dentro de Head & Shoulders.
  - eci14: Timotei 3 códigos, Yacel 3, Revlon 3 y Got2b 1 (nuevas); Pantene +2.
  - eci15: Iroha 2 e IQC 1 (nuevas); Garnier Fructis, Dove Men y Gillette +1.
  - eci16: Brush Baby 2, y Heno de Pravia, Salustar, Williams, Vagisil, The Fruit Company, S3 y Gotas de Oro 1 cada
    una (nuevas); Sanytol, Gillette y H&S +1.
  - eci17: 0 de 192. Casi todas las fichas tienen una sola foto (la delantera).
- **Lo que más deja fuera:** fichas con una sola foto, listas que dan la vuelta al bote, letra al límite (Gliss, Sanex,
  Intea), tintes de varios componentes, sets y productos sin código visible en la foto (Kukident, Iteritalia). Las
  toallitas de El Corte Inglés quedaron fuera porque el código solo sale en la imagen plana, no en la foto del envase.
- **Ojo a los códigos de la foto:** en muchas fichas el código impreso en la trasera no es el de la ficha (Le Petit
  Marseillais, Colgate, Denenes, Heno de Pravia, Gillette Arctic Ice…). La lista va al código de la foto, como dice la
  decisión.

**Hogar (decisión R, códigos de El Corte Inglés atados a una sola ficha de portal).**
- **Cómo se hace.** Se mira la foto del envase y, cuando el nombre podría corresponder a varias fichas, se comprueba si
  sus listas son idénticas. Si no lo son, fuera.
- **Henkel +23:**
  - Somat: anti-grasa y anti-olor (también en pack de 2), Deo Perls, limpia máquinas intensivo y abrillantador limón.
  - Wipp: Limpio & Liso, Higiene & Antiolores (líquido y cápsulas) y polvo.
  - Micolor: Adiós al Separar, Colores Vivos y Atrapa Color.
  - Neutrex: Oxy Color y Oxy Blanco.
  - Vernel: Delicado y Diamond Orchid.
  - Bref: Gel Primavera.
- **Reckitt +23:**
  - Finish: Ultimate, Ultimate Fresh, Quantum, Power Gel Brillo & Protección y limpiamáquinas en pastillas.
  - Air Wick: 8.
  - Colon: Nenuco, Profesional, Polvo Activo, Vanish Advanced, Sensaciones, limpia lavadoras limón y Powercaps.
  - Calgon: 2.
- **P&G +17:**
  - Lenor (marca nueva): Orquídea Dorada, Azahar y Amapola, Aire Fresco Frescor Alpino y Flores Silvestres.
  - Ambi Pur (marca nueva): 9.
  - Ariel: Azahar y Amapola y Poderoso Flores Silvestres.
  - Fairy: Maxi Poder y Poder 3 en 1 limón.
  - Don Limpio: Madera.
- **Unilever +8:** Skip Ultimate Máxima Eficacia (líquido y cápsulas), polvo Limpieza Profunda y KH-7; Mimosín Azul
  Vital y Bergamota; Cif crema limón.
- **KH-7 +3, Frosch +2.**
- **Fuera por dos fórmulas** (el portal tiene dos o más fichas con listas distintas para ese nombre):
  - casi todo Ariel: Original, Oxi, Color, Sensaciones y cápsulas;
  - Fairy Platinum y Todo en Uno;
  - Cillit Bang entero;
  - Finish Abrillantador, Ultimate Plus y Quantum Essential;
  - las cápsulas Somat 4 en 1;
  - Lenor Unstoppables y las Mimosín Caricias y Origins Rosas;
  - Ambi Pur baño Aroma a Limpio, Atardecer y Sevilla.
- **Fuera porque la foto no deja ver la variante o no casa con ninguna ficha:** Dixan Total 4+1, Wipp azul sin
  apellido, Vanish Powerfoam y Ambi Pur Air Mist.
- **Persán:** ninguno de los 706 códigos de Hogar de El Corte Inglés está en su buscador por código.
- **Portales por EAN (a partir de los códigos de El Corte Inglés):**
  - **Nuncas 14**, con el TSV en español de nuncas.com. Cuando hay varias revisiones se toma la última. Algunos términos
    vienen en italiano en la propia ficha española ("Gomma xantanica" → Xanthan Gum, "Cera carnauba" → Copernicia
    Cerifera Cera…). Fuera: el kit Tende (dos productos), las ceras Livax ("no sujeto al 648/2004") y el fregasuelos de
    robot azahar (solo está en el TSV italiano).
  - **Sanicentro 11 (12 códigos) y Cloro Max 4**, con quicesa.com. Fuera: el desinfectante de frutas y verduras, porque
    la ficha solo da el principio activo.
  - **Mayordomo 1**: los ambientadores no tienen ficha.
  - **Mistol 4, Tenn 11 y La Droguería 1919 6**, con quimicasoro.com (buscador por EAN). Fuera: Mistol Balsam, porque la
    ficha de ese EAN es "Derma Plus", sin vitamina E.
  - **Disiclin 16**, con la referencia del fabricante, que son las cifras del propio EAN.
  - Los nombres químicos con comas dentro se han pasado a su INCI (Lauramine Oxide, Limonene…). Si no hay uno seguro, se
    dejan en castellano sin las comas.
- **Portales por nombre:**
  - **Flor 2** (Reckitt, rbeuroinfo.com): perfumador de ropa Azul y Lavanda. **Hallazgo:** los suavizantes Flor con
    código `8447713…` son de Reckitt, pero los alérgenos de su etiqueta no cuadran con la ficha del portal (Azul y
    Orquídea Blanca llevan OTNE y Amyl Salicylate, Nenuco lleva Camphor y Pinene, y Mediterráneo no lleva Lilial). El
    portal va por detrás de la fórmula del envase nuevo, así que **todos los `8447713…` quedan fuera**. El perfumador
    Azul se comprobó alérgeno a alérgeno con su etiqueta. Las toallitas Elixir para secadora quedan fuera porque hay
    dos fichas posibles.
  - **HG 8**, con las hojas IDS 648/2004 de hg.eu. La ficha de producto liga el EAN con el número de artículo
    (gtin13 ↔ mpn), y la IDS lleva ese mismo número, así que el enlace es por código y no por nombre. Se toma la versión
    más alta de cada una. Los nombres neerlandeses de la IDS del limpiador de hornos se han pasado a INCI
    ("natriumpalmitaat" → Sodium Palmitate, "natrium-(9Z,12Z)-octadeca-9,12-dienoaat" → Sodium Linoleate). Las cápsulas
    para cafeteras Nespresso no tienen IDS.
- **Clasificador de la app:** "desatascador" pasa a la lista de palabras de Hogar (`STRONG_HOME`), porque el
  desatascador de HG salía como cuidado personal.
- **Nota para Mariana:** el Lenor Orquídea Dorada lleva HICC (Hydroxyisohexyl 3-Cyclohexene Carboxaldehyde, "Lyral"),
  prohibido en cosmética desde 2021 pero permitido en detergentes. Ninguna regla del detector lo reconoce. Es un alérgeno
  potente, no un disruptor conocido, así que no se ha tocado: queda anotado por si se quiere añadir.

### 2026-10-04 · Decisión R: códigos de supermercado para Hogar (portales reabiertos)
**De dónde salen los EAN.** Solo de tiendas que los publican sin saltarse nada: **Consum** (API pública
`tienda.consum.es/api/rest/V1.0/catalog/product?q=`, con EAN, nombre y fotos del envase) y **Mercadona** (API de la tienda,
`products/<id>/` → `ean`). No sirven: Carrefour (403 de Akamai en búsqueda y fichas), Eroski (reCAPTCHA), Caprabo (403);
Dia, Bonpreu y Alcampo no publican el EAN en la ficha (Bonpreu sí da la declaración de la etiqueta, pero sin código).
**Cómo se ata** (criterio de Mariana: "el punto es que sea información verdadera"): se mira la **foto del envase** de cada
código y solo entra si el nombre del envase (gama, variante, perfume, formato) casa con **una sola** ficha del portal; si caben
dos o el envase no dice cuál es, fuera. Nombre de la tienda nunca basta solo (Consum abrevia y a veces se equivoca).
- **Corrección de ayer — Wipp Express Power Caps Universal `8410436434690` fuera.** La foto de Consum enseña que ese código es
  hoy el **Power Caps "Fragancia Floral"** (rosa); la foto de OFF en la que me basé era un envase anterior con el mismo
  código. Henkel no tiene ficha "Floral" en España: el código sale del catálogo. La entrada Power Caps Universal sigue con
  los dos envases azules que sí lo son (`8410436434577` 33 dosis, `8410436502818` 18 dosis).
- **Henkel (versión 2026-10-04b): +48 códigos (y −1, el Wipp Floral); marcas nuevas Bref, Somat, Estrella, Micolor y
  Conejo.**
  - Entran: Dixan Trio-Caps Universal (24 y 34), Polvo Universal, Frescor, Adiós al Separar líquido; Wipp Higiene &
    Antiolores, Limpio & Liso, Polvo, Power Caps Antiolores y Universal; Vernel concentrados Delicado, Cielo Azul (55 y 75,
    a la ficha vigente de 2026), Fresh Control Explosión de Frescor (55 y 75), Aromaterapia Lirio (55 y 75), Magia de
    Magnolia y Maldivas, y los perfumadores Selection Blue Jasmine y Cherry Blossom; Neutrex Oxy Color y Oxy Blanco Puro
    (gel), lejías Neutrex y Frescor Verde; Bref Power Activ Pine (1, 2 y 3 unidades; uno de Mercadona), Lemon (2 y 3),
    Hawaii, Lavender, Blue Auto Activ Flower, Gel Brillante Océano Ártico y Momentos de Relax Armonía; Somat Excellence Gel
    5en1 Antigrasa y Anti-Olor, Power Gel All in 1 Lima y Limón y Limpiamáquinas 5en1; Estrella 2 en 1 (azul, limón,
    pino); Micolor Colores Oscuros, Adiós al Separar y Colores Vivos; lejía Conejo y Conejo Frescor Floral.
  - Fuera: Dixan líquido "4 en 1" (55, 72, 30 lavados; ninguna ficha se llama así), Dixan cápsulas Adiós al Separar (sin
    ficha), Wipp líquido "Azul" (el envase no dice Universal), Wipp Floral, Bref Blue Activ+ (tres fichas Blue posibles),
    Somat Excellence Lima Limón (el PDF de su ficha viene vacío), Somat "Total Gel 5en1" de Mercadona (no dice Excellence),
    Neutrex Transpirex (ficha de 2010 en el formato antiguo), Estrella Multiusos Oxi Activo y Mistol (sin ficha).
  - **Falso positivo corregido — OTROS RIESGOS "Naftaleno" (IARC 2B)**: saltaba con colorantes azoicos sulfonados cuyo
    nombre químico lleva "naphthalene-2,7-disulphonate" / "naftaleno-2,7-disulfónico" (Bref ×3, Neutrex Oxy Color, Somat
    Limpiamáquinas). `excluyeSi` += "naftaleno-", "naphthalene-" (el naftaleno de verdad va sin localizador y sigue
    saltando). Regresión: 0 cambios en las 7.234 fichas anteriores; las 5 que cambian son de hoy. **Fallo de método
    arreglado**: la revisión de portales no miraba OTROS RIESGOS; ahora sí (`hg/riesgos_check.mjs`). Repasados los 7
    portales: solo sale Ethyl Acrylate ×2 (Reckitt), que está escrito tal cual.
- **Reckitt (versión 2026-10-04d): +26 códigos; marcas nuevas Vanish y Calgon.**
  - Entran: Air Wick Freshmatic Delicias de Verano (recambio) y Nenuco (duplo y aparato), Essential Mist Explosión Cítrica
    (aparato), recambios eléctricos Flor de Cerezo & Frambuesa, Campo de Lavanda y Peonía Blanca & Flor de Jazmín,
    Decosphere Algodón Suave, Active Fresh Aire Fresco & Algodón (difusor y recambio); Finish Power Essential Limón (26) y
    Power All in 1 (50) a sus entradas, Sal y Ambientador Lima & Limón; **Vanish** Oxi Action **Gold** gel rosa y gel blanco
    (el envase dice Gold y solo hay una lista Gold por variante) y el spray desengrasante (las tres fichas de spray con ese
    nombre tienen la misma lista); Cillit Bang Limpiacristales y Pasta Ultra Limpiadora; Colon Gel Vanish Advanced, Gel
    Activo (45 y 34), Gel Nenuco y Powercaps Vanish; **Calgon** Power Pastillas y Power Gel 4en1.
  - Fuera por dos listas para el mismo nombre: Air Wick Freshmatic Flor Ropa Limpia y White Bouquet, Active Fresh Flor de
    Jazmín, eléctrico Nenuco (recambio y aparato), Decosphere Mango & Lima, sprays neutralizadores Algodón Fresco y Jazmín
    Blanco; Finish Abrillantador (tres listas), Limpiamáquinas (dos; también el de Mercadona); Vanish Gold en polvo blanco y
    rosa (dos cada uno); Cillit Bang Cal y Suciedad y Quitagrasas "nueva fórmula". Fuera por envase ambiguo: Finish
    Ultimate 44, Quantum 40 y 60 y Ultimate Plus 30 (el envase lleva "Fresh" y hay fichas con y sin Fresh). Fuera por ficha
    vacía: Air Wick "nube perfumada" (Explosión Cítrica y Lavanda) y Finish Abrillantador Essential (Mercadona).
- **P&G (versión 2026-10-04e): +8 códigos; marcas nuevas Ariel y Don Limpio.** P&G guarda varias generaciones de ficha con
  el mismo nombre y listas distintas, así que entra poco. Entran: Ariel Líquido Total (el envase dice "fórmula mejorada";
  una sola ficha "Total" de líquido; el mismo EAN en Consum y Mercadona), Ariel Poderoso para colores y blancos, Ariel Todo
  en 1 Pods Frescor Floral (Mercadona); Fairy Ultra Poder Más Rápido, Maxi Poder y Ultra Original (Mercadona, envase "dura
  más") a sus entradas de septiembre, y Fairy Poder 3 en 1 spray Fresh (nueva); Don Limpio Baño líquido. Fuera por varias
  listas: Ariel Líquido Original, Pods Original y Pods Total, Polvo Original; Fairy pastillas Platinum Plus, Original All in
  One, Todo en Uno Fresh Naranja; Don Limpio Baño en pistola. Fuera por envase sin ficha o ambiguo: Ariel Platinum (líquido
  y cápsulas), Fairy Ultra+ Naranja y Poder 3 en 1 de Mercadona (otro EAN que el Fresh y sin variante en el envase), Don
  Limpio Suelos (el envase no dice el aroma).
- **Unilever (versión 2026-10-04f): +5 códigos; marcas nuevas Skip y Mimosín.** Solo fichas vigentes (sin fecha). Entran:
  Skip Líquido Ultimate Máxima Eficacia (la ficha "Ultimate KH7" tiene la misma lista), Skip Cápsulas Todo en 1 Limpieza
  Profunda; Mimosín Origins Bergamota Salvaje, Fresh Frescor Floral y **Fresh Azul Vital** (el 3 de octubre quedó fuera
  porque había dos fichas "Azul Vital": la otra es la fechada, ya caducada, y el envase de Consum dice "Fresh"). Fuera: Skip
  Líquido Limpieza Profunda (no hay ficha vigente de líquido con ese nombre), Skip Ciclos Cortos (la ficha es "Ropa
  Blanca" y el envase no lo dice), Mimosín Caricias y Origins Rosas Silvestres (dos o tres listas), Domestos Gel Original
  (su ficha "Higiene Total Original" caducó en julio de 2026).
- **Lo que no se ha podido**: Lenor, Ambi Pur, Febreze, Woolite, Harpic, Mistol, Puntomatic y SC Johnson siguen sin ningún
  código: Consum y Mercadona no los venden o no tienen ficha que case, y las tiendas que sí los venden (Carrefour, Eroski)
  bloquean el acceso automático.
- **Persán (versión 2026-10-04c)**: el portal busca por EAN, así que los de Consum se confirman solos. Flota Esencia 42
  lavados (`8410046661530`, misma ficha y lista que el de `…661486`) y **Flota en polvo para lavado a mano**
  (`8410046611528`, nueva). Fuera: Puntomatic Pastillas `8410046500457` (el portal da dos fichas con listas distintas).

### 2026-10-04 · Decisiones de Mariana sobre la cola de Hogar y pendientes (H–Y)
Respuesta de Mariana (2026-10-04): "Usa las listas de supermercado, obvio, para el código. El punto es que sea información
verdadera" (R); "sí a todo" en los alias (S–Y); "cambia a tus sugerencias" (W); sí a M, N, O, P, Q; "ok a todo" en H–L, y
**"la L incluye los británicos porque compramos por la web"**.
- **Detector (aplicado, va en el próximo build)**:
  - OTROS "Alcoholes etoxilados" pasa a **"Alcoholes etoxilados y PEG (pareth, trideceth, PEG-n, polisorbatos…)"** (solo
    Hogar, sin cambio en el índice). Alias nuevos: **"ethoxylated", "ethoxylate(s)"** (S, T, U, V, X, Y), **"alkoxylate(d)",
    "alcoxylate(d)"** (Fatty Alcohol Alkoxylate y Amine Alkoxylate, como etoxilados), "aziridine homopolymer 20-21-eo / 20-eo",
    **PEG-n** (PEG-1 a PEG-250 y los de peso molecular: PEG-400, PEG 400, PEG-90M…) y **polisorbatos** (20, 40, 60, 65, 80, 85).
  - 192: nombres químicos del SLES y del laureth ("Sodium 2-(2-dodecyloxyethoxy)ethyl sulphate", "2-[2-(dodecyloxy)ethoxy]
    ethanol", "…ethoxylated (< 2.5 EO) sulfates sodium salts").
  - 194/146: "5-chloro-2-methyl-isothiazol-3(2H)-one", "2-methylisothiazol-3(2H)-one" (y las formas "-4-isothiazolin-3-one").
  - 86: "alkyldimethyl ethyl benzyl ammonium chloride" (ADEBAC).
  - 191: "polypropylene terephthalate" a `excluyeSi` (polímero antisuciedad disuelto, no microplástico).
  - 193: nombre **"Fragancia (puede que solo se declaren los alérgenos)"** y texto nuevo: dice que muchas veces solo se
    declaran los alérgenos y que algunos fabricantes sí publican el perfume entero.
  - Fichas nuevas: **212 "Alquilfenoles etoxilados (nonoxinoles y octoxinoles)"** (M y N; Hogar, riesgo Medio; todos los
    nonoxinoles menos el 9, que sigue en la 35, y los octoxinoles), **213 "Amiloxato"** (O; riesgo Emergente, ficha propia y
    no alias del octinoxato), **214 "Ácido kójico (y dipalmitato)"** (Q; Emergente, con el dictamen del SCCS en el texto).
  - P: la de OTROS RIESGOS "Cocamida DEA" pasa a **"Dietanolamidas (cocamida y lauramida DEA)"** con los alias de lauramida.
  - Regresión sobre las 7.218 fichas: **48 cambios, todos buscados**: 38 de Hogar ganan "Alcoholes etoxilados y PEG" (Fairy ×3
    por "Alcohols C9-11… ethoxylated", PEG-4 Rapeseedamide de Frosch ×7, PEG-7 Glyceryl Cocoate ×6, Fatty Alcohol
    Alkoxylate de Finish ×4, polietilenimina etoxilada ×3…), amiloxato ×5 (Rituals ×3, Babaria, …), kójico ×2 (Martiderm),
    dietanolamidas ×1 (COSRX Calming Foam), 192 ×1 (Neutrex Futura) y 191 −1 (Wipp Power Caps).
- **H, I, J, K**: se quedan como estaban (opción conservadora; K mantiene las seis concentraciones de Crystal Retinal).
- **L (Medik8)**: hecho (versión 2026-10-04a, ver su apartado): 75 códigos británicos en entradas UE con lista idéntica y 17 entradas de envase británico.
- **R**: los EAN de Hogar pueden salir de las webs de supermercado (Carrefour, Alcampo, Dia, Consum…), atados por nombre
  exacto + formato a **una sola** ficha del portal; si caben dos, no entra. Se reabren los portales (ver sus apartados).

### Hogar · portal 7, Frosch (detvo.werner-mertz.de) y Ecover — cerrado 2026-10-03 (versión 2026-10-03t): 28 productos, 33 códigos
- **Frosch tiene el mejor circuito de la cola**: cada ficha de frosch.es lleva el **EAN de cada formato** (`data-widget-ean` del
  botón "Dónde comprar") y su "Ficha composición" enlaza a **detvo.werner-mertz.de**, que busca **por EAN**
  (`search_api.php?ean=` → PDF por idioma). La ficha española lleva además el EAN impreso: **los 33 códigos están confirmados
  en el propio PDF**. Extracción de las viñetas del PDF (`hg/fr/wpdf.py`); un nombre partido por el autor del PDF
  ("PHENOXYISOPROPA NOL") corregido a mano, y una ficha que repite la lista dos veces se ha tomado una sola vez.
- 36 EAN en frosch.es: **entran 33** (28 productos; mismo producto y misma lista = una entrada: Vitro Crema Mineral y Naranja
  500 ml y 375+125 ml, Pastillas Bicarbonato 50 y 30 dosis, Lavavajillas Romero y Limón 750 y 500 ml). Cuando un EAN
  devuelve dos fichas españolas (cambio de botella o de artículo), se ha comprobado que la lista es la misma; en todos los
  que entran, lo es. **Fuera**: Baby Limpiador Biberones y Tetinas (4 fichas con **dos listas distintas**), Baby Suavizante y
  Suavizante Almendra (sin ficha española).
- **Nombres**: los de frosch.es, con delante el tipo de producto cuando la app lo clasificaba como cosmética ("Limpiador de
  baños Frosch Gel WC…", "Limpiador de cocinas Frosch Vitro Crema…", "Limpiador de muebles Frosch Madera"). El "Bálsamo
  Limón" queda como **"Frosch Lavavajillas a mano Limón"**: la palabra "bálsamo" hace que la app lo lea como producto de pelo
  (`ES_PELO`) aunque diga "lavavajillas"; es el único Frosch con limón a mano, así que no se confunde.
- **Ecover: fuera.** ecover.com/es y /es-es redirigen a la web del Reino Unido (fórmulas y EAN de allí); no hay web española,
  ningún Ecover escaneado en España en Open*Facts, y desde 2017 es de SC Johnson, cuyo portal está bloqueado (portal 4).
- **Revisión FP/FN (28 listas, categoría Hogar)**:
  - **Falso positivo corregido — 180 Dietanolamina (DEA)**: saltaba con "Methyl Diethanolamine" (N-metildietanolamina, CAS
    105-59-9; otra sustancia, amina terciaria) en Frosch Hogar Multiusos Lavanda. `excluyeSi: ["methyl diethanolamine",
    "methyldiethanolamine", "n-methyldiethanolamine"]`; la DEA de verdad ("Diethanolamine", "DEA") sigue saltando, también
    en la misma lista. Regresión: **0 cambios en las 7.190 fichas anteriores**. Va en el próximo build.
  - Lo demás, correcto: 5 ×25, 192 ×17 (SLES), 38 ×13, 85 ×5, OTROS ×7. **193**: no salta en ninguna (todas las perfumadas
    escriben "Parfum"); en las sin perfume (Antical Vinagre, Lavavajillas Provitamina B5…) no salta ni la 5 ni la 193.
    Sin isotiazolinonas ni DDAC en Frosch. "Lavandula Angustifolia Flower Extract" no dispara la 211 a propósito (la 211 es
    solo el aceite esencial).
- **Decisión Y para Mariana — alias que faltan (no añadidos)**: "Alcohols, C12-16, ethoxylated" (×3; cae con el alias
  "ethoxylated" de la T), "Fatty Alcohol Alkoxylate" (la duda de la T), y PEG-n: "PEG-4 Rapeseedamide" (×11) y "PEG-40
  Hydrogenated Castor Oil".

### Hogar · portal 6, Persán (productos.persan.es) — cerrado 2026-10-03 (versión 2026-10-03s): 3 productos, 3 códigos
- **El portal 648/2004 de Persán es `productos.persan.es`** (persan.es → "Información de productos", en un iframe). Se busca
  **por EAN o UFI exactos** (formulario con un `hash`; `hg/ps/pq.sh`) y devuelve la ficha o fichas de ese código, así que
  **el propio fabricante confirma qué lista corresponde a cada EAN**: es el mejor emparejamiento de toda la cola. No admite
  búsquedas parciales ("8410046", "FLOTA": nada). Las fichas también se pueden recorrer por número (`product.php?idp=`;
  1.686 fichas de todo lo que fabrica Persán, marcas propias y blancas), pero **el EAN que enseña la ficha recorrida no
  vale** (repite el de la última búsqueda): los códigos solo salen de la búsqueda.
- flota.es y puntomatic.es no tienen ni listas ni códigos. Candidatos de Open Food Facts / Open Products Facts (prefijo
  Persán `8410046`), comprobados en el portal:
  - **Entran**: Flota Vajillas Active Plus (`8410046112070` → una ficha), Flota Detergente Líquido Active Plus Esencia para
    soñar (`8410046661486` → una ficha, con UFI; escaneado en Marruecos en OPF, pero es el envase español que lista
    flota.es), Flota Detergente Líquido Bouquet (`8410046661707` → una ficha, con UFI).
  - **Fuera**: `8410046112087` (Lavavajillas Flota): el portal devuelve **dos fichas con listas distintas** para el mismo
    código ("Active Plus" con MIT y BIT; "A mano", con UFI, con Dimethylol Glycol), igual que el gel de Persán de antes.
  - **Puntomatic**: 59 fichas en el portal, **ningún código** en Open*Facts ni en su web. **Tandem**: ninguna ficha con ese
    nombre en el portal (ni código).
- **Revisión FP/FN sobre las 265 fichas de Flota y Puntomatic** (255 utilizables: 10 vienen del portal con los ingredientes
  pegados sin separador, "…ethanolaminefattyalcohol ethoxylates1,2,3 Propanotriol…", y no se pueden usar):
  - **Falso positivo corregido — 80 Estireno residual**: saltaba con "Styrene/Acrylate copolymer" (en singular), que se
    escapaba del `excluyeSi` puesto para los copolímeros (criterio del 21-09). Añadidos "styrene/acrylate" y
    "acrylate/styrene". Comprobado que "Styrene" a secas sigue saltando. Regresión: **0 cambios en las 7.187 fichas
    anteriores**. Va en el próximo build.
  - Todo lo demás que salta es verdadero y está escrito en las fichas: Lilial ×50 (fichas antiguas), MIT ×112, MCI ×89, BIT
    ×35, bronopol ×9, ácido bórico ×16, nonoxinol-9 ×1, benzofenona-3 ×1 (estabilizante UV en un detergente). **193**: salta
    solo en Flota Limpiamáquina, que no escribe "Parfum" pero lleva Limonene y Linalool; en el resto con perfume salta la 5.
    **198 DDAC**: ninguna ficha.
- **Decisión X para Mariana — alias que faltan (no añadidos)**:
  - OTROS "Alcoholes etoxilados": "Fattyalcohol ethoxylates" (×20, así, pegado), "Alcohols C12-18 ethoxylated", "Alpha-epoxides
    C10-alkyl reaction products with oxo alcohol C11 ethoxylated", "PEI Ethoxylate" (×18) y PEG-10: todos caen con el alias
    "ethoxylated" de la decisión T.
  - 192: "Alcohols C12-14 (even numbered) ethoxylated < 2.5 EO sulfates sodium salts" (×5; es SLES).
  - 191 Microplásticos: 22 fichas con "Polypropylene Terephthalate" (la misma duda que en Henkel, decisión W).

### Hogar · portal 5, Henkel (mysds.henkel.com) — cerrado 2026-10-03 (versión 2026-10-03r): 5 productos, 5 códigos
- **Las webs de marca no tienen la lista**: el enlace "Ingredientes" de wippexpress.es, somat.es, dixan.es… lleva a
  **mysds.henkel.com** (SAP UI5 + OData). Apartado "Ingredients Reports (Laundry & Home Care)", app `YPSSW_INGUW`; búsqueda
  `DocHeaderAllSet?$filter=substringof('*Marca*',ProductName) and Rvlid eq 'ES' and Laiso eq 'ES' and Appid eq 'YPSSW_INGUW'`
  y el PDF en `DocContentAllSet(…Subid,Sbgvid='INGR_CU_ES',Laiso='ES',Intversion)/DocContentAllData/$value`. Sin login.
- **España**: 128 fichas (Bref 38, Vernel 26, Somat 21, Neutrex 12, Wipp Express 10, Dixan 8, Micolor 6, Estrella 4, Conejo
  2, Perlan 1). **Mistol y Colon no tienen ninguna**. Colon no es de Henkel: en España es de **Reckitt** y está en
  rbeuroinfo.com (20 fichas); se ha curado desde ahí con el método de Reckitt.
- **Las fichas de Henkel son las más completas de la cola**: tabla con ingrediente, CAS y función, y **el perfume desglosado
  componente a componente** (Wipp Power Caps lleva 45 ingredientes de perfume); lo que no se desglosa sale como "Perfume
  Remainder". Extracción por celdas del PDF (`hg/hk/hpdf.py`; las librerías de PDF del entorno están rotas): los cortes de
  línea dentro de una celda van pegados ("PENTAMETHYLEN|E" → "PENTAMETHYLENE"), y los nombres con corchetes
  ("2-[2-(DODECYLOXY)ETHOXY]ETHANOL") salen enteros. 7 fichas antiguas son de otro formato (una sola columna) y no se han
  usado. Nombres en mayúsculas pasados a tipo título; comas internas fuera; "~" (marca de Henkel) fuera.
- **Códigos**: ni el portal ni las webs de marca los dan. Open Food Facts y Open Products Facts, con foto del envase:
  - **Entran**: Wipp Express Power Caps Universal (`8410436434690`, OFF; el envase no lleva variante y las otras tres sí
    —Lavanda, Antimanchas, Antiolores—), Dixan Gel Total+ (`8410436313100`, OFF), Vernel Cielo Azul Concentrado
    (`8410436441384`, OPF, envase español escaneado en Alemania; ficha V1.16 de julio de 2026 — la otra ficha con el mismo
    nombre es una V1.0 de **2016** que aún lleva Lilial: versión caducada, como las fechadas de Unilever), Neutrex Futura
    (`8410436420952`, OPF), y **Colon Powercaps** "Advanced, limpieza higiénica" (`8410104893408`, OPF; ficha Reckitt
    "Colon Powercaps Limpieza Higiénica", la única que casa).
  - **Fuera**: Dixan Total 3+1 (`8410436417914`; nombre de envase antiguo, ninguna ficha se llama así), Somat Mano
    (`8410436318488`; la única ficha es "Somat Mano Eco" y el envase no dice Eco), Mistol (`8410436242677`,
    `8410436166720`; sin ficha), Colon `8410104891459` (sin nombre ni foto). Bref, Somat, Estrella y Micolor: sin código
    español en Open*Facts.
- **Revisión FP/FN sobre las 120 fichas con tabla** (categoría Hogar):
  - **Falsos positivos corregidos** (con `excluyeSi`; los alias no se tocan):
    - **117 Dioxinas** saltaba ×2 con "2,4-dimethyl-4,4a,5,9b-tetrahydroindeno(1,2-d)-1,3-dioxin" (ingrediente de perfume,
      Bref) por parecido con "dioxins": `excluyeSi: ["1,3-dioxin", "1 3-dioxin"]`.
    - **145 Bronopol** saltaba ×4 con "Propano-1,3-diol" (1,3-propanodiol, disolvente; cápsulas Somat) por el trozo "3-diol" del alias
      con coma: `excluyeSi: ["propano-1,3-diol", "propano-1 3-diol"]` (solo la forma española; el nombre químico del
      bronopol lleva "propane" y sigue saltando, comprobado con y sin coma).
    - Regresión de las dos: **0 cambios en las 7.187 fichas**. Van en el próximo build.
  - **193 bien en lo perfumado**: salta en 48 fichas cuyo perfume va desglosado sin "Parfum"; la 5 salta en 48 por "Perfume
    Remainder" o "Parfum". En las que no llevan perfume (Somat geles, Neutrex Futura, lejía Conejo, Vernel Delicado…) no
    salta ninguna de las dos. **Ojo, decisión W para Mariana**: en las fichas de Henkel sin "Perfume Remainder" el perfume
    está **entero declarado**, así que el texto de la 193 ("no divulgada, solo alérgenos") no es exacto para ellas: ¿se deja
    (avisa de que lleva perfume) o se le cambia el texto para cuando la fragancia viene completa? No tocado.
  - **194/146** (×2, "Methylchloroisothiazolinone And Methylisothiazolinone"), **195 BIT** ×16 y **204 OIT** ×3: reconocidas.
    **198 DDAC**: ninguna ficha de Henkel lo lleva. Etoxilados: 192 ×17 y OTROS ×64 ("Alcohol Ethoxylate C12-18 7EO" casa con el
    alias "alcohol ethoxylate").
  - **Duda para Mariana (no tocado)**: la 191 Microplásticos salta ×3 con "Polypropylene Terephthalate" (polímero antisuciedad
    de Wipp Power Caps, en el catálogo). Es un poliéster, pero en el detergente va disuelto/disperso; no está claro que sea un
    microplástico en el sentido del Reglamento (UE) 2023/2055.
- **Decisión V para Mariana — alias que faltan (no añadidos)**:
  - 192 Tensioactivos etoxilados: **"Sodium 2-(2-dodecyloxyethoxy)ethyl sulphate"** (×5; es el SLES con su nombre químico;
    está en **Neutrex Futura**, del catálogo, que hoy no avisa) y **"2-[2-(Dodecyloxy)ethoxy]ethanol"** (×8; es el
    Laureth-2; está en **Dixan Gel Total+**, del catálogo).
  - OTROS "Alcoholes etoxilados": "Aziridine Homopolymer 20-21-EO / 20-EO" (×8; polietilenimina etoxilada, ya en S/T/U),
    "Amine Alkoxylate" (×8), "Isotridecanol <=2,5 EO", "Alpha-epoxide C10-alkyl reaction product with oxo alcohol C11
    ethoxylated 22 EO", y PEG-10 (×10), PEG-8, PEG-80 (familia PEG-n).
  - Sin regla y sin propuesta: Tetramethyl Acetyloctahydronaphthalenes (×54), Tetrahydrolinalool (×36), Amyl Salicylate (×26),
    Methylbenzyl Acetate, Benzyl Acetone, enzimas, fosfonatos, metaborato sódico, hipoclorito.

### Hogar · portal 4, SC Johnson — cerrado 2026-10-03 sin productos
- **whatsinsidescjohnson.com**, scjohnson.com, glade.com y raid.es responden con "Vercel Security Checkpoint" (429). Con un
  navegador de verdad (Chromium, TLS verificado) el control termina en "No se pudo verificar tu navegador · Código 21": es
  un bloqueo antibots del propio sitio y **no se ha intentado saltar**. glade.es, mrmusculo.es y pato.es no existen o no
  responden; pronto.es es una revista, no la marca. Method: methodhome.com es la tienda de EE. UU. (fórmulas de allí) y
  methodproducts.co.uk la del Reino Unido; ninguna es lista española.
- Open*Facts: ningún Glade, Mr Músculo, Pato ni Raid escaneado en España; un Pronto (`5000204011081`, "Spray revitaliza").
- **Sin lista oficial no entra**: 0 productos. Si Mariana puede pedir a SC Johnson acceso o las fichas en PDF, se retoma.

### Hogar · portal 3, P&G (info-pg.com) — cerrado 2026-10-03 (versión 2026-10-03q): Fairy +2 códigos; el resto, 0
- **Las listas están todas**: misma consulta a Contentful que con Fairy (`cf.py`; `hg/pg/raw.json`). España: Ariel 72 fichas
  (+3 Ariel Poderoso), Lenor 53, Don Limpio 20, Ambi Pur 93, Febreze 8, Fairy 63 → 261 fórmulas distintas con lista.
  Las seis de Fairy ya curadas siguen idénticas en el portal (comprobado ficha a ficha). Las líneas *Professional* (Ariel,
  Lenor, Fairy, Mr. Proper) no se venden al público: fuera.
- **Los códigos no.** El portal no da EAN (como en septiembre), y **las webs de marca no responden desde aquí**: ariel.es,
  lenor.es, donlimpio.es, ambipur.es, febreze.es, fairy.es cortan la conexión o dan error de túnel (no es un 403 de política;
  no se ha reintentado más). Open Products Facts, Open Food Facts y Open Beauty Facts, marca por marca:
  - **Fairy: entran 2** en "Ultra Original (lavavajillas a mano)" (ficha `21084379002`, la de septiembre): `4015400917304`
    (OFF, España, "Fairy Ultra Original" 480 ml) y `4015400591337` (OFF, España; la foto dice "ULTRA Original" e "imán
    antigrasa": envase español). Fuera: `4015400957973` (OFF lo marca España pero el envase es polaco, "NOWA formuła"),
    `4015400917328` (OPF, envase solo portugués, "Dura mais"), `5413149221444` (Espuma Activa: no hay ficha con ese nombre).
  - **Lenor: 0.** El único envase con español es `8700216704861` (OPF, Portugal; Unstoppables Fresh XL, texto IT/ES), y el
    portal tiene **tres** fichas posibles con listas distintas ("Un stoppables fresh", "Fresh", "Unstoppables Fresh"): fuera
    por dos fórmulas.
  - **Ambi Pur: 0.** `5410076362479` (OPF, Portugal; Air "brisa marina", ES/IT) no casa con ninguna ficha: la única con Brisa
    Marina es "Air Mist **Lenor** Oceano / Brisa Marina" y el envase no lleva Lenor.
  - **Ariel: 0.** Los dos que OPF marca como España (`7500435138826`, `7500435120852`) son envases mexicanos (prefijo 750);
    `8006530120128` (OFF, "Pods") no dice qué Pods son. Ningún otro Ariel de Open*Facts es español.
  - **Don Limpio y Febreze: 0** (nada escaneado en España).
  - Con la decisión R (códigos de supermercado) este portal sería el que más ganaría: las 261 listas están listas para atar.
- **Revisión FP/FN sobre las 261 fichas** (`hg/portal_check.mjs`, `hg/tok_check.mjs`, categoría Hogar):
  - **Falso positivo corregido — 147 4-terc-Octilfenol**: saltaba ×11 con "4-(1-methyl-1-phenylethyl)-N-[4-(1-methyl-1-
    phenylethyl)phenyl]aniline" (antioxidante, CAS 10081-67-1, en suavizantes y perlas Lenor). **Causa**: el alias
    "4-(1,1,3,3-tetramethylbutyl)phenol" lleva comas y la app trocea los alias por comas, así que deja un alias suelto "4-(1"
    que casa con cualquier nombre químico que empiece así. Arreglo con el método de siempre: `excluyeSi:
    ["4-(1-methyl-1-phenylethyl)"]` en la 147. Comprobado que el octilfenol de verdad sigue saltando (con su nombre y con el
    químico con comas). Regresión: **0 cambios en las 7.182 fichas**. Va en el próximo build.
  - **Probado y descartado**: reescribir esos alias sin comas. Con la 145 (bronopol, "2-bromo-2-nitropropane-1,3-diol") quitaba
    el aviso de **10 fichas que sí llevan bronopol** (9 de Babaria y el Purifying Shampoo de Davines lo escriben con coma, y
    lo pillaba el trozo "3-diol"): no se tocó. **Nota para Mariana**: hay más alias con comas que se trocean (BPS, BPA,
    triclocarbán, galaxólido, resorcinol, benzofenonas 1 y 2, PPD, BIT, cashmeran, 2,4-D); los trozos de una cifra no hacen
    nada (la app ignora los alias de menos de 2 letras) y los largos son específicos ("3-benzenediol", "2-benzisothiazolin-
    3-one"…); en las 7.182 fichas y en los tres portales revisados, el único trozo que ha dado falsos positivos es "4-(1".
  - **193 bien**: no salta en ninguna (todas las listas con perfume escriben "Parfum"); en el Fairy Maxi Poder natural 0 %
    no salta ni la 5 ni la 193. **198 DDAC** ×5 con "Didecyldimonium Chloride" (Don Limpio): reconocida. MIT ×7, BIT ×62
    (casi todo Fairy y Don Limpio), MCI 0. Etoxilados: 192 ×89 (SLES, MEA-Laureth Sulfate), OTROS ×171.
- **Decisión U para Mariana — alias que faltan (no añadidos)**, nombres de P&G que ninguna regla reconoce:
  - OTROS "Alcoholes etoxilados": **"Alcohols C9-11-branched and linear ethoxylated (EO=8-9)"** (×8; **ya está en 3 fichas de
    Fairy del catálogo** y hoy no avisa: falso negativo), "Isotridecanol Ethoxylated" (×18), "Alcohols C13-15-branched and
    linear butoxylated ethoxylated" (×6), "Alcohols C12-14 (even numbered) ethoxylated propoxylated (>2.5 moles EO/PO)",
    **"PEI Ethoxylate"** (×48, polietilenimina etoxilada = la "aziridine homopolymer ethoxylated" de Unilever),
    **"Sulfated ethoxylated hexamethylenediamine quaternized"** (×58, Ariel) y "Ethoxylated m-toluidine" (×42, colorante
    polimérico de Ariel/Lenor). Todos caen con el alias de una palabra **"ethoxylated"** propuesto en la decisión T.
  - Familia PEG-n (sumar a S y T): PEG-20 Stearate (×20), PEG-30 Stearate (×16), PEG-60 Hydrogenated Castor Oil (×16),
    PEG-33 (×9), "PEG-n Methyl Ether" (×9) y "PEG-n Methyl Ether Dimethicone" (×3), PEG-2 Stearate, "PEG-180 / PEG-190 / PEG-200".
  - Sin regla y sin propuesta: Amyl Salicylate (×15; alérgeno de fragancia nuevo de la UE, no está en la lista de alérgenos
    de la app), Dimethylbenzyl Carbinyl Acetate, Isocyclocitral, Tetramethyl Acetyloctahydronaphthalenes (×77), Benzyl
    Alcohol, Polyquaternium-10/33, fosfonatos, hipoclorito.

### Hogar · portal 2, Reckitt (rbeuroinfo.com) — cerrado 2026-10-03 (versión 2026-10-03p): 14 productos, 15 códigos
- **El portal es una web de Salesforce** (Experience Cloud, Aura). Los datos salen de tres llamadas Apex sin login
  (`hg/rb/aura.js`; POST a `/s/sfsites/aura?…aura.ApexAction.execute=1` con el `aura.context` de la página):
  `EI_BrandService.getBrands`, `EI_ProductService.getProductsByBrand` y `EI_ProductService.getProductTranslations`
  (`{country, language, brand, sku}`). **Ojo: el idioma es `es`**, no `es_ES` (con `es_ES` la marca sale vacía). La ficha trae
  la lista completa y ordenada **con número CAS** por ingrediente y, en las más nuevas, el UFI en el título. **No trae EAN.**
  Chromium no se fía del certificado del proxy: el navegador va con todas las peticiones pasadas por `fetch` de Node, que sí
  verifica TLS con el certificado del entorno (`hg/pwnode.js`); nunca se desactivó la verificación.
- **España en el portal**: Finish 78 fichas, Vanish 38, Air Wick 119 (+17 de Botanica by Air Wick), Cillit Bang 20, Woolite 6,
  Calgon 3. **Harpic no está en la lista de marcas de España del portal** (sin ficha española, no entra). 16 fichas vienen vacías.
- **Códigos**: el portal no los da y las webs de marca (finish.es, vanish.es, airwick.es, cillitbang.es; Gatsby + Contentstack,
  `page-data.json`) tienen el campo `barcodeNumber` casi siempre sin rellenar ("to-be-field"). Salen de dos sitios, anotados
  en cada caso: **(a) el nombre de archivo de la foto oficial del envase** (activo de Salsify con el GTIN dentro:
  `p-559_finish_ultimate-44_8410104914110_1.webp`, `8410104893378_1.png`); **(b) `barcodeNumber`** cuando está relleno con un
  EAN-13 válido (Cillit Bang). Los números de 8 cifras de Air Wick en ese campo (13050117…) **no son EAN** (referencias internas;
  la mitad no valida): fuera. calgon.es y woolite.es no responden (conexión cortada; no es un bloqueo del proxy). Open Products
  Facts aporta 2 de España (Finish Power All in 1 `8410104890339`, Cillit Bang Cal y Suciedad `8410104055127`); los Vanish
  `7501058…` de OPF son envases mexicanos: fuera.
- **Emparejamiento código → ficha: regla de las dos fórmulas** (como Fairy). El portal guarda varias generaciones del mismo
  producto con el mismo nombre y listas distintas (la película de PVA de las pastillas viejas, ~40 ingredientes, frente a las
  nuevas con UFI, ~22). Si el nombre del envase casa con una sola ficha (o con varias de lista idéntica), entra; si caben dos
  listas distintas, no.
  - **Entran — Finish** (pastillas): Ultimate (ficha `000012193`, UFI PFQ7-…, foto de finish.es), Quantum (`000011873`),
    Power All in 1 (`000001293`; `8410104893057` de finish.es y `8410104890339` de OPF), Power All in 1 Limón (`000001295`),
    Power Essential Limón (`000006449`).
  - **Entran — Air Wick**: recambios del eléctrico Flor (`000002783` = `000009634`, misma lista), Lirio de Luna y Satén de Seda
    (`000002781` = `000009635`), Flor de Cerezo (`000001965`; EAN portugués `5601217132086`, el que da airwick.es); Freshmatic
    Oasis Turquesa (`000006461`) y Delicias de Verano (`000001867`; la otra ficha con ese nombre está vacía), los dos con el
    EAN del kit aparato + recambio (el aparato no tiene ingredientes; la lista es la del recambio).
  - **Entran — Cillit Bang**: Active Fresh Frescor Marino, colgador WC (`000009667` = `000000056`), WC Power Gel con lejía
    (`26812-3571`), Higiene Multiusos (`000009704`; EAN francés `3059940003609`, el que da cillitbang.es) y Suciedad y Manchas
    de Humedad (`28620-4686`). Dos nombres llevan "Limpiador de baños" delante para que la app los clasifique en Hogar ("Colgador
    WC" y "Manchas" solos caían en Cuidado personal).
  - **Fuera por dos fórmulas**: Finish Ultimate Plus (dos fichas con UFI y listas distintas), Ultimate Plus Limón (la única ficha
    con ese nombre es de la generación vieja y la nueva no está publicada), Ultimate Limón (`000012195` y `000010019`), Quantum
    Limón (tres fichas); Air Wick recambios Nenuco, Lavanda & Camomila y Orquídea y Vainilla (dos listas cada uno); Cillit Bang
    Quitagrasas, Baño Ultra Brillo y Cal y Suciedad (dos listas cada uno).
  - **Fuera, Vanish entero (9 códigos de vanish.es)**: los nombres de la web (Oxi Action, Oxi Advance) no casan con los del
    portal (Gold, Potenciador de lavado…) y, donde se puede comprobar, **la etiqueta de la web no es la de ninguna ficha**: el
    Oxi Action Gel declara Hexyl Cinnamal y ningún gel del portal lo lleva; el Oxi Action blanco en polvo no declara perfume y
    todos los polvos blancos del portal llevan Parfum. Así que la ficha publicada no es la del envase actual: no entra.
  - Calgon, Woolite y Botanica by Air Wick: sin ningún código (ni web ni OPF).
- **Revisión FP/FN sobre las 265 fichas con lista** (`hg/portal_check.mjs` y `hg/tok_check.mjs`, categoría Hogar):
  - **Falso positivo corregido — 124 Tolueno**: saltaba con "Sodium toluene sulphonate" (×4, hidrótropo de los colgadores WC; el
    `excluyeSi` ya tapaba "sodium toluenesulfonate" junto). Añadidos "toluene sulphonate" y "toluene sulfonate" al `excluyeSi`.
    Regresión: **0 cambios en las 7.168 fichas anteriores**. Va en el próximo build (no está en el 100).
  - **193 bien**: salta solo en 3 fichas perfumadas que no escriben "Parfum" y sí sus componentes (Vanish Pastillas Multi
    Acción; dos varitas Botanica). En lo "0 %" de Finish no salta ni la 193 ni la 5 (el Power Gel 0 % sí declara Parfum: la 5
    es correcta). **194/146/195**: MCI ×17, MIT ×20, BIT ×8 reconocidas con sus nombres INCI; 86 benzalconio ×1. **198 DDAC**:
    ninguna ficha de estas marcas lo lleva (Lysol no entra en la cola). Etoxilados: 192 ×34 (PPG-5-Laureth-5, Laureth-3/7,
    SLES) y OTROS ×59 (pareth/ceteareth).
- **Decisión T para Mariana — alias que faltan (no añadidos)**, nombres de este portal que ninguna regla reconoce:
  - 194 MCI y 146 MIT: "mixture of 5-chloro-2-methyl-isothiazol-3(2H)-one and 2-methylisothiazol-3(2H)-one with magnesium
    chloride and magnesium nitrate" (×2, nombre químico de la mezcla CAS 55965-84-9). Propuesta: alias
    "5-chloro-2-methyl-isothiazol-3(2h)-one" (194) y "2-methylisothiazol-3(2h)-one" (146).
  - OTROS "Alcoholes etoxilados": "alcohols C12-15-branched and linear ethoxylated propoxylated" (×15, Finish), "isotridecanol
    ethoxylated" (×9), "alcohols C13-15 branched and linear ethoxylated" (×7), "alcohols C10-16 ethoxylated" (×5), "alcohols
    C12-15 branched and linear ethoxylated" (×3), "alcohols C12-16 ethoxylated 7-16 EO", "alcohols C12-14 ethoxylated",
    "alcohols C12-13-branched and linear ethoxylated (>= 2.5 EO)", "alcohol C10-C18 ethoxylated 5EO", "alcohol ethoxylated
    C4-C8 5EO". El alias actual "alcohols ethoxylated" no casa porque la cadena de carbonos va en medio. Propuesta: alias de una
    palabra **"ethoxylated"** (solo Hogar), que cubre todos estos, los de la decisión S ("aziridine homopolymer ethoxylated")
    y "alcohols C12-14 ethoxylated sulfated sodium salts" (éter sulfato, mismo motivo: 1,4-dioxano). Aparte, **"Fatty Alcohol
    Alkoxylate"** (en casi todo Finish): alcoxilado puede ser etoxilado, propoxilado o los dos; propuesta: sí, como etoxilado,
    porque la ficha no dice cuál y el riesgo de dioxano solo viene del óxido de etileno — o dejarlo fuera; decide Mariana.
  - Familia PEG-n (ampliando la S): PEG-40 Hydrogenated Castor Oil (×18, ambientadores), PEG-10 Stearate (×11), PEG-400 (×6),
    PEG-40, PEG-55, PEG-90M, PEG-10, PEG-3 Sorbitan Tristearate y Polysorbate 65.
  - 184 Salicilato de bencilo: "Benzyl Salicyilate" (×2) es una errata del portal; no es alias (si alguna de esas fichas
    entra, se corrige la errata en el texto).
  - Sin regla y sin propuesta: Tetramethyl Acetyloctahydronaphthalenes (Iso E Super, ×25), Benzyl Alcohol (×16), enzimas,
    fosfonatos, hipoclorito, Polyquaternium-2/7, Styrene/Acrylates Copolymer.

### Hogar · portal 1, Unilever (wiop.unilever.es) — cerrado 2026-10-03 (versión 2026-10-03o): 1 producto, 1 código
- **El portal español del Reglamento 648/2004 es `wiop.unilever.es`** ("What's in our products"; whatsinourproducts.com no
  responde desde aquí). 101 fichas de Skip (28), Mimosín (47+), Cif (14) y Domestos (8); lista completa y ordenada con la
  función de cada ingrediente (acordeón por ingrediente). **El portal no da EAN**: los números de la URL
  (`-25337-64780176-300007258752`) son identificadores de fórmula, no códigos de barras (comprobado: casi ninguno valida como
  EAN-8 y no están en Open*Facts). Las fichas con fechas en el título ("04/2023 - 04/2026") son **versiones de fórmula
  caducadas** (todas terminan antes de octubre de 2026): fuera; entran solo las vigentes (sin fecha). Fuera también las
  incompletas ("And Other Ingredients" en Cif Crema con Lejía; las de 1–2 ingredientes).
- **Códigos**: las webs de marca no sirven (mimosin.es redirige a Facebook, cif.es no es de Unilever, skip.es da 503,
  domestos.es no responde). **Open Products Facts no tiene ni un Skip, Mimosín, Cif o Domestos de España** (los que hay son
  de Francia, Alemania, Italia, Argentina…); Open Food Facts y Open Beauty Facts tienen 4 escaneados en España: **Cif Crema
  Blanco `8717163617694`** (OFF, envase multilingüe con nombre italiano "Bianco"; los alérgenos de su etiqueta —Citronellol,
  Eucalyptus Globulus Oil, Hexyl Cinnamal, Linalool, Terpineol, Phenoxyethanol— son los de la ficha CIF CREMA BLANCO) →
  **entra**, como "Limpiador multiusos en crema Cif Blanco" (categoría Hogar comprobada). Fuera: "Detergente skip todo en
  uno" `8720181563898` y "Skip Detergente Pequeño" `8720181513718` (no dicen qué producto son: líquido, cápsulas, polvo…) y
  Mimosín "Azul vital" `8000660310688` (OBF; el portal tiene dos fichas "Azul Vital" con listas distintas).
- **Revisión FP/FN sobre las 101 fichas del portal** (`hg/portal_check.mjs`, categoría Hogar), aunque solo entre una: con los
  nombres de Unilever **sí se reconocen** MIT (12), MCI (2), BIT (16), OIT (10), DDAC (3), cloruro de benzalconio (2),
  bronopol, DMDM hidantoína, tolueno, Lilial, microplásticos, y los etoxilados (192 laureth ×27; OTROS "Alcoholes etoxilados"
  ×32 por pareth/ceteareth/steareth). La 193 no salta en ninguna porque todas declaran "Parfum" (salta la 5). Cif Crema
  Blanco: fragancia, fenoxietanol y alcoholes etoxilados (C9-11 Pareth-5). Regresión: 0 cambios en las 7.167 fichas.
- **Decisión S para Mariana — alias que faltan (no añadidos)**, nombres que usa este portal y que ninguna regla reconoce:
  - OTROS "Alcoholes etoxilados": "ethoxylated alcohols" (orden inverso al alias actual), "alcohol ethoxylate 7eo / 9eo"
    (el alias "alcohol ethoxylate" no casa por el sufijo), "aziridine homopolymer ethoxylated" (polietilenimina
    etoxilada, 15 fichas de Skip), y si se quiere ampliar la familia: **PEG-n** (PEG-4, PEG-75, PEG-180, PEG-4 laurate,
    PEG-4 dilaurate, PEG-2 cocamine, PEG-2 hydrogenated tallow amine) y **Polysorbate 60** (19 fichas), mismo motivo (trazas
    de 1,4-dioxano), solo en Hogar.
  - 86 Cloruro de benzalconio: "alkyldimethyl ethyl benzyl ammonium chloride" (ADEBAC, el amonio cuaternario hermano).
  - Sin regla y sin propuesta (no son disruptores ni la app los lista): fosfonatos (Sodium Diethylenetriamine Pentamethylene
    Phosphonate), EDTA, enzimas (Amylase, Subtilisin), hipoclorito sódico, Polyquaternium-n, Styrene/Acrylates Copolymer
    (regla 80 decidida), Tetramethyl Acetyloctahydronaphthalenes y Amyl Salicylate (componentes de perfume: la 5 ya avisa).
- **Decisión R para Mariana — de dónde sacar los códigos de hogar**: con la regla de esta cola (portal → web de marca → Open
  Products Facts), Unilever se queda en 1 producto de 71 fichas vigentes con lista. Las webs de supermercado (Carrefour,
  Alcampo, Dia, Consum) sí publican el EAN de Skip, Mimosín, Cif y Domestos, y ya se usaron en KH-7. Si lo apruebas, se
  atan por nombre exacto + formato y se reabre este portal. Si no, se queda así.

### Olaplex (es.olaplex.com) — cerrada 2026-10-03 (versión 2026-10-03n): 13 productos, 17 códigos — tercera cola, 14
- **Lista: la tienda española** (Shopify, 71 fichas, 40 de ellas sets, kits, dúos y rutinas: fuera). La lista va tras "LISTA
  COMPLETA DE INGREDIENTES" / "FULL INGREDIENTS LIST", unas veces en la descripción y otras en datos de la página; se corta
  donde empieza el texto. **Sin lista INCI en la web española**: Nº.0, Nº.3PLUS, BrowBond y la bruma perfumada (ninguna),
  Moisturize & Mend Leave-In (solo traducida al castellano: no vale), Nº.4CURL (lista cortada), Nº.5P (la ficha del
  acondicionador trae la lista del champú, con Sodium C14-16 Olefin Sulfonate), Nº.4C 250 ml.
- **Códigos**: la web solo da tres (`barcode`), así que salen de **Druni y Primor**. Son UPC de EE. UU. con un 0 delante
  (`0850018…`, `0850045…`, `0850056…`, `0810177…`, `0896364…`), **los que lleva el envase que se vende en España** (entran
  como excepción a la regla 3, igual que NYX, essie o The Ordinary). **Olaplex tiene varias generaciones de fórmula a la venta
  a la vez** y la web solo publica la de 2025 (la de los colorantes CI 19140/CI 15985 en champús y acondicionadores, serie de
  códigos `0810177…`): las tiendas enseñan, para los códigos anteriores, listas anteriores (Nº.4C con Pentasodium
  Triphosphate, Nº.4P con Acid Violet 43, Nº.4 en castellano…). Por eso **se atan solo** los códigos con lista igual a la de la
  web (Nº.6 y Nº.9 de Druni salvo erratas, Nº.7 Shine Mist de Primor), los de productos con una sola fórmula y nombre
  inequívoco (Nº.4/Nº.5 Fine, Nº.5 Scalp Longevity, Nº.5CURL, Nº.10, mascarillas Weightless y Rich, Volumizing Blow Dry
  Mist, LashBond) y el Nº.4 Strengthening Shampoo `0810177860303` de Druni (sin lista; serie de la reformulación).
  **No se atan**: Nº.4 y Nº.5 Bond Maintenance de generaciones anteriores (`0896364002428`/`558`, `0850018802758`,
  `0896364002435`/`565`, `0850018802659`), Nº.4C `0850018802765`, Nº.4P `0850018802239`/`0850045076061`/`8500188027728`,
  Nº.7 Bonding Oil (Primor da la lista traducida), Nº.5 Fine `0850018802789`, la laca Shape Set (la web da dos listas
  distintas según tamaño) y el **Nº.4D champú seco**: la web publica propelente HFC-152a y Druni, para el mismo código
  `0850018802567`, Butane/Isobutane (fórmula de otro mercado).
- **Contraste con Open Beauty Facts**: 1 de los 17 códigos en OBF (Nº.6, Suecia), lista casi igual.
- **Revisión FP/FN** (`revisa.mjs olaplex`): fenoxietanol 13, fragancia 11, propilenglicol 5, etoxilados 3, lavanda 1
  ("Lavandula Oil/Extract"), benzoato de bencilo 1, TBHQ 1; sulfitos 1. Sin falsos positivos ni cambios en el detector.
  Regresión: 0 cambios en las 7.154 fichas anteriores. Sin aviso, a propósito: extracto de lavanda (la 211 es el aceite) y
  Styrene/Butadiene Copolymer (regla 80 solo en Hogar).

### Martiderm (martiderm.com/es) — cerrada 2026-10-03 (versión 2026-10-03m): 50 productos, 59 códigos — tercera cola, 13
- **Lista: la web española** (Drupal). El `sitemap.xml` es de 2020 y sus URL de producto dan 404; las fichas vivas salen de
  los listados de gamas y tipos (`/es/productos/...`, 91 fichas). Cada una trae "Ingredientes" (con el aviso de que la web
  puede ir por delante del envase). **La web no publica EAN.** Fuera los 7 complementos alimenticios (cápsulas de Acniover,
  Amatist, Sun Care, DSP-Antiox, Hair System ×2, Legvass y el DSP-Bright Elixir bebible), como en Cumlaude, y "Eye Correct"
  (estuche día + noche, dos listas). Erratas: palabras partidas por guion de PDF ("Coco-Caprylate/Ca - prate", "So - dium"),
  la ligadura "ffi" perdida ("Rosmarinus Ocinalis", "Calendula O cinalis") y "Aesculus, Hippocastanum".
- **Códigos**: Druni (72 fichas), Primor (48) y Atida (139). Casi ninguna da lista, así que se atan **por nombre
  inequívoco**, revisados uno a uno; cuando la tienda sí da lista y coincide (Desmaquillante bifásico, Proteos Hydra Plus,
  salvo que la web añade los componentes del perfume) se anota. **No se atan** los de lista distinta (fórmula anterior):
  Black Diamond Skin Complex Advanced `8437015942315` (con D5), Pigment Zero DSP-Cover `8437000435334` (Atida: con 4-MBC),
  Amatist Night `8436589051027`, Proteos Hydra Plus SP; ni los de nombre dudoso (Proteos Screen "Color", Vital Age, Krono-Age,
  Hydra Plus crema, Driosec: no están en la web). Sin código en ningún sitio: Acniover cremigel activo, gel purificante y
  Restore, Hair System loción/ampollas/champús, Crema de manos, Legvass, Neck-Line, Redensactiv, DSP fps 50/booster/exo-melan…
- **Contraste con Open Beauty Facts**: 1 de los 59 códigos en OBF, sin lista.
- **Revisión FP/FN** (`revisa.mjs martiderm`): fragancia 44, fenoxietanol 38, **galaxólido 16** (Hexamethylindanopyran,
  declarado dentro del perfume), propilenglicol 11, octisalato 9, BHT 8, D5 5, octinoxato 3, D6 2, Laureth-21 2, BHA 2,
  octocrileno 2, benzofenona-4 1, homosalato 1, PMMA 1; sulfitos 5; embarazo 9 (retinol, Retinyl Palmitate y salicílico).
  **Falso positivo corregido en la app (regla 38, propilenglicol)**: "Propylene Glycol Isoceteth-3 Acetate" (otro éster, como
  el diheptanoato) disparaba la 38 → añadido a su `excluyeSi`. Regresión: 2 cambios, los dos previstos (Epigence Expert
  Repair y DSP-Crema Renovación pierden la 38); la marca, 0 cambios en las 7.104 fichas anteriores. Sin aviso, a propósito:
  copolímeros de estireno (regla 80 solo en Hogar).
- **Decisión de criterio para Mariana (Q) — sustancia nueva, no metida**: **ácido kójico / Kojic Dipalmitate** (2 fichas:
  DSP-Specific Body Areas y DSP-Mask). El ácido kójico está en la lista de la Comisión de posibles disruptores endocrinos en
  cosmética que revisó el SCCS; su dictamen (SCCS/1637/21, 2022) lo da por seguro hasta el 1 % en cremas de cara y manos, con
  efectos sobre el tiroides solo en animales a dosis orales altas. El dipalmitato es un éster liposoluble del que hay menos
  datos. Propuesta si se quiere: ficha "Ácido kójico (y dipalmitato)", riesgo Emergente, texto: "en revisión como posible
  disruptor; el SCCS lo considera seguro hasta el 1 % en cara y manos", alias "kojic acid, kojic dipalmitate, ácido kójico".

### Nuxe (es.nuxe.com) — cerrada 2026-10-03 (versión 2026-10-03l): 127 productos, 147 códigos — tercera cola, 12
- **Fuente única, la web española** (Shopify): `products.json` (417 fichas) y `barcode` del `.js` de cada una (EAN-13
  `3264680…`). 126 fichas del `products.json` dan 404 en la tienda española (productos de otros mercados: "-en", "-uk"…):
  fuera, no se venden aquí. La lista está en la pestaña "Ingredientes", tras el aviso "le invitamos a leer la lista de
  ingredientes en su empaque…" y a veces tras "INGREDIENTS :"; se corta donde empieza el texto (FAQ, "¿Cómo elegir…?") y se
  descartan las fichas en que lo que sigue no es una lista (programa de fidelidad).
- **Fuera**: sets de Navidad, cofres, neceseres, dúos, rutinas, kits, "con funda y charms", bolsas, pulseras y accesorios;
  la vela y el difusor Prodigieux (sin lista); fichas sin código.
- **Entradas**: tamaños y recargas con la misma lista juntos (Gel limpiador nutritivo 400/750 ml/recarga, Agua micelar
  calmante ×4, Super Serum 30/50, Huile Prodigieuse Florale ×3, Huile Prodigieuse Or y su roll-on, After-Sun 200/400…); los
  tres tonos de la BB Cream en una entrada. Productos distintos con la misma lista en la web se quedan separados (SPF30 y
  SPF50 de los aceites solares, Crema y Leche SPF30, brumas perfumadas y "aguas" de la misma fragancia).
- **Categoría**: "Gel de Ducha Multiusos" y "Polvos Compactos Bronceadores Multiusos" caían en Hogar por "multiusos"; nombres
  "Gel de ducha para rostro, cuerpo y cabello" y "Polvos compactos bronceadores para rostro y cuerpo" (comprobado con
  `guessCategoria`: 0 mal clasificadas).
- **Contraste con Open Beauty Facts**: 46 de los 147 códigos en OBF, 4 con lista: 2 iguales; el Aceite Solar Oro SPF50
  (Grecia) es OCR ilegible y el Stick Labios (Francia) es la fórmula anterior (con Polyethylene). Se deja la web.
- **Revisión FP/FN** (`revisa.mjs nuxe`): fragancia 121, fenoxietanol 11, isoeugenol 6, lavanda 4 ("Lavandula Oil/Extract",
  alias decidido), propilenglicol 4, benzoato de bencilo 3, salicilato de bencilo 3, octisalato 1, Laureth-23 1. Sin falsos
  positivos ni negativos ni cambios en el detector. Regresión: 0 cambios en las 6.977 fichas anteriores.

### Uriage (uriage.com/ES/es) — cerrada 2026-10-03 (versión 2026-10-03k): 98 productos, 117 códigos — tercera cola, 11
- **Lista: la web española** (`/ES/es/mapa-del-sitio.xml`, 149 fichas, todas con bloque "INCI"). **La web no publica EAN.**
  Las listas vienen con separadores mezclados (●, •, " - ", –, —), prefijos de referencia ("[43585-08] Ingredients :",
  "ÖSSZETEVŐK:"), mayúsculas y palabras partidas por PDF ("Hydro Genated", "Gly- Cerin", "Dicaprylyl Carbo Nate"):
  normalizadas y las palabras partidas unidas contra el vocabulario del catálogo; erratas: "GLYCERYLOL E AT E", "COCO -
  GLUCOSIDE", "OCTYLDODECANOLv", "GLYCIN", "TOCOPHERYL ACETATE MANGANESE GLUCONATE" (falta una coma).
- **Códigos de tiendas**: Primor (`gs1:gtin`, 120 fichas, muchas con lista), Atida (`gtin13`, 143 fichas; su "composición"
  suele ser texto comercial) y Druni (8). Se atan **por lista igual a la de la web** (la nota de Primor "la lista de
  ingredientes está sujeta a modificaciones…" pegada al último ingrediente se quita antes de comparar) o, si la tienda no da
  lista, **por nombre inequívoco**. Revisados a mano los ~100 casos dudosos.
- **No se atan** (lista de la tienda distinta, fórmula anterior): Gyn-Phy gel y geles de ducha surgras (con DMDM Hydantoin),
  Hyséac Gel Limpiador (`3661434009990`/`9983`), Crema de Agua Rica `3661434004995`, Gel de Agua `3661434007835`, Bálsamo
  labial, DS Hair Anticaspa, Roséliane Crema antirojeces y Fluido limpiador, Xémose Bruma SOS, Bébé leche hidratante,
  Derm-Phy exfoliante `3661434034749`; ni los de nombre y lista cruzados: Primor "Crema Hidratante SPF50+"
  `3661434009822` (lista de la Leche 200 ml) y "Leche Solar SPF50+" `3661434009846` (lista de la Crema), Roséliane CC Cream
  SPF30 y SPF50+ de Primor (con la lista de otra), Primor Dépiderm Sérum (con la lista del agua limpiadora de bebé; el código
  entra por Atida). Fuera sets, packs, dúos y toallitas.
- **Fichas de la web sospechosas, fuera**: "1er Aceite limpiador" de bebé (misma lista que el 1er Champú), "Gyn-Phy bruma"
  (con la lista de la crema lavante de bebé, según Primor), 1ª Crema lavante (Primor da otra lista) y "Xémose C8+ Crema
  facial" (misma lista que el cuidado de párpados; Atida da para la crema facial la del cerato). Sin código en ningún sitio:
  ~45 fichas (Age Lift noche piel nueva, fluido y contorno, Bariéderm-Cica spray, gel y manos, sticks, Bariésun aceite
  SPF30, brumas, leche 200 ml, Dépiderm espuma y tratamiento intensivo, DS loción y champú queratorreductor, Gyn-8,
  Kératosane, Pain surgras…).
- **Fichas con la misma lista en la web** (y así entran, cada una con su nombre): Bariésun Crema mineral = 1ª Crema mineral
  de bebé, Crema sin perfume = Leche niños, Crema SPF50+ = Leche 100 ml, Fluido antimanchas = Dépiderm Cuidado de día,
  Fluido Mat = Hyséac Fluido SPF50+, Spray niños = Spray sin perfume, Agua termal = Agua termal de bebé. Cica Daily crema y
  su recarga, una entrada con los dos códigos.
- **Contraste con Open Beauty Facts**: 41 de los 117 códigos en OBF (Francia, Bélgica…), 3 con lista: 1ª Crema mineral y
  Hyséac 3-Regul SPF30 iguales salvo OCR; Xémose bálsamo `3661434006968` con la fórmula anterior ("Baume Oléo-Apaisant",
  C13-15 Alkane…); la web y Atida dan la actual (C8+).
- **Revisión FP/FN** (`revisa.mjs uriage`): fragancia 51, propilenglicol 14, fenoxietanol 13, microplásticos 14 (PMMA 8,
  Nylon-12 5, polietileno 1), etoxilados 17 (laureth sulfatos), BHT 6, octisalato 6, octinoxato 5, octocrileno 3, diazolidinil
  urea 1 (Bariéderm Crema), D5, D6, PTFE (Hyséac Mat') y aluminio 1; talco 2 (Pruriced); embarazo 10 (Retinyl Palmitate de
  Age Absolu/Age Lift y salicílico de Hyséac). Sin falsos positivos ni cambios en el detector. Regresión: 0 cambios en las
  6.879 fichas anteriores. Sin aviso, a propósito: Styrene/Acrylates Copolymer (regla 80 solo en Hogar).

### 2026-10-03 · Cola de HOGAR (pedida por Mariana el 2026-10-03)
Va después de lo que quede de la tercera cola (Uriage, Nuxe, Martiderm, Olaplex). Método de PRODUCTOS DE LIMPIEZA
(Reglamento 648/2004, Anexo VII): la lista oficial sale del portal del fabricante, no del envase; sin lista oficial no
entra. Se cura **por portal**, no por marca, y se cierra cada portal antes de pasar al siguiente.
1. ~~Unilever (whatsinourproducts.com): Skip, Mimosín, Cif, Domestos.~~ — **cerrado 2026-10-03** (versión 2026-10-03o): 1 producto, 1 código; **sin códigos de España en Open Products Facts** (ver su apartado y la decisión R)
2. ~~Reckitt (rbeuroinfo.com): Finish, Vanish, Calgon, Cillit Bang, Harpic, Woolite, Air Wick.~~ — **cerrado 2026-10-03** (versión 2026-10-03p): 14 productos, 15 códigos (Finish 5/6, Air Wick 5/5, Cillit Bang 4/4); Vanish, Calgon y Woolite sin ninguno que se pueda atar; Harpic no está en el portal de España (ver su apartado, corrección de la 124 y decisión T)
3. ~~P&G (info-pg.com): Ariel, Lenor, Don Limpio, Ambi Pur, Febreze, y ampliar Fairy.~~ — **cerrado 2026-10-03** (versión 2026-10-03q): Fairy +2 códigos (Ultra Original); Ariel, Lenor, Don Limpio, Ambi Pur y Febreze **sin ningún código español** que se pueda atar (ver su apartado, corrección de la 147 y decisión U)
4. ~~SC Johnson (whatsinsidescjohnson.com): Glade, Pronto, Mr Músculo, Pato, Raid, Method.~~ — **cerrado 2026-10-03 sin productos**: el portal y todas las webs del grupo están detrás de un control antibots de Vercel que rechaza el navegador; sin lista oficial no entra nada (ver su apartado)
5. ~~Henkel (web de cada marca): Wipp Express, Dixan, Vernel, Neutrex, Estrella, Bref, Somat, Mistol, Colon.~~ — **cerrado 2026-10-03** (versión 2026-10-03r): 5 productos, 5 códigos (Wipp Express, Dixan, Vernel, Neutrex y Colon, que en España es de Reckitt); correcciones de la 117 y la 145 y decisión V (ver su apartado)
6. ~~Persán: Flota, Puntomatic, Tandem.~~ — **cerrado 2026-10-03** (versión 2026-10-03s): 3 productos de Flota, 3 códigos; Puntomatic sin códigos, Tandem no está en el portal; corrección de la 80 y decisión X (ver su apartado)
7. ~~Frosch y Ecover.~~ — **cerrado 2026-10-03** (versión 2026-10-03t): Frosch 28 productos, 33 códigos; Ecover fuera (sin mercado español verificable); corrección de la 180 y decisión Y (ver su apartado). **Cola de HOGAR terminada.**

Reglas: solo productos que se venden en España; EAN de la ficha del portal, si no de la web de la marca o de Open Products
Facts, anotando el origen; categoría Hogar en todas (ambientadores, velas e insecticidas también); variantes de perfume:
una entrada por variante si la lista cambia (suele cambiar en los alérgenos). Revisión FP/FN al cerrar cada portal con
regresión sobre el catálogo entero; vigilar la 193 (fragancia solo alérgenos: salta en lo perfumado, no en lo "sin
perfume"), la 194 (isotiazolinonas), la 198 (DDAC) y los etoxilados, con los nombres de cada portal (no siempre INCI). Si un
portal usa nombres que ninguna regla reconoce, **dejar escrita la lista de alias que faltan antes de añadirlos**. Al cerrar
cada portal, versión nueva de catalogo.json y una línea: productos, códigos, reglas que saltan, correcciones.

### Anua (anua.com) — cerrada 2026-10-03 (versión 2026-10-03j): 36 productos, 60 códigos — tercera cola, 10
- **Fuente: la tienda oficial** (Shopify; anua.global y anua.us son la misma). anua.eu no responde desde aquí y no hay tienda
  española. Envía a algunos países UE (Países Bajos, Bélgica, Irlanda, Suecia…), no a España. Como en COSRX, el **mercado
  internacional (`localization=NL`) tiene sus propias fichas** (`-1`, `-copy`) y se cargan esas: lista de la pestaña
  "Ingredients" y `barcode` del `.js`. Las listas del mercado NL y del de EE. UU. son **idénticas** en todos los productos (la
  marca publica una sola fórmula por producto).
- **El envase europeo lleva otro EAN.** Lo que se vende en España (Druni, Primor) y lo escaneado en Países Bajos (OBF) tiene
  códigos propios (`88096407346…`–`8809640739…`, `8800307…`), distintos de los de la web. Y no siempre es la misma fórmula:
  **Primor enseña listas antiguas** (p. ej. el Heartleaf 77 Soothing Toner original, `8809640734694`, con "Houttuynia Cordata
  Extract" y sin los hialurónicos; Peach 77 Toner y Cream, Heartleaf 70 Lotion, LHA Peeling Gel, Quercetinol Foam, Nano
  Retinol). Por eso un código de tienda **solo se ata cuando su lista es la de la web** (igual, mismo conjunto en otro orden,
  o solo erratas/nombre común): Druni y Primor en BHA 2%, Heartleaf 70 Cream, Heartleaf 77 Pad, Heartleaf 80 Ampoule,
  Niacinamide 10 + TXA 4, Peach 70 Serum, Peach 77 Milk, Rice Ceramide 7 Serum, PDRN Cream, PDRN Capsule Serum, las tres
  mascarillas 70 y el polvo limpiador; con **lista traducida** del mismo número y orden de ingredientes (PDRN Toner 42, PDRN
  Pad 46, PDRN Mist 76); o, si la tienda no da lista, por nombre exacto de la fórmula actual (Heartleaf 77 "+ Hyaluron"
  `8809640736025`, Quercetinol Foam `8809640735622`, los dos limpiadores 8 Hyaluronic Acid, Rice 70 Milky Toner, la bruma
  mini; el Azelaic Serum `8809640739019` por OBF Países Bajos, porque Druni le pone la lista de otro producto). **No se atan**
  los códigos UE con lista distinta (Heartleaf 70 Lotion `8809640735998`/`8809640734724`, Peach 77 Toner `8809640735639` y
  Cream `8809640735653`, LHA Peeling Gel `8809640735264`, Heartleaf 77 Toner antiguo `8809640734694`, Quercetinol antiguo
  `8809640734748`) ni los de nombre ambiguo (aceites limpiadores: Primor llama "Pore Control" a uno con la lista del "Mild").
- **Fuera**: **Nano Retinol 0.3 + Niacin Renewing Serum**, lista **cortada** en la web ("…Maltodextrin, Sacchar"), igual en
  los dos mercados; sin código en ningún sitio: Azelaic 3 Cica Toner, Azelaic Cica Moisturizer (solo un código de Singapur en
  OBF), los tres Barrier Reboot, Collagen Retinol Gua Sha Cream, los tres solares, TXA Booster Toner, parches PDRN de colágeno,
  PDRN Cleansing Foam y PDRN Lip Serum; Capsule Serum Mask (código interno "SHOPIFY_BD_0044"); Rice 70 Intensive Moisturizing
  Milk, Retinol Berry Eye Patch y los parches de granos (sin lista); productos que la web no tiene (Green Lemon Vita C Serum,
  Heartleaf Silky Moisture Sun Cream, vendidos en Druni); sets, dúos, kits, minis de regalo.
- **Limpieza**: las listas de la web están **copiadas por OCR de la etiqueta** y traen muchas erratas, corregidas: "(Rico)",
  "GIycoI", "GI col", "Pentvle ne", "Polyquatemnium", "Beta-GIuc an", "(Comn)", "Ma itodextrin", "lsethionate",
  "Soditum Lauroy|", "Hydroxysult aine", "Cros spolymer", "Hexaned: ol", "Disodiumn", "Benz oate", "Gard enia", "UImus",
  "Hyaluron ate", "Sod jum", "Acetyl ated", "Pentaeryhrityl", "Dime thicone", "Lauroyi", "1,2-Hexanedio", ingredientes
  pegados sin coma ("Butylene Glycol Propanediol", "Sodium Phytate Polyglyceryl-10 Stearate Ethylhexylglycerin"), puntos
  en lugar de comas, y fuera porcentajes y ppm/ppb.
- **Contraste con Open Beauty Facts**: 10 de los 60 códigos en OBF (9 escaneados en Países Bajos, 1 en Francia), ninguno con
  lista; confirman que los códigos UE atados son los que se venden en Europa.
- **Revisión FP/FN** (`revisa.mjs anua`): fragancia 5, D6 2, propilenglicol 1; embarazo 4 (salicílico del BHA 2%, LHA de
  Peeling Gel y Quercetinol Foam, retinol del Eye Cream). Sin falsos positivos ni cambios en el detector. Regresión: 0 cambios
  en las 6.843 fichas anteriores. Sin aviso, a propósito: agua y extracto de árbol del té (la 211 es solo el aceite) y
  "Tris(Tetramethylhydroxypiperidinol) Citrate" (antioxidante Tinogard Q; la lista de vigilancia lo marca por "tris(", que
  busca retardantes de llama).

### COSRX (cosrx.com) — cerrada 2026-10-03 (versión 2026-10-03i): 71 productos, 92 códigos — tercera cola, 9
- **Fuente: la tienda oficial global** (Shopify, en inglés). cosrx.eu y cosrx.es son dominios aparcados de terceros; no hay
  tienda UE ni española. España no aparece en el selector de países (sí Portugal, Alemania y el resto de la UE).
- **Envase europeo = el mercado UE de la propia tienda.** La tienda tiene listados distintos por mercado: pidiendo cada
  producto con el mercado de Portugal (`localization=PT`) aparecen fichas que en EE. UU. dan 404 (handles `_cpnp`, `-copy`,
  `-new`, `-global`: CPNP es el portal de notificación de cosméticos de la UE) y desaparecen otras que solo se venden en EE. UU.
  Se cargan **las fichas del mercado UE**, con su lista ("Ingredient List"/"Full Ingredients" o la pestaña INGREDIENTS de la
  descripción) y el `barcode` de su `.js`. Productos que solo están en el listado de EE. UU.: entran solo si una tienda
  española enseña **la misma lista** (Primor: One Step Original Clear Pad y Two in One Poreless Power Liquid); el resto fuera
  (bálsamos y mascarillas de labios 5 Peptide, Pure Fit Cica, AC Collection Calming Liquid, Hydrium Watery Toner, Master Patch
  Basic, mascarillas en lámina sueltas, Hyaluronic Acid Hydra Power Essence…).
- **Códigos**: los de la web (EAN coreanos `8809…`/`8800…`) y, como los envases UE suelen llevar **otro EAN** (serie
  `880959845…`), los de tiendas que venden aquí: **Druni** (`gtin13`) y **Primor** (`gs1:gtin`), atados por **lista idéntica**
  a la de la web (Snail Peptide Eye Cream, Clear Fit Master Patch, Propolis Light Cream, Hyaluronic Acid 3, Niacinamide 15,
  Retinol 0.1, Vitamin C 13) o, cuando la tienda no enseña lista o la da traducida, por nombre exacto (Propolis Light Ampoule,
  Retinol 0.5 Oil, los tres Peptide-132 de pelo, 6 Peptide Skin Booster); y de **Open Beauty Facts** escaneados en la UE
  (Ultra-Light Invisible Sunscreen y Refresh ABC Daily Toner en Países Bajos, Aloe Soothing Sun Cream en Italia). Las fichas
  "pack" de la web (Single/2-Pack/3-Pack) no dan código de la unidad: The Alpha-Arbutin 2 Serum, The Peptide Collagen Hydrogel
  Eye Patch y The Retinol 0.3 Cream **fuera por no tener código** en ningún sitio. Body Cream fuera: la web da un código de 12
  cifras que no es un EAN válido.
- **Fuera por listas oficiales en conflicto**: **Advanced Snail 92 All in One Cream** — la ficha `_cpnp` y la del tubo de 50 g,
  las dos del mercado UE y con los mismos códigos, publican listas distintas (la `_cpnp` añade Butylene Glycol, Water,
  Palmitic y Myristic Acid; reformulación). Como Saforelle y el Durex Original. Fuera también kits, dúos, tríos, sets, regalos
  por compra que solo traen muestras (Ceramide 1,5 ml) y el cepillo.
- **Diferencias con las tiendas (se deja la web)**: Druni da para el Vitamin C 23 una lista antigua (con Alcohol Denat.,
  Sodium Sulfite), para el Low pH Good Morning la de la mascarilla de arroz (error de la tienda), y para el Master Patch
  Intensive un antioxidante de más y sin el ácido salicílico (código Druni `8809598453821` no se ata); Primor da listas
  antiguas en la loción Birch Sap, la mascarilla de arroz y el BHA Blackhead.
- **Contraste con Open Beauty Facts**: 14 de los 92 códigos en OBF, 5 con lista: Two in One Poreless (Francia/Países Bajos) y
  Hydrium Cleanser iguales salvo "Aqua/Water" y una errata; Aloe Soothing Sun Cream (Italia) igual salvo OCR; Low pH y
  Salicylic Acid Cleanser con texto de etiqueta mal leído (el del Salicylic Acid lleva la dirección del importador en
  Bélgica: envase UE con el código de la web).
- **Limpieza**: fuera los porcentajes ("Niacinamide(15%)", "Retinol(0.5%)"), listas en mayúsculas a mayúsculas iniciales, y
  erratas de la web: "Watet", "Alternigolia", "3-0-Ethyl", "Polyuethane", "Camiellia", "Glycereth-26m Glycerin",
  "PotassiumCocoylGlycinate", "SodiumCocoylIsethionate", "QuillajaSaponaria", "COPPER TRIPEPTIDE-1,1,2-HEXANEDIOL".
- **Revisión FP/FN** (`revisa.mjs cosrx`): lavanda/árbol del té 8 (aceite de árbol del té en parches, discos y limpiadores),
  fragancia 8, D5 3 (Aloe Soothing Sun Cream y AC Collection Moisturizer por Cyclomethicone), microplásticos 3 (PMMA, Methyl
  Methacrylate Crosspolymer del stick solar, polietileno del bálsamo de labios), fenoxietanol 2, etoxilados 2, homosalato 2,
  octisalato 2, benzoato de bencilo 2, BHT 2, propilenglicol, octinoxato, salicilato de bencilo, D6 y octocrileno 1; sulfitos
  3; embarazo 10 (ácido salicílico y su derivado LHA, que es alias a propósito, y los dos retinoles). Sin falsos positivos ni
  cambios en el detector. Regresión: 0 cambios en las 6.772 fichas anteriores. Sin aviso, a propósito: agua de lavanda (la
  211 es solo el aceite) y los copolímeros de estireno de los parches (regla 80 solo en Hogar, criterio del 21-09).
  **Isoamyl p-Methoxycinnamate** en el Aloe Soothing Sun Cream: suma 1 ficha a la decisión **O** (Rituals).
- **Decisión de criterio para Mariana (P) — sustancia nueva, no metida**: **Lauramide DEA** (dietanolamida del ácido láurico),
  en la AC Collection Calming Foam Cleanser (1 ficha en todo el catálogo). Es de la misma familia que la **Cocamide DEA**, que
  ya avisa ("Posible · IARC 2B"): las dietanolamidas pueden llevar dietanolamina libre (IARC 2B) y formar nitrosaminas, por
  eso la UE limita su contenido de amina libre y de nitrosaminas (anexo III del Reglamento 1223/2009). La Lauramide DEA en sí
  no está clasificada por la IARC. Propuesta si se quiere: **alias de la ficha de Cocamida DEA**, que pasaría a llamarse
  "Dietanolamidas (cocamida y lauramida DEA)", mismo riesgo y texto, añadiendo que el aviso es por la posible dietanolamina
  libre y no por la sustancia en sí. Si no, se queda sin aviso.

### Beauty of Joseon (beautyofjoseon.com) — cerrada 2026-10-03 (versión 2026-10-03h): 16 productos, 18 códigos — tercera cola, 8
- **Fuente única, la tienda global oficial** (Shopify, en inglés). **No hay tienda oficial UE ni española**: probados
  beautyofjoseon.eu/.es/.de/.fr/.nl y los subdominios eu./uk.; ninguno es de la marca. Sitemap de productos (59 fichas) +
  `products.json`. Código: `barcode` de cada variante en `/products/<handle>.js` (EAN-13 coreanos `8809…`).
- **Envase europeo**: cada ficha publica en `customMetafields.all_ingredients` **dos listas**, la estadounidense ("Water, …")
  y la del envase UE/ROW ("AQUA, …", en mayúsculas). Se usa siempre la UE, pasada a mayúsculas iniciales. Comparadas: 13
  iguales, 1 igual salvo el orden (Green Plum Refreshing Toner) y **2 con diferencias reales**: el Glow Serum UE lleva además
  Caprylyl Glycol, y la Red Bean Pore Mask UE pone "CI 77491" donde la de EE. UU. pone "Iron Oxide". Productos que la web marca
  solo para EE. UU. (`region_catalog` sin UK/ROW: Day Dew, Daily Sunscreen y Tinted Mineral versión US) fuera.
- **El código coreano es el del envase europeo**: 10 de los 18 códigos están en Open Beauty Facts escaneados en Países Bajos,
  Alemania y otros países UE (la marca no cambia el EAN para Europa). Contraste de lista: Revive Eye Serum, igual que la UE de
  la web; los demás sin lista o con foto del frontal.
- **Fuera**: los productos que la tienda oculta al mercado UE (su `.js` da 404 o la ficha redirige a la portada): solares
  Relief Sun Rice + Probiotics y Aqua-Fresh (también sus variantes UK), sticks solares, lociones Comfort Protection, Daily
  Tinted Fluid, Jelloskin, mascarilla Calming Barrier EU/global, Pore Firming EU y el mini del Light On; sin código: Calming
  Barrier Serum, Hydra Shield EU, Pore Firming PDRN; sin lista: mascarilla en lámina US, Revive Firming Moisturizer,
  parches de ojos, Tinted Mineral EU; y todos los sets, dúos, kits y packs.
- **Nombres**: tipo en castellano + nombre de la web ("Sérum Glow Serum: Propolis + Niacinamide"). Dynasty Cream 50 y 100 ml
  (lista idéntica) en una entrada con los dos códigos; Green Plum Refreshing Cleanser igual (2 códigos). Erratas de mayúsculas
  al convertir: "(TEA Tree)" → "(Tea Tree)", "MA-Yuen" → "Ma-Yuen".
- **Revisión FP/FN** (`revisa.mjs boj`): aluminio 1 (Aluminum Chlorohydrate en el tónico Glow Replenishing Rice Milk, está de
  verdad), microplásticos 1 (Polymethyl Methacrylate, mismo producto), embarazo 2 (Salicylic Acid del Green Plum Toner,
  Retinal del Revive Eye Serum). Sin falsos positivos. "Melaleuca Alternifolia (Tea Tree) Extract" del Glow Serum sin aviso,
  a propósito (la 211 es solo para el aceite esencial). Sin cambios en el detector. Regresión: 0 cambios en las 6.756 fichas
  anteriores.

### Rituals (rituals.com/es-es) — cerrada 2026-10-03 (versión 2026-10-03g): 498 productos, 540 códigos (475 de cuidado personal y 23 de Hogar) — tercera cola, 7
- **Fuente única, la web española** (Next.js): sitemap `/es-es/sitemap-es-es.xml`, 1.261 fichas. La lista sale del bloque
  `productDetails → inci` de cada ficha (en ~100 fichas es una referencia `$NN` a otro trozo de la página, resuelta como en
  essence). El **código** (`eanCode`, EAN-13 `8719134…`) y la categoría salen del **buscador de la propia web** (Algolia,
  índice `prd_products_b2cweb_es`, la clave de solo-búsqueda que la página publica): 1.000 por listado y los 305 restantes por
  identificador; las 1.261 fichas quedan con su registro.
- **Fuera**: 133 cofres, sets, packs y calendarios de adviento (categoría "gifts"), 12 productos para perros, 130 textiles y
  accesorios (albornoces, toallas, kimonos, bandejas, neceseres…), y **444 fichas sin lista INCI**: casi todas las velas,
  barritas aromáticas, ambientadores de coche y recargas de Hogar solo dicen "See WARNING" (advertencias de peligro, sin
  ingredientes). Fuera también 2 productos de cabello con un "Formula" suelto en medio de la lista (marcador de la web, lista
  incompleta): Leave-in Conditioner y Detox Shampoo.
- **Hogar (velas y ambientadores son Hogar, no cosmética)**: entran 23 con lista: detergentes, potenciadores de aroma para la
  ropa, sprays para textiles, 3 velas y las toallitas de limpieza del interior del coche (Car Wipes: Isopropyl Alcohol,
  Butoxyethanol…). Nombres elegidos para que la app los clasifique en Hogar sin tocar sus reglas ("Ambientador en spray para
  textiles", "Limpiador multisuperficies para el coche en toallitas"); comprobado con `guessCategoria` en las 498: **0 mal
  clasificadas**. Jabones y cremas de manos (que la web pone en "home") van como cuidado personal.
- **Nombres**: tipo en castellano (de la web) + línea + nombre del producto ("Gel de ducha en espuma The Ritual of Sakura
  Foaming Shower Gel"). Recargas y tamaños con la lista idéntica juntos (39 entradas con varios códigos). Cuando la web vende a
  la vez dos códigos del mismo producto con **listas distintas** (fórmula nueva y antigua, o "densa"), van separados con la
  descripción de la web o el código ("— código 8719134164909"); en maquillaje, con el tono.
- Limpieza: escapes y saltos de línea, "INGREDIENTS"/nombre del producto delante de la lista, paletas por "Shade 1/2",
  "+/- (MAY CONTAIN)" → "[+/- May Contain: …]", y erratas de la web: "etearyl", "Isoproyl", "Miristate", "Linanool",
  "Isomethyl Ionon", "Parfume", "Pogostem Cablin", "Argania Spinoza", "Pomegranade", "Chromiun", "Subitilisin",
  "Polyhydrostearic", "Dilinileate", "A22:E32" (resto de hoja de cálculo pegado a un ingrediente) y un ". t" al final de dos
  perfumes. Las comas dentro de nombres químicos (detergentes: "1,2,3,4…-octahydro…") se dejan sin espacio.
- **Contraste con Open Beauty Facts**: 52 de los 540 códigos en OBF, 10 con lista: 1 igual salvo el orden, 1 igual salvo
  erratas de OCR; el resto difiere por texto de la etiqueta pegado a la lista ("based on ISO 16128 incl. water", "made in
  Europe"), OCR, o fórmulas anteriores/otros mercados (gel de ducha Amsterdam fotografiado en Hong Kong, crema Mehr en
  Alemania). Se deja la de la web.
- **Revisión FP/FN** (`revisa.mjs rituals`): fragancia 430+, salicilato de bencilo 195, fenoxietanol 147, propilenglicol 88,
  laureth/SLES 112, benzoato de bencilo 47, eugenol 41, isoeugenol 23, lavanda/árbol del té 18, aluminio 15 (antitranspirantes),
  BIT 12 (detergentes y toallitas del coche, Hogar), microplásticos 7, octisalato 6, D5 3, PTFE 1 (paleta de sombras), aroma 6;
  talco 8, embarazo 1 (ácido salicílico de una paleta). Sin falsos positivos. **Falso negativo arreglado en la app**:
  "Lavandula Hybrida (Lavandin) Grosso Herb Oil" (aceite esencial) no saltaba en la 211: añadidos "lavandula hybrida
  (lavandin) grosso herb oil", "lavandula hybrida grosso herb oil", "lavandula hybrida herb oil". Regresión: la marca, 0
  cambios en las 6.258 fichas anteriores; el alias, 2 cambios, los dos previstos (Relax Serum y Roll On Serum de Jing).
- **Decisión de criterio para Mariana (O) — sustancia nueva, no metida**: **Isoamyl p-Methoxycinnamate (amiloxato)**, filtro UV
  de la misma familia que el octinoxato (regla 63). Hay estudios en células con actividad estrogénica débil, pero mucha menos
  evidencia que para el octinoxato; está permitido en la UE hasta el 10 %. Aparece en 3 fichas de Rituals (solares Karma) y
  en 1 de Babaria (Crema Facial Hidratante Rosa Mosqueta). Propuesta si se quiere: alias de la 63 o ficha propia
  "Amiloxato", riesgo Emergente, texto en la línea del octinoxato pero diciendo que la evidencia es menor.

### Kiko Milano (kikocosmetics.com/es-es) — cerrada 2026-10-03 (versión 2026-10-03f): 1054 productos, 1765 códigos — tercera cola, 6
- **Fuente única, la web española** (Next.js): sitemap `/es-es/sitemap.xml` (1.973 fichas de producto, una por tono). Cada
  ficha trae en sus datos (`__NEXT_DATA__ → pageProps.selected`) el **código** (`barcodes`, EAN-13 italianos `8025272…`,
  `8059385…`) y la **lista INCI** (`ingredient_list`), además de la categoría interna (maquillaje, tratamiento, uñas,
  fragancia, cabello, accesorios).
- **Fuera**: 127 accesorios (brochas, neceseres, pestañas postizas…), 42 sets y kits (nombre con set/kit/gift/combo o
  categoría "… KIT"; también los papeles matificantes), 27 tonos sin lista (los Smart Nail Lacquer y una muestra), y 13 tonos
  cuya lista no se puede atar al tono con seguridad (10 "3D Hydra Lip Stylo" con cabecera de códigos rota, 1 dúo y 1 paleta
  con la lista de otro tono o sin cabecera).
- **Limpieza (las listas vienen de PDF y muchas están rotas)**: palabras partidas por un espacio ("POLYMETHYLSILSESQ UIOXANE",
  "Hydroxyetho Xypropyl", "CI 77 891") reunidas comparando cada tramo **sin espacios** con el mismo tramo en el resto del
  catálogo y en los otros tonos (solo se tocan espacios, nunca letras; si la forma con más espacios no existe en el catálogo
  no se aplica); ~60 erratas de la web corregidas a mano ("Lactid Acid", "Synthtic", "Heliantus", "Carnaruba",
  "Maltdextrin", "Yello 5 Lake", "Stearoyl Stearatedimethicone" → dos ingredientes, "Zinc Stearate Nylon-12" y "BHT
  Tetramethyl…" sin coma…); fuera notas ("contains carmine as a colour additive", "contains vitamin A, consider your daily
  intake…") y basura de la web (una fecha "Mon Dec 23 2024 … GMT", "silvia camba updated value to", códigos internos
  "27142273 (ref 09)"). Mayúsculas a formato INCI; "+/- (MAY CONTAIN): …" como "[+/- May Contain: …]". Productos por
  partes (dúos, paletas, base + top coat, sérum + base…): cada parte con su nombre ("Base Colour: … · Top Coat: …", "01: …
  · 02: …"), 75 entradas. Si una ficha trae las listas de varios tonos ("Ref 01: … Ref 02: …"), se queda la de su tono.
  Todas las palabras que quedan fuera del vocabulario del catálogo son INCI reales (Bidens Pilosa, Voandzeia Subterranea,
  Cydonia Oblonga, Di-C12-13 Alkyl Tartrate…) o nombres de partes ("Rosy Peach Eyeshadow:").
- **Tonos**: una entrada por producto y lista; tonos con la lista idéntica juntos ("Barra de labios Velvet Passion Matte
  Lipstick · 302, 303, 311, 312, 314 y 6 tonos más"); si la lista es la misma en todos, sin tonos en el nombre (Instamoisture
  Foundation: 25 tonos). Muchos labiales, sombras y esmaltes cambian de colorantes por tono: entradas por tono. Nombre: tipo
  en castellano (de la categoría interna) + nombre de la gama.
- **Contraste con Open Beauty Facts**: de los 1.765 códigos, solo 10 están en OBF y 2 con lista: Power Pro Nail Lacquer 238 8059385025988 (Italia) **igual**; Matte Top Coat 8025272977784 (Francia) igual salvo erratas de OCR de la foto. Nada que corregir.
- **Revisión FP/FN** (`revisa.mjs kiko`), las 1.054 en Cuidado personal: fenoxietanol 342, fragancia 220, microplásticos (191:
  polietileno, PMMA, nylon, PET de las purpurinas), benzofenona-1 54 (esmaltes), BHT 53, etoxilados (laureth), octinoxato 28,
  propilenglicol 24, octisalato 25, galaxólido (Hexamethylindanopyran) 18, salicilato y benzoato de bencilo, eugenol,
  octocrileno 4, galato de propilo 4, isoeugenol 2, oxibenzona 1, benzofenona-4 1, clorhexidina 1 (Skin Trainer Eyes, como
  conservante: correcto); talco (IARC 2A) 177, embarazo 7 (retinol / retinyl palmitate), sulfitos 8.
  **Correcciones en la app (falsos positivos del disparador, sin cambiar ninguna ficha)**: (1) la **191 (microplásticos)**
  se disparaba con "Sodium Polystyrene Sulfonate", polímero soluble, no partícula: añadido a `excluyeSi` ("sodium polystyrene
  sulfonate", "polystyrene sulfonate"); (2) la **38 (propilenglicol)** se disparaba con el éster "Propylene Glycol
  Diheptanoate": añadido a `excluyeSi` como el resto de ésteres. Las dos fichas afectadas siguen con el aviso por otro
  ingrediente real (PMMA del Skin Trainer; Propylene Glycol del solar SPF 30). **Corrección de datos**: el Sublime Youth Serum
  gana BHT (venía pegado al siguiente ingrediente). Regresión: la marca, 0 cambios en las 5.204 fichas anteriores; las
  correcciones, 1 cambio en todo el catálogo (ese BHT). Sin falsos negativos nuevos: copolímeros de estireno (criterio del
  21-09), Tris-BHT Mesitylene (antioxidante, no es BHT), lavanda en extracto (sin aviso a propósito).
- Scripts: `kk/fetch.py`, `kk/clean.py`, `kk/respace.py`, `kk/build.py`, `kk/group.py` (scratchpad).

### Saforelle (es.saforelle.com + pt.saforelle.com) — cerrada 2026-10-03 (versión 2026-10-03e): 5 productos, 6 códigos — tercera cola, 5
- **Webs**: `saforelle.es` sirve una página genérica; la tienda española de verdad es **es.saforelle.com** (Salesforce
  Commerce): solo 4 fichas (Crema calmante, Gel Suave y calmante, Gel Ultrahidratante, Miss), con el EAN en el widget de
  "dónde comprar" (`data-eans`) y el C.N. Solo la **Crema calmante** trae la lista en INCI; las otras tres, **traducidas
  al castellano**. La tienda portuguesa **pt.saforelle.com** (Shopify, 12 fichas) da `barcode` por variante y la lista en
  INCI. saforelle.fr no publica lista en la página (ni en su HTML).
- **Comparación España ↔ Portugal por código**: **Crema calmante** 3700399100615: las dos en INCI y casi iguales (PT añade
  Tocopherol al final y dice "Aloe Barbadensis Leaf Juice Powder" donde ES "Leaf Extract"): se toma la española.
  **Miss** 3700399100431: la traducción española y la lista portuguesa coinciden en número y orden (23): lista de PT.
  **Gel Ultrahidratante** 3700399100462: **dos fórmulas completamente distintas** en ES (cocamidopropil betaína, Laureth-2,
  copolímero de estireno…) y en PT (Caprylyl/Capryl Glucoside, Glycol Distearate…) para el mismo código: **fuera** (y su
  recarga PT 3401360213289). **Gel Suave y calmante** (ES 3401373973026, 3401365334248, 3401361810371, 3401325411774) y
  **Fresh** 3700399100523: en PT las dos fichas llevan **la misma lista copiada** carácter a carácter, y la española del
  Suave y calmante es otra (con **octoxinol-12**, sin Parfum en la misma posición): **fuera las dos**.
- **Entran**: Crema íntima calmante (ES), Gel de higiene íntima y corporal Miss (PT), Espuma de higiene íntima ultrasuave
  3401344235597 (PT), Pastilla de higiene íntima Essential, kit de inicio 3700399102800 y recarga 3700399102817 (misma
  lista; el kit es la pastilla con su jabonera) y Toallitas íntimas 3700399100929 (PT). Fuera Mucogyne gel y óvulos
  (producto sanitario, sin lista), Physioflor (complemento) y las bragas menstruales.
- Erratas: "Para_num Liquidum" (Paraffinum), "Sodiu Bicarbonate", palabras pegadas de la web portuguesa
  ("SodiumBenzoate"…), asteriscos y el texto de marketing pegado a la lista de las toallitas.
- **Open Beauty Facts**: ninguno de los 6 códigos en OBF; en Open Food Facts (mal clasificados) 3700399100615 (Alemania) y
  3700399100431 (Camboya), sin lista. El Suave y calmante 3401365334248 está en OBF (Francia, Marruecos) sin lista.
- **Revisión FP/FN** (`revisa.mjs saforelle`): fragancia (5) en Miss y Espuma, propilenglicol (38) en la Espuma, Laureth-2
  (192) en Miss, aceite de lavanda (211) en la Espuma, cocamida DEA (IARC 2B) en la Espuma. **Clorhexidina (37): ningún
  producto la lleva y no salta en ninguno.** Sin falsos positivos. Regresión: 0 cambios en las 5.199 fichas anteriores.
- **Decisión de criterio para Mariana (N) — sustancia nueva, no metida**: **octoxinoles (Octoxynol-9, -12…)**, etoxilados de
  octilfenol. Están en la lista de sustancias extremadamente preocupantes de la UE (REACH, autorización) porque se
  degradan a 4-terc-octilfenol, que es la regla 147 (Hogar, riesgo Alto). En cosmética están permitidos. Hoy no salta
  nada con ellos; no hay ninguno en el catálogo (el único visto, el Gel Suave y calmante español, ha quedado fuera).
  Propuesta si se quiere: ficha nueva "Octoxinoles (etoxilados de octilfenol)", categoría Cuidado personal, riesgo
  Emergente, aliases `octoxynol-9, octoxynol-12, octoxinol, octoxynol`, texto: "Tensioactivos que en el medio ambiente se
  degradan a octilfenol, un disruptor estrogénico. La UE los vigila como sustancias extremadamente preocupantes; en
  cosmética están permitidos y la exposición por la piel es baja." Va con la decisión M (los otros nonoxinoles): las dos
  son la misma familia (alquilfenoles etoxilados).

### Cumlaude Lab (cumlaudelab.com/es) — cerrada 2026-10-03 (versión 2026-10-03d): 30 productos, 31 códigos — tercera cola, 3
- **Lista**: web oficial (Next.js, sitemap `/es/sitemap.xml`), bloque INCI bajo "Ingredientes" (separado por ";"),
  49 fichas de producto. Fuera los **13 complementos alimenticios** (Drenaqua, Drenaqua Plus, Endopelv, Femcollagen,
  Femplus, Ginenatal Forte, Gineseda cápsulas, Lubripiù Ω7, Menstrual Tech, Serotogyn y Nocta, Tynbiotic, Vibioma): no son
  cosmética; y las bragas menstruales.
- **Códigos: la web no da EAN** (SKU interno, "CLXHI"). Salen de **Atida** (67 fichas Cumlaude, `gtin13` + su lista), y
  cada código se ata a la ficha oficial **por lista idéntica** (no por nombre): 29 con la misma lista ingrediente a
  ingrediente; Toallitas Perianales 8428749696100 por nombre y formato exactos (Atida no da lista). Fuera packs
  (`21000…`, "2x", "+ regalo"). OBF no tiene ningún producto Cumlaude.
- **Mismo nombre, dos fórmulas** según el formato: CLX Higiene Íntima 100 ml (sin Ceteareth-60) y 500 ml (con), Origyn
  Higiene Íntima Diaria 100 y 500 ml: entradas separadas con "(formato … ml)". Hydra Oil Higiene Íntima: dos fichas en
  la web con la misma lista, una entrada. CLX Lavado Vaginal 140 ml y caja de 5: juntos (mismo producto).
- **Fuera con lista oficial**: **CLX Higiene Íntima Mousse** (Atida da para 8428749938408 una lista de 41 ingredientes con
  Parfum y aceites esenciales; la web, 26: no se sabe cuál lleva el código), **Hydra Oil aceite vulvar** 8428749899204
  (último ingrediente distinto), **Lubripiù Higiene Íntima** 8428749771005 (otra lista), **Deligyn Higiene Íntima
  100/200 ml** (sin código atado; Atida no da lista), **LS-Powder** (sin código), y el "Viderage Gel-Crema" de Atida
  8428749002178, que lleva la lista del LS-Derm.
- **Erratas de la web corregidas**: "Laureth9", "Acryloyldimenthyl Thaurate", "Sodium Silfate" (Sulfate), "Sh-
  Polypeptide-9", "sh-Oligopeptide- 1", "Acetyl Tetrapeptide- 15", "Di-glycerin", "Sodium Hyalyronate",
  "Bio-saccharide Gum -1", "PEG-7, Glyceryl Cocoate" (Origyn Hidratante Interno; el Deligyn lo escribe bien) y
  "Propylene Glycol: Phenoxyethanol" (Lubripiù Hidratante Externo). Fuera los porcentajes ("Chlorhexidine
  Digluconate (0.2%)").
- **Revisión FP/FN** (`revisa.mjs cumlaude`): **clorhexidina (37) salta en las 6 que la llevan y solo en ellas** (toda la
  gama CLX: hidratante externo, geles 100 y 500 ml, lavado vaginal, óvulos y toallitas). Probada con textos: salta con
  digluconato, dihidrocloruro y en castellano; no con Chlorphenesin, Hexetidine ni Cetylpyridinium. **Corrección
  (falso positivo)**: saltaba con "Chlorhexidine-free" / "sin clorhexidina" (texto de envase o de OCR): añadido
  `excluyeSi` a la 37 ("sin clorhexidina", "libre de clorhexidina", "chlorhexidine-free", "chlorhexidine free", "free
  from chlorhexidine", "without chlorhexidine"); regresión sobre las 5.199 fichas: 0 cambios. Además: fenoxietanol 15,
  propilenglicol 12, fragancia 11, etoxilados 10 (Laureth-9 de los óvulos e hidratantes, Laureth-2, Disodium Laureth
  Sulfosuccinate), árbol del té 1 (Prebiotic Lube), embarazo 1 (Retinyl Palmitate del LS-Oil). Lavanda en extracto de flor
  (3) sin aviso, a propósito (la 211 es solo para el aceite esencial). Regresión de la marca: 0 cambios en las 5.169
  fichas anteriores.
- Scripts: `cl/parse.py`, `cl/atida.py`, `cl/match.py`, `cl/make.py` (scratchpad).

### Control (control.es / control.it / control.pt) — cerrada 2026-10-03 (versión 2026-10-03c): 3 productos, 3 códigos — tercera cola, 2
- Marca italiana (Artsana; códigos `8058664…` y `8411134…`). **control.es** es Shopify (47 fichas: 18 preservativos,
  15 geles y lubricantes, 13 juguetes, 1 kit) con `barcode` por variante en `.js`; hay que ir despacio (verificación
  anti-bots si se va rápido). Solo dos fichas traen lista y **están traducidas al castellano** ("glicerina, aceite de
  Prunus Amygdalus Dulcis…"): no valen tal cual. **control.it** (mismo Shopify, mismos códigos) y **control.pt** (otra
  tienda Shopify de la marca, 63 fichas) las dan **en INCI**.
- **Entran** (las únicas con INCI en una web oficial): **Crema hidratante íntima V-Cream** 8058664146192 y **Crema
  protectora de masaje** 8058664146185 (misma lista en IT y PT, mismo código que en la tienda española), y **Gel
  refrescante íntimo Refresh & Go** 8058664146178 (solo en la tienda portuguesa). Fuera "Made in Italy" y el punto final.
- **Fuera, sin lista en ninguna de las tres webs**: todos los **lubricantes y geles de masaje** (Tropical, Chocolate, 3 en
  1, Ice Feel, Hot Passion, Ocean Spa, Thai Passion…: son producto sanitario CE 2797 y solo dicen "base de agua, sin
  azúcar, sin parabenos") y todos los **preservativos**; juguetes y kits.
- **Open Beauty Facts**: ninguno de los 3 códigos está.
- **Revisión FP/FN** (`revisa.mjs control`): fragancia (5) en la crema de masaje y en Refresh & Go (Parfum),
  propilenglicol (38) en V-Cream, salicilato de bencilo (184) en la crema de masaje. Sin falsos positivos. Ceteareth-12/-20
  de la crema de masaje sin aviso: correcto por la decisión d) del 2026-09-21 (alcoholes etoxilados solo en Hogar).
  Nonoxinol-9 (35): ningún producto Control lo lleva. Regresión: 0 cambios en las 5.166 fichas anteriores.

### Durex (durex.es) — cerrada 2026-10-03 (versión 2026-10-03b): 6 productos, 7 códigos — tercera cola, 1
- **Fuente de la lista**: durex.es (Reckitt; sitemap `sitemap-0.xml`, 59 fichas de producto sin contar packs). Solo **13
  fichas publican "Ingredientes"** y son todas lubricantes: Original 50/100, Calor, Frescor, Perfect Connection 50/100,
  Naturals (gel íntimo, extra sensitivo, hidratante) y Sensilube gel hidratante 40/75. **Los preservativos no traen
  lista** (solo "látex de caucho natural, extra lubricado con silicona"): no entran. Tampoco traen lista los lubricantes
  de sabor (fresa, cherry), Intense Orgasmic, Massage 2 en 1, Sensilube Fluido y KY. De las otras webs de Durex, solo
  durex.fr da listas (12), pero de envases franceses con otro código (Massage "douceur" 5038483238189 frente al español
  5038483733769): no se usan. durex.pt/.it/.de/.co.uk, sin lista.
- **Códigos: la web no da EAN** (solo SKU internos). Salen de **dosfarma** (67 fichas Durex) y **Atida** (113, `gtin13`),
  emparejados por nombre y tamaño con la ficha oficial y confirmados en las dos farmacias; en el Efecto Calor las dos
  dan además la misma lista INCI que la web. Fuera packs (códigos internos `21000…`), duplos y kits.
- **Entran**: Lubricante efecto calor 8428076011652, efecto frescor 5052197040487, Naturals gel íntimo 8410104881832,
  Naturals extra sensitivo con aloe 8410104892333, Naturals hidratante 8410104892258 y Perfect Connection 50 y 100 ml
  8428076000014 / 8428076000090 (una entrada: "Dimethicone" sola, lista completa de un lubricante de silicona).
- **Fuera con lista oficial**: **Original 50 ml**: el único código en farmacias, 5052197040364 ("Play Original"), lo dan
  dosfarma y Atida con otra fórmula ("Hidroxietilcelulosa, Propilenglicol, Hidróxido sódico, Agua, Conservante") y la web
  con la actual (Aqua, Propylene Glycol, Xanthan Gum, Carbomer…): no se sabe qué lista lleva ese código; el de 100 ml no
  está en ninguna farmacia. **Sensilube gel hidratante 40/75 ml**: el código "Sensilube 40 ml" 5010232969216 es el del
  **Fluido** (dosfarma le pone otra composición, con metil-, etil- y propilparabeno) y el de 75 ml de Atida se llama "Ky
  Jelly": sin código seguro.
- **Open Beauty Facts**: de los 7 códigos solo está 8410104881832 (Francia, sin lista). Mismas fórmulas con otro código
  en OBF: Natural Hydra+ NL 3059948002154 = Naturals hidratante (igual), naturals Gleitgel DE 4002448154983 = extra
  sensitivo (igual), Play Feel DE 5038483962435 = la lista actual del Original.
- **Revisión FP/FN** (`revisa.mjs durex`): propilenglicol (38) salta en los dos que lo llevan (calor y frescor);
  "Aroma" del frescor salta como aroma no divulgado (188); fragancia (5) no salta en ninguno porque ninguno lleva Parfum
  (correcto). **Nonoxinol-9 (35)**: ningún lubricante Durex de España lo lleva; probada con textos: salta con
  "Nonoxynol-9" y "nonoxinol-9", no con Nonoxynol-4/-10/-12, Polyquaternium-10 ni PPG-9. **Corrección: no reconocía
  "Nonoxynol 9" con espacio**: añadidos "nonoxynol 9", "nonoxinol-9" y "nonoxinol 9" a la 35; regresión 0 cambios (no
  hay nonoxinoles en el catálogo). Sin falsos negativos. Regresión de la marca: 0 cambios en las 5.160 fichas anteriores.
- **Decisión de criterio para Mariana (M)**: los otros nonoxinoles (Nonoxynol-4, -10, -12…) son etoxilados de nonilfenol
  igual que el 9 y pueden liberar nonilfenol (disruptor reconocido, regla 148 de Hogar). Hoy no saltan. No hay ninguno en el
  catálogo; si se quiere, se añaden a la 35 (o a la 192 de etoxilados) cuando aparezca alguno.
- Scripts: `dx/parse.py`, `c5/dosfarma.py`, `dx/atida.json` (scratchpad).

### Medik8 (es.medik8.com + tiendas UE de la marca) — abierta 2026-10-03 (versión 2026-10-03a): 48 productos, 58 códigos
**Marca pedida por Mariana el 2026-10-03.** Dermocosmética británica (vitamina A, vitamina C, péptidos).
- **Códigos: no son EAN británicos `50…`.** Medik8 usa el prefijo GS1 `818625` (UPC-A de 12 dígitos → EAN-13 con el
  0 delante, `0818625…`), y **los envases del Reino Unido y los de la UE llevan códigos distintos**: Crystal Retinal 3
  es `0818625024529` en medik8.com (Reino Unido) y en int.medik8.com, y `0818625027414` en es/pt/nl/de/fr/it.medik8.com
  (las fotos de la tienda española dicen "ROW", envase del resto del mundo). **Entran solo los códigos UE**, los que se
  escanean aquí (criterio de Mariana, decisión D): los de la **tienda española** (`es.medik8.com`, Shopify; `medik8.es`
  redirige ahí) y los de la **portuguesa** (`pt.medik8.com`). Todos salen del `barcode` de la variante en
  `/products/<handle>.js`; no ha hecho falta Druni, Primor ni farmacias (que además cargan los resultados por JavaScript).
- **La tienda española traduce la lista al castellano** ("Agua, triglicérido caprílico/cáprico, glicerina…"): no vale tal
  cual (regla de listas traducidas). Las otras tiendas UE de la marca (nl, pt, de, fr, it) **comparten los mismos códigos**
  y unas veces publican la lista en INCI y otras traducida, ficha a ficha (la de NL de Niacinamide Peptides está en
  neerlandés, la de DE pone "Aqua (Wasser)", "Ascorbinsäure"…). Método: para cada código, la lista de las cinco tiendas en
  la ficha con ese mismo código; se quedan solo las que están en INCI (vocabulario del catálogo y palabras de otros
  idiomas) y, de esas, las que tienen **el mismo número de ingredientes que la lista traducida de la ficha española**; si
  quedan varias, la que más tiendas repiten. Resultado: 44 de 58 códigos con la misma lista en 2 a 4 tiendas; listas de
  NL 49, DE 4, PT 3, IT 2. En 46 códigos el recuento coincide con la traducción española (en los otros 12 la ficha
  española no trae lista: recargas y tamaños de viaje, que van en la ficha del producto).
- Casos sueltos: **Niacinamide Peptides**: DE y FR dan otra versión (30 ingredientes); PT e IT, 33 como la española → PT.
  **Total Moisture Daily Cleansing Gel**: ninguna tienda UE lo da en INCI; DE casi ("Aqua (Wasser)", "Oryza Sativa (Reis-)
  Lees-Extrakt"); esos dos nombres se pasan al INCI de la lista británica, que es idéntica en lo demás (36 = 36 = la
  española). **Press & Clear** principal en España `0818625027599` y en NL/PT `0818625028367` (dos códigos UE del mismo
  producto): entran los dos con la recarga y el de viaje (misma lista). **Super C Ferulic** y **Exo-PDRN Prismatic+**: solo
  DE en INCI; **r-Retinoate** y **Crystal Retinal**: solo NL; **Intelligent Retinol Smoothing Night Cream** y **Daily Refresh
  Balancing Toner**: solo en la tienda portuguesa (no en la española), lista de PT.
- **Tamaños juntos** cuando la lista es la misma: Advanced Pro-Collagen+ (tarro, recarga y viaje), Total Moisture Daily
  Facial Cream (50 ml, recarga y viaje), Press & Clear (4 códigos), Press & Glow (3), Hydr8 B5 Intense (2). **Versiones
  separadas**: Crystal Retinal 1, 3, 6, 10, 20 y 24; Crystal Retinal Ceramide Eye 3, 6 y 10 (la web da una lista por
  concentración); C-Tetra, C-Tetra Luxe, C-Tetra Advanced y C-Tetra Cream. **C-Tetra Lipid no se vende en ninguna tienda
  UE** de la marca (solo hay un código australiano en OBF, sin lista): no entra. Listas por partes: Balance Moisturiser &
  Glycolic Acid Activator y H.E.O. Mask (crema · gel), cada parte con su nombre.
- **2026-10-04 · Envases británicos (decisión L: "la L incluye los británicos porque compramos por la web")** — versión
  2026-10-04a: **65 productos, 133 códigos** (antes 48 y 58). Fuente: la tienda británica `medik8.com` (Shopify, 88 fichas;
  `products.json` + `.js` por ficha para el `barcode`, lista "Full List of Ingredients" de la página; `m8/uk.py`).
  - **75 códigos británicos** van a la entrada europea cuya lista es **idéntica** (comparada ingrediente a ingrediente,
    sin mayúsculas ni puntuación): 39 entradas, entre ellas las seis Crystal Retinal (cada código a su concentración) y las
    tres Crystal Retinal Ceramide Eye, recargas y tamaños de viaje.
  - **Fórmula británica distinta → entrada propia "(envase británico)"** con su lista: Advanced Pro-Collagen+ (la británica
    lleva además Encapsulated Endonuclease y Polyglutamic Acid; `0818625027780`, recarga `0818625028183`), Niacinamide
    Peptides (30 ingredientes, la versión que daban DE y FR), Press & Clear (otro sistema conservante; 3 códigos) y
    Blemish SOS (21 ingredientes, con aceite de romero).
  - **Productos que solo se venden en el Reino Unido** (antes fuera): Intelligent Retinol 3TR, 6TR y 10TR (listas
    distintas entre sí, una entrada por concentración), Retinol 3TR, Gentle Cleanse (con el de viaje), Calmwise Serum,
    Calmwise Colour Correct, Ultimate Recovery, Ultimate Recovery Bio-Cellulose Mask, Eyelift Peptides, Balance Moisturiser
    (el envase suelto; en la UE solo está el dúo con el activador), Blemish Control Pads y Pore Cleanse Gel Intense.
  - **Fuera**: cofres y minis (Moisture Minis, Nighttime Nourish…), Liquid Peptides Advanced MP (la "lista" británica es
    una nota de ventas de Circana), r-Retinoate Intense y Day & Night, r-Retinoate Eye, Intelligent Retinol Eye TR y Calmwise
    travel (sin lista en la ficha británica). El tamaño de viaje de Advanced Pro-Collagen+ (`0818625027803`) se vende con el
    mismo código en las dos tiendas y cada una da una lista; se queda en la entrada europea.
  - Regresión: 0 cambios en las 7.218 fichas anteriores. `check.py`: 0 sospechosas; clasificación: 65 de 65 en Cuidado
    personal.
- **Fuera**: 6 cofres/rutinas (Radiance Ritual, Nighttime Nourish, Retinal Recharge, Age-Defying Essentials, Rejuvenation
  Routine, Firm Favourites), 4 muestras de lujo, tarjeta regalo y 3 accesorios (espátula, discos de bambú, exprimidor de
  tubos). Lo que solo está en medik8.com/int.medik8.com (envase británico: Intelligent Retinol, Gentle Cleanse, Calmwise
  Serum, Eyelift Peptides, Ultimate Recovery…) no entra.
- Limpieza: fuera el punto final y la nota "*natural extracts" (r-Retinoate Intense: "Parfum*" → Parfum). **Erratas de la
  web corregidas**: "Simmondsia Chinensis (Sunflower) Seed Oil" → (Jojoba) (Niacinamide Peptides; la jojoba no es girasol),
  "Curcuma Longa (Tumeric)" → (Turmeric). Todas las palabras validadas contra el vocabulario: las nuevas son INCI reales
  (péptidos como Acetyl Glycyl Beta-Alanine, Tetrapeptide-30, Copper Palmitoyl Heptapeptide-14; Teprenone,
  Menaquinone-4, Caprooyl Sphingosine, Ceramide EOS, Artocarpus Lakoocha…). `check.py`: 0 sospechosas.
- **Contraste con Open Beauty Facts**: ninguno de los 58 códigos está en Open Beauty, Food ni Products Facts; OBF solo
  tiene un producto Medik8 (C-Tetra Lipid, código australiano, sin lista). Las listas quedan contrastadas entre tiendas
  oficiales (arriba), no con etiquetas.
- **Revisión FP/FN** (`revisa.mjs medik8`): las 48 en Cuidado personal. Sin falsos positivos: fenoxietanol 37, BHT 12,
  propilenglicol 6, climbazol 6 (los Crystal Retinal: va en la fórmula), microplásticos 3 (Nylon-12, PMMA), fragancia 2
  (r-Retinoate Intense y Advanced Day Ultimate Protect), etoxilados 2, D5 y D6 1 (C-Tetra), clorhexidina y árbol del té
  1 (Clarifying Foam); "Embarazo" en
  17, todos correctos (retinal, retinol, retinyl retinoate, ácido salicílico; el bakuchiol no salta); sulfitos 6.
  **Falso negativo arreglado en la app**: "Lavandula Angustifolia (Lavender) **Herb** Oil" (aceite esencial) no saltaba en
  la 211: añadidos "lavandula angustifolia (lavender) herb oil" y "lavandula angustifolia herb oil". El "Lavender Flower
  Water" (hidrolato, no aceite esencial; Advanced Pro-Collagen+) sigue sin aviso, a propósito. **Regresión: la marca nueva, 0 cambios en las 5.112
  fichas anteriores; el alias de lavanda, 2 cambios, los dos previstos** (Advanced Night Restore e Intelligent Retinol
  Smoothing Night Cream ganan el aviso tranquilo de lavanda).
- **Decisiones de criterio para Mariana (sin prisa; aplicada la opción conservadora salvo en K)**:
  - **K. Crystal Retinal: la marca publica UNA sola lista para las seis concentraciones** (igual en las tiendas del Reino
    Unido, internacional, NL y ES traducida). Siguiendo tu paso 3 van **seis entradas, una por concentración, cada una con
    esa lista oficial**. Pero en INCIDecoder las concentraciones salen con listas distintas (versiones anteriores; algunas con
    el colorante CI 14700): no se puede comprobar que hoy sean iguales. Los avisos (embarazo por el retinal, BHT,
    climbazol) no cambiarían. Si prefieres no meterlas hasta tener la lista de cada envase, se quitan las seis.
  - **L. Envases británicos.** Hoy solo entran los códigos UE. Si una usuaria escanea un Medik8 con código británico
    (`08186250245…`, `08186250227…`, etc.; comprado en el Reino Unido o en una tienda que trae envase británico), no saldrá. Se
    podrían añadir los códigos británicos de los productos con la lista idéntica a la UE; no se ha hecho por la decisión D.
- Scripts: `m8/final.py` (listas por código en las 5 tiendas), `m8/out.py` (entradas) en el scratchpad.

### Rare Beauty (rarebeauty.com) — abierta 2026-09-30 (versión 2026-09-30f): 98 productos, 401 códigos
**Marca pedida por Mariana el 2026-09-30.** Maquillaje de EE. UU. (Selena Gomez) que en España se vende en Sephora.
- **Fuente única, la web oficial (Shopify)**: 145 fichas en `products.json`; fuera sets, dúos, tríos, minis en
  cofre, muestras ("Sample Card", "Deluxe Sample"), tarjetas regalo y crédito, donación, bolsas, brochas,
  esponjas, vela, pegatinas, ropa y el juguete para perros (quedan 78). El código de cada variante sale del
  `barcode` de `/products/<handle>.js`: **los 401 son de la propia web**, UPC-A `840122…` → EAN-13 con el 0
  delante (`0840122…`); no ha hecho falta ni Sephora ni OBF para ninguno. Entran por la decisión D (los packs
  de Sephora España llevan el mismo UPC, como The Ordinary). Ninguno estaba ya en el catálogo.
- **Lista**: bloque "Full Ingredients" de cada ficha. Si la lista cambia por tono, la web pone una cabecera por
  tono o grupo de tonos ("POWER BOOST (BS01), HAPPY SOL (BS02)…:", "TALENTED, CREATIVE, LIVELY…:"); cada
  variante se asigna a su cabecera por el nombre del tono. Errata de la web corregida: cabecera "MEIDUM" →
  Medium (polvos Always an Optimist). Se dejan los pigmentos "[+/- May Contain: …]" tal cual (solo se
  arregla "[+/- May Contain/]:" → "[+/- May Contain:"); fuera "Full list:"/"Full ingredients:" y el punto
  final. La paleta Essential Neutrals va por partes, cada grupo de sombras con su nombre ("Pastel Peach,
  Timeless Taupe…: … · Finest Fizz: …"), como en Catrice.
- **Tonos**: una entrada por lista. Si todos los tonos comparten lista, una sola entrada sin tonos en el
  nombre (base Liquid Touch: 48 códigos; True to Myself: 48; corrector Liquid Touch: 48…). Cambian de lista
  por tono: colorete líquido Soft Pinch (15 listas en 16 tonos, más 10 del mini), aceite labial Soft Pinch
  (8, el mini comparte lista con su tono grande), colorete en polvo Soft Pinch (6), barra de labios Kind
  Words (3 grupos), bronceador en barra Warm Wishes (5) y polvos Always an Optimist (3): "(tonos …)" en el
  nombre. Mini y tamaño grande juntos cuando la lista es idéntica (bruma 4 en 1, prebases, máscara, gel de
  ducha, loción, colorete Matte Bouncy, iluminador líquido, Eau de parfum Rare y su travel spray).
- **Nombres** en castellano, sin marca ni tamaño: tipo + nombre de la gama ("Colorete líquido Soft Pinch
  Liquid Blush (tono Bliss)", "Base de maquillaje Liquid Touch Weightless Foundation").
- **Fuera por no traer lista en su ficha** (regla: sin INCI oficial completo no entra): Rare Beginnings Eau
  de Parfum Travel Spray, Perfect Strokes Matte Liquid Liner Brown, Find Comfort Bouncy Body Cream, Find
  Comfort Body & Hair Fragrance Mist Mini; y 4 tonos del colorete líquido mini (Joy, Encourage, Virtue,
  Truth), cuya ficha no tiene cabecera para ellos. No cosmética: papel matificante y dosificador de la loción.
- Todas las palabras de las listas validadas contra el vocabulario del catálogo: las nuevas son INCI reales
  (Tripelargonin, Dipropylheptyl Carbonate, Polycitronellol, Vitex Agnus-Castus, Tussilago Farfara, Eclipta
  Prostrata, Rhodiola Rosea, Candida Bombicola/Glucose/Methyl Rapeseedate Ferment…). `check.py`: 0 sospechosas.
- **Contraste con Open Beauty Facts** (mismo código): **no hay nada que contrastar**. Ninguno de los 425
  códigos está en Open Beauty Facts (tampoco en Open Food ni Open Products Facts), y OBF no tiene ni un
  producto con la marca "Rare Beauty" (búsqueda por marca: 0; la misma búsqueda con Caudalie da 97). Las
  listas quedan solo con la fuente oficial. Sephora España, que sería el segundo contraste, bloquea las
  descargas automáticas (403 de Akamai). **Por eso la decisión D no está comprobada con un escaneo de aquí**:
  si Mariana escanea un Rare Beauty en Sephora y sale, queda confirmada (como con Salt & Stone).
- **Revisión FP/FN** (`revisa.mjs rarebeauty`): las 98 en Cuidado personal. Sin falsos positivos:
  fenoxietanol 33, fragancia 32 (= las 32 listas que llevan Fragrance/Parfum), salicilato de bencilo 17, BHT
  17, eugenol 10, microplásticos 12 (polietileno, Methyl Methacrylate Crosspolymer, Nylon-12), benzoato de
  bencilo 3, etoxilados 2 (prebase de ojos y delineador líquido), lavanda 2 (roll-on y bruma; aviso tranquilo,
  decisión C), octisalato 1 (el Eau de parfum Rare Beginnings lleva Ethylhexyl Salicylate, filtro UV del
  perfume: correcto), propilenglicol 1 (delineador líquido); IARC: talco 2 (2A) y negro de humo CI 77266 nano
  2 (2B, los dos delineadores). Sin falsos negativos: los copolímeros de estireno (Hydrogenated Styrene/Isoprene,
  Ethylene/Propylene/Styrene, Butylene/Ethylene/Styrene, Styrene/Acrylates; 28 fichas) siguen sin aviso por
  el criterio del 21-09; ningún gel de uñas, así que el aviso de acrilatos no sale. **Regresión sobre las
  5.014 fichas anteriores: 0 cambios.** No ha hecho falta tocar la app.
- **Fuera la hidratante con color Positive Light Tinted Moisturizer SPF 20 (24 códigos)**: es un protector
  solar OTC de EE. UU. y la web separa los filtros ("Active ingredients: Homosalate 9.0%, Titanium Dioxide
  1.8%, Zinc Oxide 0.9%") de la lista ("Inactive ingredients: …"). La primera versión solo cogió la segunda
  y **se perdía el aviso de homosalato** (falso negativo cazado en la revisión). Pero además un 9 % de
  homosalato supera el límite de la UE (7,34 % en cara desde 2022), así que ese envase no puede ser el que
  se vende en España: el europeo es otra fórmula y, casi seguro, otro código. Fuera por la decisión D. Es la
  única ficha de la marca con "Active ingredients".
- **Decisiones de criterio para Mariana (sin prisa; hoy se ha aplicado la opción conservadora)**:
  - **H. Listas con los mismos ingredientes en otro orden.** Algunos tonos o el mini de un tono tienen la
    misma lista cambiando el orden (colorete líquido Hope, Faith y Spirited, grande frente a mini; Hope y
    Resilience; aceite labial Hope/Happy/Wonder/Honesty; los dos grupos grandes de Kind Words; bronceador
    Bright Side y Good Energy). El orden es parte de la etiqueta (va por concentración), así que **van en
    entradas separadas**, como manda la regla de "listas idénticas". Los avisos salen iguales en unas y otras;
    si prefieres menos entradas, se pueden juntar cuando solo cambia el orden (quedarían unas 9 entradas menos).
  - **I. Mini sin lista en su ficha.** Los 4 tonos del colorete líquido mini sin cabecera se quedan fuera
    aunque el tamaño grande de esos tonos sí tiene lista: el mini de otros tonos trae la lista en otro orden,
    así que no se puede dar por hecho que sea la misma. Lo mismo el travel spray de Rare Beginnings (el de
    Rare sí trae lista y es idéntica a la del grande). Se podrían aceptar tomando la del tamaño grande.
  - **J. Envases de EE. UU. con fórmula distinta de la europea.** La hidratante SPF 20 queda fuera porque su
    fórmula no es legal en la UE (ver arriba). En el resto no hay señal de fórmula distinta (los colorantes
    van con nombre americano y CI, todos permitidos en la UE), pero sin OBF ni Sephora no se ha podido
    comparar con una etiqueta española.
- Scripts: `rb/build.py`, `rb/make.py` (scratchpad); fichas en `rb/p/`.

### Manucurist (manucurist.com/es) — abierta 2026-09-30 (versión 2026-09-30e): 274 productos, 278 códigos
Pedida por Mariana (anuncio de Xtrem Flash™ en Instagram; la marca se vende como "green"/"9-free"). Esmaltes
franceses: Green™ (118), semipermanente LED Green Flash™ (113), Active™, infantiles y cuidados de uñas.
- **Fuente única, la web oficial en castellano (Shopify)**: 536 fichas en `products.json`; fuera
  accesorios, kits, cofres, rutinas, tarjetas y pegatinas (quedan 400). Código por variante en
  `/products/<handle>.js`; las variantes "pack" de la misma ficha (título con "+", códigos internos
  `3333333…`) fuera. Lista en el bloque "Ingredientes / INCI" (en los esmaltes, tras "Superingredientes /
  Lista INCI"). Cada tono es su propia ficha con su propia lista; tonos con la lista idéntica juntos
  ("Active™ Smooth (tonos 01, 02, 03)"). Nombre: gama + tono ("Esmalte Green™ Amour", "Semipermanente
  Green Flash™ Amour"); los cuidados con su nombre.
- **La web tiene errores de copia y se han buscado**: listas idénticas en productos distintos y códigos con
  dos listas. Fuera: **Quitaesmalte Suave** 3662263330781 (lleva la lista de la Base Coat, con
  nitrocelulosa), **Esmalte Green Mint** 3662263310691 (lleva la del Dark Night, sin el amarillo que da el
  verde; el Mint de Green Flash sí lo tiene), **Sérum endurecedor** 3662263222420 (mismo código en dos
  fichas con listas distintas), **Green Flash Poppy Seed** 3662263500832 (dos listas pegadas en una).
  El Concentrado Perfeccionador y el Cuidado de cutículas son el mismo código y la misma lista: una entrada.
- **Listas traducidas al castellano, fuera** (hay otra ficha del mismo código en INCI o no entra): Aceite
  nutritivo, Sérum hidratante, Nail Boost, Base Coat Vitaminada Green Flash, Aceite Precioso, jabones
  artesanales Rose Nouvelle y Fleur d'Orange, Emoliente Eficaz. Se aceptan las listas INCI con el nombre
  común en castellano entre paréntesis ("Lavandula Angustifolia (Lavanda) Oil", "Aqua (Agua)").
- Erratas de la web corregidas: "Tin Oxyde", "Dibenozate", "Ethocrylene", "Isocyanurer",
  "Isocyanuratetrimer", "Trimelliticanhydride", "Bisaminomet Hylnorbornane", "Poly(1, 4-Butanediol)";
  siglas IPDI/HEA/HEMA; ", PERFUME," → Parfum (Aceite Removedor). Todas las palabras de las listas
  validadas contra el vocabulario del catálogo.
- **Revisión FP/FN** (`revisa.mjs manucurist`) y cambios en la app (regresión sobre las 5.014 fichas:
  **17 cambios, todos previstos**): (1) Propilenglicol saltaba por el polímero "Propylene Glycol/Sebacic
  Acid/Trimellitic Anhydride Copolymer" (5 esmaltes): a `excluyeSi` de la 38 (ninguno lleva propilenglicol
  suelto). (2) **Falso negativo**: "Lavandula Angustifolia (Lavanda) Oil" no saltaba en la 211: añadidos
  los nombres con "(Lavanda)"/"(Lavandín)"/"(Árbol del té)". (3) **Microplásticos**: purpurinas de
  **Polybutylene Terephthalate** y **Polystyrene** (criterio de Mariana: "si es microplástico, que
  figure"; son partículas sólidas, UE 2023/2055): añadidos a la 191; ganan el aviso 10 fichas (8
  Manucurist, 2 glosses Lifter de Maybelline con purpurina PBT). Los copolímeros de estireno siguen fuera
  (criterio del 21-09). (4) El "Desengrasante" de uñas caía en Hogar: "uñas" y "manucurist" marcan
  cosmética.
- **Qué sale en una marca "green / 9-free"** (para Mariana): BHT en 109 de 274 fichas; negro de humo
  CI 77266 (IARC 2B, en forma nano en casi todos) en 34; microplásticos (purpurina PET/PBT/poliestireno)
  en 14; fragancia en 19; propilenglicol en 11; octocrileno en 2; eugenol en 4; talco (pigmento sobre
  talco) en 1.
- **Pregunta de criterio para Mariana (G, sin prisa)**: los semipermanentes Green Flash™ llevan
  acrilatos/metacrilatos (Bis-HEMA…/IPDI Copolymer en 109, y monómeros como Hydroxypropyl Methacrylate,
  Trimethylolpropane Trimethacrylate o Pentaerythrityl Triacrylate en el Top Coat Xtrem Flash). No son
  disruptores endocrinos: son **alérgenos de contacto** (la UE obliga a avisar en algunos de uso
  profesional). Hoy la app no avisa; si se quiere, sería un "otro ingrediente (alérgeno)", como los
  sulfitos. **Resuelta 2026-09-30: sí** ("puedes poner como otros riesgos o así … y incluyes ese
  alérgeno"). Hecho en la app como **"Acrilatos y metacrilatos (alérgeno de contacto)"** en "Otros a tener
  en cuenta" (la misma sección que "Sulfitos (alérgeno de contacto)": no son disruptores y no cambian el
  IEH), solo cosmética y solo coincidencia exacta. Reconoce los monómeros y resinas reactivas de los geles
  y semipermanentes: HEMA/di-HEMA/Bis-HEMA, hydroxyethyl y hydroxypropyl methacrylate, trimethylolpropane
  tri(met)acrylate, pentaerythrityl tri/tetraacrylate, isobornyl y tetrahydrofurfuryl (met)acrylate,
  ethyl/methyl methacrylate, di/tripropylene glycol diacrylate, triethylene glycol dimethacrylate,
  urethane dimethacrylate, bis-GMA. **No** los copolímeros ya polimerizados que llevan esos nombres
  dentro (primera pasada: 158 fichas, 33 de ellas falsos positivos por "Acrylonitrile/Methyl
  Methacrylate/Vinylidene Chloride Copolymer", "…/Isobornyl Acrylate Copolymer" y el espesante
  "Hydroxyethyl Acrylate/Sodium Acryloyldimethyl Taurate Copolymer"; corregido quitando los alias de
  hydroxyethyl/hydroxypropyl acrylate y excluyendo esos copolímeros). Regresión final: **125 fichas
  ganan el aviso, todas geles o semipermanentes** (110 Manucurist Green Flash y Top Coat, 15 esmaltes UV
  Gel de essence), ninguna otra.
- Scripts: `mc2/build.py`, `mc2/final.py` (scratchpad).

### SVR (es.svr.com) — abierta 2026-09-30 (versiones 2026-09-30c y d): 90 productos, 109 códigos
Pedida por Mariana. Tienda oficial española de Laboratoires SVR (Shopify, `vendor` "Laboratoires SVR Espana").
- **Código**: `barcode` por variante en `/products/<handle>.js` de es.svr.com (156 fichas; fuera 36
  regalos, packs, rutinas, muestras y minis de regalo, y el Pouch). Algunos van con espacios
  ("3 662 361 003 853"). Solo códigos de la tienda española.
- **Lista: la ficha trae "Ver la lista de ingredientes" con el código de fórmula del laboratorio
  ("LAB21.35/C.39"), pero muchas listas de la web española están TRADUCIDAS al castellano** ("GLICERINA",
  "ACEITE DE SEMILLAS DE HELIANTHUS", "PERFUME/FRAGANCIA"): no valen tal cual. Entonces se toma la de
  **fr.svr.com (también oficial) de la ficha con el mismo código de barras**, siempre que tenga el mismo
  número de ingredientes (±1) y, si las dos webs dan código LAB, el mismo. Resultado: 23 códigos con la
  lista española (ya en INCI) y 86 con la francesa.
- **Fuera**: DENSITIUM Baume Nuit (LAB C.40 en España, C.42 en Francia) y SUN SECURE Eau Solaire (LAB21.24
  frente a LAB18.09): versiones distintas; DENSITIUM Crème (30 frente a 34 ingredientes) y SPIRIAL Spray
  Végétal (14 frente a 18); SEBIACLEAR Gel Moussant y TOPIALYSE Stick Lèvres (lista solo en castellano y
  sin ficha francesa con ese código); 11 fichas sin lista (DENSITIUM Bi-Sérum, Crème SPF30 y Riche,
  SENSIFINE Extrême, [C20] Fluide, [HYALU], Masque SOS, XERIAL DM Psoriasis, PHYSIOPURE Tonique, CLAIRIAL
  Night Peel, SENSIFINE AR Eau Micellaire); 7 variantes sin código (recargas, 400 ml de TOPIALYSE Crème,
  solares Blur/Aqua/Huile).
- Limpieza: fuera el código LAB, "INGREDIENTS (CONTAINS):", "INCI:" y notas finales ("* Aloe vera
  concentrado en polvo"); listas antiguas separadas por puntos ("AQUA (PURIFIED WATER). UREA.") pasadas a
  comas; "SOPROPYL" → "Isopropyl" (letra perdida en las dos webs).
- **Contraste con Open Beauty Facts**: 44 de los 109 códigos están en OBF, casi todos sin lista. Con lista:
  3 iguales; el resto son transcripciones con erratas de OCR ("Glycerparfum", texto de la etiqueta
  mezclado) o etiquetas de otros países y versiones: HYDRALIANE Crème (Túnez), SENSIFINE AR Crème
  (Italia, fórmula anterior), XERIAL 50 Pieds (otro orden). Se deja la oficial.
- **Revisión FP/FN** (`revisa.mjs svr`): el SENSIFINE **Dermo-Nettoyant caía en Hogar** por "nettoyant"
  (término de limpieza en francés): añadidos "dermo-nettoyant" y "visage" a los términos que marcan
  cosmética; regresión sobre las 4.740 fichas: 1 cambio, esa ficha, a Cuidado personal. Resto sin falsos
  positivos (fragancia 48, propilenglicol 12, fenoxietanol 3, etoxilados 3, microplásticos 2 por PMMA y
  Methyl Methacrylate Crosspolymer, octinoxato 1, aluminio 1 en el antitranspirante; "Embarazo" 10: 9 por ácido
  salicílico y 1 por retinol). Sin falsos negativos (estireno: criterio del 21-09). Regresión de la marca
  nueva sobre las 4.650 fichas anteriores: 0 cambios.
- **Revisión a fondo (Mariana: "revisa bien los ingredientes y categorías"; versión 2026-09-30d)**: cada
  palabra de las 90 listas contrastada con el vocabulario de las otras ~4.650 fichas. Encontrado y
  corregido: **SPIRIAL Extreme seguía en castellano** ("Cloruro de Aluminio, Sesquiclorhidrato de Aluminio,
  Hidroxietilcelulosa, Niacinamida") y por eso **no saltaba el aviso de aluminio** (falso negativo): ahora
  lleva la lista francesa del mismo código y salta; erratas de las webs arregladas ("Sodium Hydrox Ide",
  "Sugaride Isomerate" → Saccharide, "Potassium Sorbat"/"Sorbatee", "Capryliccapric", "Tetraditbutyl",
  "Neopentylglycol", "Butyrospermum Parkii ­Shea- Butter" con guion invisible) y un resto de Excel
  ("Hydroxyethyl Acrylate_X005F_X0016_Sodium…" → "/"). Las palabras que quedan fuera del vocabulario son
  INCI reales (Albizia Julibrissin, Lepidium Sativum, Evodia Rutaecarpa, Spiraea Ulmaria, Clematis
  Vitalba, Lactobionic Acid…). **Categorías: las 90 en Cuidado personal.** "Polyester-7" (2 solares) no
  salta como microplástico: polímero líquido filmógeno, mismo criterio que Polyester-1 y la resina de los
  esmaltes. Regresión: 1 cambio, el SPIRIAL Extreme gana el aviso de aluminio.
- Scripts: `svr/parse.py`, `svr/build.py`, `svr/obf.py` (scratchpad).

### 2026-09-30 · Cetaphil (Galderma) — marca nueva pedida por una usuaria — abierta (versión 2026-09-30a): 13 productos, 17 códigos
Una usuaria buscó Cetaphil a mano en la app y solo la encontró en Open Beauty Facts: demanda real.
- **Web oficial: `cetaphil.es`** (Galderma, Salesforce Commerce Cloud). **Publica el INCI completo por
  producto** (bloque "Ingredientes" de la ficha, terminado en el código de fórmula de Galderma,
  "FIL.1765.V00"). Toda la gama española son **16 fichas** (sitemap de producto + las 25 categorías +
  la búsqueda interna `Search-ShowAjax`; no hay más).
- **Trampa: el "código" de la web no es siempre un EAN.** El identificador de producto se parece a un
  EAN pero es interno en muchas fichas: 3499320014046/47/48/49 y 3499320013900 tienen el dígito de
  control mal; las variantes de tamaño son "3499320014046-1", "-2"; el Loción Ultra Hidratante y la
  Crema Espuma Limpiadora comparten "3499320014045". Solo se usa un identificador de la web como código
  cuando **otra fuente confirma que es el EAN de ese producto** (Open Beauty Facts o dosfarma con el
  mismo código): Crema Hidratante 453 g 3499320013901 (OBF España) y 85 g 3499320013918 (OBF Suiza),
  Hidratante Facial de Día 3499320009867, PRO Redness Control Hidratante SPF 30 3499320009942 y Espuma
  3499320009928 (también OBF Polonia), PRO Oil Control Espuma 3499320009249, Pan Dermatológico
  3499320009546 y Exfoliante Facial Suave 5020465201496 (dosfarma).
- **El resto de códigos, de dosfarma** (farmacia online española; EAN y "Composición" en cada ficha),
  **solo si su lista es idéntica a la oficial y lleva el mismo código de fórmula FIL**: Crema Hidratante
  453 g 3499320014137 (FIL.1765), Loción Hidratante 237 y 470 ml 3499320015639 y 3499320014069
  (FIL.1745), Loción Limpiadora 473 ml 3499320014113 (FIL.1747), Gel Limpiador Facial 236 y 473 ml
  3499320015660 y 3499320015875 (FIL.1744), SA Limpiador Exfoliante Suave 3499320018876 (FIL.1904) y SA
  Loción Hidratante Exfoliante Suave 3499320018869 (FIL.1905).
- **Nombre sin tamaño y sin "Cetaphil"** (como en el resto de marcas): "Crema Hidratante", "PRO Oil
  Control Espuma Limpiadora"…; tamaños de la misma fórmula juntos. No hay sets en la web; los "packs" de
  dosfarma (códigos internos `21000…`) fuera.
- **Fuera**: Loción Ultra Hidratante y Crema Espuma Limpiadora (**la web les pone la lista de la Loción
  Hidratante**, FIL.1745: copia; sus listas de dosfarma son fuente única); Crema Hidratante Facial Diaria
  SPF30 (la web no da lista); Crema Noche 3499320008006 (no está en la web); Loción Limpiadora 236 ml de
  dosfarma 3499320018654 (**fórmula antigua con parabenos**: butyl-, methyl- y propylparaben) y Crema
  Hidratante 100 g 3499320014106 (otra fórmula); PRO Oil Control Hidratante 8430351001197 de dosfarma
  (lista distinta de la oficial); 3499320013888/013895 de la web (dígito de control correcto pero sin
  ninguna confirmación: con identificadores internos alrededor, un dígito correcto puede ser casualidad).
- **Reformulaciones con el mismo código** (va la lista de la web, regla 2): Pan Dermatológico
  3499320009546 (dosfarma aún da la anterior, con Pentasodium Pentetate y Tetrasodium Etidronate; la
  web, Sodium Gluconate y Tetrasodium Glutamate Diacetate) y PRO Redness Control Espuma 3499320009928
  (dosfarma pone Isopropyl Alcohol donde la web pone Propylene Glycol).
- **Contraste con Open Beauty Facts** (mismo código): 4 de los 17 están en OBF. Crema Hidratante
  3499320013901 (España): la lista transcrita está incompleta (acaba en el 14.º ingrediente), pero los 13
  primeros son los mismos y en el mismo orden. 3499320013918 y 3499320009928: sin lista. **Gel Limpiador Facial 473 ml 3499320015875**
  (etiqueta de Países Bajos): lleva **Phenoxyethanol y Limonene**, que no están en la web ni en dosfarma
  (misma fórmula FIL.1744 en las dos); es otra versión del envase. Se deja la oficial española; con la
  holandesa la app daría además el aviso de fenoxietanol.
- **Revisión FP/FN** (`revisa.mjs cetaphil`): sin falsos positivos (fenoxietanol 6, fragancia 5,
  propilenglicol 2, BHT 2, D5 en el Hidratante Facial de Día, octocrileno y octisalato en el PRO Oil
  Control SPF 30, microplásticos por su Polymethyl Methacrylate, tensioactivo etoxilado por Disodium
  Laureth Sulfosuccinate; "Embarazo" en las dos SA por el ácido salicílico). Sin falsos negativos (el
  siloxano "Cetyl Diglyceryl Tris(trimethylsiloxy)silylethyl Dimethicone" no es D4/D5/D6). Regresión
  sobre las 4.636 fichas anteriores: 0 cambios.
- **Decisión para Mariana**: el PRO Oil Control Hidratante SPF 30 entra con **3499320009218, que solo da
  la web** (sin confirmación en OBF ni dosfarma). Se ha aceptado porque todos los demás identificadores
  "ES_…" de la web (5 de 5) resultaron EAN reales. Si prefieres el criterio estricto, se quita (es un
  código). **Resuelto 2026-09-30: Mariana responde "Ok", se queda.**
- Scripts y datos: `ct/` en el scratchpad (`ct/off.json` listas oficiales, `ct/dos.json` dosfarma,
  `ct/variants.json` variantes de la web).

### 2026-09-29 · 2 códigos nuevos en "Buscados" (y uno repetido ya resuelto) — resuelto el 2026-09-29 (versión 2026-09-29a)
De la pestaña "Buscados" de la app, foto de Mariana del 29-09. Tres códigos con un escaneo cada
uno, dígito de control válido en los tres, ninguno en el catálogo. La sesión que escribe esto no
tiene salida a internet: **identificación solo por prefijo GS1, sin confirmar en ninguna base.**
Verificar producto a producto (Open Beauty/Food/Products Facts, buscador con el código entre
comillas, tiendas online que publican `gtin13`) antes de nada.

| Código | Pista | Qué hacer |
|---|---|---|
| ~~0711221984627~~ | **Salt & Stone Deodorant Santal & Vetiver 75 g** (marca de EE. UU.). No está en ninguna base Open*Facts; identificado por el prefijo 0711221 (OBF tiene 0711221983866, Salt & Stone, escaneado en Bélgica) y confirmado en la web de la marca: `saltandstone.com/products/natural-deodorant.js` da ese `barcode` a la variante "Santal & Vetiver / 2.6 OZ / 75 G" | **ENTRA, y se abre la marca entera** (35 productos, 40 códigos; ver su apartado). La web publica la lista completa por aroma. Código UPC `0…`: entra por el criterio de Mariana (es el que escanea una usuaria aquí: lo prueba este mismo escaneo) |
| ~~8445984023355~~ | **MET Bronze Drops Gotas Bronceadoras 30 ml**. Mariana lo encontró en INCI Beauty ("MET Gouttes bronzantes"). MET es la marca propia de **You Are The Princess**: todas sus fichas en `youaretheprincess.com` tienen la tienda como propietaria (`vendor`) y el código sale en `/products/met-bronze-drops-gotas-bronceadoras.js` (`barcode` 8445984023355). El mismo prefijo 8445984 lo llevan productos de Beauty Drops (que vende Hola Princesa), probablemente del mismo grupo: por eso la primera identificación, por la serie de números, apuntaba ahí. La lista de INCI Beauty es alfabética y con ingredientes ocultos (no vale), pero la ficha de la marca publica la completa (la misma que da Primor según el buscador; la web de Primor no se deja leer) | **ENTRA, y se abre MET entera** (53 productos, 169 códigos; ver su apartado). Corrige lo apuntado antes en esta fila ("no entra, Beauty Drops") |
| ~~8411582242320~~ | Asevi Vinagre de Limpieza con Detergente Limón 750 ml | **Ya resuelto el 2026-09-18 (abajo): NO entra**, Asevi no publica la lista de ese código. Sigue en la pestaña porque nunca entró y no se borra solo. Mariana lo quita con "Quitar" |

Resueltos los dos el 2026-09-29: Salt & Stone entra (marca entera) y el segundo resultó ser MET, que también
entra (marca entera).

### MET (You Are The Princess) — abierta 2026-09-29 (versión 2026-09-29b): 53 productos, 169 códigos
Marca propia de maquillaje y cuidado de la tienda española You Are The Princess (códigos 8445984…).
- **Fuente única, la web de la marca (Shopify)**: colección `/collections/met` (56 fichas, todas con
  `vendor` "You Are The Princess"); código por variante (tono) en `/products/<handle>.js`; lista en el
  bloque "INGREDIENTES" de la ficha. Una lista por ficha con "May contain" para los tonos, así que
  todos los tonos van juntos: "Hydro Glam Lipstick (tonos Red Wines, Bloody Heart…)".
- **Las listas son transcripciones de la etiqueta con erratas**: guiones de corte de línea
  ("PHENOXYE-THANOL", "HEXAMETHYLINDA- NOPYRAN", que sin arreglar no saltaría como galaxólido), "Cl"/"C1"
  por "CI", "CI 77 491", comas perdidas, letras cambiadas ("SINHETIC", "Seranoa", "Parka Butter",
  "Phenoxythanol", "Trigly Ceride", "Sili A"…). Limpieza (`bq/met_clean.py`, `bq/met_final.py`): los
  cortes se unen solo si la palabra unida existe en el vocabulario del catálogo y los trozos no; erratas
  evidentes a mano; y **validación**: toda palabra de la lista tiene que existir en las ~4.600 fichas del
  catálogo (o ser un INCI real comprobado: Diphenyl, Rosin, Neotame, Tocotrienols, Mauritia Flexuosa,
  Amorphophallus Konjac…). Listas por partes con su nombre ("En Crema: … · En Polvo: …", "Gel: … Pen: …").
- **Fuera**: First Step Primer ("Cyclohexane" en 5.º lugar, casi seguro errata de otro ingrediente, no se
  puede adivinar), I Shine Lipstick ("Caprylic/Capric Tricellitate": no se sabe si es Triglyceride o
  Trimellitate), el set de pinzas.
- **Revisión FP/FN** (`revisa.mjs met`): sin falsos positivos (fenoxietanol 51, propilenglicol 13,
  microplásticos 5 por polietileno y PMMA, galaxólido 2, BHT 2, sulfitos 1 por Sodium Bisulfite).
  Sin falsos negativos: estireno (criterio del 21-09); "4-Butylresorcinol" (1, despigmentante, otra
  sustancia que el resorcinol, sin datos de disrupción). Regresión: 0 cambios en las 4.583 fichas
  anteriores.
- **Beauty Drops**, probablemente del mismo grupo (mismo prefijo), podría curarse igual si alguna de sus tiendas publica
  la lista completa; queda anotado, no hecho.

### Salt & Stone (saltandstone.com) — abierta 2026-09-29 (versión 2026-09-29a): 35 productos, 40 códigos
Marca de EE. UU. (Los Ángeles) que se vende en Europa; pedida por el escaneo 0711221984627 de Buscados.
- **Fuente única, la web de la marca (Shopify)**: el código de cada variante en `/products/<handle>.js`
  (`barcode`, UPC-A de 12 dígitos → EAN-13 con el 0 delante) y la **lista completa por aroma** en el
  modal "Full Ingredients" de la ficha (una sección por aroma: SANTAL & VETIVER, BERGAMOT & HINOKI…).
  El aroma de cada variante es la primera parte de su título ("Santal & Vetiver / 2.6 OZ / 75 G").
- **Códigos `0…`**: excepción a la regla 3 por el criterio de Mariana (solo códigos que se escanean
  aquí): la marca usa el mismo UPC en todo el mundo; lo prueban el escaneo de Buscados (España) y
  0711221983866 en OBF escaneado en Bélgica.
- **Entran** (10 fichas de producto): desodorante (6 aromas), desodorante en gel (2), gel de ducha (6),
  loción corporal (5 aromas; 450 ml y 100 ml del mismo aroma juntos), crema corporal (3), bruma corporal
  (5), aceite corporal (2), crema de manos (5) y el limpiador facial Spirulina & Yuzu. Nombre: tipo en
  castellano + aroma (nombre de marca) + tamaño.
- **Fuera**: todos los sets, dúos, tríos, colecciones y minis sin modal propio (los minis tienen su
  código pero la web no les pone lista), velas, tarjetas regalo, muestras y el eau de parfum (sin
  lista); el **gel de ducha en recarga de 946 ml** (4 aromas con una sola lista, que es la del Bergamot
  & Hinoki: lista mal atribuida); desodorante Ambrette & Pear 0850082483228 (sin sección de lista para
  ese aroma); bruma y recarga Neroli & Basil (variante sin código).
- **Revisión FP/FN** (`revisa.mjs saltandstone`): sin falsos positivos (Propylene Glycol Dibenzoate
  de las cremas no salta; el propilenglicol que salta es el de los desodorantes en gel); fragancia en
  34, benzoato de bencilo en 20, fenoxietanol en 15, eugenol en 9. Sin falsos negativos ("Tris
  (tetramethylhydroxypiperidinol) Citrate", 5 fichas: estabilizante UV del envase, ya visto en
  essence, sin datos de disrupción). Regresión con el products.js del build 99 (carga perezosa del
  catálogo): 0 cambios en las 4.548 fichas anteriores.
- Scripts: `bq/ss_build.py`; datos en `bq/ss/` (.js) y `bq/ssh/` (fichas).

### Caudalie (es.caudalie.com) — abierta 2026-09-25 (versión 2026-09-25l): 74 productos, 77 códigos (de 127 URL)
Pedido de Mariana tras su escaneo de la Crema Sorbete. Fuente única: la web española de la marca.
- **Cómo se saca**: URL de producto del sitemap (`/sitemap.xml`, 112) más las enlazadas desde las
  255 páginas de categoría: 127. En cada ficha, el JSON-LD `Product` trae `gtin13` y la propiedad
  "Lista completa de ingredientes". Las fichas con varios formatos (tamaño, recarga) solo publican un
  código por página, pero la lista es la de la página para todos los formatos, así que el código
  sigue atado a su lista; nombre sin tamaño. Recarga con código propio y misma lista (Crema Tisana
  de Noche, Loción Tónica, Aceite Desmaquillante) en la misma entrada. Limpieza: fuera "INGREDIENTS :",
  el código de fórmula "(412/017)" y lo que va detrás (notas de COSMOS/Ecocert, "*ingredientes de la
  agricultura biológica", "PAO"), asteriscos.
- **Fuera**: 34 sets, dúos, tríos, rutinas, cofres, neceser, masajes y tarjetas regalo (los "vir-…"
  llevan además códigos inventados que no son EAN); 5 fichas sin producto; la Leche de Almendras
  400 ml 3522930005629 (la web pone "Isostearate" suelto, palabra cortada: lista no fiable; la de
  200 ml entra). La Crema Sorbete 3522930004387 se queda con la lista del tubo (ver abajo).
- CC Cream Vinocrush: el código es del tono 2 y la lista, la de ese tono. "Tratamiento Lifting Ojos
  (antigua colección)" 3522930002963: la web lo sigue vendiendo con su código y su lista antigua,
  distinta de la del nuevo 3522930005773; entran los dos.
- **Revisión FP/FN**: la "Crema Exfoliante Desincrustante" caía en Hogar por "desincrustante"
  (término de limpieza): añadidos "exfoliant", "peeling", "facial" y "rostro" a los términos que
  marcan cosmética. Regresión: 0 cambios en las 4.475 fichas anteriores. Sin más falsos positivos
  (propilenglicol de verdad en la Gelatina Purificante; el Propylene Glycol Stearate de la CC Cream no
  salta). La 211 salta en 11 (lavandín y lavanda de la gama Vinopure y aguas). Sin falsos negativos.
- **Contraste con etiquetas de Open Beauty Facts** (mismo código): 27 de los 76 códigos están en OBF,
  6 con la lista transcrita. 4 coinciden salvo erratas de quien la tecleó; 2 son etiquetas de otra
  versión: la Mascarilla Instant Detox (etiqueta de Turquía con Petroselinum Crispum Seed Oil y Algin,
  fórmula anterior) y el Gel de Ducha Thé des Vignes (etiqueta francesa "(123/013)" con el Parfum en
  5.º lugar y Disodium Cocoyl Glutamate). Se deja la web; el detector da lo mismo con las dos.

### 2026-09-25 · Caudalie VinoHydra Crema Sorbete Hidratante 60 ml (3522930004387) — escaneo de Mariana en tienda — resuelto (versión 2026-09-25k)
Marca nueva, Caudalie (marca `caudalie`). Fotos de Mariana del tubo (EAN y lista legibles; código
de fórmula "(412/017)", referencia 438D3, CNP 7304378). La web oficial `es.caudalie.com`
(`/p/438/creme-sorbet-hydratante-vinohydra-438.html`) da **ese mismo EAN** (`gtin13`) y el INCI,
también con "(412/017)", pero **no es idéntico al del tubo**: la web pone Parfum en el puesto 13 y
Palmitoyl Grape Seed Extract detrás de Caprylyl Glycol, y añade Linalyl Acetate, Carvone y Mentha
Viridis (Spearmint) Leaf Oil (alérgenos del perfume; parece la etiqueta nueva con los alérgenos que
exige el Reglamento 2023/1545); el tubo de la tienda pone Parfum al final y sin esos tres. **Entra
la lista del tubo** (lo que hay hoy en la estantería; la etiqueta manda). El detector da lo mismo
con las dos (solo "Fragancia no divulgada"). Foto: la trae Open Beauty Facts.
**Ojo para abrir Caudalie entera**: la web da `gtin13` + INCI por ficha (fácil), pero este caso
enseña que su lista puede ir por delante de los envases que hay en tienda.

### 2026-09-24 · Davines OI — dos aportaciones de una usuaria — resuelto (versión 2026-09-24d)
Una usuaria subió a mano, sin código, **OI Shampoo** y **OI Hair Oil** de Davines. Se abre la
marca entera (ver su apartado).
- **OI Shampoo**: su lista es idéntica a la oficial. Códigos 280 ml 8004608247630, 90 ml
  8004608247654, 500 ml 8004608294566.
- **OI Oil**: su lista también es la oficial, **la de la web española**. En la versión
  2026-09-24c se dejó fuera porque world.davines.com e incidecoder daban otra más corta (sin
  la fragancia nueva de la gama: Hexamethylindanopyran, Eucalyptus, Acetyl Cedrene, Camphor…).
  La usuaria (amiga de Mariana) confirmó que la sacó de la web de la marca; es.davines.com,
  uk, it y us dan la larga. **La web internacional iba atrasada**, y eso obligó a rehacer toda
  la marca desde la web española (ver su apartado). Entra con 135 ml 8004608247593 y 50 ml
  8004608247609.

### 2026-09-24 · Haruharu Wonder (Corea) — pedido de una usuaria — resuelto (versión 2026-09-24b)
Una usuaria probó tres productos: escaneó el **Black Rice Bakuchiol Eye Cream 20 ml
(8809532221523)**, que salía en Buscados como "está pero sin ingredientes", y subió a mano,
sin código, el **Centella Phyto & 5 Peptide Concentrate Cream** y el **Black Rice
Probiotics Barrier Essence**. Se abre la marca entera desde su web (ver su apartado). Las dos
listas que subió la usuaria son **idénticas** a las oficiales (quitando las concentraciones en
ppm); el catálogo las trae ahora con código: 8809532221790 y recarga 8809532221943 (crema) y
8809532221967 / 8809532222131 (esencia 120 y 30 ml).

### 2026-09-18 · 8411582242320, escaneo sin nombre — identificado, NO entra (sin lista oficial)
| Código | Producto | Resultado |
|---|---|---|
| 8411582242320 | **Asevi Vinagre de Limpieza con Detergente Limón, pistola 750 ml** (Asevi Home Brands S.L., Xàbia; prefijo 8411582 = Asevi). Identificado por `gtin13` en ladrogueria.com y ancar3.com; la foto de la tienda enseña el frontal ("Multiusos y cristales"), no la lista | **NO entra (regla 2-bis).** Producto de limpieza → método 648/2004. Asevi sí publica listas Anexo VII completas por EAN (`asevicompany.com/fichas/listado_ingredientes/<EAN>.pdf`, 203 fichas), pero **este código no está entre ellas** y ninguna de las 203 es un vinagre; la ficha del producto en la web no trae ingredientes. Sin lista oficial, fuera. Si Asevi la publica algún día, o Mariana manda foto de la etiqueta trasera, se hace la ficha y se abre la marca |

**Asevi como marca**: curada entera el 2026-09-21 desde ese portal (ver su apartado en la lista de marcas).

### 2026-09-17 · Fotos de Mariana: Elvive Total Repair 5 700 ml, Elvive Hidra Hialurónico mascarilla, Neutrogena Clear & Defend — versiones 2026-09-17a/b/c
| Código | Producto | Resultado |
|---|---|---|
| ~~3600523823710~~ | **L'Oréal Paris Elvive Total Repair 5 Champú Reparador 700 ml** (botella eco-diseñada rellenable; EAN y lista legibles en la foto; F.I.L. Z70072368/1) | **ENTRA en L'Oréal Paris como ficha aparte.** La etiqueta lleva 40 ingredientes: los 35 de la ficha del champú de 250 ml (3600521704424) **más cinco componentes del perfume** (Pinene, Carvone, Geranyl Acetate, Tetramethyl Acetyloctahydronaphthalenes, Citrus Limon Peel Oil). Perfume reformulado con otro F.I.L.: lista distinta, entrada distinta (regla 4), sin tocar la del 250 ml |
| ~~3600524030797~~ | **Elvive Hidra Hialurónico Mascarilla Hidratación Intensa 310 ml** (foto de Mariana; F.I.L. Z70069499/2) | **Ya estaba, pero con otra lista: se SUSTITUYE por la de la etiqueta.** La ficha de loreal-paris.es daba la fórmula anterior (Distarch Phosphate, Quaternium-87, Dimethicone, CI 60730, "72H"); el tarro actual ("100h", Stearamidopropyl Dimethylamine, CI 17200/CI 42090, Coco-Betaine, 26 ingredientes) es una reformulación con el mismo EAN: va la vigente (regla 2) |
| ~~3574661332505~~ | **Neutrogena Clear & Defend Exfoliante Facial 150 ml** (tubo UK/nórdico, foto de Mariana; PR-017564) | **ENTRA en Neutrogena.** No está en neutrogena.es; **neutrogena.co.uk** tiene la ficha con el mismo EAN (`data-mm-ids`) y el mismo PR-017564, 22 ingredientes, y coincide con lo legible de la etiqueta (la foto tiene brillos sobre tres nombres). Truco nuevo: la web británica usa el mismo marcado que la española |
| ~~8057587040952~~ | **Philip Martin's Maple Aqua Rinse Mascarilla Hidratante 200 ml** (Philip Martin's srl, Altavilla Vicentina; foto de la etiqueta de Mariana, EAN y lista legibles) | **ENTRA como marca nueva Philip Martin's** (versión 2026-09-17c) con los 19 ingredientes de la etiqueta. philipmartins.it (Wix) no publica el INCI completo, solo los activos, y remite al envase; el EAN sí aparece en el HTML de la ficha hermana Maple Aqua Wash |

### 2026-09-25 · Segunda cola de marcas + revisión de falsos positivos y negativos por marca

**Regla nueva para TODAS las marcas a partir de ahora:** al cerrar una marca, pasar el detector
de la app por sus fichas y revisar (1) **falsos positivos**: reglas que saltan por un nombre
dentro de otro nombre (el patrón Toluene-2,5-Diamine / Phenylethyl Resorcinol / Polyester-1 /
Methyl Nonyl Ketone), por una categoría equivocada o por un alias demasiado corto; (2) **falsos
negativos**: sustancias con evidencia de disrupción endocrina que estén en las fichas y ninguna
regla reconozca (nombres INCI que faltan como alias, como pasó con Hexamethylindanopyran).
Cada corrección se aplica en la app con la regresión del catálogo entero (cero cambios no
intencionados) y se anota aquí; las decisiones de criterio (riesgo, entra o no) se dejan
escritas para Mariana, como las cuatro de Asevi.

**Orden de la cola** (después de lo pendiente de Buscados y de los huecos de Datos):

1. ~~**Endocare** y **ampliar Heliocare** (Cantabria Labs, mismo portal que Biretix).
   **Ampliar Head & Shoulders** (P&G, mismo circuito que Pantene).~~ — **hecho el 2026-09-25**:
   Endocare 4 códigos (versión 2026-09-25a); Heliocare y Head & Shoulders sin fuente para
   ampliar. Ver sus apartados.
2. ~~**Higiene íntima y menstrual**: Evax, Tampax, Ausonia, Lactacyd, Chilly.~~ — **hecho el
   2026-09-25** (versión 2026-09-25b): 48 códigos y la ficha 34 ya salta; ver su apartado. Es la categoría
   propia de Nura y la única regla específica (fragancia en compresas/tampones, ficha 34) no
   tiene todavía ningún producto que la dispare. Ojo: compresas y tampones no llevan INCI
   cosmético; curar lo que el fabricante publique (composición, "con perfume"/"sin perfume").
3. ~~**Embarazo y bebé**: Mustela (publica INCI completo), Nenuco, Suavinex.~~ — **hecho el
   2026-09-25** (versión 2026-09-25c): Mustela 58 códigos, Nenuco 3, Suavinex sin fuente.
4. ~~**The Ordinary**~~ — **hecha el 2026-09-25** (versión 2026-09-25j): 26 códigos UPC `0769915…`,
   los mismos que en España (decisión D).
5. **Súper de cada semana**: Babaria, Byphasse, Lactovit, Vaseline; capilar TRESemmé, Gliss,
   Syoss (Unilever y Henkel publican INCI); maquillaje Catrice y Essence (Cosnova publica
   INCI); dental Oral-B y Lacer; limpieza Bosque Verde y KH-7 (método 648/2004, como Asevi).
   — **Catrice y Essence hechas el 2026-09-25** (versión 2026-09-25e): 677 + 740 códigos; ver
   su apartado. Siguen Babaria, Byphasse, Lactovit, Vaseline, TRESemmé, Gliss, Syoss, Oral-B,
   Lacer, Bosque Verde y KH-7. **Vaseline, TRESemmé y Gliss hechas** (versión 2026-09-25f:
   29 + 18 + 29 códigos); Syoss sin fuente válida. **Oral-B y Lacer hechas** (versión 2026-09-25g: 7 + 68).
   **KH-7 y Bosque Verde hechas** (versión 2026-09-25h: 10 + 16).
   **Babaria, Byphasse y Lactovit hechas** (versión 2026-09-25i: 139 + 9 + 22). **Cola 5 cerrada.**
6. **Deliplus** sigue siendo el hueco más grande (16 fichas): ampliar desde la etiqueta cuando
   Mariana pueda ir a un Mercadona; Bosque Verde en el mismo paseo.

#### Registro de la revisión de falsos positivos y negativos (herramientas y cambios)
Herramientas (scratchpad): `revisa.mjs <marca>` lista, por cada aviso, **qué ingrediente de la
ficha lo dispara** (para ver nombres dentro de otros nombres) y qué ingredientes de una **lista
de vigilancia** de posibles disruptores (listas SCCS/UE, ECHA, TEDX) no reconoce ninguna regla;
`reg.mjs` + `regdiff.py` sacan los avisos de las ~2.900 fichas con la categoría que pone la app
y comparan antes/después de cada cambio (disruptores, "otros" y "otros riesgos").

- **2026-09-25 · Ésteres de propilenglicol y acetatos de (iso)eugenilo** (visto al revisar
  Davines). "Propylene Glycol Dicaprylate/Dicaprate" y "Propylene Glycol Stearate" son ésteres,
  no el propilenglicol humectante de la ficha 38; "Eugenyl Acetate" e "Isoeugenyl Acetate"
  saltaban como Eugenol (207) e Isoeugenol (206) por la tolerancia a erratas. Añadidos a
  `excluyeSi` (38: 17 ésteres de PG; 206 y 207: los acetatos). Regresión: **46 fichas pierden
  un aviso falso (38 ×28, 206 ×14, 207 ×4), ninguna pierde uno verdadero** (comprobado ficha a
  ficha: ninguna de las 46 lleva el propilenglicol, eugenol o isoeugenol sueltos), ningún otro
  cambio.
- **2026-09-25 · Ficha 34 (fragancia en compresas/tampones) sin disparador.** Falso negativo de
  diseño: ver "Higiene íntima y menstrual". Regresión: 0 cambios en las fichas existentes.
- **2026-09-25 · Falso negativo con decisión pendiente: polietileno** (98 cosméticos). Ver la
  decisión B en "Higiene íntima y menstrual".
- **2026-09-25 · Microplásticos: nylon y acrílicos en polvo (decisión de Mariana: "sí al nylon").**
  La 191 pasa a llamarse "Microplásticos (poliéster, polipropileno, polietileno, nylon…)" y reconoce
  además Nylon-12, Nylon-6, Nylon-66, Nylon-6/12, Nylon-611 (también dentro de "Nylon-611/Dimethicone
  Copolymer"), Polymethyl Methacrylate, Methyl Methacrylate Crosspolymer y las microesferas
  Acrylonitrile/Methyl Methacrylate/Vinylidene Chloride Copolymer (partículas sólidas, también
  microplástico para la UE 2023/2055). **No** los poliuretanos de las máscaras (película, no
  partícula; mismo criterio que la resina de los esmaltes UV Gel). Regresión sobre las 4.474 fichas:
  **95 ganan la 191, todas por esos nombres** (NYX 19, L'Oréal Paris 18, Avène 8, LRP 7, Garnier y
  Maybelline 6, Babaria 5, Bioderma e ISDIN 4, Ducray, Eucerin, Sesderma y SkinCeuticals 3, Vichy 2,
  Endocare, Haruharu, Heliocare y Neutrogena 1; las otras ~34 fichas con nylon ya lo tenían por el
  polietileno); ningún otro cambio.
- **2026-09-25 · Decisiones E y F de Mariana: fuera.** Flúor de las pastas de dientes y
  Benzophenone-12 de las velas: no hay pruebas de disrupción endocrina a esas exposiciones (el flúor,
  estudios de agua muy fluorada, no de pasta; la BP-12, casi sin datos y sin actividad clara), así que
  no llevan aviso. No volver a proponerlos salvo evidencia nueva.
- **2026-09-25 · KH-7 y Bosque Verde: categoría y un nombre dentro de otro.** (1) 9 fichas de
  limpieza caían en Cuidado personal porque la app no conocía "multisuperficie", "limpiador de
  cocinas"/"cocinas limpiador", "limpia mopas", "limpiador de muebles", "disuelve manchas" ni
  "vela perfumada/aromática"; añadidos a los términos inequívocos de Hogar, junto con las dos
  marcas (`bosque verde`, `kh-7`), que solo hacen limpieza. (2) "Naftaleno 2-etoxi-"
  (2-etoxinaftaleno, nerolina, un componente de perfume) saltaba como Naftaleno (IARC 2B): añadidos
  el etoxi- y el metoxinaftaleno a su `excluyeSi` ("Naphthalene" suelto sigue saltando, probado).
  Regresión: **10 cambios, todos en las 24 fichas nuevas de KH-7 y Bosque Verde** (9 pasan a Hogar,
  con lo que 4 ganan el aviso de alcoholes etoxilados, que es solo de Hogar; la vela Neroli pierde el
  falso Naftaleno); ninguna ficha de otra marca cambia.
- **2026-09-25 · Decisiones B y C de Mariana aplicadas.** (B) La ficha 191 pasa a llamarse
  "Microplásticos (poliéster / polipropileno / polietileno)" y reconoce además polyethylene,
  polietileno, polyethylene terephthalate (PET, purpurina), polyolefin(s) y poliolefina(s);
  "Polyethylene Glycol", "polietilenglicol" y "Polyethylene Oxide" (solubles, no son plástico
  sólido) van a `excluyeSi`. (C) Ficha nueva **211 "Aceites esenciales de lavanda y árbol del
  té"**, riesgo Emergente, solo coincidencia exacta con los nombres de los aceites (Lavandula
  angustifolia/officinalis/hybrida oil con y sin el nombre común, "Lavandula Oil/Extract",
  lavender/lavandin oil, Melaleuca alternifolia (tea tree) leaf oil, tea tree oil y sus nombres en
  castellano). No saltan los extractos ni el agua floral (lo decidido fueron los aceites), ni
  Salvia lavandulifolia ni Melaleuca viridiflora (niaulí). Regresión sobre las 4.261 fichas: **188
  cambian y las 188 son las previstas**: 147 ganan la 191 (polyethylene 128, PET 15, oxidized
  polyethylene 9, poliolefinas 2; NYX 62, Catrice 24, L'Oréal Paris 16, essie y Maybelline 10,
  Avène 8, Vaseline 4, A-Derma 3, Asevi, Klorane y LRP 2, Dove, Ducray, Evax y Garnier 1 — Evax
  Liberty por "poliolefinas") y 41 ganan la 211 (Davines 12, Nivea 7, Cosmia 5, Cocunat y
  Haruharu 4, Asevi, Catrice y L'Oréal Paris 2, Deliplus, Freshly y SkinCeuticals 1). Ningún
  otro cambio, ninguna ficha pierde avisos. **Pendiente de criterio (siguiendo el principio de
  Mariana, "si es microplástico, que figure"):** otros polímeros sólidos que la restricción UE
  2023/2055 también cuenta como microplásticos, sobre todo **Nylon-12/Nylon-6** y **Polymethyl
  Methacrylate** (maquillaje) y los poliuretanos en polvo; no se han añadido sin preguntar.
  Números en el catálogo: Nylon-12 79, Methyl Methacrylate Crosspolymer 26, Nylon-611 15,
  Polymethyl Methacrylate 12, Polyurethane-11/-35 y otros ~30, Nylon-6 3.
- **2026-09-25 · Catrice y Essence: dos nombres dentro de otro nombre.** "Propylene Glycol
  Dibenzoate" (7 fichas de essence) saltaba como Propilenglicol (38): es un éster, mismo criterio
  que los 17 ésteres de arriba. "Phosphoric Acid Polyester" (15 esmaltes UV Gel de essence)
  saltaba como Microplásticos (191) por la palabra "polyester": es una resina líquida del esmalte
  de gel que se cura en película, no una fibra ni una partícula; mismo caso que "poliéster
  modificado". Añadidos a `excluyeSi` de la 38 y de la 191. Regresión sobre las 4.153 fichas:
  **22 cambian (38 ×7, 191 ×15), todas por estas dos frases; ninguna lleva además propilenglicol
  o poliéster sueltos** ("Aliphatic Polyesterurethane Acrylate" de los mismos esmaltes ya no
  saltaba); ningún otro cambio.

### 2026-09-23 · Cola de marcas para la campaña de Instagram (decisión de Mariana)

Mariana está haciendo publicidad y quiere que el **primer escaneo** de quien llega acierte.
Orden, después de lo pendiente de Buscados:

1. ~~**Pantene, Head & Shoulders y Herbal Essences** (P&G)~~ — **hechas el 2026-09-23**
   (versión 2026-09-23b): 18 + 6 + 9 códigos, más Aussie (10) de la misma fuente. No fue
   por info-pg.com (solo detergentes) sino por haircode.es, la web capilar oficial de P&G
   España, que lleva EAN e INCI en cada ficha. Ver su apartado.
2. ~~**Freshly Cosmetics y Cocunat.**~~ — **hechas el 2026-09-23** (versión 2026-09-23c):
   Freshly 11 códigos (la web da INCI pero no EAN; EAN por Douglas, emparejado por lista) y
   Cocunat 39 (el HTML no lleva INCI; sale de la API de la marca con `gtin`). Ver sus apartados.
3. ~~**Heliocare**~~ — **hecha el 2026-09-23**: solo 5 códigos con dos fuentes idénticas;
   Cantabria Labs no publica INCI y las fuentes reflejan reformulaciones. Ver su apartado.
4. Cuando Mariana pueda ir a un Mercadona con el móvil: **ampliar Deliplus** desde la
   etiqueta (hoy 16 fichas; es el hueco más grande del catálogo).

### 2026-09-23 · Biretix (Cantabria Labs) — marca nueva, aportación de una usuaria — resuelto el 2026-09-23 (versión 2026-09-23a)

**Resultado: el código NO es el spray, es el Cleanser.** Open Beauty Facts tiene una foto de la
etiqueta trasera de 8436574361599 (subida por una usuaria, lote 10/2024) con el EAN impreso y
el nombre "Biretix Cleanser Gel Limpiador Purificante 200 ml"; Douglas y SkinLovers dan el
mismo EAN para el Cleanser 200 ml. La lista que pegó la usuaria es la del **Tri-Active Gel**
(idéntica a incidecoder y SkinLovers, con Polyquaternium-10; la del spray lleva Heptyl
Glucoside en su lugar). Es decir: código de un producto, lista de otro. **La aportación manual
aprobada con esa lista está mal para ese código**: al importar Biretix desde la app, la ficha
del catálogo la sobreescribe (la importación por marca hace merge sobre `ingredientesTexto`).
Entra con la lista de la etiqueta. Biretix abierta como marca: ver su apartado.


| Código | Pista | Qué hacer |
|---|---|---|
| 8436574361599 | "Biretix" · prefijo **8436574 = Cantabria Labs** (Industrial Farmacéutica Cantabria). Lista pegada por una usuaria desde una web, con traducciones y porcentajes: Alcohol Denat. 2º, Glycolic Acid 15 %, Niacinamide 5 %, Salicylic Acid 2 %, Retinol + Hydroxypinacolone Retinoate (RetinSphere), Oligopeptide-10 (BIOPEP-15), Boswellia, BHT y BHA | Por el alcohol en 2ª posición y el trío glicólico/salicílico/RetinSphere, casi seguro **Biretix Tri-Active Spray anti-imperfecciones** (formato cuerpo/espalda). Verificar en biretix.com / cantabrialabs.es, confirmar nombre y formato con el EAN, y **abrir Biretix como marca**: la gama es corta (Duo, Tri-Active gel y spray, Cleanser, Hydra, Mask, Isorepair) y Cantabria Labs publica el INCI completo. Mariana aprueba mientras tanto la aportación con la lista limpia |

Lista limpia (sin traducciones ni porcentajes, para comparar con la oficial): Aqua, Alcohol
Denat., Glycolic Acid, Niacinamide, Propylene Glycol, Salicylic Acid, Ammonium Hydroxide,
Polyquaternium-10, Retinol, Hydroxypinacolone Retinoate, Oligopeptide-10, Oryza Sativa Bran
Extract, Boswellia Serrata Extract, Honey Extract, Butylene Glycol, Ethylhexylglycerin,
Tetrasodium EDTA, Pentylene Glycol, Palmitoyl Hydroxypropyltrimonium Amylopectin/Glycerin
Crosspolymer, Dimethyl Isosorbide, 1,2-Hexanediol, Polysorbate 20, Caprylyl Glycol,
Hydrogenated Lecithin, BHT, BHA.

### 2026-09-21 · Decisiones de criterio sobre las cuatro sustancias de Asevi (para aplicar en la app)

Decididas con los números del catálogo entero (2.355 fichas): DDAC 24 fichas de Hogar y
0 de cosmética · TBHQ 4 y 0 · TBOEP 1 y 0 · alcoholes -eth sin laureth **81 de Hogar y 340
de cosmética**. Tres entran como disruptor Emergente; la cuarta va a "otros" y solo Hogar.

**a) DDAC → ya existe: ficha 198. No crear otra. Solo le falta el alias INCI.**
Asevi escribe `Didecyldimonium Chloride` y la 198 solo conocía `didecyldimethylammonium
chloride`. Sustituir estos campos en la 198 (riesgo Emergente se queda):
- aliases: `Didecyldimonium Chloride, didecyldimethylammonium chloride, didecyl dimethyl ammonium chloride, DDAC, cloruro de didecildimetilamonio`
- dondeSeEncuentra: `Desinfectantes de superficies y sanitarios, suavizantes y perfumadores de ropa con efecto higienizante, toallitas y limpiadores antibacterianos.`
- mecanismo: `Amonio cuaternario ('quat'), de la misma familia que el cloruro de benzalconio. La señal viene de estudios en ratón con una mezcla de los dos (ADBAC + DDAC): menos camadas, menos ovulación y menos espermatozoides. En rata, un estudio de varias generaciones no vio efecto hasta dosis muy altas. No está claro cuánto de ese efecto es del DDAC solo, ni si ocurre con la exposición doméstica normal.`
- evidencia: `Melin et al. 2014 y 2016 (ratón, mezcla ADBAC+DDAC); estudio multigeneracional en rata sin efecto hasta 1500 ppm. Sin clasificación como disruptor endocrino en ECHA; en la UE está regulado como biocida.`
- alternativa: `Para limpieza diaria, jabón o detergente y agua. Reservar los desinfectantes con 'quats' para cuando haga falta desinfectar de verdad, y ventilar y aclarar después.`
Comprobación: 24 fichas de Hogar (Asevi + Sanytol), 0 de cosmética.

**b) TBHQ → disruptor, Emergente. Ficha nueva.**
- nombre: `TBHQ (terc-butilhidroquinona)` · categoria: `Hogar` (sin soloCategoria: también E319 en alimentación y en labiales)
- aliases: `tert-Butylhydroquinone, TBHQ, E319, t-butylhydroquinone, tertiary butylhydroquinone, mono-tert-butylhydroquinone` · cas: `1948-33-0` · riesgo: `Emergente`
- dondeSeEncuentra: `Antioxidante sintético: detergentes, fregasuelos y quitamanchas (evita que las grasas y perfumes se oxiden); en alimentación como E319 en aceites, snacks y grasas; en algunos labiales y bálsamos.`
- mecanismo: `En cribados de células (ToxCast) muestra una actividad hormonal muy débil, estrogénica y androgénica, y en células de mama reduce el receptor de estrógenos en presencia de estradiol. No hay estudios en animales que confirmen un efecto hormonal. Es una señal de laboratorio, no una evidencia de daño.`
- evidencia: `Cribados ToxCast/Tox21 (in vitro); estudios en células MCF-7 y T-47D. EFSA (E319) no señala preocupación endocrina; ingesta diaria admisible de 0,7 mg/kg.`
- alternativa: `Productos con antioxidantes naturales declarados: tocoferol (vitamina E), extracto de romero.` · fuente: `ToxCast · EFSA (E319)`
Comprobación: 4 fichas de Asevi, 0 de cosmética.

**c) TBOEP → disruptor, Emergente. Ficha nueva** (misma familia que TPHP 79 y TCEP 132; dejarlo fuera rompe la coherencia, y es de los organofosforados más detectados en polvo doméstico).
- nombre: `Fosfato de tris(2-butoxietilo) (TBOEP)` · categoria: `Hogar`
- aliases: `Tris(2-butoxyethyl) phosphate, TBOEP, TBEP, Tributoxyethyl phosphate, tris(2-butoxyethyl)phosphate` · cas: `78-51-3` · riesgo: `Emergente`
- dondeSeEncuentra: `Abrillantadores y ceras de suelos, plásticos flexibles (PVC), algunas espumas. Se acumula en el polvo de casa.`
- mecanismo: `Organofosforado usado como plastificante y retardante de llama. En pez cebra y en ensayos celulares altera las hormonas tiroideas y el desarrollo temprano. En mamíferos los datos son escasos y no permiten sacar conclusiones.`
- evidencia: `Estudios en pez cebra y ensayos in vitro; biomonitoreo en polvo doméstico y orina (uno de los organofosforados más detectados). Sin clasificación como disruptor endocrino en ECHA.`
- alternativa: `Abrillantadores sin fosfatos orgánicos; limpiar el polvo con paño húmedo y ventilar, que es por donde entra la mayor parte de la exposición.` · fuente: `Estudios en pez cebra · biomonitoreo`
Comprobación: 1 ficha (el abrillantador), 0 de cosmética.

**d) Alcoholes etoxilados -eth → NO entra en disruptores. Entra en OTROS_INGREDIENTES, solo Hogar.**
Ampliar la 192 marcaría 340 fichas más de cosmética (14% del catálogo) por una preocupación que
no es endocrina (1,4-dioxano, IARC 2B) y que en cosmética está controlada; ceteareth-20 va al
1-3% como emulsionante. En un detergente, en cambio, el Pareth/Trideceth es el tensioactivo
principal. "Otros a tener en cuenta" no puntúa: coherencia sin inflar el IEH. La 192 (laureth)
se queda como está.
- nombre: `Alcoholes etoxilados (pareth, trideceth, deceth…)` · soloCategoria: `Hogar`
- aliases: `pareth, trideceth, deceth, undeceth, oleth, ceteareth, steareth, ceteth, alcohols ethoxylated, alcohol ethoxylate, alcoholes etoxilados`
- nota: `Tensioactivos fabricados por etoxilación, que puede dejar trazas de 1,4-dioxano (posible cancerígeno, IARC 2B) que no aparecen en la etiqueta. No es un disruptor endocrino y no cuenta para tu índice; se lista porque en un detergente son el ingrediente principal. El laureth, el más estudiado, sigue en su propia ficha.`
Comprobación: ~81 fichas de Asevi en "otros"; la cosmética no cambia ni un aviso.

**Descartados, de acuerdo:** OTNE, metanol, 2-butoxietanol, xileno, DBNPA, IPBC.

Al aplicar: barrer el catálogo entero y confirmar los cuatro números de comprobación. Cero
cambios en cosmética salvo los indicados.

**Aplicado el 2026-09-21** (app, rama claude/redesign-v2-wqk1cj). Barrido de las 2.355 fichas
con la categoría que asigna la app: DDAC **24 de Hogar (20 Asevi + 4 Sanytol) y 0 de cosmética** ·
TBHQ **4 y 0** · TBOEP **1 y 0** · alcoholes -eth en "otros" **90 de Hogar y 0 de cosmética**
(81 con nombre INCI -eth y 9 que Asevi escribe "Alcohol graso etoxilado", incluido como alias;
sin ese alias son los 81 previstos). Ninguna ficha de cosmética cambia un solo aviso de
disruptor. De paso se vio que tres cosméticos caían en Hogar por una palabra del nombre
(pintalabios NYX tono "Laundry Day", stick Maybelline "Multiusos", coloración L'Oréal "sin
amoniaco"): corregido en `guessCategoria` (maquillaje, labiales y tintes no cuentan como
limpieza); la coloración pasa a mostrar su nota de sulfitos como alérgeno de contacto, que
es lo correcto. Hace falta build para que llegue a las usuarias.

### 2026-09-16 · Huecos de marcas que YA tenemos + dos patrones nuevos

Salen del panel de datos de la app (recuento de rutinas + escaneos en vacío), ya
cruzado con las aportaciones aprobadas a mano: lo que Mariana ya resolvió por
nombre (crema de pies de Cien, sérum de camomila Deliplus) NO está aquí.
Identificación **solo por prefijo GS1 y por lo que ya hay en el catálogo**; esta
sesión no tiene salida a internet: verificar producto a producto.

**Primero los tres huecos de marcas hechas.** No son marcas nuevas: son fichas o
códigos que faltan dentro de marcas ya curadas. Es lo más barato de la lista.

| Código | Pista | Qué hacer |
|---|---|---|
| 8718951735163 | "Saner zero" (mal leído) · prefijo **8718951 = Colgate-Palmolive**, el de los 14 códigos de Sanex | **Sanex Zero%.** Ya está curado el *Desodorante roll-on Zero% sin aluminio* (8718951246874). Esto es otro formato de la gama: gel de ducha Zero% o el desodorante en otro tamaño/variante. Si el INCI coincide con una ficha que ya tenemos, es añadir el código; si no, ficha nueva |
| 3574661177229 | "intense repair" · prefijo **3574661 = Neutrogena** | **Fórmula Noruega Reparación Intensa** en envase en inglés. Ya hay tres fichas de la gama: Bálsamo Cica (3574661032436), Crema de Pies Talones Agrietados (3574661255903), Loción Corporal Cica (3574660533408). Casi seguro es una de ellas en otro formato: identificar cuál y añadir el código |
| 8700216234955 | "Fairy Platinum Quick Wash" · prefijo **8700216 = Fairy** (ya tenemos 8700216460781 y 8700216601146) | **Lavavajillas a MÁQUINA**, gama nueva: las 6 fichas de Fairy son todas a mano. Método de PRODUCTOS DE LIMPIEZA (Reglamento 648/2004 Anexo VII, no hay INCI completo por ley) |

**Patrón 1 · Pastillas de lavavajillas, dos usuarias distintas.** Además del Fairy
Platinum, `8436617752667` "Pastilhas para a máquina de loiça" (prefijo español
8436617, empresa sin identificar, etiqueta en portugués). No tenemos NINGUNA
pastilla de lavavajillas y lo han pedido dos personas por separado. Vale la
pena cubrir el tipo de producto, no solo esos dos códigos.

**Patrón 2 · Productos de un viaje a Francia.** `3560071172015` "Dentifrice
fraîcheur", prefijo **3560071 = Carrefour Francia** (marca blanca). Con el
nettoyant désinfectant y el Elmex son tres de la misma usuaria, que vive en
España/Portugal y los trajo de viaje. Prioridad BAJA: cuando se le acaben,
comprará aquí.

**Patrón 3 · Suplementos deportivos, sin código.** "Prozis peanut butter" (2
personas) y "My protein vegan unflavoured" (2). Los escribieron a mano, así que
no hay EAN. Las reglas de ingredientes ya cubren nutrición deportiva; lo que
falta son los productos. Prozis y Myprotein publican la lista completa en su
web. Decisión de Mariana si se abren como marca; apuntado como demanda.

**Erborian · Super BB Concealer (aportación manual, sin código).** Una usuaria
subió el INCI completo desde el tubo (formato L'Occitane, con guiones y
`CI 77891/TITANIUM DIOXIDE`) y Mariana lo aprueba por nombre. Falta el EAN:
buscarlo (erborian.com, Sephora, OBF; prefijo francés 3760…) y verificar el INCI
contra la ficha oficial. Si cuadra, abrir **Erborian** como marca con esta ficha
y su código: así el escáner lo encuentra por código y no solo por nombre. El INCI
que subió la usuaria pasa limpio por el detector (sin parabenos, fenoxietanol,
perfume ni siloxanos cíclicos).

**Resultado 2026-09-16 (versión 2026-09-16b): ENTRA, marca nueva Erborian, EAN 8809255788167.**
- El prefijo no es francés: Erborian fabrica en Corea y todos sus códigos son `8809255…`
  (los 8 de OBF también). El EAN lo da **Douglas España** (`/api/v2/products/1171943?fields=FULL`:
  campos `ean`, `ingredients` y `variantCount`); Douglas confirma que es **un solo tono** (10 ml).
- **Todas las webs de Erborian (es, fr, uk, it) están tras DataDome** con desafío interactivo
  que Playwright no pasa; erborian.com internacional responde pero no tiene fichas. Sephora,
  Primor, Druni, Notino, Promofarma, Atida y El Corte Inglés bloquean o no lo listan.
- INCI: Douglas (traducido al español, con guiones, formato L'Occitane) e **incidecoder** (en
  inglés) dan los **mismos 38 ingredientes**; solo cambian dos parejas adyacentes de orden
  (Synthetic Fluorphlogopite/Lauryl PEG-8 Dimethicone y Propanediol/Triethoxycaprylylsilane).
  Se guarda en inglés con el orden de Douglas, que es el del envase. Mariana: compara con la
  aportación de la usuaria; si el tubo da el otro orden, se cambia en un minuto.

~~**Sigue igual:** Cosmia (Alcampo) como marca, por nombre e INCI de alcampo.es,
nunca por el código interno 20525101.~~ — **hecho el 2026-09-25**: 115 códigos (EAN de Alcampo +
composición de auchan.fr); ver su apartado.

**NO curar sin que Mariana lo decida:** `91598271` VICKS VapoRub es un
**medicamento**, no un cosmético (sin INCI, fuera del reglamento cosmético). Está
abierto si Nura analiza medicamentos o los deja fuera.

**Resultado 2026-09-16 (versión 2026-09-16a): 4 entran (2 huecos + 2 marcas nuevas), 1 fuera, 1 sin curar por decisión.**
Identificación por la foto de OBF de cada código y contraste con la web oficial.

| Código | Qué es de verdad | Resultado |
|---|---|---|
| ~~8718951735163~~ | **Sanex Zero% Extra Control roll-on 50 ml** (envase ES/IT/EL/PT, fabricado en Świdnica; etiqueta legible en OBF) | **ENTRA en Sanex como ficha nueva.** No es el Zero% Invisible/Men que ya está (8718951246874): la etiqueta lleva **Ethylhexylglycerin y Zinc Oxide y no lleva Dimethicone**. La ficha de sanex.es "Zero% Extra Control" da Dimethicone y sin Ethylhexylglycerin: **manda la etiqueta del mismo código** (como con Hydro Oil de ISDIN). Nombre: *Desodorante roll-on Zero% Extra Control 50 ml* |
| 3574661177229 | **Neutrogena Intense Repair baume corps réparation intense 300 ml** (tarro francés "maxi format", foto de OBF de 2018) | **FUERA, dos motivos.** (1) **Descatalogado**: neutrogena.fr solo lista ya Réparation Intense CICA Lait y CICA Crème, y el tarro de 2025 con el mismo aspecto (3574661821252, 400 ml) es la Cica Creme con otra fórmula (la de la Loción Cica). (2) La foto de la etiqueta tiene el borde izquierdo cortado: "…tearyl Alcohol" puede ser Stearyl o Cetearyl, y no se adivina (regla 2). No es ninguna de las tres fichas de la gama: es la fórmula anterior a Cica (Paraffinum Liquidum, Petrolatum, Synthetic Beeswax) |
| ~~8700216234955~~ | **Fairy Platinum QuickWash 520 ml, lavavajillas A MANO** (envase griego; la etiqueta dice "líquido para lavar platos" y lleva Lauramine Oxide y sulfatos) | **ENTRA en Fairy.** Corrección a la pista: no es de máquina. P&G tiene **una sola ficha "Platinum - QuickWash"** (a mano, `pa 90108185001`) y el nombre del envase casa con ella: entra por la regla de Fairy. La etiqueta (Anexo VII resumido) es coherente con la ficha: Benzisothiazolinone, Phenoxyethanol, Hexyl Cinnamal, Linalool |
| ~~8436617752667~~ | **Natulim Eco Pastillas Lavavajillas Máquina 6 en 1, 30 pastillas** (Ecollim Holdings, EU Ecolabel; caja ES/PT) | **ENTRA como marca nueva Natulim.** La caja solo da los rangos del Anexo VII, pero **natulim.com publica la lista completa** en la ficha del producto (FAQ "¿Cuáles son los ingredientes?", 23 componentes en orden: carbonato, citrato y percarbonato de sodio, agua, alcoholes grasos etoxilados, TAED, ácido poliepoxisuccínico, copolímero itacónico, sulfato de sodio, alcohol polivinílico, PEG-90, subtilisina, celulosa, caolín, citrato de bismuto, goma de celulosa, dextrina, carbonato de calcio, alfa-amilasa, sulfato de magnesio, tiosulfato de sodio, polietilenglicol, sacarosa). Es el único producto de pastillas de la marca, así que la ficha es de este envase. Se guarda con los nombres en inglés (como Fairy) para que el detector los reconozca |
| ~~3560071172015~~ | **Carrefour Soft Bio Dentífrico Frescor con agua de menta 75 ml** (fabricado en España; COSMOS Organic) | **ENTRA como marca nueva Carrefour.** Mismo EAN con dos etiquetas en OBF: la de 2020 (con fosfatos) y la de **mayo de 2026** (reformulado: Sodium Citrate, Menthol, Mentha Piperita Oil, Anethole, Eucalyptus, Pinene, Beta-Caryophyllene). Reformulación con el mismo código → va la vigente (regla 2). carrefour.fr y carrefour.es están tras Datadome/Cloudflare y no se pueden consultar |
| 91598271 | VICKS VapoRub | **No se cura** hasta que Mariana decida lo de los medicamentos |

Patrón "pastillas de lavavajillas": cubierto por Natulim. Las de Fairy (Platinum All in One y
Platinum Plus) siguen fuera por lo de siempre: P&G tiene dos y tres fichas con nombres casi
iguales para el mismo envase y OPF no permite decidir (ver Fairy).
De paso: OBF tiene con etiqueta legible de 2025 el **Neutrogena Intense Repair Cica Creme cara y
cuerpo 400 ml** (3574661821252, 13 ingredientes, sin perfume), que es la "Réparation Intense CICA
Crème Multi-Usages" francesa. No se ha añadido porque no está en neutrogena.es; si aparece en
Buscados, es un minuto.

### 2026-09-15 · 4 escaneos en vacío — tres son productos comprados en un viaje

De la sección "Escaneos en vacío" del panel: productos que alguien escaneó y se
guardaron sin ingredientes. Los cuatro tienen dígito de control válido y **ninguno
está en el catálogo**. Lo que dicen en conjunto importa más que cada uno por
separado: **tres de los cuatro son de fuera de España** — dos con nombre en
francés y uno con prefijo suizo. **Corrección de Mariana (16-09):** la app solo se
vende en España y Portugal; esa usuaria no vive en Francia, viajó allí y trajo
productos. Son compras puntuales, no demanda que vaya a repetirse: prioridad
BAJA frente a lo que se compra aquí cada semana.

Identificación por prefijo GS1, **sin confirmar en ninguna base** (la sesión que
escribe esto no tiene salida a internet): hay que verificar producto a producto.

| Código | Pista | Qué hacer |
|---|---|---|
| 8718951058446 | "Dentifrice anti-caries" · prefijo **8718951 = Colgate-Palmolive**, el MISMO que los 16 códigos de Colgate y los 11 de Sanex que ya están curados | **EL MÁS BARATO DE TODOS, empezar por aquí.** No es una marca nueva: es un hueco dentro de una marca que ya tenemos. Un dentífrico Colgate de envase francés (probablemente la gama "Protection Caries"). Si su INCI coincide con una ficha que ya tenemos, es añadir un código |
| 7610108024513 | "Elmex" · prefijo **761 = Suiza**. Elmex es de CP GABA, **también del grupo Colgate-Palmolive** | Dentífrico. Marca nueva pero del mismo grupo que lo que ya se cura. Segundo en orden de coste |
| 3045206392976 | "nettoyant desinfectant" · prefijo **30-37 = Francia** | Producto de LIMPIEZA, no cosmética (ver nota de abajo). Si resulta ser Sanytol francés, enlaza con la tarea pendiente del portal REACH de AC Marca. Aplicar el método de PRODUCTOS DE LIMPIEZA (Reglamento 648/2004 Anexo VII), que no da INCI completo |
| 5059883116631 | "Brownie Chocolate Chunk" · prefijo **50 = Reino Unido** | Alimentación. La menos prioritaria: un brownie no es un producto de rutina |

**Además, esto destapó un fallo en la app (ya corregido, pendiente de build):** el
"nettoyant désinfectant" se había clasificado como **Cuidado personal**. La
categoría decide qué reglas de ingredientes se aplican, así que un desinfectante
analizado como cosmético da lecturas equivocadas. Eran dos cosas: el texto se
comparaba **con tildes**, así que "désinfectant" no casaba con "desinfectant", y
no había ni una palabra francesa de limpieza en la lista. De paso se arregló que
"champú suavizante" cayera en Hogar por la palabra "suavizante".

**Resultado 2026-09-15 (versión 2026-09-15a): 2 entran (marca nueva Elmex), 2 fuera.**
Identificación por OBF (los cuatro tienen ficha con foto) y contraste con la web oficial.

| Código | Qué es de verdad | Resultado |
|---|---|---|
| ~~8718951058446~~ | **elmex Anti-Caries Professional, pack 2 × 75 ml** (envase francés/belga; OBF trae la caja y la etiqueta legible). No es un Colgate: el prefijo `8718951` lo comparte todo el grupo (Colgate, Sanex, elmex, Palmolive) | **ENTRA** como **marca nueva Elmex**. La etiqueta (14 ingredientes) es **idéntica, en el mismo orden, a la ficha de elmex.es** "Protección caries Profesional". Ojo: elmex.fr ya publica para el mismo producto una **fórmula 2026** distinta (con Xylitol, Hydrated Silica, Xanthan Gum, sin CI 77891) bajo el EAN del tubo suelto 8718951209923; ese código no se añade hasta ver una etiqueta, porque la lista francesa es la explicativa y no está confirmada completa |
| ~~7610108024513~~ | **elmex Protección Caries 75 ml**, envase suizo (DE/FR/IT; OBF con etiqueta legible, 36 revisiones) | **ENTRA** en Elmex con la lista de la etiqueta (15 ingredientes, con los alérgenos del aroma). La ficha de elmex.fr "Anti-Caries Original" da los mismos 8 primeros pero sin alérgenos: la lista explicativa de la web omite, así que manda la etiqueta |
| 3045206392976 | **Sanytol Nettoyant Désinfectant Salle de Bain anti-calcaire 500 ml** ("Formule Protection", sin lejía, 1,5 % de peróxido de hidrógeno; AC Marca Ideal) | **FUERA (2-bis)**. La etiqueta solo da los rangos del Anexo VII ("< 5 % blanqueantes oxigenados, fosfonatos, tensioactivos no iónicos y anfóteros; desinfectante y perfumes"). De las 49 FIC públicas de sanytol.fr ninguna es esta: las dos con peróxido son "Nettoyant Désinfectant 4 Actions Fresh" (código 33632250, 2018) y "Pistolet Multi-Surfaces Protection 4 Actions Fresh" (33639298/308/299, 2021), otros productos. En el portal REACH de AC Marca hay una entrada "SANYTOL BAÑOS FRESH" (`9433632199-B`) que probablemente es esta fórmula, pero está tras login: enlaza con la decisión pendiente del portal (ver Sanytol) |
| 5059883116631 | **Myprotein Protein Brownie Chocolate Chunk 75 g** (OFF, Reino Unido) | **FUERA**: alimentación, no es producto de rutina. No se cura |

Lo que enseña: el prefijo `8718951` no identifica a Colgate sino a todo Colgate-Palmolive Europa,
así que un `8718951…` desconocido puede ser Sanex, Palmolive, elmex o meridol. Y las webs de
elmex traen la lista, pero por GraphQL (ver el apartado de Elmex).

### 2026-09-15 · Cosmia (Alcampo) — primer pedido salido del recuento de rutinas

| Código | Producto | Resultado |
|---|---|---|
| 20525101 | **"Cosmia", sin más** · 1 persona, en una rutina propia | **NO ENTRA POR CÓDIGO, y no es un fallo de búsqueda.** Es un EAN-8 con dígito de control válido pero **prefijo 2: circulación restringida** (código interno de tienda, no registrado en GS1). Dos consecuencias: (1) no va a estar en OBF, incibeauty, go-upc ni en ninguna base global — no gastar tiempo buscándolo; (2) **no es único**: el mismo número puede ser otro producto en otra cadena, así que curarlo como "Cosmia X" arriesga servir la lista equivocada a quien escanee otra cosa. Además el nombre guardado es solo la marca: no sabemos QUÉ producto es. Sin identificar el producto, no entra (regla 1) |

**Lo que sí hay que hacer con esto:** Cosmia es la marca propia de cosmética de
**Alcampo (Auchan)**, y encaja exactamente con lo ya curado de Deliplus
(Mercadona), Cien (Lidl) y Eroski: marca blanca de súper, barata, muy usada y mal
cubierta por las bases públicas. **Añadir Cosmia a la cola como marca**, curando
por nombre de producto e INCI oficial de alcampo.es, nunca por este código.

Cuando entre la marca, este código seguirá sin resolverse solo: hace falta que
alguien diga qué producto es (foto del envase). Mientras tanto se queda aquí sin
tachar.

### 2026-09-13 · 8 códigos de ISDIN escaneados (LA MEJOR OPORTUNIDAD DE LA LISTA)
Los ocho nuevos son de **ISDIN**: seis con prefijo `8429420` y dos con `8470001`, los dos que
ya usan los 18 códigos que tenemos de la marca. Todos con dígito de control válido.
**No son demanda de usuarias: los escaneó Mariana en una farmacia**, recorriendo el lineal. No
significa que nadie los pida, significa algo distinto y muy útil: son los envases que están
HOY a la venta en España.

**Por qué esto vale más que una marca nueva:** de ISDIN ya tenemos el INCI de 252 fichas
descargado de isdin.com. Lo que nos falta desde el principio es el EAN, porque la marca no lo
publica, y por eso la marca se quedó en 16 productos. **Aquí no hay que buscar ingredientes:
hay que averiguar QUÉ producto es cada código y engancharle la lista que ya tenemos.**

**Resultado 2026-09-13 (versión 2026-09-13d): 7 entran (uno nuevo fotografiado en la farmacia), 1 espera la foto de la etiqueta (Scalp & Hair), 1 sin identificar.**
Identificación: el EAN aparece en la URL o la ficha de varias farmacias online independientes
(farma2go, farmaelglobo, farmacianautic, El Corte Inglés, paratamtam, chachifarma…), y la lista que
esas farmacias publican se comparó ingrediente a ingrediente con la ficha de isdin.com.

| Código | Producto | Resultado |
|---|---|---|
| ~~8429420285019~~ | **Eryfotona Night Ultra Fluid 50 ml** | **ENTRA**: la lista de farmaelglobo (30 ingredientes) es idéntica a la de isdin.com |
| ~~8429420291263~~ | **Fotoprotector Fusion Water MAGIC by Alcaraz SPF 50** | **ENTRA**: la lista de farmacianautic (32) es idéntica a la ficha "by Alcaraz" de isdin.com (con Sodium Hyaluronate y Porphyridium), que difiere de la Fusion Water MAGIC normal (30) y del resto de variantes. La pista de la tabla era otra: no es la serie del Invisible Stick |
| ~~8429420329867~~ | **Fotoprotector Facial Mist SPF 50 100 ml** | **ENTRA**: isdin.com solo tiene la ficha de 50 ml; la lista francesa de mapharmacienast para este EAN (40 ingredientes) es la misma traducida, así que entra como tamaño de 100 ml |
| ~~8429420246843~~ | **FotoUltra Spot Prevent Color SPF 50+** | **ENTRA**: todas las farmacias lo dan como la versión COLOR (no la sin color, que es otra ficha) y la lista publicada con el EAN (farmacianautic, chachifarma) coincide con isdin.com. La pista de la tabla (Redness) era otra gama |
| ~~8470001548887~~ | **Nutradeica Gel Crema Facial 50 ml** | **ENTRA**: ficha única en isdin.com; OBF tiene la portada (envase argentino, "Seborrheic skin"); incibeauty y farmavazquez publican con este EAN la misma lista que la web. La pista (Gel Cream SPF30) era otra gama |
| ~~8470001902870~~ | **Fotoprotector Hydro Oil SPF 30 200 ml** | **ENTRA (2026-09-13c) con la lista de la etiqueta que fotografió Mariana en la farmacia** (envase ©2025, EAN visible en la foto): es la generación actual (Coco-Caprylate/Caprate, sin Octocrylene ni 4-MBC), pero **no idéntica a la ficha de isdin.com**: el envase no lleva Diethylhexyl Butamido Triazone y sí Amyl Salicylate, y cambia el orden Arginine/Glycerin. Va la del envase (regla de la generación). Las farmacias que publicaban Octocrylene copiaban la fórmula anterior; la web de ISDIN va una generación por detrás del lineal |
| ~~8429420282087~~ | **Fotoprotector Scalp & Hair Spray SPF 50** | **ENTRA (2026-09-23d)** con la fórmula actual: Douglas ES publica para este EAN la lista de isdin.com (37 ingredientes). Antes: **esperaba la foto de la etiqueta**, mismo caso: parafarmaciacampoamor publica con este EAN la fórmula antigua (18 ingredientes, con Octocrylene, Butane/Propane) y skinsort/dermofarma la actual de isdin.com (37, con Pentaclethra Macroloba y Physalis). Con la etiqueta se decide en un minuto |
| ~~8429420280113~~ (nuevo, fuera de la lista de 8) | **FotoUltra 100 Solar Allergy Protect SPF 50+ 50 ml** | **ENTRA (2026-09-13d)**: Mariana fotografió caja y código en la farmacia; la etiqueta (envase ©2025) es idéntica a la ficha de isdin.com, 35 ingredientes en el mismo orden |
| 8429420084551 | ? | **SIN IDENTIFICAR**: no está en OBF, incibeauty, go-upc, upcitemdb ni en ninguna farmacia indexada. Serie `084…`, muy anterior a todo lo que tenemos: probablemente un envase antiguo o un formato de farmacia (muestra, pack). Hace falta la foto |

### 2026-09-12 · 9 códigos escaneados sin resultado — resueltos 2026-09-12 (versión 2026-09-12b)
Identificación de cada código: OBF (ficha y foto), incibeauty por código, go-upc, y las
tiendas que lo listan. INCI solo con fuente verificable (regla 2); si no, fuera (2-bis).

| Código | Producto | Resultado |
|---|---|---|
| ~~4056489447061~~ | **Cien Desmaquillante bifásico de ojos 100 ml** (OBF: envase FR, foto de la etiqueta legible) | **ENTRA** en Cien, INCI transcrito de la foto de OBF del mismo código |
| ~~4056489817642~~ | **Cien Agua micelar Sensitive 3 en 1 400 ml** (OBF: envase IT con el código en la foto; fabricante Mann & Schröder) | **ENTRA** en Cien, INCI de la foto de OBF |
| 4056489872191 | Cien Crema de manos Aloe Vera 100 ml (envase ES, Persada Belleza, Badajoz) | **FUERA (2-bis)**, segundo intento 12-09: la única foto de OBF es la del código, sin lista; incidecoder no la tiene; incibeauty tiene ficha por código pero está tras Cloudflare interactivo; lidl.es responde 404/"navegador no soportado"; las tiendas que lo listan (eBay, tugexp) dan 403 |
| ~~4335619113749~~ | **Cien Sérum facial Vitamina C Glow 30 ml** (incibeauty lo identifica por código; OBF portada FR "Vitamine C Éclat") | **ENTRA** en Cien, INCI de incidecoder (única ficha de ese producto, 18 ingredientes; coincide con skinsort) |
| 4335619208988 | Cien Body Mist Salted Caramel 200 ml (go-upc) | **FUERA (2-bis)**, segundo intento 12-09: sin lista en OBF, incidecoder, skinsort ni lidl.es; incibeauty por código tras Cloudflare |
| ~~8718951579828~~ | **Colgate Sensation White 100 ml** (go-upc) | **ENTRA**: tamaño nuevo de la Sensation Blanqueador, que ya estaba con la lista de colgate.es confirmada por etiqueta |
| ~~8718951738553~~ | **Colgate Max White con cristales blancos 75 ml** (go-upc lo llama "cristales refrescantes"; en colgate.es es "MaxWhite con cristales blancos") | **ENTRA (2026-09-12c)**: la ficha de colgate.es no trae lista, pero **colgate.com/pt-pt usa el mismo `itemId` (61044888) para "Max White com cristais" y sí la trae** (16 ingredientes, con Menthol, CI 74160 y CI 74260). El id compartido es prueba de que es el mismo producto: Max White One es 61042533 en las dos webs y la Instant española es la Optic portuguesa (61042532) con lista idéntica. Erratas del portal PT corregidas ("Cocamidoproxyl", "Methylcellylose"). Truco nuevo para Colgate: **cuando la ficha .es venga vacía, buscar el mismo itemId en colgate.com/pt-pt** |
| ~~8718951763135~~ | **Colgate Max White One 75 ml** (Auchan PT lo lista con este EAN) | **ENTRA**: tercer código de la Max White One, que ya estaba con lista confirmada por dos etiquetas |
| 8436614131144 | go-upc dice "Nat.honey Gel Baño Hidratante 900 ml" (prefijo de Instituto Español) | **SIN IDENTIFICAR DEL TODO, FUERA** (segundo intento 12-09: también están tras Cloudflare la API de WooCommerce `/wp-json/wc/store/v1/products`, el buscador `?s=` y hasta `robots.txt`; el desafío es Turnstile interactivo y Playwright no encuentra la casilla): el gel Natural Honey de 900 ml que vende Mercadona lleva otro EAN (8008970056234), naturalhoney.es ya no lista ese gel y **institutoespanol.com está tras un desafío interactivo de Cloudflare** que ni Playwright pasa. Marca **Instituto Español creada vacía** como pediste; hace falta el envase (foto de etiqueta y código) o que la web se abra |

**8436614131144: DESCARTADO definitivamente (Mariana, 2026-09-14).** No se puede
identificar con certeza ni conseguir su INCI, y es un gel de baño de 900 ml descatalogado. Se
quita de la lista de pedidos; si alguien vuelve a escanearlo, reaparecerá solo.

Los dos "sin identificar":
- ~~**5054563107510**~~ = **Sensodyne Sensibilidad & Encías 75 ml** (Haleon; código UK, envase español según las
  tiendas). **ENTRA como marca nueva "Sensodyne"** con la lista oficial de sensodyne.com/es-es
  (18 ingredientes, fluoruro de estaño + fluoruro sódico). La marca tiene más gama en esa web:
  candidata a curar entera cuando toque.
- **8411660114303** = **Norit Complet detergente líquido 35 dosis** (AC Marca Home Care). Producto de
  limpieza: solo hay rangos de etiqueta (tensioactivos 5-15 %, conservantes, perfume) y la ficha
  completa de ingredientes está tras el portal con cuenta de AC Marca (reach.grupoacmarca.com),
  como pasó con Sanytol. Segundo intento 12-09: norit.es no enlaza ninguna ficha de ingredientes (solo
  aviso legal y cookies) y la lista pública del portal de AC Marca (`/public/v2/ajax?marca=NORIT`)
  devuelve vacío. **FUERA (2-bis)** salvo que se abra esa vía.

**Lo que dice esta lista, y es lo importante:** los huecos caen en marcas que ya tenemos
**a medias** (Cien, Sanex, Colgate) porque no publican bien los ingredientes, y son justo las
que la gente escanea. Antes de abrir marcas nuevas, conviene volver sobre estas.

### 2026-09-11
- ~~**8480000416858 · "Laca de uñas manicura francesa 03"**~~ **HECHO (2026-09-11b)**: entra en
  Deliplus como "Laca de uñas manicura francesa Deliplus 03 rosa" (nombre oficial de
  tienda.mercadona.es, producto 41685; no estaba en las 646 fichas de `mc_det.json` y la API
  no trae ingredientes). INCI transcrito a mano de la **foto de la etiqueta en OBF** de este
  mismo código (la portada de esa ficha es el frasco "03 manicura francesa 11 mL", así que la
  etiqueta es de este tono): 19 ingredientes, con sus colorantes CI 77891, CI 15850 y CI 19140
  (el rosa). No se ha heredado nada de otro tono. incidecoder no tiene la ficha.
- ~~**0810912032347**~~ **HECHO (2026-09-11b)**: es el **Sol de Janeiro Brazilian Bum Bum
  Cream de 50 ml** (UPC `810912…` de Sol de Janeiro, EE. UU.; identificado por incibeauty y por
  las tiendas que lo venden con ese código: Lookfantastic, Extime). Se vende en España
  (Sephora), así que entra: **marca nueva "Sol de Janeiro"** con este único producto, nombrado
  "Brazilian Bum Bum Cream 50 ml (versión EE. UU.)". INCI: la lista oficial vigente de
  soldejaneiro.com (39 ingredientes, con Tin Oxide y CI 77891). Ojo: la lista que publica
  Lookfantastic para el 50 ml es la fórmula antigua con Butylphenyl Methylpropional (Lilial,
  prohibido en la UE desde 2022): no se ha usado (regla 2, fórmula actual). Sin ficha en OBF.

### Freshly Cosmetics — abierta 2026-09-23: 11 productos, 11 códigos (de 64 fichas con INCI en la web)
PrestaShop (`sitemap_products_ES.xml`, 188 URL, 118 fichas reales, 64 con INCI). **La web
publica el INCI completo pero NO el EAN**: la lista va como botones
`data-button="more-information-ingredients-pdp"` (uno por ingrediente, con su glosario);
el nombre comercial está en el `<h2>` ("Golden Radiance Body Oil") y el `<title>` es el
descriptor en castellano ("Aceite corporal para estrías y cicatrices"). Sin `ean13` en el
`data-product` ni JSON-LD. OBF solo tiene 2 códigos.
- **EAN por la API de Douglas ES** (47 fichas Freshly, 44 con `ingredients`). Se empareja
  por lista, no por nombre: entra solo cuando la lista de Douglas es la misma que la de la
  web ingrediente a ingrediente, ignorando los componentes del "perfume natural" (aceites
  de cítricos, pineno, vainillina, mentol…) que la web desglosa y Douglas resume en Parfum.
- Entran 11. Fuera (12 de Douglas con lista distinta a la web): Vibrant Balance champú y
  acondicionador, Rose Cleanser, Hair Radiance Keratin Spray (dos conservantes en otro
  orden), Omega Rich, Curly Power, Radiant Curls Oil, Concentrate, Lime Purifying,
  Frizz-Away Co-Wash, Rose Quartz Cleanser 50 ml, Hyaluronic Energy 50 ml. Y las ~30 fichas
  sin código en Douglas ni en OBF (Bloom Orchid, Bakuchiol, desodorante…).
Nombres: "<nombre comercial> (<descriptor de la web>) <tamaño>". Scripts: `fc/` (fichas
`p/`, `products.json`, `dg/`, `dg_freshly.json`, `freshly_final.json`).

### Cocunat — abierta 2026-09-23: 39 productos, 39 códigos (de 96 fichas en su API)
Shopify headless (Astro). `/products.json` funciona (143 productos) pero sin `barcode` y
casi sin INCI; el HTML de la ficha tampoco lleva la lista. **Los datos salen de la API de
la propia marca**: `https://api-less.cocunat.com/api/products/<handle>` devuelve
`gtin`, `sku`, `ingredients` (texto INCI) y los campos del feed de Google Shopping. 96
fichas responden; 58 con INCI, 47 con `gtin`.
- Entran 39: fichas con `gtin` y lista, sin ser pack/mini/refill/duo, y cuyo `gtin` no
  está compartido con otra lista distinta.
- **Douglas ES (41 fichas Cocunat) da otra lista para el mismo EAN en 24 de 29 casos** y
  coincide solo en Pure Shampoo y Pure Conditioner. Se toma la de la API de la marca (regla
  2: fórmula vigente publicada por el fabricante). Douglas además usa para varios productos
  un EAN distinto del que da la marca (Wondermask, The Architect, The Lift, Savior…): son
  envases anteriores y quedan fuera hasta ver una etiqueta.
- Fuera: bundles y minis (sin `gtin` propio), y las fichas sin `gtin` en la API.
Nombres: el `title` de la API (marca nacida en inglés: "The Cure", "Wondermask").
Scripts: `cc/` (`api/`, `api_all.json`, `dg_cocunat.json`, `cocunat_final.json`).

### Heliocare (Cantabria Labs) — abierta 2026-09-23: 5 productos, 5 códigos (de 61 fichas en cantabrialabs.es)
Mismo circuito que Biretix: **cantabrialabs.es no publica el INCI** (61 fichas Heliocare,
solo activos y CN). EAN por Douglas ES (25 fichas, ids `5011406107…5011996287`) y
SkinLovers (56 fichas con `barcode`; 20 EAN comunes con Douglas, todos iguales); INCI por
SkinLovers (28 fichas con lista, separada por `;`) e incidecoder (53 fichas, muchas
duplicadas por dos subidas y varias marcadas "discontinued").
- Entran solo los 5 con dos fuentes idénticas (erratas aparte): 360º Age Active Fluid,
  360º Fluid Cream, 360º Gel Oil-Free Dry Touch, 360º Water Gel y 360º Pediatrics Mineral.
- **Heliocare reformula mucho y las fuentes lo reflejan**: las dos subidas de incidecoder
  de Age Active, Pigment Solution, Fluid Cream, Water Gel y MD AK difieren entre sí en 4-6
  ingredientes; SkinLovers vs incidecoder difieren en 1 ingrediente en Pediatrics Lotion,
  Advanced Gel, Pediatrics Atopic y Pediatrics Mineral (una errata de truncado en este,
  que sí entra) y en más en Sensation, Mineral Tolerance, Ultra 90 Gel, MD A-R y MD AK.
  Sin etiqueta no se sabe cuál es la vigente: fuera.
- Sin lista en ninguna fuente: Color Gel Oil-Free (3 tonos), Sport, Invisible Spray,
  Pediatrics Transparent Spray, sticks, compactos, cápsulas (Heliocare oral no es cosmética).
Los EAN de los 20 productos fuera están en `hel/dg_heliocare.json` y `hel/sl_lists.json`:
con una foto de etiqueta entran en cinco minutos.

### ISDIN — ampliada 2026-09-23: 60 productos, 68 códigos (antes 23 y 25)
La vía nueva que faltaba desde el principio: isdin.com da el INCI oficial de 252 fichas pero
no el EAN, y ahora el EAN sale de dos tiendas que publican código + lista, y **solo entra un
código si la lista que la tienda publica con él es idéntica (erratas y alérgenos aparte) a
una ficha de isdin.com de ese mismo producto**. Fuentes:
- **Douglas ES** (`/es/search?q=isdin` da 49 fichas de ISDIN/Bexident; la API
  `api/v2/products/<id>?fields=FULL&lang=es` trae `ean` e `ingredients`): 41 con lista, 28 de
  ellas idénticas a isdin.com.
- **SkinLovers** (Shopify, `barcode` en el JSON y bloque "Ingredients"): 120 fichas, 77 con
  lista, 26 idénticas a isdin.com.
- Lo que no casa con ninguna ficha oficial se queda fuera aunque tenga código y lista (unos
  50 códigos: fórmulas anteriores, promo packs de ampollas, Lambdapil cápsulas, Bexident
  colutorios/pastas sin lista…). Están en `nx/isdin_match2.txt` por si algún día hay etiqueta.
- **Fuera por copia de lista**: SkinLovers repite listas entre fichas, exactamente el patrón de
  Nautic con Erborian. 8429420243385 "Salicylic Renewal Serum" lleva la lista de K-Ox Eyes;
  8429420206694 "Nutraisdin AF" (pomada con miconazol, un medicamento) lleva la de la Pomada
  Reparadora; 8470003331180 "Gel Cream SPF 50" lleva en SkinLovers la lista del Gel Cream
  SPF 30 (entra igualmente porque **Douglas** sí da para ese código la lista del SPF 50 de
  isdin.com); 8470001507983 (tubo 10 ml con el nombre viejo "Nutrabalm") lleva la misma lista
  que 8470001507990, y como isdin.com sigue teniendo dos fichas vivas del tubo con dos
  fórmulas, sigue fuera; entra solo 8470001507990.
- **Reformulaciones**: el HydroLotion 8429420192232 lleva en Douglas la fórmula actual de
  isdin.com y en SkinLovers la anterior (Octocrylene, Isohexadecane); en el catálogo sigue con
  la anterior, que es la del envase que se fotografió (decisión del 2026-09-09). Mismo caso el
  Hydro Oil (Douglas = web, catálogo = etiqueta). El Pediatrics Gel Cream 8470001527332 es
  al revés: SkinLovers = web actual, Douglas = fórmula vieja; entra la actual.
- **Resuelto el pendiente del 2026-09-13**: 8429420282087 Scalp & Hair Spray SPF 50 entra con
  la fórmula actual (37 ingredientes), que ahora confirman Douglas e isdin.com para ese EAN.
- Códigos añadidos a productos que ya estaban (mismo producto, segundo EAN): Redness
  8429420245303, Spot Prevent Color 8429420246850, Eryfotona Night 8429420285026.
- Packs con el mismo INCI van como un código más del producto (Woman Higiene Íntima 2×200,
  Ureadin Lotion10 1000 ml junto al 750 ml); el pack Bexident Encías 2×500 va solo porque el
  bote suelto no tiene lista en ninguna tienda.
- Corregida una ligadura rota de isdin.com ("Zingiber O_x001E_cinale" → Officinale) que estaba
  en el Gel Cream SPF 30 del catálogo y en tres fichas nuevas.
Scripts: `nx/match_isdin2.py` (cruce), `nx/inci_cmp.py` (comparación tolerante a erratas y
alérgenos), `nx/gen_isdin_final.py` (lista final; conserva lo que ya estaba), `nx/dg/`.

### Consum (marca blanca) — abierta 2026-09-23: 19 productos, 19 códigos (de 22 fichas)
Sale del portal de Asevi, que la fabrica (ver Asevi): 22 fichas "CONSUM …" en el WP REST
`productoean`, con EAN de Consum (`8414807…`) y PDF de ingredientes del Anexo VII; 3 PDF dan
404. Mismos scripts y misma lectura que Asevi (`asv/parsed.json` → `asv/consum_final.json`).
Fregasuelos (7), suavizantes (9), detergente, quitamanchas y perfumador de ropa. Consum
también vende cosmética de marca blanca, pero eso no está en Asevi: si un día interesa, es
otra vía.

### Sesderma — abierta 2026-09-23: 11 productos, 11 códigos
sesderma.com sigue sin publicar el INCI (ver arriba), así que va como Heliocare/Biretix:
**dos fuentes idénticas o nada**.
- EAN + lista: **SkinLovers** (94 fichas, 28 con lista) y **Douglas ES** (43 fichas de
  Sesderma, 23 con lista). Contraste: **incidecoder** (la página de marca solo enseña 96
  fichas; buscando gama a gama salen 79 más, 175 con lista).
- Entran los 11 con lista idéntica en dos fuentes: Seslash, C-Vit Contorno de Ojos, Daeses
  Mascarilla, Sesnatura Cuerpo y Busto y Repaskin Urban 365 Piel Sensible (SkinLovers =
  incidecoder); Azelac RU Gel Crema, Repaskin Dry Touch, Factor G Renew Óvalo y Contorno de
  Ojos, Abradermol (Douglas = incidecoder, tres con erratas de Douglas); Repaskin Urban 365
  Despigmentante (SkinLovers = Douglas).
- Fuera 28 códigos con lista en una sola fuente o distinta en cada una (Sesderma reformula
  tanto como Heliocare: C-Vit crema, Hidraderm Hyal, Reti Age, Mesoses, Azelac hidratante,
  Repaskin Silk Touch, Sesbalance, Retisil, Oceanskin…), entre ellos 5 fichas cuya
  "lista" es una frase de marketing. Todo en `nx/ses_match.json`.
Scripts: `nx/match_ses.py`, `nx/gen_ses_final.py`, `nx/ic_sesderma_lists2.json`.

### SkinCeuticals — ampliada 2026-09-23: 28 productos, 21 códigos (antes 16 y 6)
skinceuticals.es y el resto de webs de la marca (.fr, .it, .de, .co.uk, .com) siguen detrás de
Cloudflare, y Douglas ES no vende la marca. Así que va como Sesderma: **SkinLovers**
(59 fichas; el bloque "Ingredients" lleva primero los activos en prosa y al final la lista
INCI en mayúsculas, 33 con lista y 36 con `barcode`) contrastado con **incidecoder** (102
fichas con lista entre la página de marca y las búsquedas por gama). Entra lo idéntico.
- 12 productos nuevos con EAN `3606000…`: Antioxidant Lip Repair, Blemish + Age Cleansing
  Gel, Retinol 0.3, Emollience, Glycolic Renewal Cleanser, H.A. Intensifier (fórmula actual),
  Mineral Eye/Matte/Radiance UV Defense, Phyto A+, Phyto Corrective Masque, Soothing Cleanser.
- Código añadido a tres fichas que estaban solo por nombre (Silymarin CF 8431567460174, Triple
  Lipid Restore 3606000435087, Blemish + Age Defense 8431567387990), con la lista confirmada;
  y la lista del Advanced Brightening UV Defense (3337875702478) pasa a la actual, que dan
  igual SkinLovers e incidecoder (la anterior no llevaba Diisopropyl Sebacate).
- **H.A. Intensifier tiene dos EAN con dos fórmulas**: 3337875736749 (la que estaba, ahora
  "fórmula anterior") y 3606000436442 (la actual, con Cyclohexasiloxane). Van separadas.
- Fuera por lista distinta entre fuentes: Metacell Renewal B3 (3606000495470) y Daily
  Moisture (3606000482111). Sin lista en incidecoder: Oil Shield UV Defense, Simply Clean,
  Tripeptide-R Neck Repair. Sin lista o sin código en SkinLovers: cofres, Cell Cycle
  Catalyst, P-Tiox, Serum 10, Discoloration Defense, Retexturing Activator, Glycolic 10.
- **10 productos se quedan fuera solo por la regla 3 (código UPC de EE. UU.)**: SkinLovers
  los vende con UPC-A de 12 dígitos `635494…` (= `0635494…` en EAN-13) y su lista es
  idéntica a incidecoder: C E Ferulic (635494363210), A.G.E. Interrupter (635494345254),
  A.G.E. Eye Complex (635494358209), AOX+ Eye Gel (635494348200), Clarifying Clay Masque
  (635494330205), Hydrating B5 Gel (635494317206) y Masque (635494316209), Phyto Corrective
  Gel (635494314205) y Sheer Mineral UV Defense SPF 50 (635494394207). **Corrección 2026-09-25:
  son 9, no 10**: el Ultra Facial UV Defense SPF 50 (635494349207) tiene los mismos ingredientes
  pero en otro orden, así que no es idéntico. Los 9 están preparados en
  `pendientes/skinceuticals_upc.json`. **Descartados el 2026-09-25 (decisión D):** no es el caso de
  NYX; los envases europeos de SkinCeuticals llevan `3606000…` (L'Oréal), así que en una farmacia
  española esos UPC no salen.
Scripts: `sk/parse_sl.py`, `sk/fetch_ic.py`, `sk/match_sk.py`, `sk/gen_sk_final.py`.

### Bioderma — ampliada 2026-09-23: 35 productos, 50 códigos (antes 28 y 42)
Mismo circuito que Sesderma y SkinCeuticals (**dos fuentes idénticas o nada**): bioderma.es
sigue sin publicar el INCI y Douglas ES apenas vende la marca (3 fichas, sin lista). EAN +
lista de **SkinLovers** (78 fichas, 62 con lista, 65 con `barcode`; pega el código de lote
"BI747" al último ingrediente y parte algún nombre en dos, cosa que la comparación ya
tolera) contra **incidecoder** (252 fichas de la marca más las 22 que ya teníamos).
- Entran 7 productos y 8 códigos: Cicabio Arnica+, Hydrabio H2O 100 y 500 ml, Pigmentbio
  Daily Care SPF 50+, Pigmentbio Foaming Cream, Atoderm Intensive Gel-Crème 500 ml, Sensibio
  AR+ Gel Micelar y Sensibio Aceite Micelar 300 ml. Confirmados dos que ya estaban
  (Pigmentbio Sensitive Areas, Photoderm Pediatrics Mineral).
- **Hydrabio H2O**: el 250 ml del catálogo (3401399694127) lleva la lista de la etiqueta de
  OBF (generación anterior, con Disodium EDTA); SkinLovers da para los tres tamaños la actual,
  idéntica a incidecoder. Los 100/500 ml entran como "(fórmula actual)" y el 250 ml se queda
  como está (misma decisión que el HydroLotion de ISDIN).
- Fuera por copia de lista: Pigmentbio H2O Micellar Water (3701129800102) lleva en
  SkinLovers la lista de la Foaming Cream (Magnesium Laureth Sulfate, Cellulose Acetate).
- Fuera por lista distinta o de otra generación (unos 30): Sensibio H2O (orden distinto),
  Photoderm Spot-Age (solo cambia la posición de Fragrance, pero no es idéntica), Photoderm
  Cream/AR/AR+/X Defense/Eau Solaire, Hydrabio Light/Rich/Perfecteur/Booster, Sensibio AR+
  Bi-Serum/SOS/CC, Sébium Kerato+, Cicabio Cleansing Balm…; y 16 fichas de SkinLovers cuya
  "lista" es una frase (Sensibio Defensive, Photoderm Pediatrics Milk, Hyalu+…), más los
  promo packs `5600358…`. Todo en `bio/match.txt`.
Scripts: `bio/fetch.sh`, `bio/parse_sl.py`, `bio/fetch_ic.py`, `bio/match_bio.py`,
`bio/gen_bio_final.py`.

### Babaria, Byphasse y Lactovit — 2026-09-25 (versión 2026-09-25i): 163 productos, 170 códigos
Cola del 25-09, punto 5 (cierra la cola). Notas y ejemplos con URL en el scratchpad
(`c5/<marca>_notas.md`; datos y scripts en `c5/babaria/`, `c5/byphasse/`, `c5/lactovit/`, `c5/druni/`).
- **Babaria (Berioska) — 133 productos, 139 códigos.** Lista: solo la web oficial (185 fichas en
  castellano de `product-sitemap.xml`; cada una con `REF: 5000xxxx` y la lista, sin EAN en el
  texto). EAN atado, de más a menos fuerte: (1) 53 fichas, una imagen de la galería de la propia
  ficha cuyo nombre lleva la misma REF y el EAN (`50000533-…-EAN-8410412100335`; solo si la REF
  coincide, porque la web mezcla imágenes de otros productos); (2) 52, dos fuentes que coinciden
  (los enlaces "Comprar" de la ficha: EAN en la URL de Carrefour, API `bop` de Alcampo, `gtin13` de
  Druni; y/o la imagen), siempre con el mismo tamaño; (3) 20, una sola tienda enlazada desde la
  ficha, con nombre y tamaño comprobados; (4) 18, un producto de Druni con la lista idéntica a la
  oficial. En 16 códigos Druni enseña una fórmula anterior (p. ej. con Homosalate): va la vigente de
  la web (regla 2, como el dentífrico de Carrefour). ~14 erratas de la web corregidas
  ("Methoxyphenyl nazine", "Tetrasodium EDIA", "Partum"…). Fuera: 37 fichas sin EAN atado (el Deo
  Duo Zero solo tiene un EAN con el dígito de control mal), 2 sin lista válida, 3 con la lista de
  otro producto (Bruma Sensibles SPF50 200 ml, Leche Protectora Solar SPF30 100 ml, Roll-On Solar
  Facial SPF50+) y **5 cuya lista de la web lleva un ingrediente que ya no se puede vender en la UE**
  (ficha sin actualizar, filtro de Dove): Aceite Corporal Aloe 8410412020213 y Crema Facial 4
  Efectos Rosa Mosqueta 8410412056281 (Lilial), Fluido Hidratante Antimanchas 8410412100151 (4-MBC,
  fuera del mercado desde el 1-5-2026), Protector Kids SPF50+ 8410412490177 y Spray Aceite
  Protector Coco SPF30 8410412520089 (Homosalate en producto corporal/spray, no permitido desde
  2025; en las dos cremas faciales que lo llevan sí está permitido y entran).
- **Byphasse — 9 productos, 9 códigos.** La web oficial (252 fichas, 192 con una sola lista) no
  publica el EAN y su tienda usa SKU internos. Única fuente de EAN válida: el `gtin13` de Druni,
  **solo cuando la lista de Druni es idéntica a la oficial** (11 casos; 9 entran). Fuera por copia
  de lista: sérum hialurónico y agua micelar normal (Druni pone la de otro), mascarilla Purificante
  (la web pone la de Detox). Unos 180 productos con lista pero sin EAN atado (geles, leches,
  champús…); Alcampo, Dia, Carrefour, Primor, Clarel y OBF no dieron nada útil.
- **Lactovit — 21 productos, 22 códigos.** 26 fichas (API de WordPress); la lista no está en el
  texto sino en la **imagen de la etiqueta oficial** ("VER ETIQUETA"). Transcrita a mano desde
  recortes ampliados (`lactovit/transcr.py`; comprobada una contra la imagen letra a letra: roll-on
  Piel Sensible, idéntica) y **el EAN leído del código de barras de esa misma etiqueta** (dígitos
  impresos, decodificador y dígito de control coinciden; Druni y Alcampo lo confirman en 10). Más
  dudosa: Mousse Crema Lactourea 400 ml 8411135006423 (el tarro no lleva código; sale de Alcampo y
  Druni por nombre y tamaño exactos, y Druni enseña una lista anterior para ese código: va la de la
  etiqueta oficial). La Leche Nutritiva hoy se llama "Sérum Revitalizante" en la etiqueta (mismo
  código, confirmado en Alcampo y OBF). Fuera: Gel Nutritivo y Leche Lactourea (su "VER ETIQUETA"
  enseña la del Gel Lactourea), Mousse Anti-manchas y Reafirmante (sin código), geles de 750 ml
  (la etiqueta solo da el de 550).
- **Revisión FP/FN:** sin falsos positivos (los "sulfitos" de 40 Babaria son Sodium Sulfite de los
  tintes; la "Cocamide DEA" y el retinol, bien). Avisos verdaderos que sorprenden: galaxólido en 42
  Babaria y 15 Lactovit; bronopol en 9 Babaria; butilparabeno en 6. Sin falsos negativos nuevos
  (estireno: criterio del 21-09; "Isoamyl p-Methoxycinnamate", 1 ficha, filtro UV sin datos de
  disrupción publicados). Regresión: 0 cambios en las fichas anteriores.

### KH-7 y Bosque Verde (limpieza) — 2026-09-25 (versión 2026-09-25h): 24 productos, 26 códigos
Cola del 25-09, punto 5. Método de limpieza (648/2004), como Asevi. Notas y ejemplos con URL en
el scratchpad (`c5/kh7_notas.md`, `c5/bosqueverde_notas.md`; generador `c5/kh7bv/gen.py`).
- **KH-7 — 8 productos, 10 códigos.** Lista: el PDF de la ficha de ingredientes de cada producto
  en kh7.es (`/hojas_ingredientes/…_ESPANA.pdf`, 14 fichas, casi todas de 2026 y con UFI). kh7.es
  no da EAN: salen de Consum (API `tienda.consum.es/api/rest/V1.0/catalog/product?q=kh-7`),
  identificando cada uno por la foto del envase y el tamaño frente a los envases 2026 de kh7.es;
  el Quitagrasas además por Mercadona, cuya etiqueta trasera lleva **el mismo UFI** que la ficha;
  Desic porque la propia ficha de kh7.es enlaza Consum y Alcampo, que dan el mismo EAN. Entran
  Quitagrasas (pistola y recambio), Quitagrasas Cítrico, Sin Manchas (2), Antical, Baños
  Multisuperficie, Cocinas, Desic (fregasuelos insecticida con permetrina) y Maderas y Cuero (la
  entrada más floja: código solo de Open Products Facts, con foto del envase actual). Fuera: Sin
  Manchas Sin Olores 8420822104342 (se vende como el antiguo Oxi Effect 750 ml; la ficha es del de
  780), Quitagrasas 715 ml 8420822135292 (tamaño que kh7.es no enseña), códigos de Francia e
  Israel, y seis productos con ficha pero sin EAN (Quitagrasas ECO, Baños ECO, Desincrustante,
  Placas de inducción, Vitrocerámica, recambio Cítrico). Errata de la ficha corregida
  ("Metoxhyisopropanol").
- **Bosque Verde — 16 productos, 16 códigos.** Mercadona no da ingredientes (la API de la tienda
  da EAN, proveedor y foto de la etiqueta; la etiqueta solo trae rangos). La lista sale de la ficha
  648/2004 del **fabricante**: **Francisco Aragón** (15: cada ficha de franciscoaragon.com enlaza el
  PDF y el producto en Mercadona, que da el EAN; Oud por nombre y tamaño exactos; en el Limpiador de
  Muebles el código de artículo 07736 de la ficha forma parte del EAN) y **SPB** (1: nombra sus PDF
  por EAN, pero son de 2015-2020 y muchos escaneados; solo Disuelve manchas, de 2020, pasa la
  comprobación). **Comprobación con la etiqueta actual** (foto de Mercadona): todo lo que la
  etiqueta nombra (conservantes, alérgenos, "Contiene…") tiene que estar en la lista, o fuera.
  Entran Limpiacristales, Limpiador de Hornos, Limpia Mopas, Limpiador de Muebles, 5 ambientadores
  en spray (Blossom, Essence, Red Elixir, Oud, Peonía), 2 de perlas (Lima, Tiernos Recuerdos) y 4
  velas perfumadas (Peonía, Santal Vanilla, Neroli, Chai). Ambientadores y velas no son
  detergentes, pero el fabricante publica su lista en el mismo formato y la app ya tiene reglas para
  ambientadores. Fuera: 27 ambientadores, mikados y velas de Francisco Aragón cuya etiqueta nombra
  alérgenos que la lista no trae (lista incompleta o de otra fórmula), la vela Chai en tarro (ficha
  de 120 g, producto de 150 g), el difusor con recambio (lleva aparato), insecticidas sin lista, el
  amoníaco, el friegasuelos Spa, Oxi Active y las lejías de SPB (listas antiguas o que no cuadran con
  la etiqueta), el gel de Persán 8480000404046 (dos listas distintas para el mismo EAN y ninguna con
  los alérgenos de la etiqueta) y los proveedores que no publican (Inquiba, Linasa, McBride…).
- **Revisión FP/FN** (ver el registro): 9 fichas caían en Cuidado personal (categoría equivocada) y
  la vela Neroli saltaba como Naftaleno por "Naftaleno 2-etoxi-"; corregidos los dos. Avisos
  verdaderos que sorprenden: **ftalato de dietilo (DEP) en 6 ambientadores/velas de Bosque Verde**,
  galaxólido en el ambientador Blossom, permetrina en Desic, DDAC en el Antical. **Pregunta de
  criterio para Mariana (F, sin prisa):** "Benzophenone-12" (octabenzona, filtro UV para que no
  amarillee la cera) en 4 velas, sin regla. La app avisa de la benzofenona y de las BP-3/BP-4 por su
  actividad hormonal; para la BP-12 hay muy pocos datos. No se ha añadido.

### Oral-B y Lacer — 2026-09-25 (versión 2026-09-25g): 42 productos, 75 códigos
Cola del 25-09, punto 5. Notas y ejemplos con URL en el scratchpad (`c5/oralb_notas.md`, `c5/lacer_notas.md`).
- **Oral-B (P&G) — 5 productos, 7 códigos.** oralb.es da el EAN de cada ficha pero **ninguna
  lista** (tampoco UK, DE ni PT). Regla de dos fuentes: dos listas idénticas independientes, al
  menos una en la misma ficha que el EAN (dosfarma, arenal.com; contraste con Alcampo,
  Parafarmacia Campoamor e incidecoder). Entran Advanced Protección de Encías 2×75, Advanced
  Prevención del Sarro (75 y 3×75), Pro Junior 6-12 Stitch, 3D White Clinical Blanqueamiento
  Intensivo y Pro-Expert Protección Profesional (75 y 2×75; **único emparejado por nombre y tamaño
  exactos**). Ojo: 8700216675246 (Sarro 75 ml) se vendió antes como "Pro-Expert Advanced Science
  Limpieza Profunda"; no hay otra lista para ese código. Fuera: gama Advanced/Clinical donde P&G
  reutilizó códigos y las tiendas dan dos listas para el mismo (Protección de Encías 75, Sensibilidad,
  Fortalece el Esmalte, Regenera y Remineraliza), fuentes que no coinciden (3D White Luxe
  Perfección, Pro-Expert 125), una sola fuente (Luxe Carbón, Pro-Expert Sensibilidad y
  Blanqueamiento), colutorios y Complete sin lista, sedas sin composición, cepillos.
- **Lacer — 37 productos, 68 códigos.** La web oficial de la gama dental es
  **laceroralhealth.com** (Lacer S.A.; lacer.es lleva a la corporativa): 45 fichas con INCI
  completo y el **código nacional (C.N.)** de cada formato, sin EAN. El EAN de parafarmacia es
  **847000 + los 6 dígitos del C.N. + dígito de control** (en los 84 formatos el dígito de control
  del C.N. cuadra); 33 de los 57 así obtenidos aparecen tal cual en dosfarma o Arenal con el mismo
  producto y tamaño. Además 11 códigos propios `8430340…` (formatos de súper, 600 ml, duplos),
  cada uno con una tienda que da ese EAN y, en la misma ficha, la lista idéntica a la oficial.
  Medicamentos: en la AEMPS solo Flúor Lacer gotas y comprimidos, que no están en la web dental:
  fuera. Afta, Mucorepair, SensiLacer gel bioadhesivo, XeroLacer spray y colutorio y la crema
  adhesiva LacerPro Forte son probablemente productos sanitarios: entran porque la marca publica su
  lista completa en INCI. Fuera: **10 códigos oficiales para los que una tienda da una fórmula
  antigua con el mismo código** (triclosán, parabenos o carbonato cálcico: reformulados sin cambiar
  el código; no se sabe qué envase hay en la estantería), códigos `8430340` dudosos, LacerBlanc
  Menta 125 ml (la web repite el C.N. del de 75), packs con regalo, gama Aligner (sin lista),
  Ortolacer y XeroLacer comprimidos (ya no están en la web), sedas y cintas (la lista es solo del
  recubrimiento), comprimidos para prótesis, cepillos. Erratas de la web corregidas (Cocamydopropyl,
  "ipotassium", Mentyl); "Hydrated Silica" dos veces en el Júnior gel menta, así en la web oficial.
- **Revisión FP/FN:** sin falsos positivos ("Aroma" es el saborizante de pastas y colutorios; el
  eugenol es el alérgeno declarado del aroma; "Sodium Methylparaben/Propylparaben" son parabenos).
  Regresión: 0 cambios en las fichas anteriores. **Pregunta de criterio para Mariana (E, sin
  prisa):** ninguna regla avisa del **flúor** (fluoruro sódico, monofluorofosfato, fluoruro de
  estaño; está en casi todas las pastas del catálogo). Hay estudios sobre tiroides y neurodesarrollo
  con agua muy fluorada (NTP 2024: >1,5 mg/L), no con pasta de dientes usada normalmente; no se ha
  añadido. Si se quiere, sería un aviso "Emergente" limitado a lo infantil o a "no tragar".

### Vaseline, TRESemmé, Gliss y Syoss — 2026-09-25 (versión 2026-09-25f): 66 productos, 76 códigos
Cola del 25-09, punto 5. Notas y ejemplos con URL en el scratchpad (`c5/<marca>_notas.md`).
- **Vaseline (Unilever) — 25 productos, 29 códigos.** `vaseline.com/es` no existe (404, sin
  versión española): se usó **vaseline.com/uk**, misma plataforma que Dove (código e INCI por
  variante en `data-productvariants`). Los códigos son los europeos (`871…`/`872…`, EAN-8 de
  Unilever en la vaselina original y el Lip Therapy Rosy) y la etiqueta de 8712561480369 en OBF
  lleva texto y teléfono de España. Nombres traducidos al castellano. Etiquetas de OBF revisadas
  a mano como contraste. Fuera: body butter 8710908737329 y Essential Healing 200 ml
  8712561479806 (Lilial: fórmula antigua; el de 400 ml entra), Advanced Repair 200 ml
  8712561478762 (la etiqueta muestra otra fórmula), Cocoa Radiant loción 8712561483094 y
  8712561483162 (dos etiquetas sin Benzyl Alcohol, Citronellol ni CI 77891 que sí da la web).
- **TRESemmé (Unilever) — 12 productos, 18 códigos.** `tresemme.com/es`, código e INCI de la
  misma variante. 28 fichas, 42 códigos, solo 15 variantes con lista. Champú y acondicionador
  Intensa Hidratación: la lista está solo en la variante de 100 ml, y **por la regla de Dove**
  (tamaños bajo la misma ficha comparten lista, regla 4) entran también sus 400 y 685 ml
  (8720181435201/256, 8720181435249/331). Fuera: mascarilla Repara & Fortalece 8720181238086
  (Lilial y texto de otra ficha pegado) y 27 códigos sin lista.
- **Gliss (Henkel) — 29 productos, 29 códigos.** `schwarzkopf.es` (sitemap, 37 fichas de
  Gliss): `gtin` en los datos estructurados de la ficha e INCI completo; además se exige que el
  código coincida con el del nombre del archivo de la foto del producto, porque la web tiene
  copias. Fuera: los 3 Full Hair Wonder (código copiado de Oil Nutritive y lista traducida),
  champú Long & Sublime (código de ficha ≠ código de la foto), sérum Aqua Revive (lista cortada),
  Total Repair Reflex Shine y Tratamiento de Puntas (dos productos con la misma lista: uno es
  copia). "7 Seconds" publicado dos veces con el mismo código: una entrada.
- **Syoss (Henkel) — no entra.** `syoss.es` da listas pero ningún código; las de tintes (Permanent
  Color, Oleo Intense, Brow Tint, Root Retouch) están traducidas al castellano. Primor da códigos
  pero con listas de fórmulas antiguas que no coinciden con syoss.es, a veces en el mismo código
  (mousse Keratin 5201143155199). Color Glaze: códigos sin tono. La Matt Cream (84461032) tiene la
  lista cortada en syoss.es y en Primor; completa solo en la foto de etiqueta de OBF (fuente única:
  no vale).
- **Revisión FP/FN:** sin falsos positivos (el "Aroma" que salta en los bálsamos labiales de
  Vaseline es el saborizante, bien; "Sodium Methylparaben" en Gliss es un parabeno, bien). Sin
  falsos negativos nuevos (estireno: mismo criterio que el 21-09). Regresión: 0 cambios en las
  fichas anteriores (no se ha tocado la app).

### Catrice y essence (Cosnova) — abiertas 2026-09-25 (versión 2026-09-25e): 505 + 541 productos, 677 + 740 códigos
Cola del 25-09, punto 5. Fuente única: las webs oficiales en español, `catrice.eu/es-es` y
`essence.eu/es-es` (sitemaps de producto: 680 y 756 fichas; una ficha por tono).
- **Cómo se saca**: cada ficha es `/p/<id>/<slug>`. El nombre y el EAN (`gtin13`) salen del
  JSON-LD (`ProductGroup` → `hasVariant` cuya URL lleva ese `<id>`); el tono, del objeto de
  producto de la página (`"id":"<id>"`, `"gtin"`, `"color":{"number","name"}`); la lista, del
  `c_inciList` de **ese mismo objeto**. Se exige que el EAN sea válido, que contenga el `<id>`
  (Cosnova numera así: 4059729**446930** ↔ id 944693) y que entre el objeto y su `c_inciList` no
  haya otro objeto. Cuando la lista es larga, la página la guarda aparte como referencia (`$53`) en
  los datos de Next.js; se resuelve con su longitud exacta (paletas, cushions: 16 + 37 fichas).
- **Tonos**: una entrada por fórmula. Los tonos con la lista idéntica van juntos con todos sus
  códigos, "Base de maquillaje ... (tonos 10, 20, 30)"; si todos los tonos de un producto comparten
  lista, sin tonos en el nombre. Los colorantes cambian de un tono a otro, así que muchas
  entradas llevan un solo tono.
- **Listas por partes** (paletas, dúos, pestañas con pegamento): se deja cada parte con su
  nombre, como en los tintes de Garnier: "Nº 1/3: Mica, Talc, ... · Nº 2: ...", "Cream: ... ·
  Powder: ...", "Pegamento" en las pestañas postizas. El "[+/- May Contain: CI ...]" de las
  paletas se deja tal cual está en la etiqueta.
- **Fuera**: essence 9 fichas sin lista, 1 con la lista de otro objeto en medio, 1 dúo de contorno
  con la cabecera rota, el set de cejas y los 4 sets de uñas postizas (la única lista es la de la
  toallita limpiadora); Catrice las 3 "Lip Artist" (barra + perfilador, cabecera en siete idiomas
  que no se puede partir con seguridad).
- **Nombres**: los de la web española tal cual (Cosnova mezcla castellano y mayúsculas de marca:
  "Laca de uñas GEL AFFAIR", "BASE DE MAQUILLAJE EN BARRA"). Arreglados a mano: las tres mini
  paletas "the BROWN/MAUVE/PEACH edition" (el JSON-LD llamaba "BROWN" a las tres) y el perfilador
  "line n' STAIN!" de la primera tanda (01 y 02, fórmula distinta de la gama nueva "line and
  stain", marcado "(primera versión)").
- **Revisión FP/FN** (`revisa.mjs catrice essence`). Falsos positivos corregidos: Propylene
  Glycol Dibenzoate y Phosphoric Acid Polyester (ver el registro). Avisos verdaderos que
  sorprenden: **Hexamethylindanopyran (galaxólido) en 1 Catrice y 6 essence**, BHT en 16 essence
  (los esmaltes UV Gel y un topper), octisalato en 20 + 15 (los que llevan SPF), octocrileno y
  etilhexil metoxicinamato en la prebase Ten!sational 10 in 1 Dream de Catrice. Revisado sin cambio: los copolímeros de estireno
  ("Styrene/Acrylates Copolymer" y afines, 80 + 6) siguen sin aviso, mismo criterio que el 21-09 (el
  polímero no es el monómero); "Lauryl Polyneopentyl Glycol Adipate Phthalate/PEI-45
  Crosspolymer" (9 essence) es un poliéster con el ftalato ligado a la cadena, no un ftalato
  plastificante suelto, así que no se añade a la ficha de ftalatos (si Mariana lo quiere avisado,
  es una decisión de criterio); siloxanos "Tris(trimethylsiloxy)silylethyl Dimethicone" (no son
  D4/D5/D6) y "Tris(tetramethylhydroxypiperidinol) Citrate" (estabilizante UV del envase, sin
  datos de disrupción): sin cambio. Aceite de lavanda en 2 Catrice: decisión C.
- Scripts: `su/cosnova.py`, `su/cosnova2.py` (comprobación estricta del objeto),
  `su/cosnova3.py` (referencias `$xx`), `su/build_cosnova.py`, `su/group_cosnova.py`.

### The Ordinary (DECIEM) — abierta 2026-09-25 (versión 2026-09-25j): 26 productos, 26 códigos UPC (decisión D)
**Decisión D (Mariana, 2026-09-25):** "quiero los códigos que una consumidora, al escanear en una
farmacia aquí, en España y Portugal, le salga algo; si no es, no los quiero poner". Comprobado en
Open Beauty Facts: The Ordinary lleva **el mismo UPC `0769915…` en todo el mundo** (escaneos de
España, Francia, Italia, Finlandia y Reino Unido, todos `0769915…`; DECIEM no tiene código europeo
aparte), así que entra con la excepción, como NYX. **SkinCeuticals, no**: los envases europeos llevan
`3606000…` de L'Oréal (15 ya en el catálogo; los escaneos de Alemania en OBF, igual) y los `0635494…`
son los de EE. UU.; los 9 preparados se descartan. Fichero `pendientes/` borrado.
Revisión FP/FN: sin falsos positivos (fenoxietanol 14, galato de propilo 2, BHT 1, sulfitos 1); sin
falsos negativos. Nombres en inglés, como los da la web española de la marca.
Cola del 25-09, punto 4.
- **INCI**: la web española de la marca (`theordinary.com/es-es`, sitemap `sitemap-es_ES.xml`,
  101 URL) trae la lista completa en `data-original-ingredients` y el nombre en `product-name`
  (el `<title>` y el primer h1 llevan promociones, no sirven). 80 productos con lista.
- **Código**: la web no lo publica. Douglas ES vende 48 fichas de The Ordinary, con **UPC-A de 12
  dígitos `769915…`** (DECIEM es canadiense), que en EAN-13 es `0769915…`. **La regla 3 deja fuera
  los códigos que empiezan por 0** salvo excepción expresa (NYX y essie). Por eso no se aplica.
- Emparejado por **nombre exacto** entre Douglas y la web (sin quitar palabras como "Solution",
  que confundía la mascarilla de ácido salicílico con la solución) y, cuando Douglas da una lista
  útil, comprobando que es idéntica. Douglas traduce muchas listas al castellano ("glicerina") o
  las pega sin comas: en esas vale la lista oficial y el nombre exacto.
- Fuera por lista distinta (posible reformulación): Squalane Cleanser, Retinol 1% in Squalane,
  AHA 30% + BHA 2%. Fuera por no tener ficha con el mismo nombre en la web española: 18 (Hyaluronic
  Acid 2% + B5, Caffeine, Glycolic 7%, lácticos, mandélico, capilares…); con una tabla de nombres a
  mano se pueden sumar varios. Fuera The Daily Set (es un set).
- Preparado en `pendientes/theordinary_upc.json` (códigos ya en 13 dígitos con el 0 delante, como
  NYX). Aplicado el 2026-09-25 tras la decisión D.

### Cosmia (Alcampo / Auchan) — abierta 2026-09-25 (versión 2026-09-25d): 115 productos, 115 códigos
Hueco de Datos del 2026-09-15 (marca blanca de Alcampo; el código 20525101 de aquel pedido sigue
sin identificar, ver esa entrada). Dos fuentes oficiales, una para cada cosa:
- **EAN**: la tienda de Alcampo (`compraonline.alcampo.es`, plataforma Ocado) tiene una API por
  producto, `/api/webproductpagews/v5/products/bop?retailerProductId=<id>`, con el EAN en
  `bopData.fields[features]` ("EAN | 3596710516957"). La búsqueda solo enseña 50 resultados por
  consulta: se unieron 41 búsquedas por tipo de producto (201 fichas, 133 con EAN). **El firewall
  corta si se va rápido**: con pausas y reintentos.
- **Composición**: Cosmia es de **Auchan SAS** (el "operador" que da la propia Alcampo) y
  **auchan.fr** publica la "Composition" de cada ficha con su "Réf / EAN". Se busca el EAN en
  auchan.fr y **solo se acepta si la ficha francesa muestra ese mismo EAN**. 121 de 133.
- Fuera: 6 maquinillas (la composición que da Auchan es la de la banda lubricante), la esponja,
  un 3 en 1 sin composición y 10 que auchan.fr no vende (champús secos, desodorantes, el
  anticaspa con climbazol, la mascarilla de argán…).
- Nombre: el de Alcampo sin "COSMIA" delante. Asteriscos de ingredientes ecológicos quitados.
- Revisión FP/FN: sin falsos positivos (el "aroma" que salta es el de la pasta de dientes, bien).
  Falso negativo con decisión pendiente: el aceite de lavanda (decisión C).

### Embarazo y bebé: Mustela, Nenuco, Suavinex — 2026-09-25 (versión 2026-09-25c): 47 productos, 61 códigos
Cola del 25-09, punto 3.
- **Mustela** (mustela.es, Shopify de Laboratoires Expanscience): **web oficial sola**. EAN por
  variante en `/products/<handle>.js` (`barcode`; `products.json` no lo trae) e INCI completo en
  la ficha ("Lista de ingredientes:", o un párrafo que es la lista). **45 productos, 58 códigos**
  (tamaños con la misma lista juntos). Fuera: packs, rutinas, neceseres, canastillas y dúos
  (varios productos en una ficha), muestras sin código, dos fichas con la lista traducida al
  castellano (toallitas compostables formato ahorro, aceite de baño piel seca: "AGUA,
  GLICERINA, BENZOATO DE SODIO…" no es INCI), el aceite de estrías (sin lista) y el pijama
  Stelatopia (es un textil impregnado). La web va con cortes de protección: descargar despacio.
- **Nenuco** (nenuco.es): publica el INCI de 10 fichas pero **no el EAN**. Alcampo da EAN solo de
  algunos y Open Beauty Facts tiene 5 códigos. Entran 2 productos y 3 códigos, solo con nombre y
  tamaño exactos o lista idéntica: Agua de Colonia 200 ml (8428076006733 por nombre y tamaño;
  8410104445775 con la etiqueta de OBF idéntica a la web) y Agua de Colonia Classic 650 ml
  (8428076006795, Alcampo). Fuera los que cambian de nombre o de tamaño entre fuentes (champú
  "extra suave" en la web y "ultra suave" en la tienda, jabón de 650 ml en la web y de 750 ml
  en OBF…). La web mete un espacio invisible tras "Geraniol" en una ficha: quitado (había otro
  en el nombre de una ficha de CeraVe, también quitado).
- **Suavinex** (suavinex.com): no publica INCI ni EAN; SkinLovers e incidecoder no la tienen y
  Douglas solo trae accesorios. Fuera entera (regla 2-bis).
- Revisión FP/FN: Mustela y Nenuco limpias (perfume y propilenglicol, bien disparados; nada de
  la lista de vigilancia sin aviso).

### Higiene íntima y menstrual: Evax, Tampax, Ausonia, Lactacyd, Chilly — 2026-09-25 (versión 2026-09-25b): 6 productos, 48 códigos
Cola del 25-09, punto 2. Compresas y tampones no llevan INCI: se guarda **la composición que
publica el fabricante**, con sus palabras, y si lleva o no fragancia según lo que él declara.
- **Evax y Tampax** (P&G, evaxtampax.es). Composición oficial en dos artículos: "¿Qué contienen
  las compresas Evax?" (capa superior y exterior de poliolefinas; núcleo de espuma absorbente
  en Liberty, de celulosa con gel en Fina y Segura y Cottonlike; adhesivo; "aroma: solo en las
  versiones etiquetadas con un ligero aroma"; envoltorio) y "¿De qué están hechos los tampones
  Tampax?" (rayón y algodón, polietileno y polipropileno, cordón, hilo de poliéster, aplicador
  sin BPA, "no se añade ningún perfume"). **Los EAN** salen del bloque de reseñas de cada ficha
  (`bvData.eaNs`), que mezcla códigos entre familias; **solo se acepta un código si aparece en
  una sola familia** (dentro de una familia la composición es la misma; cambia la absorción).
  Open*Facts confirma el nombre en los que tiene.
  - Entran: **Evax Liberty** (9 códigos; su ficha dice "delicada fragancia") y **Tampax Pearl
    (10), Compak (17) y Pearl Compak (6)**, sin perfume.
  - **Fuera, esperan etiqueta**: Evax Cottonlike, Fina y Segura, Salvaslip (normal, maxi, fresh,
    aroma) y Adapt. La web no dice si llevan aroma (Cottonlike habla de "perlas activas", que
    según P&G solo van en las versiones con aroma) y la familia Salvaslip mezcla con y sin
    aroma bajo los mismos códigos. Con una foto del paquete ("con un ligero aroma" o no) entran.
- **Ausonia** (P&G, ausonia.es). Las compresas menstruales no tienen composición publicada, solo
  frases ("los protegeslips no tienen perfume"): fuera. Sí la tiene la gama **Discreet** (pérdidas
  de orina): núcleo de celulosa o poliéster/polipropileno/polietileno o gel, capa superior
  sintética, "control de olor: contiene un ligero aroma", adhesivos, capa trasera. Entra como
  una ficha con 5 códigos (los que no salen en ninguna otra ficha de Ausonia).
- **Lactacyd** (gel íntimo, INCI normal): lactacyd.es no publica lista ni código. Por dos
  fuentes idénticas (SkinLovers = incidecoder) entra 1: Pharma Sensitive 250 ml. Otro que casaba
  lleva un código con prefijo 2 (código interno de tienda): fuera. El resto, listas distintas.
- **Chilly** (gel íntimo, Bolton): chilly-intimate.com/es solo da activos, sin lista ni código;
  Douglas trae dos listas sin segunda fuente. Fuera.

**Cambio en la app: la ficha 34 ya salta.** No tenía forma de hacerlo: su alias era una frase
("'Perfume' en productos menstruales") que nunca aparece en una lista. Ahora, si el texto es la
composición de un **producto absorbente** (lleva "núcleo absorbente", "compresa", "protegeslip",
"salvaslip", "tampón" o "aplicador") y lleva fragancia, el aviso genérico de perfume (5) **se
sustituye** por el específico de la 34 (perfume en contacto con mucosa). La 34 queda como
"solo por lógica" (no salta por nombre). Regresión: **0 cambios** en las 2.935 fichas que ya
había; salta en Evax Liberty y Ausonia Discreet. La 191 (microplásticos) salta en los tampones
y en Ausonia por "polipropileno"/"poliéster", como dice su propia ficha.

**Decisiones de Mariana (2026-09-25):** A, que se quede como está ("el punto es que detecte que
hay fragancia": en compresas y tampones sale el aviso específico 34); B, sí ("si el polietileno
es un microplástico, debería figurar como tal; si las poliolefinas lo son, también"); C era una
pregunta suya ("¿son disruptores endocrinos o no?"). Respuesta dada: **no está demostrado**; hay
casos aislados de ginecomastia prepuberal (Henley 2007) y actividad débil en células (Ramsey
2019), pero en ratas no se vio efecto estrogénico (Politano 2013) y ningún organismo (UE, ECHA,
SCCS) los clasifica como disruptores. Decisión: **opción 1, mantenerlos como "Emergente" (el nivel
más bajo) "pero no alarmando, porque la evidencia es bajísima"**: los textos de la ficha 211 dicen
que la evidencia es muy baja, que no hace falta evitarlos y, si preocupa, en niños pequeños y uso
diario. B y C aplicados en la app el mismo día, ver el registro de la revisión FP/FN. D sigue
pendiente.

**Decisiones que se le plantearon:**
- **A) ¿La 34 sustituye o se suma a la 5?** Aplicado: sustituye (un solo aviso de perfume, el
  específico). Si prefieres los dos, es una línea.
- **B) Polietileno y poliolefinas como microplásticos (ficha 191).** Hoy la 191 solo reconoce
  poliéster y polipropileno. Números del catálogo entero:
  - "Polyethylene" como ingrediente propio: **98 cosméticos** (maquillaje, exfoliantes,
    espesantes) y 2 de Hogar. Es el microplástico clásico de la cosmética (restricción UE
    2023/2055). Añadirlo suma un aviso "Emergente" a esos 98.
  - "Polyethylene Terephthalate" (purpurina PET): 11 cosméticos. "Oxidized Polyethylene": 8.
  - "Poliolefinas"/"polietileno" en composiciones de compresas: Evax Liberty (hoy sin aviso de
    microplásticos, porque P&G escribe "poliolefinas") y los tampones (que ya avisan por el
    polipropileno).
  Propuesta: añadir "polyethylene, polietileno, poliolefinas, polyolefin, polyethylene
  terephthalate" a la 191. Dime sí o no.
- **C) Aceites esenciales de lavanda y árbol del té.** Hoy ninguna regla los reconoce. Hay señal
  publicada de actividad estrogénica y antiandrogénica (Henley et al. 2007, NEJM: ginecomastia
  prepuberal con productos de lavanda y árbol del té; Ramsey et al. 2019, in vitro, con
  componentes como linalyl acetate y terpineol), aunque la evidencia en personas es de casos
  aislados y está discutida. Números: **"Lavandula" en 41 fichas** (Davines 12, Nivea 7, Cosmia 6,
  Cocunat 4, Haruharu 4…) y árbol del té en 1. Si entra, propuesta: riesgo "Emergente", alias
  "lavandula angustifolia oil, lavandula oil, lavender oil, lavandula hybrida oil, lavandin
  oil, melaleuca alternifolia leaf oil, tea tree oil". Dime sí o no.
- **D) Excepción a la regla 3 para los UPC de The Ordinary y SkinCeuticals.** Los envases que se
  venden en España llevan el UPC-A de su fabricante (`0769915…` The Ordinary, canadiense;
  `0635494…` SkinCeuticals EE. UU.), igual que NYX (`0800897…`), que ya tiene la excepción. Sin
  ella no entra ningún The Ordinary (26 preparados) ni esos 9 SkinCeuticals (entre ellos el C E
  Ferulic). La app ya normaliza los UPC-A de 12 dígitos. Dime sí o no.
  **Resuelta 2026-09-25**: Mariana solo quiere códigos que salgan al escanear en España/Portugal.
  Comprobado: The Ordinary sí (mismo UPC en todo el mundo) y entra; SkinCeuticals no (en Europa
  lleva `3606000…`; la frase de arriba sobre sus envases era errónea) y se descarta.

### Endocare (Cantabria Labs) — abierta 2026-09-25: 4 productos, 4 códigos (de 43 EAN encontrados)
Cola del 25-09, punto 1. Mismo circuito que Biretix y Heliocare: cantabrialabs.es no publica
el INCI, así que **dos fuentes idénticas o nada**. EAN de SkinLovers (34 fichas, 31 con
`barcode`) y Douglas ES (Endocare, casi todas sin lista); listas de SkinLovers (24),
incidecoder (26) y Douglas.
- Entran 4: Hydractive Solución Micelar 100 ml, Radiance Contorno de Ojos, Age Barrier
  Hyaluboost Sérum y Contorno de Ojos y Labios (SkinLovers = incidecoder).
- **SkinLovers transcribe muy mal las listas de Endocare**: palabras pegadas
  ("caprylictriglyceridebutyrospermumparkii"), letras cambiadas ("niaciamide", "undecnae"),
  trozos desordenados ("butyrospermum parkii maintain"). No sirven como fuente. Douglas casi
  no trae lista. farmaelglobo y farmacianautic tienen el EAN en la URL pero solo los activos.
  Open Beauty Facts no tiene ninguna lista transcrita de estos códigos.
- Los 39 EAN que quedan fuera están en `cl/endocare/match.json`: con una foto de etiqueta
  entran en cinco minutos (Tensage, Cellage, Renewal, Radiance C, Expert Drops, Aquafoam…).

### Heliocare y Head & Shoulders — revisadas 2026-09-25 para ampliar: sin cambios
- **Heliocare**: con las fuentes de hoy (SkinLovers 55 fichas, Douglas 41, incidecoder 35,
  farmacias y OBF) solo se confirman los 5 que ya estaban. De los que casan de más, uno es
  una copia (el "360º Pigment Solution Fluid" de SkinLovers lleva la lista del Age Active)
  y otro tiene un código con prefijo de otra empresa (`8437002…`, como el que ya se
  descartó en Biretix). Sigue esperando etiquetas: los EAN están en `cl/heliocare/match.json`.
- **Head & Shoulders**: haircode.es sigue con las mismas 6 fichas `hys-` (los 53 enlaces del
  sitemap incluyen las páginas de categoría; no hay fichas nuevas de ninguna marca P&G). Las
  webs de H&S de Reino Unido, Francia e Italia dan listas distintas para el mismo EAN, así
  que no valen (lo mismo que con Pantene). Sin fuente oficial española, no se amplía.

### Davines (es.davines.com) — abierta 2026-09-24, rehecha el mismo día: 134 productos, 189 códigos
Marca italiana (códigos `8004608…`). Tienda Shopify con una web por país; **manda la
española, es.davines.com**.
- **Lección: la web "internacional" (world.davines.com) va atrasada.** La primera versión
  (2026-09-24c, 173 códigos) salió de ahí. Al contrastar el OI Oil con la aportación de una
  usuaria se vio que es.davines.com (y uk, it, us) publican otra lista, con la fragancia
  nueva. Comparadas las dos webs código a código: de 145 códigos comunes, **38 tienen lista
  distinta** (OI Oil, Hand Balm, Body Wash, Hair Butter, champús y acondicionadores
  NATURALTECH, lacas, espumas…). Con la española, el galaxólido sale en 17 productos en vez
  de 8. Para cualquier marca con webs por país: **usar la del país, no la global**.
- **INCI completo** en la ficha (`specifics__list ingredients`), con una coletilla ("La
  información del producto incluida aquí puede estar sujeta a cambios…") que se quita.
- **EAN por tamaño** en el JSON-LD de la ficha (`gtin13` junto a su `sku`) y en el nombre de
  la foto (`Davines-<sku>-<nombre>-<EAN>-1.jpg`). Se cruzan: 7 tamaños de SU dan un EAN
  distinto en cada sitio, y 9 SKU (Rebalancing Shampoo, Liquid Spell, Curl Building Serum,
  Pliable Paste, Purifying Gel, Cleansing Nectar…) dan un EAN en la web española y otro en la
  internacional. Todos fuera.
- **Tamaños que solo trae la web internacional** (sobre todo los de viaje de 75 ml): se suman
  al producto español solo si la lista de las dos webs para ese producto es idéntica (15
  códigos). Si no coincide, fuera (Finishing Gum, Styling Paste, Intense Treatment,
  Replenishing Butter en su código internacional; en su código español sí están).
- Fuera también: monodosis de muestra (8 "sachet", algunas con fórmula anterior), kits,
  cofres, calendario y el estuche del champú sólido.
- Douglas ES no vende Davines: no hay segunda fuente, vale la web de la marca sola.
- Nombre: el de la marca (en inglés, con la gama en mayúsculas como la escribe Davines) +
  tipo en español + tamaños con la misma lista juntos. Errata corregida: "2-Bromo-2
  -Nitropropane-1,3-Diol" (bronopol, Purifying Shampoo). **La web española pega palabras**
  ("Basicbrown 17", "Hydrogenatedrapeseed Alcohol", "Glycerylolivate", "Disodiumedta"…,
  14 casos): se separan en la versión 2026-09-24e (`PEGADAS` en `dv/es/gen.py`), buscadas
  partiendo cada palabra desconocida en dos que ya existen en el resto del catálogo.
Scripts: `dv/es/crawl.py`, `dv/es/gen.py` (y los de la web internacional en `dv/`).

### Sisley (Sisley Paris) — abierta 2026-10-05 (versión 2026-10-05-sisley): 63 productos, 162 códigos (de 504 en Douglas)
Pedida por una usuaria (Mousse Crème Éclat, ver PEDIDOS 2026-10-05).
- **La web de la marca no se puede usar.** sisley-paris.com (es-ES y el resto de países, sitemaps incluidos) sirve el
  desafío interactivo de Cloudflare; solo responde `robots.txt`. No se sabe si las fichas publican el INCI y no se ha
  intentado saltar la protección.
- **Misma vía que Kérastase y Erborian: Douglas + incidecoder.**
  - Douglas España: las páginas de marca `douglas.es/es/b/sisley/b0415?page=N` (5 páginas, 200 productos base; la
    búsqueda de la API ignora `currentPage`). `/api/v2/products/<base>?fields=FULL` da las variantes, y
    `/api/v2/products/<variante>` el `ean` y los `ingredients`: **504 variantes**, todas con EAN `3473311…` y 486 con
    lista.
  - Incidecoder: 167 fichas de la marca (`/brands/sisley?offset=N`).
- **Ruido de Douglas, que se limpia antes de comparar:**
  - el código de lista de Sisley ("IL#1A") y, detrás, el aviso "las listas se actualizan… lea la caja" (en español,
    francés o alemán);
  - prefijos de marketing ("Ingredientes activos… INCI:") y códigos de tono ("#0C #0W…");
  - el bloque "MAY CONTAIN [+/- …]" de los tonos;
  - erratas como "PEG-7GLYCERYL" o "CIRE D'AABEILLE".
- **No entran:**
  - **Listas traducidas a máquina al castellano** ("BUTILENGLICOL", "ACEITE DE CAMELIA OLEIFERA SEED"): La Crème 230,
    Masque Givre au Tilleul y otras.
  - **Descripciones** en lugar de lista (Les Phyto-Ombres, Ombre Éclat…) y 18 variantes sin lista (pinceles, cepillos,
    algunos solares y bálsamos).
  - **Varias listas por grupos de tonos** ("N° 1, 2, 3…: …"): Phyto-Lip Balm, Phyto-Blush Twist, Phyto-Rouge…; y
    Phyto-Sourcils Design, que trae la lista del lápiz y la del iluminador.
  - **Diferencias reales con incidecoder:**
    - Crème Contour des Yeux et Lèvres (Ceteareth-33 frente a -22);
    - cambios de orden en Baume aux Trois Huiles, Exfoliating Enzyme, el Super Soin Solaire Teinté y los Hair Rituel
      Volumateur y Démêlante;
    - ingredientes distintos en Cream Mask, Crème pour le Cou y Color Perfecting.
  - Sets y estuches (Cofre dúo desmaquillante…).
  - Todo lo demás que incidecoder no tiene, o tiene con otra fórmula (perfumes, Phyto-Rouge, gran parte del maquillaje).
- **Entran:**
  - **146 variantes con la lista idéntica en las dos fuentes**.
  - **16 de bases, correctores, polvos, máscaras y Velvet Sleeping Mask**, donde solo cambia el formato:
    - el bloque de colorantes "+/-";
    - nombres comunes entre paréntesis que incidecoder no pone, como "Cucumis Sativus (Cucumber)";
    - erratas de Douglas.
  - Todos los tonos de una base comparten lista (el cuerpo y el mismo "+/-"), así que van en una entrada con todos sus
    códigos: Phyto-Teint Perfection 28, Nude 21, Sisleÿa Le Teint 15, Ultra Éclat 13, Phyto-Cernes Éclat 9…
- **Lista guardada:** la de incidecoder, que viene limpia y en tipo título, con Aqua y Parfum normalizados. En
  Phyto-Teint Perfection se usa la de Douglas, porque incidecoder acorta dos nombres ("Lauryl PEG-10
  Tris(Trimethylsiloxy)silylethyl Dimethicone"). Los colorantes "+/-" van al final.
- **Nombres:** tipo en castellano + nombre de la gama ("Espuma limpiadora Mousse Crème Éclat", "Base de maquillaje
  Phyto-Teint Nude", "Crema antiedad Sisleÿa L'Intégral Anti-Âge"), sin tamaño. Los tamaños y recambios con la misma
  lista van juntos.
- **Revisión FP/FN:** todo correcto. Las 63 fichas son de cuidado personal; la regresión da 0 cambios.
  - fenoxietanol ×45, fragancia ×32, eugenol ×16 y aceite de lavanda ×16;
  - parabenos (metil, etil, propil y butil) solo en Phyto-Teint Éclat Compact y Eau Florale, y las dos fuentes
    coinciden;
  - clorhexidina, octoxinol-13 y propilenglicol, los tres en Eau Florale, que es una fórmula antigua;
  - talco (IARC 2A) en tres productos de polvo o base;
  - octocrileno en los dos solares;
  - nylon-12 y PMMA (microplásticos) en máscaras y polvos;
  - el dipropilenglicol no dispara la regla del propilenglicol, y está bien;
  - el extracto de flor de lavanda no es el aceite esencial y no da aviso, igual que con el árbol de té.
Scripts: `mce/` (`dg_base.json`, `dg/`, `dg_db.json`, `ic_db.json`, `match.py`, `build.py`, `apply_sisley.json`).

### Rhode (rhodeskin.com) — abierta 2026-10-04 (versión 2026-10-04-rhode): 64 productos, 77 códigos
Pedida por Mariana. Mismo método que Rare Beauty:
- **Fuente:** la tienda Shopify de la marca. `products.json` da 114 fichas; el UPC de cada variante sale de
  `/products/<handle>.js` y la lista completa de la ficha ("Full ingredients list"; en los Pocket Blush, de la pestaña
  "ingredients").
- **España:** no hay web en castellano, pero sí mercado `/en-es` (precios en euros). Sus 76 fichas tienen **la misma lista
  y los mismos códigos** que las de EE. UU. Sephora España vende la marca; sus fichas dan 403 (Akamai) y no se ha
  insistido.
- **Códigos:** UPC-A `0810175…`/`0850055…` guardados como EAN-13 con un 0 delante. Entran como excepción a la regla 3,
  igual que Rare Beauty, porque son los códigos que la marca vende a España.
- **Fuera:** 39 sets, kits, dúos, fundas y merch; los 5 Spotwear ("Hydrocolloid" no es una lista INCI, y son parches,
  como en CeraVe o Anua); 4 códigos antiguos que solo salen en Open Beauty Facts (Singapur).
- **Agrupación:** tamaños big/little juntos y tonos con la lista idéntica juntos. Listas con los mismos ingredientes en
  otro orden van separadas (regla H de Rare Beauty).
- **Nombres:** tipo de producto + gama + tono, siguiendo a Sephora España cuando la hay. "Iluminador multiusos Highlight
  Milk" pasó a "Iluminador líquido Highlight Milk", porque "multiusos" lo clasificaba como Hogar.
- **FP/FN:** polietileno (microplástico) ×12, fragancia ×10, fenoxietanol ×19 y benzoato de bencilo ×3, todos reales.
  Los copolímeros de estireno (ethylene/propylene/styrene, butylene/ethylene/styrene) no tienen regla, igual que en el
  resto del catálogo.

### Haruharu Wonder (haruharuwonder.com) — abierta 2026-09-24: 29 productos, 40 códigos (de 45 fichas)
- **Revisión 2026-10-04 (pedida por Mariana):**
  - La web no tiene productos nuevos desde el 24-09; solo ha añadido una bolsa.
  - Los 3 productos que quedaron fuera siguen igual: los dos protectores solares tienen la lista estropeada por OCR y la
    crema sin perfume solo trae texto de marketing. Sus fotos tampoco traen la lista, y los otros dominios de la marca
    (.co.kr, .eu) no responden desde aquí.
  - Los nombres pasan a "tipo + gama", sin tamaño, como el resto ("Tónico Black Rice Hyaluronic Toner", "Bálsamo labial
    con color Rose PDRN Peptide Glowy Balm Ruby Red"…).
  - FP/FN: aceite de lavanda ×4, fragancia ×3, metacrilato (microplástico) en el Sun Shield y embarazo en los dos
    retinoides; todo correcto. El extracto de árbol de té del bálsamo desmaquillante no es el aceite esencial, así que
    no da aviso, y está bien.
Marca coreana (códigos `8809532…`, prefijo 880 de Corea: vale, como Erborian). La web es la
tienda Shopify de la marca y basta sola (misma regla que Nivea o Cocunat):
- **EAN por tamaño** en `/products/<handle>.js` (`variants[].barcode`) y en el JSON-LD
  (`gtin13`); `products.json` no lo trae.
- **INCI completo** en el modal "Full Ingredients" de la ficha
  (`#ingredientsModal … metafield-multi_line_text_field`).
- Se quitan las concentraciones que la marca intercala ("(2,000ppm)", "(5%)"), que además
  llevan comas y partirían la lista en la app. Erratas evidentes de la web corregidas
  ("Sodium Chlori de", "Hydroxyethylcell ulose", "Cydodextrin", "catearyl Olivate",
  "Ehtylhexylglycerin", "Sterois", "Zanthoxylum, Piperitum", "Cetearyl Alcohol C14-22
  Alcohols" sin coma…).
- Tamaños con la misma lista, juntos (tónicos 30/150/300 ml, esencia 30/120 ml, crema y su
  recarga…). Los tres Peptide Glowy Balm van separados porque cambian los colorantes.
- Nombre: gama (Black Rice, Centella, Black Bamboo, Rose PDRN) + nombre del producto + tipo
  en español + tamaños.
- **Fuera**: los dos solares Moisture Pure Mineral Relief (8809532221691) y Moisture Airyfit
  (8809532221707), porque la web publica una lista pasada por OCR y estropeada
  ("Propylheptyi", "Polyglycery1", "DibuyiAdipate Propanedial"…) y no se transcribe a ojo;
  el 10 Hyaluronic Cream sin perfume (8809532221721), cuya "lista" es texto de marketing;
  sets, cofres y accesorios sin código.
Scripts: `hh/crawl.py`, `hh/gen.py`, datos en `hh/db.json`.

### Ducray, Klorane y A-Derma (Pierre Fabre) — cerradas 2026-09-24: 228 productos, 228 códigos (de 241 fichas)
Las tres webs (`ducray.com/es-es`, `klorane.com/es-es`, `aderma.es`) son la misma plataforma
que Avène: `product.xml` en el sitemap, **EAN en la URL** (`/p/<slug>-<EAN>-<hash>`), INCI
en el panel `composition_inci`, nombre en el h1. Mismos scripts (`avene.py`, `gen_avene.py`
parametrizado en `pf/gen_pf.py`), con dos añadidos en `pf/prep.py`:
- **Klorane marca los ingredientes BIO con un asterisco** ("Water (Aqua)*"): se quita antes
  de comparar, porque partía el nombre y hacía que la lista pareciera rara.
- **Ducray y A-Derma no ponen la gama en el título** ("Champú de tratamiento anticaspa",
  "Crema calmante"): se antepone la gama sacada de la URL (Kelual DS, Keracnyl, Melascreen,
  Ictyane, Dexyane MeD…; Exomega Control, Epitheliale A.H, Biology AC, Dermalibour+…) para
  que el nombre identifique el producto. Klorane ya lleva la planta en el título.
- Ducray 59 de 62 (fuera: dos Anacaps, que son complementos alimenticios, y una segunda ficha
  de Dexyane MeD sin lista) · Klorane 105 de 109 (fuera: tres sin lista y la mascarilla
  Hidratación & Brillo, cuya ficha trae la lista en chino) · A-Derma 64 de 64.
- Dos fichas vivas con el mismo nombre y distinta fórmula, separadas por referencia como en
  Avène: Dexyane MeD Palpebral, Cutalgan roll-on, Klorane crema de ducha de cupuaçu.
- Los `3282…` que aparecen además en cada ficha son enlaces cruzados de la web, no otros
  tamaños: se ignoran (igual que en Avène).
Datos: `pf/<marca>_db.json` (crudo), `pf/<marca>_db2.json` (preparado), `pf/<marca>_new.json`.

### Pantene, Head & Shoulders, Herbal Essences y Aussie (P&G, haircode.es) — cerradas 2026-09-23: 43 productos, 43 códigos (de 46 fichas)
**La premisa de la cola era otra vía y no vale para champús**: info-pg.com (el circuito de
Fairy) es solo la web del Reglamento 648/2004, y para España lista 20 marcas de limpieza,
ninguna capilar. Los champús no tienen ficha del Anexo VII. La fuente buena es otra:
- **haircode.es**, la web capilar oficial de P&G España (pantene.es redirige ahí). Next.js;
  cada ficha lleva en `__NEXT_DATA__` → `props.pageProps.templateProps` el **`ean`** y el
  INCI completo en `ingredientsSection.ingredientsText`, además del `title` en castellano.
  El listado visible "Productos que amamos" solo enseña 20 fichas, pero **`/sitemap.xml`
  lista 46** (`/productos-que-amamos/<tipo>/<slug>`): 24 Pantene, 6 Head & Shoulders
  (`hys-…`), 9 Herbal Essences y 10 Aussie. Se han bajado las 46.
- **Los códigos son los de los envases españoles**: los tres Pantene de OBF con `en:spain` que
  coinciden (espumas Rizos y Ondas Perfectas, ampollas Repara & Protege) están en haircode.es
  con ese mismo EAN, y la transcripción de etiqueta de OBF de las ampollas es idéntica a la
  lista de la web salvo erratas de quien la tecleó. Las listas de Herbal Essences Hidratante y
  Reparador coinciden (sin alérgenos) con las italianas de haircode.it, otro EAN.
- **Fuera (3):** las tres lacas Pantene Pro-V (Fijación con Movimiento, Volumen Perfecto,
  Fijación Ultrafuerte) traen la misma lista de 15 ingredientes las tres; sin segunda fuente
  que lo confirme, regla de Sanex/Rexona, fuera.
- **Aussie no estaba en la cola**: se ha abierto porque sale de la misma fuente a coste cero y
  es champú de súper (Mariana decide si se queda).
- **Lo que NO hay que usar**: las otras webs de P&G se contradicen entre sí para el MISMO
  EAN. Para Head & Shoulders, headandshoulders.co.uk (85 fichas, `gtin` por tamaño e INCI en
  `ingredientsInfo`) y haircode.uk dan listas distintas en 6 de los 9 códigos comunes, y la
  etiqueta de OBF de Classic Clean 400 ml (8006540810538) es una tercera versión. H&S
  reformula y mantiene el EAN. Los 80 códigos británicos no se tocan: solo 3 están en OBF y
  ninguno con `en:spain`. **headandshoulders.es no existe** (DNS) y herbalessences.es
  redirige a lacuponera.es (cupones). haircode.fr e .it tienen sus propias gamas con EAN
  franceses/italianos.
Nombres: el `title` de la ficha sin la marca delante ("Pro-V Espuma Rizos Perfectos", "Classic
Champú 2 en 1", "Champú Hidratante"). Scripts/datos: `pg/hc/` (fichas `p/`, `products.json`,
`<marca>_final.json`), `pg/hs/uk/` y `pg/hcuk/` (webs UK, solo para contraste), `pg/hcit/`,
`pg/obf_all.json` (302 códigos de OBF de las tres marcas).

### Biretix (Cantabria Labs) — cerrada 2026-09-23: 5 productos, 8 códigos (de 15 fichas en cantabrialabs.es)
Cantabria Labs (antes IFC, Santander). **La web del fabricante NO publica el INCI**: ni
cantabrialabs.es (solo "Composición" con los activos y el CN de farmacia), ni .com, ni .pt.
Vía: INCI por dos fuentes independientes idénticas + EAN por dos fuentes.
- **EAN.** API de Douglas ES (`/api/v2/products/<id>?fields=FULL`, campo `ean`; 11 fichas con
  ids `5011406034…5011990016`, variantes del Cleanser por `variant=`) y **SkinLovers**
  (Shopify, `"barcode"` en el JSON de la ficha, 11 fichas): coinciden código a código.
  farmacianautic (EAN en la URL) añade 8436574365856 (Tri-Active Gel, envase nuevo) y
  8436574361582 (Isorepair, también en Douglas). Cosmetis publica `ean` en `<meta>`.
- **INCI.** incidecoder (22 fichas, varias duplicadas por dos subidas distintas), SkinLovers
  (bloque "Ingredients" con erratas de transcripción), shop-apotheke.de (con erratas y una
  ficha, Mask, que copia la lista del Gel) y la **etiqueta de OBF** del Cleanser 200 ml. Se
  guarda la lista limpia de incidecoder (o la etiqueta) cuando otra fuente da la misma lista
  ingrediente a ingrediente (erratas de transcripción toleradas, nunca un ingrediente de más
  o de menos).
- **Entran (5):** Cleanser 200/400/recarga (etiqueta + incidecoder ×2 + SkinLovers ×3),
  Micropeel (incidecoder ×2 + SkinLovers), Tri-Active Gel (incidecoder + SkinLovers + la lista
  de la usuaria), Tri-Active Spray (incidecoder + SkinLovers) e Isorepair crema (incidecoder ×2
  + shop-apotheke).
- **Fuera (10) y por qué:**
  - **Duo Gel** 8470001859853: dos fórmulas en circulación (incidecoder/shop-apotheke con
    Phenoxyethanol, 27; SkinLovers con BHT/BHA/1,2-Hexanediol y sin Phenoxyethanol, 34). La
    nueva solo la da una fuente: hace falta foto de etiqueta.
  - **Double Correction Serum** 8470002160040: incidecoder ×2 (43) y SkinLovers (44) difieren
    en un ingrediente (Sphingomonas Ferment Extract). Foto de etiqueta.
  - **Gel** 8470001723505: incidecoder y shop-apotheke dan la misma lista, pero lleva
    Methyl/Ethyl/Butylparaben y huele a fórmula antigua; sin etiqueta actual, fuera.
  - **Hydramat Day SPF30** 8470001999726 (solo incidecoder), **Hydramat Day SPF30 Color**
    8436574364477 (solo SkinLovers), **Mask** (incidecoder 33 vs 38), **Oil Control Solution**
    8470002119451, **Tri-Active Intensive Gel** 8436574365849, **Tri-Active Control Gel**,
    **Isorepair Bálsamo Labial** 8436574365481 e **Isorepair Limpiador Cremoso** 8436574365498:
    sin lista en ninguna fuente o con una sola.
  - Códigos descartados: 8437002567255 (Nautic, Cleanser 200 ml, prefijo de otra empresa) y
    8032715360546 (Nautic, spray, envase italiano).
- Con una foto de etiqueta (Buscados o Mariana) cualquiera de los 10 entra en cinco minutos:
  los EAN ya están.
Nombres: los de cantabrialabs.es sin "Biretix" delante. Scripts/datos: `brx/` (Douglas
`dg/`, incidecoder `ic/`, SkinLovers `sl/`, Nautic `nt/`, shop-apotheke `sa/`, foto OBF
`obf_ingr.jpg`, `biretix_final.json`).

### Asevi (asevicompany.com) — cerrada 2026-09-21: 135 productos, 167 códigos (de 203 fichas en su portal)
Asevi Home Brands (antes Pons Químicas, Xàbia): fregasuelos, detergentes, suavizantes,
ambientadores, desinfectantes. Primera marca de limpieza curada **entera desde el
fabricante**: publica el EAN y la lista completa de cada referencia en su propia web.
- **Dónde está.** Buscador "Introduce el EAN" en el pie de cada ficha (`?s=<EAN>&post_type=productoean`),
  que enlaza a `/fichas/listado_ingredientes/<EAN>.pdf`. El listado completo sale de la API
  de WordPress: `/es/wp-json/wp/v2/productoean?per_page=100&page=N&_fields=id,title,acf`
  (203 entradas; `acf.codigo_ean` y `acf.archivo`). Los PDF son "Lista de Ingredientes según
  648/2004/CE, 907/2006/EC": nombre INCI por línea, en orden, sin rangos; los descriptivos
  sin INCI van en castellano ("Poliester modificado", "Fosfonato de disodio"). Tres fichas
  inglesas van en formato de bandas de concentración (CAS · nombre químico · INCI): se toma
  el INCI, y el nombre químico si no lo hay.
- **Acceso.** La web va detrás de un reto JavaScript (SiteGuarding, `/.well-known/sgcaptcha/`),
  no un captcha visual: Playwright con el Chromium del contenedor lo pasa en ~30 s y deja la
  cookie `_I_`, que luego vale para `curl` durante horas (`asv/pw.js`, `asv/ck.sh`).
- **Lectura de los PDF.** Dos generadores distintos: fuentes CID con ToUnicode (hex) y PDF de
  Word con fuentes WinAnsi (cadenas literales); algunos linealizados guardan la página 2 antes
  que la 1 y otros parten `/Contents` en 8 trozos. `pdfcid.py` cubre los dos formatos, ordena
  por `/Kids` y corta líneas por posición vertical; `asv/parse_all.py` separa nombre y lista
  (cabeceras en castellano, rumano, polaco e inglés) y une las líneas partidas de los nombres
  químicos largos (paréntesis sin cerrar, guion o coma al final).
- **Qué queda fuera (36 de 203).** 14 fichas cuyo PDF da 404 en el portal (Higienizante Hogar y
  Textil, los tres Fregasuelos Desinfectante, Desinfectante Textil 720/1440, Multiusos Gerpostar
  95 ml, Limpiador y Baños Gerpostar 1280 ml, Antihollín Asevi-IQ y tres Consum). 21 fichas de
  **marca blanca Consum** (fregasuelos, suavizantes, detergente, quitamanchas, perfumador):
  son de Consum, no de Asevi; están bajadas y leídas por si algún día se abre esa marca.
  Y `8411582881550` "PARDOSELI ASEVI CIAN": el portal le enlaza el PDF de Mio (el
  identificador del producto dentro del PDF no coincide con el título), así que no se sabe
  qué lista es la suya. Fuera.
- **Envases de fuera de España.** 66 códigos son envases de Rumanía (`PARDOSELI`, `BALSAM`,
  `DET RUFE`, `DEO`…), Polonia (`PL …`) o en inglés (`… FLOOR CLEANER`, `FABRIC CONDITIONER`).
  EAN oficial y lista oficial igual que los españoles, así que entran; el nombre va en
  castellano con "(envase de Rumanía)" / "(envase de Polonia)" / "(envase en inglés)". Cuando
  la lista coincide exactamente con la del envase español (Fregasuelos Naranja rumano, Suavizante
  Azul inglés…), el código se suma a la ficha española. Los nombres químicos descriptivos en
  rumano, polaco o inglés se han pasado al castellano que usan las fichas españolas del mismo
  producto (`TR` en `asv/gen_asevi.py`), y "perfumes" de las fichas inglesas es `Parfum`.
- **Agrupación.** Lista idéntica = una ficha con todos sus tamaños (Fregasuelos Naranja 900 ml,
  950 ml, 1 L y 1,15 L; Suavizante Azul 60, 84 y 125 lavados). Lista distinta = ficha aparte
  aunque sea el mismo producto (Fregasuelos Mio 900 ml lleva 25 ingredientes y los otros
  tamaños 27; Desinfectante Baños 750 ml y 1,1 L difieren). `COLORANT` se escribe `Colorante`
  como en Fairy; las comas internas de los nombres químicos se quitan para no partir la lista.
- **Rarezas oficiales que se dejan tal cual.** El Ambientador Primavera declara
  "((3-(trifluorometil)piridin-2-il)sulfonil)carbamato de metilo"; el Desincrustante rumano
  solo lleva Aqua, Hydrochloric Acid y colorante; el Limpión Lavadoras son tres sales. Es lo
  que publica el fabricante.
- **El vinagre de limpieza pedido por una usuaria (8411582242320) no está en el portal**: sigue
  fuera (ver PEDIDOS 2026-09-18).
- **Versión 2026-09-21b.** Tres fragmentos de nombre químico partido ("(9CI", "*) 6b]…") unidos a su
  línea, y traducidos los restos en rumano/polaco/inglés ("Kopolimer" → Copolímero, "Polisiloxan" →
  Polisiloxano, "(R)-p-menta-1,8-dieno" → Limonene, que es la misma molécula). Al unificarse
  nombres, tres listas extranjeras pasaron a coincidir con la española: 138 → 135 fichas, mismos 167 códigos.
- **Falsos negativos (2026-09-21).** "Hexamethylindanopyran" es el nombre INCI del galaxólido (HHCB)
  y la app solo conocía "Galaxolide": añadido el alias (salta en 27 fichas de Asevi y en 4 de
  Avène/Deliplus que ya lo llevaban). Pendientes de decisión de Mariana: Didecyldimonium Chloride
  (DDAC, 20 fichas; mismos estudios en ratón que el cloruro de benzalconio ya recogido), TBHQ
  (4 fichas; actividad estrogénica/androgénica muy débil en ToxCast), Fosfato de tris(2-butoxietilo)
  (TBOEP, 1 ficha) y los alcoholes etoxilados tipo Pareth/Trideceth (la ficha de tensioactivos
  etoxilados solo reconoce "laureth"). OTNE (Tetramethyl acetyloctahydronaphthalenes, 41 fichas):
  sensibilizante y tóxico acuático, sin datos de disrupción; no se añade.
- **Otros riesgos (no disruptores), añadidos a esa lista de la app el 2026-09-21:** acrilato de etilo
  (IARC 2B; los cuatro perfumadores de ropa) y glutaraldehído (sensibilizante respiratorio; suavizante
  Rosa Mosqueta). Vistos y descartados por falta de clasificación relevante: metanol, 2-butoxietanol,
  xileno, DBNPA (sensibilizante cutáneo), IPBC.
- **Revisión de la detección (2026-09-21).** Pasado el detector de la app sobre las fichas.
  Avisos verdaderos que sorprenden pero están en la ficha oficial: Diethanolamine en casi
  todos los detergentes, Diethyl Phthalate en Max Higyenic, Toluene en el ambientador WC
  Purple rumano, Resorcinol en varios perfumadores y suavizantes, Lilial en 23 fichas.
  Falsos positivos corregidos en la app: Clordecona por "Methyl Nonyl Ketone" (coincidencia
  difusa kepone/ketone), Estireno por "Sodium Styrene/Acrylates Copolymer", Propilenglicol
  por "Propylene Glycol Butyl Ether"; y 33 fichas caían en Cuidado personal porque la app
  conocía "friegasuelos" pero no "fregasuelos", "limpiahogar" ni "perfumador de ropa".
  "Poliester modificado" (polímero antirredeposición de los detergentes, soluble en agua, sin
  evidencia de disrupción endocrina) disparaba "Microplásticos (poliéster)": excluido por
  decisión de Mariana (2026-09-21); el aviso sigue para fibras de poliéster/polipropileno.
Nombres: "<tipo> <variante> <tamaño>" ("Fregasuelos Mio (950 ml, 1 L y 1,15 L)", "Suavizante
Hipoalergénico Talco Rosa (60, 84 y 125 lavados)", "Detergente Max Active 50 lavados"); las
dosis "44D"/"40W" del portal son lavados. Scripts: `asv/pw.js`, `asv/ck.sh`, `pdfcid.py`,
`asv/parse_all.py` (→ `asv/parsed.json`), `asv/gen_asevi.py` (→ `asv/asevi_final.json`),
`asv/pdf/` (187 PDF).

- **Ampliación 2026-10-15 (versión 2026-10-15-asevi): 25 productos nuevos y un código más.** Mariana
  avisó de que Asevi está en Amazon Fresh con EAN e ingredientes. Amazon no es fuente (ni se abre), pero
  al mirar el portal oficial resultó que Asevi **publicó ese mismo día 30 fichas nuevas** (217 en total,
  antes 203). La API de WordPress se lee ahora con `curl` normal en `www.asevicompany.com` (sin reto
  JavaScript). Los PDF son del mismo formato y se leen con `pdftotext -layout`; mismas convenciones de
  nombres INCI, descriptivos rumanos pasados al castellano de las fichas españolas y comas internas quitadas.
  - **Entran 19 de Asevi**: Ambientador Colonia, Ambientador Mascotas, Higienizante Hogar y Textil
    Antialérgenos, Detergente Colonia, Detergente Ropa Delicada (código EAN-8 `13261344`, lista distinta
    de la de 33 lavados), Suavizante Colonia, Suavizantes Sensations Infinity, Zen, Pasión & Tiaré,
    Dreams y Energy (códigos nuevos con lista distinta de las fichas Sensations que ya había; ficha
    aparte), **Vinagre de Limpieza con Detergente Limón (`8411582241231`) y Manzana (`8411582242337`)**,
    y seis envases de Rumanía (Ambientador WC 24h Cherry, Desinfectante Multisuperficies Gerpostar Plus,
    Limpiador Antical, Multiusos con Vinagre Fresh Lemon, Lavavajillas a Mano Ultra Concentrado Fresh
    Apple, Fregasuelos Mascotas). Sin tamaño en el nombre: el portal no lo da.
  - **Entran 6 de Consum** (fabrica Asevi): Quitamanchas (`8414807561480`, lista distinta del de 720 ml),
    Suavizante Concentrado Talco, Colonia y Floral, Suavizante Hipoalergénico (código nuevo, lista
    distinta) y Perfumador Ropa Fresh.
  - **Código añadido**: `8411582261338` (Quitagrasas Gerpostar Plus español, cuyo PDF daba 404 en
    septiembre) tiene la lista idéntica a la del envase en inglés `8411582875061`: misma ficha, que pasa a
    llamarse "Quitagrasas Desinfectante Gerpostar Plus (pistola) 750 ml".
  - **Fuera**: champú y acondicionador "IQ Professional Quality" (`8411582202003`, `8411582202010`), que
    son la línea iQ Pet Care, para perros y gatos (como los productos para perros de otras marcas);
    `28411582880281` "Asevi Carpet", que es el GTIN-14 de caja del `8411582880287` que ya está, con la
    misma lista; y `8411582881550` "Pardoseli Cian", cuyo PDF sigue diciendo "PARDOSELI ASEVI MIO".
  - **El vinagre pedido por la usuaria (`8411582242320`) sigue fuera**: el portal publica un vinagre
    limón con otro código (`8411582241231`) y nada une los dos códigos (el de manzana es `8411582242337`,
    vecino del pedido, así que puede ser otro formato). No se pega el código por parecido.
  - **Revisión**: 0 cambios de aviso en las 10.991 fichas que ya había; las 25 nuevas, en Hogar, y
    ninguna limpia (todas llevan parfum). En "Sensations Dreams" vienen Xylene Diisocyanate y DABCO
    (encapsulado del perfume): no son disruptores y no hay regla; se dejan sin aviso. Glutaraldehído
    (Detergente Ropa Delicada), acrilato de etilo y resorcinol (Consum) saltan como en el resto de Asevi.
    Scripts: `asevi2tools/parse.py`, `norm.py`, `build.py` en el scratchpad.

### Rexona (rexona.com/es) — cerrada 2026-09-14: 14 productos, 14 códigos (de 25 con EAN en la web)
Unilever, misma plataforma que Dove y misma vía (`dvcurl.sh`, listado paginado
`/es/productos.html?page=productlist-31138391e9~N`, ficha `/es/p/<slug>.html/<GTIN-14>`,
código e INCI en `data-productvariants`). Diferencias con Dove:
- **La web solo tiene 25 fichas** (5 páginas de 6), una variante por ficha (sin tamaños
  agrupados), y **todas traen INCI**. El sitemap `/es/sitemap.xml` no lista fichas. La ficha
  responde con cualquier slug (`/es/p/x.html/<GTIN-14>`): se probaron así los 165 códigos
  Rexona de OBF y de rexona.com/pt que no están en el listado, y ninguno tiene ficha en `/es`.
- Códigos: `872…`/`871…`/`8718…`/`8711…`/`8712…` (Unilever Países Bajos) y **EAN-8
  auténticos de Unilever** `59…`/`50…` en roll-on y aerosol de 100 ml (como en Dove). Ningún
  `84…` ni `0…`.
Qué decidió lo que entra (regla de Sanex/Neutrogena: solo lo que no está contradicho):
- **Fórmula antigua (Lilial)**: roll-on Men Invisible 87340679, roll-on mujer Invisible Aqua
  87340631 y aerosol Men Cobalt 48h 8710447493861 traen Butylphenyl Methylpropional. Fuera.
- **Ficha ≠ etiqueta de OBF del mismo código**: roll-on Men Cobalt Dry 50096954 (la web da
  Citral e Hydroxycitronellal; la etiqueta, Eugenol) y aerosol Cotton Dry 8720181213991 (la
  etiqueta lleva Alpha-Isomethyl Ionone y no Coumarin). Fuera.
- **La web repite listas entre aromas distintos** (como Sanex): Cotton Dry aerosol = Marine
  Fresh Men, Bright Bouquet aerosol = Invisible Pure aerosol, Cobalt Dry roll-on = Quantum Dry
  roll-on. Una de cada par es una copia y no hay etiqueta que decida: fuera las seis.
- **rexona.com/pt** (38 fichas, mismo marcado) sirve para contrastar el mismo código, pero
  **va por detrás**: para las cremas 8718114202372 y 8711600504141 da la lista antigua con
  Lilial mientras la ficha `/es` coincide con la etiqueta de OBF. Cuando `/es` y `/pt` dan
  listas distintas para un código sin etiqueta que decida (aerosol Men Invisible Black & White
  72h 8720181213854, stick Men Cobalt 73103714, roll-on Quantum Dry 59095460), fuera.
- Entran las 14 restantes: 4 con etiqueta de OBF idéntica (cremas Clean Scent mujer y Men,
  Stress Control, roll-on Cotton Dry), 1 con `/pt` idéntica (roll-on Uplifting & Fresh) y 9
  con lista única en la web y sin contradicción.
- Los 95 códigos Rexona de OBF que no están en `/es` son en su mayoría envases franceses
  (lotes, comprimidos de 100 ml, MotionSense) y no se han tocado: sin ficha `/es` no hay
  fuente oficial para España. Si alguno sale en "Buscados" con foto de etiqueta, se cura por
  el código como se hizo con Deliplus.
Nombres: "Antitranspirante <formato> <gama> <horas> <aroma> <tamaño>", con "Men" delante en
los de hombre. Un aroma × formato × género = una entrada, con su tamaño en el nombre.
Scripts: `dvcurl.sh`, `gen_rexona.py` (→ `rexona_merged.json`), `rexona_db.json` (fichas
`/es`), `rexona_pt_db.json` (fichas `/pt`), `obf_rexona_site.json`.

### Elmex (elmex.es / elmex.fr) — abierta 2026-09-15: 2 productos, 2 códigos (pedidos por una usuaria)
CP GABA, grupo Colgate-Palmolive. Misma plataforma AEM que Colgate pero con **plantilla
"pim-pdp"**: la ficha HTML solo trae plantillas Handlebars (`{{activeIngredients}}`) y el
contenido se carga por JavaScript desde una consulta GraphQL persistida:
- `<body data-product="/content/dam/cp-sites-aem/pim-cf/oral-care/elmex/<locale>/<gama>/<slug>">`
  → `https://www.elmex.<tld>/graphql/execute.json/astra/productpath;path=<esa ruta>`. Devuelve
  `data.productDataModelByPath.item` con `name`, `activeIngredients` (lista con explicación de
  cada ingrediente, en HTML `<li>`), `upc` (EAN, solo en algunas fichas; en elmex.fr también
  como `data-ean` en el botón "Où acheter") y `skus` (el itemId de Colgate, p. ej. 61035324).
- **El campo `ingredients` no vale**: es un texto por defecto repetido en todas las fichas
  (la lista del elmex Kids con Olaflur). La lista real es `activeIngredients`, y hay que
  contrastarla con una etiqueta porque es explicativa y puede omitir alérgenos (la del
  Anti-Caries Original francés no los trae; la etiqueta suiza sí).
- elmex.es tiene 5 fichas de producto (Anti-Caries Professional, Sensitive Professional, Kids,
  Junior y dos colutorios) sin EAN; elmex.fr, unas 40 con EAN en varias. Se han curado solo los
  dos códigos pedidos; la gama completa queda como candidata (ver la cola).
Scripts: `dvcurl.sh`; los JSON de GraphQL en `ped15/gq_*.json`.

### Natulim (natulim.com) — abierta 2026-09-16: 1 producto, 1 código (pedido por una usuaria)
Ecollim Holdings, marca española de limpieza ecológica (Shopify). La caja solo lleva los rangos
del Anexo VII, pero **la ficha web publica la lista completa** en la FAQ "¿Cuáles son los
ingredientes?" (un nombre por párrafo, con el nombre técnico entre paréntesis en algunos).
`/products/<slug>.json` da variantes y SKU interno, **no el EAN**: el código vino del escaneo.
Se traduce al nombre INCI/inglés habitual (Sodium Percarbonate, TAED, Subtilisin…) como se hizo
con Fairy. Candidatos si alguien los pide: lavavajillas a mano, tiras de detergente, quitamanchas.

**Ampliada el 2026-10-07 (versión 2026-10-07-natulim, pedido de Mariana): 19 productos, 26 códigos.**
- **EAN:** ahora sí vienen en `/products/<slug>.json` (campo `barcode` de cada variante, `8436617…`). Las variantes
  "Kit" o "pack" sin EAN (SKU de 6 cifras) no entran.
- **Listas:** la FAQ de cada ficha. Oxi Clean, Oxi White, ácido cítrico, Tierras de Sommières y lavavajillas a mano
  dan la lista "INCI" del Reglamento 648/2004; la gama Kēr (champús, geles, jabón de manos) da el INCI de cada
  variante en "¿Cuáles son los ingredientes de cada producto?". Percarbonato, cristales de soda y sal de acedera:
  la ficha dice "solo contiene…" un único componente. Las Eco-Tiras dan la lista en castellano con nombres
  comunes; se pasó al inglés habitual ("alcohol etoxisulfato" → Alcohol Ethoxysulfate) y la Floral y la Lavanda
  llevan además Parfum (la ficha lo dice).
- **Oxi Clean y Oxi White tienen la misma lista** en la web. Se guarda así, porque es lo que publica la marca.
- **No entran:** friegasuelos, perlas perfumadas y bicarbonato (sin lista de ingredientes); limpia lavadoras y
  limpia lavavajillas (solo dan "3 ingredientes activos"); antical, desengrasante, limpiacristales y
  multisuperficies (lista sí, pero sin EAN: solo se venden en packs de recargas); quitamanchas en pasta (sin EAN).
- **Detector:** "Alcohol Ethoxysulfate / alcohol etoxisulfato" no se reconocía como tensioactivo etoxilado (falso
  negativo). Alias añadido en las dos reglas (192 y "Alcoholes etoxilados y PEG"). Regresión: 0 cambios en las
  7.837 fichas anteriores. **Después (Mariana, 2026-10-07): el laureth y los etoxisulfatos salen del grupo de
  disruptores y pasan a "otros a tener en cuenta"**, porque no tienen efecto hormonal (el aviso es por el 1,4-dioxano);
  cambian de grupo 835 fichas y alternativas.json no cambia. También la categoría: "potenciador de lavado", "polvo blanqueador", "percarbonato",
  "cristales de soda", "sal de acedera", "ácido cítrico limpiador" y "Tierras de Sommières" pasan a Hogar.
- **Revisión FP/FN:** limpios el gel Clean&Calm (sin fragancia), Oxi Clean, Oxi White, ácido cítrico, Tierras de
  Sommières, percarbonato, cristales de soda y sal de acedera. Con perfume: los champús Sunrise, Detox y Fenix, el
  gel Radiance, el jabón Cloud, el lavavajillas a mano y las Eco-Tiras Floral y Lavanda. Las Eco-Tiras sin
  fragancia y las de bebés llevan alcohol etoxisulfato. Sin falsos positivos.

### Carrefour (marca blanca) — abierta 2026-09-16: 1 producto, 1 código (pedido por una usuaria en Francia)
carrefour.fr (Datadome) y carrefour.es (Cloudflare) devuelven 403 a todo. La única fuente es la
etiqueta: OBF tiene fotos por código y, en este caso, dos generaciones bajo el mismo EAN. Se
cura código a código desde "Buscados" con la foto más reciente; no hay vía para recorrer la marca.

### Erborian (L'Occitane) — cerrada 2026-09-16: 18 productos, 30 códigos (vía farmacias) (pedido por una usuaria)
Sin web utilizable: es.erborian.com, fr, uk e it son Salesforce Commerce Cloud tras **DataDome**
(desafío interactivo `geo.captcha-delivery.com`, no pasa ni con Playwright). La vía que funciona
es **Douglas**: `https://www.douglas.es/api/v2/products/<código>?fields=FULL` devuelve `ean`,
`ingredients` (lista completa, en español y con guiones), `variantCount` y `variantOptions`;
el código de producto se saca del buscador `douglas.es/es/search?q=…` (`"code":"1171943"`). La
lista de Douglas se contrasta con incidecoder (inglés). Códigos `8809255…` (Corea), no `3760…`.
Sirve para cualquier marca selectiva sin web accesible (Sephora y las webs de L'Occitane).
**Intento de completar la marca (2026-09-16, versiones 2026-09-16c/d): 5 códigos, los 5 que vende Douglas España.**
- Douglas España solo vende **4 productos** de Erborian (búsqueda `q=erborian`: 46 en Alemania,
  4 aquí). Douglas Alemania tiene la gama entera pero su API responde 403 (Akamai) y la ficha
  HTML no lleva los datos; Douglas Francia devuelve HTML en vez de JSON. Sephora, Primor, Druni,
  Notino y skinsort bloquean.
- **Skin Therapy Eye 15 ml (8809255788358): ENTRA.** Douglas e incidecoder ("Skin Therapy Eye
  Cream") dan los mismos 56 ingredientes en el mismo orden.
- **Skin Therapy Sérum Light (10 ml 8809255788464 y 30 ml 8809255788402): ENTRA (2026-09-16d,
  decisión de Mariana)** con la lista de Douglas (45 ingredientes) como fuente única: incidecoder
  no tiene el sérum (su "Skin Therapy" es otra crema). Los dos tamaños comparten lista.
- **BB Crème au Ginseng travel 15 ml Beige (8809255786460): ENTRA (2026-09-16d, decisión de
  Mariana)** con la lista de Douglas (45), que es la fórmula "mejorada" (Ethylhexyl Salicylate,
  Hexyl Laurate, Tin Oxide, Alcohol); todas las fichas de incidecoder y la etiqueta de OBF
  (8809255780376) son fórmulas anteriores. Solo este tono y tamaño: los demás no están en Douglas ES.
- Ojo con las listas de Douglas: vienen con nombres pegados ("TITANIUMDIOXIDE", "HEXYLLAURATE")
  y guiones dentro de nombres (PEG-10, 1,2-Hexanediol) iguales al separador: no se pueden usar
  sin contrastarlas con una lista bien formada.

**Vía de farmacia (2026-09-16, versión 2026-09-16e): 18 productos, 30 códigos.** Mariana preguntó
por las farmacias y ahí estaba la gama entera:
- **farmaelglobo.com** (47 fichas Erborian) y **farmacianautic.com** (62) publican el **EAN en la
  URL** de cada ficha (`…-8809255787078.html`), 69 códigos distintos entre las dos, tonos y
  tamaños incluidos. El Globo no trae INCI; **Nautic sí**, bajo el epígrafe `INCI`, en el formato
  de L'Occitane (separado por " - "). Farmaciamarket, Farma2go y Parafarmacia-online no tienen
  fichas útiles; Dosfarma, Farmaciasdirect y Morlán no venden la marca.
- **Nautic copia listas entre fichas**: sus seis fichas de BB Crème (Clair/Nude/Doré × 15/40 ml)
  llevan, palabra por palabra, la lista de la CC Crème con Centella. Por eso de Nautic **solo
  entra lo que confirma incidecoder o Douglas** con la misma lista (comparación sin alérgenos,
  como en Colgate): Bamboo Super Serum, CC Body, CC Crème Clair/Doré/Caramel (Doré y Caramel
  llevan además los alérgenos del perfume), CC Dull Correct, CC Eye Clair y Doré, CC Water Clair
  y Doré (4 códigos), Centella Barrier Cream, Cleansing Balm, Cleansing Gel, Cleansing Oil, Red
  Serum, SOS Patch, y los otros 4 tonos del Super BB Concealer (Clair, Doré, Caramel, Chocolat),
  con la misma lista que el Nude. El Sérum Light queda confirmado: Nautic y Douglas dan los mismos
  45.
- **Solo en Nautic, sin segunda fuente: NO ENTRAN (decisión de Mariana, 2026-09-16: solo lo
  confirmado por dos fuentes). Quedan apuntados por si aparece etiqueta o ficha oficial:** Ginseng Power
  Cream 50 ml (8809255786842, 56), Ginseng Power Eye 15 ml (8809255786873, 44), Skin Hero Eye
  10 ml (8809255787696, 48), Skin Hero Glow 15 ml (8809255788112, 43; El Globo tiene el de 40 ml
  8809255788105), Skin Therapy Sérum en Aceite 30 ml (8809255787368, 39), Super BB Crème
  Clair 40 / Nude 15 / Doré 15 y 40 (8809255787078, 8809255787122, 8809255787160,
  8809255787153, 48; El Globo tiene Nude 40 ml 8809255787115), CC Crème Deep 15 ml
  (8809255787993, 48) y Porcelain 15 ml (8809255787955, 41), CC Red Correct 15 y 45 ml
  (8809255788679, 8809255788662, 44; El Globo tiene el de 40 ml 8809255783773). Listas únicas
  (no copiadas de otra ficha), pero Nautic ya ha demostrado que copia.
- **Fuera:** BB Crème (lista copiada), Centella Crème 50 ml (a Nautic le faltan Beta-Glucan y
  T-Butyl Alcohol frente a incidecoder), Ginseng Micro Shot, Glow y Matte Moisturizer, Water
  Serum, Water Shot Mask (sin INCI en la ficha), kits y neceseres (`3253581…`, varios productos).
Scripts: `erb/ph_urls.json` (URL+EAN de las dos farmacias), `erb/ph/` (fichas), `erb/ic/`
(incidecoder), `erb/nautic_final.json`, `erborian_merged.json`.
**Cerrada por Mariana el 2026-09-16 tal cual**: entran los tonos hermanos (concealer, CC Eye
Doré, CC Water) con la lista del tono confirmado, y la BB Crème Beige de viaje con la lista de
Douglas; los 15 de Nautic sin segunda fuente, fuera.

### Kérastase (L'Oréal Professionnel) — cerrada 2026-09-16: 47 productos, 59 códigos (de 165 en Douglas)
**Sin web utilizable**: kerastase.es, .fr, .co.uk y .it están tras el Cloudflare interactivo
("Un momento…", no lo pasa Playwright ni con varias cargas); kerastase.com (EE. UU.) sirve el
sitemap pero las fichas dan 403; kerastase.pt da 500. Misma vía que Erborian: **Douglas + incidecoder**.
- Douglas: el buscador `douglas.es/es/search?q=kerastase&page=N` (páginas desde 1; la 0 y la 1
  son la misma; 132 resultados, 3 páginas) da en el JSON de cada tile la URL del producto base
  (`/es/p/<10 dígitos>`); `/api/v2/products/<base>?fields=FULL` lista las variantes en
  `variantOptions` y `/api/v2/products/<variante>` da `ean`, `name` (tamaño), `baseProductName`
  e `ingredients`. 148 productos base, 254 variantes, **165 de Kérastase** (el buscador mezcla
  IT Cosmetics, Lancôme y sets de Douglas `4045129…`).
- La lista de Douglas viene del feed de L'Oréal con sus manías: separadores `•`/`●`/comas,
  prefijo `1199765 M - INGREDIENTS:`, códigos F.I.L. al final (`C240231/1`), "Aqua/Water/Eau",
  erratas ("Phenoxyethaol", "Helanthus") y, en 27 fichas, texto descriptivo en español en vez de
  la lista. Se compara con incidecoder (191 fichas de la marca, listado por `?offset=N`)
  **tolerando esos artefactos** (tokens partidos, erratas con similitud ≥ 0,9, alérgenos que a
  incidecoder le faltan) y se guarda la lista limpia de incidecoder.
- Resultado: 67 variantes con lista idéntica en las dos fuentes. Fuera de esas: 3 sets/estuches,
  y **3 copias de Douglas detectadas por el contraste**: "Le Parfum" 30 ml con la lista del
  champú Hydra-Glaze, "Masque Densité" con la lista del champú Bain Densité, y los 6 códigos de
  Chroma Respect con una sola lista (la del Bain Riche) para el Bain y el Bain Riche, que en
  incidecoder son fórmulas distintas: no se puede asignar y no entran. Douglas también copia,
  aunque menos que Nautic.
- **57 variantes con lista distinta de incidecoder** (Bain Force Architecte, Baño Regenerador,
  Curl Manifesto Gelée/Huile/Masque, Scalp & Hair Serum, Oléo-Relax, Cicagloss, L'Huile
  Originale…): incidecoder va por detrás (fórmulas antiguas con parabenos y Lilial) o no tiene
  el producto. Con la regla de "solo lo confirmado" no entran; sus códigos están en
  `ks/dg_match2.json`. Otras 41 no traen lista en Douglas.
- Nombres: gama + nombre francés del producto + tipo en español + tamaños; los tamaños con la
  misma lista van juntos (250, 500 y recambio). Códigos `3474636…`/`3474637…`/`3474630…`.
Scripts: `ks/dg_base.txt`, `ks/dgb/` y `ks/dg/` (API de Douglas), `ks/ic/` (incidecoder),
`ks/dg_match2.json` (contraste), `kerastase_merged.json`.

## ALTERNATIVAS LIMPIAS (alternativas.json) — contrato con la app (2026-10-07)
Decisión de Mariana: la app enseña, por tipo de producto, los productos del catálogo que
cumplen LAS TRES condiciones, con enlace de afiliada de Amazon. La lista la genera ESTE
repo en `alternativas.json` (junto a `catalogo.json`, con versión propia); la app la lee en
línea y no la calcula. Hasta que exista el archivo, la app enseña "Estamos preparando las
primeras opciones".

**Condiciones para entrar (las dos) — corregido el 2026-10-07 por Mariana:**
1. Cero detecciones con el detector de la app sobre la lista oficial del catálogo: ni
   disruptores (INGREDIENTS), ni "otros riesgos" (matchOtrosRiesgos), **ni "otros a tener en
   cuenta" (matchOtros)**. Corregido por Mariana el 2026-10-07: "no basta que sean riesgo bajo,
   tienen que estar realmente limpios". Un producto recomendado no puede enseñar ningún aviso en
   su ficha. Salieron 6: sulfitos en 5 y alcoholes etoxilados en las pastillas de Natulim.
2. Categoría Cuidado personal u Hogar. Alimentación todavía no.

**Fuera por decisión de Mariana (2026-10-07): la lejía.** Nada que lleve hipoclorito sódico en su lista se enseña
como alternativa limpia aunque el detector no lo marque: salen las 3 lejías (Neutrex ×2, Cloro Max) y los 2
desatascadores con lejía de Sanicentro. Lo hace `genera.py` mirando la lista de `catalogo.json`. El desatascador de
HG (sosa cáustica, sin lejía) sigue.
**Y lo corrosivo o tóxico (Mariana, 2026-10-07: "los desatascadores tienen productos peligrosos? si sí, sácalos").**
Salen todos los desatascadores y cualquier producto con un ácido o una base fuerte entre sus dos primeros
ingredientes (sosa o potasa cáustica, ácido clorhídrico, sulfúrico, fosfórico, nítrico, sulfámico) o con ácido
oxálico: el desatascador y el limpiahornos de HG, el desincrustante y el limpiador de paellas de Asevi, y la sal de
acedera de Natulim. La sosa o la potasa al final de la lista (ajuste de pH, jabón saponificado) no cuenta.

**El enlace a Amazon NO es condición de entrada, es un extra.** Un producto entra por ser
limpio, tenga o no Amazon. La app enseña el botón "Ver en Amazon" solo cuando hay enlace.

**Qué enlace (criterio de Mariana del 2026-10-07, sustituye a "solo la tienda oficial"):**
- Siempre la **ficha concreta del producto** (`https://www.amazon.es/dp/<ASIN>`), **nunca una búsqueda**.
  En las búsquedas Amazon cuela anuncios de otras marcas: buscando Avène sale Neutrogena.
- La ficha tiene que colgar de la **tienda de la marca** ("Visita la tienda de <marca>" bajo el título),
  que es la que la marca controla y la que mejor esquiva los falsos.
- La oferta principal ("Vendido por") la tienen que vender **la marca, Amazon o una farmacia o vendedor de
  confianza**. Si es otro vendedor, no se enlaza.
- El enlace va a la ficha, no a un vendedor, y la oferta principal puede cambiar. Por eso la app pone bajo el
  botón, en letra muy pequeña: "Comprueba siempre que compras a Amazon, a la marca o a una farmacia o
  vendedor de confianza".
- `vendedor` guarda quién vendía al comprobarlo: el nombre si se apuntó y, si no, "Amazon", "<marca>" o
  "Farmacia o vendedor de confianza".

**Estructura (la app la lee tal cual; claves en minúsculas):**
```json
{ "version": "2026-10-08a",
  "categorias": [
    { "key": "cuidado-personal", "nombre": "Cuidado personal",
      "tipos": [
        { "key": "desodorante", "nombre": "Desodorantes",
          "productos": [
            { "nombre": "Fresh Natural 0% Aluminio roll-on", "marca": "Nivea", "formato": "roll-on 50 ml",
              "barcode": "4005808…", "imagen": "https://…", "fechaLista": "25-09-2026",
              "amazon": "https://www.amazon.es/dp/B0…", "vendedor": "Nivea" }
          ] }
      ] },
    { "key": "hogar", "nombre": "Hogar", "tipos": [ … ] }
  ] }
```
- **Claves de tipo** (la app clasifica el producto escaneado por su nombre con estas mismas
  claves y las mismas reglas, para enlazar su ficha con la lista):
  - Cuidado personal: `desodorante`, `limpiador-facial`, `crema-facial`, `serum`, `protector-solar`, `champu`,
    `acondicionador`, `gel-ducha`, `crema-corporal`, `pasta-dientes`, `higiene-intima`, `lubricante`,
    `base-maquillaje`, `labial`, y desde la versión 2026-10-07d `contorno-ojos`, `tonico`, `exfoliante`,
    `mascarilla-facial`, `emoliente`, `granos`, `crema-manos`, `capilar`, `autobronceador`, `mascara-pestanas`,
    `ojos-cejas`, `colorete`, `esmalte`.
  - Hogar: `detergente`, `suavizante`, `lavavajillas`, `multiusos`, `ambientador`, desde la 2026-10-07d
    `limpiador-cocina-bano`, `lejia`, `desatascador` (estas dos sin productos: fuera por peligrosas), y desde la
    2026-10-07g `aditivo-colada` (quitamanchas y aditivos para la colada) y `basicos-limpieza` (ácido cítrico,
    cristales de soda…).
  - Un tipo nuevo o una regla cambiada se pasa a la app con `exporta_js.py` (ver abajo).
- `amazon` SIN etiqueta de afiliado: la pone la app. Sin `amazon` el producto se enseña
  igual, sin botón.
- `fechaLista`: fecha de la versión del catálogo en que entró o se revisó esa lista.
- `imagen`: la del catálogo si la hay; si no, se omite (la app pone iniciales).
  - **Desde el 2026-10-14 (versión 2026-10-14d)**, si no hay foto propia en `fotos/`, se usa la foto frontal de Open
    Beauty Facts (o de Open Products Facts) de cualquiera de los códigos del producto. Va en
    `herramientas/alternativas/fotos_obf.json` (código → url) y viene con `fotoFuente: "Open Beauty Facts (CC BY-SA)"`.
  - Se enlaza, no se copia. La licencia CC BY-SA pide citar la fuente: falta que la app enseñe esa línea.
  - Se consultan en bloques de 40–100 códigos con `api/v2/search?code=…` (unos 7 s entre bloques).
  - Primera pasada: 2.128 códigos, 293 con foto, **238 de 1.560 productos**. El maquillaje casi no tiene fotos en OBF:
    24 de 314 esmaltes, 9 de 252 de ojos, 11 de 182 labiales.
  - Se comprobaron a ojo tres fotos (Cicabio Lip Repair y dos lacas Deliplus): son el envase correcto.
  - **Nunca fotos copiadas de Amazon** (decisión de Mariana en el CLAUDE.md de la app): solo por su API oficial, cuando
    la cuenta de afiliada tenga 10 ventas cualificadas en 30 días (lo que le dice Amazon a Mariana).
  - Repetir la pasada de vez en cuando, porque OBF va sumando fotos.
- **Enlaces de Amazon, tanda del 2026-10-14** (maquillaje de la cola, 180 productos, 4 agentes con WebSearch y sin
  abrir Amazon): 24 válidos, 73 dudosos (a `amazon_auto_dudosos.json`), 66 sin ficha y 17 de vuelta a la cola.
  - Los válidos son perfiladores Catrice Plumping y Slim'Matic, Kohl Kajal, Blush Affair, Avène Couvrance y Asevi
    paellas.
  - Diez dudosos apuntaban a la ficha de otro tono (el tono solo sale como variante dentro de esa ficha). Pasan a "sin
    ficha propia", para no guardar un enlace equivocado.
  - En Amazon.es, Catrice tiene fichas genéricas de gama (Gel Affair, Kohl Kajal) que no dicen el tono en el título:
    con el buscador no se puede saber qué ASIN es cada tono.
  - Alternativas 2026-10-14d: 400 con enlace. Cola: 747 pendientes.
- **Hogar: por qué de 31 limpios entraban 18** (revisado el 2026-10-14, a petición de Mariana):
  - 10 los saca a propósito el filtro de peligrosos (decisión de Mariana del 2026-10-07): Neutrex ×2, Cloro Max,
    Sanicentro ×2 y HG desatascador (llevan lejía o son desatascadores), y HG hornos, Asevi desincrustante, Asevi paellas
    y Natulim sal de acedera (ácido o base fuerte entre los dos primeros ingredientes).
    - Ojo: Asevi paellas tiene enlace de Amazon, pero no se enseña por ese filtro.
  - 3 no tenían tipo: Asevi Limpión Lavadoras, Somat limpiamáquinas y Nuncas muebles de madera.
  - **Tipos nuevos (alternativas 2026-10-14e):**
    - `limpiamaquinas` (Limpiadores de lavadora y lavavajillas).
    - `muebles-suelos` (Limpiadores de muebles y suelos).
    - `limpiacristales` (Limpiacristales; ahora sin productos, para lo que llegue).
    - "Básicos de limpieza" recoge además vinagre de limpieza, jabón de Marsella o en escamas y carbonato sódico.
  - Hogar pasa a 21 y ningún otro producto cambia de tipo.
  - La tabla se pasó a la app con `exporta_js.py` (`src/services/alternativas.js`): el escáner la usa en el próximo
    build. La lista de Alternativas ya los enseña sin build.
  - Los iconos de los tipos nuevos los añade Mariana en la app.
- Orden dentro de cada tipo: por marca y nombre. Sin rankings.
- Regenerar cada vez que cambie `catalogo.json` o el detector. Anotar aquí debajo cuántos
  entran por tipo y qué marcas tienen tienda oficial en Amazon.es.

### 2026-10-22 · Build 110 (0.2.54) publicado en la App Store: liberar `HASTA_BUILD`
Mariana confirma el 2026-10-22 que Apple aprobó el build 110 y ya está en la App Store. Ese build lleva
los dos arreglos del detector que retenían códigos en `HASTA_BUILD` (genera.py): la nota alemana de
perfume natural (2026-10-12) y la ficha 193 con aceites esenciales declarados (2026-10-14). **Encargo:**
vaciar `HASTA_BUILD` (Ben & Anna Cherry Blossom 4260491222954 y los 5 Ecodoo 3380380048180,
3380380048128, 3380390900607, 3380390900614, 3380380050787), regenerar `alternativas.json` con la
regresión de siempre y anotar aquí la versión. Las `alternativas.json` posteriores no necesitan nada más.
- **Hecho el 2026-10-23 (alternativas 2026-10-23a, 2.554 productos, 0 avisos)**: `HASTA_BUILD` vacío. Entran Ben & Anna Cherry
  Blossom, Ecodoo Gel para lavavajillas y Quitamanchas en spray. De los otros tres Ecodoo: el antical en spray y el gel WC no tenían
  tipo (ahora "antical", "desengrasante", "wc" e "inodoro" cuentan como Limpiadores de cocina y baño: entran también 8 de Sodasan,
  Sonett y Etamine du Lys que se quedaban sin tipo); el desengrasante de horno y barbacoa sigue fuera por la regla de corrosivos
  (hidróxido potásico de 2.º ingrediente). La regla de corrosivos no reconocía "Sulphamidic acid" (ácido sulfámico, el
  descalcificador de Dr. Beckmann): añadidas las grafías sulphamic/sulfamidic/sulphamidic/amidosulfonic. La tabla de tipos de la
  app cambia igual (va en el próximo build).

### 2026-10-23 · Enlaces de Amazon, tercera tanda (encargo de Mariana)
Alternativas es gratis para todo el mundo desde el 2026-10-20, así que el enlace de afiliada es la vía de ingresos
de la pestaña: Mariana pide **seguir enlazando**. Estado el 2026-10-23 (Alternativas 2026-10-21m, 2.541 productos):
**464 con enlace**, 309 dudosos, 489 sin ficha, 270 en `amazon_pendientes.json` (maquillaje) y **1.009 que nunca se
han buscado** (los que entraron con la quinta cola y las tandas de octubre: MAC 358, Lavera 121, Charlotte Tilbury 72,
e.l.f. 54, Weleda 36, Rimmel 36, Dr. Hauschka 33, Sonett 26, Bourjois 25, Matarrania 22…).

**Mismo método que las dos tandas anteriores** (decisiones del 07-10 y 12-10): solo el buscador restringido a amazon.es,
nunca se abre Amazon; ficha concreta del producto (`amazon.es/dp/<ASIN>`, otro tamaño vale), sin packs, sin cajas de
varias unidades, sin importación, y la ficha tiene que ser la de la tienda de marca ("Visita la tienda de…") vendida
por la marca, Amazon o una farmacia o vendedor de confianza. Lo que no cumple, a dudosos; lo que no está, a sin ficha,
para no repetirlo. Cupo de 200 búsquedas por turno: se va por turnos y cada turno publica una versión nueva de
`alternativas.json` (la app la coge sola, sin build).

**Orden, de más a menos ingreso probable:**
1. **Lo que no es maquillaje y nunca se ha buscado (≈ 380)**: cuerpo (36), multiusos (30), limpiadores faciales (25),
   protectores solares (24), cremas faciales (23), bálsamos (22), detergentes (22), máscaras (21), contornos (19),
   aditivos de colada (18), sérums (16), lavavajillas (16), geles de ducha (15), capilar (13), champús, tónicos,
   desodorantes, cremas de manos, básicos, limpiacristales, pastas de dientes… Hogar entero va aquí: son compras
   repetidas y hoy tiene 5 enlaces en 113 productos.
2. **Maquillaje, pero por LÍNEA, no por tono**: la app enseña un solo botón "Comprar" por línea (Ruby Woo ×20 tonos =
   una fila), y la ficha de Amazon de un tono deja elegir los demás. Así que basta **un enlace por línea** (el tono
   más vendido o el primero que salga), no 1.544 búsquedas: MAC, Charlotte Tilbury, e.l.f., Rimmel y Bourjois tienen
   tienda en Amazon.es. Sacar las líneas de `lineas.json` / el campo `linea` de cada producto.
3. **Repasar dudosos** solo si sobra cupo: desde la ampliación del punto 5 (07-10) vale una farmacia o un vendedor de
   confianza, no solo la marca; las marcas blancas de súper vendidas por revendedores siguen fuera.

Cada tanda: anotar aquí cuántos quedan y la versión, como en las anteriores. El campo `vendedor` sigue vacío (pendiente
de Mariana): no se puede saber sin abrir Amazon.

**Turno 1 (2026-10-23, alternativas 2026-10-23b): lo que no es maquillaje.** 359 productos que nunca se habían buscado (la cuenta
real tras la quinta cola), en 4 lotes por marca, 200 búsquedas. **92 con enlace, 111 dudosos, 150 sin ficha, 6 sin buscar** (4 de
Lavera y 2 de Dr. Hauschka/IFA Unnia: van en el turno siguiente). **Con enlace: de 464 a 556**; Hogar, de 5 a 18 (de 139).
- Tienda de marca en Amazon.es (vista en el buscador: /stores/ o "Visita la tienda"): Weleda, Biobel, Alma Secret, Ecodoo, Lavera,
  Dr. Beckmann, Sensilis; con página de tienda o vendedor (`srs`) de la marca: Dr. Hauschka, Matarrania, Leti, Phyto, Rilastil, Sodasan.
- **A dudosos por el punto 5** (sin tienda de marca confirmada): Sonett y Somat (los 13 que el agente había dado por buenos, entre
  ellos el detergente Color de Sonett, cuyo título no dice "Color"), Noreva, Dr. Bronner's, Marius Fabre, Beltrán, Clarins, Charlotte
  Tilbury, Ladival, René Furterer, L'Occitane, Ecover, Asevi, Ben & Anna, y las marcas blancas (Bosque Verde, Dia, Hacendado).
- Para repetir más adelante (el buscador nombra la ficha pero no da su /dp/): gamas nuevas de Lavera (Barrier Balance, Glow, Purify
  Me, Hydro Refresh, geles sólidos), Weleda Booster Drops Hidratante y Fluido solar Glow, Leti spray/gel de ojos/SPF 30, Matarrania
  tónico Eterna. Están en `amazon_sin_ficha.json` con la nota.
- **Quedan**: 663 de maquillaje nunca buscados (próximo turno: un enlace por línea) + 270 en `amazon_pendientes.json` + 6 sin buscar;
  420 dudosos y 639 sin ficha.

**Detergentes de ropa (2026-10-26, alternativas 2026-10-26a): de 2 a 6 con enlace.** Mariana vio que en "Detergentes para la
ropa" solo había dos enlaces (Ecodoo, caro; Lagarto, el pack de 2 × 150 g que es su unidad de venta, sin stock). Revisados los 24:
- **Sonett**, 4 fichas confirmadas por los ingredientes de la propia ficha: oliva lana y seda Sensitive (4007547305403 →
  B008IGBJAI), polvo Color Sensitive 1,2 kg (4007547102200 → B00CE5IUE2), polvo concentrado 1,2 kg (4007547101012 →
  B001ACVMJU) y líquido Color 1,5 L (4007547504202 → B00C3GVBNO). Sonett no tiene tienda de marca en Amazon.es y cada ficha la
  vende alguien distinto; **Mariana abrió las cuatro y las vende Amazon** ("el vendor es Amazon, o sea, es fiable"): pasan de
  dudosos a `amazon_verificados.json` con `vendedor: "Amazon"` y `fiable: true` (manda sobre la ficha automática). El líquido
  Sensitive solo está en garrafa de 10 L (B00LQUDVDG, 89,50 €): se queda en dudosos.
- Siguen sin enlace: Marius Fabre (sin tienda de marca; el líquido de copos no tiene oferta activa), Biobel 0 % (Biobel tiene
  tienda, pero la ficha es un "jabón de aceite de coco" y no se ha podido confirmar que sea nuestro detergente líquido 0 %), Sodasan
  (página de vendedor, sin ficha del Sensitive), L'Arbre Vert y Wipp Express (dudosos por identidad).
- **Wipp Express en polvo (8410436447324) sale de Alternativas (2026-10-27, alternativas 2026-10-27a).** Mariana pidió
  enlazarlo; al revisarlo, su lista oficial (portal de Henkel) lleva "Alcohols C13-15-Bran. And Lin. 7EO", un **alcohol
  etoxilado**, que en Hogar avisa (ficha "Alcoholes etoxilados y PEG"). No saltaba: el detector parte "7EO" en "7, EO" (coma
  entre cifra y mayúscula) y ningún alias casaba con la abreviatura de Henkel. **Arreglo:** alias "alcohols c13-15-bran. and
  lin. 7" (tal como queda el texto normalizado). Regresión sobre las 18.521 fichas: **1 cambio, el buscado**. Revisado el
  catálogo entero: es el único etoxilado de Hogar sin aviso (el desodorante Lactovit 0 % lleva "Isotridecyl Alcohol
  Ethoxylated" sin aviso de etoxilados, pero esa ficha es solo de Hogar y él ya tiene 6 avisos). **Necesita build** para que
  la ficha de la app lo enseñe; Alternativas ya no lo muestra. Lleva además un componente de perfume
  ("2-Metil-6-Metilenoct-7-En-2-Ol Derivado Dihidrico", dihidromircenol) que no es alérgeno declarable: sin "Parfum" ni
  alérgenos, ni la 5 ni la 193 saltan (es la decisión W pendiente: perfume de Henkel declarado componente a componente).

**Turno 2 (2026-10-24, alternativas 2026-10-24a): maquillaje, un enlace por línea.** 746 productos de 9 marcas (MAC, Kiko,
Charlotte Tilbury, Bourjois, Rimmel, e.l.f., Maybelline, L'Oréal, Lavera) agrupados en líneas: una búsqueda por línea y la misma
ficha para todos sus tonos (la nota dice de qué tono es la ficha). 4 lotes, unas 200 búsquedas. **230 con enlace, 131 dudosos,
337 sin ficha, 48 sin buscar** (33 líneas de Lavera: se acabó el cupo, vuelven a `amazon_pendientes.json`). **Con enlace: de 556
a 786.**
- **MAC**: el agente dejó las 13 líneas encontradas en dudosos por no ver tienda de marca, pero el encargo dice que MAC tiene tienda
  en Amazon.es y el buscador enseña su página de vendedor; las 7 líneas cuya única duda era esa pasan a enlace (Frost, Macximal
  Silky Matte, Macximal Sleek Satin, Pro Brow Definer, Colour Excess Gel Pencil, Extra Dimension Eye Shadow y Skinfinish: 119
  tonos). Siguen dudosas por otra razón Lustreglass y Dazzleshadow (ficha no disponible), Powder Kiss Hazy Matte (el título no dice
  Hazy Matte), Macximal Viva Glam (no hay ficha de esos tonos), Lip Pencil y Prep + Prime Lip (título de revendedor). 13 líneas sin
  ficha.
- **Kiko**: 11 líneas con enlace (44 tonos), 2 dudosas, 39 sin ficha (casi toda la gama nueva no está en Amazon.es).
- **Charlotte Tilbury**: aunque el encargo la pone con tienda, el buscador solo saca un revendedor ("BELLA by Cloud.Sales
  Cosmetics"): sus 12 líneas encontradas quedan en dudosos y 7 sin ficha. Su "Lápiz de ojos Walk of No Shame" no es un error del
  catálogo (es el lápiz de ojos berry de la web de la marca); en Amazon solo está el perfilador de labios Lip Cheat del mismo nombre.
- **Bourjois** (/stores/Bourjois): 7 líneas con enlace (12 tonos), 4 dudosas, 2 sin ficha. **Rimmel** (/stores/RimmelLondon): 17 con
  enlace, 3 dudosas (Turbocharged Glow, Thrill Seeker, Kind & Free Eye Definer: el título no nombra la línea), 6 sin ficha.
  **Maybelline**: 10 con enlace, 1 dudosa (Colossal Bubble: la ficha no dice waterproof). **L'Oréal**: 4 con enlace, 2 dudosas
  (Telescopic Waterproof/Lift, Volume Million Lashes Balm Brown). **e.l.f.**: 2 con enlace (vendidas por Amazon.es) y 10 sin ficha
  (Soft Glam, Power Grip, Smoky Kohl, Liquid Velvet… no están). **Lavera**: Soft Eyeliner con enlace; Signature Colour y Cream to
  Powder sin ficha.
- **Duda para Mariana**: L'Oréal **Blur Filler** "Delineador Difuminado Mate" (5 fichas) está como ojos-cejas; en Amazon la ficha
  ("Matte Blurring Liner") coincide en los tonos 485/530/535/601 y el agente cree que es perfilador de labios. No se ha cambiado.
- **Quedan**: maquillaje 235 sin buscar (179 en `amazon_pendientes.json`: essence 69, Lavera 48, Deliplus 26, Rituals 17…; y 56
  nunca buscados: Sensilis 13, Huda Beauty 9, Clarins 6, Dr. Hauschka 6, Too Faced 5, Dr. Bronner's 5…) + 6 que no son maquillaje
  (4 de Lavera, Dr. Hauschka, IFA Unnia); 551 dudosos y 976 sin ficha. Hogar sigue en 18 con enlace de 139.

**Turno 3 (2026-10-28, alternativas 2026-10-28a): lo nuevo de las colas quinta y sexta, y maquillaje por líneas.** 262
productos en 4 lotes (198 búsquedas): los 66 que no son maquillaje y nunca se habían buscado (casi todos de marcas nuevas:
Ziaja, Lierac, Kneipp, Filorga, RoC, Natura Siberica, Bioré, Babé…) y el maquillaje pendiente o nunca buscado, una búsqueda por
línea. **100 con enlace, 48 dudosos, 114 sin ficha. Con enlace en Alternativas: de 781 a 881.** No se buscan Deliplus, IFA Unnia
ni Bodyplus (marcas blancas: solo revendedores, no cumplen el punto 5). Las 52 líneas de maquillaje de Lavera, al turno 4.
- Nueva regla en las instrucciones de los agentes: "vendido por Amazon" cuenta como vendedor fiable sin tienda de marca
  (Mariana, 2026-10-26). Ningún fragmento del buscador lo dijo en este turno.
- **Tiendas de marca vistas ahora:** Ziaja, RoC, Natura Siberica, La Roche-Posay, Haruharu Wonder, essence, Lierac, Clarins, essie,
  Singuladerm, The Body Shop, Max Factor, Kneipp, The INKEY List, NYX. Página de vendedor (srs): Clinique, Filorga, Huda Beauty,
  Bioré, Ladival, Bioderma. **Sin tienda:** Rituals (y su maquillaje no está en Amazon.es: 0 de 17), Sisley, Mia Cosmetics, Babé,
  Bulldog, Too Faced, Organyc, SVR, Dr. Bronner's, Biotherm, Eucerin, Ozoaqua, Caudalie.
- **Ajustes de la revisión:** 7 dudosos cuya única duda era la tienda pasan a enlace porque la marca tiene página srs (criterio del
  turno 1): Clinique Pop Lip + Cheek Oil y Quickliner Intense, Huda Lip Contour 2.0 (2), Bioré tiras surtido 14, Filorga
  micelar (la URL lleva nuestro código) y Bioderma Atoderm Intensive Eye. Al revés, los miniesmaltes de essence: el agente puso a
  los 11 la ficha "Mini nail polish 01 Glow in the Dark"; solo vale para Glow in the Dark (9 a dudosos: cada mini es otro efecto).
- **Nombres corregidos en el catálogo (versión 2026-10-28-nombres; van a "actualizados" del índice):** Sisley "Gel de cejas
  Phyto-Sourcils Perfect" → **Lápiz de cejas** (la lista es de ceras); SKIN1004 "Polvo Vitamin C 96 Powder" → "Concentrado de
  vitamina C para mezclar con el sérum o la crema Vitamin C 96" (salía como polvos de maquillaje); Max Factor "Esencia con color
  Miracle Pure Hydratint" → "Base de maquillaje con color…" (salía en Tónicos). Regresión: mismas detecciones.
- **Avisos que quedan para revisar:** essence "esmalte de uñas gel" tonos 27–51 (18; sus códigos 4059729585… no son los de "gel
  nail colour" y ninguna ficha nombra esos tonos); Eucerin Anti-Redness Correctora (nosotros FPS 30, Amazon 25+: ¿fórmula
  anterior en Amazon?), Leti crema con color (Amazon SPF 20, nosotros SPF 30), Ladival barra labial (un resultado dice SPF 30),
  Essie "Top Coat Brillo" (30149397: no se sabe si es Good to Go o Let It Shine), Dr. Hauschka "Cuidado labial intensivo" (¿Lip
  Balm o Lip Care Stick?). Nuestros nombres salen de la fuente oficial; Amazon puede tener fichas antiguas.
- **Quedan**: maquillaje 74 en `amazon_pendientes.json` (Lavera 48, Deliplus 26) + 2 de marca blanca sin buscar; 591 dudosos y
  1.088 sin ficha. Hogar, 22 con enlace de 137.

### 2026-12-04 · Saigu Cosmetics — CARGADA por Maquillalia como fuente única (decisión de Mariana) — catálogo 2026-12-04-saigu
**Mariana, 2026-12-04: "Obvio vamos con esta info que tenemos ya".** Excepción a la regla de la segunda fuente idéntica: la
web de la marca está tras verificación antibots, Industrial Beauty dio 429 e INCI Beauty, Cloudflare (no se reintentaron);
Dulce Calvo y Douglas no dan lista; INCIDecoder tiene 3 productos pero con otra versión de la fórmula. **Fuente: Maquillalia**
(categorías de Saigu, 113 fichas, todas con `gtin13` 8437019…/8437031…; pestaña "Ingredientes"). Entran **85 códigos en 45
entradas** (regla de tonos: misma lista juntos; si cambian pigmentos u otros ingredientes, entrada aparte con el tono en el
nombre; ediciones Mediterranean Glam/Glow aparte). Fuera **28 sin lista** (Barra de labios Velvet Aitana/Elena/Gala/Paz/Victoria,
Melting Glow normales, Lápiz de labios Bloom/Bright Red/Chai/Hot tea/Vintage Rosé, colorete Audrey, sombras One Touch Atenea/
Hera/Venus, lápices Mocha Brown y Satin Bronze, edición Golden Plum, packs y set).
- **Limpieza de las listas** (transcripción de la tienda con erratas): "HYALURONA-TE", "TOCO-PHEROL", "GLYCERVLBEHE-NATE",
  "Cl/Ci 77…" → "CI", "BETA SISTOSTEROL" → Beta-Sitosterol, "CARPYLYL" → Caprylyl, "PHYTOS-TERYL…STEAR YL", "COMMUNISSEEDOIL",
  "ISOSTERAYL", "PEELCERA", "CERIFE-RA", "TETRASTEARATETRIACETATE"…; fuera "INCI:", "INGREDIENTES:" y "Peso… PAO…". La paleta
  Terra trae tres listas (mate, negra, metálicas): se unen sin repetir. "[+/- …]" se conserva (colorantes según tono).
- **Nombres**: "Polvos translúcidos efecto terciopelo" con la grafía de la marca (Maquillalia: "traslúcidos"). El bálsamo labial
  sin tono y sin colorantes: "(sin color)".
- **Detector 2026-11-28a**: limpios 23 entradas (corrector, iluminadores, brillos Melting Plump, perfiladores Perfilado Sedoso,
  lápices Delineado Infinito, máscara Click & Long, sombras One Touch y Matte, paleta Terra, bálsamo sin color). Con "aroma"
  (fragancia en maquillaje, sabor en labiales) o "parfum": bases, coloretes, bronceadores, labiales Velvet/cremosa/Melting Glow,
  bálsamos con color, sérum, elixir, gel y aceite. Polvos translúcidos: dióxido de titanio en polvo suelto. Revisión de falsos
  positivos y negativos: la etil vainillina (aroma con nombre) no avisa, como la esencia de almendra. **Dudas para rediseño**:
  el `soloSiNombre` del dióxido de titanio solo acepta "translúcidos", no "traslúcidos" (las dos grafías son correctas); la
  máscara Click & Long lleva Polyurethane-99, que no está en la ficha de microplásticos (sí -11 y -33; probablemente es un
  formador de película, no una partícula).
- **Alternativas 2026-12-04a**: +23 de Saigu (2.449 → 2.472), no sale ninguna. Sin enlace de Amazon (no tiene fichas propias en
  amazon.es). Fechas con el arreglo del clon superficial.
- **Si llega la foto de una usuaria** y la lista no coincide con la de Maquillalia, manda la foto.
- **Revisión de falsos positivos y negativos (2026-12-04, catálogo 2026-12-04-saigu-b)**, ingrediente a ingrediente en las 45
  entradas: **positivos, 0 falsos** (solo saltan "Aroma", "Parfum" y CI 77891 en los polvos sueltos, todos reales).
  **Negativos**: (1) **Nylon-11** (Barra de labios cremosa Vega y Barras Velvet) no salta: la ficha de microplásticos tiene
  nylon-12, -6, -66, -6/12, -611 pero no nylon-11 → **falso negativo, alias para rediseño** ("nylon-11, nylon 11, polyamide-11").
  En todo el catálogo solo lo llevan esos 2 y ya tenían aviso (aroma): Alternativas no cambia. (2) Polyurethane-99 (máscara Click
  & Long) y (3) "traslúcidos": ya apuntados arriba. Sin aviso y correcto: etil vainillina, CI 15850/19140/42090 (en cosmética no
  hay ficha de colorantes), bakuchiol, caléndula, alcohol, fenilpropanol, ácido p-anísico, benzoato y sorbato.
  Erratas que quedaban, corregidas: "FRUIT CERTA", "COMMUNIS SEEDOIL", "Dimer Dilinoleyl Dimer, Dilinoleate" (partido en dos) e
  "Isostearyl/ Cetyl/ Stearyl" (5 entradas). Limpios y Alternativas, igual.

#### (nota anterior, mismo día)
2026-12-04 · Saigu Cosmetics (España, maquillaje natural) — pedido de Mariana: NO SE PUEDE cargar por ahora
`saigucosmetics.com` es Shopify (daría lista y EAN por producto), pero responde con verificación antibots ("Verifying your
connection…") ya al sitemap: **no se salta ni se reintenta**, ni se prueban otros dominios de la marca. Sin otra fuente con
lista + código: no está en Open Beauty Facts (0), ni en Douglas España; INCIDecoder tiene algunas listas (corrector, base
fluida) pero sin EAN y es fuente de terceros. Vías: (1) que la marca mande sus fichas (INCI + EAN), con correo redactado y
enviado solo con el OK de Mariana; (2) aportaciones con fotos de las usuarias, producto a producto.

### 2026-11-28 · Fino Premium Touch Mascarilla capilar 230 g (`4550516493583`), aportación con fotos — catálogo 2026-11-28-fino
Marca nueva `fino` ("Fino (Fine Today)", antes Shiseido; Japón). Fotos de Storage (`4550516493583_1795895976331.jpg` y
`..._trasera_1795895978022.jpg`); el código impreso en la foto casa. **La etiqueta solo trae la lista en japonés** (成分, versión
`M110980-202`); se pasa a INCI con las equivalencias estándar de los nombres japoneses (水 Water, ソルビトール Sorbitol, イソペンチル
ジオール Isopentyldiol, アルキル(C12,14)オキシヒドロキシプロピルアルギニンHCl = Hydroxypropyl Arginine Lauryl/Myristyl Ether HCl,
加水分解コンキオリン Hydrolyzed Conchiolin Protein, BG Butylene Glycol, EDTA-2Na Disodium EDTA, 香料 Fragrance, **黄5 = 黄色5号 =
CI 15985** (amarillo anaranjado, no la tartracina)…), en el mismo orden. **INCIDecoder tiene otra versión** de la fórmula (con
Hydrogenated Rapeseed Alcohol y Polyquaternium-64, sin ácido salicílico, EDTA, amodimeticona ni glicerina): los nombres que
comparten casan con la traducción, pero manda la etiqueta de este envase. Avisos (detector 2026-11-19a): fragancia (Emergente
por aclarado), BHT, fenoxietanol (Emergente por aclarado) y ácido salicílico ("otros riesgos"). Sin falsos positivos ni
negativos. Fuera de Alternativas (perfume). Regresión: limpios.json igual.

### 2026-11-28 · Cien (Lidl): dos cremas de día, aportaciones con fotos — catálogo 2026-11-28-cien
Fotos de Storage (`4056489576334_…` y `4335619259973_…`, frente y trasera), listas leídas con zoom, enteras y legibles.
- **Cien Gold Crema hidratante de día 24K 50 ml** (`4056489576334`; el código, del escaneo: no sale en la foto). Avisos:
  fragancia no divulgada y **galaxólido (HHCB)** ("Hexamethylindanopyran", su nombre INCI). Lleva también OTNE ("Tetramethyl
  Acetyloctahydronaphthalenes", almizcle amaderado sintético), que no tiene ficha en el detector; la fragancia ya sale.
- **Cien HydraIntense Gel de día ácido hialurónico 50 ml** (`4335619259973`, el mismo código impreso en la foto). Fabricante
  WIN COSMETIC GmbH & Co. KG. Avisos: fragancia no divulgada y eugenol (más alérgenos de perfume: limoneno, alfa-isometil
  ionona). "Simmondsia Chinensis Seed Oil" tal cual en la etiqueta.
Revisión de falsos positivos y negativos con el detector 2026-11-19a: ninguno. Ninguna va a Alternativas (llevan perfume).
Regresión: ninguna ficha anterior cambia (limpios.json igual).
- **Añadido el mismo día (2026-11-28-cien-serum): Cien Gold Sérum facial 24K 30 ml** (`4056489576358`; el código, del escaneo).
  Avisos: fragancia no divulgada y galaxólido (HHCB); lleva también OTNE. Sin falsos positivos ni negativos. Fuera de Alternativas.

### 2026-11-23 · Bam Boo! Lifestyle y Ylux/Uiixol (México): ¿más productos? — no, sin fuente
Dos aportaciones aprobadas a mano por Mariana con la lista literal de la foto (Bam Boo! Jabón íntimo `7506489900051`, con
"fragancia"; Ylux Jabón vegetal hecho a mano `4973513134639`, con "sabor almendras"). Mariana pidió ver si se podían cargar
más productos de las dos marcas para Alternativas. **No:** `bamboolifestyle.com.mx` (la web impresa en la caja, de Onnea
Geld S.A. de C.V.) es hoy un dominio aparcado (`/lander`, sin productos); de Uiixol Productos con Conciencia (Ylux) no hay web
propia, solo una ficha de Sanborns México sin lista. Las dos son marcas mexicanas que no se venden en España ni Portugal
(ni en Amazon.es), así que tampoco servirían como alternativas para las usuarias. Si llegan más fotos, se cargan por la
etiqueta como cualquier aportación.
**Cargados en el catálogo (2026-11-23-jabones-mx)** para corregir la aprobación manual: Mariana aprobó el de Bam Boo! con un
texto equivocado (el de otra aportación), y al importar desde Novedades la ficha del catálogo sustituye la aprobada a mano.
- Bam Boo! Lifestyle (`bamboolifestyle`) "Jabón íntimo" `7506489900051`: lista literal de la trasera; aviso: fragancia no
  divulgada (la etiqueta dice "fragancia").
- Ylux (`ylux`) "Jabón vegetal hecho a mano de almendra (100 g)" `4973513134639` (el código del escaneo; prefijo de Japón en un
  jabón mexicano): lista literal ("Ingredientes Naturales…"); sin avisos. "Sabor almendras" no se toma por fragancia no
  divulgada: nombra su origen, como un aceite esencial (decidido con Mariana el mismo día). El texto de la aportación traía
  "Parfum / Aroma", agua e hidróxido de sodio y explicaciones que la etiqueta no dice. Limpio, pero sin tipo en `tipos.py`:
  no sale en Alternativas.

### 2026-11-23 · EcoTools "Esponja corporal de luffa" (`0079625071191`), aportación con fotos — catálogo 2026-11-23-ecotools
Fotos de Storage (`0079625071191_1795440603785.jpg` y `..._trasera_1795440606904.jpg`): esponja corporal de luffa de EcoTools
(ítem 7119, importador mexicano Biologic Group); el código de la foto casa (0 79625 07119 1). Primero se dejó fuera como
accesorio sin lista; **Mariana, 2026-11-23: "si tiene código de barras y tiene ingredientes, ¿por qué no entrar?"**. Entra
con su composición de la etiqueta ("made from natural loofah plant"): `Luffa Cylindrica (planta de luffa natural)`. Marca
nueva `ecotools`. Cuidado personal (por el nombre, "corporal"). Sin avisos. **Regla desde ahora:** un accesorio de un solo
material natural declarado en la etiqueta (luffa, konjac, sisal…) entra igual; brochas y esponjas de plástico sin
composición, no. No va a Alternativas: no tiene tipo en `tipos.py` (no hay tipo de esponjas). Con un solo ingrediente la app
no abre la ficha del catálogo sin importar (pide 2 o más si no es aportación aprobada): hay que importarlo desde Novedades.

### 2026-11-23 · Carlota Natural "Quinoa con verduras, manzana y curry" 350 g (`8437015941233`) — catálogo 2026-11-23-carlota
Aportación con fotos (Storage `8437015941233_1795439900106.jpg` y `..._trasera_1795439902400.jpg`). **Primer alimento del
catálogo**; no está en Open Food Facts. Lista de la trasera, literal (en la etiqueta "sal. pasta": es una coma). Marca nueva
`carlota` ("Carlota Natural"). Detector 2026-11-19a como Alimentación: sin disruptores ni otros riesgos; "a tener en cuenta":
emulsionantes (polisorbato 60). **`procesado: 4`** (emulsionante y almidón modificado; la app calcula lo mismo de la lista).
**Campo nuevo `categoria`** en la entrada del catálogo (Mariana, 2026-11-23: "categorízalo tú en Alimentación"). Sin él la app
deducía la categoría del nombre y lo que no es Hogar caía en "Cuidado personal": un alimento salía analizado como cosmético y
sin escala de procesado. Ahora:
- Lo hizo rediseño en paralelo (2026-11-23): la entrada admite `categoria` ("Alimentación", "Hogar" o "Cuidado personal") y
  `procesado` (1-4, opcional); `herramientas/indice.mjs` los pasa a las fichas como `c` y `p`; la app (`fetchFichaCatalogo`
  y la importación desde Novedades, `contributions` con `categoria`/`procesado`) los respeta antes que el adivinador.
  **Necesita build** para que la usuaria lo vea. Sin `procesado` la app lo calcula de la lista (`procesadoDesdeLista`).
- `limpios.mjs` usa `p.categoria` antes que el nombre (si no, la quinoa entraba en Alternativas como cosmético limpio).
- **Todo alimento que entre al catálogo lleva `categoria: "Alimentación"` y `procesado`.**
De paso, el respaldo de la app (`catalogoInci.js`) se puso al día con lo que faltaba desde el 2026-11-15: Revival de Deliplus,
Korres Velvet Skin Drink (marca nueva en el respaldo), `8436617752681` en las Eco Pastillas 6 en 1 de Natulim y el Skip
renombrado "· Limpieza Profunda" con `8720181413308`. JS y JSON: 0 diferencias. Alternativas no cambia (2.732 limpios, igual).

### 2026-11-22 · Synchroline Rosacure Intensive SPF 30 (`8023628900899`) — DESCARTADO (Mariana)
Aportación de fotos sin la lista de ingredientes (frente y un lateral con el modo de uso; CE 0373, producto sanitario).
La web de la marca no publica el INCI completo. Mariana, 2026-11-22: se quita, también de Buscados. No volver a buscarlo
salvo que llegue una foto con la lista.

### 2026-11-19 · Detector 2026-11-19a de la app → Alternativas 2026-11-19a: entran 13, no sale ninguno
Cambios del detector en la app (revisión del 2026-11-19): PFAS cosméticos en la ficha 189 (perfluorooctyl triethoxysilane,
C9-15 fluoroalcohol phosphate, polyperfluoromethylisopropyl ether, perfluorodecalin…), "natural origin fragrance" (y
"origine naturelle", "origem natural") ya no dispara perfume no divulgado, copolímeros de estireno excluidos de la ficha
80, Lilial (56) pasa a Alto. Regresión sobre el catálogo: 29 cambios, todos esperados. `gen_products.py` ahora sustituye
también el `import` de `./cacheDisco` (caché en disco del índice, nueva en la app). **Entran en Alternativas** los 12 de
Alma Secret que llevaban "**Natural origin fragance" como nota a pie de lista (eran falsos positivos) y el sérum de
pestañas Revival de Deliplus (nuevo). No sale ninguno: los tres con PFAS (Magic BB, Clinique Superbalanced, LetiAT4) ya
estaban fuera por otros avisos. `verifica.mjs`: 2.449 productos, 0 avisos.
**Ojo con `fechas.py` en un clon superficial** (este tiene historial desde el 24-10-2026): ponía esa fecha a los 2.436
productos. Se conservaron las fechas publicadas en el alternativas.json anterior y solo los 13 nuevos llevan fecha nueva.

### 2026-11-17 · `fichas/NNN.json`: la ficha de cada código, para que la app abra lo del catálogo sin importar
Mariana buscó "Serum revival" en la app: salía en el buscador (viene del índice) y al tocar "Analizar" se quedaba en
"Analizando…". Causa: la ficha de producto solo miraba las aportaciones aprobadas (lo que ella importa desde Novedades) y
Open*Facts (sin tope de tiempo). Desde esta versión `herramientas/indice.mjs` escribe también **`fichas/NNN.json`** (NNN =
tres últimos dígitos del código; 1.000 archivos de ~18 KB) con `{ n, m, k, inci, lp, i }` por código, y la app los lee por
código al abrir una ficha sin aportación aprobada (`fetchFichaCatalogo` en `products.js`). Importar desde Novedades sigue
haciendo falta para la foto de Open*Facts, los nombres alternativos y la tarjeta "Ya tenemos lo que buscaste" (que mira
`contributions/`). **Regenerar siempre con `node herramientas/indice.mjs`** (ya lo hace al mismo tiempo que el índice).

### 2026-11-16 · Dos aportaciones a mano y tres códigos sin resultado de una misma usuaria (versión 2026-11-16-korres)
- **Korres "korres santorini grape" (aportación a mano, foto de la caja griega "Velvet Λάδι Προσώπου")** = **Santorini Grape
  Velvet Skin Drink 30 ml**, aceite facial seco; es el código **5203069098789** que la misma usuaria escaneó sin resultado
  (upcitemdb, Amazon, Flaconi, Lafayette lo dan para ese producto). **Marca nueva** con solo este producto: korres.com,
  incidecoder, ulta y las tiendas no se abren desde la sesión (red cerrada), pero el buscador confirma que la lista de
  korres.com lleva c13-15 alkane, cocoglycerides, octyldodecanol, isoamyl laurate, coco-caprylate, hydrogenated ethylhexyl
  olivate, alcohol denat., crambe abyssinica seed oil, aceites de uva, oliva y girasol, resveratrol y conservantes. Entra con la
  lista de la caja que tecleó la usuaria, corregida: "actyldodecanol" → Octyldodecanol, "olivarte" → Olivate, "olea europaea,
  fruit oil" → Olea Europaea Fruit Oil, "vitis vinifera, water" → Vitis Vinifera Fruit Water, "glycerin soja oil" → Glycine Soja
  Oil, "olive oilunsaponifiables lactic acid" → Hydrogenated Olive Oil Unsaponifiables, Lactic Acid. Korres tiene dos fórmulas en
  circulación (la de la web americana, más corta, sin octyldodecanol); esta es la de la caja. Aviso: fragancia no divulgada.
  **Pendiente**: abrir la marca entera cuando se pueda leer korres.com o gr.korres.com. Mariana, en Revisar: pegar la lista
  corregida y aprobar.
- **Deliplus "deliplus serum revival"** = **Sérum de pestañas y cejas Revival Deliplus** (tienda.mercadona.es, producto 21508).
  La aportación trae solo el texto de reclamo ("ácido hialurónico y péptidos, extracto de algas"), no la lista; la foto es el
  frente del tubo. **Entra en la versión 2026-11-16-revival con la etiqueta de tienda.mercadona.es que mandó Mariana** (foto
  de la trasera: código **8402001040719**, 8,5 ml, fabricante Wecolors, Barcelona). Sin avisos: "Riesgo bajo". Va a Alternativas
  si su tipo existe. Mariana, en Revisar: rechazar la aportación a mano (el producto ya está con código) o pegar esta lista.
- **8436617752681** = Natulim Eco Pastillas Lavavajillas 6 en 1 (30 pastillas): envase nuevo del producto que ya estaba con
  8436617752667 (saviacanaria y Farmacia Tei lo dan para el mismo producto). Código añadido a la ficha; misma lista
  (natulim.com/pages/ingredientes).
- **8720181413308** = Skip detergente líquido **Limpieza Profunda 40 lavados 1,8 L** (Tarraco: EAN y DUN; la promo de
  Unilever lo llama "SKIP LIQ CORE LIMPIEZA PROFUNDA 40W"; Arenal lo vende como "Core Active Clean"). Es el envase de España
  del **Active Clean** que ya estaba con la etiqueta portuguesa (lista parcial, `listaCompletaEn: wiop.unilever.pt`). Código
  añadido a esa ficha y nombre "Skip Active Clean · Limpieza Profunda" para que se encuentre con el nombre español. Si la
  etiqueta española difiere (MIT en vez de BIT, como pasa en otras variantes), se separa como las demás.
Regresión no pasada (la marca nueva solo trae un producto y el detector da fragancia, como en la app).

### 2026-10-29 · Aportaciones con fotos, leídas desde Storage (versión 2026-10-29-aport2): 4 entran, 1 código pendiente
**Cómo se ven ahora las aportaciones nuevas sin que Mariana las pegue:** Firestore (`contributions`) solo se lee con sesión, pero
las fotos están en Storage con `allow read: if true` (storage.rules). Listado público del bucket:
`https://firebasestorage.googleapis.com/v0/b/nura-app-60b35.firebasestorage.app/o?prefix=contributions%2F` → nombres
`contributions/<código>_<ms>.jpg` y `contributions/<código>_trasera_<ms>.jpg`; cada foto se baja con `…/o/<nombre codificado>?alt=media`.
Se cruzan los códigos con el catálogo. No se lee ningún dato de la usuaria (ni correo ni uid): solo código y fotos.
El 2026-10-29 había 4 aportaciones nuevas con frente y trasera, todas de una tienda (balda con precios):
- **3666057115288 — Clarins "Bálsamo calmante para después del sol After Sun, rostro y cuerpo (150 ml)"** (Baume Apaisant Après
  Soleil). Lista de la caja (sin "[S1329C]"). Aviso: fragancia no divulgada. Clarins ya tenía la Mascarilla para después del sol.
- **0602004145123 — Benefit "Aceite limpiador desmaquillante para poros The POREfessional Get Unblocked (45 ml)"**. **Marca
  nueva** (benefitcosmetics.com está tras Akamai: era una de las 34 sin fuente; ahora entra por la etiqueta). Lista de la caja
  (sin "N° 17004"). UPC de Benefit con 0 delante, el que da el escaneo. Aviso: fragancia no divulgada.
- **0810912037489 — Sol de Janeiro "Loción corporal hidratante Body Badalada Vitamin-Infused Lotion Cheirosa 62 (400 ml)"**.
  Envase europeo (DIST. Biorius, EU Wavre). Lista de la trasera; el código, del escaneo (no sale en la foto). Avisos: fragancia,
  fenoxietanol, salicilato de bencilo.
- **Sol de Janeiro "Loción corporal refrescante Body Badalada Skin Refresh Water Lotion Cheirosa 48 (400 ml)"**: entra con el
  código **impreso en la misma foto que la lista, 0810196840577** ("8 10196 84057 7"). **Ojo: la aportación es del código
  0810196840614**, que NO es el de este bote (otro tamaño, otro tono de la gama o la etiqueta de la balda). **Mariana,
  2026-10-29: "utiliza el que sale en la foto, porque fue ese"**: el producto es este bote y se queda con 0810196840577; el
  0810196840614 no se ata a nada (su aportación se rechaza en Revisar). Avisos: fragancia, fenoxietanol.
Regresión: 0 cambios. Ninguno va a Alternativas (todos llevan perfume).

### ~~2026-10-29 · Aportación con fotos: 3666057443251~~ — RESUELTO (versión 2026-10-29-aport): Clarins Lip Comfort Oil 03 Cherry
Frente: caja de Clarins "Lip Comfort Oil", 7 ml (no dice el tono). Trasera: la lista entera, legible. El código, del escaneo de la
usuaria; clarins.es da ese gtin13 para el tono **03 Cherry** (en la quinta cola solo entró el 04 Pitaya: el resto de tonos quedó a
la espera del criterio de tonos de Clarins; ahora hay etiqueta de este tono). Lista de la caja: Polyglyceryl-2 Isostearate/Dimer
Dilinoleate Copolymer, Simmondsia Chinensis (Jojoba) Seed Oil, Dilinoleic Acid/Butanediol Copolymer, Rosa Rubiginosa Seed Oil,
Caprylic/Capric Triglyceride, Corylus Avellana (Hazelnut) Seed Oil, Diisostearyl Malate, Castor Oil/IPDI Copolymer, Tocopheryl
Acetate, Parfum/Fragrance, Vanillin, CI 15985/Yellow 6 Lake, CI 17200/Red 33 Lake, CI 15850/Red 7 Lake, CI 45410/Red 27, Rose
Ketones (sin el código de fórmula "[01M4050-03]"). Misma base que el Pitaya, otros colorantes. Entra en Clarins como "Aceite labial
Lip Comfort Oil, tono 03 Cherry". Aviso: fragancia no divulgada. Regresión: 0 cambios.

### 2026-10-25 · Aportaciones de SOLO FOTOS desde la app (frente y parte de atrás)
Muchas webs de marca bloquean a los bots (reCAPTCHA), así que Mariana pide que, cuando el escáner no encuentra un
producto, la usuaria haga **dos fotos** (frente con nombre y marca; parte de atrás con la lista de ingredientes y el
código). La app las guarda como aportación pendiente **sin texto** (`soloFotos: true`): a propósito **no se usa la
OCR del móvil**, que no acertaba y colaba listas falsas que salían "limpias". Las fotos están en Storage y son públicas.

**Cómo llegan aquí:** Mariana pulsa en el panel "Copiar las N con fotos para el catálogo" y pega en este chat líneas
`código | nombre | fecha | foto frente | foto trasera` (URLs de firebasestorage.googleapis.com).

**Qué hacer con cada una:** abrir la foto de atrás y **transcribir la lista tal cual está en la etiqueta** (es la lista
oficial: la etiqueta del envase manda tanto como la web), identificar marca y nombre con la del frente, y curar el
producto como cualquier otro: ficha en `catalogo.json` bajo su marca con ese código, regresión, versión. Si la foto
no deja leer la lista entera, **no entra** (regla de siempre: sin INCI completo no hay producto) y se anota aquí para
pedirle otra foto. La aportación de la app se aprueba después desde el panel con la lista ya transcrita, o se importa
con el catálogo como el resto.

### 2026-10-27 · Trietanolamina (TEA) pasa a "otros a tener en cuenta" en cosmética (decisión de Mariana)
Tras una revisión independiente de los 3.412 ingredientes distintos de Alternativas (2.649 productos) buscando
falsos negativos: ninguna familia de disruptores conocida aparece en las listas (parabenos, ftalatos, benzofenonas,
ciclosiloxanos, triclosán, BHT/BHA, filtros UV señalados, lilial, liberadores de formaldehído, isotiazolinonas,
almizcles, PFAS, resorcinol, kójico, salicílico, fenoxietanol, talco, aluminio, retinoides…). Lo único que Mariana
decide añadir: **trietanolamina** como "otro a tener en cuenta" (no hormonal, no cuenta para el índice; se lista por
las nitrosaminas, mismo rigor que la DEA). Commit de la app en la rama de rediseño (`src/data/ingredients.js`,
ficha "Trietanolamina (TEA)", solo Cuidado personal; sin alias "TEA" suelto para no casar con "tea tree"/"green tea").
Regresión sobre el catálogo: 563 fichas ganan la nota, nada más cambia. **Necesita build** para verse en la ficha.
**Encargo:** regenerar `alternativas.json` con el detector nuevo (salen 13 productos: solares de La Roche-Posay y
Vichy, el desmaquillante suave de ojos de Avène, The Ordinary Ascorbyl Glucoside, Garnier Delial Kids roll-on,
Haruharu Wonder PHA, Kyrey gel de pies…) y anotar aquí la versión. No va a HASTA_BUILD: aquí se quitan productos,
no se añaden.
Queda sin cambiar, por decisión de Mariana: el perfume declarado como de aceites esenciales naturales (143 productos
de Lavera, Dr. Hauschka, Weleda, Ben & Anna, Cocunat, Alma Secret y Dr. Bronner's) y la avobenzona (19 solares).
**Hecho el 2026-10-27 (alternativas 2026-10-27b, 2.636 productos; antes 2.649).** Detector de la rama con el commit 6dc13d90.
Regresión sobre las 18.521 fichas: **563 cambios, todos "+ Trietanolamina (TEA)"**, nada más. Salen 13 de Alternativas: La
Roche-Posay ×7 (Anthelios Dermo-Pediatrics Loción Wet Skin, Family Spray, Leche Hidratante Eco-sostenible, UVMune 400
Dermo-Pediatrics Fluido, Loción y Spray, UVMune 400 Fluido Antimanchas), Vichy ×2 (Liftactiv H.A. Cuidado de Ojos y Pigment
Specialist B3 Contorno de Ojos SPF50+), Avène Desmaquillante suave de ojos, The Ordinary Ascorbyl Glucoside Solution 12 %,
Garnier Delial Kids Sensitive Advanced Roll-On y Kyrey Gel Refrescante Pies y Piernas; 9 de ellos tenían enlace de Amazon.
**Ojo:** el encargo nombraba "Haruharu Wonder PHA", pero el Sérum exfoliante Centella 3 % PHA (8809532221646) no lleva
trietanolamina y sigue en Alternativas; ningún producto de Haruharu sale.

### 2026-11-01 · Huecos del detector cubiertos antes del build 113 (encargo: regenerar Alternativas)
Revisión pedida por Mariana. La app (rama de rediseño, `src/data/ingredients.js`) añade:
- **Disruptores:** 3-bencilidenalcanfor (3-BC, prohibido UE 2015) y "otros liberadores de formaldehído" (glioxal,
  bencilhemiformal, Bronidox, polioximetileno urea, dimetil oxazolidina).
- **Otros riesgos (no hormonales):** piritiona de zinc (prohibida 2022, Repr. 1B), PHMB / poliaminopropil biguanida
  (Carc. 2), salicilato de metilo (Repr. 2, restringido 2023); en Alimentación, aromas de humo (EFSA 2023) y grasas
  parcialmente hidrogenadas (trans).
- **Otros a tener en cuenta:** arbutina / alfa-arbutina / desoxiarbutina (libera hidroquinona), IPBC y Lyral/HICC.
- Galato de propilo acepta también E311/E312 (octil y dodecil galato).
Regresión sobre las 18.543 fichas: 147 cambios, todos añadidos de estas fichas (IPBC 56, salicilato de metilo 43,
arbutina 21, PHMB 14, liberadores 5, piritiona 3, dodecil galato 3, Lyral 2). Ninguna detección perdida.
**Encargo:** regenerar `alternativas.json` con el detector nuevo de la rama. Salen **15 productos**: 4 por PHMB
(desmaquillantes y agua micelar de Garnier, L'Oréal Paris, La Roche-Posay y Uriage) y 11 por arbutina (Anua, COSRX,
SkinCeuticals, Sesderma, Beauty of Joseon, Martiderm…). No va a HASTA_BUILD (se quitan, no se añaden). Anotar la versión.
**Hecho (alternativas 2026-11-01a, detector de la rama en `dc354672`):** de 2.636 a 2.621, salen exactamente esos 15:
- PHMB (4): Garnier Desmaquillante de Ojos 2 en 1 `3600541361249`, L'Oréal Paris Agua micelar pieles normales y secas
  `3600523330133`, La Roche-Posay Desmaquillante de Ojos Waterproof `3433422401907` y Uriage Desmaquillante de ojos
  bifásico `3661434003691`.
- Arbutina (11): Anua Rice Enzyme Cleansing Powder `8809640735462`, Niacinamide 10 + TXA 4 `8809640734526`, Rice Ceramide 7
  `8809640734861` y Rice 70 Glow Milky Toner `8809640735455`; COSRX Azelaic Acid 10 B5 Cream `8800311122239`, 5 PDRN
  Collagen Serum `8800311121423`, One Step Original Pad `8800311121584`, 5 PDRN B5 Toner `8800311121416` y Alpha-Arbutin
  Hydrogel Mask `8809598457249`; Beauty of Joseon Glow Deep Serum `8809738312728`; Isntree Hyper Niacinamide 20
  `8809800940774`. (SkinCeuticals, Sesderma y Martiderm están entre las 21 fichas con arbutina del catálogo, pero no
  estaban en Alternativas.)
- No entra nada nuevo; ningún producto restante lleva arbutina, PHMB, IPBC, salicilato de metilo, piritiona, glioxal ni 3-BC.
  Los boratos del 2026-10-30 tampoco quitan nada (Micolor y KH-7 no estaban).
**Para el detector de aquí (alias):** un alias con coma ("5-bromo-5-nitro-1,3-dioxane") se parte en dos al cargarse y el
trozo "3-dioxane" casaba con el "2,2-dimethyl-1,3-dioxane-5-ol" de las cápsulas de Marcel's Green Soap. Escribir esos
alias sin la coma ("bromo-5-nitro"). Y "pentanedial" (glutaraldehído) casaba por errata con el humectante
"1,5-pentanediol": añadido `excluyeSi`.
**Decisiones que quedan para Mariana** (no añadidas): aceite mineral en labiales (171 productos de Alternativas),
dióxido de titanio en polvos sueltos y sprays (3), abrillantadores ópticos de Hogar, emulsionantes alimentarios
(E433, E466), aceite de palma refinado (3-MCPD / glicidil ésteres) y cocamidopropil betaína (alérgeno, 32).

### 2026-11-01 (tarde) · Cinco fichas más por decisión de Mariana ("los cinco") — encargo: regenerar Alternativas
Tras la revisión de huecos, Mariana decide añadir también lo que tiene estudios aunque no sea hormonal ni esté
clasificado por ley. Van en la app (rama de rediseño, `src/data/ingredients.js`), **sin tocar el índice**:
- **Otros a tener en cuenta (Cuidado personal):** aceite mineral y ceras de petróleo **solo en labiales** (MOAH;
  EFSA, BfR) y cocamidopropil betaína (alérgeno de contacto, como los sulfitos o los acrilatos).
- **Otros riesgos (Cuidado personal):** dióxido de titanio **solo en polvos sueltos y sprays** (inhalación; IARC 2B).
- **Otros a tener en cuenta (Alimentación):** emulsionantes (polisorbatos E432-E436 y carboximetilcelulosa E466) y
  aceite de palma refinado (3-MCPD y glicidil ésteres; el virgen o rojo queda excluido con `excluyeSi`).
**Novedad en el detector:** campo `soloSiNombre` (expresión regular sobre el NOMBRE del producto) en fichas de
"otros" y "otros riesgos", y **`matchOtrosRiesgos(texto, categoria, nombre)` acepta ahora el nombre como tercer
argumento**: `limpios.mjs` y `verifica.mjs` de aquí tienen que pasarle `p.nombre` (como ya hacen con `matchOtros`),
si no, el dióxido de titanio de polvos y sprays no se detecta en la regresión del catálogo y Alternativas quedaría
desalineada con la app.
Regresión sobre las 18.547 fichas: cocamidopropil betaína 2.066, aceite mineral en labiales 718, dióxido de titanio
en polvo/spray 32 (tras excluir esmaltes "Mist Grey", prebases "Optimist" y lacas de uñas con límites de palabra).
**Encargo:** regenerar `alternativas.json` con el detector de la rama. Salen **218 productos** (8 %): 180 labiales por
aceite mineral/ceras (Avène, Catrice, MAC, Kiko…), 19 limpiadores por cocamidopropil betaína (Cocunat, Mustela,
Sanex, Neutrogena…), 11 por arbutina, 4 por PHMB y 4 por dióxido de titanio (brumas fijadoras de e.l.f., polvos
sueltos de Too Faced y Kiko). Anotar la versión. No va a HASTA_BUILD (se quitan, no se añaden).
**Hecho (alternativas 2026-11-01b, detector de la rama en `5646f999`):** `limpios.mjs` y `verifica.mjs` pasan ya `p.nombre` a
`matchOtrosRiesgos`. De 2.621 a **2.418**: salen 203 más, que con los 15 de la 2026-11-01a son los **218** previstos.
- Aceite mineral y ceras de petróleo en labiales: 180 (todos del tipo labial: Avène, Catrice, MAC, Kiko…).
- Cocamidopropil betaína: 19 (limpiadores faciales 4, champús 5, geles de ducha 5, mascarillas 2, higiene íntima,
  exfoliante y capilar 1 cada uno: Byphasse, Cocunat, Neutrogena, SKIN1004…).
- Dióxido de titanio en polvo suelto o spray: 4 (e.l.f. Power Grip Gold Drip y Rosé Setting Spray, Too Faced Born This Way
  Setting Powder y Kiko Magnetic Nights Lights On, sombra en polvo suelto).
- No entra nada. `verifica.mjs`: 0 en los tres grupos.


### 2026-11-01 (noche) · Regla "capilar": protectores térmicos y peinado — encargo: ampliar la regla fina y regenerar TIPOS
Mariana escaneó el **Kérastase Nutritive Lotion Thermique Sublimatrice** (protector térmico) y la ficha le ofrecía
"Cremas y aceites corporales sin ingredientes señalados": la regla fina `capilar` no reconoce "thermique" ni
"protector térmico", y el respaldo de la app caía en "lotion" → corporal. En la app (rama de rediseño) se ha puesto
un respaldo de pelo ANTES que el corporal (`TIPOS_AMPLIOS`, solo app), con:
`thermique|termic|termoprotect|heat protect|brushing|blow ?dry|peinad|styling|cheveux|\bhair\b|capillaire|anticaspa|antifrizz|anti-frizz|encrespamiento`.
**Encargo:** añadir esos términos a la regla fina `capilar` de `herramientas/alternativas` (manteniendo su exclusión
`champ|acondicionador`), regenerar el bloque TIPOS con `exporta_js.py` y pegarlo en la app, y regenerar
`alternativas.json`. Comprobado aquí con `verifica_alt.mjs`: con el respaldo nuevo, 0 de 2.418 productos de
2026-11-01b cambian de tipo; los Kérastase/L'Oréal/Pantene/Aussie térmicos del catálogo llevan parfum y no están en
Alternativas, así que el cambio no mueve la lista hoy, pero deja bien clasificado lo que entre limpio.

### 2026-11-04 · Supermercados portugueses: Continente y Pingo Doce — encargo: cargar marca propia
Mariana (2026-11-04) quiere las marcas propias de **Continente** y **Pingo Doce** (cosmética e higiene:
gel de baño, champú, desodorante, cremas, higiene íntima, protectores solares, maquillaje si lo hay).
Hoy el catálogo tiene Continente (9) y Pingo Doce (1). Mismo camino que Auchan (161) y Dia (114):
1. **Continente**: tienda online `continente.pt`, fichas de marca propia (Continente, My Label, Continente
   Bio…): nombre oficial, EAN e "Ingredientes" (INCI). Validar que la lista sea completa (sin "…" ni
   recortes) antes de aceptar un producto.
2. **Pingo Doce**: tienda en Mercadão (`mercadao.pt/store/pingo-doce`) y `pingodoce.pt`; comprobar ficha a
   ficha si publican "Ingredientes". Las que no lo publiquen **no entran** (regla general), aunque tengamos
   el código de barras.
3. **Open Beauty Facts** (`brand/continente`, `brand/pingo-doce`) como validador de EAN y fuente
   secundaria solo si la lista de la web de la marca no está y la foto de OBF es legible y completa.
4. Las listas vienen en portugués: el detector ya reconoce alias en portugués ("sem perfume"…); revisar
   que las excepciones (`excluyeSi`) cubran "sem fragrância", "sem perfume", "sem parabenos".
5. Regenerar `alternativas.json` y la regresión como siempre; anotar aquí cuántos entran por marca y
   cuántos se quedan fuera por falta de INCI.
Desde la conversación de la app no se llega a `continente.pt`, `mercadao.pt` ni `openbeautyfacts.org`
(red del entorno), por eso el encargo va aquí.

**Hecho (versión 2026-11-04-pt): 39 productos y 40 códigos; marcas nuevas Pingo Doce, Be Beauty, Skino, Cuida Bebé y MyLabel.**
| Marca (clave) | Fichas de marca propia vistas | Cosmética | Sin lista en la web | Entran |
|---|---|---|---|---|
| Pingo Doce (`pingodoce`) | 153 | 74 | 8 | 14 |
| Be Beauty (`bebeauty`, marca de belleza de Pingo Doce) | 178 | 170 | 45 | 17 |
| Skino (`skino`, hombre, Pingo Doce) | 20 | 15 | 1 | 3 |
| Cuida Bebé (`cuidabebe`, Pingo Doce) | 55 | 17 | 4 | 1 |
| MyLabel (`mylabel`, marca de belleza de Continente) | 530 | 394 | 391 | 3 |
| Continente (`continente`, con Continente do Bebé) | 184 | 60 | 59 | 1 |
- **Continente: 450 fichas de cosmética sin lista visible.** `continente.pt` (Salesforce Commerce Cloud) da en cada ficha el
  nombre y el EAN (`gtin13` del JSON-LD), pero **no enseña los ingredientes en el HTML**: solo podrían estar en la pestaña
  "Informação Legal", que se carga desde `Product-ProductNutritionalInfoTab?pid=…`, y esa ruta la prohíbe su robots.txt
  (`Disallow: /*?pid`). No se ha pedido. Lo que entra (4) sale de **fotos traseras de Open Beauty Facts** legibles y completas
  cuyo EAN coincide con el de la ficha de la tienda (de 714 EAN, solo 6 están en OBF y 4 con trasera legible): champú
  MyLabel Haircare lisos sedosos, jabón de glicerina MyLabel Natural floral, jabón líquido de manos MyLabel cremoso (recarga)
  y toallitas cara y manos infantiles Continente. Fuera además 235 no cosméticos, 10 packs y 18 otros (sanitarios,
  biocidas, sin EAN).
- **Pingo Doce: la lista sí, el código no.** Mercadão ya no existe (`mercadao.pt` redirige a `pingodoce.pt`). `pingodoce.pt`
  publica "Ingredientes" en 218 de las 276 fichas de cosmética (**58 sin lista**: sobre todo solares, perfumes y body mists),
  pero **ninguna ficha da el EAN**: todos los códigos salen de Open Beauty Facts.
  - **Entran 35** cuyo código está atado con la **foto trasera de OBF con la misma lista que la tienda** (34 idénticas; el
    desodorante Be Beauty citrus fresh, mismos 15 ingredientes con los alérgenos del final en otro orden). Tres llevan en el
    envase otro nombre que la tienda con la lista idéntica (champú "Cuidado Clássico" = "Cuidado Diário", acondicionador
    "Reparação e Nutrição" = "Nutrição Intensa", elixir "Protecção e Frescura" = "Proteção das Gengivas"): entran con el de
    la tienda.
  - **12 NO COINCIDE**: la trasera fotografiada trae otra lista que la tienda (5 champús Be Beauty Bio-Marine Collagen, elixir
    Ação Total, pastas Herbal y 2 em 1 Fresh, protector facial sensitive FPS50+, leite de limpeza, spray Skino Black & White,
    gel Leite e Mel 1 L): la tienda conserva listas antiguas.
  - **33 apartados** (`herramientas/pt_pendientes_codigo.json`): OBF tiene el código por nombre y foto frontal (28) o con la
    trasera solo en parte legible (5). Con 12 de 47 traseras comparadas distintas de la tienda (25 %), atar por nombre no es
    fiable aquí: entrarían con una foto trasera (una aportación desde la app, por ejemplo).
  - **133 con lista y sin ningún código** en OBF; 5 packs (bandas depilatorias, sticks faciales con tres listas, mascarilla
    2 en 1) y un perfume con la lista sin comas.
  - `static.pingodoce.pt` (imágenes) dio una página de Cloudflare: no se usó más.
- Nombres en español; listas tal cual (varias en mayúsculas, como en la tienda; erratas impresas como "Cynamyl Alcohol" se
  dejan).
- **Detector:** las excepciones de la ficha de perfume ya cubrían "sem perfume"; se añaden "sem fragrância/fragrancia(s)",
  "sem parfum", "isento de perfume/fragrância", "livre de perfume/fragrância" ("sem fragrancia" sin tilde e "isento de
  perfume" daban aviso por la tolerancia a erratas). "Sem parabenos" no da aviso. Regresión: 0 cambios en 18.547 fichas.
  Necesita build (rama de la app, `0db255a6`).
- **Revisión FP/FN de los 39:** sin falsos positivos ni negativos vistos (Bronopol, parabenos y TEA de las toallitas
  desmaquillantes Be Beauty, retinyl palmitate del jabón manzana verde, benzofenona-4 de la mascarilla para cabello teñido y
  sulfito sódico de las toallitas micelares están en sus listas). Regresión del catálogo: 0 cambios en las 18.547 fichas
  anteriores. Limpios (sin ningún aviso): 2, la vaselina pura Pingo Doce y el quitaesmalte Be Beauty con acetona.
- **Alternativas 2026-11-04a:** de 2.418 a 2.420 (entran esos dos); `verifica.mjs` da 0 en los tres grupos.

## SUBTIPOS Y LÍNEAS DE TONOS en alternativas.json — contrato con la app (2026-10-14)
Mariana (2026-10-14): "crema facial" es demasiado amplio (mezcla una antiimperfecciones con una
antiedad y una para piel atópica) y en maquillaje la lista es un lío: 314 esmaltes que en realidad
son ~15 líneas repetidas por tono (Gel Affair ×20, Manucurist ×118). Decisión: **segmentar por
necesidad dentro de cada tipo, y en maquillaje una fila por línea de producto con sus tonos**.
Los tipos y sus iconos NO cambian; lo nuevo va DENTRO de cada producto, en dos campos opcionales
que la app lee desde la versión en que aparezcan:

- `subtipo`: clave del subtipo (minúsculas, guiones). La app enseña chips arriba de la lista
  ("Todas · Hidratante · Antiedad…") solo con los subtipos presentes. Un producto sin `subtipo`
  sale solo en "Todas": **mejor sin subtipo que mal puesto**. Se asigna por el nombre, la gama y
  lo que la marca dice del producto (no por el INCI). Claves por tipo:
  - `crema-facial`: `hidratante`, `antiedad`, `piel-grasa` (matificante, antiimperfecciones, poros),
    `sensible` (calmante, rojeces, antirrojeces), `reparadora` (cica, atópica, emoliente, barrera),
    `noche`.
  - `serum`: `hidratante`, `vitamina-c`, `niacinamida` (poros, manchas), `retinol-antiedad`
    (retinol, retinal, bakuchiol, péptidos, colágeno, lifting), `acidos` (AHA/BHA, exfoliante),
    `calmante`.
  - `limpiador-facial`: `gel-espuma`, `leche-balsamo`, `agua-micelar`, `aceite-desmaquillante`,
    `desmaquillante-ojos` (añadido el 2026-10-15: había 12 desmaquillantes de ojos sin sitio).
  - `protector-solar`: `cara`, `cuerpo`, `ninos`, `con-color` (con color manda sobre cara).
  - `esmalte`: `color`, `base-top` (base, top coat, secante), `tratamiento` (endurecedor, cuidado de
    uñas y cutículas, quitaesmalte).
  - `ojos-cejas`: `sombra` (sombras y paletas), `eyeliner` (líquidos, gel, rotulador), `lapiz`
    (lápices y kajal), `cejas`.
  - `labial`: `barra`, `gloss` (gloss, tintes líquidos, aceites de labios), `balsamo` (bálsamos y
    cuidado, aunque lleven color), `perfilador`.
  - `base-maquillaje`: `base` (bases, BB/CC, cushion), `corrector`, `polvos` (polvos y fijadores),
    `prebase` (primer y sprays fijadores).
  - `colorete`: `colorete`, `bronceador`, `iluminador`.
  - El resto de tipos, por ahora sin subtipos (contorno-ojos, tónico, mascarilla, emoliente, hogar…).
    Un subtipo nuevo se añade aquí Y en `SUBTIPOS` de `src/services/alternativas.js` (su rótulo).
- `linea` y `tono` (maquillaje, y cualquier producto que se venda por tonos): `linea` es el nombre
  del producto SIN el tono ("Gel Affair esmalte de uñas", "Kohl Kajal resistente al agua") y
  `tono` el tono ("020 Solar Seduction"). `nombre` sigue igual que hasta ahora (con el tono), para
  la búsqueda y la ficha. La app agrupa por marca + `linea` y enseña UNA fila: "Gel Affair esmalte
  de uñas · 20 tonos", con los tonos desplegables al tocar. El botón Comprar usa el primer
  `amazon` que haya entre los tonos: la ficha genérica de gama de Amazon (la de Catrice que no
  dice el tono) **vale como enlace de línea**, porque el tono se elige dentro de la ficha. Un
  tono sin `linea` sale como producto suelto, como hasta ahora.
- **Mientras el archivo no traiga estos campos, la app los DEDUCE del nombre** (desde el 2026-10-15):
  marcadores de tono ("(tono …)", "(tonos …)", "· 04 Taupe", "Deliplus 155 burdeos"), prefijo común
  entre productos de la misma marca en maquillaje, y palabras clave por tipo para el subtipo. Es un
  apaño: lo que venga explícito en `subtipo`, `linea` y `tono` manda siempre, así que merece la pena
  ponerlos bien, sobre todo donde el nombre no dice el tono (Manucurist, Rhode) o la necesidad
  (30 sérums y 10 cremas sin subtipo por el nombre).
- **Dónde se rellenan (2026-10-15):** `herramientas/alternativas/lineas.json`, `{código: {subtipo, linea, tono}}`.
  `genera.py` los copia a cada producto, usando cualquiera de sus códigos, así que sobreviven a cada regeneración.
  - **Bloque 1 (alternativas 2026-10-15d), donde el nombre no dice el tono:**
    - Manucurist (118): línea "Esmalte Green™" con 99 tonos, "Active™ Glow" (4) y "Active™ Plump" (2). Bases y top
      coats → `base-top`; aceite, esmalte amargo y Active™ → `tratamiento`.
    - Rhode (33): "Pocket Blush" (13), "Pocket Bronze" (7) → `bronceador`, "Pocket Pearl" (3) y "Peptide Lip Tint" (6)
      → `balsamo`.
    - essence Fairy (7).
    - Sin subtipo a propósito, porque podrían ser capas finales y no colores: los Green™ Gloss, Satin, Metallic, Shimmer,
      Pearlescent, Diamant y Glacé Jelly. Tampoco el diluyente ni el semipermanente.
    - Active™ Shine e Icy van sin línea: el normal no tiene nombre de tono y no se inventa.
  - **Bloque 2 (alternativas 2026-10-15e): `subtipo` explícito en todos los sérums y cremas faciales.**
    - Por las palabras del nombre, y a mano los 61 cuyo nombre no dice la necesidad, según lo que dice la marca:
      Avène Hyaluron Activ B3 → antiedad, SVR Sensifine AR → sensible, Round Lab Dokdo → hidratante, Soybean →
      antiedad, SKIN1004 Poremizing → niacinamida / piel-grasa, etc.
    - Sérums: 76 de 89 con subtipo. Cremas: 83 de 85.
    - Sin subtipo a propósito:
      - Aceites puros: argán, rosa mosqueta, aceite bifásico de Sonett.
      - Antioxidantes sin necesidad clara: EUK 134, Pycnogenol, Resveratrol.
      - Antiimperfecciones, que no tienen subtipo de sérum: Comedomed ×2, Keracnyl.
      - Isntree Onion Newpair y Green Tea Fresh, SVR Ampoule Relax, Vichy Minéral 89 Probiotic, Isntree Green Tea Fresh
        Emulsion, Medik8 C-Tetra Cream.
    - Corregidos a mano tras la regla de palabras: BoJ Light On → vitamina-c (no calmante); Dexyane MeD → reparadora.
    - **`tipos.py`: la regla de sérum ya no atrapa jabones ni productos "bond" de pelo.** "Jabón de Alepo 30 %" de Marius
      Fabre caía en sérums por el "%", y Bond Booster de Tahe por "booster". Ahora no tienen tipo; total 1.675. Tabla
      pasada a la app con `exporta_js.py`.
  - **Bloque 3 (alternativas 2026-10-15f): el resto del maquillaje, limpiadores faciales y protectores solares.**
    - **Línea y tono** salen del nombre: "(tono X)" en Catrice, essence y Rare Beauty; "· X" en Kiko, NYX y Rituals;
      "Deliplus 15 perla rosada".
      - Solo se pone `linea` cuando hay **al menos dos tonos** de la misma marca y línea, para no crear grupos de uno.
      - Resultado: 725 productos en 104 líneas. Las más grandes: Catrice Gel Affair (38 + 24, ver abajo), essence gel
        nail colour (38 + 37), Kiko Glide & Go (20), Catrice Kohl Kajal (17), Rare Beauty Soft Pinch (16).
    - **Subtipo** por palabras clave de cada tipo.
      - Corregidos: "Lip Pencil" y "Lápiz de labios" → perfilador; labiales líquidos → gloss (lo dice el contrato);
        Cicaplast y Cicavit labios → bálsamo.
      - Sin subtipo a propósito: paletas y contornos (no hay subtipo de contorno) y las máscaras de pestañas (su tipo no
        tiene subtipos).
    - **Limpiadores faciales**: todos con subtipo. 14 `desmaquillante-ojos` (el subtipo nuevo).
      - A mano: el aceite micelar de Bioderma → aceite; el agua limpiadora Heartleaf → agua micelar; SVR Palpebral →
        ojos, Sensifine bálsamo → aceite, Dermo-Nettoyant → leche, Sebiaclear → gel.
    - **Protectores solares**: 62 de 65.
      - Fluidos, cremas, sérums y sticks faciales → `cara`.
      - Leches, sprays y lociones corporales → `cuerpo`.
      - Pediátricos y Mustela → `ninos`. El roll-on "con color" de Delial Kids es `ninos`: el color es para ver dónde se
        aplica, no es maquillaje.
      - Sin subtipo: Avène Reflexe e Intense Protect (cara y cuerpo).
    - **Ojo, líneas que probablemente son la misma pero el catálogo nombra distinto**: Catrice "Laca de uñas GEL AFFAIR"
      y "Esmalte de uñas GEL AFFAIR"; essence "gel nail colour esmalte de uñas" y "esmalte de uñas gel". No se juntan sin
      comprobarlo.
- Orden de trabajo sugerido: primero `esmalte`, `ojos-cejas` y `labial` (líneas + subtipo), luego
  `crema-facial`, `serum`, `limpiador-facial` y `protector-solar` (subtipo), luego el resto del
  maquillaje. Publicar por bloques con versión y avisar a la app.

## ÍNDICE DE NOMBRES (indice.json) — contrato con la app (2026-10-13)
La búsqueda manual de la app ("Buscar o añadir") descargaba la colección entera de aportaciones
(11.500 fichas) en la primera búsqueda de cada sesión: por eso iba lenta. Ahora busca en
`indice.json`, un archivo pequeño (~800 KB) con solo nombre, marca, código y foto de cada producto
del catálogo. **Se regenera con cada versión de `catalogo.json`**, con
`node herramientas/indice.mjs` desde la raíz, y se sube junto a él. Estructura:
`{ "version": "<la de catalogo.json>", "items": [ { "n": nombre, "m": marca, "k": clave de marca, "c": primer código, "cs": [todos los códigos, solo si hay más de uno], "i": foto? } ] }`.
Desde el 2026-10-13 el panel de administración también calcula las **Novedades** con este índice (códigos
del catálogo que no están en la base), así que `cs` tiene que llevar TODOS los códigos del producto.
Las aportaciones aprobadas a mano que no están en el catálogo no salen en este índice; la app las
busca aparte por nombre exacto en Firestore.

**Desde el 2026-10-25: "actualizados" y "retirados" (contrato confirmado con la app).** Novedades solo comparaba códigos, así
que una ficha ya importada que el catálogo corrige (nombre o lista) no volvía a ofrecerse, y un producto retirado (las 3 velas
de Rituals) seguía en Firestore. `indice.json` lleva ahora en la raíz, junto a "version" e "items":
- `"actualizados": [{ "c": código, "v": versión en que cambió por última vez su nombre o su lista }]`
- `"retirados": [{ "c": código, "v": versión en que salió del catálogo, "motivo": texto }]`
Versiones AAAA-MM-DD-sufijo, ordenadas como texto. La app guarda la versión de su última importación completa y ofrece en
Novedades los actualizados y retirados con `v` mayor (los nuevos, como siempre); al importar, sobrescribe los actualizados y
borra de Firestore los retirados que vinieron del catálogo (las aprobadas a mano no las borra, las enseña aparte).
- **Cómo se mantiene:** `node herramientas/indice.mjs` (se ejecuta como siempre con cada versión) compara cada código con su
  huella anterior (`herramientas/huellas.json`: sha1 de nombre + lista, 12 caracteres) y apunta en `herramientas/cambios.json`
  los que cambian o desaparecen; si un retirado vuelve, pasa a actualizado. Al retirar un producto a propósito, poner su motivo
  en `herramientas/retirados_motivos.json` (código → texto) **antes** de ejecutar el índice. Las tres cosas se suben con el índice.
- **Relleno inicial:** recorridas las 262 versiones de catalogo.json desde el 2026-09-09: **1.221 códigos actualizados**
  (la mayoría, el cambio de nombres del 2026-10-15) y **150 retirados** (auditorías de Hogar y de Reckitt/Benckiser del
  2026-10-04, la de 2026-09-24d, y las 3 velas de Rituals con su motivo). Como la app empieza con versión importada "0", la
  primera vez se le ofrecen todos; reimportar uno que ya estaba bien no cambia nada.

### 2026-11-04 · EcoX (Portugal, Hogar) — encargo: cargar la marca entera
A Mariana le hablan de **EcoX** como marca "limpia" y quiere que esté en el catálogo con códigos e
ingredientes para que, al escanearla, dé resultado y, si de verdad sale sin avisos, aparezca en Alternativas.
Qué es: marca portuguesa de **limpieza del hogar** (detergentes de ropa, lavavajillas, multiusos, suelos,
jabones), fundada en 2019, que fabrica con aceite de cocina usado (upcycling), sin ingredientes de origen
animal. **No es cosmética**: va en Hogar, con el mismo criterio que Frosch, Ecover o Perlan.
1. **Fuente**: su web `ecox.pt` (tienda y fichas). Al ser detergentes, la lista no es un INCI sino la **ficha
   de ingredientes del Reglamento 648/2004**, que el fabricante está obligado a publicar en su web (suele
   estar enlazada en cada ficha como "Ingredientes" / "Lista de ingredientes" / "Ficha 648/2004"). Si no la
   publican, mirar la etiqueta en las tiendas que la venden (`ograneldasofia.pt/brand/ecox`,
   `dozero.pt/products/ecox`, `aldeiasabao.com/brand/ecox`, `meekbum.com`) con foto trasera legible y
   completa. **Sin lista completa, el producto no entra** (regla general), aunque tengamos el EAN.
2. **Códigos**: EAN de la ficha de la tienda o de Open Food/Beauty/Products Facts (`brand/ecox`); atar código
   y lista solo si coinciden nombre y formato (no mezclar recargas con envases, ni packs).
3. **Idioma**: las listas vienen en portugués ("perfume", "conservantes", "tensioactivos aniónicos",
   "enzimas"…); comprobar que los alias del detector en portugués cubren las categorías genéricas de 648/2004
   y los alérgenos de perfume (limoneno, linalol, citral, geraniol…) escritos en portugués.
4. **Nada de "marca limpia" por reputación**: cada producto se juzga por su lista, como todos. Si un producto
   lleva perfume con alérgenos o conservantes señalados, sale con sus avisos y fuera de Alternativas; anotar
   aquí cuántos entran, cuántos quedan limpios y cuántos se quedan fuera por falta de lista.
5. Regenerar `alternativas.json` y la regresión como siempre.
Desde la conversación de la app no se llega a `ecox.pt` ni a Open*Facts (red del entorno), por eso el
encargo va aquí.

**Hecho (2026-11-04): entran 0. EcoX publica la lista, pero no hay ningún código de barras.**
- **Listas:** `ecox.pt` es una tienda Shopify (su robots.txt permite fichas y `products.json`). De 101 productos, **57
  llevan "Ingredientes"** en la ficha: lista completa al estilo 648/2004, en portugués y con "(origem natural)" tras cada
  ingrediente, que se reduce a **23 listas distintas** (cada producto se vende en 0,85, 5, 10 y 20 L con la misma lista).
  Los otros 44 son accesorios (cepillos, bayetas, bolsas, guantes, dosificadores) y **kits** (packs de varios productos):
  no llevan lista porque no son productos químicos o son packs. Ningún producto químico de la marca está sin lista.
- **Códigos: ninguno.** Las variantes de Shopify no tienen el campo `barcode`; las 121 fotos de las fichas son delanteras o de
  ambiente (el lector no encuentra ningún código); Open Products/Food/Beauty Facts no tienen ningún EcoX; en `meekbum.com`
  (13 variantes) y `dozero.pt` (solo la página de marca) tampoco hay EAN; `ograneldasofia.pt` da 503 y el robots.txt de
  `aldeiasabao.com` lo prohíbe todo. Buena parte se vende a granel o rellenando el envase ("Torneira"), así que puede que
  muchos envases ni lleven EAN. Las 57 listas quedan en `herramientas/ecox_sin_ean.json`: **entran en cuanto aparezca el
  código** (escaneo en Buscados o aportación con foto del envase).
- **Cómo saldrían con el detector de la rama (por lista):** sin ningún aviso, 4 (pastillas/polvo de lavavajillas a máquina
  —silicato, percarbonato, carbonato, fosfonato y subtilisina—, blanqueador de ropa, bicarbonato y vinagre de limpieza);
  el resto, con avisos: perfume (17 de 23), BIT (9), MIT y MCI (3), bronopol (2), Lilial (detergente ropa aloe vera),
  tensioactivos y alcoholes etoxilados, fenoxietanol, 2-butoxietanol (multisuperficies) y TEA (jabón de manos). **No es una
  marca "limpia" por defecto**: solo 4 de sus 23 fórmulas saldrían en Alternativas.
- **Alias en portugués que faltaban (falsos negativos hallados con sus listas; rama de la app, `DETECTOR_VERSION`
  2026-11-04b, necesita build):**
  - BIT: "1,2-bencisotiazol-3 (2H)-onal" / "benzisotiazol-3(2H)-ona" → alias "benzisotiazol-3", "bencisotiazol-3",
    "benzisothiazol-3", "benzisotiazolinona", "bencisotiazolinona".
  - MIT y MCI: "2-metil-4-isotiazolin-3-ona" y "5-clore/cloro/chlore-2-metil-4-isotiazolin-3-ona".
  - Bronopol: "bromonitropropanodiol".
  - SLES: "lauriléter sulfato de sódio" y variantes.
  - Lilial con el nombre químico: "(4-tert-butilbenzil)propionaldeído" y "(4-tert-butylbenzyl)propionaldehyde".
  - **2-Butoxietanol**: solo tenía el alias "Butyl cellosolve", así que **no saltaba con "Butoxyethanol"**, que es como lo
    escribe casi todo el mundo. Alias nuevos: butoxietanol, 2-butoxyethanol, butoxyethanol, butilglicol, butyl glycol,
    ethylene glycol monobutyl ether.
  - `guessCategoria`: palabras de Hogar en portugués (amaciador, branqueador de roupa, creme de limpeza, desengordurante,
    limpa vidros, multissuperfícies, vinagre de limpeza, lava loiça): el suavizante, el blanqueador, la crema limpiadora y el
    vinagre de EcoX caían en Cuidado personal.
  - Los alérgenos de perfume que EcoX escribe (Limonene/limoneno, Linalool, Citronellol, Geraniol, "Couramin") van todos
    dentro de "perfume (…)", que ya da aviso; "sem perfume" ya estaba cubierto.
  - **Regresión sobre las 18.622 fichas: 28 cambios, todos el mismo y correcto**: ganan "2-Butoxietanol" 28 limpiadores que
    llevan "Butoxyethanol" en su lista (Asevi, Consum, Bosque Verde, Rituals, Nuncas, Sanicentro, Mayordomo, las cremas de
    calzado de Auchan…).
- **Alternativas 2026-11-04c:** de 2.420 a 2.419; sale el limpiador de muebles Nuncas Livax `8001704406800` (lleva
  butoxietanol). `verifica.mjs`: 0 en los tres grupos.

**Segunda vuelta (versión 2026-11-04-ecox, pedida por Mariana: "busca EcoX en supermercados y cruza"): 13 productos y 17 códigos.**
- **Dónde estaban los códigos:**
  - **Catálogo oficial de la Etiqueta Ecológica de la UE** (`environmental-data.ec.europa.eu/ecolabel`, licencia PT/020/009,
    EcoXperience Lda): el propio fabricante registra el GTIN de cada formato. 10 productos: Detergente Chão Citro 850 ml
    `5600735020738`, 5 L `5600735020684` y 20 L `5600735020646`; Multisuperfícies Citro 850 ml `5600735020776`, 5 L
    `5600735020158` y 20 L `5600735020813`; y la línea **Pro** (3) y "Superficies Menta Pro Fit" (1), profesionales y sin lista
    en ecox.pt: fuera.
  - **Auchan Portugal** (`auchan.pt`, por su mapa del sitio; la búsqueda la prohíbe su robots.txt): 17 fichas EcoX con
    GTIN, fotos y "Composição" (la declaración de la etiqueta; en tres, la lista entera, idéntica a la de ecox.pt). Continente
    y Pingo Doce no venden EcoX (comprobado en los listados descargados el mismo día).
- **Cómo se ata:** lista de ecox.pt + código del fabricante (Ecolabel) o de Auchan, por nombre y formato (850 ml = 34 dosis;
  pastillas de lavavajillas 1 kg = 70 dosis), y lo que declara la etiqueta en Auchan tiene que estar en la lista. Las fotos de
  Auchan confirman los envases ("Lava tudo alfazema" es el Detergente Chão Alfazema; el multisuperficies, la misma botella).
- **Entran (13):** friegasuelos cítrico (3 códigos) y multisuperficies cítrico (3) por Ecolabel; por Auchan, abrillantador
  para lavavajillas `5600735020745`, bicarbonato `5600735020943`, blanqueador para la colada `5600735020592`, detergente
  lavavajillas máquina en polvo `5600735020295`, detergente ropa jabón natural `5600735020356`, lavavajillas a mano limón
  `5600735020240`, friegasuelos lavanda `5600735020059`, limpiador de WC higo `5600730729131`, detergente ropa Caribe
  `5600730729407`, suavizante Caribe `5600730729377` y limpiador de baños en crema con hueso de aceituna `5600730729575`.
- **Fuera:** suavizante Jacintos y Bergamota `5600735020400` (la etiqueta declara BIT y la lista de ecox.pt, MIT y MCI: otra
  fórmula); la línea **Orange** de Auchan (gel sanitario, WC en spray, multisuperficies en spray y lava tudo 1 L), que no está en
  ecox.pt y en Auchan solo trae rangos: **sin lista**; el multisuperficies de 850 ml de Auchan con código interno de tienda
  (`2400035739001`, prefijo 2: no es un EAN; entra con el de Ecolabel); y la línea Pro.
- **Formato:** listas en portugués tal cual (con "(origem natural)"), con ";" pasado a "," y sin las comas internas
  ("Alcoois C12-14 etoxilados", "1 2-benzisotiazol-3…"). Nombres en español con una palabra de Hogar que la app reconozca.
- **Detector:** limpios **3** (bicarbonato, blanqueador para la colada y detergente lavavajillas máquina en polvo); con
  avisos 10 (perfume 10, BIT 6, bronopol, MIT y MCI en el friegasuelos lavanda, 2-butoxietanol en el multisuperficies…).
  Revisión FP/FN: sin fallos con los alias de hoy. Regresión: 0 cambios en las 18.622 fichas anteriores.
- **Alternativas 2026-11-04e:** de 2.419 a 2.422 (entran los tres limpios de EcoX). `verifica.mjs`: 0 en los tres grupos.

### Nombres sin "colada" (Mariana, 2026-11-04)
El catálogo sirve a España y a Portugal y "la colada" no se entiende fuera de España. **Regla: en los
nombres se escribe "ropa", no "colada"**: "Blanqueador de ropa", "Perfume para la ropa", "Jabón de Marsella
para la ropa", "Tratamiento para lana" (sin "en la colada"). Ya renombrado el blanqueador EcoX (catalogo.json,
alternativas.json y el respaldo de la app); la app reconoce "blanqueador de ropa" como Hogar (`STRONG_HOME`).
**Pendiente**: los otros 34 nombres con "colada" (perfumes para la colada, jabones Lagarto, Chimbo, Beltrán,
Biobel y de Marsella…), renombrarlos con la misma regla al tocar esas marcas o en una pasada, y regenerar
`alternativas.json` y la regresión.
**Hecho (2026-11-05, catálogo 2026-11-05-ropa):** 31 nombres de Hogar ("para la colada" → "para la ropa"; los
descalcificadores, "para la lavadora"; "Perfume para la colada" → "Perfumador para la ropa"; "Tratamiento para la ropa
de lana"; los dos jabones líquidos de bebé de Beltrán y Biobel pasan a "Detergente líquido…", porque con "bebé" la
app los clasificaba como cuidado personal). Los tres "Colada" de labiales (Catrice, Rhode, Too Faced) son nombres de
tono y se quedan. Comprobado: los 31 siguen en Hogar con `guessCategoria`; en `tipos.py` el tipo "detergente" acepta
también "para (la) ropa", "ropa de lana/bebé" y "agua para la lavadora" (salvo quitamanchas, blanqueadores, percarbonato
y potenciadores, que siguen en aditivos). Alternativas 2026-11-05b: los 2.433 en el mismo tipo, 11 nombres nuevos.
Pendiente en la app: `src/services/alternativas.js` (regla "detergente" de la app) tampoco conoce "para la ropa".

### Regla nueva (Mariana, 2026-11-05): Hogar con solo la lista de la etiqueta
"Nos van a llegar muchos productos así. No para considerarlos limpios, sino para tenerlos en catálogo, con
algún aviso de que la marca no desglosa sus ingredientes." Excepción **solo para Hogar** a "sin lista completa
no entra":
- Entra con `"listaParcial": true` y en `inci` el texto de la **etiqueta** tal cual (rangos y lo que nombra:
  conservantes, alérgenos, perfume, enzimas, blanqueadores ópticos), sin inventar nada.
- Fuente: foto trasera legible con el código en el envase o en la ficha de la tienda; el texto que teclea una
  tienda solo vale si casa con la foto.
- Nunca va a Alternativas (`limpios.mjs` lo salta; `verifica.mjs` cuenta `listaParcial`, tiene que dar 0).
- **Añadido (Mariana con rediseño, 2026-11-05):** todo detergente de la UE tiene que publicar su ficha 648/2004 en
  una web y la dirección suele ir impresa en el envase ("lista de ingredientes en www…"): **antes de dar un producto
  por "solo etiqueta", buscar esa dirección en la foto y en la web de la marca**. El `inci` de etiqueta es el texto
  **literal**: porcentajes por familias y todo lo que nombra (perfume, alérgenos, conservantes, enzimas,
  abrillantadores, desinfectantes), sin recortar ni traducir. La app reconoce además una lista de etiqueta por el
  texto (tramo de porcentaje + familia del reglamento, en es/pt/en/fr/de), así que `listaParcial` ya no es
  imprescindible para el aviso, pero se sigue poniendo. **Si la marca publica la lista pero su web nos bloquea**
  (Unilever `wiop.unilever.*`, SC Johnson `whatsinsidescjohnson.com`): **entra con la etiqueta** (Mariana, 2026-11-05:
  "la publican, pero no puedes acceder, entonces mira las etiquetas"), con `listaParcial: true` y
  `listaCompletaEn: "<web>"` para sustituirla en cuanto se pueda leer la ficha completa (p. ej. si Mariana la baja
  desde el navegador). No se fuerza el acceso.
- **Anotar en cada carga** cuántos entran con ficha completa y cuántos solo con etiqueta.
- **Sin foto trasera (Mariana, 2026-11-05):** si la marca no publica más que lo que declara (ni ficha 648/2004 ni
  etiqueta más completa) y ese texto está en su propia web ("Componentes", "Composição"), vale ese texto literal como
  lista de etiqueta, con `listaParcial: true` y la fuente en la nota. Mariana: "en la parte trasera viene así tal cual;
  pasaba lo mismo con Sanytol". Nunca va a Alternativas. Primer caso: 5 de Inokem (Citrus Power, Mach Gel, Biomach
  Super Original, Bioset, Greeny) con el código de agriloja.pt.
- **Orden (Mariana, 2026-11-05): si la marca publica la lista completa en su web, manda esa; la etiqueta solo
  cuando no exista.** Antes de cargar un producto con `listaParcial`, se busca la ficha 648/2004 de la marca o del
  fabricante (portal de fichas, web del producto, PDF por código) y, si se encuentra y casa con la etiqueta, entra
  con la lista completa y sin `listaParcial`. Si aparece después, se sustituye y se quita `listaParcial`.
- En la app: "Lista incompleta" en vez de "Riesgo bajo" cuando lo declarado no da avisos, y la frase "La marca
  no publica la lista completa…". Necesita build.

### 2026-11-15 · Born to Bio (marca nueva): desodorante Neutro sin perfume — catálogo 2026-11-15-borntobio, Alternativas 2026-11-15a
Lo propone Mariana (lo vio en Vadebio). **Fuente oficial**: la web de la marca (`born-to-bio.com`, Shopify) da en la ficha
"Déodorant Neutre Formule sans parfum – Certifié Bio" la lista INCI completa ("LISTE INCI (pour les curieux)"), certificado
COSMOS por Ecocert, 50 ml, y en `/products/<slug>.json` el **EAN `3760172445463`** de su única variante (SKU BIODE0001).
La misma lista, ingrediente a ingrediente, en Cosmébio (ficha del laboratorio, Laboratoires Bio Seasons) y en Vadebio.
Entra como "Desodorante roll-on Neutro sin perfume (50 ml)". **Detector 2026-11-11b: cero avisos** en los 13 ingredientes
(benzoato y sorbato potásico como conservantes, citrato de trietilo, citrato de zinc, glucósido); revisado a mano, sin
falsos negativos. **Entra en Alternativas** (Desodorantes, 25). Al recalcular limpios.json con el detector actual entra
solo este; no sale ninguno. **Amazon.es**: no aparece con el buscador; va sin botón (anotado en `amazon_sin_ficha.json`).
Vadebio y Kelkoo dieron 403 y Greenweez también: no se reintentaron. Fechas con el mismo arreglo del 11-13 (clon superficial).
Born to Bio tiene más productos en su web (Shopify con EAN); si Mariana quiere, se puede cargar la marca entera.

### 2026-11-13 · Enlace de Amazon caído: Lavera gel dental Neutral (`4021457652693`) — Alternativas 2026-11-13a
Mariana abrió el botón Comprar y Amazon decía "No disponible" (ficha `B005U31JVQ`, "Lavera Neutral Tooth Gel"). Con el
buscador (sin abrir Amazon): la otra ficha del mismo gel, `B00KTG6ZUO` ("lavera Neutral Zahngel… 75 ml"), también sale no
disponible; el resto son packs u otras pastas (Complete Care, Basis Sensitiv), que no valen. **Se quita el enlace**: sale
de `amazon_auto.json` y queda anotado en `amazon_sin_ficha.json`. El producto sigue en Alternativas, sin botón (punto 6
del CLAUDE.md de la app). alternativas.json 2026-11-13a: solo cambia eso (2.435 productos).
**Ojo al regenerar desde un clon superficial** (`--depth 1`): `fechas.py` lee la historia de git de catalogo.json y, sin
ella, pone la fecha del último commit a TODOS los productos. Esta vez se rehízo `fechas.json` con las fechas de
alternativas.json publicado. Para un recálculo de verdad, clonar con la historia entera.

### 2026-11-06 · Modimage "24h Maravilhosas" (`5600765548653`), aportación con fotos — encargo
Aportación con las dos fotos (panel "Productos con fotos para leer la lista", 2026-11-06; las fotos están en
`contributions/5600765548653_1793989318246.jpg` y `..._trasera_1793989320207.jpg`). Marca **Modimage by João
Carreira** (Portugal), **marca nueva**. Producto: "24h Maravilhosas · Spray de proteção e uso diário ·
Hidratação, nutrição e reconstrução", 300 ml. Tipo: capilar (spray sin aclarado). Lista leída de la foto trasera
(revisar contra la foto antes de cargar):
`Aqua, Dipalmitoylethyl Dimonium Chloride, Paraffinum Liquidum, Glycerin, Propylene Glycol, Centella Asiatica
Leaf Extract, Hydrolyzed Keratin, Hydrolyzed Silk, Hydrolyzed Collagen, Bambusa Arundinacea Leaf Extract, PEG-40
Hydrogenated Castor Oil, Benzoic Acid, Parfum, Polyquaternium-16, Ceratonia Siliqua Seed Extract, Zea Mays
Starch, Hydrolyzed Soy Protein, Guar Hydroxypropyltrimonium Chloride, Polyquaternium-7, Lactic Acid,
Phenoxyethanol, Sodium Benzoate, Imidazolidinyl Urea, Dehydroacetic Acid, Etidronic Acid, Potassium Sorbate,
Methylchloroisothiazolinone and Methylisothiazolinone, Disodium EDTA, Hexyl Cinnamal, Citric Acid,
Citronellol, Geraniol`
Avisos esperables: MCI/MIT, imidazolidinil urea (liberador de formaldehído), fenoxietanol, PEG-40, perfume con
alérgenos (hexil cinamal, citronelol, geraniol), parafina. No va a Alternativas. Si la marca tiene web con la
lista, contrastarla; si no, entra por la etiqueta (como Benefit). Nombre en español: "Spray capilar de protección
24h Maravilhosas".

**Hecho (2026-11-06, catálogo 2026-11-06-modimage): entra 1, limpios 0. Marca nueva Modimage.**
- **Lista:** cotejada con la foto trasera a resolución completa, ingrediente a ingrediente y en el mismo orden: coincide
  con la transcrita. La etiqueta trae dos erratas ("Dimonium Choloride", "Leaf Extrac") que la transcripción ya corrige.
  Se guarda "Methylchloroisothiazolinone and Methylisothiazolinone" tal cual (el detector lo parte en MCI y MIT).
- **Web de la marca:** no tiene, o no la encuentra el buscador. Solo la venden tiendas portuguesas (Moi Boutique,
  Mimos Beauty, Central dos Cabelos, New Silhouette) y ninguna publica la lista. Entra por la etiqueta, como Benefit.
  Las tiendas citan también envases de 100 y 250 ml; no tenemos sus códigos y no se atan.
- **Ficha:** "Spray capilar de protección 24h Maravilhosas (300 ml)", `5600765548653` (el código, del escaneo; en la
  foto se ve cortado). Cuidado personal.
- **Avisos:** fragancia no divulgada (con hexil cinamal, citronelol y geraniol), propilenglicol, fenoxietanol,
  imidazolidinil urea (liberador de formaldehído), MIT y MCI. No va a Alternativas.
- **Falsos positivos y negativos:** ninguno. Sin aviso, como en el resto del catálogo: parafina (solo cuenta en
  labiales), PEG-40 (el PEG solo se señala en Hogar) y EDTA (solo en Alimentación). Regresión: 0 cambios en las fichas
  anteriores.

### 2026-11-06 · Natulim pastillas lavavajillas "All in One" (`8436617752681`) — encargo
Una usuaria lo aportó con fotos el 2026-11-06 (panel "Productos con fotos para leer la lista"), pero las fotos no
llegaron (frente y trasera en blanco). El código no está en el catálogo; Natulim ya tiene las "Eco Pastillas
Lavavajillas Máquina 6 en 1 (30 pastillas)" con `8436617752667`. Comprobar en `natulim.com` si `8436617752681` es
otro formato del mismo producto (atar el código a la ficha que ya existe si la lista es idéntica) o un producto
distinto ("All in One"): en ese caso, ficha nueva con su lista oficial.

**Revisado (2026-11-06): sin atar y sin ficha nueva, a falta de una fuente que lo confirme.**
- `natulim.com` (y `natulim.pt`, la misma marca) no se abren: la web respondió 429 el 2026-11-04 y por regla no se
  vuelve. La comprobación que pedía el encargo (el `barcode` de las variantes en `/products/<slug>.json`) no se
  puede hacer desde aquí.
- El código no está en Open Beauty, Open Products ni Open Food Facts, ni sale con WebSearch. Planeta Huerto (Shopify,
  da los EAN) solo tiene `8436617752667` (30 pastillas) y `8445303191987` (su pack 2x, código propio de la tienda).
  Fruugo dio 403 y no se reintentó. Lo que diga Lola anuncia "6 en 1 · 60 lavados" pero con el mismo `…752667`.
- Pista, no prueba: `…75266-7` y `…75268-1` son números de artículo consecutivos de Natulim (75266 y 75268), así
  que es un producto hermano dado de alta a la vez (otro formato, por ejemplo 60 pastillas, o una variante "All in
  One"). Pero dos formatos de la misma marca pueden tener lista distinta, y ningún sitio nombra unas "All in One".
- **Cómo cerrarlo:** basta con una de estas tres cosas: (1) que Mariana abra en su navegador la ficha de las pastillas
  en natulim.com y mire si alguna variante lleva `8436617752681` y si la lista de su FAQ es la misma (23
  componentes); (2) las fotos de la usuaria, si vuelve a mandarlas (frente y trasera llegaron en blanco); (3) una tienda que
  dé el EAN. Con lista idéntica, el código va a "Eco Pastillas Lavavajillas Máquina 6 en 1"; si es otra, ficha nueva.
- **Corrección (Mariana, 2026-11-06): la aportación es suya, no de una usuaria.** La subió cuando las fotos aún no se
  guardaban: en Storage no hay ninguna foto de `8436617752681` (repasadas las 73 de `contributions/`). Lo mismo con
  **`8720181413308`** (en "Buscados sin resultado", sin nombre): casi seguro un **Skip** (prefijo 872018, Unilever);
  no sale con WebSearch ni en Open Facts. **Los dos esperan a que Mariana vuelva a subir las fotos**; no se buscan más.
  Skip, cuando llegue: lista de la etiqueta con `listaCompletaEn: "wiop.unilever.es"`, como el resto de Unilever.

### 2026-11-06 · Escaneos en vacío con código (panel de Mariana) — encargo
Del panel "Escaneos en vacío" del 2026-11-06, los que tienen código y son cosa del catálogo:
1. **Avène Hyaluron Activ B3 Concentrated Plumping Serum** (`3282770153071`): Avène tiene 153 productos en el
   catálogo pero falta este sérum (solo están el fluido UV y el contorno de ojos de la gama). Cargar con INCI de
   `eau-thermale-avene.es` y atar el código.
2. **Natulim** con código `1008063933487` (1 persona, sin nombre): no es un EAN de Natulim (los suyos empiezan por
   8436617…); puede ser un código interno o de Amazon. Buscar en `natulim.com` qué producto lleva ese código o
   si es un envase nuevo de uno de los 19 que ya tenemos; si se identifica, añadir el código al producto.
Los demás con código son alimentación o medicamento y no van al catálogo: Digestive Avena (`8410376033267`,
lo resuelve Open Food Facts), Barra de horno (`8421691000209`), Hemp Protein Bar (`5055936817753`), Brownie
Chocolate Chunk (`5059883116631`) y Vicks VapoRub (`91598271`, medicamento).

**Hecho (2026-11-06, catálogo 2026-11-06-avene):**
1. **Avène B3 `3282770153071`: código atado a un producto que ya teníamos.** Ese código es el **sobre de
   muestra gratuita** del sérum ("Muestra gratuita – Prohibida su venta", foto trasera en Open Beauty Facts,
   código legible). El sérum de 30 ml ya estaba como "Sérum concentrado voluminizador" (`3282770153101`) y la
   lista de la muestra es la misma ingrediente a ingrediente (Avène Aqua, Niacinamide, Glycerin, Pentylene
   Glycol, Sodium Hyaluronate, Adenosine, Citric Acid, Sodium Benzoate), igual que la oficial de `avene.co.uk`.
   No se crea ficha nueva (una muestra no es un producto aparte): el código va al de 30 ml. `eau-thermale-avene.es`
   y `.fr` ya no listan el B3; `aveneusa.com` dio 403 y no se reintentó. Sin avisos del detector: sigue limpio.
2. **De paso, +2 sérums nuevos de la web española** que no teníamos: Sérum Lifting 0,1 % Retinal
   (`3282771001517`) y Sérum Peeling 10 % de Ácido Glicólico (`3282771001548`). Los dos llevan **retinal** y
   señalan "Retinol / vitamina A", así que no van a Alternativas. Revisados falsos positivos y negativos:
   ninguno. Sunsimed Pigment y KA siguen fuera (producto sanitario).
3. **Natulim `1008063933487`: sin identificar.** Es un EAN-13 válido, pero de prefijo 100 (rango de EE. UU.),
   no del 8436617 de Natulim. No sale con WebSearch, ni en nuestro catálogo, ni en los datos de Auchan.
   `natulim.com` respondió 429 el 2026-11-04 y por regla no se reintenta. Lo más probable es un código interno
   o una etiqueta de almacén pegada sobre el envase. Una foto de la etiqueta lo resolvería; hasta entonces no
   se ata a ningún producto (atarlo a ciegas daría una ficha falsa).

### 2026-11-05 · Inokem (Portugal, Hogar) — encargo: cargar la marca entera
Mariana pregunta por **Inokem** (no está en el catálogo: 0 productos). Marca portuguesa de **detergentes
ecológicos ultraconcentrados** para el hogar y uso profesional (`inokem.com`; multiusos, desengrasante Citrus
Power, limpiacristales Eco Glass, WC Bluebac, Bio Clean, detergente de ropa, lavavajillas; packs y recargas).
Mismo encargo y mismo criterio que EcoX y Zabon: ficha de ingredientes **648/2004** de su web o foto trasera
legible y completa (tiendas: `logicaecologica.pt/brand/inokem`, `agriloja.pt`), EAN atado por nombre y formato
(ojo: muchos son concentrados con recarga y packs; cada envase con su código, los packs fuera), alias en
portugués, y cada producto juzgado por su lista. "Allergy safe" o "eco" de la marca no cuenta: sin lista
completa no entra. Anotar aquí cuántos entran, cuántos quedan limpios y cuántos se quedan fuera.

**Hecho (2026-11-05): entran 0, limpios 0. Inokem tiene códigos, pero no publica la lista 648/2004 en ningún sitio.**
- **Web** (`www.inokem.com`, Shopkit; su robots.txt permite las fichas con `Crawl-delay: 10`, respetado; el de
  `inokem.com` sin www lo prohíbe todo y no se usó): 192 fichas en el mapa del sitio, 87 de productos químicos (el resto
  packs, botellas vacías, catálogos, premios, pulverizadores y menaje Retro 1959); 2 de recarga dan 404. Ninguna lleva
  código (`barcode` vacío). Lo más parecido a una lista es el apartado "Componentes" de 27 fichas, y es una descripción, no
  la lista: "Água, silicato de sódio, solventes ecológicos, álcoois de origem vegetal, agentes quaternários naturais e
  coadjuvantes orgânicos" (Power), "tensioativos suaves biodegradáveis, … agentes de limpeza naturais" (Bluebac)… Las
  fichas técnicas (PDF) traen descripción y propiedades físicas, y los PDF "etiqueta_" son solo la pegatina frontal.
- **Etiqueta trasera** (foto de Auchan del Clean Bee, la misma maqueta que el resto): "COMPOSIÇÃO (Reg. CE 648/2004):
  Contém 5–15 % tensioativos aniónicos, <5 % tensioativos não iónicos, perfume" y UFI. Son los **rangos** del Anexo VII A,
  no la ficha de ingredientes del Anexo VII D, y la etiqueta no indica otra web donde consultarla.
- **Códigos encontrados (9)**, guardados en `herramientas/inokem_sin_lista.json` con lo que dice cada ficha: 5 de
  `agriloja.pt` (Citrus Power, Mach Gel, Biomach Super Original, Bioset repelente y Greeny 0,5 L, prefijo 5600709867) y 4 de
  la gama Bee que Inokem hace para Auchan (Clean, Strong, Glass y Nomold Bee, prefijo 5600260415). El Greeny tiene además
  Ecolabel (PT/020/013, cinco formatos). `logicaecologica.pt` prohíbe todo en su robots.txt: no se tocó.
- **Fuera:** todo, por falta de lista; Power, Septic, Vircov, Fist Bac, Air Fresh, Acticlor y Bolorik son además biocidas
  (TP2/TP4), que sin lista nunca entran. "Allergy safe", "hipoalergénico", "sem MIT" o "eco" no cuentan.
- **Para que entre:** Inokem está obligada a dar la ficha de ingredientes a quien la pida (Reglamento 648/2004, art. 9 y
  Anexo VII D). Si Mariana se la pide (`geral@inokem.pt`) y la envían, los 9 códigos se atan por nombre y formato.
- **Alternativas 2026-11-05a:** mismo contenido (2.433), pero se regenera para recoger el cambio de nombre del blanqueador
  EcoX, que pasa de "Detergentes para la ropa" a "Quitamanchas y aditivos" (antes de regenerar seguía en la lista vieja).
  `verifica.mjs`: 0 en los tres grupos. Regresión del detector (2026-11-04e) sobre las 19.059 fichas: 0 cambios.

### 2026-11-04 · Zabon (España, Hogar) — encargo: cargar la marca entera
Mariana pregunta por **Zabon** (no está en el catálogo: 0 productos). Es `zabon.es`, marca española de
**limpieza ecológica del hogar** (concentrados y limpiadores, "hecho en España", fundada por madre e hija); no
confundir con Zabón de Bolivia (jabones, no se vende aquí) ni con SABON (cosmética, otra empresa). Mismo
encargo y mismo criterio que EcoX: fichas de ingredientes **648/2004** de su web o foto trasera legible y
completa, EAN atado por nombre y formato, alias en español para las categorías genéricas y los alérgenos de
perfume, y cada producto juzgado por su lista. Sin lista completa, no entra. Anotar aquí cuántos entran,
cuántos quedan limpios y cuántos se quedan fuera.

**Hecho (2026-11-04): entran 0. Zabon publica la lista, pero vende sin código de barras.**
- **Qué vende:** `zabon.es` (Shopify; robots.txt permite fichas y `products.json`) tiene **7 productos**: 3 kits de inicio
  (botella de vidrio + recargas), 2 packs de recargas (3 recargas; aromas Lavanda y Mandarina, Lima y Pomelo, Ylang Ylang y
  Geranio, o variado), 1 aroma de edición limitada y la botella sola. Es **un solo producto químico**, el concentrado
  multiusos, en varios aromas. Se vende solo en su web y por suscripción: ninguna variante tiene `barcode`, ninguna foto
  enseña un código y no aparece en Open*Facts ni en otras tiendas.
- **Lista:** no está en las fichas, sino en el **Centro de ayuda** (`/pages/centro-de-ayuda`): "Aqua, Caprylyl/Capryl
  Glucoside, Decyl Glucoside, Coco Glucoside, Sodium Cocoyl Glutamate, Citric Acid, Benzyl Alcohol, Perfume de aceites
  esenciales puros" más los alérgenos de cada aroma (Lavanda y Mandarina: Linalool, Limonene, Linalyl Acetate, Pinene,
  1,8-Cineole; Ylang Ylang y Geranio: Linalool, Geraniol, Citronellol, Isoeugenol, Geranyl Acetate; Pomelo y Lima: Limonene,
  Citral, Isoeugenol, Pinene, Terpinolene; Bergamota y Petitgrain: Limonene, Linalool, Citral, Geraniol). **4 listas
  completas**, guardadas en `herramientas/zabon_sin_ean.json` para cuando aparezca un código. **Fuera por falta de lista**:
  las ediciones limitadas (Azahar y el aroma de otoño con may chang, palmarosa, cardamomo, cedro, pachulí y vetiver), que no
  publican sus alérgenos.
- **Cómo saldrían:** **limpios 2** (Lavanda y Mandarina, Bergamota y Petitgrain: perfume declarado de aceites esenciales,
  como manda la decisión X); **con aviso 2** (Ylang Ylang y Geranio, Pomelo y Lima: **isoeugenol**). El "Somos 100 % libres de
  disruptores endocrinos" de su web no cambia nada: se juzga la lista.
- **Alias en español y portugués (rama de la app, `DETECTOR_VERSION` 2026-11-04c, necesita build):** la lista de alérgenos
  de perfume con la que la ficha 193 detecta un perfume no declarado en Hogar estaba solo en inglés: "Limoneno", "Linalol",
  "Citronelol", "Cumarina", "Hexil cinamal", "Aldehído hexilcinámico"… no daban aviso. Añadidos en español y portugués (y
  "salicilato de benzilo" y "benzoato de benzilo" en portugués a sus fichas). Regresión sobre 18.622 fichas: 0 cambios.
- **Alternativas 2026-11-04d:** sin cambios de contenido (2.419).

### Estado 2026-10-10: **alternativas.json versión 2026-10-10**, 1.436 productos, 213 con enlace de Amazon
(10: el detector ya marca "Aroma (Flavor)" como aroma no divulgado: salen 125 labiales y bálsamos de Catrice 60, Kiko 41,
essence 23 y Rhode 1, 14 de ellos con enlace; entran 7 de Consum y Dia. Ver "Consum y Dia".)
(09d: 1.554 productos, 227 con enlace.)
(09b: +30 de Mercadona, ver su apartado. 09c: fuera Deonat, el alumbre cuenta como compuesto de aluminio. 09d: +2 toallitas
atrapacolor de Incasa.)
(08 y 09: regla 191, Redken, Sensodyne, The INKEY List y Clinique; el detalle, en el apartado de cada marca. Los 6 limpios de INKEY y los 3
de Clinique se suman a `amazon_pendientes.json`, que pasa a 248.)
(07g: fuera lo corrosivo o tóxico de Hogar; entra Natulim: gel Clean&Calm, Oxi Clean, Oxi White, percarbonato, Tierras
de Sommières, cristales de soda y ácido cítrico, este con enlace.)
(07e: fuera la lejía. 07e y 07f: +95 enlaces de 184 productos buscados (lotes d0-d3); 54 dudosos sin enlace. Quedan 239 por
buscar en `amazon_pendientes.json`, sobre todo de los tipos nuevos; Kiko, Manucurist, Rhode y las marcas blancas de súper no se
buscan porque Amazon.es no las vende directamente. El recuento por tipo de abajo es el de la 07d.)
**Generador** (`herramientas/alternativas/`, se rehace cuando cambie el catálogo o el detector):
```
python3 herramientas/alternativas/gen_products.py ../nura-firebase   # copia ESM del detector de la app
node herramientas/alternativas/limpios.mjs > herramientas/alternativas/limpios.json   # condiciones 1 y 3
python3 herramientas/alternativas/fechas.py                                          # fechaLista por código
python3 herramientas/alternativas/genera.py <versión>                                # escribe alternativas.json
node herramientas/alternativas/verifica.mjs                                          # todo tiene que salir 0
```
- `limpios.mjs` usa las mismas funciones que la ficha de producto de la app: `guessCategoria(nombre + marca)`,
  `dedupeIngredients(matchIngredients(inci))`, `matchOtrosRiesgos(inci)` y `matchOtros(inci)`. Cualquier aviso de
  los tres grupos deja el producto fuera (condición 1).
- `fechas.py`: la fecha de la primera versión de `catalogo.json` en que ese código aparece con su lista actual
  (historial de git; si la lista cambia, la fecha se reinicia). La app la recibe como DD-MM-AAAA.
- `genera.py` mete todos los productos limpios que tienen tipo. El enlace sale de `amazon_verificados.json` (revisado
  a mano, manda) o, si no, de `amazon_auto.json`; sin enlace, el producto entra igual. `imagen` sale de
  `fotos/<código>.jpg` si existe; si no, se omite.
- `verifica.mjs` vuelve a pasar el detector por cada producto de alternativas.json: los tres contadores tienen que
  dar 0 antes de subir.

**Reglas de clasificación por nombre** (`herramientas/alternativas/tipos.py`, con las claves del contrato):
- Se aplican al nombre sin tildes y en minúsculas. Cada tipo tiene una expresión que casa y otra que excluye, y
  gana la primera regla que encaja, en este orden:
  - Cuidado personal: lubricante → higiene íntima → pasta de dientes → desodorante → esmalte → máscara de
    pestañas → ojos y cejas → labial → colorete → base de maquillaje → protector solar → champú → acondicionador
    → capilar → gel de ducha → crema de manos → autobronceador → anti-granos → crema corporal → contorno de ojos
    → limpiador facial → exfoliante → mascarilla facial → tónico → sérum → crema facial → emoliente.
  - Hogar: suavizante → lavavajillas → detergente → multiusos → lejía → desatascador → limpiador de cocina y
    baño → aditivos para la colada → básicos de limpieza → ambientador.
  - Si el nombre no dice nada, cuenta la marca cuando solo hace un tipo (`MARCA_TIPO`: Manucurist, uñas).
- El orden resuelve los casos dobles:
  - "Bálsamo labial SPF" es labial, y una base con SPF es base de maquillaje.
  - "Gel íntimo" es higiene íntima, no gel de ducha.
  - "Sérum de ojos" es contorno de ojos, "Sérum exfoliante" es exfoliante y "Lip Booster" es labial, no sérum.
  - "Máscara de cejas" es ojos y cejas, no máscara de pestañas ("brown", el tono, no cuenta como "brow").
  - Las mascarillas de Klorane al mango y al cupuaçu son capilares (llevan behenamidopropyl dimethylamine, de
    acondicionador), no faciales.
  - Los sprays secantes de Avène y A-Derma son reparadores (emoliente), no anti-granos; el gel secante de
    Hyséac sí es anti-granos.
  - El "Limpión lavadoras" y el abrillantador o la sal del lavavajillas no son ni detergente ni lavavajillas.
- **Un nombre ambiguo se queda sin tipo.** Por ejemplo, "Crema para piel sensible" sin decir si es de cara o de
  cuerpo, los nombres de fantasía de Cocunat ("The Cure", "Savior") o las toallitas. Mejor fuera que en el tipo
  equivocado. En la versión 2026-10-07d quedan 65 de 1.589 sin tipo.
- **La app usa las mismas reglas.** `python3 herramientas/alternativas/exporta_js.py` imprime la tabla en JS y se
  pega en `src/services/alternativas.js` de la app, entre `// TIPOS (generado` y `// fin TIPOS`. Comprobado el
  2026-10-07: la app y `tipos.py` dan el mismo tipo a los 1.589 productos limpios (los 65 sin tipo aquí, en la app
  pueden caer en la tabla amplia de respaldo, que solo sirve para nombres de fuera del catálogo).

**Recuento 2026-10-07d** (catálogo 2026-10-05-sisley, 1.589 productos limpios, 1.524 con tipo; entre paréntesis,
cuántos llevan enlace de Amazon):
- **Cuidado personal:**
  - desodorantes 2 (0), limpiadores faciales 66 (25), cremas faciales 68 (18), sérums y aceites faciales 62 (20);
  - protectores solares 58 (32), champús 7 (5), geles de ducha 6 (1), higiene íntima 5 (0);
  - acondicionadores y mascarillas capilares 9 (1), cremas y aceites corporales 17 (0);
  - bases, correctores y polvos 67 (6), labiales 272 (17), lubricantes 4 (3);
  - contornos de ojos 35 (1), tónicos, esencias y brumas 31 (1), exfoliantes 10 (1), mascarillas faciales 15 (0);
  - bálsamos y cremas reparadoras 53 (0), anti-granos 9 (0), cremas de manos y pies 4 (0);
  - tratamientos capilares 12 (1), autobronceadores 2 (0);
  - máscaras de pestañas 26 (0), sombras, lápices de ojos y cejas 259 (0), coloretes, bronceadores e iluminadores
    107 (0), esmaltes y cuidado de uñas 299 (0).
- **Hogar:** detergentes 1, suavizantes 1, lavavajillas 1, multiusos 4, limpiadores de cocina y baño 5, lejías 3,
  desatascadores 3, ambientadores 1 (ninguno con enlace todavía).
- **Pastas de dientes: 0.** Todas llevan "Aroma" (regla 188, aroma no divulgado).
- Los tipos salen primero en el orden de demanda que dio Mariana y después los nuevos.

**Enlaces de Amazon: se comprueban a mano** en la página
[Tiendas oficiales en Amazon](https://claude.ai/artifact/Viv5kabTFc4yfvbbgG4xN8), con el criterio de arriba
(ficha de la tienda de marca y vendedor de confianza).
- **Por qué a mano:** desde esta máquina no se puede. La IP es de EE. UU., así que Amazon.es no enseña la caja de
  compra, y raspar sus páginas va contra sus condiciones. La API de afiliados (Creators API, que sustituye a la
  Product Advertising API) exige 10 ventas en los últimos 30 días, y la cuenta aún no las tiene. Cuando las tenga,
  esto se puede automatizar.
- **Cómo pasa a alternativas.json:** se exporta la colección `productos` de la página (ArtifactData `list` con
  `out_dir`), se ejecuta `python3 herramientas/alternativas/desde_revision.py <dir>/productos`, que escribe
  `amazon_verificados.json`, y después `genera.py`.

**Enlaces automáticos (decisión de Mariana del 2026-10-07: los pone Claude, no se revisan a mano).**
- **Cómo se buscan:** para cada producto limpio, solo con el buscador web restringido a amazon.es; nunca se entra en
  Amazon. Se toma la ficha principal del producto exacto (misma gama, tipo y tono) y se descartan packs, fichas de
  otro producto y fichas de importación.
- **Dónde quedan:** `herramientas/alternativas/amazon_auto.json` guarda los enlaces que se usan. Los dudosos van a
  `amazon_auto_dudosos.json` y **no se enlazan**: tono que el título no dice, posible fórmula anterior o gama
  deducida.
- **Versión 2026-10-07b:** 253 de 472 productos buscados; 156 con ficha, de los que 134 llevan enlace y 22 son
  dudosos.
  - Los otros 219 quedan en `amazon_pendientes.json`, porque se agotó el cupo de 200 búsquedas por turno.
  - Muchos labiales y bases de Catrice y essence no tienen ficha por tono en Amazon.es: salen sin botón.

**Marcas con tienda en Amazon.es** (la página guarda el detalle):
- **2026-10-07**, primera pasada con el criterio anterior ("¿quién vende?"):
  - Avène y A-Derma: venden terceros (farmacias);
  - La Roche-Posay y Mustela: vende Amazon.

  Las cuatro están en Amazon y cuentan como "sí" con el criterio nuevo. Faltan los enlaces de sus productos.
- Las otras 46 marcas con productos limpios están sin revisar.

**Ojo (seguridad):** la receta de "Navegador headless" de aquí abajo lanza Chromium con
`--ignore-certificate-errors`, que **desactiva la verificación TLS**. No se debe usar. Si hace falta un
navegador, que Chromium no abra conexiones propias: cada petición la hace Node con la CA del proxy
verificada (`page.route` + `fetch` + `route.fulfill`). Así se ha probado Amazon el 2026-10-07.

### 2026-10-25 · "actualizados" y "retirados" en indice.json (confirmado por la app)
La app (rama de rediseño, próximo build) usa las dos listas tal como se acordó: `"actualizados": [{ "c", "v" }]` y
`"retirados": [{ "c", "v", "motivo" }]` en la raíz de `indice.json`, junto a `version` e `items`; versiones
AAAA-MM-DD-sufijo comparadas como texto. Guarda en Firebase (meta/aprobadas, campo `versionImportada`) la versión del
índice de su última importación completa y en Novedades ofrece nuevos, actualizados (v > versionImportada y ya
importados) y retirados (ídem); importa los dos primeros con la misma escritura y borra los retirados; las fichas
aprobadas a mano con código retirado no se borran solas. Un código cambiado varias veces va una sola vez, con la última
versión. Hasta que salga el build, la app actual ignora las listas.

## DECIDIDO 2026-10-07 · Polímeros de purpurina y "film formers" en la regla 191 (antes PENDIENTE; decisión abajo)
Pedido de Mariana tras revisar los 304 Kiko de Alternativas. La regla 191 (microplásticos) nombra
polietileno, PET, nylon, PMMA, poliestireno, PBT… pero **no** los polímeros típicos de la purpurina
ni los formadores de película de labiales y máscaras. Hay que decidir, con el Reglamento (UE)
2023/2055 (restricción de micropartículas de polímero sintético) y las definiciones de ECHA delante,
cuáles son micropartículas sólidas añadidas a propósito (entran en 191) y cuáles son líquidos,
disoluciones o películas (no son microplástico y NO entran). Recuento en el catálogo de hoy y
cuántos de esos productos están ahora en Alternativas:

| Ingrediente | En catálogo | En Alternativas | Qué es | Propuesta a valorar |
|---|---|---|---|---|
| Cellulose Acetate | 35 | 19 (Kiko 8, essence 4, Essie 2, Catrice 2) | Base de purpurina (partícula sólida). Celulosa modificada: no es "polímero natural" sin más; la UE la trata como polímero sintético salvo que acredite biodegradabilidad | **Entra en 191** si no hay prueba de biodegradabilidad en la ficha |
| Hydrogenated Styrene/Isoprene Copolymer | 127 | 60 (Rare Beauty 18, Kiko 17, essence 13, Catrice 12) | Espesante/film former disuelto en aceite (labiales, glosses). No es partícula | **No entra** (no es microplástico) |
| Hydrogenated Styrene/Butadiene Copolymer | 45 | 3 | Igual: film former disuelto | **No entra** |
| Polybutene | 347 | 158 | Polímero líquido (glosses, lápices). No es partícula | **No entra** |
| Polyurethane-11/-33/-35 | 42 | 2 | Según uso: en purpurina es partícula sólida; en máscaras es película | Mirar producto a producto; en purpurina, entra |
| Polyethylene Terephthalate | 27 | 0 | Purpurina clásica | Ya está en 191 (por eso 0 en Alternativas) |
| Calcium Sodium Borosilicate / Glass Beads | 482 / 17 | 121 / 10 | Vidrio, no plástico | **No entra** |
| Acrylates Copolymer | 651 | 231 (Catrice 71, Manucurist 67, essence 61) | Normalmente film former en disolución (esmaltes, máscaras); en algunos polvos puede ser partícula | **No entra por defecto**; solo si la ficha indica polvo/partícula |

Al decidir: aplicar en la app con la regresión del catálogo entero, anotar aquí qué entra y por qué,
regenerar `alternativas.json` (los que caigan salen solos de la pestaña, sin build) y decirle a
Mariana cuántos productos salen por marca.

### Decisión (2026-10-07, con el texto de la entrada 78 del anexo XVII de REACH delante, EUR-Lex, CELEX 32023R2055)
**La norma, en lo que importa aquí:**
- **Micropartícula de polímero sintético:** polímero **sólido** contenido en partículas (al menos el 1 % de su peso) **o
  que forma un recubrimiento superficial continuo sobre partículas**, con partículas de 5 mm o menos (fibras: 15 mm
  o menos y largo/diámetro > 3).
- **«Sólido»:** lo que no es líquido ni gas. Líquido es lo que tiene punto de fusión de 20 °C o menos.
- **Quedan fuera de la definición:**
  - a) polímeros naturales **no modificados químicamente**;
  - b) degradables, probado según el apéndice 15;
  - c) solubles a más de 2 g/L, probado según el apéndice 16;
  - d) **sin átomos de carbono**.
- **Apartado 5.b:** no se prohíben las que «se modifiquen de manera permanente durante el uso final previsto», que
  es el caso de los **formadores de película**: la partícula deja de existir al aplicarse.
- **Fechas:** labiales, uñas y maquillaje desde el 17-10-2035; productos que se aclaran desde 2027; las
  microesferas exfoliantes ya están prohibidas.
- **Criterio de Nura:** entra en la regla 191 lo que es micropartícula sólida en el producto tal como se vende. No
  entra lo que la norma no considera micropartícula (líquidos, disueltos, vidrio) ni los formadores de película.

| Ingrediente | Decisión | Por qué |
|---|---|---|
| Cellulose Acetate | **Entra** | Celulosa químicamente modificada: no le vale la exclusión a). Es insoluble en agua y ninguna ficha prueba que sea degradable (la de Kiko Glitter Shower no dice nada). En el catálogo es siempre partícula sólida: purpurina (Kiko Glitter Shower, primer ingrediente), bolitas exfoliantes (Avène, Babaria, Rituals, Bioderma) y microcápsulas de color de las CC y los solares (va con estearato de magnesio: Nivea, Caudalie, SVR, Martiderm). |
| Cellulose Acetate **Butyrate / Propionate** | **No entra** | La tabla los contaba dentro de los 35 de "Cellulose Acetate". En realidad son 15 esmaltes (essence, Essie, Catrice, Maybelline, Manucurist) donde el polímero está disuelto en el disolvente y forma película al secar (5.b). Se tapan con `excluyeSi` para que el alias de acetato no los coja. |
| Hydrogenated Styrene/Isoprene Copolymer · Hydrogenated Styrene/Butadiene Copolymer | **No entra** | Elastómeros disueltos en el aceite al que gelifican (labiales, glosses): no hay «partícula con límites físicos definidos». |
| Polybutene | **No entra** | Líquido viscoso, con punto de fusión por debajo de 20 °C: no es «sólido». |
| Polyurethane-11 · Polyurethane-33 | **Entra** | En las 21 fichas del catálogo van siempre con purpurina o pigmentos de efecto (PET, borosilicatos, aluminio, estaño). Son la lámina de la purpurina o su recubrimiento continuo (letra a de la definición). Hoy no cambian ninguna ficha: todas ya estaban marcadas por el PET u otro alias. Quedan para las que lleguen. |
| Polyurethane-35 (y -34, -1, -2, -61) | **No entra** | Dispersiones al agua que forman película en máscaras, lápices de labios tattoo y esmaltes al agua (5.b). El "polyurethane film" de los parches de COSRX es una lámina, no una micropartícula. |
| Polyethylene Terephthalate | Ya estaba | Purpurina clásica. |
| Calcium Sodium Borosilicate · Calcium Aluminum Borosilicate · Glass Beads · Synthetic Fluorphlogopite | **No entra** | Vidrio y mica sintética, sin carbono: exclusión d). Si llevaran un recubrimiento de polímero, la lista lo nombraría (PU-11/-33, acrylates con PET) y ya saltaría por ese ingrediente. |
| Acrylates Copolymer | **No entra** | En el catálogo, 339 fichas lo llevan disuelto en disolvente (esmaltes) y 156 en dispersión acuosa que forma película (máscaras, eyeliners, peel-off): 5.b. En las 3 purpurinas donde aparece es el recubrimiento del PET, que ya salta. No hay ningún polvo donde sea la única partícula de polímero. Si un día una ficha dice que es partícula (microesferas), se marca ese producto. |

**Aplicado en la app** (`src/data/ingredients.js`, regla 191):
- Alias nuevos: `cellulose acetate`, `acetato de celulosa`, `polyurethane-11`, `polyurethane-33`.
- `excluyeSi` nuevos: `cellulose acetate butyrate`, `cellulose acetate propionate`.
- Texto de la ficha al día con el criterio.

**Regresión sobre el catálogo entero:** cambian 18 de las 7.855 fichas, todas por el acetato de celulosa y todas
porque ganan "Microplásticos"; nada inesperado:
- Kiko: 9 (8 Glitter Shower y la sombra en crema Days In Bloom Metamorphic);
- Nivea: 2;
- una de cada una de Avène, Babaria, Bioderma, Caudalie, Martiderm, Rituals y SVR.

**alternativas.json 2026-10-07h:** salen 9 de 1.522 (quedan 1.513):
- **Kiko Milano 8:** Glitter Shower Eyeshadow tonos 02, 04, 05, 08, 09, 10 y 12, y la sombra en crema Days In Bloom Metamorphic;
- **Caudalie 1:** CC Cream Vinocrush tono 2.

Solo la CC Cream de Caudalie tenía enlace de Amazon: quedan 227 enlaces.

### Redken (redken.eu/es-es) — cerrada 2026-10-08 (versión 2026-10-08-redken): 42 productos, 62 códigos
Siguiente de la cola (Mariana pidió "una marca más" el 2026-10-08). L'Oréal Professionnel, capilar de peluquería.
- **Web:** `redken.es` redirige a `redken.eu/es-es`, sin protección anti-bot; `redken.com` está tras Cloudflare y no se
  usa. El `sitemap.xml` español da 216 URL, de ellas 116 fichas (`/es-es/productos/<sección>/<gama>/<producto>`).
  Descargadas en serie, con 1 s de pausa.
- **Código:** el de la cabecera de la ficha (`product-description__headers--sku`, igual que todos los `product-id` de
  las pestañas). Son UPC `884486…` (L'Oréal EE. UU., ya admitido en la regla 3 por essie: es el código de los
  envases que se venden aquí y la web española lo publica) con un 0 delante, o EAN `3474…`. Uno es `8433726…`
  (Quick Blowout), tal como lo da la web.
- **¡Ojo con el JSON-LD!** El bloque `Product` de cada página es de **otro** producto (sale el Tratamiento intensivo
  Acidic Bonding o la descripción del aceite de argán con el código de la All-In Mask). No se usa ni para el código
  ni para la lista.
- **Lista:** la pestaña INGREDIENTES (`tab-id="4"`, `data-ioplist`), quitando el aviso "Tenga en cuenta…/Las listas de
  los ingredientes…", el texto de marketing que algunas fichas ponen delante (Moisture Restore), el código de
  fórmula delante (`1218490RK33 - INGREDIENTS:`) y los códigos `(F.I.L. …)` y `(D…/…)` del final.
  - Erratas de la web corregidas: "SODIUM MATTIFYING BENZOATE" → Sodium Benzoate (Powder Grip); "DILAURYL,
    THIODIPROPIONATE" → Dilauryl Thiodipropionate; "PARFUM / FRAGRANCE LAURETH-7" → dos ingredientes (Anti-Snap).
  - Pasadas a tipo título, como Kérastase ("Aqua/Water/Eau", "Silica Silylate [nano]").
- **Tamaños con la misma lista, juntos** (300 ml, 500 ml y 1 L). La web da el **mismo código** a la versión de
  1000 ml de salón y a la de tienda del champú y el acondicionador Acidic Grow: queda un código por producto.
- **No entran:**
  - las 11 fichas sin lista (Extreme Length, Extreme Mask y Strength Builder, Brews, Scalp Relief, Root Lifter,
    Volume Boost, oxidante Pro-oxide 40 vol.);
  - la coloración de salón: tintes (Chromatics, Color Gels, City Beats, Blonde Idol, Tono sobre tono), los
    oxidantes y el Acidic Color Gloss "tratamiento gloss profesional", que lleva peróxido de hidrógeno;
  - las páginas de gama de la sección "backbar", que no son fichas.
- **Revisión FP/FN:**
  - 41 de 42 con fragancia no divulgada. También salen fenoxietanol (29), propilenglicol (17), ácido salicílico
    (13, todos con Salicylic Acid en la lista), etoxilados (12: laureth, trideceth, steareth), benzoato y salicilato
    de bencilo, clorhexidina (6) y D5 (2).
  - Sin falsos positivos ni negativos. El EDTA, el TEA y los colorantes CI se tratan igual que en el resto del catálogo.
  - Limpio: el polvo texturizante **Powder Grip 03** (sílice, agua, glicerina, alcohol, VP/VA, conservantes suaves).
- **Regresión:** 0 cambios en las 7.855 fichas anteriores.
- **Alternativas 2026-10-08a:** entra la Powder Grip 03 en "Tratamientos capilares". Para eso, la regla de
  base de maquillaje ya no coge "powder" cuando el nombre habla de pelo o es "texturizante"; la app usa la misma
  regla (`exporta_js.py`).

### Sensodyne (sensodyne.com/es-es) — ampliada 2026-10-08 (versión 2026-10-08-sensodyne): 4 productos, 4 códigos
Pedida en la cola ("Sensodyne y Elmex enteras", Mariana, 2026-10-08). Haleon.
- **Web:** `sensodyne.com/es-es/sitemap.xml` (sin protección). 10 fichas con "Ingredientes": 9 pastas y el colutorio Cool
  Mint. Los cepillos no son cosméticos. **La web no da códigos.**
- **Códigos:** de la API de **Consum** (`tienda.consum.es/api/rest/V1.0/catalog/product?q=sensodyne`: EAN, nombre y
  fotos) y de la de **Mercadona** (categoría 186, "Higiene bucal"), emparejados por nombre. Las fotos del envase
  solo se usan para confirmar la identidad, nunca para transcribir.
- **Entran:**
  - **Protección Diaria** 5054563103260: Consum, y su foto del reverso es el envase ES/PT "Protección Diária".
  - **Blanqueante** 5054563101846: Consum y Mercadona. El reverso del envase de Mercadona trae la misma lista que la
    ficha "Blanqueante Superior" de la web y este código; envase ES/PT.
  - **Blanqueante Sensibilidad & Encías** 5054563109743: Consum y Open Beauty Facts España. OBF tiene la lista
    antigua, con Titanium Dioxide; manda la de la web.
  - La **Sensibilidad & Encías** 5054563107510 ya estaba y su lista sigue igual que la de la web.
- **Fuera:**
  - **Clinical White:** en tienda hay dos variantes, "Anti-manchas" 5054563204134 y "Fortalecedor del esmalte"
    5054563204387, y la web las junta en una sola ficha con una única lista; no se sabe de cuál es.
  - **Colutorio Cool Mint:** el único código español, 8431890077230 de dosfarma, viene con una lista sin el mentol,
    los aceites de menta ni el anetol de la oficial. Criterio de Durex: si no coincide, no entra.
  - **Multi Protection Plus, MPP Blanqueante Avanzado, Limpieza Refrescante y Protección Encías:** tienen lista
    oficial pero no hay código español en Consum, Mercadona, dosfarma ni OBF.
  - **Repair & Protect, Anticaries + Sensibilidad, Clinical Limpieza Profunda y la línea de farmacia Expert Protect:**
    están en las tiendas, pero la web española no publica su lista.
- **Detector:** las tres nuevas dan solo "Aroma no divulgado", igual que la que ya estaba (todas las pastas llevan
  Aroma). Sin falsos positivos ni negativos: el PEG-6/PEG-8 solo cuenta en Hogar y el CI 19140 solo en
  Alimentación, como en el resto del catálogo.
- **Regresión:** 0 cambios. **Alternativas:** ninguna entra; sigue sin haber pastas de dientes limpias.

**Elmex enteras: NO se ha podido (2026-10-08).** elmex.es (y elmex.fr) responden "Access Denied" de Akamai a cualquier
petición normal. La primera vez (2026-09-15) se pasó con `dvcurl.sh`, un curl que imita las cabeceras de Chrome
para que Akamai no lo bloquee. **Eso es saltarse una protección anti-bot y no se debe hacer.** Elmex se queda con
sus 2 productos hasta que haya una vía limpia: etiquetas de las usuarias, u OBF con dos fuentes iguales. Consum y
Mercadona no venden elmex.

**Ojo (anti-bot):** `dvcurl.sh` aparece como método en los apartados de Dove, Sanex, Colgate, Elmex y otros. Igual que
el `--ignore-certificate-errors` del navegador headless, **no se usa más**. Si una web corta una petición normal (403
de Akamai, desafío de Cloudflare o DataDome), se busca otra fuente o la marca se queda como está.

### The INKEY List (eu.theinkeylist.com) — cerrada 2026-10-08 (versión 2026-10-08-inkey): 32 productos, 33 códigos
Marca elegida por Claude cuando se acabó la cola ("siguiente marca", Mariana, 2026-10-08), para sumar productos sin
perfume a Alternativas. Se vende en España en Sephora, Primor y Druni.
- **Antes, Byly (desodorantes):** se miró y **no entra**. byly.com (WooCommerce, 9 desodorantes) no publica la lista
  de ingredientes ni en la ficha ni en su API. byly.es tiene un certificado que no es suyo y no se usa.
- **Tienda:** Shopify. `products.json` (129 entradas, de las que 58 son productos sueltos y el resto packs, dúos,
  regalos y muestras) y `/products/<handle>.js` para el código (`barcode` por variante).
- **Códigos: los del envase europeo.** Como en Medik8, la tienda británica y la estadounidense dan un código y la
  europea otro: el Hyaluronic Acid Serum 30 ml es 5060879820524 en uk./www. y **5060879820548** en eu. (SKU `…CE` frente
  a `…CM`). Entran solo los de eu.theinkeylist.com, los de los envases que se venden aquí.
- **Lista:** el acordeón "Ingredients" de la ficha europea, después de las descripciones de los activos y antes de
  las FAQs. Se coge el párrafo con forma de lista (muchas comas y ingredientes cortos) y sus continuaciones.
  - El Succinic Acid Treatment viene partido en tres párrafos y se junta.
  - Al Blemish Clearing se le quita el título "Developed with Dermatologists", que la página pega detrás.
  - Erratas de la web corregidas: "Ocytyldodecanol" → Octyldodecanol (Body Stick); "Trisodium, Ethylenediamine
    Disuccinate" → sin la coma (Glycolic Acid Toner); "Peg-10" → PEG-10.
- **Tamaños con la misma lista, juntos:** Hyaluronic Acid Serum de 30 ml y de 100 ml.
- **No entran:**
  - productos con lista pero **sin código europeo** en la tienda: Retinal 0.2 %, Starter Retinol, Polyglutamic
    Acid, Ectoin, Exosome, Ceramide Eye Cream y Neck Stick, 360° Clearing Serum, Milk Cleanser, Oat Cleansing Balm,
    Hydro-surge Mist, Hyaluronic 60 ml, Omega 100 ml y el Salicylic Cleanser mini;
  - packs, dúos, regalos, muestras y accesorios.
- **Revisión FP/FN:** fenoxietanol (22), ácido salicílico (5), sulfitos (3, todos con Sodium Metabisulfite), retinol y
  retinil (3), talco (1 bálsamo de color) y etoxilados (1, laureth). Todos están de verdad en la lista. El octocrileno
  y los filtros del Dewy Sunscreen saltan como los de cualquier solar. Sin falsos positivos ni negativos.
- **Limpios (cero avisos):** la crema Omega Water Cream 50 ml, el tónico PHA, el sérum 30 % Vitamin C (dimeticona,
  ácido ascórbico, siliconas) y tres bálsamos labiales Tripeptide Plumping: el transparente y los de color Berry y
  Pink. El Mocha Brown lleva talco.
- **Regresión:** 0 cambios en las 7.900 fichas anteriores.
- **Alternativas 2026-10-08c:** entran los 6 limpios (1.514 → 1.520): Omega Water Cream (cremas faciales), 30 % Vitamin C
  (sérums), tónico PHA (exfoliantes) y los tres bálsamos (labiales).

### Clinique (Estée Lauder) — cerrada 2026-10-09 (versión 2026-10-09-clinique): 73 productos, 221 códigos (de 525 en Douglas)
Marca elegida por Claude ("vamos curando las marcas", Mariana, 2026-10-09): muy buscada, se vende en Douglas, El Corte
Inglés, Primor y Sephora.
- **La web de la marca no se puede usar.** clinique.es está detrás de Akamai (bloquea curl con un agente normal). No se
  ha intentado saltar la protección.
- **Misma vía que Sisley, Kérastase y Erborian: Douglas + incidecoder.**
  - Douglas España: páginas de marca y `/api/v2/products/<código>?fields=FULL` por variante (`ean`, `ingredients`,
    `categories`, `baseProduct`): **525 variantes**.
  - Incidecoder: 374 fichas de la marca (`/brands/clinique?offset=N`). **Ojo:** incidecoder.com redirige ahora (301) a
    inkeedecoder.com; es el mismo servicio (las imágenes siguen en `incidecoder-assets`) y la lista sale igual, de
    `#showmore-section-ingredlist-short`. Hay que quitar el "[more]" y los espacios de ancho cero que pega dentro.
- **Códigos (excepción a la regla 3):** Clinique es de Estée Lauder (EE.UU.) y sus envases europeos llevan el UPC de la
  casa, `0020714…` y `0192333…` (el UPC-A de 12 cifras con un 0 delante). Son los que publica Douglas España para lo
  que vende aquí, y la app convierte el UPC escaneado de 12 cifras a esos 13.
- **Ruido de Douglas, que se limpia antes de comparar:** el prefijo "Ingredients:", el código de lista `<ILN…>`, el
  aviso en castellano ("Tenga en cuenta que la información sobre seguridad puede cambiar…"), el bloque de colorantes
  "[+/- …]" / "may contain" (los colorantes sí se comparan) y las grafías del agua ("Water\Aqua\Eau",
  "Water Aqua Eau"…). "1,2-Hexanediol" no se parte por la coma.
- **No entran (304 variantes):**
  - **205 con lista distinta de la de incidecoder, o que incidecoder no tiene** (otra fórmula, normalmente la
    estadounidense o una anterior);
  - **44 sin lista** (brochas, sets, estuches, algunas variantes);
  - **29 en formato estadounidense** (Drug Facts, con porcentajes de los filtros: no es el INCI del envase europeo);
  - **20 con la lista traducida al castellano**;
  - **6 con la lista copiada de otro producto:** SuperDefense SPF 25 (dos fórmulas con la misma lista, 4 variantes),
    la "SPF 30 sin aceite" (casa con otra crema) y la "SPF 40" de cuerpo (casa con el SPF 50 facial).
- **Entran 221 variantes** con la lista idéntica en las dos fuentes (7 de ellas solo cambian las comas). Los tonos y
  tamaños con la misma lista van en una entrada: Even Better Clinical Serum Foundation 20 códigos, Eye Shadow 16,
  Superbalanced 14, Even Better Clinical Vitamin Makeup 12, Even Better Concealer 12…
- **Lista guardada:** la de incidecoder (tipo título, limpia).
- **Nombres:** tipo en castellano + nombre de la gama + tonos ("Base de maquillaje Superbalanced Makeup Foundation ·
  Cn60 - Linen, 28 - Light…", "Tónico exfoliante Clarifying Lotion 2"), sin tamaño. El tipo sale de la categoría de
  Douglas y, cuando no cuadra, del nombre (los Clarifying Lotion y Twice A Day Exfoliator son tónicos; el Deep
  Comfort Body Wash, gel de ducha; el Pop Lip + Cheek Oil, aceite de labios y mejillas).
- **Revisión FP/FN:** todos los avisos están de verdad en la lista. Sin falsos positivos ni negativos.
  - fenoxietanol ×58, microplásticos ×22 (polietileno 10, nylon-6/-12/-66 8, PMMA y methyl methacrylate crosspolymer 5, polipropileno 1), BHT ×18,
    ácido salicílico ×14, etoxilados ×14 (laureth-2/-4/-7/-21/-23 y sodium laureth sulfate), talco ×6,
    benzofenona-4 ×4, etilhexil metoxicinamato ×4, hydroxypinacolone retinoate ×4 (regla del retinol), negro de humo
    ×3, PTFE ×2, octisalato ×2, D5 ×2, D6 ×1, sulfitos ×1, cloruro de benzalconio ×1 (Do-Over Peel);
  - los tres perfumes (Happy, Happy Heart, Happy for Men) dan fragancia no divulgada, más isoeugenol o salicilato de
    bencilo;
  - sin aviso, y es lo esperado: avobenzona, los alérgenos de perfume (limoneno, linalool, citral…: solo se avisan en
    Hogar), los copolímeros de acrilatos (fuera de la regla 191 por la decisión del 2026-10-07).
  - **Ojo, polyester-5** (High Impact High-fi Full Volume Mascara, que ya da aviso por nylon-6): no salta porque el alias "polyester" es exacto y no casa con
    "polyester-5". Es un sulfopoliéster dispersable en agua que forma película en máscaras, así que por el mismo
    criterio 5.b que el Acrylates Copolymer tampoco sería microplástico. No estaba en la tabla de la decisión; queda anotado aquí.
- **Limpios (cero avisos):** el tónico Clarifying Lotion 2, el eyeliner Quickliner For Eyes Intense (4 tonos) y el
  Pop Lip + Cheek Oil (3 tonos).
- **Regresión:** el detector no cambia; 0 cambios en las fichas anteriores.
- **Alternativas 2026-10-09:** entran los 3 limpios (1.520 → 1.523): Clarifying Lotion 2 (exfoliantes), Quickliner For
  Eyes Intense (sombras, lápices de ojos y cejas) y Pop Lip + Cheek Oil (labiales). Sin enlace de Amazon todavía: quedan
  en `amazon_pendientes.json`.
Scripts: `clinique/` (`dl/`, `ic/`, `ic_extrae.py`, `match.py`, `build.py`, `detecta.mjs`, `cual.mjs`).

### Mercadona (tienda.mercadona.es) — cuidado personal por foto de la etiqueta, 2026-10-09 (versión 2026-10-09-mercadona): 363 productos, 371 códigos
Pedido de Mariana ("especialmente supermercados españoles, que creo que es lo que escanea la gente"). Deliplus pasa de
16 a 246 productos y entran 35 marcas nuevas.
- **Fuente.** La API de la tienda (`/api/categories/<id>/` y `/api/products/<id>/`, sin código postal) da el EAN, el
  nombre oficial y las fotos (`photos[].zoom`, a 3600 px). Casi siempre es el **arte plano de la etiqueta** (delantera y
  trasera), con la lista y el código de barras impresos en la misma imagen.
- **Regla aplicada:** la de la foto trasera de El Corte Inglés (decisión del 2026-10-04: "si logramos leer los
  ingredientes, es una fuente correcta"), con las mismas condiciones. Hasta ahora este documento decía que de una foto de
  Mercadona no se transcribe, pero eso era anterior a la decisión. Condiciones:
  - el código de barras tiene que verse en la foto, y si no coincide con el de la ficha, manda el de la foto;
  - la lista se lee entera y sin dudas;
  - fuera los kits con varias listas, la trasera que no dice la variante y las listas con Lilial o HICC.
- **Embudo:**
  - 731 fichas en 20 categorías de cuidado personal; 45 ya estaban en Nura y 118 son utensilios sin lista (cuchillas,
    compresas, cepillos…).
  - Se leyeron **568** en 17 lotes en paralelo (`INSTRUCCIONES.md`).
  - Resultado de la lectura: 462 listas completas, 49 sin código visible, 35 sin lista (biocidas, protegeslips,
    utensilios), 17 kits o lotes, 2 ilegibles, 2 cortadas y 1 sin variante.
  - Quedan **371 códigos** tras quitar:
    - 9 cuyo código de foto ya estaba en Nura;
    - **82 de maquillaje con texto pasado por OCR** (ver abajo).
- **Ojo, el recuadro de texto de parte del maquillaje Deliplus no es la etiqueta.** En correctores, bases Long Lasting e
  Hydra, sticks multiusos, pintalabios, máscaras, sombras, lápices y Color Balm, la foto es la pegatina del código más
  un recuadro (gris o blanco) con la lista **escrita a máquina a partir de un OCR**. Se nota en los nombres deformados:
  - "Hyrirogenated Ethythexyi Dlivate";
  - "Magnesiaan Sudiate";
  - "Alanisum Hydroxide";
  - "Trimetinylsiloxysilicate";
  - "HDTrimethylol".

  No son erratas de imprenta y no se corrigen. Quedan fuera los 27 que las tienen y los otros 55 con el mismo tipo de
  recuadro aunque no se haya visto ninguna, porque su texto no es fiable (`ocr_fuera.json`). La etiqueta real de esos
  productos queda bajo una solapa: solo se podrá con la foto del envase.
- **Erratas sueltas corregidas** (una sola, inequívoca, en una etiqueta real, como en INKEY y Sisley):
  - Beta-Sistosterol → Beta-Sitosterol (14726);
  - Hydrolized → Hydrolyzed Keratin (35639);
  - Cellulosa → Cellulose Gum (Benfix crema adhesiva);
  - "Limonene Coumarin" → con coma (Shine Éclat).

  También se cambian los separadores "·", "•", ";" o "." por comas, "Cl 77891" pasa a CI 77891, y los códigos de fórmula
  ([PI…], [PR-…], F.I.L.) se quitan de la lista.
- **Código de la foto distinto del de la ficha: 44 casos.**
  - Casi todos son el mismo producto con el envase nuevo: Sanex Dermo+ y Zero%, H&S 330 ml, Pantene Repara & Protege,
    perfumes My Soul, Como Tú y Shine, toallitas y desodorantes Deliplus.
  - "Sun Med FPS 50+": las fotos son del **spray solar Deliplus FPS 50+**, que entra con su nombre y su marca.
  - **8436614131144 queda resuelto:** es el **gel de ducha hidratante Natural Honey Derma Care**. Estaba descartado desde
    el 2026-09-14 por no poder identificarse, y la foto de Mercadona lo enseña impreso en el envase con su lista.
  - Dos UPC de envases que se venden aquí (Eco Style 0830372000434, Montagne Jeunesse 0083800070817) entran como código
    del envase español (excepción a la regla 3, como los de Clinique).
- **Marcas:**
  - Se usan los nombres con que vende Mercadona: Deliplus, Facial Clean, Oil Free, K-Skin, Anti Ox, Khanya, Como Tú, My
    Soul, Shine, Aqua Royale, 9.60, Monogotas, Misty Wood, Soplo, Vuela, Gesto…
  - H&S va en Head & Shoulders, Elnett en L'Oréal Paris, y Sanex Men y Rexona Men en Sanex y Rexona.
  - Los tonos de la base Hydra (6) y del polvo 24H (2) comparten trasera y van en una entrada.
  - **La Toja**, que no entró en 2026-10-04 porque su web agrupa la lista, entra ahora con la etiqueta (gel de baño).
- **Revisión FP/FN:** todos los avisos están de verdad en la lista y no hay falsos negativos.
  - Lo más frecuente: perfume (274), fenoxietanol (109), galaxólido (83), BHT (62), propilenglicol (60), salicilato de
    bencilo (59), eugenol y laureth (35), aroma en dentífricos (31), lavanda (24), aluminio en desodorantes (18).
  - Triclosán en el desodorante Tulipán Negro; MIT/MCI en uno; clorhexidina en un colutorio.
  - El papel higiénico húmedo Bosque Verde sale como Hogar porque la marca está marcada como de limpieza.
- **Limpios (cero avisos): 33.**
- **Regresión:** el detector no cambia; 0 cambios en las fichas anteriores.
- **Alternativas 2026-10-09b:** entran 30 (1.522 → 1.552), 28 de Deliplus: 15 esmaltes y tratamientos de uñas, 10 polvos y
  bases, la pomada del pañal sin perfume, la vaselina, el aceite corporal de rosa mosqueta, el desmaquillador bifásico
  Facial Clean y la piedra de alumbre Deonat (desodorantes; sale en la 09c, ver abajo). El aceite de ricino, el stick de árnica y la crema adhesiva
  Benfix no tienen tipo y no salen. Sin enlace de Amazon: Amazon.es no vende Deliplus.
  - Arreglo de tipos (`tipos.py` y la tabla de la app): "desmaquillador" cuenta como limpiador facial y no como labial.
  - **DECIDIDO (Mariana, 2026-10-09): el alumbre cuenta como compuesto de aluminio.** La piedra de alumbre (Potassium Alum,
    sulfato de aluminio y potasio) es una sal de aluminio. La regla 14 suma los alias Potassium/Ammonium Alum, Alumbre,
    Potassium/Ammonium Aluminum (Aluminium) Sulfate y "sulfato de aluminio y potasio". No se usa "Alum" a secas, por la
    búsqueda aproximada. Regresión sobre 8.368 fichas: 5 cambios, los 5 con alumbre (Sanex Mineral Protect roll-on,
    roll-on antimanchas y spray; Uriage desodorante refrescante; Deonat). Ningún falso positivo: "Sodium Potassium
    Aluminum Silicate" no salta. **Alternativas 2026-10-09c: sale Deonat (1.552 → 1.551).** La pestaña lo refleja sin
    build porque la app lee `alternativas.json` en línea. El aviso en la ficha del producto necesita build, porque el
    detector va dentro de la app.
Scripts: `merca/` (`dl/`, `img/`, `lotes/`, `out/`, `INSTRUCCIONES.md`, `recorte.sh`, `aplica.py`, `vocab.py`, `errata.py`,
`construye.py`, `detecta.mjs`, `hojas/` para revisar el tipo de foto).

### Incasa (incasa.es, fabricante de marca blanca) — 2026-10-09 (versión 2026-10-09-incasa): 167 productos, 175 códigos, todo Hogar
**La encontró Mariana** buscando el 4068263062797 de Buscados: es el **detergente en tiras Tandil de ALDI**, y su
fabricante, **Incasa (Industrias Català, S.A., Sant Vicenç dels Horts / Sta. Margarida i els Monjos)**, publica una
"Ficha de información de producto" por código, con marca, uso, EAN y composición completa (nombre y CAS de cada
ingrediente).
- **De dónde:**
  - El mapa del sitio (`portfolio-sitemap.xml` y `portfolio-sitemap2.xml`) lista **532 fichas** `/portfolio-item/<EAN>/`;
    cada una enlaza su PDF en `wp-content/uploads/AAAA/MM/<EAN>-<códigos>-<AAMM>.pdf`.
  - **250 de los 547 PDF piden contraseña para abrirse: no se tocan.** El resto se lee con pdfplumber.
  - La composición sale fila a fila de la tabla (nombre | CAS). Se quitan el pie con los códigos internos y la cabecera.
- **Qué marcas:** Incasa fabrica limpieza de marca blanca para media España y Portugal. Entran solo los códigos de
  envase español o portugués (`84…`, `560…`), más los de ALDI y Lidl cuya ficha está en castellano. Quedan fuera las
  fichas de Francia, Reino Unido, Irlanda, Alemania, Países Bajos y Europa del Este.
- **Fuera:**
  - **8 códigos con varias fichas de lista distinta:** perlas Tandil violeta, Ultra desinfectante textil, detergente
    ropa negra (8411174004152), spray vitro Eroski, y Selex/Plus Max Marsella, Frescura Azul y Colonia. Son versiones
    o reformulaciones y no se sabe cuál lleva el envase.
  - **3 fichas cuyo código no es el del archivo** (por ejemplo, una ficha Spar con el EAN de Selex dentro).
  - **1 ficha sin nombre legible.**
  - **Percarbonato blanqueante Plus Max (8480024615114):** la ficha pone "Aqua" con el CAS 15630-89-4, que es el del
    percarbonato sódico. Nombre y CAS no casan: ficha no fiable.
- **Nombres:** el nombre de la ficha en castellano, sin la repetición en portugués, catalán u otros idiomas, en frase y
  con la marca al final ("Detergente líquido concentrado lavanda 3l Consum"). Una errata del fabricante corregida:
  "polyglycoelther" pasa a "polyglycol ether" (tabletas antical Consum).
- **Marcas** (27; Consum y Eroski ya existían): Consum 30, Selex 25, Spar 20, Eroski 14, Continente 9, Plus Max 8,
  Tandil (ALDI) 10, Lidl 3 y Doussy (Lidl) 6, El Corte Inglés 7, Porsi 5, Unide 5, Family 5, Mimidu 3, Ecolimp 4,
  Condis 3, Bonpreu, BM, Covirán, Clarel, Mical (2 cada una), Apta, Auchan, Coaliment, R-50, Hogarel y Vivó.
- **Arreglos del detector (regresión sobre las 8.369 fichas anteriores: 3 cambios, los tres aciertos):**
  - **Fallo del separador de ingredientes pegados:** convertía "isothiazol-3(2H)-one" en "3(2, H)", así que la MIT y la
    MCI escritas con su nombre químico ("Mixture of 5-Chloro-2-methyl-isothiazol-3(2H)-one and
    2-Methylisothiazol-3(2H)-one…", 18 fichas de Incasa) no daban aviso. Ahora "2H" seguido de guion o paréntesis no
    se separa.
  - **Alias nuevos:**
    - MIT y MCI: "2-methyl-2H-isothiazol-3-one" y "5-chloro-2-methyl-2H-isothiazol-3-one" ("Reaction mass of…"),
      más la errata "Methylchlorothiazolinone".
    - Etoxilados (Hogar): "polyglycol ether", "fatty alcohol polyglycol ether". Esto saca 3 falsos negativos que ya
      estaban en el catálogo: Somat Excellence Gel 5en1 Antigrasa y Anti-Olor y Somat Power Gel Lima y Limón llevan
      "Modified Fatty Alcohol Polyglycol Ether".
  - **Regla 191:** "Polyester Copolymer" y "polyester in aqueous solution" de detergente son el polímero
    antirredeposición (soluble), igual que los "soil release polymer" ya excluidos.
  - **Detección de Hogar por nombre** (`STRONG_HOME`): perlas de perfume y pérolas perfumadas, perfumador para la
    ropa/roupa, tira-nódoas, abrilhantador, limpiador WC, power caps, toallitas atrapacolor y antitransferencia,
    netejador, lavavajillas, spray plancha fácil, limpia duchas, eliminador de olores, limpia máquinas, máquina da
    loiça y Tandil. "multius" se probó y se quitó, porque metía en Hogar la "Varilla Multiuso" de Catrice.
- **Revisión FP/FN:** las 167 son de Hogar.
  - Lo que más sale: perfume (≈150), BIT 77, MIT 72 (+24 por nombre químico), alcoholes etoxilados 85, laureth 55,
    fenoxietanol 26, bronopol 22, propilenglicol 20, BHT 10, DDAC 8, eugenol 8 y cloruro de benzalconio 4.
  - Fosfonatos y EDTA no tienen regla (igual que en el resto del catálogo).
  - El gel con lejía de Eroski queda fuera de Alternativas por el hipoclorito, como todas las lejías.
- **Limpios (cero avisos): 2**, las toallitas atrapacolor x20 de Spar y Selex (agua y un polímero catiónico). **Alternativas
  2026-10-09d: entran las dos (1.551 → 1.553)** en "Quitamanchas y aditivos para la colada". El tipo ahora reconoce
  "atrapacolor" y "antitransferencia" (`tipos.py` y la tabla de la app).
- **Buscados:** 4068263062797 **resuelto** (Tandil detergente en tiras: SLS, PVA, etoxilados, proteasa, perfume y
  alérgenos, galaxólido). El 4068263071508 no está entre las fichas de Incasa.
Scripts: `incasa/` (`items.txt`, `pdfs.txt`, `mapa.txt`, `pdf/`, `tabla.py`, `columnas.py`, `campos.py`, `pais.py`,
`comp2.py`, `filas.py`, `construye.py`, `limpia.py`, `final.py`).

### Cantu (cantubeauty.co.uk, PDC Brands) — cerrada 2026-10-14 (versión 2026-10-14-cantub): 69 productos, 71 códigos
Marca nueva pedida por Mariana: cuidado del pelo rizado, que se vende en Primor, Druni, Amazon y supermercados. Llegó con
un hueco: una usuaria aportó el **Shea Butter Wave Whip Curling Mousse `0817513015700`** y Mariana lo aprobó a mano.
- **Fuente oficial**
  - **cantu.es NO es de la marca**: es una web de afiliados de Amazon (enlaces `amazon.es/dp/…?tag=se_u2tna6c-21`). No se
    usa.
  - Las webs de PDC Brands son cantubeauty.com (EE. UU.), cantubeauty.co.uk y cantubeauty.fr. Las tres son WordPress.
  - **La francesa (69 fichas) no publica ingredientes.**
  - **La de Reino Unido sí**: un bloque "Ingredients" en cada ficha, y **el código** en los datos de Bazaarvoice de la
    propia página (`catalogProducts … "upcs":["817513015700"]`). El UPC de 12 cifras se pasa a EAN-13 con un 0 delante y
    se comprueba el dígito de control. Así la web oficial une código y lista.
  - Las fichas cuelgan de las páginas de gama (enlaces "more info" relativos). Se sacaron de todas las páginas del
    sitemap y se quitaron las repetidas: 121 fichas, 94 con lista y código válido.
  - Va con `curl` normal, en serie con 1 s de pausa.
  - La web avisa de que la lista "puede variar según la época y la región de compra". Por eso se contrasta todo.
- **Hueco Wave Whip**: la lista aportada (18 ingredientes) es **idéntica, en el mismo orden, a la ficha oficial**.
  - Druni da para el mismo código Sodium Chloride donde la web pone Sodium Hydroxide y Caprylyl Glycol.
  - Manda la etiqueta del mismo código, que coincide con la web: entra con ese código y con la lista oficial (regla de
    ISDIN y de Sanex Zero%).
  - Primor no trae lista y OBF tiene la ficha (Países Bajos) sin ingredientes.
- **Contraste con lo que se vende en España** (Druni 42 fichas, Primor 49, más OBF por cada código). Criterio de
  coreanas: entra la lista oficial salvo que una tienda española o una etiqueta europea **del mismo código** traiga
  otra fórmula y nada confirme la web.
  - Confirman la web (misma lista, quitando el código de fórmula "08523-12/3AEUS:" que Druni pone delante, o "Organic"
    pegado a una nota al pie):
    - Ultra Moisture (5).
    - Weightless: champú, crema, gloss, acondicionador y gel; este último lo confirma Primor.
    - Deep Treatment Masque, Coil Calm, Thermal Shield, Avocado Curling Cream, Grow Strong, Tea Tree & Jojoba, los
      cuatro Men y Guava Scalp Relief Conditioner.
  - Las listas de OBF son casi todas texto leído de foto, con errores. Se usan solo cuando la diferencia es de
    ingredientes y no de lectura.
- **Fuera por otra fórmula en el mismo código (13)**. Cantu está reformulando: en las tiendas españolas conviven envases
  viejos con aceite mineral, petrolatum, PEG-75 o imidazolidinyl urea.
  - Leave-In Conditioning Repair Cream `0856017000126`: Druni, Primor y OBF de Países Bajos dan dos fórmulas antiguas.
  - Avocado Leave-In `0817513019890`: Druni y OBF de Países Bajos.
  - Solo Druni:
    - Avocado Curl Activator `0817513019913`.
    - Avocado Shampoo `0817513019876` y Avocado Conditioner `0817513019883`, sin los alérgenos de perfume.
    - Coconut Curling Cream `0817513010033`.
    - Define & Shine Custard `0817513010125`.
    - Hydrating Cream Conditioner `0817513015328`.
    - Hydrating Leave-In Mist `0817513016202`.
    - Daily Oil Moisturizer `0856017000065`.
    - Weightless Daily Leave-In `0810006944501`.
    - Comeback Curl `0817513015656`: le faltan Polysorbate 60 y los fosfatos.
  - Guava Scalp Relief Shampoo `0810006942477`: OBF de Países Bajos, sin citronelol ni linalol.
- **Otros fuera**
  - Cremas corporales Skin Therapy de cacao y de karité: las dos fichas dan el mismo código `0810006940572`.
  - Tres códigos con el dígito de control mal en la web:
    - Leave-In Repair Cream 100 ml (`0810006946388`).
    - Coconut Oil Body Lotion (`81006940541`, 11 cifras).
    - Whipped Buttercream (`81000694260`).
  - Sin código: Co-Wash y Cleanse & Care Masque.
  - Sets (Masque Trio) y accesorios.
  - Siete códigos de Druni y Primor que no están en la web oficial: tallas de viaje y "tamaño grande" `0810006946321/
    338/352/369`, Hair Mist Vanilla & Honey y Tropical Breeze, y los Avocado nuevos `0810006946505/536/543`. Sus listas no
    coinciden con ninguna ficha oficial.
- **Tallas con la misma lista en una sola ficha**: Rosemary & Mint Scalp & Hair Oil 59 ml + 95 ml; Deep Treatment Hair
  Masque normal + 50 g.
- **Revisión de falsos positivos y negativos**:
  - Cada aviso se comprobó contra el ingrediente que lo dispara, y todos son reales:
    - Sulfitos: Sodium Sulfite / Bisulfite en 10.
    - Retinol: Retinyl Palmitate en el aceite Rosemary & Mint.
    - Etoxilados: Laureth-4 y Laureth-23 en Kids Detangler y Men Wash.
    - MIT/MCI en el Kids Tear-free Shampoo (se aclara).
    - BHT en el Kids Curling Cream.
    - D5 y D6 en el Grapeseed Leave-In.
    - Benzophenone-4 en la Skin Therapy Lotion.
    - Imidazolidinyl Urea en la Deep Treatment Masque.
    - Ácido salicílico en el Guava Pre-Cleansing.
  - Sin falsos negativos con los criterios del catálogo:
    - Los PEG, ceteareth y trideceth no se marcan en cosmética.
    - El petrolatum y la parafina no tienen regla.
    - Coumarin y Hexyl Cinnamal (Wave Whip) van cubiertos por el aviso de perfume.
  - Sin correcciones.
  - Regresión sobre 10.098 fichas: 0 cambios, más 69 fichas nuevas de Cantu.
- **Alternativas**: solo entran los dos Raw Blend (cacao y mango: karité, coco y la manteca). Son los únicos sin ningún
  aviso.
  - Con el nombre de la web no tenían tipo y `genera.py` los dejaba fuera (versión 2026-10-14-cantu).
  - La ficha oficial dice que son de la línea Skin Therapy, "for dry skin or hair". Se renombran a "Skin Therapy … Raw
    Blend (manteca corporal para piel y pelo)" y quedan en el tipo Cremas y aceites corporales (versión
    2026-10-14-cantub).
  - Enlaces de Amazon, buscados con el buscador (alternativas 2026-10-14c, 375 → 377):
    - Cacao `0810006940602` → `B08SHFNV2L`.
    - Mango `0810006940619` → `B08SJFFBPV`.
    - Las dos son fichas de un bote de 156 g, con el fabricante PDC Brands (la marca), no packs.
Scripts: `sxtools/cantu_db.py` (fichas UK → `uk_db.json`), `cantu_tiendas.py`, `cantu_build.py` (lista FUERA con el
motivo de cada código).

### Hogar, bloque a: básicos y jabones — 2026-10-14 (versión 2026-10-14-hogara): 156 productos, 241 códigos
Pedido de Mariana: Hogar tenía 18 alternativas de 352 productos con lista (lo que bloquea es el parfum y las
isotiazolinonas). Bloque a) = básicos de limpieza y jabones. Tres agentes en paralelo con las reglas de siempre; cada
ficha revisada aquí. Archivos y descargas en el scratchpad (`hogar/a/`, `hogar/junta_a.py`).
- **Marius Fabre — 70 (13 de Hogar y 57 de cuidado personal).** marius-fabre.com (PrestaShop con versión española): el
  EAN va al final de la URL de cada ficha. Listas: las **hojas 648/2004 en PDF** enlazadas desde las fichas (jabón negro,
  lavavajillas, detergentes, jabones para la colada) y el INCI de la ficha (bicarbonato: "Ingrédient INCI : Sodium
  Bicarbonate"; jabones de cuidado personal, con tallas agrupadas por lista idéntica).
  - Fuera:
    - Vinagre blanco: solo "vinaigre 14 %".
    - Jabón negro listo para usar y spray para perros: la web omite el Potassium Cocoate que sí trae la hoja 648.
    - Jabón quitamanchas: dos fórmulas con un solo código.
    - Pastilla de escaramujo 250 g (la web le pone la lista del líquido) y la de higo 100 g (lista copiada de la de verbena).
    - Packs y cofres.
- **Ecodoo — 44.** ecodoo.fr no responde (503 del proxy). La fuente son las **hojas oficiales "Composition INCI" de Ekibio**
  (grupo Léa Nature, dueño de la marca), de abril de 2026, que dan el EAN de cada formato. Se vende en España (Beauty
  Selection, Albanatur, Idun, Boticant).
  - Fuera:
    - Percarbonato `3380380078491` y detergentes Lavandín y Sensitive de 2 L: el mismo código aparece con dos fórmulas
      en las hojas.
    - Multiusos 500 ml y antical en polvo: EAN de 12 cifras.
    - Pastillas 3 en 1 ("granulation excipient" sin decir qué es).
    - Descatalogados que solo salen en hojas antiguas.
    - Productos sin hoja.
  - Los nombres químicos de las hojas se pasaron al INCI por el CAS (MGDA → Trisodium Dicarboxymethyl Alaninate; sílice
    amorfa 61790-53-2 → Diatomaceous Earth).
  - Las sales de ácidos grasos sin INCI claro quedan como "Fatty Acids C16-18 And C18-Unsatd. Potassium Salts", sin
    comas, para que no se partan.
- **Lagarto — 14.** Cada ficha de lagarto.es enlaza la "Lista de ingredientes según 648/2004" de Euroquímica (muchas
  de 2017; la fecha va en la nota del agente).
  - Solo entran los que tienen código seguro (Consum, La Droguería, catálogo Ecolabel). Otros 41 tienen hoja pero no
    código.
  - Fuera también las escamas amarillas: código asignado sin confirmar.
- **Beltrán — 8 y Biobel — 17** (las dos de Jabones Beltrán; los básicos —ácido cítrico, percarbonato, vinagre, sal— se
  venden como Biobel). Listas: las declaraciones 648/2004 enlazadas desde cada ficha de jabonesbeltran.com, y la hoja
  Beltrán Eco 2024. Códigos: mayorista Feliu Badaló, La Droguería, Marvimundo, Mercadona y Planeta Huerto.
- **Jabones Chimbo — 1.** jabonchimbo.com publica la lista por EAN.
  - Solo entra la pastilla `8437000721024` (250 g según OBF).
  - Fuera: los otros dos códigos de la pastilla (uno puede ser el pack de 3), las escamas (código deducido) y los dos
    líquidos (la web no dice qué código es cada uno).
- **Mercadona — 2.**
  - Bicarbonato sódico Hacendado de 1 kg y 300 g en una ficha: lista de la API y foto de la etiqueta con el mismo código.
  - Vinagre de limpieza Bosque Verde: "Composición: vinagre", acidez 8 %.
  - Fuera:
    - Vinagre de vino Hacendado: es de cocina y la etiqueta no habla de limpieza.
    - Sosa cáustica: "hidróxido sódico >98 %". Además saldría de Alternativas por corrosiva.
    - Percarbonato con bicarbonato y detergentes de Marsella: solo traen los rangos del Anexo VII.
    - Jabón natural con glicerina: "más del 30 % de jabón", sin la grasa.
- **Nombres**:
  - Los de Marius Fabre y Ecodoo se pasan al español, con el francés entre paréntesis.
  - **34 fichas de Hogar caían en Cuidado personal**, porque la app deduce la categoría del nombre y solo sirven las
    palabras fuertes de Hogar. Se renombraron con su uso real: "para la colada" en los jabones de lavar ropa,
    "multiusos" en el bicarbonato, el jabón negro, el vinagre doméstico y la tierra de diatomeas, y "limpiador" en el
    ácido cítrico.
  - Comprobado: las 34 salen ya como Hogar.
- **Revisión de falsos positivos y negativos**:
  - **Falso positivo corregido en el detector**: la ficha 193 de Hogar ("Fragancia, puede que solo se declaren los
    alérgenos") saltaba en 9 productos de Ecodoo cuya lista **nombra los aceites esenciales** de donde salen el limoneno
    o el linalol (Citrus Limon Peel Oil, Lavandula Hybrida Oil…).
    - Arreglo (`products.js`, `ACEITE_ESENCIAL_INCI`): con un aceite esencial declarado por su nombre botánico, esos
      alérgenos no dan la 193. Es el mismo criterio que la decisión X de cosmética.
    - Un "Parfum" sigue saltando aunque haya aceites. Un alérgeno sin ningún aceite declarado (la piedra de arcilla de
      Ecodoo) también sigue saltando.
    - Regresión sobre las 10.167 fichas anteriores: **0 cambios**. **Necesita build.**
    - Hasta entonces, los 5 que quedan limpios solo con el arreglo van a `HASTA_BUILD`: quitamanchas, antical,
      desengrasante de horno, gel WC y gel lavavajillas de Ecodoo.
  - Avisos verdaderos que conviene saber:
    - Lilial en 4 productos de Lagarto (hojas de 2017).
    - Bronopol en Beltrán (detergente en pasta, Vital) y en el lavavajillas Lagarto Limón. Su nombre INCI, "…-1,3-Diol",
      lleva coma: se parte al mostrarse, pero el aviso sale.
    - MIT, BIT y MCI en Lagarto.
    - DEA en dos detergentes Lagarto.
    - Galaxólido y tonalide en jabones perfumados de Marius Fabre.
  - Sin falsos negativos con los criterios del catálogo. Los aceites esenciales declarados por su nombre (limón,
    citronela) no avisan, y lavanda y árbol del té sí, con su propia regla.
  - El generador `gen_products.py` ya acepta cualquier import de `firebase/firestore` (la app lo cambió y rompía la
    regeneración).
  - Regresión del bloque: 0 cambios, más 156 fichas nuevas. Limpias: 57 de 156 (52 sin el arreglo de la 193).

### Hogar, bloque b: ecológicas y Lagarto completo — 2026-10-15 (versión 2026-10-15-hogarb): 488 productos, 743 códigos
Pedido de Mariana, con un añadido suyo: "puedes seguir cargando códigos de hogar aunque no sean ecológicos, así al menos
las usuarias tienen el código en su base". Se carga todo lo que tiene lista oficial completa y código seguro, lleve
perfume o no. Cuatro agentes en paralelo; criterio y revisión aquí (`hogar/b/`, `hogar/junta_b.py`, `hogar/renombra_b.py`).

| Marca | Productos | Limpios | Lista | Código |
|---|---|---|---|---|
| Sonett | 59 | 40 | "Inhaltsstoffliste nach EC 648/2004" o INCI de sonett.eu | violey.com (DE), cruzado con el n.º de artículo de Sonett |
| Sodasan | 75 | 28 | ficha de sodasan.de (erratas corregidas; el original se guarda) | `productEAN` de la propia ficha |
| Etamine du Lys | 51 | 14 | buscador oficial de hojas de composición (enlazado desde etaminedulys.fr) | URL de su tienda, soinature, OPF, URLs de carrefour.fr |
| L'Arbre Vert | 119 | 8 | hojas PDF de composición / INCI de la ficha | `products.json` de su tienda y "CODE EAN" de las hojas |
| Biolù (Italia) | 50 | 13 | ficha de biolu.it, cotejada con la etiqueta PDF oficial | leído del código de barras de esas etiquetas oficiales |
| Marcel's Green Soap | 41 | 0 | ficha de marcelsgreensoap.com | código de la variante / `gtin13` de la ficha |
| Ecover | 37 | 3 | uk/fr/de/be-nl.ecover.com (con UFI) | Violey, Big Green Smile DE/UK, URLs de dm/Rossmann/Carrefour |
| Method | 14 | 0 | methodhome.de/.nl/.be/.ch (methodproducts.co.uk, Cloudflare) | Big Green Smile DE/UK |
| Lagarto | 42 | 8 | hojas 648/2004 de Euroquímica (bloque a) | **catálogos oficiales de lagarto.es** (2021 y 2024), página a página |

- **Lagarto, completo**: los 40 productos que tenían hoja pero no código salen de los dos catálogos de Euroquímica en
  lagarto.es.
  - Escamas amarillas `8410761600067`: confirmado con el catálogo y la foto trasera de Consum. Escamas verdes
    `8410761600074`.
  - Lejía Súper 2 L: el catálogo de 2024 imprime `8410761001131`, con dígito de control inválido; el bueno,
    `8410761001130`, lo dan dos tiendas.
  - La Súper de 1,5 L y la de 2 L tienen hojas distintas y van en dos fichas.
- **"Colorant" genérico se acepta** (178 fichas del catálogo ya lo llevaban: Asevi, Frosch, Fairy…). Se recuperaron las
  fichas que se habían quedado fuera solo por eso.
- **Siguen fuera las listas con componentes sin identificar**: "Granulation excipient", "Polymer", "Aqueous dispersion
  of polymer", "Modified fatty alcohol", "Peg" sin número, "extrait concentré de plante".
- **Ecover y Method (criterio de coreanas)**: cuando una tienda da para el mismo código una lista distinta de la oficial
  (similitud por debajo de 0,85), fuera. Ecover cambia fórmulas entre el Reino Unido y el continente con códigos
  compartidos.
  - 31 fuera por eso, por el Floor Soap (dos listas oficiales para el mismo código) y por los avisos "OJO" del agente
    (otra ficha oficial da otra lista).
  - El agente ignoró el crawl-delay de 600 s de robots.txt de las webs de Ecover: bajó unas 300 páginas, con 3 s entre
    una y otra. No es saltarse una protección, pero conviene saberlo.
- **Bioalquimia: no encontrada.** Ninguna búsqueda da una marca de limpieza con ese nombre: bioalquimia.es es una academia
  y bioalquimia.com tiene el certificado mal. Falta que Mariana confirme el nombre o la web.
- **Biolù es italiana** (Nivel SRL, Lucca), con etiqueta en español. Marcel's no consta en tiendas españolas: se carga por
  la regla de "se vende online".
- **Nombres en español**, con el original entre paréntesis. **58 fichas de Hogar caían en Cuidado personal**: se
  renombraron con el nombre real del producto ("Limpiador de baños", "Limpiador de WC en gel", "Friegasuelos", "Crema
  limpiadora multiusos"…).
  - Al revés, los geles hidroalcohólicos de Sonett y Sodasan ("Desinfectante de manos" los llevaba a Hogar) y el agua
    micelar de bebé de L'Arbre Vert pasan a Cuidado personal.
  - Comprobado: todas las categorías cuadran.
- **Revisión de falsos positivos y negativos**:
  - Sin falsos negativos: búsqueda de isotiazolinonas, bronopol, etoxilados, parfum, galaxólido, Lilial, etc. en la
    lista sin su aviso; 0 casos.
  - Revisados a mano los avisos raros:
    - "Aroma no divulgado" en 7 pastas de dientes de L'Arbre Vert: correcto, como en el resto del catálogo.
    - CI 77266 en un jabón de Marcel's: correcto.
  - **Duda para Mariana**: "Microplásticos" salta en dos detergentes en polvo de Ecover por **"Polyethylene Glycol
    Polyester"**. Es un polímero antimanchas que se dispersa en agua, no una partícula sólida. Los dos llevan perfume, así
    que su ficha no cambia; no se toca el detector sin su decisión.
  - Regresión: 0 cambios en las 10.323 fichas anteriores, más 488 nuevas. 114 limpias.

### Hogar, bloque c: marcas blancas de supermercado — 2026-10-15 (versión 2026-10-15-hogarc): 171 productos, 189 códigos
Pedido de Mariana: líneas eco de supermercado y, con su indicación del 15-10, todo lo de limpieza que tenga lista oficial
completa. Tres agentes; criterio y revisión aquí (`hogar/c/`, `hogar/junta_c.py`, `hogar/renombra_c.py`).
- **Auchan (Alcampo): 160.** El pie de alcampo.es enlaza "Fichas de seguridad e Ingredientes": un iframe que lee un
  listado público de PDF por código (`api.ari.auchan.com`, con la clave que trae la propia página, lo mismo que hace el
  navegador).
  - Son 192 hojas 648/2004 de los fabricantes: McBride, Iberfrasa, Persán, Linasa, Saraya, Incasa, La Tuna, Nicols…
  - El EAN viene en la hoja o lo asocia el listado oficial de Alcampo.
  - Incluye la línea eco Medio Ambiente / Better Life: lavavajillas sin perfume Ecolabel, suavizante Ecocert, detergente
    con aloe, limpiahogar, cocina y baño, abrillantador, limpiacristales, y ácido cítrico, bicarbonato y tierras de
    Sommières de auchan.fr.
  - Fuera:
    - Pastillas de Eurotab: "Granulation Excipient", "Polycarboxylates" y extracto de fermentación.
    - El limpiacristales de 750 ml: su hoja es la de 500 ml.
    - El detergente ropa oscura `8411174004152`, ya descartado con Incasa.
    - Lo de auchan.fr que solo trae rangos.
  - Las lejías de La Tuna no declaran el agua: entran tal cual, porque es la hoja legal del fabricante.
- **Dia: 19.**
  - Listas de Persán (`productos.persan.es`) con el código visto en la trasera de dia.es.
  - Composición completa en la etiqueta: vinagre de limpieza y sal para lavavajillas.
  - Fuera:
    - Las 6 lejías y el amoníaco con lista de Asturquimia: Dia compra la misma referencia a varios fabricantes y la foto de
      su etiqueta es de otro (La Tuna, Elaboraciones Químicas del Sur).
    - El agua destilada: no es un producto de limpieza.
    - Las 62 que solo traen rangos: sus fabricantes no publican listas.
- **Tandil (ALDI): 2.** Cápsulas 3 en 1 universal y color: hoja de SPB Global (detergentdata.com, país España, 09-04-2026),
  con el código en la misma hoja.
- **Sin nada (bloqueados o sin listas):**
  - **Lidl W5 y Formil.** El buscador oficial `detergents.lidl-info.com` sigue dando 504 (probado el 15-10). Las traseras
    solo traen rangos. Ecolabel da los códigos de W5 Nature (`4056489846345`, `4056489733850`, `4056489733843`,
    `4056489889113`, `4056489889120`, `4056489889137`, `4056489314653`) para cuando vuelva el buscador.
  - **Carrefour Eco Planet.** carrefour.es/.fr/.be/.pl con anti-bot, que no se salta. El fabricante (Incasa) no publica
    las hojas de Carrefour.
  - **Eroski.** Su línea eco se llama "EROSKI ECO" (la hace Incasa, según Ecolabel), sin códigos ni listas públicas. Sus
    tiendas piden reCAPTCHA.
  - **Dia y Eroski no tienen hoy "Nature/Natur" de limpieza.**
  - `infodetergent.dia.es` redirige a un dominio con TLS roto ("dh key too small"): no se fuerza.
- **Nombres:**
  - **50 fichas de Hogar caían en Cuidado personal.** Se renombraron con su nombre real: pastillas y power balls → "Limpiador
    de WC…", "Friegasuelos para parquet", "Antical protector de lavadora", "Desincrustante…", "Perfumador de ropa…",
    "Potenciador de lavado…".
  - **Fuera, a la espera de mejorar el detector:** el cuidado del calzado y del cuero de Auchan (8). No hay nombre honesto
    que la app reconozca como Hogar.
- **Propuesta para Mariana (detector, necesita build):** ampliar las palabras fuertes de Hogar de `guessCategoria`. **Hecho el 2026-10-15 (ver "Detector: palabras de Hogar").**
  - Ya van 142 fichas renombradas en los bloques a, b y c, y las marcas blancas tienen muchas más.
  - Palabras propuestas: "WC" suelto, "pastillas cisterna", "parquet", "vitrocerámica", "lavadora", "plancha", "calzado",
    "betún", "cuero", "salfumán", "agua fuerte", "vinagre de limpieza", "jabón para la ropa", "bicarbonato", "ácido
    cítrico", "toallitas limpiadoras".
- **Revisión de falsos positivos y negativos**:
  - Escaneo de falsos negativos: 0 de verdad. "Tetramethyl Acetyloctahydronaphthalenes" (Iso E Super) no tiene regla
    propia; donde aparece, el producto ya avisa por el perfume.
  - **Pregunta para Mariana:** "Polyethylene Glycol" sin número no lo marca ninguna regla. La de Hogar "Alcoholes
    etoxilados y PEG" cubre PEG-n, y es la misma sustancia.
    - Afecta hoy a 4 fichas: Fairy Poder 3 en 1, Natulim Eco Pastillas, pastillas ECI y pastillas antical Dia.
    - Las pastillas antical Dia (`8480017247995`) esperan en `PENDIENTE_DECISION` y no salen en Alternativas hasta que
      decida.
  - Regresión: 0 cambios en las 10.811 fichas anteriores, más 171 nuevas.

### Detector: palabras de Hogar y "Polyethylene Glycol" — 2026-10-15 (versión 2026-10-15-hogard), decisión de Mariana
Las dos propuestas del bloque c, aprobadas por Mariana el 15-10 ("Paso número 1, sí, hazlo. Sí, añade ese nombre a la
regla"). **Necesitan build.**
1. **`guessCategoria` reconoce más Hogar** (`HOME_EXTRA` en `products.js`):
   - Palabras: WC, inodoro, cisterna, parquet, vitrocerámica, inducción, lavadora, secadora, planchado, agua de plancha,
     calzado, zapato, betún, autobrillante, autoaplicador, cuero, salfumán, agua fuerte, vinagre de limpieza o doméstico,
     bicarbonato, ácido cítrico, carbonato sódico, cristales de sosa, jabón de Marsella o potásico, escamas de jabón, "para
     la ropa".
   - Como son más amplias que `STRONG_HOME`, solo cuentan si el nombre **no** es claramente de cuidado personal: dientes,
     bucal, cuero cabelludo, cabello, piel, cuerpo, facial, manos, bebé, íntimo, desodorante, ducha, labial, ojos,
     maquillaje…
   - **Probado y descartado: "limpiador" suelto** (y "reiniger"/"nettoyant"). En la primera regresión pasaba a Hogar 133
     limpiadores faciales (CeraVe, Avène, La Roche-Posay, Anua…). También "jabón negro", que atrapaba el Black Soap de
     Rituals.
   - Regresión final: **1 cambio**. El jabón sólido de bicarbonato "casa y persona" de Biolù pasa a Hogar, y vale (es para
     las dos cosas).
   - Las 142 fichas renombradas en los bloques a-c siguen bien. Con esto, lo que llegue sin nombre retocado (escaneos de
     Open Products Facts, marcas blancas) cae mejor.
   - **Entran por fin las 9 de calzado y cuero de Auchan** (crema autobrillante ×3, autoaplicador ×2, esponja ×3, limpiador
     de cuero), que se habían dejado fuera. Todas con avisos verdaderos: perfume, MIT/MCI/OIT, D4/D5/D6, TBOEP.
2. **"Polyethylene Glycol" y "polietilenglicol" entran en la regla de Hogar "Alcoholes etoxilados y PEG"**: es la misma
   sustancia que los PEG-n.
   - Cambia 1 ficha: las pastillas antical de Dia `8480017247995` ganan el aviso, y salen de `PENDIENTE_DECISION`.
   - Fairy Poder 3 en 1, Natulim Eco Pastillas y las pastillas ECI ya avisaban por otros PEG.
   - La regla 191 (microplásticos) sigue excluyendo "polyethylene glycol", como antes.
- Regresión de la versión: 0 cambios en las 10.982 fichas, más 9 nuevas (el calzado).

### Nombres solo en castellano — 2026-10-15 (versión 2026-10-15-nombres), petición de Mariana
Mariana vio en Alternativas "Friegasuelos para fregadoras (Bodenreiniger für Scheuersaugmaschi…)": los
nombres de las marcas ecológicas de Hogar llevaban detrás, entre paréntesis, el nombre original del envase
(alemán, francés, neerlandés o inglés). **Regla: el nombre va solo en castellano**; el original no se
pone (el código ya identifica el envase).
- Quitado en 388 fichas de Sonett, Sodasan, Ecover, Ecodoo, Etamine du Lys, L'Arbre Vert, Marius Fabre y
  Method. Las de L'Arbre Vert y Etamine du Lys que iban al revés ("Recharge … (recarga …)") quedan con el
  castellano ("Recarga limpiacristales"…), y se tradujeron restos en francés ("Douceur d'almendra" →
  "dulzura de almendra", "huile d'almendra" → "aceite de almendra", "2 à 6 años" → "2 a 6 años"). Se dejan
  los paréntesis en castellano ("(recarga)", "(pastilla y copos)"), y los nombres de producto que son marca
  (Color Riche, Baume Lèvres…) no se tocan.
- Seis fichas eran Hogar solo por la palabra extranjera ("nettoyant", "floor cleaner", "inox"): pasan a
  "Friegasuelos" (Ecodoo, y Method limón y jengibre / para suelos de madera), "Limpiador de lavadora y
  lavavajillas 3 en 1" y "Spray limpiador de cocina acero inoxidable" (L'Arbre Vert) y "Limpiador de cocina
  para frutas y verduras" (Ecodoo). Este último caía entonces en "Limpiadores de cocina y baño", así que
  `tipos.py` excluye "frutas y verduras" de ese tipo (sigue sin tipo, como antes; tabla de la app
  regenerada con `exporta_js.py`, entra con el próximo build).
- Comprobación: 0 cambios de aviso o categoría en las 11.016 fichas; en Alternativas 0 cambios de tipo o
  subtipo, 77 nombres más cortos.
- **Amazon de "Limpiadores de muebles y suelos"** (pregunta de Mariana): de los cinco, solo el Nuncas Livax
  Mobili&Design para madera lacada tiene ficha individual (`B07DLWP1V2`; el pack de 2 se descarta). Biolù
  Friegasuelos Eucalipto, Etamine du Lys cera de abeja y los dos de Sonett no salen en Amazon.es
  (anotados en `amazon_sin_ficha.json`).

### Amazon · Manucurist (2026-10-15, alternativas 2026-10-15i)
Los 118 Manucurist de Alternativas buscados en Amazon.es con el buscador (sin abrir Amazon). **18 con
ficha individual** del tono exacto: Aceite Verde, Active™ Blur, Active™ Glow Blueberry, Cranberry, Grape y
Raspberry, Base Coat Vitaminada Green™, Top Coat Green Flash™ y los Esmalte Green™ Beige, Bois de Rose,
Bubble, Dark Pansy, Hollyhock, Milky White, Neon Pink, Shell Beige, Ultramarine y Victoria Plum. **4
dudosos**: Active™ Shine (hay varios tonos y la ficha es el Nude), Diluyente Green Flash™ (título sin
producto, el slug dice quitaesmalte), Lisa Lilas (título "Smooth Lilac") y Old Rose (código antiguo). La
ficha de "Neon Pink" no se da al Green Bloom. Se descartan las fichas Green Flash (semipermanente) para los
esmaltes Green. **52 sin ficha** (anotados) y **44 para repetir**: el cupo de búsquedas del turno se acabó
antes de la segunda búsqueda, o el tono sale nombrado en los resultados pero sin URL propia (Dune, Fairy,
Pop, Tangerine, Tweed, Red Velvet, Rose Mountbatten, Active™ Plump Aqua/Pink Glazed…); lista en el
scratchpad (`amz4/reintentar.json`).

### Detector: resina de tosilamida/formaldehído como alérgeno de contacto — 2026-10-15, decisión de Mariana
Nueva entrada en "Otros a tener en cuenta" de la app (`OTROS_INGREDIENTES`, junto a acrilatos y sulfitos):
**"Resina de tosilamida/formaldehído (alérgeno de contacto)"**, solo cosmética y solo coincidencia exacta
(Tosylamide/Formaldehyde Resin, Toluenesulfonamide/Formaldehyde Resin y sus variantes). Necesita build.
- **Corrección de lo que se le dijo a Mariana**: se le propuso diciendo que la llevaban 71 productos del
  catálogo (41 esmaltes de essence en Alternativas). No era así: el recuento buscaba "tosylamide" a secas.
  En el catálogo **no hay ninguna** Tosylamide/Formaldehyde Resin; hay **Tosylamide/Epoxy Resin** (53: 51
  essence, 2 Manucurist; la resina que la sustituye en los esmaltes "5-free"), Tosylamide suelta (14,
  Essie y Maybelline) y Ethyl Tosylamide (4, Essie). Ninguna de esas entra en la entrada nueva.
  Regresión: 0 cambios en 11.016 fichas; Alternativas no cambia. Sirve para lo que se escanee o aporte.
- La TSFR ya hacía saltar "Formaldehído libre" (otros riesgos, IARC 1) porque el alias "formaldehyde" la
  coge; se deja así a la espera de que Mariana decida (ver pendientes).
- **Pendiente de Mariana**: (1) si la Tosylamide/Epoxy Resin también se señala (alérgeno mucho más débil:
  casos publicados pero raros; sacaría de Alternativas 41 esmaltes de essence; los 2 de Manucurist ya están fuera por otros avisos); (2) si la
  TSFR debe seguir saltando también como "Formaldehído libre" o solo como alérgeno.

### Rituals: fuera las 3 velas cuya "lista" era el aviso de peligro — 2026-10-25 (versión 2026-10-25-velas, alternativas 2026-10-25d)
Mariana vio en Alternativas (Ambientadores) la **Vela aromática de lujo Private Collection Medium Precious Amber** (8719134115499) y en
rituals.com su apartado "Atención": "Puede provocar una reacción alérgica en la piel. Tóxico para los organismos acuáticos, con efectos
nocivos duraderos… CONTIENE Tetramethyl Acetyloctahydronaphthalenes".
- **El error:** en la carga de Rituals (2026-10-03) entraron 3 velas cuya "lista" no era la composición sino los nombres de la frase
  CONTIENE del aviso CLP: Precious Amber ("1-(1,2,3,4,5,6,7,8-octahydro-2,3,8,8-tetramethyl-2-naphthyl)ethan-1-one", el nombre químico
  del mismo Tetramethyl Acetyloctahydronaphthalenes, un solo "ingrediente"), Sweet Jasmine (8719134115505; nueve alérgenos de
  perfume) y Goji Berry (8719134109528; cinco). Sin cera ni base, no es una lista completa: por la regla de siempre no debieron
  entrar. La de Precious Amber, al no reconocer el detector ese nombre químico, salió sin avisos y se recomendó en Alternativas.
- **Hecho:** las 3 velas **fuera del catálogo** (catalogo.json y la copia de la app). Regresión: 0 cambios en el resto.
- **Para que no vuelva a pasar:** `genera.py` ya no enseña un ambientador o una vela si su lista no nombra una base (cera, parafina,
  agua, alcohol, glicol, disolvente, propelente…): sin ella, la "lista" es la frase CONTIENE. Revisado el catálogo entero: no hay más
  fichas cuya lista sea solo alérgenos de perfume (los recambios de Air Wick llevan "Parfum" y salen del portal de Reckitt; tienen
  aviso y no están en Alternativas). Las demás listas muy cortas de Alternativas son de verdad (bicarbonato, ácido cítrico,
  vaselina, aceites puros, aguas termales…).
- Ambientadores en Alternativas: queda 0 (la Precious Amber era la única).

### Tipos: el "Eyeshadow Top Coat" de Rituals no es un esmalte — 2026-10-16 (alternativas 2026-10-16a)
Visto por Mariana revisando los contornos de ojos: "Sombra de ojos Make-Up Collection Eyeshadow Top Coat" (Rituals,
8719134216226) caía en "Esmaltes y cuidado de uñas" con subtipo base-top por "top coat". `tipos.py`: el tipo esmalte
excluye "sombra" y "eyeshadow"; en `lineas.json` su subtipo pasa a `sombra`. Pasa a "Sombras, lápices de ojos y
cejas". Es el único producto que cambia de tipo. Tabla de la app regenerada con `exporta_js.py` (próximo build).

### Amazon · tercera tanda (2026-10-16, alternativas 2026-10-16b)
- **Lagarto Jabón vegetal natural (pastilla)** `8410761000898` → `B0C816RS2P` ("PACK (2 x 150 g)", el formato de venta),
  pedido por Mariana. El buscador la daba como "sin fecha de reposición"; si el enlace de Mariana lleva a otra ficha con
  stock, se cambia.
- **Manucurist, segunda ronda de los 44 pendientes**: 0 fichas nuevas. Unos 15 tonos Green (Candy, Dune, Fairy, Pink
  Sand, Red Velvet, Rose Mountbatten, Tangerine, Tweed…) salen en Amazon.es solo como opción de color dentro de la ficha
  de otro tono o en carruseles, nunca con su propia URL: sin botón. Los 44 a `amazon_sin_ficha.json`.
- **Rare Beauty y Rhode (62)**: **ninguno con botón**. 24 fichas encontradas pasan a dudosas por el **punto 5**: no hay
  tienda de la marca en Amazon.es; títulos genéricos de revendedor ("RARE BEAUTY Original") y reseñas de miniaturas
  recibidas en lugar del tamaño normal. Mismo criterio que las marcas blancas de súper (2026-10-13). 38 sin ficha.

### Amazon · cuarta tanda (2026-10-16, alternativas 2026-10-16c): NYX, Catrice y Kiko (parte 1)
Antes de enlazar se mira si la marca tiene **tienda oficial** en Amazon.es (punto 5): NYX, Catrice y KIKO sí
(`/stores/NYXPROFESSIONALMAKEUP/…`, `/stores/Catrice/…`, `/stores/KIKOMilano/…`, títulos con el formato de la marca).
- **NYX (60)**: 26 con ficha del tono exacto (Line Loud, Blade & Shade, Epic Smoke, Micro Brow, Wonder Pencil Deep y
  Warm Deep). 7 dudosos: los dos grupos de Line Loud apuntaban a una ficha sin tono que no se sabe si es la general,
  Vivid Rich con título de revendedor o solo con número, y grupos de tonos con fichas de un solo tono. 24 sin ficha; 3
  por repetir (Epic Smoke White Smoke y Slate Smoke, Muave Grit).
- **Catrice (32)**: 1 (Under Eye Brightener 020 Warm Nude). Los 16 Gel Affair solo tienen fichas genéricas sin tono:
  sin botón. 3 dudosos, 28 sin ficha.
- **KIKO, primeros 60 de 246**: 14 (Unlimited Double Touch 111, 112, 129, 154, 156, 157; 3D Hydra 01, 08, 47-50;
  Unlimited Matte Loose Powder 06; Neutral Eye Base, la ficha actual). 24 dudosos: los Unlimited Matte Fusion Pressed
  Powder solo están como "Matte Fusion" en fichas de 2017-2020 (código nuevo: puede ser otra fórmula), grupos de
  tonos con ficha de un tono, el 104 llamado "Powder Blush", Candy Crush sin tono. 22 sin ficha.
- Quedan en cola: 186 KIKO, 139 essence y las demás.

### Batiste: código aportado por una usuaria, decisión de Mariana — 2026-10-16 (versión 2026-10-16-batiste)
Aportación en el panel: `5010724535950` "Batiste Dry Shampoo" con foto del frontal (envase blanco con hojas verdes y
amarillas, el del Original) y la lista: Butane, Isobutane, Propane, Oryza Sativa (Rice) Starch, Alcohol Denat., Parfum,
Cetrimonium Chloride, Distearyldimonium Chloride, Alpha-Isomethyl Ionone, Benzyl Benzoate, Benzyl Salicylate, Citral,
Geraniol, Limonene, Linalool. El código sale en Buscados (una usuaria lo escaneó sin resultado).
- **Fuentes**: las webs de Batiste (batistehair.es, batiste-hair.eu) no publican ingredientes ni códigos. OBF tiene el
  código como "Batiste Dry Shampoo" (Reino Unido) sin lista. La lista aportada es **idéntica, ingrediente a ingrediente**,
  a la del Original 200 ml `5010724527481` (foto de la etiqueta de Consum/Dia, 2026-10-10).
- **Decisión de Mariana**: catalogarlo. El código se suma a la ficha del Original, que pasa a llamarse "Champú en seco
  Batiste Original" (sin tamaño: el del nuevo código no se sabe). Es una excepción a la regla 2-bis decidida por Mariana;
  no se amplía a otros Batiste sin lista.
- Revisadas Dia (solo el Original) y Consum: el **Cherry** `5010724526798` tiene foto trasera con el código, pero la
  lista da la vuelta al bote y solo se lee hasta "Distearyldimonium Chloride": incompleta, no entra.

### Falso negativo de perfume: "X% de ingredientes de origen natural" en la lista — 2026-10-16 (versión 2026-10-16-origen)
Visto buscando un champú seco limpio para Mariana: los dos Klorane "Champú seco con avena y Ceramide" salían limpios
llevando **Fragrance (Parfum)**. Causa: la lista de las webs de Pierre Fabre trae pegada al final la frase de marketing
"87% de ingredientes de origen natural" (o "Polvos de origen 100% natural"), y la regla de la app que da por natural el
perfume (`NATURAL_FRAGRANCE`: "de origen natural", "100% natural"…) la leía como si hablara del perfume.
- **Arreglo en los datos** (sin build): quitada la frase de **121 listas** (Klorane 64, A-Derma 38, Avène 10, Ducray 9);
  no es un ingrediente. Regresión: **81 fichas ganan "Fragancia no divulgada (parfum)"** y nada más; ninguna otra cambia.
  **32 salen de Alternativas** (7 tenían enlace de Amazon).
- Las frases que sí hablan del perfume ("100% Natural Parfum" de Cocunat, "aceite esencial" de Ben & Anna) se quedan:
  la regla es para eso.
- **Pendiente (app, próximo build, a decidir)**: que `NATURAL_FRAGRANCE` no case "% de ingredientes de origen natural"
  ni "polvos de origen", por si vuelve a entrar una lista con la frase pegada (escaneos, aportaciones).
- **Champú seco limpio**: ninguno de los 26 del catálogo (todos llevan perfume). Además el tipo "Champús" excluye "seco".

### Amazon · quinta tanda (2026-10-16): KIKO parte 2 y essence
- **KIKO, 70 más**: 13 (Creamy Colour Comfort Lip Liner 06, 16, 19, 21, 22, 23; Invisible Lip Liner; Sun Protection
  Lip Balm SPF 50 y Lip Gloss SPF 30 01 y 02; Extra Volume Wash Off; Maxi Mod Waterproof; Lasting Gel Eyeliner).
  10 dudosos (grupos de tonos con ficha de un tono), 47 sin ficha (colecciones nuevas o limitadas no están).
- **essence: sin botón (punto 5)**. No aparece tienda de marca en Amazon.es (al revés que Catrice, de la misma casa);
  títulos de distribuidor ("Ess.", "Esence", mayúsculas) y los esmaltes gel nuevos (4059729585…) solo tienen fichas
  de 2022 que pueden ser la gama anterior. 35 a dudosos, 35 sin ficha, y **los 5 essence que ya tenían botón pasan
  también a dudosos** (mismo criterio). Si se confirma una tienda oficial de essence, se reactivan.

### Detector: el "Aroma" deja de ser riesgo medio en boca y labios — 2026-10-16, decisión de Mariana (próximo build)
Pregunta de Mariana: ¿la evidencia sostiene "riesgo medio" para el Aroma? Revisión:
- La ficha 188 decía "Medio", pero su propia evidencia era "divulgación limitada; menor asociación con ftalatos que
  las fragancias": el medio venía heredado del Parfum. Los estudios de ftalatos en productos de higiene (Dodson et al.
  2012, EHP; Guo, Wang y Kannan, Arch Environ Contam Toxicol) los encuentran en productos **perfumados**; no se ha
  encontrado ningún dato de ftalatos ni almizcles en saborizantes de dentífricos, y el DEP no es un aroma alimentario.
- Componentes: el trans-anetol tiene actividad estrogénica **débil, in vitro y a concentración alta** (no en células
  Ishikawa por debajo de niveles tóxicos; metabolitos +25 % de proliferación en MCF-7 a 100 µM): señal muy floja.
- Lo demostrado es la **alergia de contacto**: los saborizantes son el primer alérgeno de las pastas de dientes (revisión
  BJD 2026, resumen: 133 de 232 casos; canela, mentol/carvona, anetol, eugenol).
**Decisión de Mariana**:
- **Boca y labios** (pastas, colutorios, geles bucales, labiales; también complementos en gominola): el Aroma pasa a
  **"Otros a tener en cuenta"** como "Aroma no divulgado (sabor)" — no cuenta para el índice; nota de alergia.
- **Resto de cosmética** (coloretes, bases, polvos, lubricantes…): el Aroma hace de perfume y cuenta como
  **"Fragancia no divulgada (aroma)"** (ficha nueva 216, riesgo medio, mismas exenciones que el parfum).
- **Alimentación**: sin cambios (ficha 188, solo Alimentación).
- Cómo se decide (`aromaEsSabor` en products.js): por el **nombre** del producto (dent-, colutorio, encías, labial, lip,
  gloss, bálsamo labial…) y, si no, por la lista (flúor, sacarina, sucralosa, xilitol, estevia, sílice hidratada,
  cetilpiridinio, nitrato potásico, hidroxiapatita, estaño; azúcar, pectina, gelatina). Sin nombre, un labial sin esas
  señales cuenta como fragancia (el aviso de antes, riesgo medio). La app pasa ahora el nombre a `matchIngredients` y
  `matchOtros`; también `limpios.mjs`, `verifica.mjs` y la regresión.
- **Regresión (11.016 fichas): 491 cambian, solo en el Aroma**: 422 a "Aroma no divulgado (sabor)" y 69 a "Fragancia no
  divulgada (aroma)" (coloretes NYX/Catrice/Deliplus, bases y polvos essence/KIKO, 2 lubricantes íntimos). Ninguna otra
  ficha cambia. Alternativas no cambia (1.643): esos productos siguen con un aviso.
- Los lubricantes de Durex y Control con Aroma quedan como fragancia (mucosa, no se ingiere): revisable si Mariana quiere.

## Navegador headless (para webs renderizadas por JavaScript)
Hay Chromium en la máquina y Playwright se instala con `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
npm install playwright`. **El proxy de la sesión no digiere el TLS 1.3 de Chromium**: hay que
lanzarlo con `--ssl-version-max=tls1.2 --disable-http2 --disable-quic
--ignore-certificate-errors` y `proxy: {server: process.env.HTTPS_PROXY}`; si no, todo da
`ERR_CONNECTION_RESET`. Con eso Sesderma y Bioderma renderizan; Cloudflare (SkinCeuticals) no.

## Fuente principal: la web oficial de cada marca (comprobado 2026-09-09)
Casi todas publican la ficha con EAN + INCI completo, así que **la web de marca manda** y ya
no dependemos de que el producto esté en Open*Facts: se recorre el catálogo entero de la marca
y se añade todo lo que traiga EAN + INCI. Open*Facts queda solo para la foto y como respaldo.

| Marca | Sitemap | EAN en la web | INCI en la web | Cómo se saca |
|---|---|---|---|---|
| Vichy | sí | sí | sí | `product-composition` + `"product_info":"<nombre>::<EAN>"`; tonos en `v-vch-variant-selector` |
| La Roche-Posay | sí | sí | sí | `product-ean` y `:upc-list` (varios tamaños); INCI en el atributo `other-ingredient`; nombre en la miga de pan |
| CeraVe | sí | sí | sí | mismo grupo, marcado propio (`product-details`) |
| Garnier | sí (`/sitemap.xml`) | sí | sí | fichas en `/marcas/<gama>/<subgama>/<slug>`; INCI tras `INGREDIENTS:` |
| Eucerin | sí (`/sitemap`) | sí | sí | INCI como array ordenado `ingredients[].IngredientTitle.value` en el JSON de la página |
| Nivea | sí | sí | sí | **el EAN va en la propia URL**: `tonico-facial-suave-40058081826880244.html` → EAN 4005808182688 |
| Avène | sí (`/product.xml`, 149 fichas) | sí | sí | **el EAN va en la URL**; INCI tras "Ingredientes Composición" |
| Cosmia (Alcampo/Auchan) | — | sí, API de compraonline.alcampo.es (`bop`), con pausas | composición en auchan.fr, mismo EAN | ver su apartado |
| Mustela | Shopify (`products.json`, 117 fichas) | sí, `barcode` en `/products/<handle>.js` | sí, en la ficha | web oficial sola; ver su apartado |
| Nenuco | sí (`sitemap-0.xml`, 10 fichas) | **no** | sí | código solo con nombre y tamaño exactos o lista idéntica |
| Evax · Tampax (P&G) | solo 3 fichas de Tampax; las de Evax por la web | sí, en el bloque de reseñas de cada ficha (`bvData.eaNs`), mezclado entre familias | no hay INCI: composición en dos artículos de evaxtampax.es | código solo si es único de una familia; ver su apartado |
| Ausonia (P&G) | sí (`sitemap.xml`, 153) | sí (`gtin` por variante) | composición solo de la gama Discreet | ver "Higiene íntima y menstrual" |
| Endocare (Cantabria Labs) | — | no; SkinLovers y Douglas ES | no; incidecoder (SkinLovers transcribe mal) | dos fuentes idénticas o nada; ver su apartado |
| Vaseline · TRESemmé (Unilever) | Vaseline: solo vaseline.com/uk | sí, por variante (`data-productvariants`) | sí, por variante | como Dove, `dvcurl.sh` |
| Gliss (Henkel) | sí (schwarzkopf.es) | sí, `gtin` + código en el archivo de la foto | sí | ver su apartado; Syoss sin códigos |
| Babaria | sí (`product-sitemap.xml`) | no en el texto: imagen de la galería (REF+EAN), enlaces "Comprar", Druni | sí | ver su apartado |
| Byphasse | — | no; `gtin13` de Druni solo con lista idéntica | sí | ver su apartado |
| Lactovit | API de WordPress | en la imagen de la etiqueta oficial | en la imagen de la etiqueta oficial | transcrita; ver su apartado |
| Manucurist | Shopify (`/es/products.json`) | sí, `barcode` por variante en `.js` | sí, "Ingredientes / INCI" (algunas en castellano o copiadas: revisar) | ver su apartado |
| SVR | Shopify (es.svr.com y fr.svr.com) | sí, `barcode` por variante en `.js` | sí, pero **en castellano en muchas fichas de la española**: usar la francesa del mismo código | ver su apartado |
| Cetaphil (Galderma) | sí (`sitemap_index.xml`, 17 URL) | **no fiable**: el identificador de la ficha a veces es interno; confirmar con OBF/dosfarma | sí, bloque "Ingredientes" con código FIL | ver su apartado |
| MET (You Are The Princess) | Shopify (`/collections/met`) | sí, `barcode` por variante en `.js` | sí, bloque INGREDIENTES (transcrito, con erratas: validar) | ver su apartado |
| Salt & Stone | Shopify (`products.json`) | sí, `barcode` por variante en `/products/<handle>.js` (UPC) | sí, modal "Full Ingredients" por aroma | ver su apartado |
| Rare Beauty | Shopify (`products.json`) | sí, `barcode` por variante en `/products/<handle>.js` (UPC `840122…`) | sí, bloque "Full Ingredients", con cabecera por tono cuando cambia | ver su apartado |
| Medik8 | Shopify (`es.medik8.com`, `pt.medik8.com`) | sí, `barcode` por variante en `.js` (envase UE; el británico es otro código) | **traducida** en ES; en INCI ficha a ficha en nl/pt/de/fr/it.medik8.com (mismos códigos) | ver su apartado |
| Durex | sí (`sitemap-0.xml`) | **no** (SKU internos): dosfarma + Atida | solo 13 fichas (lubricantes); preservativos sin lista | ver su apartado |
| Control | Shopify (control.es/.it/.pt) | sí, `barcode` en `.js` | traducida en .es; INCI en .it/.pt, solo en las cremas | ver su apartado |
| Cumlaude Lab | sí (`/es/sitemap.xml`) | **no** (SKU interno): Atida, atado por lista idéntica | sí, INCI con ";" | ver su apartado |
| Saforelle | es.saforelle.com (4 fichas) + pt.saforelle.com (Shopify) | sí (`data-eans` en ES, `barcode` en PT) | ES casi siempre traducida; PT en INCI | ver su apartado |
| Kiko Milano | sí (`/es-es/sitemap.xml`, una ficha por tono) | sí, `barcodes` en `__NEXT_DATA__` | sí, `ingredient_list` (de PDF: palabras partidas, hay que limpiar) | ver su apartado |
| Rituals | sí (`/es-es/sitemap-es-es.xml`) | sí, `eanCode` en su buscador (Algolia `prd_products_b2cweb_es`) | sí, `productDetails.inci` (Hogar casi siempre sin lista) | ver su apartado |
| Beauty of Joseon | Shopify global (`beautyofjoseon.com`, sin tienda UE) | sí, `barcode` en `.js` (EAN coreano, el mismo en la UE) | sí, dos listas: EE. UU. y UE/ROW ("AQUA…"): se usa la UE | ver su apartado |
| COSRX | Shopify global (`cosrx.com`); el mercado UE (`localization=PT`) tiene sus propias fichas (`_cpnp`) | sí, `barcode` en `.js` (coreano); EAN UE en Druni/Primor/OBF | sí, por ficha ("Ingredient List" o pestaña INGREDIENTS) | ver su apartado |
| Anua | Shopify (`anua.com`); mercado internacional (`localization=NL`) con fichas propias | sí, `barcode` en `.js` (envase coreano/EE. UU.); EAN UE en Druni/Primor/OBF, atados por lista | sí, pestaña "Ingredients" (OCR de etiqueta: erratas) | ver su apartado |
| Uriage | sí (`/ES/es/mapa-del-sitio.xml`) | **no**: Primor, Atida, Druni (atados por lista o nombre) | sí, bloque "INCI" (separadores mezclados, palabras partidas) | ver su apartado |
| Nuxe | Shopify (`es.nuxe.com`); ~30 % del `products.json` da 404 en España | sí, `barcode` en `.js` | sí, pestaña "Ingredientes" (cortar antes de la FAQ) | ver su apartado |
| Martiderm | sitemap de 2020 (404); fichas por los listados de gamas | **no**: Druni, Primor, Atida (por nombre) | sí, "Ingredientes" | ver su apartado |
| Olaplex | Shopify (`es.olaplex.com`) | casi nunca (3): Druni, Primor (UPC con 0) | sí, "LISTA COMPLETA DE INGREDIENTES" (solo fórmula 2025) | ver su apartado |
| Caudalie | sí (`/sitemap.xml`, incompleto: sumar categorías) | sí, `gtin13` en el JSON-LD | sí, "Lista completa de ingredientes" en el JSON-LD | ver su apartado; la web puede ir por delante del envase |
| KH-7 | — | no: Consum/Alcampo/Mercadona (UFI) | ficha 648/2004 en PDF en kh7.es | ver su apartado |
| Finish · Air Wick · Cillit Bang (Reckitt) | webs de marca (`page-data.json`); portal rbeuroinfo.com (Salesforce, Apex) | casi nunca: nombre de la foto oficial (GTIN de Salsify) o `barcodeNumber`; OPF | sí, ficha 648/2004 del portal (con CAS; idioma `es`) | ver su apartado; regla de las dos fórmulas |
| Wipp Express · Dixan · Vernel · Neutrex (Henkel) | no (las webs enlazan al portal) | no: OFF/OPF con foto | sí, PDF 648/2004 en mysds.henkel.com (OData, con CAS y perfume desglosado) | ver su apartado; Colon es de Reckitt |
| Flota (Persán) | no | **sí: el portal busca por EAN** (candidatos de OFF/OPF) | sí, productos.persan.es (648/2004) | ver su apartado; un EAN con dos fichas = fuera |
| Frosch (Werner & Mertz) | sí (frosch.es) | **sí, `data-widget-ean` por formato, y la ficha lo repite** | sí, PDF por EAN en detvo.werner-mertz.de | ver su apartado |
| Bosque Verde (Mercadona) | — | API de Mercadona | ficha 648/2004 del fabricante (Francisco Aragón, SPB), contrastada con la etiqueta | ver su apartado |
| Lacer | laceroralhealth.com (web dental oficial) | no: C.N. por formato → EAN 847000+C.N.; `8430340…` por tiendas | sí | ver su apartado |
| Oral-B (P&G) | oralb.es | sí | **no** (ni UK/DE/PT) | dos fuentes idénticas; ver su apartado |
| Catrice · essence (Cosnova) | sí (sitemap de producto por país, `es-es`) | sí, `gtin13` en el JSON-LD y `gtin` en el objeto de producto | sí, `c_inciList` del mismo objeto (o referencia `$xx` en los datos de Next.js) | ver su apartado |
| Davines | Shopify por país: **es.davines.com** (la global va atrasada) | sí, `gtin13` + `sku` en el JSON-LD y en el nombre de la foto | sí, completo en la ficha | web española; ver su apartado |
| Haruharu Wonder | Shopify (`products.json`, 45 fichas) | sí, `barcode` en `/products/<handle>.js` | sí, modal "Full Ingredients" | web oficial sola; ver su apartado |
| Ducray · Klorane · A-Derma | sí (`product.xml`: 67 · 110 · 64) | sí, **en la URL** | sí (`composition_inci`) | plataforma de Avène; gama desde la URL en Ducray y A-Derma; ver su apartado |
| ISDIN | sí (310 fichas) | **no**; EAN en la API de Douglas ES y en el JSON de SkinLovers | sí | código solo si la lista de la tienda es idéntica a la ficha de isdin.com; ver su apartado |
| Bioderma | sí (108 fichas) | no; `barcode` en el JSON de SkinLovers | **no**; SkinLovers e incidecoder | dos fuentes idénticas o nada (50 códigos); antes incidecoder + foto de OBF; ver sus apartados |
| Sesderma | sí (~120 fichas ES) | no; Douglas ES y SkinLovers | no; SkinLovers, Douglas e incidecoder | dos fuentes idénticas o nada (11 códigos); ver su apartado |
| SkinCeuticals | — (Cloudflare en todas las webs de la marca) | no; `barcode` en el JSON de SkinLovers | no; SkinLovers (lista INCI al final del bloque "Ingredients") e incidecoder | dos fuentes idénticas o nada (21 códigos); ver su apartado |
| Neutrogena | sí (`/sitemap.xml`) | sí | sí | EAN en `data-mm-ids`; INCI en `data-sb-field-path="product.ingredients"` (a veces un `<p>` por ingrediente); ver su apartado |
| Cien (Lidl) | API lidl.es / lidl.de | sí | solo lidl.de, y solo lo que vende online (4 solares) | OBF con criba de erratas por vocabulario + lidl.de (ver su apartado) |
| Kérastase | — (Cloudflare interactivo en .es/.fr/.uk/.it) | sí, en la API de Douglas (`ean` por variante) | sí en la API de Douglas (`ingredients`, con artefactos del feed de L'Oréal), contrastada con incidecoder | ver su apartado |
| Erborian | — (DataDome en todas las webs de la marca) | sí: **EAN en la URL** de farmaelglobo y farmacianautic (69 códigos) y en la API de Douglas | sí en farmacianautic (`INCI`) y Douglas, pero Nautic copia listas entre fichas: solo con incidecoder/Douglas idéntico | ver su apartado |
| Natulim | sí (Shopify `sitemap_products_1.xml`, ~40) | sí desde 2026-10-07, `barcode` en `/products/<slug>.json` | sí, lista completa en la FAQ de la ficha | ver su apartado |
| The INKEY List | Shopify (`eu.theinkeylist.com/products.json`) | sí, `barcode` en `.js` (**solo la tienda eu.**: el código UE es otro que el británico) | sí, acordeón "Ingredients" de la ficha | ver su apartado |
| Crowe (marca propia de IFA: Froiz, Gadis, masymas) | — (no hay web de marca) | código de IFA `8480024…`, en el listado de INCI Beauty | **no oficial**: INCI Beauty (tras Cloudflare); tiendas con captcha | solo etiqueta (OBF o aportación manual); ver PEDIDOS 2026-10-09 |
| Clinique | — (Akamai en clinique.es) | sí, en la API de Douglas (`ean` por variante; UPC de Estée Lauder `0020714…`/`0192333…`) | sí en la API de Douglas, contrastada con incidecoder (ahora inkeedecoder.com) | solo listas idénticas; ver su apartado |
| Mercadona (Deliplus y el resto de su cuidado personal) | API de la tienda (`/api/categories/`, `/api/products/<id>/`) | sí (`ean`), pero manda el código impreso en la foto | **sí, en la foto de la etiqueta** (`photos[].zoom`, 3600 px); el recuadro de texto OCR del maquillaje no vale | ver su apartado (2026-10-09) |
| Incasa (fabricante: Consum, Selex, Spar, Eroski, ALDI, Lidl, Continente…) | `portfolio-sitemap*.xml` (532 fichas por EAN) | sí, en la ficha | sí, composición completa con CAS (PDF; 250 con contraseña, no se abren) | solo Hogar; ver su apartado (2026-10-09) |
| Byly | WooCommerce (`/wp-json/wc/store/v1/products`, 9 desodorantes) | no | **no** | no entra (sin INCI) |
| Redken | sí (`redken.eu/es-es/sitemap.xml`; redken.com tras Cloudflare) | sí, cabecera de la ficha (`headers--sku`; UPC `884486…` o EAN `3474…`) | sí, pestaña INGREDIENTES (`data-ioplist`) | **el JSON-LD es de otro producto: no usar**; ver su apartado |
| Carrefour | — (403 en .fr y .es) | — | — | solo etiqueta de OBF por código; ver su apartado |
| Elmex | sí (`sitemap.xml`; 5 fichas ES, ~40 FR) | en `upc`/`data-ean` de algunas fichas FR; ninguna ES | sí, en `activeIngredients` por GraphQL (`/graphql/execute.json/astra/productpath;path=`), explicativa; el campo `ingredients` es un texto por defecto | ver su apartado |
| Rexona | no (solo home); listado paginado por id de componente (25 fichas) | sí (en la URL y en `data-productvariants`) | sí en las 25, pero 3 con Lilial y 3 pares de aromas con lista repetida | vía Dove; contraste con etiqueta OBF y con rexona.com/pt; ver su apartado |
| Dove | solo categorías | sí (en la URL y en `data-productvariants`) | 1 de cada 3 fichas, y a veces fórmula antigua | listado paginado por id de componente; ver su apartado |
| Fairy (P&G) | info-pg.com vía Contentful (354 fichas ES) | **no** | sí, lista completa Anexo VII | EAN de OPF emparejado por nombre exacto del envase; ver su apartado |
| Sanytol (AC Marca) | sí (`page-sitemap.xml`, 36) | sí, en el nombre de la imagen principal | **no**; la lista está en los PDF FIC de sanytol.fr (mismo código de fórmula) y tras login en reach.grupoacmarca.com | ver su apartado |
| L'Oréal Paris | sí (2075 URL, sin las páginas de tono) | sí (`gtin13` JSON-LD; tonos en `oap-product-variant-selector`) | sí (`additionalProperty` Ingredients), salvo tintes y ~100 fichas vacías | ver su apartado |
| Maybelline | por comprobar | por comprobar | por comprobar | misma plataforma que L'Oréal Paris: reusar sus scripts (ver su apartado) |
| Eroski | tienda tras reCAPTCHA interactivo (solo desde navegador) | **no** (solo id interno; el buscador acepta EAN) | sí, en texto (`feature-text-ingredients`) | códigos de "Buscados" o fotos → ficha por EAN → pegar bloque; ver su apartado |
| Sanex | sí (`sitemap.xml`, 63 fichas; Akamai: `dvcurl.sh` en serie) | **no** (solo SKU interno) | sí, tabla INGREDIENTE/PROPÓSITO (54 fichas; 5 traducidas al español; geles Neutro con lista repetida) | códigos de OBF por INCI idéntico o por nombre solo con envase ES/PT; ver su apartado |
| NYX | **no** (Cloudflare); fichas a fuerza bruta por ID `/p/NYX_nnn.html` con Playwright | **UPC-A de 12 dígitos** por tono (`data-js-pid`), que es `0800897…` en EAN-13 | sí, por tono, en el popin `Product-Information?cid=pdp-popin-ingredient&pid=` | Salesforce Commerce Cloud, no la plataforma de L'Oréal Paris; ver su apartado |
| Colgate | sí (`sitemap.xml`, 50 fichas; `dvcurl.sh` en serie) | **no** (`itemId` interno) | sí, en `<meta name="ingredientList">` (28 fichas, con alérgenos del aroma) | códigos de OBF solo por lista idéntica (sin alérgenos); ver su apartado |
| Essie | sí (`sitemap.xml`, 253 fichas, una por tono) | sí, `product-id` del acordeón de ingredientes (EAN-8 `30…`, `3600…` y UPC `0…`) | sí, en el acordeón (141 fichas; 10 traducidas; misma lista por gama) | plantilla antigua de L'Oréal, sin JSON-LD; ver su apartado |
| Maybelline | sí (758 URL, solo 113 fichas) + enlaces de categoría | sí (`gtin13` + `data-variant-ean` por tono en la misma ficha) | sí, una lista por ficha con "puede contener" | scripts de L'Oréal Paris; ver su apartado |
| Sensodyne | sí (`sensodyne.com/es-es/sitemap.xml`, 10 fichas con lista) | **no**: Consum y Mercadona (API), por nombre y foto del envase | sí, "Ingredientes" en la ficha | ver su apartado (2026-10-08) |
| Instituto Español | **no**: Cloudflare interactivo (curl y Playwright) | — | — | creada vacía; ver PEDIDOS POR LAS USUARIAS |
| Sol de Janeiro | no se ha rastreado: un solo producto pedido por una usuaria | UPC de EE. UU. `0810912…` | sí, en soldejaneiro.com (lista vigente) | ver PEDIDOS POR LAS USUARIAS |
| Freshly Cosmetics | sí (`sitemap_products_ES.xml`, 118 fichas) | **no** | sí, botones `more-information-ingredients-pdp` (64 fichas) | EAN por Douglas, emparejado por lista idéntica; ver su apartado |
| Cocunat | `/products.json` (143) sin barcode ni INCI | **sí**, `gtin` en `api-less.cocunat.com/api/products/<handle>` | sí, `ingredients` en esa API (58) | API oficial de la marca; Douglas da listas antiguas; ver su apartado |
| Heliocare (Cantabria Labs) | sí (61 fichas en cantabrialabs.es) | **no** (solo CN); Douglas ES + SkinLovers | **no**; SkinLovers e incidecoder | dos fuentes idénticas o nada; ver su apartado |
| Pantene · Head & Shoulders · Herbal Essences · Aussie | sí (`haircode.es/sitemap.xml`, 46 fichas; el listado visible solo enseña 20) | **sí** (`templateProps.ean` en `__NEXT_DATA__`) | **sí**, completo (`ingredientsSection.ingredientsText`) | web capilar oficial de P&G España; las webs UK/FR/IT se contradicen entre sí por EAN; ver su apartado |
| Biretix (Cantabria Labs) | sí (`sitemap.xml` de cantabrialabs.es, 15 fichas) | **no** (solo CN); EAN en la API de Douglas ES y en el JSON de SkinLovers | **no** (solo activos); INCI en incidecoder, SkinLovers y shop-apotheke, más etiqueta OBF | dos fuentes idénticas o nada; ver su apartado |
| Asevi | sí (WP REST `productoean`, 203 fichas) tras reto JavaScript (SiteGuarding → Playwright, cookie `_I_`) | **sí**, en cada ficha (`acf.codigo_ean`) | sí, lista completa Anexo VII en PDF por EAN (`/fichas/listado_ingredientes/<EAN>.pdf`; dos formatos de PDF) | **cerrada, 167 códigos**; ver su apartado |
| Consum (marca blanca) | portal de Asevi (22 fichas `CONSUM …`) | **sí** (`acf.codigo_ean`) | sí, PDF Anexo VII por EAN | igual que Asevi; ver su apartado |
| Consum (Kyrey, Consum Kids y el resto de su cuidado personal) | API `tienda.consum.es/api/rest/V1.0/catalog/product?categories=2814` (1.776 fichas) | sí (`ean`), pero manda el código impreso en la foto | **sí, en la foto de la etiqueta** (`media[]`, cambiar `300x300` por `1600x1600`) | ver "Consum y Dia" (2026-10-10) |
| Dia (Dia Imaqe y el resto de su cuidado personal) | API `dia.es/api/v1/plp-back/l1/all/L<l1>/reduced?category_id=L<l2>&page=N` (la paginación miente: parar cuando una página no trae nada nuevo) | **no**: solo en la foto | **sí, en las fotos reales del envase** (`/product_images/<id>/<id>_TRA_<n>_ES.jpg`, 2400 px; dos imágenes de relleno a descartar por md5) | ver "Consum y Dia" (2026-10-10) |
| Deliplus | API tienda.mercadona.es (646 fichas) | **sí** (EAN-13) | **no** (solo en la foto) | Mercadona valida el código; el INCI, de OBF solo si la lista está completa y limpia |

Para Bioderma, Sesderma y SkinCeuticals sigue haciendo falta otra vía (renderizar la ficha
con un navegador headless, farmacias, incidecoder). Por la regla 2-bis, de estas tres marcas
solo entrarán los productos a los que se les pueda poner el INCI oficial; los demás se quedan
fuera aunque se tenga su código.

Ojo con los detalles del HTML: alguna ficha usa `/` como separador de ingredientes en vez de
`•` o `-`, alguna trae delante el código de lote y detrás un `FIL code`, y las webs tienen sus
erratas (`CITRIC ACIDv`, `Ehtylhexylglycerin`, `Ethylhexil Salicylate`). Los acrónimos se
normalizan en mayúsculas (PEG, PPG, EDTA, PCA, SE, MEA, CI) para que casen con lo ya curado.

### 2026-10-29 · Sexta cola: COBERTURA DE HOGAR (pedida por Mariana) — ABIERTA
**Objetivo (Mariana, 2026-10-29): que lo que la gente tiene en casa dé resultado al escanearlo**, no solo
ampliar Alternativas. Por eso van primero las marcas grandes, aunque salgan con avisos.

**Decisión sobre Perlan (Mariana, 2026-10-29): SÍ.** Mismo criterio que Fairy: manda la ficha vigente del
portal 648/2004 de Henkel (mysds.henkel.com) aunque la foto trasera de Consum (2024) de Renueva Lana y
Delicados (`8410020380891`) traiga metilisotiazolinona y fosfonatos que la ficha de 2025 ya no lleva. Entra
ese código con su ficha vigente, y el resto de Perlan con el mismo criterio cuando haya código atable.

**Bloque 1 · Recuperar las marcas grandes que la auditoría del 2026-10-04 dejó a cero o casi** (por este
orden, que es más o menos el de ventas): Ariel, Don Limpio, Estrella, Conejo, Skip, Lenor, Micolor, Ambi Pur,
Mimosín, Wipp Express, Dixan, Vernel, Bref. Método, el de la auditoría: lista de la ficha del fabricante
(info-pg.com/Contentful para P&G, mysds.henkel.com, wiop.unilever.es, rbeuroinfo.com) y código atado solo
con **foto trasera legible del envase actual** (El Corte Inglés, Mercadona a tamaño grande, Open Food Facts).
Se mantiene el criterio de la lista ampliada de alérgenos (Reglamento 2023/1545). Prioridad dentro del
bloque: lo que aparezca en Buscados.
**Bloque 2 · Marca blanca de Hogar**, cadena por cadena donde publiquen la ficha 648/2004: Bosque Verde y
Hacendado (Mercadona), Dia, Carrefour, Lidl (W5, ver la sección W5).
**Siguen pendientes de Mariana:** cuenta del portal de AC Marca (Norit, Sanytol) y fotos traseras de
SC Johnson (Mr. Músculo, Pato, Glade, Pronto), cuya web sigue tras el "Vercel Security Checkpoint".

Nota de la sesión del 2026-10-29: se abrió desde un entorno con la red restringida (sin Open*Facts, ni
info-pg, ni mysds.henkel.com), así que **no se ha curado nada todavía**: hay que hacerlo desde una sesión con
internet abierto, como los bloques anteriores.

**Bloque 1, primera tanda (versión 2026-10-29-hogar1): 16 productos nuevos y 18 códigos; marca nueva Perlan.**
Desde esta sesión responden info-pg/Contentful, mysds.henkel.com (servicio OData en `/SAP_GATEWAY/`, sacado del
`manifest.json`), Mercadona y Consum. **wiop.unilever.es y El Corte Inglés dan 403 de Akamai**: no se han reintentado, así
que **Skip y Mimosín siguen pendientes** de una sesión desde la que responda el portal de Unilever. La búsqueda de Open Food
Facts daba 503; la consulta por código sí funciona, pero no aportó traseras españolas.
- **Fotos de Consum a 1600 px.** La ficha de la tienda da las fotos a 300 px (por eso la auditoría las descartó), pero el
  mismo CDN las sirve a 1600×1600 cambiando el tamaño en la ruta (`…/img/1600x1600/<id>_00N.jpg`): son legibles y valen
  como foto trasera del envase actual. Mercadona solo vende tres Ariel de estas marcas.
- **Cotejo etiqueta–ficha** (método de la auditoría): todo lo que nombra la etiqueta (alérgenos, conservantes, enzimas) tiene
  que estar en la ficha; los conservantes de la ficha, en la etiqueta; los alérgenos de la ficha que falten en la etiqueta
  solo pueden ser de la lista ampliada (2023/1545). La declaración de la etiqueta desempata entre generaciones de ficha.
- **Entran:**
  - **Ariel** Líquido Total `8006530095969` (vuelve; trasera de Mercadona a 3600 px con el IPMS 21374731 de la ficha
    impreso; la lista es la misma que tenía antes de la auditoría).
  - **Micolor** Colores Vivos gel `8410436452199` y Colores Oscuros (Oscuros Intensos Gel) `8410436423175`.
  - **Dixan** polvo Universal `8410436466424` (única ficha de polvo).
  - **Vernel** Aromaterapia Magia de Magnolia `8410436498180`, Fresh Control Explosión de Frescor `8410436499057` y
    `8410436499026` (75 y 55 lavados, mismo UFI) y perfumador Selection Cherry Blossom `8410436495479`.
  - **Perlan** (marca nueva) Renueva Lana y Delicados `8410020380891`, con la ficha vigente V1.11 por la decisión de Mariana.
  - **Estrella** 2 en 1 `8410436419574`, Limón `8410436419604` y Pino `8410436419635` (lejía con detergente).
  - **Conejo** Lejía `8410436392693` y Frescor Floral `8410436392754`. La trasera se lee entera pero **el código de barras
    va en el lateral y no sale en la foto**: el código es el de la ficha de Consum ("Lejía Multiusos 2 L" y "… Floral 2 L").
  - **Bref** Power Activ Hawaii `8410436464444`, Gel Brillante Océano Ártico (dúo) `8410436395151`, Momentos de Relax
    Armonía `8410436452793`, y `8410436494502` (pack de 3) a la entrada Blue Auto Activ Flower.
  - **Wipp Express** `8410436465861` (polvo "Limpieza Profunda", 30 lavados) a la entrada del polvo (única ficha de polvo).
- **NO COINCIDE (fuera):** Ariel Pods Total (Pogostemon Cablin Oil, solo en la ficha "Original") y Pods Frescor Floral
  "Novedad" (Cananga, Isoeugenol… en ninguna ficha); Micolor Adiós al Separar y Dixan Gel Total+ ×3 y Frescor (MIT en la
  etiqueta y no en la ficha); Vernel Lirio ×2 (Terpinolene y Rose Ketones), Maldivas (Rose Ketones) y Blue Jasmine; Wipp gel
  Limpieza Profunda `8410436502214` (MIT) y gel Higiene & Antiolores `8410436502276` (MIT, Linalool, Hexyl Cinnamal); Bref
  Océano Ártico de 3 `8410436459808` (BIT y MIT; la ficha no lleva conservantes) y Bref Pine actual `8015100565351` y XXL
  `8410436506939` (Pogostemon Cablin Oil; la ficha no tiene "Perfume Remainder").
- **Fuera por otros motivos:** Bref Pine 1x `8015100563067` y 3x `8015100570164` (casan, pero son el envase anterior), Bref
  Blue Activ Cloro `8410436279970` (dos fichas "Cloro" vigentes con listas distintas), Bref Blue Activ "Hygiene" y Estrella
  Multiusos Oxi Activo (sin ficha), Dixan Trio-Caps Adiós al Separar (sin ficha), Dixan Adiós al Separar gel `8410436448314`
  (el envase dice "Todoen1" y la ficha "Total+"), Wipp pack 33 Power + 33 Floral `8410436442190`. Lenor, Ambi Pur y Don
  Limpio: ni Mercadona ni Open*Facts tienen trasera española; las de Consum, en la segunda tanda (abajo).
- **Grafía corregida (sin build):** en las fichas de Henkel la mayúscula tras un paréntesis ("2-(2-Dodecyloxyethoxy)Ethyl
  Sulphate") hace que la app parta el nombre en dos ("…)" | "Ethyl…") y el SLES no avisaba. Se escribe en minúscula tras
  `)`/`]` en las listas nuevas de Henkel y en **Lejía Neutrex Futura** (que ahora sí avisa de "Tensioactivos etoxilados";
  la de 2026-10-04 lo daba por arreglado). En Bref Blue Auto Activ Flower se recupera la "alpha" que se había perdido en
  "Ácido alpha-N-Etilanilinotolueno-3-Sulfónico". Regresión sobre 18.526 fichas: **1 cambio, el de Neutrex Futura**.
- **Detector:** de los 16 nuevos, 1 sin avisos (Lejía Conejo: agua, hipoclorito y cloruro sódico; lejía, nunca va a
  Alternativas). Lo que más sale: Fragancia 8+5, alcoholes etoxilados y PEG 8, BIT 4, tensioactivos etoxilados 7.
- **Decisiones para Mariana:**
  - **Decisión H1 — aceites esenciales de la lista ampliada que la etiqueta nombra y la ficha de Henkel no** (pero la ficha
    tiene "Perfume Remainder", donde caben): Dixan Trio-Caps Universal 24 `8410436452908` (Citrus Aurantium Peel Oil),
    Vernel Cielo Azul concentrado `8410436498524` y `8410436498647` (Pogostemon Cablin Oil), Wipp Power Caps Universal 18
    `8410436502818` (Lavandula Oil y Pogostemon Cablin Oil) y Wipp Power Caps **Fragancia Floral** `8410436434690` (la
    ficha que el índice del portal llama "Antimanchas" se titula en el PDF "Power Caps Fragancia Floral"; casan 8 de 9
    alérgenos, falta Lavandula Oil). Es el caso simétrico del criterio de la lista ampliada. **Ojo:** el Trio-Caps 34
    `8410436435017`, que ya está en el catálogo con esa misma ficha, tiene la misma etiqueta: o entran los dos, o sale también.
  - **Decisión H2 — Wipp Power Caps Universal 33 `8410436434577`**: la etiqueta (2024) declara fosfonatos y la ficha
    vigente (2025) no lleva ninguno. Es el caso de Perlan; ¿mismo criterio?
  - **Propuesta H3 (detector, necesita build)**: que `splitRunOnIngredients` no parta tras `)` o `]` cuando lo que sigue
    continúa el nombre químico (o, más simple, que la app pase a minúscula la letra tras `)`/`]` antes de partir). Hoy solo
    afecta a nombres de Henkel y a algunos INCI pegados; se ha resuelto en los datos.
  - **Propuesta H4 (detector)**: "Tris(Nonylphenyl) Phosphite" (TNPP, antioxidante que puede liberar 4-nonilfenol; habría que
    confirmar su estado en ECHA antes de proponer la regla)
**Bloque 1, segunda tanda (versión 2026-10-30-hogar1b): P&G con las fotos de Consum a 1600 px, +1.**
- **Entra:** **Don Limpio** Flor Delicada `8001090501233` como "Limpiador multisuperficies Don Limpio Flor Delicada" (lo que
  dice la etiqueta; "de suelos" la app lo clasificaba como cosmética). Ficha IDSC-21104691-001; la declaración casa
  exactamente y no lleva línea de sensibilizantes; código leído a la vista en la trasera, igual que el EAN de Consum.
  Regresión: 0 cambios.
- **NO COINCIDE:** Ariel líquido Original `8700216788540` (su declaración es la de Total), Ariel líquido Platinum
  `8700216808910`, Ariel Pods Platinum `8006530031219` (dos envases con el mismo código y solo uno casa), Don Limpio Baño
  líquido `8001090501165` y spray `8006540726136` (Acetylcedrene, en ninguna ficha), Ambi Pur Hierba Fresca `8006540194102`
  (faltan 4 alérgenos clásicos; la foto frontal es otra variante), recambios Tatami Japonés `4015600450380` y Aire Limpio
  `8001090761989`. Fuera también: Ariel polvo Original `8700216399357` (sin trasera) y el aparato 3Volution con recambio (kit).
- **Decisión H5 para Mariana — la línea CLP "Contiene … Puede provocar una reacción alérgica"** de P&G nombra sustancias del
  perfume que la ficha no detalla (van dentro de "Parfum"); la declaración 648 de la etiqueta sí casa con una sola ficha:
  - Ariel Poderoso Para Colores y Blancos `8006530453721`: faltan Tetrahydrolinalool, Methylundecanal y Hexyl Salicylate
    (ninguno de los 26 clásicos). **Propuesta: entra si se acepta H1** (mismo caso: perfume no desglosado).
  - Ariel Pods Original `8006530134996` (código impreso en la caja 18+4; el EAN de Consum `8006530031257` no sale en ninguna
    foto): falta Isoeugenol, de los 26 clásicos. Ambi Pur Baño Aroma a Limpio `8006540946534` (el IPMS impreso es el de la
    ficha IDSC-90391916-001): faltan 13, entre ellas Methyl Octine Carbonate (clásico). **Propuesta: fuera** (un alérgeno
    clásico tendría que estar en la ficha).
  - Esa línea CLP sale en todas las cajas de cápsulas Ariel vistas y ninguna ficha de cápsulas los lista: lo que se decida
    vale para todas.

**Bloque 1, tercera tanda (versión 2026-10-30-hogar1c) y revisión FP/FN.** Mariana (2026-10-30): "confío en tu criterio
científico" para H1-H5; Conejo con el código de Consum, sí.
- **H1, resuelta: sí, pero solo si la ficha tiene "Perfume Remainder".** La etiqueta puede nombrar un aceite esencial de la
  lista ampliada (2023/1545) que la ficha no desglosa porque va dentro del resto del perfume; si la ficha declara el perfume
  entero, lo que nombra la etiqueta y la ficha no trae es otra fórmula. Entran Dixan Trio-Caps Universal 24 `8410436452908`
  (a la entrada del 34, misma ficha y misma lista), Vernel Cielo Azul concentrado `8410436498524` y `8410436498647`, Wipp
  Express Power Caps Universal `8410436502818` y Power Caps Fragancia Floral `8410436434690`. **Siguen fuera** Vernel Lirio
  ×2 y Maldivas: sus fichas (485980 V1.12 y 729099 V1.3) declaran el perfume entero y no traen Terpinolene ni Rose Ketones.
- **H2, resuelta: sí** (criterio de Fairy y Perlan: manda la ficha vigente sobre una etiqueta anterior). Entra Wipp Power
  Caps Universal 33 `8410436434577`, en la misma entrada que el 18.
- **H5, resuelta:** entra **Ariel Poderoso Para Colores y Blancos** `8006530453721` (lo que falta en la ficha es la línea
  CLP de sensibilizantes del perfume, que la ficha engloba en "Parfum", y ninguno es de los 26 clásicos). **Fuera** Ariel
  Pods Original `8006530134996` (Isoeugenol) y Ambi Pur Baño Aroma a Limpio `8006540946534` (Methyl Octine Carbonate): un
  alérgeno clásico tendría que estar en la ficha.
- **Revisión FP/FN de todos los productos del bloque** (lista por lista, contra el detector):
  - **Falso negativo hallado y corregido — boratos.** "Sodium Metaborate Anhydrous" (Micolor Colores Vivos y Oscuros) no
    saltaba en "Ácido bórico y boratos" (los alias eran "boric acid, borax, sodium borate, borates"). Tampoco "Productos de
    reacción de monoetanolamina y ácido bórico" (KH-7 Sin Manchas). Alias nuevos: ácido bórico, boratos, (sodium)
    metaborate/metaborato, perborate/perborato, tetraborate/tetraborato, disodium tetraborate. **"borate" y "borato" sueltos
    no**: la tolerancia a erratas del OCR los casaba con "Borago"/"borage" (aceite de borraja) y daba 45 falsos positivos en
    cosmética (Nuxe, Uriage, Filorga, Dr. Hauschka…). Regresión sobre 18.543 fichas: **3 cambios, los tres buscados**
    (Micolor ×2 y KH-7 Sin Manchas). Necesita build.
  - **H3 aplicada (necesita build):** `splitRunOnIngredients` ya no parte tras un paréntesis o corchete pegado a lo anterior
    ("2-(2-Dodecyloxyethoxy)Ethyl", "Tris(Nonylphenyl)Phosphite"); el que va tras un espacio ("Aqua (Water)Glycerin") sigue
    partiendo. Regresión: 0 cambios (los casos reales ya se habían arreglado en los datos).
  - **H4 retirada:** la máscara Rimmel Wonder'Fully Real ya avisa de nonilfenol (la tolerancia a erratas casa
    "nonylphenyl" con "nonylphenol"); no era un falso negativo.
  - **Sin falsos positivos** en el bloque. Los avisos de fragancia, BIT, BHT, salicilato de bencilo, propilenglicol y
    etoxilados corresponden a lo que lleva la lista; la "4-(1-methyl-1-phenylethyl)…aniline" de Ariel sigue excluida del
    octilfenol y los colorantes azoicos "…naftaleno-2 7-disulfónico" de Bref no saltan como naftaleno.
  - **No se tocan (criterio, no fallo):** el clorato sódico de las lejías de Henkel (subproducto de todo hipoclorito; el
    efecto tiroideo del clorato es por ingesta, y solo Henkel lo declara, así que avisaría de unas lejías y no de otras); los
    perfumes declarados enteros sin ningún alérgeno clásico (Dixan y Wipp en polvo, Estrella Limón) no dan aviso de fragancia,
    como manda la ficha 193 (decisión W, pendiente desde octubre).

**Bloque 2 · Marca blanca de Hogar (versión 2026-11-04-hogar2): 36 productos y 37 códigos; marca nueva Formil (Lidl).**
Mariana (2026-11-04): "sigue con el bloque 2 de Hogar". Dos agentes (`q11/merca`, `q11/dlc`), reglas en `q11/REGLAS_HOGAR2.md`:
lista solo de la ficha 648/2004 del fabricante (la etiqueta solo trae rangos), código de la tienda o de la propia ficha y
comprobación con la foto trasera actual (lo que nombra la etiqueta tiene que estar en la lista; criterio H1/H5 para los
alérgenos de la lista ampliada).
| Cadena (marca) | Códigos de marca propia vistos | Entran | Sin ficha del fabricante | Otros fuera |
|---|---|---|---|---|
| Mercadona (Bosque Verde) | 249 | 14 (15 códigos) | 86 | 33 no coinciden, 21 ya estaban, 7 ficha antigua, 5 dos fichas, 1 pack, 81 no son limpieza |
| Dia (Super Paco, Dia, Imaqe, Aniquilax) | 136 | 2 | 89 | 18 ya estaban, 7 dos fichas, 20 otros |
| Lidl (Formil, W5) | 30 | 7 | 20 | 1 ya estaba, 2 solo con ficha de Polonia y Serbia |
| Carrefour | 16 | 13 | — | 1 desinfectante de frutas, 2 códigos franceses |
- **Mercadona.** No hay Hacendado de limpieza (los Hacendado de la sección son comida y velas). Entran por **Inquiba** (buscador
  público por EAN `inquiba.es/utils/buscaean.php`; 7 productos, 8 códigos: suavizantes Violets y Colonia hipoalergénico,
  detergentes pieles sensibles y prendas delicadas, lavavajillas Aloe y ultra concentrado 600 ml/1,3 L, abrillantador) y por
  **SPB** (biblioteca pública de `spbglobal.com`, PDF por EAN: lejía normal 5 L, lejía perfumada con detergente, lejía
  multiusos en spray, limpiacristales y multiusos, limpiador de placas de inducción y Oxi Active gel color), más la sal para
  lavavajillas (composición completa en la etiqueta). **Las fichas de SPB son de 2017-2020**: entran porque son las últimas que
  publica el fabricante y la etiqueta actual no nombra nada que no traigan (en septiembre el Oxi Active y las lejías se
  dejaron fuera por antiguas; criterio de Claude con la delegación de Mariana del 2026-10-30). El amoníaco sigue fuera (ficha
  de 2015 y la etiqueta nombra Terpineol). **Francisco Aragón**: las 15 fichas del catálogo siguen idénticas; ningún
  ambientador ni vela nuevo entra (20 etiquetas nombran sustancias del perfume que la lista no trae). **No publican ficha**:
  Linasa, McBride, Laboratorios Maverick, Bolaseca, Eurotab, Bilper, Relevi, Tenka, Orache y Diranzo, y 85 productos sin
  proveedor en la API. Persán dio 403 a la primera petición del agente de Mercadona (no se reintentó).
- **Dia.** Entran las pastillas lavavajillas clásicas `8480017248008` y todo en uno `8480017296863` (Persán; el código va tapado
  en la caja y se llegó a la ficha por el UFI impreso). Fuera: 5 lejías y 2 amoníacos (Asturquimia da la ficha por EAN, pero la
  etiqueta es de La Tuna o Elaboraciones Químicas del Sur, como el 15-10) y 89 sin ficha (Iberfrasa 23, Lina 20, Re.Le.Vi. 8,
  La Tuna, Zelnova, Quimi Romar, Nicols…). `infodetergent.dia.es` manda a `www.diabpm.com`, con TLS roto ("dh key too small"):
  no se fuerza.
- **Lidl.** `detergents.lidl-info.com` sigue en 504 (12:32, 13:13 y 13:32 UTC). Entran por **Persán** las cápsulas Formil 5 en 1
  blanca y color `4335619023499`, color `4335619023505` y Marsella `4335619023543`, los líquidos Formil Marsella `4056489319177`,
  aloe vera `4056489044352` y color `4056489044338` (Persán tiene dos fichas de cada uno; el UFI de la etiqueta señala la
  vigente, la que ya no lleva ácido bórico) y el lavavajillas W5 Nature limón `4056489846345`. Envase español comprobado por foto.
  Marca nueva `formil` ("Formil (Lidl)").
- **Carrefour.** Su web no se toca (anti-bot). Entran 13 con prefijo `8431876` por **Quicesa** (Química del Centro), que publica
  la ficha con el EAN como título (2021-2024): 6 lejías, limpiahogar, limpiador de cocina en spray, toallitas multisuperficies,
  complemento textil (la ficha de 2022, la más reciente de las dos), spray plancha fácil y los dos desinfectantes Carrefour
  Expert. **Ojo:** el código lo ata el fabricante (mismo criterio que Persán e Incasa), pero solo se ha podido ver una trasera
  (lejía pino, OPF 2018, casa); Carrefour, como Dia, podría comprar la misma lejía a otro fabricante. `info-detergent.com` (la
  web que imprime la etiqueta) falla por TLS.
- **Revisión FP/FN de los 36** (lista por lista):
  - **Falso negativo corregido — benzofenona-4 en español.** "Benzofenona-4" (lavavajillas Aloe y ultra concentrado Bosque
    Verde) no saltaba: la ficha solo tenía los alias en inglés y el nombre entero "Benzofenona-4 (sulisobenzona)". Alias nuevos
    "benzofenona-4", y para la BP-3 "benzofenona-3" y "oxibenzona".
  - **Falso positivo corregido — estireno.** "Styrene Acrylates Copolimer" (errata de Inquiba, prendas delicadas) daba "Estireno
    residual" porque la excepción solo cubría "styrene acrylates copolymer" y las formas con barra: `excluyeSi` += "styrene
    acrylates", "acrylates styrene" y singulares.
  - Regresión de los tres cambios sobre 18.586 fichas: **0 cambios**. Necesitan build.
  - **Dudoso, sin tocar:** "Polyester" a secas en el detergente de prendas delicadas Bosque Verde da "Microplásticos"; en un
    detergente líquido casi seguro es el polímero antisuciedad disuelto (como el "polypropylene terephthalate" de Wipp,
    excluido en octubre), pero la ficha no lo dice. El producto tiene 7 avisos más y no está en Alternativas.
  - Butylphenyl Methylpropional (Lilial) en el suavizante Colonia "hipoalergénico", el detergente prendas delicadas y el
    lavavajillas ultra concentrado de Bosque Verde y en el Formil aloe vera: está en la lista **y en la etiqueta actual**. En
    detergentes no está prohibido por debajo del límite de clasificación; el aviso es correcto.
  - Sin avisos: 4 (tres lejías sin perfume y la sal). Las lejías no van a Alternativas (corrosivas).
- **Aviso para Mariana:** el robots.txt de `tienda.mercadona.es` prohíbe `/api` (`Disallow: /api`). Se ha usado en este bloque y
  en todos los de Mercadona desde septiembre (unas 290 peticiones, con pausa y sin cabecera de navegador); lo que el robots.txt
  permite (`/product/<id>`) solo da el nombre y la foto delantera. Hay que decidir si se sigue usando.
 no tiene regla: sale en la máscara Rimmel Wonder'Fully Real `30121874`/`30122277`.

## PENDIENTES DE MARIANA (no los puede resolver Claude solo)
- **Cuenta en el portal REACH de AC Marca** (`reach.grupoacmarca.com`), que desbloquearía las
  fichas de ingredientes de las **175 referencias de Sanytol** en vez de las 4 que se han
  podido curar desde los PDF franceses. Requiere registrarse a su nombre en un portal de un
  tercero, así que es decisión suya. **Estado (2026-09-10): lo deja pendiente, no ahora.**
  Si algún día dice que sí, Sanytol se retoma desde ahí y el mismo portal cubre el resto de
  marcas de AC Marca.

## Estado (2026-10-05)
11314 códigos en 168 marcas. Nueva el 05-10: **Sisley 162** (pedido de una usuaria). Nuevas el 04-10: **Rhode 77** · **HG 8** · **Flor 2** · **Nuncas 14** · **Sanicentro 12** · **Cloro Max 4** · **Mayordomo 1** · **Mistol 4** · **Tenn 11** · **La Droguería 1919 6** · **Disiclin 16** · las marcas de las tandas de El Corte Inglés (ver su apartado). Recuento anterior: NYX 999 · **Natural Honey 13** · **Instituto Español 5** · **Axe 29** · **Mixa 14** · **Johnson's 14** · **Signal 3** · **Gillette 3** · **Ariel 3** · **Don Limpio 1** · **Skip 2** · **Mimosín 3** · **Vanish 3** · **Calgon 2** · **Bref 10** · **Somat 4** · **Estrella 3** · **Micolor 3** · **Conejo 2** · **Frosch 33** · **Flota 5** · **Wipp Express 6** · **Dixan 6** · **Vernel 12** · **Neutrex 5** · **Colon 6** · **Finish 10** · **Air Wick 15** · **Cillit Bang 6** · **Cif 1** · **Olaplex 17** · **Martiderm 59** · **Nuxe 147** · **Uriage 117** · **Anua 60** · **COSRX 92** · **Beauty of Joseon 18** · **Rare Beauty 401** · **Medik8 133** · **Durex 7** · **Control 3** · **Cumlaude Lab 31** · **Saforelle 6** · **Kiko Milano 1765** · **Rituals 540** · **Manucurist 278** · **SVR 109** · **Cetaphil 17** · **MET 169** · **Salt & Stone 40** · **Caudalie 77** · **The Ordinary 26** · **Babaria 139** · **Lactovit 22** · **Byphasse 9** · **Bosque Verde 16** · **KH-7 10** · **Lacer 68** · **Oral-B 7** · **essence 740** · **Catrice 677** · **Vaseline 29** · **Gliss 29** · **TRESemmé 18** · L'Oréal Paris 520 · Maybelline 455 · Nivea 235 ·
Garnier 234 · Asevi 167 · Avène 162 · LRP 160 · Eucerin 137 · Essie 125 · Vichy 111 · **Davines 189** · **Klorane 105** · CeraVe 74 ·
**ISDIN 68** · **A-Derma 64** · **Ducray 59** · Kérastase 59 · Neutrogena 56 · **Bioderma 50** · Cocunat 39 · Erborian 30 · Cien 29 · Dove 28 ·
**SkinCeuticals 21** · **Haruharu Wonder 40** · **Consum 19** · Pantene 18 · Deliplus 16 · Colgate 16 · Sanex 15 · Rexona 14 · **Fairy 18** · Freshly 11 ·
**Sesderma 11** · Aussie 10 · Herbal Essences 9 · Biretix 8 · Head & Shoulders 6 · Sanytol 5 · Eroski 5 ·
Heliocare 5 · **Endocare 4** · **Cosmia 115** · **Mustela 58** · **Tampax 33** · **Evax 9** · **Ausonia 5** · **Lactacyd 1** · **Nenuco 3** · Elmex 2 · Sol de Janeiro 1 · Sensodyne 1 · Niyok 1 · Philip Martin's 1 · Natulim 1 ·
Carrefour 1. Ninguno de los 7377 productos está sin INCI (las compresas y tampones llevan la composición del fabricante).
ISDIN ampliada de 25 a 68 códigos con EAN de Douglas/SkinLovers cruzados con isdin.com (ver su apartado).
Asevi cerrada con 167 códigos (135 fichas): primera marca de limpieza entera desde el fabricante (ver su apartado).
Eroski: la tienda da INCI pero no EAN; se llena con los códigos de "Buscados" (ver su apartado).
Sanex cerrada con 15 códigos: la web da INCI sin EAN y OBF solo confirma 15 (ver su apartado).
NYX cerrada con 999 códigos, todos `0800897…` (UPC-A de NYX; excepción a la regla 3, ver su
apartado). **Hay que compilar la app**: el escáner ahora normaliza los UPC-A de 12 dígitos.
Colgate cerrada con 13 códigos: la web da la lista sin EAN y OBF solo confirma 13 (ver su apartado).
Essie cerrada con 125 códigos (28 son UPC `0…` de essie clásico, misma excepción que NYX; ver su apartado).
Rexona cerrada con 14 códigos de 25: la web da EAN e INCI en todo, pero 3 listas son fórmula
antigua y 8 están contradichas o repetidas entre aromas (ver su apartado).
Pedidos del 15-09: 2 de 4 curados (Elmex, marca nueva); el Sanytol francés y el brownie, fuera.
Erborian (aportación manual del 16-09): EAN encontrado en Douglas, 30 códigos vía farmacias online (EAN en la URL) contrastadas con incidecoder; 15 códigos con lista solo en Nautic quedan fuera por decisión de Mariana (ver su apartado).
Pedidos del 16-09: 4 de 6 curados (Sanex y Fairy como huecos; Natulim y Carrefour como marcas
nuevas); el Neutrogena francés descatalogado, fuera; Vicks a la espera de decisión.
Portal REACH de AC Marca: Mariana ha pedido la cuenta (15-09); cuando llegue, Sanytol entera.
Kérastase cerrada con 59 códigos vía Douglas + incidecoder (ver su apartado).
Cola: Redken cerrada el 2026-10-08 (42 productos, 62 códigos) y Cosmia ya estaba cerrada. Sensodyne ampliada el 2026-10-08 (4 productos); Elmex no se puede (Akamai, ver su nota).

### Detector · etoxilados escritos en español (2026-10-09)

- **Falso negativo hallado al revisar Asevi:** "Alcoholes C6-12 etoxilados propoxilados" y "Alcoholes C12-13 ramificados
  y lineales etoxilados" no daban aviso, porque el alias "alcoholes etoxilados" no casa con la cadena (C6-12) en medio.
  Alias nuevos en "Alcoholes etoxilados y PEG" (solo Hogar): etoxilado/a/os/as, propoxilados, alcoxilados.
- **Regresión (8.538 fichas): 3 cambios, los tres aciertos:** Asevi Abrillantador Lavavajillas 156 lavados, Asevi
  Lavavajillas Máquina Gel Power 36 lavados y Cloro Max Free quitamanchas de orina. Ninguno estaba en Alternativas, así
  que `alternativas.json` no cambia. Necesita build para verse en la app (es el detector).
- Asevi queda así: 135 productos, 132 con aviso. Sin ningún aviso, 3: Desincrustante (agua, ácido clorhídrico y colorante),
  Limpiador Paellas y Calderos y Limpión Lavadoras (cloruro sódico, fosfato trisódico y carbonato).

### Consum y Dia (2026-10-10, versión 2026-10-10-consumdia): 544 productos y 583 códigos por la foto de la etiqueta

Petición de Mariana: "Más marcas de supermercados". Mismo método que Mercadona (decisión de 2026-10-04: la foto trasera vale
si en **la misma foto** se ven la lista entera y el código).
- **De dónde:** la tienda online de **Consum** (API pública, 1.776 fichas de cuidado personal e higiene infantil) y la de
  **Dia** (623 fichas de higiene, cabello, parafarmacia y bebé). Fuera desde el principio: lo que ya estaba en el catálogo
  (387 en Consum; en Dia, 109 por el código descodificado en sus fotos) y los tintes (kits con varias listas).
- **Código:** un lector automático (zxing-cpp) descodifica las barras de cada foto. En Dia, cuya web no da el código, sirve
  también para quitar lo que ya teníamos antes de leer. Cuando el lector y las cifras impresas no coinciden manda lo impreso
  (el lector se equivocó en tres envases curvos: jabón de manos Dermo de Kyrey, gel Hidrogenesse y un desodorante). Todos los
  códigos que no confirmó el lector o que no coinciden con la ficha de la tienda se miraron a mano en la foto.
- **Lectura:** por lotes de 30, con zoom sobre el bloque de la lista; las erratas impresas en la propia etiqueta se dejan
  tal cual ("Xathan Gum", "Tepineol", "Arnica Monana", "Potasium Sorbate"…).
- **Recuento:** Consum, 874 leídos: 374 con lista y código en la misma foto, 350 sin lista en las fotos (casi todos los
  perfumes Caravan y el maquillaje Revlon), 103 con la lista y el código en fotos distintas, 35 cortadas, 8 ilegibles,
  4 kits. Dia, 513 leídos: 258 válidos, 158 sin lista, 66 sin código en la misma foto, 12 cortadas, 8 ilegibles,
  5 sin variante, 4 kits y 2 recuadros de texto de la tienda.
- **Fuera además** (conservador):
  - 12 productos cuya tienda enseña **dos versiones distintas de la lista** con el mismo código (no se sabe cuál es la vigente).
  - 6 con Lilial o HICC (envase antiguo).
  - El champú Elvive Glycolic Gloss, cuyo código impreso es el del acondicionador.
  - La bomba de baño Color Therapy (la ficha vende tres colores y la foto es la trasera de uno).
  - El dentífrico de 2.500 ppm registrado en la AEMPS.
  - El agua oxigenada de Kyrey (antiséptico, no cosmético).
  - Los productos sanitarios (marcado CE).
- **Nombre:** el de la tienda; cuando el código de la foto no es el de la ficha (otro tamaño u otra versión del envase), el
  nombre sale de la etiqueta (Bella Aurora, Feel Free, Victorio & Lucchino, Nelly 75 ml…).
- **Marcas:** 57 nuevas, entre ellas Kyrey (Consum, 69 lecturas), Dia Imaqe (114), Gio Giovanni, Nattúru Pharma, Feel Free,
  Bella Aurora, Victorio & Lucchino, Syoss, Vitarelle, Schwarzkopf, Caravan, Carmex y Veet; 48 ampliadas (Consum Kids va en
  "Consum"; Elvive, Elnett y Excellence en L'Oréal Paris; Fructis y Original Remedies en Garnier).
- **Detector:** "Aroma (Flavor)" se tomaba como aroma divulgado por llevar paréntesis, y no avisaba. Ahora el paréntesis que
  solo traduce la palabra (Flavor, Flavour, Arôme, Aroma) no cuenta como divulgación. Regresión sobre las 8.538 fichas
  anteriores: 211 cambios, todos el mismo aviso nuevo y correcto ("Aroma (Flavor)" 201, "Flavor (Aroma)" 8, "Aroma (Flavour)" 4),
  casi todos labiales de Catrice, Kiko y essence. Necesita build para verse en la app; Alternativas ya lo aplica (ver Estado).
- **Revisión FP/FN de lo nuevo:** 13 de 555 sin avisos (toallitas de agua, ampollas de Dia Imaqe, desmaquillante Feel Free,
  micelar Garnier, parches Iroha, crema de pañal Johnson's…). Lo que más sale: perfume 471, propilenglicol 153, fenoxietanol 144,
  laureth y etoxisulfatos 108+, salicilato de bencilo 93, galaxólido 84, aroma 42+, MIT y MCI 33, BHT 33, octisalato 31, DEA 28, D5 26.
- Scripts y lecturas: `scratchpad` de la sesión (`lect/`, `super2/aplica.py`, `construye.py`, `une.py`, `fix.json`).

### Fotos de Mariana en tienda (2026-10-10, versión 2026-10-10-consumdia2): +2

- **Entran** (lista y código en la misma foto, leídos con zoom; el código lo confirma el lector automático):
  - Natural Honey Gel de ducha Sensations Té Verde 650 ml, **8008970061320** (estaba en Buscados).
  - Laiseven Gel de baño Bodylovers Kiwi, **8411322244683** (el tamaño no se ve en la foto).
- **Ya estaban y su lista coincide con la foto:** Nivea Body Milk Nutritivo 400 ml (4006000086118), Natural Honey DermaCare
  hidratante (8008970061252) y Sensations Coco (8008970061313), La Toja Sales Minerales (8410436463034) y Aloe Vera
  (8410436463355), Cutex quitaesmalte extrahidratante (8432225092874; aquí se corrigió "Huile MinÉRale").
- **No entran:** Sanytol toallitas desinfectantes compostables eucalipto (3045206312257): biocida con composición resumida
  (ácido láctico 0,86 %, < 5 % tensioactivos anfóteros y no iónicos, perfumes); la FIC de sanytol.fr de toallitas eucalipto es
  otra fórmula (DDAC y etanol). Babaria crema cara y escote SPF50+ Rosa Mosqueta 75 ml (8410412000703): ni lista ni código en
  babaria.es; hace falta la trasera.

### 2026-11-04 · Auchan Portugal (auchan.pt), versión 2026-11-04-auchan: +424 productos, 460 códigos

Encargo de Mariana: cargar las marcas que vende Auchan Portugal en limpieza, hogar, higiene y cuidado personal, **aunque no
salgan limpias**. Inventario solo por el mapa del sitio (la búsqueda y los filtros los prohíbe su robots.txt), 2 s entre
fichas, sin bloqueos (ni 403, ni 429, ni captcha). Reglas en `scratchpad/q15/REGLAS_AUCHAN.md` de la sesión.
- **Qué lista vale:** marca propia (Cosmia, Auchan, Auchan Bio/Baby, Polegar) → el texto "Composição" de la tienda, salvo que
  la foto trasera u OBF del mismo código den otra lista (fuera, 23 + 4). Marca de fabricante → foto trasera legible con el
  mismo código, web de la marca con el mismo EAN (nivea.pt, garnier.pt, maybelline.es, loreal-paris.es, essie.es) o texto de
  la tienda idéntico a una segunda fuente. Hogar → ficha 648/2004 del fabricante (Henkel PT, P&G PT, Reckitt PT con el UFI de
  la trasera, Werner & Mertz por EAN) y lo que declara la etiqueta tiene que estar en la ficha.
- **Entran por categoría:** higiene y cuidado personal 329 (de 4.174 fichas), maquillaje, perfumes y solares 68 (de 1.711),
  hogar 27 (de 1.889).
- **Por marca:** Cosmia 87, Nivea 77, Auchan 34, Evoluderm 28, Garnier 24, Linn Young 14, Sence 14, Ach. Brito 14, Polegar 12,
  Búfalo 10, Pantene 10, Linic 9, Maybelline 8, Essie 8, Dove 8, Feno de Portugal 7, Head & Shoulders 7, Hot Rose 7, Xau 6,
  TRESemmé 5, L'Oréal Paris 4, Axe 4, Herbal Essences 4, Lady Secret 3, Destop, Fairy, Diadermine y Kerzo 2, y 1 de Cillit
  Bang, Vanish, Finish, Quanto, Air Wick, Bref, Frosch, Caravan, Veet, Gillette, Johnson's y Vaseline. **Marcas nuevas (14):**
  Ach. Brito, Búfalo, Destop, Diadermine, Evoluderm, Feno de Portugal, Hot Rose, Kerzo, Linic, Linn Young, Polegar, Quanto,
  Sence y Xau. AQC Lady Secret va en `ladysecret` (mismo fabricante).
- **Fuera, por motivo:** sin lista 1.415 (fichas sin composición ni foto trasera); ya en el catálogo 1.304; no cosmética
  (utensilios, papel, cuchillas, compresas) 1.087; solo texto de la tienda, sin segunda fuente 740 (lista en
  `herramientas/auchan_pt_solo_texto.json`, por si se encuentra la web de la marca o la trasera); Hogar sin ficha del
  fabricante 810 y sin declaración comprobable 179; páginas de producto retirado 501 + 189 vacías; packs, cofres y calendarios
  373; tintes de pelo 180; no coincide 58 (p. ej. Persil Sabão líquido: la etiqueta declara MIT y la ficha no; Calgon polvo;
  Frosch Aloe Vera); dos listas 44; incompletas 17; tonos 6; productos sanitarios 11; fórmula antigua (Lilial) 1.
- **Decisiones del agente que conviene saber:** Cillit Bang Limpa Vidros fuera (la ficha lleva MIT/MCI y la etiqueta solo
  "perfume"); Quanto perfumador Lavanda dentro aunque su UFI no esté en el portal (la declaración casa con la única ficha de
  ese perfumador); en los jabones de Ach. Brito manda la lista de su web (el texto de la tienda es una etiqueta anterior);
  los nombres traducidos al portugués de nivea.pt ("Água", "Álcool Benzílico") se devolvieron a su INCI.
- **Bloqueos:** loreal-paris.pt no pasa el proxy; garnier.pt sin INCI en sus fichas; SC Johnson tras control anti-bots y
  Unilever (wiop) con 403, no se tocaron; natulim.com 429 (parado); achbrito.com dio 429 y el agente siguió a 25 s por
  página para 17 fichas (anotado para Mariana: la regla es parar). El listado de Alcampo (api.ari.auchan.com) no se refrescó
  hoy; se usó la copia del 15-10.
- **Revisión FP/FN de lo nuevo** (cada ingrediente de cada lista con lo que dispara él solo):
  - Falsos negativos arreglados en el detector (versión 2026-11-04d y 2026-11-04e): D4 por su nombre completo
    "Octamethylcyclotetrasiloxane" (Air Wick); "Aluminum Sesquichlorohydrate" y variantes en Compuestos de aluminio (Nivea Men,
    Axe; +33 del catálogo ganan el aviso); "Sodium Myreth/Coceth/Pareth/Trideceth Sulfate" en etoxisulfatos (+31); "TEA-Sulfate";
    y "pasta de dientes con bicarbonato" caía en Hogar ("dent" no casa con "dientes"), ahora es cuidado personal.
  - Falso positivo arreglado: "Octyl Polystyrene Oxide/PEG-10 Copolymer" (Fairy) salía como microplástico; es un polímero
    soluble, como el óxido de polietileno ya excluido.
  - Nombres corregidos para que la categoría y las reglas por nombre acierten: "Polvo suelto con SPF 20 en brocha Sence" (salta
    el aviso del dióxido de titanio inhalado), "Desatascador de tuberías Destop especial pelos" (con "cabellos" caía en
    cuidado personal), "Jabón de tocador de Marsella Cosmia" (es de la sección de jabones de baño, no de la colada). Erratas de la
    tienda: "Polyquaternium-1 6" → "Polyquaternium-16" (como en la mascarilla de la misma línea), "CI 42 090" → "CI 42090".
  - Revisado y bien: alérgenos de la lista ampliada (Amyl Salicylate, Tetramethyl Acetyloctahydronaphthalenes…) sin aviso, como
    se decidió; IPBC y piritiona de zinc solo en cosmética; nitratos y "parabenos en cremas vaginales" no salen fuera de su
    contexto; aceite mineral solo en los bálsamos labiales (Vaseline, Hot Rose).
  - **Propuestas para Mariana (no aplicadas):** piritiona de sodio (RAC: Repr. 1B, H360D) en Hogar como "otros riesgos": está en
    los 8 productos de calzado de Búfalo y en 25 del catálogo (toallitas de coche Rituals, detergentes y limpiahogar Auchan,
    quitamanchas Dr. Beckmann). Bálsamo del Perú (Myroxylon pereirae), alérgeno clásico, en el jabón Ach. Brito Glyce Classic:
    hoy no avisa.
  - Regresión sobre las 18.635 fichas anteriores: solo los 64 avisos nuevos de arriba; la unión no cambia ninguna ficha existente.
  - Lo que más sale en lo nuevo: perfume 355, etoxisulfatos y laureth 137, cocamidopropil betaína 121, fenoxietanol 93,
    propilenglicol 85, salicilato de bencilo 39, TEA 38; 26 de 424 sin avisos.

### 2026-11-06 · Auchan Portugal Hogar con lista de etiqueta, versión 2026-11-06-auchan-hogar: +438 productos, 493 códigos

Segunda pasada a los 1.021 productos de Hogar de auchan.pt que el 2026-11-04 quedaron fuera por no tener ficha del
fabricante, con las reglas nuevas de "lista de etiqueta" (ver arriba) y los 9 códigos de Inokem. Cinco agentes leyeron a
mano la foto trasera de cada envase (sin OCR, 2 s entre fotos, sin bloqueos); después dos agentes buscaron la ficha
648/2004 completa en la web impresa en el envase o en el portal del fabricante, porque **la lista completa manda**.
Reglas en `scratchpad/q17/REGLAS_ETIQUETA.md` y `REGLAS_FICHA_COMPLETA.md` de la sesión.
- **Entran 438: 91 con ficha completa y 347 con la etiqueta (`listaParcial`)**: 167 de marcas que no publican más (o
  cuya ficha no casa con la etiqueta), 175 de Unilever y SC Johnson con `listaCompletaEn` (sus webs de fichas no nos
  dejan entrar) y 5 de Inokem con lo que declara su web.
- **Por marca:** Glade 71, Auchan 52 (27 completa), A+ 30 (6), Cif 27, Air Wick 26, Comfort 22, Persil 21 (12), Skip 19,
  Pato 16, Ajax 10, Vanish 9 (7), Sonasol 9 (8), Bref 9 (2), Surf 9, Inokem 8, Gama 8 (6), Sanytol 6 (3), Quanto 6,
  L'Arbre Vert 6 (6), Vernel 6 (1), Sun 6, Mistolin 5, Tanto 5, Polegar 4 (4), The Pink Stuff 4, Chicco 4, X-Tra 4 (2),
  Clean Essence 3, Fun 3, Woolite 3 (2), Super Pop 3, OMO 3, y 1-2 de Cillit Bang (2 completa), Splendor, Vim,
  Confiança, Xau, KH-7 (1), Pronto, Neoblanc, At Home, Frosch (1), Botanical Origin, Calgon (1), Scotch-Brite y Finish.
  28 marcas nuevas.
- **Fuera 538:** sin foto trasera legible 388 (Auchan solo tiene la frontal, o la trasera no se lee), utensilios y
  otros 79, packs y aparato + recarga 42, etiqueta sin ninguna sustancia 17, ya en el catálogo 5, biocidas 4, dos
  etiquetas para un código 2, aparato 1.
- **Webs de fichas (qué había):** auchan.pt/pt/productInfo.html (marca propia: PDF por EAN, 41 de 58), Bluesun
  (A+, Gama; por país y tipo, sin EAN), AC Marca (Sanytol; portal REACH por código interno), arbrevert.fr (por EAN francés,
  atado por la referencia de fórmula de la ficha de seguridad portuguesa), vimclorex.it, fatergroup.com (Neoblanc),
  kh7.es, Werner & Mertz, rbeuroinfo.com (Reckitt), mysds Henkel. Sin fichas: Ajax (Colgate solo EE. UU.), Mistolin
  (Sodalis: solo seguridad), Tanto (Clorosol), Super Pop (Brandcare, web 502), Confiança, 3M, Clean Essence, At Home.
  The Pink Stuff (dpi.uk.net) prohíbe todo en su robots.txt: no se usó.
- **Cuándo la ficha no sustituye a la etiqueta (`no_casa`):** la etiqueta nombra algo que la ficha no trae (Air Wick
  nombra sensibilizantes que su ficha no desglosa; A+ nombra Isoeugenol) o la ficha trae un conservante que la etiqueta
  no nombra (Quanto: BIT/MIT). Los fosfonatos de una ficha que la etiqueta no declara no cuentan como otra fórmula (el
  648/2004 solo obliga a declararlos por encima del 0,2 %).
- **Nombres:** 17 retocados para que la app los clasifique como Hogar ("Limpiador multiusos en crema Cif…", "Limpiador
  de baños antimoho…", "Abrillantador cera acrílica…", "… Marine Wave" → "aroma marino" porque "wave" la mandaba a pelo);
  6 con el número de dosis porque dos tamaños tienen etiquetas distintas.
- **Revisión FP/FN de lo nuevo** (cada ingrediente de cada lista, etiqueta y ficha completa). Detector 2026-11-05a, 05b,
  06a y 06b: MCI/MIT/OIT en portugués ("…isotiazole-3-ona"), CMIT/MIT; tetrametilolglicolurilo y etilendioxi dimetanol
  (liberadores de formaldehído: +16 productos de Disiclin del catálogo); DDAC y benzalconio en portugués y ADBAC; BP-3
  en croata (velas Glade); perfume como "fragrâncias"/"profumo"; alérgenos por su nombre químico de la línea CLP
  (alfa-hexilcinamaldeído, p-menta-1,8-dieno, cumarino, cinamaldeído, d-limonen, dipenteno…) y con guion o errata;
  alcoholes etoxilados escritos "2,5 EO", "7EO", "alketh", y en francés y alemán (éthoxylé, polyéthylène glycol,
  ethoxyliert, OE). Regresiones sobre el catálogo: 17 + 0 + 0 + 3 cambios, todos avisos nuevos correctos, ninguno
  quitado; la unión no cambia ninguna ficha existente. Pendiente de Mariana: piritiona de sodio (4 etiquetas más).
- Lo que más sale en lo nuevo: perfume 313, alérgenos 85, etoxilados 84 + 40, BIT 80, MIT 61, salicilato de bencilo 46.
- **Alternativas 2026-11-06b:** 2.433, sin cambios de contenido. Ninguna lista de etiqueta entra (`verifica.mjs`:
  `listaParcial` 0). De las 91 con ficha completa solo salía limpia la "Lejía tradicional Auchan", y se coló porque su
  ficha escribe "Sodium Hypochloride": el filtro de lejía de `genera.py` acepta ahora también esa errata (sin tocar el
  ácido hipocloroso de las brumas faciales, que no es lejía).

### 2026-11-06 · SVR, repaso (versión 2026-11-06-svr): +19 productos, 30 códigos
Mariana: "mira también SVR". Se vuelven a bajar `products.json`, `/products/<handle>.js` (código por variante) y la
página de cada producto nuevo de es.svr.com y fr.svr.com (robots.txt lo permite; 2 s entre peticiones). Mismo criterio
que en septiembre: lista española si ya está en INCI; si está traducida al castellano o no hay, la francesa del **mismo
código** con el mismo código de laboratorio (LAB). Solo códigos de la tienda española.
- **Los 109 códigos que ya había siguen todos en es.svr.com.** 46 códigos de la tienda no estaban en el catálogo.
- **Entran 19 productos (30 códigos)**, con nombre en español: Densitium Crème, Crème Riche, Crème SPF30 y Bi-Sérum (con
  sus recargas), [Hyalu] y [Ceramides] Biotic, [C20] Biotic Fluide, Clairial Night Peel, Sebiaclear Gel Moussant (3
  formatos) y Ampoule Flash, Sensifine Huile de Nuit y Extrême, Physiopure Eau Micellaire, Cicavit+ Pommade (50 y 15 g),
  Spirial Roll-On, Déo-Crème, Déo-Douche (200 y 400 ml) y Spray Végétal, Xerial DM Psoriasis. En las Densitium la lista
  francesa trae 3-4 alérgenos de perfume más que la española traducida, con el mismo LAB: se toma la francesa (la más
  completa). [C20] Fluide: lista española (LAB23.04) distinta de la francesa (sin LAB): se toma la española.
- **Fuera:** Densitium Baume Nuit (LAB C.40 en España, C.42b en Francia) y Sun Secure Eau Solaire (LAB21.24 frente a
  18.09): dos versiones; Physiopure Tonique (LAB14.04 frente a 14.05, listas distintas); Topialyse Stick Lèvres (solo
  traducida); sin lista en ninguna de las dos webs: Sensifine AR Eau Micellaire, Masque SOS, Sebiaclear Gel Moussant de
  viaje y tres minis (Déo-Douche, Après-Soleil, Blur); packs y neceseres (Pack Aretha, Pouch, Yellow Pouch).
- **Revisión FP/FN:** 3 limpios (Sensifine Huile de Nuit, Sensifine Extrême, Cicavit+ Pommade); el resto con perfume,
  aluminio en los tres desodorantes antitranspirantes, galaxólido en el Spray Végétal y el Bi-Sérum, ácido salicílico en
  los dos Sebiaclear, propilenglicol en [Hyalu] y Night Peel, laureth en el Déo-Douche. Sin falsos negativos (los
  etoxilados de crema, beheneth/steareth/ceteareth, siguen el criterio de cosmética). Regresión: 0 cambios en las
  19.497 fichas anteriores.
- Los 90 productos de septiembre siguen con el nombre de la web (en francés, "HYDRALIANE Creme"): pendiente de pasarlos
  al formato del catálogo si Mariana quiere.

### 2026-11-06 · W5 Friegasuelos Flor de Cerezo (versión 2026-11-06-w5)
Aviso de rediseño: el "Friegasuelos Flor de Cerezo W5 1,5 L" (4056489871378) tiene lista de etiqueta ("Tensioactivos
aniónicos < 5 %…") sin `listaParcial`. Marcado. Repaso de todo el catálogo con `esListaDeEtiqueta` de la app y con una
búsqueda de familias del reglamento y tramos de porcentaje: es el único; los demás "< 2 % aromatics" son nombres de
hidrocarburos dentro de listas completas (HG, Dr. Beckmann, Búfalo, Auchan, Etamine du Lys).

### 2026-11-06 · Decisiones de Mariana y versión 2026-11-06-svr-nombres
- **Piritiona de sodio** ("si es tóxico, se agrega") y **bálsamo del Perú** ("sí"): detector 2026-11-06c. Piritiona de
  sodio en "otros riesgos" (ECHA/RAC Repr. 1B, H360D), todas las categorías: +37 (Auchan 14, Rituals 12, Búfalo 8,
  Dr. Beckmann 2, Polegar 1). Bálsamo del Perú (Myroxylon pereirae) en "otros a tener en cuenta" (alérgeno clásico):
  +11 (Dr. Bronner's, Charlotte Tilbury, Ach. Brito, Ziaja, Kiko, essence, Deliplus, My Soul, The Body Shop).
- **Mercadona** ("si se puede, sí"): se sigue usando su API de tienda pese a la línea `Disallow: /api` del robots.txt.
- **Nombres de SVR** (Mariana: "el nombre de la marca es lo que es, no se traduce; lo que se traduce es si es crema,
  loción…"): los 109 productos con el tipo en español y la línea y el nombre del producto tal cual ("HYDRALIANE Riche" →
  "Crema hidratante SVR Hydraliane Riche", "SUN SECURE Lait SPF50+" → "Leche solar SVR Sun Secure SPF50+", "[A] Ampoule
  Lift" → "Sérum SVR [A] Ampoule Lift"); los 19 del repaso de hoy, sin los adjetivos que se les habían añadido ("Crema
  antiedad SVR Densitium Crème" → "Crema facial SVR Densitium"). Lista en `scratchpad/q20/svr_nombres.tsv`. Alternativas:
  todos los de SVR en el mismo tipo que antes (tres nombres ajustados para ello: "Teinté", "Aceite facial…", "Crema
  antirrascado…").
- **Lista más completa manda** (Mariana: "si tenemos acceso a una lista más completa, vamos con lo más completo"): cuando
  la ficha 648/2004 trae todo lo que nombra la etiqueta y además algo más (casi siempre un conservante), sustituye a la
  etiqueta aunque la etiqueta no lo nombre. Pasan a ficha completa y sin `listaParcial`: Quanto Azul y Rosa (UFI = ficha;
  + BIT/MIT), X-Tra Gel Floral (+ fenoxietanol), Auchan Sensitive (+ ácido benzoico), Vim horno y barbacoa (+ benzoato y
  nitrito sódicos), A+ Active4 Luxury Flowers (+ sorbato potásico); y entra el **Limpiacristales Cillit Bang Limpa Vidros
  Expert** (5601217138958, UFI y EAN casan; + MCI/MIT). Siguen con la etiqueta los casos al revés (la ficha no trae algo
  que la etiqueta nombra: Air Wick, A+ con isoeugenol, Persil con lavanda, Vernel…) o con dos fichas posibles (A+ Pureza
  Azul) o con el EAN de otro producto dentro del PDF (Auchan Oxi Activo).
- **Revisión FP/FN de las 7 listas:** "Sodium Coceth-30 Sulfate" no salía como etoxisulfato: alias "coceth" y "myreth"
  (detector 2026-11-06d). Regresión: +14 productos de cosmética con el aviso de tensioactivos etoxilados (Coceth-7,
  Myreth-3 Myristate, Zinc Coceth Sulfate, Di-PPG-2 Myreth-10 Adipate…), todos correctos; sale de Alternativas el
  XeraCalm A.D Bálsamo Relipidizante de Avène por eso. Ningún aviso quitado.
- **Ach. Brito (2026-11-06, Mariana: "déjalas"):** se quedan los 14 jabones con la lista de su web, aunque el agente
  siguió bajando fichas, más despacio, tras un 429 de achbrito.com. Para las próximas veces sigue la regla: ante un
  429, parar.

## Detector 2026-11-11a (app): "aroma" en Alimentación ya no es disruptor
Decisión de Mariana (2026-11-11), con la ciencia delante: la ficha 188 "Aroma no divulgado (saborizante)" sale de los
disruptores (era riesgo Medio y restaba 5 puntos a casi todo alimento procesado) y pasa a "otros a tener en cuenta"
(solo Alimentación, no cuenta para el índice; no sale si la etiqueta desglosa el aroma). Motivo: lista positiva
europea evaluada por la EFSA, sin evidencia hormonal en animales ni personas, ftalatos de la dieta por envase y
procesado, no por aromas. Para el catálogo: al regenerar `products.mjs` (`gen_products.py` desde la app en la rama
`claude/redesign-v2-wqk1cj`) y pasar la regresión, los alimentos que solo llevaban "aroma" pasan de "Riesgo medio" a
limpio con aviso; es lo esperado. **Alternativas no cambia**: "a tener en cuenta" también excluye. Si algún
aromatizante concreto tiene evidencia, se le hace ficha propia con su nombre en la app, no se recupera la 188.

## Alimentos en el catálogo: escala de procesado con el criterio de Open Food Facts (Mariana, 2026-11-11)
La app enseña en cada alimento una escala de procesado (sin procesar · poco procesado · procesado · ultraprocesado;
nunca se dice "NOVA") que hoy se toma del grupo NOVA de Open Food Facts. **Cuando un alimento entre en nuestro
catálogo, hay que darle su grupo con el mismo criterio que Open Food Facts** (su algoritmo de marcadores es público:
aditivos "cosméticos" como aromas, edulcorantes, emulsionantes, colorantes y potenciadores, e ingredientes
industriales como jarabes, grasas hidrogenadas, proteínas aisladas, maltodextrina o almidón modificado → 4;
conservantes, acidulantes o varios ingredientes básicos → 3; aceite, sal, azúcar o vinagre añadidos → 2; nada
añadido → 1). Campo `procesado: 1|2|3|4` en la entrada del catálogo; si el código existe en Open Food Facts, se
copia su grupo y, si no coincide con nuestro cálculo, manda el de Open Food Facts. Pendiente de implementar en
`genera.py` cuando haya alimentos que lo necesiten.

