# Olympic Swimming Predictions



## Project Overview
This project aims to predict top times for Olympic swimming events using various machine learning regression algorithms. By analyzing a dataset covering over a century of Olympic swimming history, the project explores patterns and trends in swimming performance to forecast winning times for future events.

This was developed as the final project for CS 5 - Spring 2024.

## A Glance at the Dataset
<img width="1450" height="630" alt="image" src="https://github.com/user-attachments/assets/a069c8eb-d5f0-41ff-96f8-9ba0b8c7d05c" />

## Brief Result Overview
<img width="1333" height="433" alt="image" src="https://github.com/user-attachments/assets/cc10de5b-4cd5-4dd7-96b7-0beeee27770b" />


## Data Description
The dataset `olympic_results_modifiedv4.csv` includes 1,650 historical Olympic swimming results with the following features:
- **Location**: The host city of the Olympic Games.
- **Year**: The year of the Olympic Games.
- **Distance (in meters)**: The distance of the event (50, 100, 200, 400, 800, 1500).
- **Stroke**: The swimming stroke (Freestyle, Backstroke, Breaststroke, Butterfly, Individual Medley, or Medley).
- **Relay?**: A boolean (0 or 1) indicating if the event was a relay.
- **Gender**: Men or Women.
- **Team**: The country/team represented.
- **Athlete**: The name of the athlete(s).
- **Results**: The winning time in seconds.
- **Rank**: The final rank in the event.

## Machine Learning Models
Four regression-based models were implemented and compared:
1. **Linear Regression**: Used as a baseline model for continuous value prediction.
2. **Decision Tree Regression**: Capable of capturing non-linear relationships and interactions.
3. **Random Forest Regression**: An ensemble method that improves accuracy and reduces overfitting by combining multiple decision trees.
4. **Neural Network Regression (MLPRegressor)**: A multi-layer perceptron model used to capture complex non-linear patterns.

## Key Findings
- **Decision Tree and Random Forest** models demonstrated the highest accuracy, with the lowest Squared Loss and Huber Loss values.
- **Linear Regression** performed poorly, suggesting that the relationship between the features and winning times is significantly non-linear.
- **Neural Networks** showed promise in capturing complex patterns but required more extensive hyperparameter tuning.

## Requirements
To run the notebook, you will need Python and the following libraries:
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `plotly`
- `ipywidgets`

## Usage
1. Open the `Jay-Jani-Final.ipynb` notebook in a Jupyter environment.
2. Ensure `olympic_results_modifiedv4.csv` is in the same directory.
3. Run the cells sequentially to train the models and visualize the results.
4. Use the interactive widgets to predict winning times for specific events and years.

## Author
**Jay Jani**
CS 5 - Spring 2024
