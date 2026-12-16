# Wind and Solar Energy Complementarity in France (2022–2024)

## Project Overview

This project investigates the temporal complementarity
between wind and solar electricity generation in France
using half-hourly electricity data from 2022 to 2024.

The study examines whether combining wind and solar generation can reduce renewable electricity production variability, decrease the frequency of low-generation observations, and contribute to electricity demand coverage.

The analysis integrates descriptive statistics,
temporal pattern analysis, correlation and covariance
analysis, sensitivity analysis, and mathematical
portfolio optimization.

Both numerical and analytical optimization methods
are employed to identify the wind–solar generation
mix that minimizes relative production variability.

The project is implemented in Python using a
reproducible Jupyter Notebook and a documented
software environment.

## Research Question

To what extent does the temporal complementarity
between wind and solar electricity generation
reduce production variability in France, and what
combination of wind and solar contributions to mean
generation minimizes this variability over the
2022–2024 study period?
## Research Objectives

The main objective of this study is to evaluate the
potential benefits of combining wind and solar
electricity generation in France.

The specific research objectives are to:

1. Characterize the statistical properties and temporal
   variability of wind and solar electricity generation.

2. Investigate daily, monthly, seasonal, and annual
   generation patterns.

3. Quantify wind–solar complementarity using
   correlation, covariance, and variability metrics.

4. Evaluate the frequency of low-generation periods
   and their sensitivity to different production
   thresholds.

5. Assess the contribution of wind and solar generation
   to electricity demand coverage and residual demand.

6. Develop a mathematical optimization framework
   to identify the wind–solar generation mix that
   minimizes relative production variability.

7. Validate the numerical optimization results using
   an analytical minimum-variance solution.

8. Compare the historical generation mix with the
   optimized wind–solar portfolio.

9. Verify data integrity, temporal completeness,
   and computational reproducibility.
   

## Data Source and Dataset Description

The study uses historical electricity generation
and demand data for metropolitan France covering
the period from January 2022 to December 2024.

The dataset contains half-hourly observations of
wind electricity generation, solar electricity
generation, and total electricity demand.

### Dataset Characteristics

| Characteristic | Description |
|---|---|
| Geographical scope | France |
| Study period | 2022–2024 |
| Start date | 2022-01-01 00:00 |
| End date | 2024-12-31 23:30 |
| Temporal resolution | 30 minutes |
| Time zone | Europe/Paris |
| Expected observations | 52,608 |
| Available observations | 52,602 |
| Missing timestamps | 6 |
| Duplicate timestamps | 0 |
| Temporal completeness | 99.9886% |
| Power unit | MW |
| Energy unit | MWh |

### Main Variables

| Variable | Description | Unit |
|---|---|---|
| datetime | Timezone-aware timestamp | — |
| wind_mw | Wind electricity generation | MW |
| solar_mw | Solar electricity generation | MW |
| demand_mw | Total electricity demand | MW |
| combined_mw | Combined wind and solar generation | MW |
| renewable_share_pct | Wind and solar demand coverage | % |
| residual_demand_mw | Demand remaining after wind and solar generation | MW |
| wind_normalized | Wind generation normalized by its mean | Dimensionless |
| solar_normalized | Solar generation normalized by its mean | Dimensionless |

### Data Quality

The cleaned dataset contains no missing values
in the wind generation, solar generation, or
electricity demand variables.

All six missing timestamps occur during the autumn
daylight-saving time transitions in 2022, 2023,
and 2024.

The dataset achieves a temporal completeness of
99.9886%. No duplicate timestamps remain, and
the observations are chronologically ordered.

The missing intervals were not reconstructed,
and their potential influence on the statistical
results has not been explicitly quantified.

## Methodology

The research follows a quantitative, data-driven
methodology implemented in Python.

The analytical workflow consists of the following
stages.

### 1. Data Preprocessing

- Selection of relevant electricity generation and
  demand variables.
- Conversion of timestamps into timezone-aware
  datetime values.
- Verification of missing values and duplicate
  timestamps.
- Chronological ordering of observations.
- Construction of temporal variables and derived
  electricity generation indicators.

### 2. Exploratory Data Analysis

