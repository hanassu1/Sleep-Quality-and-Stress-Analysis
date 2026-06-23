# Sleep Quality and Stress Analysis

A statistical analysis report examining the relationship between sleep quality, sleep duration, lifestyle factors, and stress levels.

This project analyzes a sleep deprivation dataset to understand whether sleep-related behaviors and other personal factors are associated with stress levels.

## Project Overview

The goal of this project is to investigate how sleep quality and related lifestyle variables may affect stress levels.

The analysis focuses on participants from the Middle East and studies several variables, including sleep hours, sleep quality, daytime sleepiness, caffeine intake, BMI, age, cognitive performance, and stress level.

## Research Question

Does sleep quality affect stress levels in the Middle East?

## Dataset

The project uses a sleep deprivation dataset containing 60 participants and 14 variables.

Dataset file:

```text
sleep_deprivation_dataset_detailed.csv
```

The dataset includes variables such as:

- Sleep_Hours
- Sleep_Quality_Score
- Daytime_Sleepiness
- Stroop_Task_Reaction_Time
- N_Back_Accuracy
- Emotion_Regulation_Score
- PVT_Reaction_Time
- Age
- Gender
- BMI
- Caffeine_Intake
- Physical_Activity_Level
- Stress_Level

## Analysis Methods

The project applies several statistical analysis methods:

- Descriptive statistics
- Summary tables
- Sleep quality grouping
- Stress level distribution
- Sleep hours distribution
- Boxplot analysis
- Histogram analysis
- Multiple linear regression
- Reduced regression models
- ANOVA
- F-test

## Key Findings

- Many participants reported short sleep duration, especially between 4 and 5 hours.
- Most participants were categorized as having low sleep quality.
- Stress levels varied widely across participants.
- The gender boxplot showed that stress levels were similar between males and females.
- The full regression model was not statistically significant.
- Removing variables such as Sleep_Hours, Caffeine_Intake, and Age did not significantly reduce model performance.
- The analysis suggests a general pattern where poor sleep quality and short sleep duration may be linked to higher stress, although not all statistical tests were significant.

## Report

The full statistical analysis is available in the PDF report:

```text
sleep_quality_stress_analysis_report.pdf
```

## Project Structure

```text
Sleep-Quality-and-Stress-Analysis/
├── README.md
├── sleep_quality_stress_analysis_report.pdf
└── data/
    └── sleep_deprivation_dataset_detailed.csv
```

## Tools and Techniques

- R
- Descriptive Statistics
- Regression Analysis
- ANOVA
- F-test
- Data Visualization
- Statistical Reporting

## Important Note

This repository contains the final statistical analysis report and dataset.  
No separate analysis code file is included.

## Project Type

Statistical Analysis  
Data Analysis Report  
Health Data Analysis  
Regression and ANOVA Analysis

## Contributors

This project was developed as a group statistical analysis report by:

-Hana Alsalman

-Albandari Alharbi

-Areen Alhudaian

-Jawaan Almusa

-Jinan Alanazi

-Lama Alrashidi
