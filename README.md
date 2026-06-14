# Cardiovascular Disease Exploratory Data Analysis

Exploratory data analysis of 1000 patients with cardiovascular disease and other contributing factors.

## Project Overview

This project analyzes a dataset of 1000 patients to understand the relationships between various health factors and cardiovascular disease. The analysis includes:

- **Data Exploration**: Understanding the structure and distribution of data
- **Statistical Analysis**: Correlations and relationships between variables
- **Visualizations**: Charts and plots to identify patterns
- **Data Insights**: Key findings about risk factors

## Dataset

The dataset contains 100 entries with the following features:

| Column | Description | Type |
|--------|-------------|------|
| age | Patient age | Numeric |
| gender | Patient gender (M/F) | Categorical |
| blood_pressure | Blood pressure reading | Numeric |
| cholesterol | Cholesterol level | Numeric |
| has_diabetes | Diabetes status (Yes/No) | Categorical |
| smoking_status | Smoking status | Categorical |
| chest_pain_type | Type of chest pain | Categorical |
| treatment_type | Treatment received | Categorical |

## Project Structure

```
.
├── README.md                          # This file
├── requirements.txt                   # Project dependencies
├── data/
│   └── cardiovascular_data.csv       # Raw dataset
└── notebooks/
    └── exploratory_analysis.ipynb    # Main analysis notebook
```

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip or conda for package management

### Installation

1. Clone the repository:
```bash
git clone https://github.com/LamarBellard/Cardiovascular-Exploratory-Analysis-.git
cd Cardiovascular-Exploratory-Analysis-
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Start Jupyter:
```bash
jupyter notebook
```

2. Open `notebooks/exploratory_analysis.ipynb`

3. Run the cells to explore the data

## Analysis Sections

The notebook includes:

1. **Data Loading & Inspection**
   - Load CSV file
   - Display basic information
   - Check for missing values

2. **Descriptive Statistics**
   - Summary statistics
   - Distribution analysis
   - Categorical variable counts

3. **Data Visualization**
   - Histograms of numeric features
   - Distribution plots
   - Correlation heatmap
   - Relationships between variables

4. **Exploratory Analysis**
   - Risk factor analysis
   - Comparisons by demographic groups
   - Treatment effectiveness patterns

## Key Findings

*Analysis results will be documented here after running the notebook*

## Tools Used

- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Statistical analysis
- **Jupyter** - Interactive notebooks

## Next Steps

- [ ] Upload cardiovascular dataset (CSV)
- [ ] Run exploratory analysis
- [ ] Document key findings
- [ ] Create visualizations
- [ ] Generate summary report

## Author

Lamar Bellard

## License

This project is open source and available under the MIT License.