- Descriptive statistical analysis.
- Examination of generation distributions.
- Analysis of daily, monthly, seasonal, and annual
  generation patterns.
- Comparison of wind, solar, and combined
  electricity generation.

### 3. Wind–Solar Complementarity Analysis

- Pearson correlation analysis.
- Covariance analysis.
- Comparison of standard deviations and
  coefficients of variation.
- Evaluation of the variability reduction associated
  with combining wind and solar generation.

### 4. Low-Generation Analysis

- Identification of low-generation observations
  using thresholds relative to mean production.
- Comparison of wind, solar, and combined
  low-generation frequencies.
- Sensitivity analysis using thresholds ranging
  from 10% to 50% of mean generation.

### 5. Electricity Demand Coverage

- Calculation of wind and solar contributions
  to electricity demand.
- Conversion of half-hourly power observations
  from MW to energy in MWh.
- Annual and seasonal electricity demand
  coverage analysis.
- Calculation and analysis of residual demand.

### 6. Wind–Solar Portfolio Optimization

- Normalization of wind and solar generation
  by their respective historical means.
- Construction of hypothetical generation
  portfolios with different wind and solar weights.
- Numerical minimization of production variance
  using a one-percentage-point grid.
- Derivation of an analytical minimum-variance
  solution.
- Verification of strict convexity and the
  optimal solution.
- Comparison with the historical generation mix.

### 7. Verification and Reproducibility

- Verification of data integrity and temporal
  completeness.
- Validation of numerical and analytical
  optimization results.
- Execution of the notebook from a fresh
  Python kernel.
- Documentation of software versions and
  environment configuration files.

## Key Findings and Results

### Dataset Quality

The final dataset contains 52,602 half-hourly
observations covering the period from January 2022
to December 2024.

Temporal completeness reaches 99.9886%, with only
six missing timestamps associated with autumn
daylight-saving time transitions.

All data integrity and computational
reproducibility checks were successfully passed.

### Wind–Solar Complementarity

The normalized wind and solar generation series
exhibit a negative covariance of -0.204398.

This negative covariance demonstrates temporal
complementarity between the two renewable
electricity sources over the study period.

Combining wind and solar generation reduces
relative production variability compared with
either technology considered individually.

### Production Variability

| Generation Portfolio | Coefficient of Variation |
|---|---:|
| Wind only | 78.62% |
| Solar only | 143.02% |
| Historical wind–solar mix | 63.8095% |
| Numerical optimum | 63.0794% |
| Analytical optimum | 63.0781% |

Solar generation exhibits substantially higher
relative variability than wind generation.

However, combining both technologies produces
a portfolio with lower relative variability
than either individual generation source.

### Optimal Wind–Solar Generation Mix

| Portfolio | Wind (%) | Solar (%) | Variance | CV (%) |
|---|---:|---:|---:|---:|
| Historical | 67.7340 | 32.2660 | 0.407165 | 63.809463 |
| Numerical optimum | 73.0000 | 27.0000 | 0.397901 | 63.079414 |
| Analytical optimum | 73.2299 | 26.7701 | 0.397885 | 63.078127 |

The analytical optimization identifies an optimal
contribution to mean generation of approximately
73.23% wind and 26.77% solar.

The numerical and analytical solutions exhibit
excellent agreement, with a wind weight difference
of only 0.229861 percentage points.

The strictly convex variance function confirms
that the analytical solution represents the
unique global minimum within the feasible interval.

### Improvement Relative to the Historical Mix

| Performance Indicator | Result |
|---|---:|
| Wind contribution adjustment | +5.4959 percentage points |
| Solar contribution adjustment | -5.4959 percentage points |
| Absolute CV reduction | 0.7313 percentage points |
| Relative CV reduction | 1.1461% |
| Relative variance reduction | 2.2791% |

The historical French wind–solar generation mix
was already relatively close to the estimated
minimum-variance portfolio.

Consequently, further optimization produces
a measurable but modest reduction in relative
production variability.

### Overall Interpretation

The results demonstrate that temporal
complementarity between wind and solar generation
can contribute to smoothing renewable electricity
production.

The findings also indicate that the historical
generation mix was already close to the
minimum-variance configuration identified
for the 2022–2024 study period.

