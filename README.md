# Atlas de Mensuras de Giles

Atlas histórico de consulta de las **191 carpetas de mensuras del partido de San Andrés de Giles** (Provincia de Buenos Aires), conservadas en el Archivo Histórico de Geodesia de la Provincia de Buenos Aires. Reúne en una sola página:

- **Mapa temporal (1825–1925):** polígonos georreferenciados de las mensuras, registro gráfico de c. 1874, planta urbana de 1884, caminos, ferrocarril, tranvía y telégrafo, y el poblamiento dibujado en los planos (casas, puestos, arrendatarios, pulperías, taperas). Las mensuras se pueden colorear por año, por agrimensor, por edificación o según su subdivisión en el registro de 1874. La **imagen satelital actual** queda siempre debajo (también se puede cambiar a OpenStreetMap o quitar el fondo), y cada capa histórica tiene su propia barra de transparencia, igual que el fondo, para leer el territorio de hoy a través de las mensuras del siglo XIX.
- **Planos georreferenciados sobre el terreno:** la imagen de cada plano de mensura rectificado (182 carpetas) puesta en su sitio real, con barra de transparencia y orden propio. Muestra el plano de la mensura seleccionada (recorte o hoja completa) o todos los recortes de la vista a la vez, para ver los solapes entre mensuras del siglo XIX. «Fundir el papel» deja solo la tinta sobre la imagen satelital. Cada ficha tiene el botón «Ver el plano sobre el terreno».
- **Orden y consulta de capas:** cada capa tiene flechas ▲▼ para cambiar el orden de dibujo (la de arriba queda encima) y el orden se recuerda en el navegador. Al tocar cualquier punto del mapa, el panel lista **todas** las mensuras superpuestas en ese lugar (se resaltan juntas, ordenadas por año) y lo que hay en las demás capas visibles: parcela actual, parcela de 1874, pueblo 1884, caminos y puntos de poblamiento cercanos.
- **Etiquetas por tema y por escala:** números de carpeta y titulares, nombres de caminos, estancias de 1884, poblamiento de los planos, nomenclatura de las parcelas actuales y propietarios del pueblo de 1884. Cada tema se activa por separado, aparece a partir de una escala y las etiquetas que se pisan se descartan, con prioridad para la capa que está más arriba.
- **Carpetas:** carátula y plano de cada mensura, con visor de zoom y rotación, búsqueda y filtros.
- **Lecturas:** gráficos sobre la fragmentación parcelaria y el poblamiento, con preguntas abiertas.
- **Propietarios del pueblo:** sucesión de dueños de 341 parcelas en 39 manzanas (1825–1953), según Secundino N. García (1986), con buscador, listado por manzana y capa en el mapa. Datos en `data/propietarios_garcia.json`.
- **Fuentes:** capas, método y advertencias.
- **Archivo abierto** (`archivo.html`): las fichas transcriptas con la fotografía de cada hoja, lector renglón por renglón y búsqueda de texto completo; índice de personas, biblioteca del territorio, aportes del público, preguntas abiertas y enlaces a las otras plataformas municipales. Descargas ya maquetadas: cada ficha en PDF, los datos en un libro de Excel, imágenes en JPG e información espacial en Shapefile, GeoJSON y KML (`descargas/`). Ver `ARCHIVO.md`.

Investigación doctoral en curso del arquitecto **Juan Patricio Addesso**, doctorando en Geografía (Universidad del Salvador), sobre el paisaje pampeano y el Pago Gilense.

## Publicarlo con GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `atlas-mensuras-giles`).
2. Subí **todo el contenido de esta carpeta** a la raíz del repositorio, incluido el archivo oculto `.nojekyll`. Podés arrastrar los archivos en *Add file → Upload files* (GitHub acepta hasta 100 archivos por tanda, así que conviene subir las carpetas por partes) o usar la terminal:

   ```bash
   git init
   git add .
   git commit -m "Atlas de Mensuras de Giles"
   git branch -M main
   git remote add origin https://github.com/USUARIO/atlas-mensuras-giles.git
   git push -u origin main
   ```

3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`** → Save.
4. En uno o dos minutos el atlas queda en `https://USUARIO.github.io/atlas-mensuras-giles/`.

La página carga sus datos con `fetch()`, así que **no funciona abriendo `index.html` con doble clic** desde el disco. Para probarla localmente, abrí una terminal en la carpeta y ejecutá `python3 -m http.server`, y después entrá a `http://localhost:8000`.

## Enlaces directos

- `…/#m57` abre el mapa centrado en la mensura de la carpeta 57.
- `…/#c57` abre el visor de carátula y plano de la carpeta 57.
- `…/#g57` abre el mapa con el plano georreferenciado de la carpeta 57 superpuesto al terreno.
- `…/#carpetas`, `#lecturas`, `#fuentes` abren cada sección.

## Estructura

