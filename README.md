


## Project Overview

- **Objective:** Predict  final grades (G3) based on demographic, academic, and social features.
    
- **Dataset:** Student Performance Data (student-mat.csv) with attributes like study time, failures, absences, and previous grades.
    
- **Approach:**
    
    - Data pre-processing including encoding categorical variables and feature scaling.
        
    - Train-test split of the dataset.
        
    - Define a custom PyTorch Dataset and DataLoader for batch processing.
        
    - Build a feedforward neural network with 3 layers.
        
    - Train the model with Mean Squared Error loss and Adam optimizer.
        
    - Evaluate using Mean Absolute Error (MAE) and R² score.
        
    - Visualize training loss and compare actual vs predicted grades.



## Features

- Data Loading and pre-processing carried out
- used a custom PyTorch Dataset Class
- Made a Neural Network with ReLU activations and multiple layers
- Training loop with batch gradient descent
- Evaluated Model and visualised the predictions
- Plotted training loss and target variable distribution

## Usage

Install the following dependencies first by running the following:

pip install pandas numpy scikit-learn torch matplotlib

- download the student-mat.csv dataset 
- Then the notebook can be ran


## Results
- I trained the model for 150 epochs with a learning rate of 0.001
- The evaluation metrics I used were : MAE and R^2
- I then visualised: Actual vs Predicted grades scatter plot , Training Loss curve over the 150 epochs and Distribution of target variable in train and test sets

## References

- Dataset source: UCI Machine Learning Repository - Student Performance Data
    
- PyTorch documentation: https://pytorch.org/docs/stable/index.html
    
- Scikit-learn documentation: https://scikit-learn.org/stable/
