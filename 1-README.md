# Country Development & Economic Performance Analysis

An interactive Power BI dashboard that compares development and economic indicators across **237 countries in 7 regions**, with a drill-through country profile and a tooltip page. Built as a graduation project for the Digital Egypt Pioneers Initiative (DEPI) data analysis track.

![Executive Overview](images/01-executive-overview.png)

## What the dashboard shows

| Page | Contents |
| --- | --- |
| **Executive Overview** | Five KPI cards (average GDP, average life expectancy, total population, highest-GDP country, lowest-inflation country), top 10 countries by GDP, population share by region, average GDP per capita by region, and a country ranking table that drills from region to country |
| **Health & Education** | GDP per capita vs life expectancy scatter plot, top 5 and bottom 5 countries by life expectancy, birth rate vs death rate by region, infant mortality by development level, country health details table |
| **Economic Performance** | Growth, inflation, exports and trade balance KPIs, economic growth map, exports vs imports by region, average inflation by region, top and bottom 5 by GDP growth, regional comparison table |
| **Country Profile** | Drill-through page: right-click a country to see its ranking, GDP, life expectancy and a Back button |
| **Tooltip** | Hover page for the infant mortality chart: average GDP, total population and infant mortality by development level |

![Health & Education](images/02-health-and-education.png)

![Economic Performance](images/03-economic-performance.png)

Screenshots are frames taken from a walkthrough video of the report.

## Data

Source file: the **Country Data Comparison** dataset, one row per country, **263 rows × 45 columns**, single-year snapshot.

After cleaning in Power Query the model holds **237 countries**, 16 indicators, 4 calculated category columns and a Region table.

- 26 non-country rows removed (the European Union, uninhabited islands and territories)
- 12 country names standardised (e.g. Burma → Myanmar, Swaziland → Eswatini)
- No duplicate rows
- Missing values left empty instead of filled with zero, so averages are not distorted. Share of the 237 countries with no value: GDP 3%, health indicators 5%, exports and imports 6%, inflation 7%, internet users 9%, GDP growth 11%, unemployment 19%
- Development Level is built from GDP per capita: Low below $2,000, Medium to $10,000, High to $25,000, Very High above $25,000
- Region is added from a separate Region Map table (one row per country, related many-to-one on country name)

## Tools

- **Power BI Desktop** for the data model, the report pages, drill-through and tooltip pages, conditional formatting and the Region → Country hierarchy
- **Power Query** for the import, cleaning steps, calculated category columns and the Region Map table
- **DAX** for the measures: `SUM`, `AVERAGE`, `CALCULATE`, `DIVIDE`, `IF`/`SWITCH`, `FILTER`, `RANKX` and `TOPN`, plus calculated columns and colour measures that drive conditional formatting

## Main findings

1. **Income and longevity move together.** Average life expectancy rises from 54.5 years in Low-income countries to 79.3 years in Very High-income countries, a gap of nearly 25 years. The correlation between log GDP per capita and life expectancy is **0.73** (224 countries).
2. **Infant mortality and birth rates fall as countries develop.** Infant deaths per 1,000 live births drop from 76.2 in Low-income countries to 5.5 in Very High-income ones, and the birth rate falls from 35.6 to 11.2. Birth rate and log GDP per capita correlate at **-0.81**.
3. **Africa carries the health gap.** 36 of the 39 countries with life expectancy below 55 years are in Africa, where the regional average is **52.4 years** against **76.5 in Europe**, even though Africa's average GDP growth (5.3%) is above Europe's (4.3%).
4. **Population and output are unevenly distributed.** Asia holds **57% of the world's population and 35% of its GDP**; North America 8% of the population and 26% of GDP; Africa 14% of the population and 4% of GDP. Average GDP per capita is $2,729 in Africa against $21,682 in Europe.
5. **Low inflation goes with longer lives.** The 97 countries with inflation of 3% or less average 71.5 years of life expectancy, against 57.9 years in the 29 countries above 10% (correlation -0.32, so inflation is better read as a marker of economic instability than as a driver of health).

World averages across the countries in the data: life expectancy **67.6 years**, GDP growth **4.8%**, inflation **5.9%**, total population **6.45 billion**.

## Recommendations from the report

1. **Health first** - target the 36 African countries with life expectancy below 55 years with infant-mortality, immunization and primary-care programmes.
2. **Stabilize prices** - support the 29 countries above 10% inflation, 11 of them in Africa, where average life expectancy is 13.6 years below the low-inflation group.
3. **Follow growth** - prioritise the Middle East (8.0%), Asia (6.2%) and South America (6.1%) for investment, and monitor North America's trade deficit of about $645 billion.

## Documentation in this repository

| File | Contents |
| --- | --- |
| `Business-Insights-Report.pdf` | Regional snapshot, five analytical insights, three recommendations and limitations |
| `DAX-Documentation.pdf` | Every measure and calculated column, its formula and where it is used |
| `Data-Cleaning-Documentation.pdf` | The Power Query steps, removed rows, standardised names, missing-value shares and data quality notes |
| `Presentation-Deck.pdf` | The project presentation |

## The .pbix file

The Power BI file is not included in this repository. It is available on request.

## LinkedIn post

[Project post on LinkedIn](https://www.linkedin.com/posts/magdy-ahmed-3936a4373_depi-digitalegyptpioneers-digitalegypt-ugcPost-7537051308751572993-tpKB)
