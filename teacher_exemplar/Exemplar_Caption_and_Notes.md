# Teacher Sample Artifact (Option B): Rochester Redlining and Urban Heat

**Target Level:** Realistic 10th-grade "Meets Expectations" exemplar for full marks (two clean, repeatable single-chart blocks rather than advanced multi-panel layout code).  
**Dataset:** `datasets/rochester_redlining_heat.csv` (61 Rochester, NY HOLC polygons)  
**Sources:** [Columbia University Grades of Heat](https://heat.brown.columbia.edu/) (2013-2023 Landsat 8 summer surface temperature and NDVI); [University of Richmond Mapping Inequality: Rochester](https://dsl.richmond.edu/panorama/redlining/map/NY/Rochester); [WXXI News](https://www.wxxinews.org/local-news/2023-03-12/rochester-to-take-part-in-climate-research-focusing-on-underserved-areas).  
**Executable Notebook:** `teacher_exemplar/Exemplar_Notebook.ipynb`  
**Exported 300-DPI Visuals:** `teacher_exemplar/Before_Surface_Rochester_Heat.png`, `teacher_exemplar/After_CounterStory_Heat_Anomaly.png`, and `teacher_exemplar/After_CounterStory_Tree_Canopy.png`

## Bilingual analytical caption

**English (94 words)**  
A single citywide average of 98.7°F makes summer heat in Rochester look the same everywhere. When I grouped all 61 neighborhoods from Rochester's 1930s redlining (HOLC) map in Python, a clear pattern stood out. Historically redlined Grade D neighborhoods average 103.2°F (+4.56°F above the city mean), while Grade A neighborhoods average 93.2°F (-5.46°F below the mean), a 10.0°F difference. My second chart shows part of why: Grade D areas have much less tree cover (NDVI 0.239 vs. 0.343 in Grade A). Past housing policies still affect which Rochester blocks stay cooler or hotter today.

**Español (107 palabras)**  
Un solo promedio de 98.7°F hace que el calor de verano en Rochester parezca igual en toda la ciudad. Al agrupar los 61 barrios del mapa de redlining (HOLC) de los años 1930 en Python, aparece un patrón claro. Los barrios marcados con Grado D promedian 103.2°F (+4.56°F sobre el promedio), mientras que los de Grado A promedian 93.2°F (-5.46°F por debajo), una diferencia de 10.0°F. Mi segunda gráfica muestra parte de la causa: las zonas de Grado D tienen menos árboles (NDVI 0.239 frente a 0.343 en Grado A). Las políticas de vivienda del pasado todavía influyen en qué cuadras de Rochester sufren más calor hoy.

### Methodology and omissions note

- **Python steps and design choices:** I loaded `rochester_redlining_heat.csv` (61 Rochester HOLC zones from Columbia University's *Grades of Heat* and *Mapping Inequality*) and used `df.groupby("holc_grade")` to find the average summer temperature anomaly and tree canopy (NDVI) for Grades A, B, C, and D. I split the counter-story into two simple bar charts with honest baselines (`0°F` city mean and `0.0` NDVI) and used the historic HOLC map colors (green, blue, gold, red) so the hotter redlined neighborhoods stand out right away.
- **What the dataset does not measure:** Each of the 61 HOLC zones counts equally in the averages (12 A, 16 B, 26 C, 7 D), and the public CSV does not include an asphalt or concrete percentage column. Satellite surface temperature also measures roofs and pavement rather than the air temperature inside someone's apartment.
- **Missing voices:** These numbers cannot tell us which families in Rochester's Grade D neighborhoods (like Central Section or South Central) lack air conditioning, pay higher electric bills, or deal with heat-related asthma. Pairing these charts with local WXXI News reporting and resident stories gives a fuller picture.

## Teacher empathy and pacing note

Completing this exemplar at a realistic 10th-grade target level clarified where Python syntax helps student thinking and where unnecessary complexity gets in the way. An earlier multi-panel subplot draft required coordinate math, custom figure spacing, and layered background bands that would intimidate most introductory CS learners and set an unrealistic bar for five 50-minute periods. Splitting the counter-story into two short, repeatable single-chart blocks kept the code directly aligned with the starter notebook (`groupby`, `ax.bar`, `set_title`, and one clear annotation) while still showing both the +10.0°F heat gap and the tree-canopy drop cleanly. Even with simple code, students still juggle three real hurdles: keeping HOLC grades in A-to-D order, understanding what decimal NDVI values mean in plain language, and translating charts into honest methodology notes. That firsthand check reinforces why the unit protects 35-minute daily workshops, pre-wires CSV loading, and evaluates clear evidence-backed reasoning (including bilingual or audio reflections) rather than advanced matplotlib tricks. Finally, in a live classroom rollout, I would pair this mini-unit with a separate dataset reserved exclusively for the teacher exemplar so students who choose the local Rochester Redlining & Urban Heat dataset can explore it fresh without defaulting to the modeled charts.
