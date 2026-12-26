# Models 3d

El models 3d que podeu trobar a la carpeta glb s'han generat amb el següent procediment.

- S'ha generat una estil d'exemple que tindràn totes les imatge tant per ser coherents entre si com perque sigui fàcil de modelar-les, per això no tenen un estil realista.

- Generar imatge de model . Amb les dades de descripció del personatge + la imatge del personatge + imatges addicionals que pogues tenir a la fitxa s'ha generat una vista frontal per enviar al seguent pas . Per aquest pas s'ha utilitzat ___Nano Banana__ ( de google)

- La imatge generada anteriorment s'ha carregat a un flux de ComfyUi local a la màquina d'en __Pèsol__ que ha estat treballant aquestes vacances per generar un lot inicial de models. Això es l'equivalent que fa coses com https://www.meshy.ai/ o https://www.tripo3d.ai/




Prompt d'estil: 
```
Illustrated fantasy reference sheet style with warm aged parchment tones, crisp ink linework, soft shading, and balanced cobalt-blue and rust-red accents.

Do
Use clean ink outlines with soft tonal shading and warm parchment tones
Maintain clear shape readability and balanced contrast across elements
Don't
Do not copy specific characters, garments, props, or literal text from the reference image
Avoid heavy muddiness or harsh overly dark shadows that hide detail
```

Adicionalment al full d'estil hi ha un conjunt d'imatges ja generades , veure la pagina d'en Pèsol a https://enrolats.cat/companyia-del-lliri/membres/291d2c30-4162-4732-8301-40a003d71ad5


Prompt per generar la imatge
```
imatge de cos sencer d'en Pèsol pensada expressament per servir de base a una generació d'imatge a 3D: postura ferma i clara, bona separació entre braços, bosses i cames, peus ben recolzats i un fons llis sense distraccions.
```

Imatge resultant de nano banana 

![Entrada per al flux de ComfyUI](/docs/imgs/pesol_referencia.jpeg)

El resultat

https://espiral.cat/minis/index2.html?glb=pesol.glb

La versió d'interficie per generar .stl 
https://espiral.cat/minis/index3.html?glb=pesol.glb



# Interfícies

Aquí hi ha les eines per visualitzar i generar els arxius per enviar a imprimir en 3d

## index.html 

Visor 3D local d'arxius glb :

1. El motor de Google (<head>)

-  <script type="module" src=".../model-viewer.min.js">: Carrega la versió 4.4.0 del component oficial de Google. Aquest sol script s'encarrega de tota la renderització WebGL, la llum i els gestos tàctils o de ratolí sense haver d'escriure ni una línia de matemàtiques 3D.
-  Estils (<style>): Fa servir display: flex; flex-direction: column; height: 100vh; perquè la barra superior ocupi només el que necessita a dalt, i el visor (flex: 1) s'estiri per omplir tota la resta de la finestra.

2. La interfície (<body>)

-  #barra: Una barra superior fixa amb un selector d'arxius locals (<input type="file" accept=".glb,.gltf">), una casella de verificació (checkbox) per a la rotació i un text informatiu a la dreta.
-  <model-viewer id="visor">: El component principal, configurat amb els paràmetres bàsics:
	-  camera-controls: Permet girar, fer zoom i desplaçar la càmera.
	-  auto-rotate: Fa que la figura giri sola en carregar-se.
	-  shadow-intensity="1.2" i environment-image="neutral": Afegeix una ombra suau a terra i una il·luminació d'estudi equilibrada perquè la figura es vegi bé encara que el .glb no porti llums propis.

3. La lògica en JavaScript (<script>)

Tota la funcionalitat es redueix a dues accions molt ràpides:
-  Càrrega instantània en memòria (URL.createObjectURL): Quan tries un .glb del teu ordinador, el navegador no el puja a cap servidor ni el desmunta. Crea un enllaç temporal directe a la memòria RAM (blob:...) i l'assigna a visor.src = urlAnterior. A més, amb URL.revokeObjectURL(urlAnterior) esborra de la memòria la miniatura anterior per no saturar el navegador.
-  Control de gir (rotacio.addEventListener): Connecta directament el checkbox amb la propietat visor.autoRotate per aturar o engegar la rotació.


## index1.html , index2.html

S'anomena index2 per mantenir els enllaços que ja havia donat . 

L'arxiu index2.html està dissenyat perquè sigui una aplicació web autònoma (un sol arxiu sense necessitat de servidor propi) molt ràpida i pensada per a mòbil.
El codi es divideix en tres grans blocs:

