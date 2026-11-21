# ☢️ NERV DATA ANALYSIS DIVISION

## **PROJECT: MÓDULO 03 · PROYECTO FINAL**
### **SPOTIFY TRACKS · MUSICAL PROFILES & HIP-HOP**

```text
╔══════════════════════════════════════════════╗
║ STATUS     :: COMPLETE                       ║
║ OPERATOR   :: JUAN                           ║
║ FRAMEWORK  :: PYTHON                         ║
║ OBJECTIVE  :: GROUP SONGS BY AUDIO (K-MEANS) ║
╚══════════════════════════════════════════════╝
```

---

> ⚠️ **MISSION BRIEFING**
>
> Este repositorio contiene el **Proyecto final del Módulo 3** del Diplomado de Ciencia de Datos (aprendizaje no supervisado).
>
> **Pregunta de investigación:** ¿es posible identificar perfiles o agrupaciones musicales entre canciones de Spotify utilizando **exclusivamente** sus características de audio?
>
> La idea es agrupar canciones por cómo **suenan**, sin darle al algoritmo el género, y **después** revisar qué géneros cayeron en cada grupo, con atención especial al **Hip-Hop**. Se apoya en la misma idea de las prácticas anteriores: **representar cada canción como un vector y medir qué tan cerca están dos vectores**.

---

## 🎧 DATASET :: SPOTIFY TRACKS

```text
SOURCE  :: HUGGING FACE (maharshipandya/spotify-tracks-dataset)
TASK    :: CLUSTERING (UNSUPERVISED)
ROWS    :: 114,000 (89,583 CANCIONES ÚNICAS TRAS LIMPIEZA)
COLUMNS :: 21
GENRES  :: 114
STATUS  :: ANALYZED
```

