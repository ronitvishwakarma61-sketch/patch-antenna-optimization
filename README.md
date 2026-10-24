# ML-Based Antenna Design Optimization Using HFSS and Machine Learning

## Overview

This project presents a **machine-learning-assisted approach for microstrip patch antenna design and optimization** using electromagnetic simulation data generated in **Ansys HFSS**.

The project combines:

- Ansys HFSS electromagnetic simulation
- Parametric antenna design
- Machine learning
- Surrogate modelling
- Antenna parameter optimization
- S-parameter analysis
- Mutual-coupling analysis
- MIMO antenna investigation
- Python
- Flask-based local web interface

The main objective is to develop a system in which a user provides a **desired resonant frequency**, and the trained machine-learning models predict the antenna geometrical parameters required to obtain a design close to that frequency.

The ML-generated antenna is subsequently validated using **full-wave HFSS simulation**.

---

# Project Objectives

The main objectives of this project are:

1. Design a microstrip patch antenna using Ansys HFSS.
2. Perform parametric variation of the antenna dimensions.
3. Generate a large electromagnetic simulation dataset.
4. Study the relationship between antenna geometry and resonant frequency.
5. Train a machine-learning model to predict resonant frequency.
6. Train an S11 surrogate model to approximate the HFSS response.
7. Develop an optimization method for a user-specified resonant frequency.
8. Predict all variable antenna dimensions required for the optimized design.
9. Validate the ML-generated geometry using HFSS.
10. Investigate the effect of **patch placement and inter-patch spacing on mutual coupling**.
11. Extend the antenna study toward a **2×2 MIMO configuration**.
12. Develop a local web application for easy interaction with the trained models.

---

# Overall Project Workflow

```text
                 ANTENNA DESIGN
                       │
                       ▼
                  ┌─────────┐
                  │   HFSS  │
                  └────┬────┘
                       │
                       ▼
              PARAMETRIC SWEEP
                       │
                       ▼
              HFSS SIMULATION DATA
                       │
                       ▼
              DATA PREPROCESSING
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
     FREQUENCY MODEL        S11 MODEL
             │                   │
             └─────────┬─────────┘
                       ▼
                ML OPTIMIZATION
                       │
                       ▼
             PREDICTED GEOMETRY
                       │
                       ▼
                 HFSS VALIDATION
                       │
                       ▼
              OPTIMIZED ANTENNA
                       │
                       ▼
             MIMO / COUPLING STUDY
                       │
                       ▼
                 FINAL ANALYSIS
```

---

# 1. Single Patch Antenna Design

The initial stage of the project focused on the design and optimization of a **single microstrip patch antenna**.

The antenna uses an **FR4 epoxy substrate** and an inset-fed microstrip configuration.

The antenna geometry was created in HFSS and the relevant geometrical parameters were made variable for the parametric study.

## Variable Parameters

The following six parameters were varied during the optimization:

| Parameter | Description | Unit |
|---|---|---|
| `Feed_L` | Feed line length | mm |
| `Feed_W` | Feed line width | mm |
| `Inset_D` | Inset feed depth | mm |
| `Inset_G` | Inset gap | mm |
| `Patch_L` | Patch length | mm |
| `Patch_W` | Patch width | mm |

These parameters were selected because they influence the impedance matching and resonant behaviour of the patch antenna.

---

# 2. Constant Antenna Parameters

The following parameters were kept constant during the single-patch parametric optimization.

| Parameter | Value | Unit |
|---|---:|---|
| Substrate Length | 60 | mm |
| Substrate Width | 60 | mm |
| Substrate Height | 1.6 | mm |
| Copper Thickness | 0.035 | mm |
| Airbox Height | 25 | mm |
| Airbox Size | 25 | mm |
| Port Height | 10 | mm |

The exact HFSS design files included in this repository should be used as the final reference for the complete antenna geometry and simulation setup.

---

# 3. HFSS Parametric Sweep

The six variable parameters were varied in HFSS to generate different antenna geometries.

For each geometry, an electromagnetic simulation was performed over a frequency range.

The resulting S11 response was recorded for each frequency point.

The resulting dataset was then used as the input for machine-learning model development.

---

# 4. Dataset

The final HFSS-generated dataset contains approximately:

- **155,989 simulation samples**
- **389 unique antenna geometries**
- Frequency range approximately **2.5–4.5 GHz**

