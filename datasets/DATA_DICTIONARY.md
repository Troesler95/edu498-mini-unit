# Verified Datasets and Data Dictionary

This data dictionary documents every real-world CSV file in the `datasets/` directory for the EDU 498 mini-unit *Whose Story Does the Data Tell? Critical Data Storytelling and Counter-Narratives*. Every file comes from a public academic, governmental, or journalistic repository and loads directly into Python via `pandas`. No synthetic, simulated, or placeholder rows appear in any dataset.

All classroom materials (Dominant-Narrative Cards, starter notebooks, slides, and assessments) rely on the exact filenames and column strings named below. Where an upstream repository differs from an earlier planning draft - specifically the singular filename `occupation.csv` in TidyTuesday 2021-02-16 and the absence of an impervious-surface column in Columbia University's public *Grades of Heat* export - this document records the verified ground truth so that every starter notebook runs without modification.

## Dataset inventory

| Option | File(s) | Rows | Columns | Time Span | Verified Source |
| :--- | :--- | ---: | ---: | :--- | :--- |
| Day 1 Anchor | `datasets/income.csv` | 7 | 7 | 1900 | [TidyTuesday 2021-02-16](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-16) / W.E.B. Du Bois (1900) |
| Day 1 Anchor | `datasets/occupation.csv` | 10 | 3 | 1900 | [TidyTuesday 2021-02-16](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-16) / W.E.B. Du Bois (1900) |
| Day 1 Anchor | `datasets/freed_slaves.csv` | 9 | 3 | 1790-1870 | [TidyTuesday 2021-02-16](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-16) / W.E.B. Du Bois (1900) |
| Option A | `datasets/tcc_ceds_music.csv` | 28,372 | 31 | 1950-2019 | [Moura et al. (2020), Mendeley Data V3](https://doi.org/10.17632/3t9vbwxgr5.3) |
| Option B (Exemplar) | `datasets/rochester_redlining_heat.csv` | 61 | 13 | 1930s HOLC; 2013-2023 Landsat | [Columbia Brown Institute Grades of Heat](https://heat.brown.columbia.edu/) & [Mapping Inequality](https://dsl.richmond.edu/panorama/redlining/) |
| Option C | `datasets/owid_energy_recent.csv` | 7,636 | 13 | 2000-2025 | [Our World in Data Energy Dataset](https://github.com/owid/energy-data) |
| Option D | `datasets/world_happiness_report.csv` | 1,949 | 12 | 2005-2020 | Gallup World Poll / UN SDSN *World Happiness Report* |
| Option E | `datasets/hbcu_all.csv` | 32 | 12 | 1976-2015 | [TidyTuesday 2021-02-02](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-02) / NCES |
| Option E | `datasets/hbcu_black.csv` | 32 | 12 | 1976-2015 | [TidyTuesday 2021-02-02](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-02) / NCES |

## Day 1 shared anchor: W.E.B. Du Bois 1900 data portraits

W.E.B. Du Bois and his Atlanta University research team created hand-drawn sociological plates for the 1900 Paris Exposition Universelle to counter racist pseudo-science that portrayed Black Americans after Emancipation as economically stagnant or lacking social structure (Du Bois, 1900; Muhammad, 2020, 2023). The three CSV files below come from the [TidyTuesday #DuBoisChallenge archive](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-16) without alteration. Note that the canonical upstream filename for the occupation table is singular (`occupation.csv`), and downstream cards and notebooks use that exact path.

### `datasets/income.csv` (7 rows, 7 columns)

Household income brackets and average percentage expenditure across five budget categories for Black families in Atlanta, Georgia. One missing value appears in `Other` (the lowest income bracket had no recorded "Other" expenditure in Du Bois's original plate).

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Class` | string | 0 | Annual family income bracket (e.g., `$100-200`, `$1000 AND OVER`) |
| `Actual Average` | float | 0 | Mean annual household income in 1900 U.S. dollars |
| `Rent` | float | 0 | Percentage of household budget spent on rent |
| `Food` | float | 0 | Percentage of household budget spent on food |
| `Clothes` | float | 0 | Percentage of household budget spent on clothing |
| `Tax` | float | 0 | Percentage of household budget spent on direct taxes |
| `Other` | float | 1 | Percentage of household budget spent on other expenses and savings |

### `datasets/occupation.csv` (10 rows, 3 columns)

Occupational distribution comparing Black and White workers in Georgia in 1890 (0 missing values).

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Group` | string | 0 | Demographic group label from the 1900 plate (`Negroes`, `Whites`) |
| `Occupation` | string | 0 | Broad occupational sector (e.g., Agriculture, Manufacturing, Professions) |
| `Percentage` | float | 0 | Share of that group's workforce employed in the sector |

### `datasets/freed_slaves.csv` (9 rows, 3 columns)

Decennial percentage of enslaved and free Black Americans from 1790 through 1870 (0 missing values).

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Year` | integer | 0 | U.S. Census year (1790 to 1870, by decade) |
| `Slave` | float | 0 | Percentage of Black population held in slavery |
| `Free` | float | 0 | Percentage of Black population legally free |

## Option A: Hip-hop and cross-genre lyrics, 1950-2019

`datasets/tcc_ceds_music.csv` (28,372 rows, 31 columns, 0 missing values) comes from Moura et al. (2020), published under CC BY 4.0 on [Mendeley Data](https://doi.org/10.17632/3t9vbwxgr5.3). The dataset pairs song metadata and lyrics from 1950 to 2019 with continuous topic-modeling scores (0 to 1) and a dominant `topic` label per track.

Two empirical findings in this file give students concrete material for interrogating media moral panics claiming hip-hop is only about crime and violence (Lena, 2006; Rose, 2008). First, sampling bias is severe: hip-hop accounts for only 904 of the 28,372 tracks (3.19%), compared with pop (7,042; 24.82%), country (5,445; 19.19%), blues (4,604; 16.23%), rock (4,034; 14.22%), jazz (3,845; 13.55%), and reggae (2,498; 8.80%). Second, hip-hop's mean `violence` score (0.0959) is the second lowest of all seven genres - lower than rock (0.1809), reggae (0.1440), blues (0.1335), jazz (0.1100), and pop (0.1053), and above only country (0.0742). At the same time, the automated topic model classifies 77.0% of hip-hop songs (696 of 904) as `obscene` (mean score 0.4112), giving students a direct entry point into auditing how NLP lexicons penalize Black Language and vernacular speech (Baker-Bell, 2020; NYS 9-12.CT.2, 9-12.IC.5).

Note that the first column in the raw CSV is an unnamed integer index (`Unnamed: 0` when loaded in `pandas`). Students can ignore it or pass `index_col=0` when calling `pd.read_csv()`.

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Unnamed: 0` | integer | 0 | Original row index exported from the source repository |
| `artist_name` | string | 0 | Recording artist name |
| `track_name` | string | 0 | Song title |
| `release_date` | integer | 0 | Release year (1950 through 2019) |
| `genre` | string | 0 | Genre label (`pop`, `country`, `blues`, `rock`, `jazz`, `reggae`, `hip hop`) |
| `topic` | string | 0 | Highest-scoring automated lyric topic assigned to the track |
| `violence` | float | 0 | Topic-model probability score for violent themes (0 to 1) |
| `obscene` | float | 0 | Topic-model probability score for profanity/obscenity lexicon terms (0 to 1) |
| `world/life` | float | 0 | Topic-model probability score for world, social, and life reflection themes |
| `sadness` | float | 0 | Topic-model probability score for sadness and grief themes |
| `feelings` | float | 0 | Topic-model probability score for emotional expression |
| `romantic` | float | 0 | Topic-model probability score for romantic themes |
| `dating` | float | 0 | Topic-model probability score for dating and relationship themes |
| `family/gospel` | float | 0 | Topic-model probability score for family and gospel themes |

Additional verified columns present in the file for optional student exploration: `lyrics`, `len`, `night/time`, `shake the audience`, `communication`, `music`, `movement/places`, `light/visual perceptions`, `family/spiritual`, `like/girls`, `danceability`, `loudness`, `acousticness`, `instrumentalness`, `valence`, `energy`, and `age`.

## Option B (Teacher exemplar): Rochester redlining and urban heat

`datasets/rochester_redlining_heat.csv` (61 rows, 13 columns, 0 missing values) is the dataset for the teacher exemplar and Option B student projects. It pairs 1930s Home Owners' Loan Corporation (HOLC) neighborhood grades from the University of Richmond's [Mapping Inequality](https://dsl.richmond.edu/panorama/redlining/) archive (Nelson et al., 2023) with a decade of summer (June through August, 2013-2023) USGS Landsat 8 satellite measurements of land surface temperature (LST) and vegetation density (NDVI) processed by Columbia University's Brown Institute for Media Innovation in the [Grades of Heat](https://heat.brown.columbia.edu/) project (building on Hoffman et al., 2020).

### Reproducible spatial and summary join procedure

To ensure every record is authentic and verifiable, `datasets/rochester_redlining_heat.csv` was constructed directly from two public downloads published on `heat.brown.columbia.edu`:

1. Individual HOLC polygon export (`https://heat.brown.columbia.edu/data/holcs.geojson`): Columbia's Brown Institute clipped Mapping Inequality HOLC polygons against U.S. hydrography boundaries to remove water bodies, then computed 2013-2023 June-August Landsat 8 Collection 2 Level 2 surface temperature (`mean_lst`, `min_lst`, `max_lst` in degrees Fahrenheit via NASA ARSET methods), top-of-atmosphere LST (`toa_mean_lst`), and mean Normalized Difference Vegetation Index (`NDVI`) in Google Earth Engine for every HOLC neighborhood nationwide. Filtering this GeoJSON to `city == "Rochester"` and `state == "NY"` yields exactly 61 real HOLC neighborhood polygons (12 Grade A, 16 Grade B, 26 Grade C, and 7 Grade D).
2. Citywide baseline join (`https://heat.brown.columbia.edu/data/stats.csv`): Filtering the dissolved grade-level summary table to `city == "Rochester"` and `state == "NY"` provides the published citywide mean summer LST across all Rochester HOLC land (`mean_city_lst = 98.68524693°F`).
3. Derived fields and schema reconciliation: For each of the 61 polygons, `temp_anomaly_f` was computed deterministically as `mean_summer_temp_f - city_mean_summer_temp_f`, and `holc_label` was mapped to the historical HOLC grade names (`A` = `Best`, `B` = `Still Desirable`, `C` = `Definitely Declining`, `D` = `Hazardous`). Where a historical polygon lacked a printed neighborhood name in the 1930s map metadata, `neighborhood_name` uses `HOLC Zone <holc_id>` rather than inventing a street name. Because Columbia's *Grades of Heat* export does not publish an `impervious_surface_pct` column, that column was intentionally omitted rather than estimated or fabricated; `min_summer_temp_f`, `max_summer_temp_f`, and `toa_mean_temp_f` were retained from the verified source.

### Verified Rochester summary statistics

Across the 61 Rochester polygons, unweighted polygon means and Columbia's area-weighted dissolved grade means show the same monotonic heat-and-canopy gradient:

| HOLC Grade | Label | Polygons (n) | Polygon Mean LST (°F) | Polygon Mean Anomaly (°F) | Polygon Mean NDVI | Dissolved Grade LST (°F) | Dissolved Anomaly (°F) | Dissolved NDVI |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | Best | 12 | 93.22 | -5.46 | 0.343 | 93.24 | -5.45 | 0.347 |
| B | Still Desirable | 16 | 96.70 | -1.99 | 0.316 | 97.10 | -1.58 | 0.313 |
| C | Definitely Declining | 26 | 98.54 | -0.15 | 0.286 | 99.35 | +0.67 | 0.280 |
| D | Hazardous | 7 | 103.24 | +4.56 | 0.239 | 102.97 | +4.28 | 0.243 |

Redlined (Grade D) neighborhoods in Rochester average 10.02°F hotter by polygon mean (and 9.73°F hotter by area-weighted dissolved mean) than Grade A neighborhoods, while vegetation density (NDVI) drops from 0.343 to 0.239.

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `city` | string | 0 | City name (`Rochester`) |
| `state` | string | 0 | State abbreviation (`NY`) |
| `holc_id` | string | 0 | Original 1930s HOLC polygon identifier (e.g., `A1`, `D4`) |
| `neighborhood_name` | string | 0 | Historical neighborhood name from Mapping Inequality (or `HOLC Zone <holc_id>` when unnamed) |
| `holc_grade` | string | 0 | Historical HOLC lending grade (`A`, `B`, `C`, or `D`) |
| `holc_label` | string | 0 | Official 1930s HOLC category (`Best`, `Still Desirable`, `Definitely Declining`, `Hazardous`) |
| `mean_summer_temp_f` | float | 0 | Mean 2013-2023 June-August Landsat 8 land surface temperature (°F, ARSET method) |
| `min_summer_temp_f` | float | 0 | Minimum recorded summer land surface temperature inside the polygon (°F) |
| `max_summer_temp_f` | float | 0 | Maximum recorded summer land surface temperature inside the polygon (°F) |
| `city_mean_summer_temp_f` | float | 0 | Citywide mean summer LST across all Rochester HOLC zones (`98.6852°F`) |
| `temp_anomaly_f` | float | 0 | Polygon deviation from the Rochester citywide mean (`mean_summer_temp_f - city_mean_summer_temp_f`) |
| `toa_mean_temp_f` | float | 0 | Alternative mean summer LST derived via top-of-atmosphere radiance (°F) |
| `ndvi_tree_canopy` | float | 0 | Mean Normalized Difference Vegetation Index (-1 to 1; higher values indicate denser trees and green space) |

## Option C: Global renewable energy leaders

`datasets/owid_energy_recent.csv` (7,636 rows, 13 columns) was extracted directly from the full [Our World in Data Energy Dataset](https://github.com/owid/energy-data) (`owid-energy-data.csv`; Ritchie et al., 2024). To keep notebook load times fast on school devices while preserving full recent trends, the raw file was filtered to years 2000 through 2025 and trimmed to 13 verified columns.

Schema verification confirmed that `2025` is the latest complete year across all eight focus countries specified in the unit plan. In 2025, Paraguay (100.00% renewable, 0.00% fossil), Costa Rica (100.00% renewable, 0.00% fossil), Uruguay (97.82% renewable, 2.18% fossil), Kenya (90.03% renewable, 9.97% fossil), and Brazil (86.60% renewable, 11.28% fossil) all outpace Germany (59.09% renewable, 40.91% fossil), the United Kingdom (51.97% renewable, 35.58% fossil), and the United States (25.64% renewable, 57.00% fossil) in renewable electricity generation share. Missing values in `iso_code` (2,087 rows) reflect regional and income-group aggregates (such as `Africa`, `World`, or `High-income countries`) included in OWID's master file; missing values in `renewables_share_elec` and `gdp` reflect smaller territories or years without reported national grid filings.

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `country` | string | 0 | Country or regional aggregate name |
| `year` | integer | 0 | Calendar year (2000 through 2025) |
| `iso_code` | string | 2,087 | Three-letter ISO country code (blank for multi-country aggregates) |
| `population` | float | 1,790 | Total population |
| `gdp` | float | 3,836 | Gross domestic product (constant international dollars) |
| `renewables_share_elec` | float | 1,309 | Share of electricity generation from all renewable sources (%) |
| `fossil_share_elec` | float | 1,409 | Share of electricity generation from coal, oil, and gas (%) |
| `hydro_share_elec` | float | 1,404 | Share of electricity generation from hydropower (%) |
| `wind_share_elec` | float | 1,535 | Share of electricity generation from wind (%) |
| `solar_share_elec` | float | 1,327 | Share of electricity generation from solar (%) |
| `nuclear_share_elec` | float | 1,478 | Share of electricity generation from nuclear power (%) |
| `low_carbon_share_elec` | float | 1,309 | Share of electricity from renewables plus nuclear (%) |
| `electricity_generation` | float | 1,283 | Total annual electricity generation (terawatt-hours) |

## Option D: World Happiness Report - Latin American joy and social support

`datasets/world_happiness_report.csv` (1,949 rows, 12 columns, spanning 2005 through 2020) combines two official Gallup World Poll / UN Sustainable Development Solutions Network *World Happiness Report* tables: the longitudinal panel table (`world-happiness-report.csv`, which contains `Positive affect` and `Social support` across 16 years) and the 2021 cross-sectional release (`world-happiness-report-2021.csv`, which provides the official `Regional indicator` taxonomy).

### Reproducible regional join and schema check

A left join on exact `Country name` attached `Regional indicator` to 1,886 of the 1,949 panel rows. Sixty-three rows across 17 countries or territories not present in the 2021 cross-section (including Angola, Belize, Bhutan, Central African Republic, Cuba, Djibouti, Guyana, Oman, Qatar, Somalia, Somaliland region, South Sudan, Sudan, and Suriname) remain blank in `Regional indicator` rather than being manually imputed. Students can inspect those missing labels directly when auditing data coverage under NYS 9-12.CT.2.

Across the verified 2005-2020 panel, `Latin America and Caribbean` averages 0.809 on `Positive affect` (daily laughter, enjoyment, and happiness) - second highest among all ten global regions and well ahead of `Western Europe` (0.768) and `East Asia` (0.739) - alongside 0.851 on `Social support`, despite a lower mean `Log GDP per capita` (9.34 vs. 10.77 in Western Europe). All downstream notebooks and Card D use the exact column strings below (including spaces and capitalization).

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Country name` | string | 0 | Country or territory name |
| `Regional indicator` | string | 63 | UN SDSN world region (e.g., `Latin America and Caribbean`, `Western Europe`) |
| `year` | integer | 0 | Survey year (2005 through 2020) |
| `Life Ladder` | float | 0 | Cantril Ladder life-evaluation score (0 to 10 scale) |
| `Log GDP per capita` | float | 36 | Natural log of GDP per capita (purchasing power parity) |
| `Social support` | float | 13 | National share of respondents with relatives or friends they can count on (0 to 1) |
| `Healthy life expectancy at birth` | float | 55 | WHO healthy life expectancy in years |
| `Freedom to make life choices` | float | 32 | National share satisfied with freedom to choose what to do with life (0 to 1) |
| `Generosity` | float | 89 | Residual of regressing charitable donation rate on GDP per capita |
| `Perceptions of corruption` | float | 110 | National share perceiving widespread government or business corruption (0 to 1) |
| `Positive affect` | float | 22 | Average of daily happiness, laughter, and enjoyment indicators (0 to 1) |
| `Negative affect` | float | 16 | Average of daily worry, sadness, and anger indicators (0 to 1) |

## Option E: HBCU vitality and enrollment trends

`datasets/hbcu_all.csv` (32 rows, 12 columns, 0 missing values) and `datasets/hbcu_black.csv` (32 rows, 12 columns, 0 missing values) come from the National Center for Education Statistics (NCES) via [TidyTuesday 2021-02-02](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-02). Both files track longitudinal enrollment at Historically Black Colleges and Universities from 1976 through 2015 (`hbcu_all.csv` covers total enrollment across all students; `hbcu_black.csv` covers Black student enrollment specifically).

Between 1976 and 2015, total HBCU enrollment rose from 222,613 to 293,388 (+31.8%), driven by sustained growth in 4-year institutions (206,676 to 256,379) and women's enrollment (117,944 to 177,563, a +50.5% increase). Among Black students specifically (`hbcu_black.csv`), total enrollment climbed from 190,305 to 228,263, with Black women's enrollment growing from 105,813 to 141,358 (+33.6%).

| Column Name | Type | Missing | Description |
| :--- | :--- | ---: | :--- |
| `Year` | integer | 0 | Academic fall enrollment year (1976 to 2015; selected years early, annual after 1990) |
| `Total enrollment` | integer | 0 | Total fall enrollment across all degree-granting HBCUs |
| `Males` | integer | 0 | Male student enrollment |
| `Females` | integer | 0 | Female student enrollment |
| `4-year` | integer | 0 | Enrollment at 4-year HBCU institutions |
| `2-year` | integer | 0 | Enrollment at 2-year HBCU institutions |
| `Total - Public` | integer | 0 | Total enrollment at public HBCUs |
| `4-year - Public` | integer | 0 | Enrollment at public 4-year HBCUs |
| `2-year - Public` | integer | 0 | Enrollment at public 2-year HBCUs |
| `Total - Private` | integer | 0 | Total enrollment at private HBCUs |
| `4-year - Private` | integer | 0 | Enrollment at private 4-year HBCUs |
| `2-year - Private` | integer | 0 | Enrollment at private 2-year HBCUs |

## References

Baker-Bell, A. (2020). Dismantling anti-black linguistic racism in English language arts classrooms: Toward an anti-racist black language pedagogy. *Theory Into Practice*, 59(1), 8-21. https://doi.org/10.1080/00405841.2019.1665415

Brown Institute for Media Innovation. (2023). *Grades of heat: The thermal legacy of HOLCs* [Data set and interactive map]. Columbia Journalism School. https://heat.brown.columbia.edu/

Du Bois, W. E. B. (1900). *The Georgia Negro: A social study* [Data visualization plates; digitized data via TidyTuesday 2021-02-16]. Library of Congress. https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-16

Helliwell, J. F., Layard, R., Sachs, J. D., De Neve, J.-E., Aknin, L. B., & Wang, S. (Eds.). (2021). *World Happiness Report 2021* [Data set]. Sustainable Development Solutions Network / Gallup World Poll.

Hoffman, J. S., Shandas, V., & Pendleton, N. (2020). The effects of historical housing policies on resident exposure to intra-urban heat: A study of 108 US urban areas. *Climate*, 8(1), 12. https://doi.org/10.3390/cli8010012

Lena, J. C. (2006). Social context and musical content of rap music, 1979-1995. *Social Forces*, 85(1), 479-495. https://doi.org/10.1353/sof.2006.0131

Moura, L., Fontelles, E., Sampaio, V., & França, M. (2020). *Music dataset: Lyrics and metadata from 1950 to 2019* (Version 3) [Data set]. Mendeley Data. https://doi.org/10.17632/3t9vbwxgr5.3

Muhammad, G. (2020). *Cultivating genius: An equity framework for culturally and historically responsive literacy*. Scholastic.

Muhammad, G. (2023). *Unearthing joy: A guide to culturally and historically responsive curriculum and instruction*. Scholastic.

National Center for Education Statistics. (2021). *Historically Black colleges and universities enrollment data* [Data set via TidyTuesday 2021-02-02]. U.S. Department of Education. https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-02-02

Nelson, R. K., Winling, L., Marciano, R., Connolly, N., et al. (2023). *Mapping inequality: Redlining in New Deal America*. Digital Scholarship Lab, University of Richmond. https://dsl.richmond.edu/panorama/redlining/

Ritchie, H., Rosado, P., & Roser, M. (2024). *Energy* [Data set]. Our World in Data. https://github.com/owid/energy-data

Rose, T. (2008). *The hip hop wars: What we talk about when we talk about hip hop - and why it matters*. BasicCivitas Books.