These results represent a historical statistical
optimization rather than a comprehensive
electricity system planning recommendation.

The optimized weights describe contributions
to mean generation, not installed capacity shares.

## Scientific and Methodological Limitations

Although this study provides quantitative insights
into wind–solar complementarity in France, several
scientific and methodological limitations must
be acknowledged.

### 1. Limited Historical Period

The analysis covers three years, from 2022 to 2024.

Although this period provides a substantial number
of half-hourly observations, it may not capture
the full range of long-term meteorological
variability and extreme weather conditions.

The results should therefore not be considered
universally representative of future conditions.

### 2. Missing Temporal Observations

Six half-hourly timestamps are missing from the
dataset, corresponding to autumn daylight-saving
time transitions.

Despite the high temporal completeness of
99.9886%, the potential influence of these
missing observations has not been explicitly
quantified.

### 3. National-Level Aggregation

The analysis uses aggregated electricity
generation data for France.

Regional differences in wind resources, solar
irradiance, geographical complementarity and
transmission infrastructure are not explicitly
considered.

Consequently, the results do not identify
optimal geographical locations for renewable
energy installations.

### 4. Historical Generation and Installed Capacity

Historical electricity generation reflects both
meteorological conditions and the installed
generation capacity available during the
study period.

Changes in installed capacity may therefore
influence the observed generation patterns
and statistical relationships.

Normalization by historical mean generation
does not explicitly remove these effects.

### 5. Interpretation of Optimized Weights

The optimized wind and solar weights represent
contributions to mean electricity generation,
rather than installed capacity shares.

Converting these weights into installed capacity
requirements would require additional information,
including technology-specific capacity factors.

### 6. Simplified Optimization Objective

The mathematical optimization minimizes
relative production variability using variance
and the coefficient of variation.

It does not explicitly optimize:

- Electricity generation costs.
- Investment and operational costs.
- Electricity demand matching.
- Energy storage requirements.
- Transmission network constraints.
- Renewable energy curtailment.
- Greenhouse gas emissions.
- Security of electricity supply.

The minimum-variance portfolio is therefore
not necessarily the economically or operationally
optimal electricity generation portfolio.

### 7. Limitations of Variance-Based Analysis

Variance and the coefficient of variation
provide useful measures of overall production
variability.

However, these indicators do not fully
characterize the duration, frequency and
severity of prolonged low-generation events.

A portfolio with lower variance does not
necessarily guarantee greater electricity
supply reliability.

### 8. Statistical Dependence

Correlation and covariance primarily describe
linear statistical relationships.

They may not fully capture nonlinear
dependencies, extreme events or changes
in wind–solar complementarity under
different meteorological conditions.

Negative covariance should not be interpreted
as evidence of a causal relationship.

### 9. Absence of Out-of-Sample Validation

The principal optimization results are derived
from historical observations covering the
2022–2024 study period.

The analytical and numerical agreement verifies
the mathematical consistency of the optimization
but does not establish its predictive performance.

Independent historical periods or future
observations would be required to evaluate
the temporal robustness of the estimated
optimal portfolio.

### 10. Simplified Portfolio Scaling

The optimization assumes that normalized
historical wind and solar generation profiles
can be linearly combined using alternative
portfolio weights.

In practice, changes in renewable generation
capacity, geographical deployment, technology
and electricity system operation may alter
these generation profiles.

### Scope of the Conclusions

The findings should be interpreted as a
historical, statistical and mathematical
assessment of wind–solar complementarity
in France.

The proposed optimization framework provides
a foundation for more comprehensive renewable
energy planning studies but does not replace
detailed techno-economic or electricity
system modelling.
## Repository Structure

The project is organized to support transparency,
maintainability and computational reproducibility.

```text
wind-solar-complementarity/
│
├── data/
│   ├── electricity.csv
│   └── electricity_clean.csv
│
├── src/
│   └── wind_solar_complementarity/
│       └── __init__.py
│
├── analysis.ipynb
├── README.md
├── pyproject.toml
├── uv.lock
└── .python-version
```

### File and Directory Description

