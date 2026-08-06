# Machine Learning-Based Optimization of Single Patch & 2×2 MIMO Microstrip Antennas

## Overview

This project focuses on optimizing the performance of **Single Patch** and **2×2 MIMO Microstrip Patch Antennas** using **Machine Learning**. Antenna models are designed and simulated in **Ansys HFSS**, and the generated simulation data is used to train machine learning models capable of predicting and optimizing antenna performance metrics.

The objective is to reduce the time required for antenna design optimization by replacing repeated electromagnetic simulations with predictive machine learning models.

---

## Objectives

- Design and simulate Single Patch and 2×2 MIMO microstrip antennas.
- Generate simulation data using Ansys HFSS.
- Build a dataset from antenna design parameters and simulation results.
- Train machine learning models to predict antenna performance.
- Optimize antenna parameters for improved RF performance.

---

## Features

- Single Patch Antenna Design
- 2×2 MIMO Antenna Design
- HFSS Simulation
- Machine Learning-Based Optimization
- Automated Performance Prediction
- Performance Evaluation and Comparison

---

## Performance Parameters

The project analyzes and predicts:

- Return Loss (S11)
- Gain
- Bandwidth
- VSWR
- Radiation Pattern
- Directivity
- Isolation (for MIMO antenna)
- Envelope Correlation Coefficient (ECC)

---

## Methodology

1. Design antenna models in **Ansys HFSS**.
2. Perform electromagnetic simulations.
3. Export simulation results.
4. Preprocess the generated dataset.
5. Train machine learning models.
6. Evaluate prediction accuracy.
7. Compare predicted and simulated antenna performance.

---

## Technologies Used

- Python
- Ansys HFSS
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Git
- GitHub

---

## Repository Structure

```
├── Dataset/
├── HFSS_Designs/
├── ML_Model/
├── Results/
├── Images/
├── README.md
└── requirements.txt
```

---

## Results

The machine learning model predicts antenna performance using HFSS-generated simulation data, reducing the need for repeated electromagnetic simulations during the optimization process.

Performance comparisons between simulated and predicted values will be included after model evaluation.

---

## Future Improvements

- Hyperparameter optimization
- Deep learning-based prediction models
- Multi-objective optimization
- Automated HFSS-Python workflow
- Support for additional antenna geometries

---

## Team

This project was developed as a team project.

### My Contributions

- Designed antenna models in HFSS
- Generated simulation data
- Developed machine learning pipeline
- Data preprocessing and feature engineering
- Model training and evaluation
- Documentation

---

## License

This project is licensed under the MIT License.
