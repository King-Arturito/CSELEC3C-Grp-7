# Cultivating Change

**Global undernourishment and agricultural structural change, 2001–2023**

Group 7 · 4CSD · CS ELEC 3C Data Visualization · University of Santo Tomas

Arthur Justin Rosmar Evangelista, Cristian Gannaban, and Marian Therese Pineza

This project examines how undernourishment changed across economies and how it relates to agricultural structure, productivity, and income. It focuses on UN Sustainable Development Goal 2, Zero Hunger, and asks whether falling agricultural GDP share consistently accompanies lower undernourishment.

## Interactive dashboards

Open the published workbook and switch between the two dashboard tabs. [Cultivating Change on Tableau Public](https://public.tableau.com/app/profile/arthur.evangelista/viz/CultivatingChange-Group7/PolicyAnalysis?publish=yes)

- **Hunger Overview** helps NGO advocates inspect global and regional trends, the ten highest 2023 rates, and the distribution by income group.
- **Policy Analysis** helps academic researchers compare 2023 indicators, inspect pairwise correlations across 2001–2023 economy averages, and explore matched changes from 2001 to 2023.

## Project files

| File or folder | Contents |
| --- | --- |
| [Packaged Tableau workbook](Cultivating%20Change%20-%20Group%207.twbx) | Two dashboards and their embedded data extracts |
| [Analysis](Analysis/) | [Arable-land notebook](Analysis/arable_hidden_effects.ipynb) with exploratory plots and GDP-adjusted comparisons |
| [Finals Prep flow](Flows/GRP7_Finals_Flow.tflx) | Final data preparation and all nine CSV output steps |
| [Dataset](Dataset/) | Six raw indicator CSVs and the World Bank country metadata CSV |
| [Docs](Docs/) | [Final report and presentation](Docs/Finals/) and [preliminary project documentation](Docs/Prelims/) |
| [Output](Output/) | Cleaned annual data, economy averages, and visualization-ready CSVs |

## Open or reproduce the project

1. Download the repository with its folder structure intact. Open `Cultivating Change - Group 7.twbx` in Tableau Desktop Public Edition or Tableau Desktop. The workbook was saved with Tableau 2026.2.1 and includes the extracts needed to view it locally.
2. To rebuild the prepared datasets, open `Flows/GRP7_Finals_Flow.tflx` in Tableau Prep Builder 2026.2. The packaged flow embeds its inputs. If Prep prompts for a source, select the matching file under `Dataset/`.
3. Update each output step to save a **CSV** to the corresponding path below in your copy of the project folder. In particular, redirect the **Top 10 PoU** output from the original author's Tableau Prep repository to `Output/Finals/Top_10_PoU_2023.csv`. To reproduce the supplied Top 10 column layout, remove the `Ranking pool` helper field after ranking and before export.
4. Run all output steps. Compare the resulting row counts with the table below. To use regenerated data in the workbook, reconnect the corresponding CSV sources and refresh the extracts.

| CSV output | Rows | Purpose |
| --- | ---: | --- |
| `Output/Cleaned_GRP7.csv` | 3,831 | Annual panel of reporting economies from 2001 to 2023 |
| `Output/AVG_Per_Country.csv` | 169 | One row per economy with available-period indicator means |
| `Output/Finals/WDI_Trend.csv` | 184 | Published world series and unweighted regional trend series |
| `Output/Finals/Top_10_PoU_2023.csv` | 10 | Economies with the highest recorded undernourishment rates in 2023 |
| `Output/Finals/Economy_Snapshot_2023.csv` | 165 | 2023 observations for comparing income-group distributions |
| `Output/Finals/Scatter_Pairs_2023.csv` | 803 | Economy–indicator pairs for the comparison scatter, with Pearson coefficients and paired counts |
| `Output/Finals/Correlation_Heatmap.csv` | 21 | Lower-triangle Pearson correlations, including the diagonal, across the six indicator means |
| `Output/Finals/Agriculture_PoU_Changes.csv` | 149 | Matched changes in agriculture's GDP share and undernourishment from 2001 to 2023 |
| `Output/Finals/Agriculture_PoU_Change_Summary.csv` | 6 | Counts by direction of the two endpoint changes |

## Run the arable-land notebook

The notebook uses 2001–2023 economy averages to explore how arable land relates to undernourishment and cereal yield, including comparisons that account for GDP per capita.

1. For a local run, install Jupyter and the notebook's Python dependencies.

   ```bash
   python -m pip install jupyter numpy pandas matplotlib seaborn scipy statsmodels scikit-learn
   ```

2. Open [arable_hidden_effects.ipynb](Analysis/arable_hidden_effects.ipynb) and point `DATA_PATH` in the first code cell to [AVG_Per_Country.csv](Output/AVG_Per_Country.csv). Use `../Output/AVG_Per_Country.csv` if the kernel is running from `Analysis/`, or `Output/AVG_Per_Country.csv` if it is running from the repository root. In Google Colab, upload the CSV to `/content/sample_data/` to use the saved path.
3. Run the cells in order. Section 7 contains the GDP-adjusted plots, and Section 8 reports the regression results.

## Data and interpretation

The inputs are from the World Bank's July 13, 2026 WDI snapshot. The six series cover prevalence of undernourishment (`SN.ITK.DEFC.ZS`), agricultural employment (`SL.AGR.EMPL.ZS`), agricultural value added as a share of GDP (`NV.AGR.TOTL.ZS`), GDP per capita in current US dollars (`NY.GDP.PCAP.CD`), cereal yield (`AG.YLD.CREL.KG`), and arable land as a share of total land area (`AG.LND.ARBL.ZS`). [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)

The analysis retains available observations. Each correlation uses economies with data for both indicators, and the endpoint analysis requires both measures in both years. The published WDI aggregate is used for the World series. Regional lines give equal weight to reporting economies. Undernourishment values recorded at 2.5% are treated as a reporting floor. The results describe patterns and associations across economies.
