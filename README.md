# mki67-breast-cancer-analysis
## MKI67 Expression and Overall Survival in Breast Cancer

An exploratory bioinformatics analysis using public TCGA and GTEx data via GEPIA2.

## Research question
Is MKI67 expression higher in breast tumour samples than in normal breast tissue,
and is higher expression associated with overall survival in breast cancer?

## Background
MKI67 encodes Ki-67, a protein used as a marker of cell proliferation.

## Data and tools
- **Platform:** GEPIA2 (http://gepia2.cancer-pku.cn/)
- **Data:** TCGA-BRCA (tumour), GTEx (normal)
- **Access date:** [DD Month YYYY]
- **Other tools:** PubMed, [Google Sheets / LibreOffice Calc], [Zotero]

## Methods summary
1. Compared MKI67 expression in BRCA tumour vs normal samples (GEPIA2 box plot, default settings).
2. Ran overall survival analysis for MKI67 in BRCA (cut-off: [method], groups: [high/low]).
Full settings are in `docs/analysis_settings.md`.

## Key results
| Analysis | Result |
|---|---|
| Tumour vs normal expression | [direction, p-value] |
| Overall survival (high vs low) | [HR, 95% CI, log-rank p] |

![Expression](figures/fig1_MKI67_expression_boxplot.png)
![Survival](figures/fig2_MKI67_overall_survival.png)

## Conclusion
[Paste your cautious conclusion here]

## Limitations
- Previously collected data; no original measurements.
- TCGA and GTEx samples may differ in collection and processing.
- Survival split depends on the platform's cut-off method.
- Kaplan-Meier analysis does not adjust for age, stage, subtype or treatment.
- Association does not demonstrate causation.

## Full report
See [`report/MKI67_mini_report.pdf`](report/MKI67_mini_report.pdf).

## Disclaimer
Educational use only. Not medical advice or a clinical test.

## License
[MIT / CC BY 4.0]; see LICENSE.