```
index.html                  página completa (HTML + CSS + JS)
.nojekyll                   evita el procesamiento de Jekyll en GitHub Pages
lib/leaflet/                Leaflet 1.9.4 (BSD-2-Clause), incluido localmente
data/gis.json               todas las capas reunidas (WGS84), usadas por la página
data/catalog.json           ficha de cada carpeta: datos SIG, métricas, poblamiento, trazas e índice de transcripciones
data/geojson/*.geojson      las mismas capas por separado, para usarlas en QGIS u otro SIG
img/c/NNN.jpg               carátula de cada carpeta (1000 px)
img/p/NNN.jpg               plano de cada carpeta (1800 px)
img/sprite_ct.jpg           miniaturas de carátulas (16 × 12 celdas)
img/sprite_t.jpg            miniaturas de planos (16 × 12 celdas)
img/g/NNN_h.webp            plano georreferenciado, hoja completa (EPSG:3857, ≤ 2400 px, fondo transparente)
img/g/NNN_r.webp            plano georreferenciado, recorte: polígono de la mensura + 300 m
data/planos_georef.json     esquinas (lat/lon) de cada imagen, resolución de origen y variantes descartadas
tools/preparar_planos_georef.py  genera las imágenes a partir de los .img rectificados de 2012
```

## Capas y procesamiento

| Capa | Elementos | Contenido |
|---|---|---|
| `mensuras_ahg` | 190 | Polígono de cada mensura: titular, año, agrimensor, edificado, superficie |
| `registro_grafico_1874` | 429 | Parcelario del partido; 72 polígonos con nomenclatura y titular actuales |
| `parcelas_urbanas_1884` | 488 | Planta del pueblo: propietario y ocupación |
| `caminos` | 114 | Caminos, ferrocarril, tranvía y telégrafo, con año y mensura de origen |
| `poblamiento_mensuras` | 732 | Casas, puestos, arrendatarios, pulperías, taperas dibujados en los planos |
| `parcelas_1938` (`data/parcelas_1938.json`) | 555 | Parcelario rural de 1938 reconstruido con el plano de Geodesia (1938) y el atlas de Edelberg (1939, lámina 99, BNMM): titular, superficie, asiento, fuente y clase de confianza. Imágenes y visor propio en `sig-1938/` |
| `parcelas_2024` (`data/parcelas_2024.json`) | 13.661 | Parcelario catastral actual (ARBA): nomenclatura, partida, superficie, urbano/rural y zona COU. Sin titulares ni domicilios |
| `estancias_puestos_1884` | 102 | Estancias, puestos, pulperías, postas y poblaciones de 1884 |

- Capas originales en POSGAR 2007 / Argentina faja 5 (EPSG:5347), reproyectadas a WGS84 (EPSG:4326). La capa urbana de 1884 declaraba WGS84 pero sus coordenadas estaban en POSGAR: se reproyectó igual.
- Superficies calculadas sobre la geometría proyectada, antes de simplificar para la web (tolerancia de 4 m en rurales y 0,5 m en urbanas).
- `frag` (en `catalog.json`): parcelas del registro 1874 con más de la mitad de su superficie dentro de la mensura. `cov`: fracción de la parcela 1874 dominante que cubre la mensura.
- Grafías de agrimensores unificadas: EQUIA → Eguía, ISACH → Ysach; Shuster y Carlos Schuster → Schuster.
- Carátulas fotografiadas apaisadas rotadas a vertical; los planos se muestran como fueron fotografiados (el visor permite girarlos).

## Advertencias

- Carpetas sin polígono en el SIG: 1, 14, 16, 122, 125, 167, 169, 176, 177, 178. Hay dos polígonos sin número.
- Números con más de un polígono: 17, 91, 100, 127, 138, 172.
- El SIG asigna el 127 al «Pueblo y Ejido de San Andrés de Giles» (Orlandini, 1884); la carpeta rotulada «Ejido» es la 137, que en el SIG corresponde a Casado.
- Carpeta 13: la ficha la registra a nombre de Bartolomé Saraví; el SIG, a nombre de Hipólito Quiroga.
- Carpeta 57: la carátula nombra al agrimensor Enrique Nelson (abril de 1870); en el SIG figura en blanco.
- Plano elegido con dudas: carpetas 39, 45, 48, 54 y 174. La carpeta 97 no tiene carátula identificable.
- El parcelario 2024 se reproyectó de POSGAR 94 faja 5 (EPSG:22185) a WGS84 y se simplificó (0,4 m urbano, 2 m rural). Por tratarse de datos personales, la web no incluye titulares ni domicilios. `f24` (en `catalog.json`) cuenta las parcelas actuales con más de la mitad de su superficie dentro de cada mensura, y `m24` es su superficie mediana; como las mensuras se superponen, una parcela puede contarse en más de una.

## Créditos

- Documentos: Archivo Histórico de Geodesia, Ministerio de Infraestructura de la Provincia de Buenos Aires. Las reproducciones se publican con fines de investigación; consultá las condiciones del Archivo antes de reutilizarlas.
- Georreferenciación, transcripciones e interpretación: Juan Patricio Addesso — [Surtectura](https://www.surtectura.ar).
- Cartografía: [Leaflet](https://leafletjs.com); fondos © colaboradores de OpenStreetMap y Esri World Imagery.