| Bloque de columnas | Columnas | Uso |
|---|---|---|
| Audio | `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `duration_ms` (en minutos) | **Agrupar** |
| Género | `track_genre` | **Solo interpretar** (nunca entra al algoritmo) |
| Metadatos | `track_id`, `track_name`, `artists`, `album_name` | Identificar canciones |
| Fuera del clustering | `popularity`, `explicit`, `key`, `mode`, `time_signature` | `popularity` y `explicit` solo para perfilar |

### DATA OPERATIONS

- ✔️ Carga directa desde Hugging Face con `load_dataset` (se guarda una copia local `dataset.csv`).
- ✔️ **`track_id` repetido ≠ error:** hay 89,741 `track_id` distintos en 114,000 filas; 16,299 canciones aparecen en más de un género (hasta 9) y su audio es idéntico en todas sus filas.
- ✔️ **Tratamiento de repetidos sin perder información:** una tabla `generos_largo` conserva **todas** las pertenencias canción-género, y una tabla de **una fila por canción** (89,583) es la que entra al clustering.
- ✔️ 158 filas quitadas por `tempo` o duración imposibles (tempo = 0 y una duración de 0 ms).
- ✔️ Logaritmo (`log1p`) a las variables con asimetría > 1: duración (10.8 → 0.3), `speechiness` (4.6 → 3.7), `liveness` (2.1 → 1.7) e `instrumentalness` (1.6 → 1.5).
- ✔️ Escalado con z-score, explicado primero con un ejemplo de juguete a mano (3 canciones, `danceability` y duración).
- ✔️ **Ojo:** el dataset publica 1,000 canciones por género (114 géneros) y trae etiqueta `hip-hop`, pero **no** una etiqueta `rap`.

---

## 🟣 CLUSTERING CORE

```text
MODULE  :: FEATURE SPACE + K-MEANS
METRIC  :: EUCLIDEAN DISTANCE (Z-SCORE)
K       :: 6
STATUS  :: CLUSTERED
```

### DESIGN DECISIONS

- ✔️ **10 variables de audio** para agrupar. Se dejan fuera `track_genre` (es justo lo que se quiere descubrir) y `popularity` (se agrupa por cómo suena, no por éxito): al meterla, el silhouette baja de 0.161 a 0.139.
- ✔️ Elección de *k* con **inercia, silhouette, Davies-Bouldin y Calinski-Harabasz** (k = 2 a 12). El silhouette más alto es con k = 2 (0.239), que solo separa lo grueso; de k = 3 en adelante queda plano (0.14 a 0.16) y la inercia no muestra un codo claro. Se escoge **k = 6** por interpretabilidad (el grupo más chico tiene 5.4 % de las canciones); es una decisión, no un óptimo.
- ✔️ Estabilidad: ARI de **0.995** entre semillas y **0.976** con el 80 % de los datos. Ward coincide a medias (0.41) y la mezcla gaussiana poco (0.16).
- ✔️ Grupos reordenados por `energy` y **nombrados con una regla sobre su perfil** (sus dos rasgos más extremos), no por su número.

---

## 🟢 SQUAD ROSTER :: LOS 6 GRUPOS

```text
GROUPS   :: 6
METHOD   :: K-MEANS + PROFILING
STATUS   :: NAMED
```

| Grupo | Canciones | % | Rasgo principal | Géneros que sobresalen |
|---|:---:|:---:|---|---|
| **G0 · suave + instrumental** | 6,812 | 7.6 | Muy suave (-21 dB), `instrumentalness` 0.78, `acousticness` 0.86 | sleep, new-age, classical, ambient, piano |
| **G1 · acústico + tranquilo** | 18,725 | 20.9 | `energy` 0.38, `acousticness` 0.68 | tango, honky-tonk, romance, jazz, cantopop |
| **G2 · hablado + en vivo** | 4,863 | 5.4 | `speechiness` 0.45, `liveness` 0.33; 40 % explícitas | comedy, j-dance, dancehall, funk, kids |
| **G3 · alegre + bailable** | 27,490 | 30.7 | `danceability` 0.69, `valence` 0.70 | latino, reggaeton, salsa, reggae, latin |
| **G4 · instrumental + no acústico** | 10,387 | 11.6 | `instrumentalness` 0.76, `acousticness` 0.09, 5.1 min de duración | minimal-techno, detroit-techno, techno, chicago-house, trance |
| **G5 · enérgico + no acústico** | 21,306 | 23.8 | `energy` 0.82, el más rápido (138 BPM) | metalcore, heavy-metal, grunge, metal, death-metal |

Los grupos mejor definidos son **G3** (silhouette 0.21), **G0** (0.19) y **G1** (0.17). El más difuso es **G2** (0.07): el 41 % de sus canciones queda más cerca de otro grupo, y G5 le sigue (0.10, 18 %).

---

## 🟡 VISUALIZATION :: PCA, MDS & T-SNE

```text
PCA   :: 2D + 3D
MDS   :: 2D (1,500 CANCIONES)
T-SNE :: 2D (8,000 CANCIONES)
EXTRA :: HEATMAP / RADAR / DENDROGRAM
```

- ✔️ **PCA:** PC1 (29 % de la varianza) es "intensidad": `energy` (0.51), `loudness` (0.52) y `acousticness` (-0.44). PC2 (16 %) es "ánimo bailable": `valence` (0.50) y `danceability` (0.47). PC3 (13 %) es casi `liveness` y `speechiness`. Con 2 componentes solo se ve el 44 %.
- ✔️ **Pureza de vecindad** (qué % de los 10 vecinos más cercanos de una canción son de su mismo grupo): **t-SNE 85.3 %**, MDS 74.2 %, PCA 2D 67.4 %, espacio original 86.5 % y al azar 21.7 %. t-SNE conserva casi igual de bien la vecindad que las 10 dimensiones, así que sirve para **mostrar** y PCA para **explicar** los ejes.
- ✔️ **Clustering jerárquico** (muestra de 1,500): Ward da grupos parejos (el mayor, 34.6 %) pero coincide poco con K-Means (ARI 0.28). El enlace `average` mete el **90 %** de las canciones en un solo grupo, así que no sirve para este dataset.

---

## 🔴 GENRE ANALYSIS :: ¿QUÉ GÉNEROS CAYERON EN CADA GRUPO?

```text
MODULE  :: GENRE x CLUSTER (LIFT + CONCENTRATION)
NMI     :: 0.165 (AL AZAR: 0.001)
STATUS  :: MAPPED
```

- ✔️ El género **sí se relaciona** con el grupo aunque el algoritmo nunca lo vio (NMI 0.165 contra 0.001 con los grupos revueltos), pero está lejos de explicarlo por completo.
- ✔️ **Géneros más concentrados** (casi siempre suenan igual): metalcore (89.6 % en G5), minimal-techno (89.4 % en G4), comedy (85.0 % en G2), latino (85.0 % en G3) y reggaeton (84.0 % en G3).
- ✔️ **Géneros más dispersos** (mucha variedad interna): turkish, sad, trip-hop, chill, electronic y british, repartidos en casi todos los grupos.

---

## 🎤 HIP-HOP FOCUS

```text
LABELS  :: hip-hop (NO EXISTE ETIQUETA "rap")
SONGS   :: 991 CANCIONES ÚNICAS (1.1 %)
STATUS  :: PROFILED
```

| Grupo | % de las canciones Hip-Hop | Lift |
|---|:---:|:---:|
| **G3 · alegre + bailable** | **68.4** | **2.23** |
| G2 · hablado + en vivo | 11.9 | 2.19 |
| G5 · enérgico + no acústico | 9.8 | 0.41 |
| G1 · acústico + tranquilo | 9.2 | 0.44 |
| G4 · instrumental + no acústico | 0.7 | 0.06 |
| G0 · suave + instrumental | 0.0 | 0.00 |

- ✔️ **El Hip-Hop de este dataset no se concentra en el grupo "hablado"** sino sobre todo en el **bailable y alegre** (68 %); entre G3 y G2 reúnen el 80 %. Aun así se reparte en 4 grupos, justo la idea del proyecto: **la etiqueta de género junta sonidos distintos**.
- ✔️ **Cómo suena frente al resto:** más bailable (0.74 contra 0.56), más fuerte (-6.0 dB contra -8.5), menos acústico (0.20 contra 0.33) y casi sin contenido instrumental (0.01 contra 0.17); `speechiness` solo sube de 0.087 a 0.130. El 32 % de sus canciones es explícito (contra 8 %).
- ✔️ **Géneros con perfil de audio más cercano:** latino, reggae, reggaeton, funk, latin, dance y dancehall.
- ✔️ **No es "la escena de Estados Unidos":** entre los artistas con más canciones etiquetadas están Jack Harlow, Lizzo, Sidhu Moose Wala, Burna Boy, Don Omar y Anirudh Ravichander. El dataset no trae nacionalidad.

---

## 🔵 LOADED MODULES

```text
PANDAS
NUMPY
SCIKIT-LEARN
SCIPY
PLOTLY
MATPLOTLIB
DATASETS (HUGGING FACE)
```

---

## 🔴 MISSION OBJECTIVES

```text
PRIMARY OBJECTIVES

