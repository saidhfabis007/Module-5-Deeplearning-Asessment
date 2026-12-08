# Diabetes Progression Prediction Using an Artificial Neural Network

## Project Overview

This project is a Deep Learning Module End Assignment that models the progression of diabetes using an Artificial Neural Network (ANN). It uses the Diabetes regression dataset available in the scikit-learn library.

The model studies how ten patient-related measurements influence diabetes progression one year after baseline. This project is intended for educational purposes and is not a clinical diagnostic tool.

## Objective

The main objectives are to:

- Load and preprocess the Diabetes dataset.
- Check and handle missing values.
- Normalize the independent variables.
- Perform exploratory data analysis.
- Build and train a baseline ANN regression model.
- Evaluate the model using suitable regression metrics.
- Improve performance by testing different ANN architectures, activation functions, and learning rates.

## Dataset

The project uses `load_diabetes()` from `sklearn.datasets`.

- Number of observations: 442
- Number of independent variables: 10
- Target: Quantitative measure of diabetes progression one year after baseline
- Separate dataset file required: No

### Features

| Feature | Description |
|---|---|
| `age` | Age |
| `sex` | Sex |
| `bmi` | Body mass index |
| `bp` | Average blood pressure |
| `s1`–`s6` | Six blood-serum measurements |

## Project Workflow

1. Import the required Python libraries.
2. Load the Diabetes dataset from scikit-learn.
3. Inspect the dataset for missing and duplicate values.
4. Perform descriptive analysis and data visualization.
5. Split the data into training, validation, and testing sets.
6. Standardize the features without introducing data leakage.
7. Build and train a baseline ANN using `MLPRegressor`.
8. Compare different ANN architectures and hyperparameters.
9. Select the best model using validation Mean Squared Error.
10. Evaluate the selected model on unseen test data.

## ANN Models

The notebook compares the following configurations:

- One hidden layer with 32 neurons and ReLU activation.
- Two hidden layers with 64 and 32 neurons using ReLU.
- Two hidden layers with 64 and 32 neurons using Tanh.
- Three hidden layers with 128, 64, and 32 neurons using ReLU and a lower learning rate.

The Adam optimizer and early stopping are used during training. The model with the lowest validation MSE is selected for final testing.

## Evaluation Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

Because ANN training results can vary slightly between systems and library versions, run the complete notebook to generate the final metrics for your environment.

## Visualizations

The notebook includes:

- Feature and target distributions
- Correlation heatmap
- Feature-versus-target regression plots
- ANN training-loss curve
- Model performance comparison
- Actual-versus-predicted plot
- Residual plot

## Repository Structure

```text
Diabetes_ANN_Module_End_Assignment/
├── Diabetes_ANN_Module_End_Assignment.ipynb
├── README.md
└── requirements.txt
```

## Installation

Clone the repository and move into the project directory:

```bash
git clone <your-repository-url>
cd Diabetes_ANN_Module_End_Assignment
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Running the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Diabetes_ANN_Module_End_Assignment.ipynb`, select **Run All**, and save the executed notebook before submission.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Conclusion

This project demonstrates an end-to-end ANN regression workflow for diabetes progression modelling. It covers preprocessing, exploratory analysis, model construction, training, evaluation, and systematic performance improvement while keeping the test data separate from model selection.

## Disclaimer

This assignment is for academic and educational purposes only. The model must not be used for medical diagnosis or treatment decisions.