| File or Directory | Description |
|---|---|
| `data/` | Directory containing the original and processed electricity datasets. |
| `data/electricity.csv` | Original electricity dataset used as the input for the analysis. |
| `data/electricity_clean.csv` | Cleaned and processed electricity dataset. |
| `src/` | Directory reserved for Python source code and future modular development. |
| `src/wind_solar_complementarity/` | Python package directory associated with the project. |
| `__init__.py` | Python package initialization file. |
| `analysis.ipynb` | Main Jupyter Notebook containing the scientific analysis, mathematical derivations, visualizations, optimization and verification procedures. |
| `README.md` | Project documentation, methodology, principal findings and reproducibility instructions. |
| `pyproject.toml` | Python project configuration and dependency declarations. |
| `uv.lock` | Locked dependency versions supporting reproducible software environments. |
| `.python-version` | Specification of the Python version used by the project. |

### Local Virtual Environment

The project uses a local virtual environment
managed through `uv`.

The `.venv/` directory contains the locally
installed Python environment and dependencies.

This directory is not intended to be included
in the version-controlled repository because
the environment can be reconstructed using
the project configuration and lock files.

### Main Computational Workflow

The primary computational workflow is implemented
in `analysis.ipynb`.

The notebook integrates data preprocessing,
exploratory analysis, statistical calculations,
mathematical optimization, scientific
interpretation and reproducibility verification
within a sequential research workflow.

The source package provides a foundation for
future modularization and extension of the
project.

## Installation and Computational Reproducibility

### Software Requirements

The project was developed and verified using
the following computational environment:

| Component | Version / Details |
|---|---|
| Python | 3.13.7 |
| Operating system | Windows |
| Architecture | AMD64 |
| pandas | 3.1.2 |
| NumPy | 2.5.5 |
| Matplotlib | 3.11.2 |
| Seaborn | 0.13.2 |
| SciPy | 1.18.1 |
| ipykernel | 7.4.0 |
| Environment manager | uv |
| Development environment | Visual Studio Code |
| Computational interface | Jupyter Notebook |

### Environment Configuration

The project uses `uv` for Python environment
and dependency management.

The following configuration files support
computational reproducibility:

- `pyproject.toml`: project configuration
  and dependency declarations.
- `uv.lock`: locked dependency versions.
- `.python-version`: required Python version.

These files allow the computational environment
to be reconstructed without manually installing
each individual Python package.

### Step 1: Install uv

Install `uv` by following the official
installation instructions:

https://docs.astral.sh/uv/getting-started/installation/

### Step 2: Open the Project

Download or clone the project repository.

Open the project directory in Visual Studio Code
and open an integrated terminal.

### Step 3: Reconstruct the Python Environment

Execute the following command from the
project root directory:

```bash
uv sync --locked
```

This command reconstructs the project environment
using the declared dependencies and existing
dependency lock file.

### Step 4: Prepare the Dataset

Ensure that the original electricity dataset
is available at the following relative path:

```text
data/electricity.csv
```

The original dataset is required to reproduce
the complete data preprocessing and analysis
workflow.

### Step 5: Open the Jupyter Notebook

Open the following file in Visual Studio Code:

```text
analysis.ipynb
```

Ensure that the Python and Jupyter extensions
are installed in Visual Studio Code.

Select the Python interpreter associated
with the project's `.venv` environment.

### Step 6: Execute the Complete Analysis

Restart the Jupyter kernel and execute all
notebook cells sequentially using the
Run All command.

This procedure reproduces the data preprocessing,
statistical analysis, visualizations,
mathematical optimization and verification
procedures.

### Expected Reproducibility Results

A successful execution should reproduce
the following principal results within
appropriate numerical tolerances:

| Verification Indicator | Expected Result |
|---|---:|
| Total observations | 52,602 |
| Expected temporal observations | 52,608 |
| Missing timestamps | 6 |
| Duplicate timestamps | 0 |
| Temporal completeness | 99.9886% |
| Historical wind contribution | 67.7340% |
| Historical solar contribution | 32.2660% |
| Historical CV | 63.809463% |
| Numerical optimal wind weight | 73.0000% |
| Analytical optimal wind weight | 73.229861% |
| Analytical optimal solar weight | 26.770139% |
| Analytical minimum variance | 0.397885 |
| Analytical minimum CV | 63.078127% |

