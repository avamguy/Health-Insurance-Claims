# Health Insurance Claims Analysis

**Painting a Picture of Healthcare Claims in the United States**

*By Adam Richman, Sarah Buckingham, & Ava Guy*

## Overview

This project provides a comprehensive analysis of health insurance claims trends across the United States from 2015-2023, focusing on claim applications, denials of coverage, and appeals processes across different states, insurers, and time periods. The analysis examines regional variations in healthcare access and insurance practices using data from the Kaiser Family Foundation (KFF).

## Problem Context

Healthcare access and insurance coverage patterns vary significantly across the United States. This analysis investigates:

- Health insurance trends and claim denial patterns across different states and regions
- Variations in coverage denials among different insurance companies
- Temporal trends in claims and denials, particularly around the COVID-19 pandemic
- Regional disparities in internal and external appeals processes

## Data Source

The analysis uses Kaiser Family Foundation (KFF) Transparency Data Working Files spanning 2015-2023:
- **Source**: [KFF Private Insurance Claims Denials and Appeals](https://www.kff.org/private-insurance/issue-brief/claims-denials-and-appeals-in-aca-marketplace-plans/)
- **Format**: Excel workbooks (.xlsx) for each year
- **Time Period**: 2015-2023 (9 years of data)
- **Coverage**: ACA Marketplace insurance plans across US states

## Key Features

### Data Processing
- **Multi-year Integration**: Combines data from 9 Excel workbooks (2015-2023)
- **Column Standardization**: Harmonizes inconsistent naming across years
- **Data Cleaning**: Handles missing values and inconsistent formatting
- **Feature Engineering**: Creates denial rates, regional classifications, and temporal features

### Analysis Components
- **Geographic Analysis**: State-by-state and regional comparisons
- **Temporal Analysis**: Year-over-year trends with focus on COVID-19 impact
- **Issuer Analysis**: Insurance company performance comparisons
- **Statistical Testing**: ANOVA, Tukey HSD, and Chi-square tests for significance

### Visualizations
- **Interactive Maps**: Choropleth maps showing state-level claims and denial rates
- **Time Series**: Claims volume and denial rates over time
- **Regional Comparisons**: Box plots and distribution analyses
- **Issuer Rankings**: Comparative performance across insurance companies
- **Animated Visualizations**: Time-lapse maps showing evolution over years

## Key Variables

| Variable | Description |
|----------|-------------|
| `issuer_claims_received` | Total number of claims received by insurer |
| `claims_denied` | Number of claims denied |
| `claims_denial_rate` | Percentage of claims denied |
| `internal_appeals` | Appeals filed within network |
| `external_appeals` | Appeals filed out-of-network |
| `internal_appeals_overturned` | Successful internal appeals |
| `external_appeals_overturned` | Successful external appeals |
| `state` | US state abbreviation |
| `region` | US Census region classification |
| `year` | Year of data (2015-2023) |

## Major Findings

### Regional Disparities
- **Significant regional differences** in claims and denial patterns
- **Southern states** show consistently higher claim volumes and denial rates
- All statistical comparisons involving the South are significant at 5% level
- Limited significant differences between other regions (Northeast, Midwest, West)

### Temporal Trends
- **Anomalous behavior** observed in 2018 and 2020
- **2020 anomaly** likely related to COVID-19 pandemic impacts
- **2018 anomaly** requires further investigation
- Year and region jointly influence claims denial patterns

### Insurance Issuer Variations
- **Wide variability** in performance across insurance companies
- Significant differences in denial rates, appeals rates, and overturn rates
- Performance patterns vary both within and across regions

### Statistical Significance
- **Regional effects**: Confirmed through ANOVA and Tukey HSD tests
- **Temporal effects**: Year-region interaction significantly affects claims
- **Appeals patterns**: Both internal and external appeals rates vary significantly by region

## Technical Implementation

### Libraries Used
- **Data Processing**: `pandas`, `openpyxl`, `glob`
- **Statistical Analysis**: `scipy.stats`, `statsmodels`
- **Visualization**: `matplotlib`, `seaborn`, `plotly`
- **Geographic**: State mapping and regional classification
- **Machine Learning**: `sklearn` for preprocessing and scaling

### Data Pipeline
1. **Ingestion**: Load multiple Excel files with different sheet structures
2. **Standardization**: Harmonize column names and data types
3. **Integration**: Combine data across years with feature extraction
4. **Cleaning**: Handle missing values and outliers
5. **Analysis**: Statistical testing and visualization generation

## Limitations & Future Work

### Current Limitations
- **Incomplete Coverage**: Not all states reported data every year
- **Missing States**: Some states never reported during the timeframe
- **Population Scaling**: Analysis not adjusted for state population differences
- **Issuer Scaling**: Not adjusted for insurer size or membership

### Recommended Extensions
1. **Complete State Coverage**: Analysis with all 50 states represented
2. **Population Adjustment**: Per-capita analysis for better state comparisons
3. **Issuer Normalization**: Scale by provider count or membership size
4. **Causal Analysis**: Investigate specific factors driving regional differences
5. **Policy Impact**: Analyze effects of specific healthcare policy changes

## File Structure

```
Health-Insurance-Claims/
├── README.md                           # This file
├── Health_Insurance_Claims.ipynb       # Main analysis notebook
└── [Data Files]                        # KFF Excel workbooks (2015-2023)
    ├── 2015-KFF-Transparency-Data-Working-File.xlsx
    ├── 2016-KFF-Transparency-Data-Working-File.xlsx
    ├── ...
    └── 2023-KFF-Transparency-Data-Working-File.xlsx
```

## Usage

1. **Setup**: Ensure all required libraries are installed
2. **Data**: Download KFF Transparency Data Working Files for 2015-2023
3. **Execution**: Run the Jupyter notebook cells sequentially
4. **Exploration**: Interact with the generated visualizations and statistical outputs

## Dependencies

```python
pandas>=1.3.0
matplotlib>=3.3.0
seaborn>=0.11.0
plotly>=5.0.0
scipy>=1.7.0
scikit-learn>=0.24.0
openpyxl>=3.0.0
statsmodels>=0.12.0
numpy>=1.20.0
```

## Contributors

- **Adam Richman** 
- **Sarah Buckingham** 
- **Ava Guy** 

## License

This project is for educational and research purposes. Data source attribution to Kaiser Family Foundation (KFF) is required for any derivative work.

---

*Last Updated: 2024*