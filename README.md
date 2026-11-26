# AMD vs Intel: What Drives CPU Market Share?

Regression analysis in Python (pandas, statsmodels) of AMD and Intel financial data from 2012 to 2022. It tests how R&D spend, ROI, operating costs and inflation relate to each company's share of the x86 CPU market.

**Result:** for AMD, R&D spend and ROI together explain about **64%** of the variation in market share. The previous year's R&D is the strongest single predictor tested (R² ≈ 0.60), which fits the idea that R&D pays off with a delay. Once a time trend is added, the relationship is no longer significant, so the evidence points to an association and does not prove cause and effect.

![Market share and R&D trends](images/market_share_and_rd_trends.png)

## Business question

AMD went from about 19% of the x86 CPU market in 2016 to about 37% in 2021, while Intel fell from about 81% to 61%. Which financial factors move with those shifts, and does spending more on R&D actually buy market share?

## Data

- Annual data for **AMD and Intel, 2012–2022** (22 company-years), from Macrotrends and Statista
- Variables: x86 CPU market share, R&D spend, ROI, net profit, operating costs, global inflation
- Stored in [`data/amd_intel_2012_2022.csv`](data/amd_intel_2012_2022.csv)

## Approach

1. **Trend analysis:** plotted market share and R&D over time for both companies
2. **Correlation matrices:** checked which factors move with market share, and which predictors overlap with each other
3. **Simple linear regression:** tested each factor against market share on its own
4. **Multiple regression:** combined R&D and ROI to see how much they explain together
5. **Extension (new in the Python version):**
   - *lagged R&D:* does last year's R&D predict this year's share?
   - *time-trend control:* does R&D still matter once general improvement over time is accounted for?

## Key results (AMD)

| Model | Coefficient | p-value | R² |
|---|---|---|---|
| Share ~ R&D (same year) | +3.63 pp per $1bn | 0.019 | 0.47 |
| Share ~ ROI | +0.19 pp per 1% ROI | 0.021 | 0.47 |
| Share ~ R&D + ROI | 2.49 / 0.13 | 0.086 / 0.092 | **0.64** |
| Share ~ R&D (previous year) | +8.98 pp per $1bn | **0.009** | **0.60** |
| Share ~ R&D + year trend | 3.01 | 0.166 | 0.49 |

*pp = percentage points of market share*

![AMD market share vs R&D](images/amd_share_vs_rd.png)

## What it means

- **AMD:** higher R&D and ROI are clearly associated with higher market share, and lagged R&D fits best. That's consistent with new chip generations taking years to develop.
- **Intel:** relationships are weaker. Intel kept increasing R&D while losing share (negative coefficient, p ≈ 0.08), which suggests its spending wasn't turning into competitive products over this period.
- **Caution:** adding a simple year trend makes R&D insignificant. With only 11 data points per company, the model can't separate "AMD invested more in R&D" from "AMD's position improved over time for other reasons" (product launches, competitor setbacks).

## Limitations

- **Small sample:** 11 annual observations per company
- **Outliers:** AMD's R&D jumped to about $5bn in 2022, the year it acquired Xilinx, so a single point has large influence
- **Overlapping predictors:** Intel's R&D and ROI are strongly negatively correlated (r ≈ -0.74), so their separate effects are hard to isolate
- **Association, not causation**

## Next steps

- Quarterly data to increase the number of observations
- Variables for product launches (e.g. new CPU generations)
- Testing different lag lengths

## Background

This is a Python rebuild of a university group project originally done in Excel (BSc Business Management, Queen Mary University of London). The lag and trend analysis was added in this version.

## Run it yourself

Open `amd_intel_market_share.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter. It loads the data from this repo automatically.

```bash
pip install -r requirements.txt
jupyter notebook amd_intel_market_share.ipynb
```

## Tools

Python · pandas · NumPy · statsmodels · seaborn · matplotlib