### Computational Verification

The notebook was successfully executed from
a fresh Python kernel without execution errors.

The following verification procedures
were successfully completed:

- Observation count verification.
- Data integrity verification.
- Temporal completeness verification.
- Historical portfolio reconstruction.
- Analytical optimal weight verification.
- Analytical minimum CV verification.
- Numerical optimal weight verification.

All implemented computational reproducibility
checks returned True.

### Reproducibility Scope

The successful sequential execution of the
notebook demonstrates computational
reproducibility within the documented
software environment.

Minor numerical or graphical differences
may occur across operating systems,
hardware architectures and software versions.

Independent reproduction on another computer
has not yet been explicitly verified.
## Future Research Directions

The results of this study provide a foundation
for further research into renewable energy
complementarity and electricity system optimization.

Several extensions could improve the scientific
and practical applicability of the proposed
framework.

### 1. Extended Historical Analysis

Future studies could incorporate longer historical
periods to investigate the influence of long-term
meteorological variability, climate trends and
extreme weather events on wind–solar complementarity.

### 2. Regional and Spatial Optimization

Regional electricity generation data could be
used to investigate geographical complementarity
between different renewable energy production sites.

Spatial optimization could help identify
combinations of geographical locations that
reduce overall renewable generation variability.

### 3. Installed Capacity Optimization

Future research could incorporate installed
generation capacity and technology-specific
capacity factors.

This would allow the optimization framework
to investigate optimal installed capacity
proportions rather than contributions to
mean electricity generation.

### 4. Energy Storage Integration

The optimization framework could be extended
to include battery energy storage systems.

Potential research objectives include:

- Optimal storage capacity.
- Battery charging and discharging strategies.
- Reduction of residual demand variability.
- Mitigation of prolonged low-generation events.
- Improved renewable electricity utilization.

### 5. Multi-Objective Optimization

Future studies could consider multiple
optimization objectives simultaneously,
including:

- Minimization of production variability.
- Minimization of electricity generation costs.
- Maximization of electricity demand coverage.
- Minimization of residual demand.
- Minimization of greenhouse gas emissions.
- Improvement of electricity supply reliability.

Multi-objective optimization methods could
identify trade-offs between competing
technical, economic and environmental objectives.

### 6. Machine Learning and Forecasting

Machine learning techniques could be introduced
to forecast wind and solar electricity generation
using historical production and meteorological data.

Potential modelling approaches include:

- Linear regression.
- Random Forest.
- Gradient boosting.
- Artificial neural networks.
- Time-series forecasting models.

Forecasting models could support renewable
energy scheduling and electricity system
decision-making.

### 7. Out-of-Sample Validation

Future research could estimate optimal portfolio
weights using a training period and evaluate
their performance using independent historical
observations.

This would provide a more rigorous assessment
of the temporal robustness and generalizability
of the optimization results.

### 8. Techno-Economic Analysis

The proposed framework could be extended by
incorporating investment costs, operational
costs, electricity market prices and technology
performance indicators.

Such an extension would support a more
comprehensive assessment of renewable energy
investment and electricity system planning.

### 9. Electricity System Flexibility

Future studies could investigate the combined
role of renewable electricity generation,
energy storage, demand-side management,
dispatchable generation and international
electricity exchanges.

This would provide a more comprehensive
understanding of renewable energy integration
within complex electricity systems.
## References and Acknowledgements

### Data Source