Each row represents an HFSS S11 measurement for a particular antenna geometry at a particular frequency.

## Dataset Columns

```text
Feed_L [mm]
Feed_W [mm]
Inset_D [mm]
Inset_G [mm]
Patch_L [mm]
Patch_W [mm]
Freq [GHz]
dB(S(1,1)) []
```

## Example Dataset

| Feed_L (mm) | Feed_W (mm) | Inset_D (mm) | Inset_G (mm) | Patch_L (mm) | Patch_W (mm) | Freq (GHz) | S11 (dB) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20.41 | 2.93 | 6.37 | 1.07 | 20.04 | 25.74 | 3.485 | -36.48 |
| 20.43 | 3.19 | 6.83 | 0.63 | 19.92 | 25.84 | 3.500 | -35.41 |
| 20.76 | 3.06 | 6.54 | 0.68 | 19.80 | 26.56 | 3.510 | -34.81 |
| 20.68 | 3.27 | 6.15 | 0.98 | 19.86 | 26.60 | 3.505 | -33.79 |

---

# 5. Machine Learning Models

Two regression models were developed for the antenna optimization system.

## Model 1 — Resonant Frequency Prediction

The first model predicts the resonant frequency from the six antenna geometry parameters.

### Inputs

```text
Feed_L
Feed_W
Inset_D
Inset_G
Patch_L
Patch_W
```

### Output

```text
Resonant Frequency
```

## Model Performance

| Metric | Result |
|---|---:|
| MAE | 0.07999 GHz |
| RMSE | 0.17599 GHz |
| R² | 0.82452 |

The model achieved an R² of approximately **0.825**, indicating that the model learned a substantial relationship between the antenna geometry and its resonant frequency.

---

# 6. S11 Surrogate Model

The second model acts as a **surrogate model for the HFSS S11 response**.

Instead of running a complete HFSS simulation for every candidate antenna, the trained model provides a rapid approximation of the expected S11 value.

### Inputs

```text
Feed_L
Feed_W
Inset_D
Inset_G
Patch_L
Patch_W
Frequency
```

### Output

```text
S11 (dB)
```

## Model Performance

| Metric | Result |
|---|---:|
| MAE | 0.4208 dB |
| RMSE | 1.2792 dB |
| R² | 0.7691 |

The S11 surrogate model achieved an R² of approximately **0.769**.

The model is therefore useful for rapid candidate evaluation, while HFSS remains the final electromagnetic validation method.

---

# 7. Antenna Optimization

The trained models were combined to create an ML-based antenna optimization workflow.

The user provides a target resonant frequency.

For example:

```text
Target Frequency = 3.5 GHz
```

The optimizer searches through candidate antenna geometries and evaluates them using the trained ML models.

The optimization attempts to find a geometry that:

- Produces a resonant frequency close to the target.
- Provides a strong predicted S11 response.
- Remains within the antenna parameter ranges represented in the training data.

The final output contains the six variable dimensions required to construct the antenna.

---

# 8. 3.5 GHz Optimization Example

A major validation case was performed for a target frequency of:

## 3.5 GHz

The ML optimizer produced the following antenna geometry:

| Parameter | ML Predicted Value |
|---|---:|
| Feed_L | 20.42885 mm |
| Feed_W | 3.19097 mm |
| Inset_D | 6.83440 mm |
| Inset_G | 0.62617 mm |
| Patch_L | 19.89710 mm |
| Patch_W | 25.83903 mm |

The corresponding ML prediction was:

| Parameter | Result |
|---|---:|
| Target Frequency | 3.50000 GHz |
| Predicted Resonance | 3.50002 GHz |
| Frequency Error | 0.00002 GHz |
| Predicted S11 | -27.73490 dB |

---

# 9. HFSS Validation

The ML-generated geometry was then implemented in Ansys HFSS to determine whether the predicted dimensions actually produce the desired electromagnetic response.

The HFSS validation produced:

```text
Resonant Frequency = 3.500 GHz
Minimum S11 = -38.2848 dB
```

## ML vs HFSS

| Parameter | ML Prediction | HFSS Result |
|---|---:|---:|
| Target Frequency | 3.500 GHz | 3.500 GHz |
| Resonant Frequency | 3.50002 GHz | 3.500 GHz |
| Frequency Error | 0.00002 GHz | — |
| S11 | -27.73490 dB | -38.2848 dB |