1. Capçalera i Llibreries (<head>)

Aquí es defineixen l'adaptació a pantalles mòbils i les dues eines externes que fan la màgia 3D:
-  model-viewer (de Google): És el motor principal que pinta el model .glb, gestiona el moviment tàctil, l'ombra a terra, la rotació automàtica i el botó de Realitat Augmentada (AR) al mòbil.
-  Three.js (via importmap): El carreguem únicament per poder crear la geometria del cilindre de la peanya i calcular la caixa contenidora (bounding box) de la figura.

2. Estructura Visual i Disseny (<style> i <body>)

La interfície segueix un disseny mobile-first amb capes flotants perquè la miniatura ocupi el 100% de la pantalla:
-  #viewerContainer: El contenidor de fons complet on es pinten els degradats o imatges d'estudi i a dins hi ha l'etiqueta <model-viewer>.
-  #emptyState: La capa central semitransparent que mostra el missatge inicial ("Tria una miniatura") o l'animació giratòria amb el percentatge mentre s'està descarregant un .glb pesat.
-  .top-hud (Barra superior): Conté el desplegable de miniatures, el botó de pujar arxius locals (📂), el botó de captura de pantalla (📸) i el de pantalla completa (⛶).
-  .bottom-hud (Barra inferior): En mòbils s'alinea a l'esquerra (justify-content: flex-start) i deixa un marge a la dreta perquè no tapi mai el botó d'AR de Google. Conté el commutador de peanya (⚫ Peanya), el botó d'escena (🎨 Escena) i la descàrrega ràpida (⬇ GLB).
-  #bottomDrawer (Calaix plegable): El menú ocult que puja des de baix per canviar el fons, ajustar la llum (exposure), activar/desactivar el gir automàtic o descarregar l'arxiu.

3. La Lògica i el Motor (<script type="module">)

És el cervell de l'aplicació i funciona en quatre fases:
1. Mode Galeria vs. Mode Miniatura Fixa (initApp):
	-  Comprova si has escrit un nom a la variable FIXED_GLB_FILE o si l'enllaç porta ?glb=nom.glb.
	-  Si hi és, amaga el selector superior, posa el nom de la peça com a títol fix i carrega l'arxiu directament des de https://githubusercontent.com.
	-  Si està buit, crida a loadModels() i loadGitHubBackgrounds(), que consulten l'API de GitHub (jmontal/minis) per omplir els desplegables automàticament.
2. Càrrega Ultra Ràpida (loadModelFast):
	-  Passa la ruta directament a <model-viewer> sense clonar ni reprocessar la geometria en memòria (que era el que feia lent l'index3).
	-  Escolta els esdeveniments progress (per actualitzar el percentatge al centre de la pantalla) i load / model-visibility (per amagar la pantalla de càrrega al segon que la figura apareix).
3. Injecció de la Peanya Sincronitzada (updatePedestalInViewer):
	-  Un cop la figura és visible, accedeix a l'escena interna de <model-viewer> mitjançant el seu Symbol('scene').
	-  Calcula l'amplada i la base (box.min.y) de la figura, crea un cilindre amb Three.js i l'enganxa dins del mateix node pare del model (modelParent) compensant l'escala interna. Així la peanya gira i s'arrossega enganxada als peus sense interferir amb els clics (mesh.raycast = () => {}).
4. Captures i Descàrregues (screenshotBtn i triggerGlbDownload):
	-  Captura PNG: Fa una foto transparent del model (viewer.toBlob()), dibuixa en un <canvas> ocult el fons que hagis triat (color, degradat o imatge de GitHub) i hi enganxa la miniatura a sobre abans de descarregar-la.
	-  Descàrrega GLB: Baixa l'arxiu original en format binari (blob) directament des del repositori o des de la memòria local.


## index3.html 


A diferència de l'index2.html (que pinta el model directe per anar ràpid), l'index3.html funciona com un petit taller CAD dins del navegador per preparar les miniatures per a impressió en resina.
Per aconseguir-ho, el codi intervé en tot el procés: descarrega el .glb, el desmunta en memòria, l'escala a mil·límetres reals, li solda una peanya física, li tapa forats i el torna a empaquetar (en .glb per veure'l o en .stl per imprimir).
Aquestes són les 5 peces clau de la seva arquitectura:

1. Les llibreries extra de Three.js (<head>)