The electricity dataset used in this research
corresponds to the national éCO2mix electricity
dataset produced by RTE (Réseau de Transport
d'Électricité) and distributed through Open
Data Réseaux Énergies (ODRÉ).

- **Official dataset title:** Données éCO2mix
  nationales consolidées et définitives.
- **Data producer:** RTE.
- **Data distributor:** ODRÉ.
- **Dataset identifier:** eco2mix-national-cons-def.
- **Data licence:** Licence Ouverte 2.0 (Etalab).
- **Geographical scope:** France, excluding Corsica.
- **Research period:** 2022–2024.
- **Analysis resolution:** 30 minutes.
- **Measurement unit:** MW.
- **Timezone:** Europe/Paris.

Official dataset:

https://opendata.reseaux-energies.fr/explore/dataset/eco2mix-national-cons-def/

Government open-data catalogue:

https://www.data.gouv.fr/datasets/donnees-eco2mix-nationales-consolidees-et-definitives

The original dataset contains electricity
system observations beyond the selected
research period.

The processed dataset was derived through
temporal filtering, variable selection,
data cleaning and the calculation of
additional analytical indicators.

Source attribution: RTE — éCO2mix,
distributed by ODRÉ under Licence Ouverte 2.0.

The processed dataset contains modifications
performed for the purposes of this research.

### Scientific and Theoretical References

The mathematical framework employed in
this study is related to statistical
variance minimization, covariance analysis
and portfolio optimization.

Relevant theoretical references include:

- Markowitz, H. (1952).
  Portfolio Selection.
  The Journal of Finance, 7(1), 77–91.
  https://doi.org/10.2307/2975974

The application of portfolio optimization
principles to renewable electricity
generation provides a mathematical framework
for investigating the benefits of combining
different energy production technologies.

### Computational Tools and Documentation

The following open-source computational
tools were used in the development
of this research project:

- Python:
  https://www.python.org/

- pandas:
  https://pandas.pydata.org/

- NumPy:
  https://numpy.org/

- Matplotlib:
  https://matplotlib.org/

- Seaborn:
  https://seaborn.pydata.org/

- SciPy:
  https://scipy.org/

- Jupyter:
  https://jupyter.org/

- Visual Studio Code:
  https://code.visualstudio.com/

- uv:
  https://docs.astral.sh/uv/

### Acknowledgements

Acknowledgement is extended to the
developers and maintainers of the
open-source scientific computing ecosystem
that made this research possible.

The availability of historical electricity
system data and reproducible computational
tools supports transparent scientific
research in renewable energy systems,
data science and mathematical optimization.

### Academic Context

This project was developed within the
academic context of Data Science and
Complex Systems Engineering.

It integrates statistical analysis,
time-series processing, mathematical
modelling, numerical optimization,
scientific visualization and computational
reproducibility to investigate renewable
energy complementarity in France.

## Installation and Computational Reproducibility
### Dataset Integrity and Version Verification

SHA-256 cryptographic checksums were generated
for the original and processed datasets to
support dataset integrity verification and
computational reproducibility.

| Dataset | File Size |
|---|---:|
| electricity.csv | 81.97 MiB |
| electricity_clean.csv | 6.48 MiB |

#### Original Dataset SHA-256

```text
7577402DDE459F85B8646487C7EEF08E7674EDB55DA7A0FDDF8B3E52B91F6D4
```

#### Processed Dataset SHA-256

```text
C0C22F2994FCF669EFD2A96AC0F019DE36D5F5091C331C85BE1BC9C74AF4EB8A
```

#### Checksum Verification

Windows PowerShell users can independently
calculate the dataset checksums using:

```powershell
Get-FileHash .\data\electricity.csv -Algorithm SHA256
Get-FileHash .\data\electricity_clean.csv -Algorithm SHA256
```

Linux and macOS users can calculate equivalent
checksums using:

```bash
shasum -a 256 data/electricity.csv
shasum -a 256 data/electricity_clean.csv
```

Matching checksums confirm that the verified
files are identical to the recorded dataset
versions at the byte level.

Because the original electricity dataset is
periodically updated, newly downloaded versions
may produce different checksums.

Checksums were recorded on 14 December 2026.

Checksum verification establishes file identity
but does not independently establish data
accuracy, authenticity or redistribution rights.

## Licence

### Research Software

The original research software and computational
implementation developed for this project are
released under the MIT Licence.

See the [LICENSE](LICENSE) file for the complete
licence terms.

### Electricity Dataset

The electricity datasets are not covered by
the MIT software licence.

The identified RTE éCO2mix source dataset is
distributed under the Licence Ouverte 2.0
(Etalab).

The original data provider retains its
applicable rights, and reuse of the electricity
data remains subject to the original dataset
licence and attribution requirements.

The exact provenance of the local dataset
must be confirmed before redistribution.

### Academic Attribution

Researchers using or extending this work
are encouraged to acknowledge the original
project and its author in their academic
publications and derivative research.