The predicted resonant frequency was extremely close to the target.

The HFSS simulation also produced a considerably deeper S11 minimum than predicted by the surrogate model.

This highlights an important characteristic of the system:

> **The ML model is used for rapid prediction and optimization, while HFSS is used as the final electromagnetic validation tool.**

---

# 10. Patch Placement and Mutual Coupling Study

In addition to optimizing the single patch antenna, a separate study was performed to investigate the effect of **patch placement and spacing on mutual coupling**.

This study is particularly important for extending the single-patch design toward multi-element and MIMO antenna systems.

Two major patch arrangements were investigated:

- **Face-to-face**
- **Side-by-side**

---

## 10.1 Face-to-Face Configuration

In the face-to-face configuration, the antenna patches were positioned opposite each other.

The distance between the patches was treated as a variable.

A parametric HFSS sweep was performed by changing the inter-patch distance.

For the face-to-face configuration, the distance was swept over the selected design range with:

```text
Start = 2 mm
Stop  = 40 mm
Step  = 0.25 mm
```

The resulting S-parameter responses were analyzed to study the effect of separation on electromagnetic coupling.

---

## 10.2 Side-by-Side Configuration

A side-by-side configuration was also investigated in which the antenna patches were positioned adjacent to each other.

The inter-patch distance was varied and the resulting S-parameter responses were compared.

This allows the influence of the physical arrangement of the patches on coupling and isolation to be studied.

---

# 11. Mutual Coupling Analysis

Mutual coupling between antenna elements was evaluated using the transmission S-parameters.

The analysis included parameters such as:

```text
S12
S13
S14
```

These parameters provide information about the electromagnetic interaction between different antenna elements.

In general, a lower coupling magnitude corresponds to better isolation between the antenna elements.

The study therefore investigates the relationship:

```text
Patch Placement
       ↓
Inter-Patch Distance
       ↓
Electromagnetic Coupling
       ↓
Mutual Coupling / Isolation
```

The results of this study provide a basis for selecting suitable patch arrangements and spacing for the subsequent MIMO design.

---

# 12. 2×2 MIMO Antenna Extension

The project was extended toward a **2×2 MIMO microstrip patch antenna configuration**.

The MIMO study considers the interaction between multiple antenna elements rather than optimizing each patch independently.

The analysis includes:

- S-parameter response
- Return loss
- Mutual coupling
- Inter-element interaction
- Radiation characteristics
- Patch placement
- Inter-element spacing

The MIMO design therefore builds upon the findings from both:

1. Single-patch optimization
2. Mutual-coupling and patch-placement analysis

---

# 13. Radiation Pattern Analysis

Radiation patterns were obtained from HFSS to evaluate the electromagnetic behaviour of the antenna.

The radiation-pattern analysis provides information about:

- Directionality
- Main radiation direction
- Beam characteristics
- Overall radiation behaviour

Radiation patterns are included in the project results and presentation material.

For the MIMO configuration, radiation characteristics were also investigated to evaluate the behaviour of the multi-element antenna system.

---

# 14. Local Web Application

A local web application was developed using **Flask** to provide a user-friendly interface for the ML antenna optimizer.

The application allows the user to enter a target resonant frequency and obtain the predicted antenna dimensions.

### User Input

```text
Target Resonant Frequency
```

### Model Output

```text
Feed_L
Feed_W
Inset_D
Inset_G
Patch_L
Patch_W
Predicted Resonance
Frequency Error
Predicted S11
```

The interface also displays the constant antenna parameters required to construct the complete antenna.

This allows the ML model to be used without directly interacting with the Python training code.

---

# 15. Technology Stack

## Electromagnetic Simulation

- Ansys HFSS
- Parametric modelling
- S-parameter analysis
- Radiation-pattern analysis
- Antenna geometry optimization

## Machine Learning

- Python
- NumPy
- Pandas
- Scikit-learn
- Extra Trees Regression
- Joblib

## Web Application

- Flask
- HTML
- CSS
- JavaScript

## Development

- Python 3.13
- Windows
- Local Flask server

---

# 16. Repository Structure

```text
Antenna-ML-Optimization/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── app.py
├── model_config.json
│
├── models/
│   ├── frequency_model.pkl
│   └── s11_model.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
├── dataset/
│   ├── antenna_dataset.csv
│   └── 500_variations.csv
│
├── HFSS/
│   ├── Single_Patch/
│   └── MIMO_2x2/
│
├── results/
│   ├── single_patch/
│   └── mimo_2x2/
│
├── presentation/
│   └── Antenna_ML_Optimization.pptx
│
└── report/
    └── Antenna_ML_Report.pdf
```

