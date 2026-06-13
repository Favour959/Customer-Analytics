# Customer Analytics Project

## Overview
This project explores a dataset of data science trainees to understand the factors that influence whether a person is likely to look for a new job. It also focuses on improving dataset efficiency through memory optimization techniques. It improves on the project work on categorical data project on datacamp

The goal is to combine data exploration, visualization, and data type optimization to build a cleaner and more efficient dataset for future machine learning tasks.

## Objectives
- Explore relationships between features and job change behavior
- Identify key factors influencing job mobility
- Optimize dataset memory usage for efficient processing
- Apply proper data type conversions (category, int, float, boolean)
- Visualize insights using simple but effective charts

## Dataset Description
The dataset contains anonymized information about data science trainees:

- student_id: Unique identifier
- city: City of the student
- city_development_index: Development level of the city (0–1 scale)
- gender: Gender of the student
- relevant_experience: Whether the student has relevant experience
- enrolled_university: University enrollment status
- education_level: Highest education level
- major_discipline: Field of study
- experience: Years of experience
- company_size: Size of current company
- company_type: Type of company
- last_new_job: Time since last job change
- training_hours: Hours spent in training
- job_change: Target variable (whether looking for a new job)

## Memory Optimization
To improve efficiency, the following transformations were applied:

- Converted categorical columns to category dtype
- Converted boolean features to bool / int where needed
- Reduced numeric precision where appropriate 
- Compared memory usage before and after optimization

## Exploratory Data Analysis
The following relationships were explored:

- Experience vs job change
- City development index vs job change
- Education level vs job change
- Company type vs job change
- Enrollment vs job change

## Results
- Significant reduction in dataset memory usage after optimization
- Clear patterns identified between some features and job change behavior

## Future Work
- Build a machine learning model to predict job change
- Perform feature importance analysis
- Handling more data cleaning
- nExplore interaction effects between features

## Tools Used
- Jupyter Notebook
- Python
- Pandas
- Matplotlib

## Conclusion
This project demonstrates how data exploration and memory optimization can be combined to prepare a large dataset for further analysis while extracting meaningful business insights about job mobility behavior.