[01] Revisar el dataset y decidir cómo tratar las canciones repetidas sin perder géneros.
[02] Preparar las variables (limpieza, logaritmos, escalado) y justificar cuáles se usan.
[03] Elegir el número de grupos con inercia, silhouette, Davies-Bouldin y Calinski-Harabasz.
[04] Ajustar K-Means y revisar su estabilidad.
[05] Perfilar y nombrar cada grupo.
[06] Visualizar los grupos con PCA, MDS y t-SNE.
[07] Comparar con clustering jerárquico (dendrograma).
[08] Analizar qué géneros caen en cada grupo, con enfoque en Hip-Hop.
```

---

## ⚙️ ACTIVATION PROTOCOL

```bash
# 1. Dependencias
pip install pandas numpy scikit-learn scipy plotly matplotlib datasets nbformat

# 2. Abrir y ejecutar el notebook
#    (la primera vez descarga el dataset de Hugging Face; requiere internet)
M3_PFinal_music.ipynb
```

```text
ProyectoFinal_M3/
├── M3_PFinal_music.ipynb   ← notebook del proyecto
├── dataset.csv             ← se descarga y guarda solo la primera vez
└── spotify_grupos.csv      ← se genera al final del notebook
```

---

## ⚠️ FINAL PROTOCOL

```text
KNOWN LIMITATIONS

CLUSTER QUALITY :: GLOBAL SILHOUETTE 0.159 (NO NATURAL ISLANDS)
K SELECTION     :: CHOSEN FOR INTERPRETABILITY, NOT OPTIMUM
HIP-HOP LABEL   :: ONLY "hip-hop"; NO "rap"; NOT ONLY US ARTISTS
```

- **Grupos no "naturales":** el silhouette global es bajo y los otros algoritmos coinciden poco con K-Means. Son un resumen útil y estable (ARI 0.995 entre semillas), no fronteras reales entre canciones.
- **Un grupo difuso:** G2 ("hablado + en vivo") tiene el 41 % de sus canciones más cerca de otro grupo; su nombre es solo aproximado (incluye comedia, dancehall y funk).
- **El número de grupos es una decisión:** k = 2 tiene el mejor silhouette pero solo separa lo grueso; las métricas no apuntan a un óptimo claro.
- **Variables de audio estimadas por Spotify:** `speechiness`, `valence`, `acousticness`, etc. no son mediciones exactas.
- **Hip-Hop y Rap:** el dataset solo trae la etiqueta `hip-hop` (no `rap`), y las canciones con esa etiqueta incluyen artistas de distintos países y estilos. Los resultados describen **este conjunto etiquetado**, no la escena estadounidense.
- **Muestras:** silhouette, MDS, t-SNE, dendrograma y las comparaciones con Ward y mezcla gaussiana usan muestras al azar por costo de cómputo; sus valores pueden variar un poco con otra semilla.
- **`popularity` fuera del clustering a propósito:** los grupos describen cómo suena una canción, no su éxito.

---

<div align="center">

```text
      ── CLUSTERING SCAN COMPLETE ──

         Perfiles generados.
```

</div>