The exact files may vary depending on the final project organization.

---

# 17. Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Enter the project directory:

```bash
cd Antenna-ML-Optimization
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

---

# 18. Running the Web Application

Start the Flask application:

```bash
python app.py
```

The terminal should display:

```text
* Running on http://127.0.0.1:5000
```

Open the following address in a web browser:

```text
http://127.0.0.1:5000
```

The local antenna optimization interface will then be available.

---

# 19. Example Application

For a target frequency of:

```text
3.5 GHz
```

the ML optimizer can produce:

```text
Feed_L  = 20.42885 mm
Feed_W  = 3.19097 mm
Inset_D = 6.83440 mm
Inset_G = 0.62617 mm
Patch_L = 19.89710 mm
Patch_W = 25.83903 mm
```

with a predicted resonance of approximately:

```text
3.50002 GHz
```

The design can then be implemented in HFSS for full-wave validation.

---

# 20. Key Findings

The project produced several important findings.

### Single-Patch Optimization

The machine-learning models were able to learn the relationship between the antenna geometry and its electromagnetic response.

The resonant-frequency model achieved:

```text
R² = 0.82452
```

while the S11 surrogate model achieved:

```text
R² = 0.7691
```

### 3.5 GHz Design

For the 3.5 GHz target, the ML optimizer generated a geometry whose predicted resonant frequency was:

```text
3.50002 GHz
```

The corresponding HFSS validation produced:

```text
3.500 GHz
```

with a minimum S11 of approximately:

```text
-38.28 dB
```

### Mutual Coupling Study

Changing the relative placement and spacing between antenna patches affects the electromagnetic interaction between the elements.

The face-to-face and side-by-side configurations were therefore investigated to understand the influence of inter-patch distance on mutual coupling.

### MIMO Extension

The single-patch optimization and mutual-coupling study provide the foundation for extending the optimization methodology toward 2×2 MIMO antenna systems.

---

# 21. Limitations

The current ML models are trained using the parameter ranges represented in the HFSS-generated dataset.

Therefore:

- Predictions outside the training range may not be reliable.
- ML predictions should be validated using HFSS.
- The S11 model is a surrogate and does not replace full-wave electromagnetic simulation.
- Manufacturing tolerances are not currently included.
- Material-property variations are not explicitly modelled.
- The current optimization focuses primarily on resonant frequency and S11.
- The MIMO optimization requires further development for complete multi-objective optimization.

---

# 22. Future Work

Future improvements include:

- Increasing the HFSS dataset size.
- Improving the inverse-design model.
- Improving S11 prediction accuracy.
- Exploring neural-network-based surrogate models.
- Multi-objective antenna optimization.
- Bandwidth optimization.
- Gain optimization.
- Radiation-efficiency optimization.
- Mutual-coupling minimization.
- Complete MIMO optimization.
- Prediction of multiple S-parameters.
- Automatic HFSS geometry generation.
- Automatic HFSS simulation from the web interface.
- Fabrication of the optimized antenna.
- Experimental VNA measurements.
- Comparison between simulated and measured results.

---

# 23. Reproducibility

The repository contains the major components required to reproduce the ML-based optimization workflow:

1. HFSS antenna designs
2. HFSS-generated datasets
3. Trained machine-learning models
4. ML optimization code
5. Flask web application
6. Simulation results
7. Presentation and documentation

The general workflow is:

```text
Create HFSS Geometry
        ↓
Perform Parametric Sweep
        ↓
Export S-Parameters
        ↓
Prepare Dataset
        ↓
Train ML Models
        ↓
Evaluate Models
        ↓
Run Optimization
        ↓
Generate Antenna Dimensions
        ↓
Implement Dimensions in HFSS
        ↓
Validate Electromagnetic Performance
```

---

# 24. Author

**Ronit Vishwakarma**

Electronics and Communication Engineering  
VIT Chennai

---

# Disclaimer

This project is intended for research, educational, and antenna-design exploration purposes.

Machine-learning predictions are approximations of electromagnetic simulation results. Final antenna performance should be verified using full-wave electromagnetic simulation and, where applicable, experimental measurements.
