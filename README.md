#  — Death Doesn’t Lie: What WHO Data Tells Us About the World


## 🌍 Overview  
This project delivers a reproducible analysis of mortality across **99 countries**, focusing on age-specific patterns, medical categories, and cross-domain correlations. It integrates data from WHO, World Bank, and UNDP to highlight preventable deaths and systemic disparities in 2020.

## 📊 Scope  
- 👶 Age groups: **5–34** (external causes, self-harm) and **60+** (chronic diseases)  
- 🧬 Cause-level and category-level breakdowns  
- 📈 Time-series trends across top causes  
- 💸 Cross-analysis with **health spending** and **HDI**

## 🛠️ Methodology  
- 🧹 Cleaned and normalized mortality data (`Deaths_per_100k`)  
- 🔗 Mapped ICD-10 codes to readable labels and medical categories  
- 📦 Aggregated deaths by country, year, cause, and category  
- 🚫 Filtered out aggregated codes and undefined entries  
- 🔄 Merged with World Bank health expenditure and HDI scores  
- 🧮 Categorized HDI levels: *Very High*, *High*, *Medium*  
- 📐 Visualized trends, disparities, and correlations with annotations and regression lines

## 📁 Exported Files  
- `cause_deaths_per_100k.csv` — Top causes, normalized and labeled  
- `df_country.csv` — Deaths per country/year, formatted for BI  
- `number_of_country.csv` — Total countries included (**99**)  
- `df_category_old.csv` — Deaths by category (**age 60+**)  
- `df_category_younger.csv` — Deaths by category (**age 5–34**)  
- `Preventable Deaths vs Health Spending_HDI (2020).csv` — Mortality, spending, and HDI combined  

✅ All files use **UTF-8 encoding** and **French-style decimal formatting** (`,`). Ready for Power BI, Tableau, or Canva.

## 🔗 Data Sources  
- 🏥 WHO Mortality Database: https://www.who.int/data/data-collection-tools/who-mortality-database  
- 📚 ICD-10 Cause List: https://platform.who.int/mortality/about/list-of-causes-and-corresponding-icd-10-codes#  
- 🔍 ICD-10 Browser: https://icd.who.int/browse10/2019/en#/I25.1  
- 💰 World Bank Health Expenditure: https://data.worldbank.org/indicator/SH.XPD.CHEX.PP.CD  
- 🌐 HDI (UNDP): https://hdr.undp.org/data-center/human-development-index#/indicies/HDI  
- 📊 HDI (StatBase): https://statbase.org/datasets/indexes-and-ratings/human-development-index/?syear=2020&filter=&sort=  
- 🎨 Presentation: https://www.canva.com/design/DAGy2GFkE6U/3TSmpF8GoPDvh1Z0RPMKDQ/edit?ui=e30

## 💬 Commentary  
Countries with limited health investment often face higher rates of **preventable deaths** — especially among younger populations. This project reveals how disparities in spending and development translate into avoidable loss of life. It calls for urgent investment in **early intervention**, **emergency care**, and **equitable access** to health services.

## 🔁 Reproducibility  
- 🧩 Centralized mapping (`combined_mapping`) with fallback logic  
- 🔢 All numeric outputs rounded and formatted for display  
- 🖍️ Visuals annotated and color-coded for clarity  
- 📤 Exports structured for BI integration 