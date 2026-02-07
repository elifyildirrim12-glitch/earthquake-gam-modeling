# Statistical Modeling of Earthquake Magnitude Using Generalized Additive Models (GAM)

Earthquakes are complex natural phenomena whose characteristics depend on multiple geological and spatial factors. Understanding the relationships between earthquake magnitude and variables such as depth and geographic location is essential for seismic risk analysis and scientific interpretation.  

This project presents a statistical modeling framework for earthquake magnitudes using Generalized Additive Models (GAM). GAMs provide a flexible approach for capturing nonlinear relationships between predictors and response variables through smooth functions, making them well-suited for seismic data analysis.

The study is conducted using earthquake records and focuses on exploring spatial and depth-dependent patterns, performing exploratory data analysis, and constructing predictive models with cross-validation to assess model performance.

## Objectives
The main objectives of this project are:
- To investigate the effects of earthquake depth and spatial location (latitude and longitude) on earthquake magnitude  
- To model nonlinear relationships using Generalized Additive Models (GAM)  
- To evaluate model performance using cross-validation techniques  

## Methodology
The analysis follows a structured workflow:
1. Data cleaning and preprocessing  
2. Exploratory Data Analysis (EDA)  
3. Construction of GAM models  
4. Model validation using cross-validation  

## Project Structure
- data/ : Raw and processed earthquake datasets  
- code/ : R scripts for data cleaning, EDA, and modeling  
- results/ : Model outputs and visualizations  
- report/ : Final project report  

## Software and Libraries
- R  
- tidyverse  
- mgcv  
- ggplot2  

## Reproducibility
To reproduce the analysis, run the scripts in the following order:

1. code_01_data_cleaning.R  
2. code_02_eda.R  
3. code_03_modeling_cv.R  
4. code_04_final_model_gam.R  

## Outcomes
This project demonstrates the applicability of Generalized Additive Models for modeling earthquake magnitude and highlights the importance of nonlinear modeling approaches in seismological data analysis.

## Author
Elif Yıldırım