A més de model-viewer i Three.js base, importa quatre mòduls especialitzats:
-  GLTFLoader: Llegeix l'arxiu .glb cru per extreure'n els triangles reals i guardar-los a la memòria (cachedGltfScene).
-  GLTFExporter: Torna a fabricar un arxiu .glb nou al vol cada vegada que canvies la peanya o la mida, per poder-lo mostrar dins <model-viewer>. (Aquest pas és el motiu pel qual és més lent que l'index2).
-  STLExporter: Converteix la figura i la peanya en un fitxer .stl binari pur (sense colors ni textures) per a impressores 3D.
-  BufferGeometryUtils (mergeVertices): Fusiona vèrtexs duplicats que comparteixen la mateixa posició perquè la malla sigui més neta i compacta.

2. Sistema d'escales reals en mil·límetres (SIZE_PRESETS i buildScaledAssembly)

Quan carregues un .glb fet per IA, ve amb mides arbitràries. La funció buildScaledAssembly() ho normalitza tot a escala real de wargame:
-  Categories fixes: Defineix Petit (miniH: 25 mm, baseD: 25 mm), Mitjà (32 mm / 25 mm) i Gran (45 mm / 50 mm).
-  Càlcul matemàtic (scaleToMM): Mesura l'alçada original de la figura (rawSize.y) i la multiplica pel factor exacte perquè faci els mil·límetres escollits (o el valor manual del slider d'alçada).
-  Soldadura física: Situa la peanya (rodona, quadrada o hexagonal) just sota els peus (box.min.y) i l'aixeca +0,35 mm cap amunt perquè els peus entrin dins la base. Així el programa d'impressió ho tracta com un sol bloc sòlid i no deixa aire entre la figura i la peanya.

3. Centrat automàtic als peus (computeFeetCenterOffset)

Com que les figures generades per IA sovint tenen capes o armes molt llargues cap a un costat, el centre geomètric total no coincideix amb els peus:
-  Aquesta funció analitza tots els vèrtexs situats al 8% inferior de la figura (la zona dels peus).
-  Calcula la mitjana de les seves coordenades X i Z i desplaça la miniatura automàticament perquè trepitgi just al mig de la peanya.

4. Detector i reparador de forats (analyzeAndRepairGeometry)

És la part algorísmica més avançada del codi (el que intenta substituir el triangle groc de PrusaSlicer):
-  Detecció d'arestes obertes (Half-Edges): Recorre tots els triangles de la malla i comprova si cada costat (A -> B) té un triangle veí oposat (B -> A). Si no en té, significa que hi ha un forat a la superfície i el suma al semàfor (⚠️ X arestes obertes).
-  Tancament de bucles (doRepair = true): Quan cliques 🔧 Reparar (o en descarregar l'.stl), ressegueix el contorn de cada forat fins a tancar un anell de vèrtexs, calcula el punt central geomètric d'aquell forat i genera nous triangles en ventall des del contorn fins al centre per segellar-lo.

5. Exportació i orientació per a impressora 3D (downloadStlResinaBtn)

Abans de generar l'arxiu .stl final, fa tres ajustos crítics perquè els slicers (Chitubox, Lychee, PrusaSlicer) l'obrin bé:
-  Neteja d'atributs: Esborra coordenades de textura (uv) i colors de vèrtex, que l'.stl no suporta.
-  Canvi d'eix vertical (rotation.x = Math.PI / 2): A la web l'eix "amunt" és la Y, mentre que a les impressores 3D és la Z. Aquesta rotació de 90° posa la figura dreta sobre la plataforma d'impressió.
-  Nom autodocumentat: Genera el fitxer amb tota la informació tècnica al nom (ex: pesol_mitjana_32mm_base25mm.stl).



# TODO 

Actualment he posat el proces de mirar els vertex de la figura i corregir-los en codi javascript a la 3era interficie , m'interessaria fer-ho en el propi workflow, pero de moment no aconsegueixo muntar-ho junt sense perdre el mapeix del color sobre el model3d. 

He pres la prioritat de que es vegi la figura a color a el model d'impressió directa.

També cal dir que el metode per comprovar els nodes de la figura es molt rudimentari, e´millor metode seria baixar el glb obrir-lo amb Blender i fer les correccions alla. L'altra opcio que he provat és descarregar el glb al Blender , transformar-lo a .stl i aquest .stl tirar-lo al PrusaSlicer  on alla ja hi ha el boto de automaticament corregir els forats.

