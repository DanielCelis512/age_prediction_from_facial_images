# Age Prediction from Facial Images

**Computer Vision | Deep Learning | Transfer Learning | Regression**

## Project Overview

This project explores the use of deep learning to estimate a person's age from facial images.

The task is formulated as a supervised regression problem, using a convolutional neural network based on **ResNet50** and transfer learning to identify visual patterns associated with age.

The project follows an end-to-end machine learning workflow, from data exploration and image preprocessing to model training, fine-tuning and evaluation.

## Objectives

- Explore and validate a dataset of facial images and age labels.
- Analyze the distribution of the target variable.
- Prepare images for deep learning applications.
- Implement a regression model using ResNet50 and transfer learning.
- Evaluate model performance using regression metrics.
- Analyze prediction errors and identify model limitations.

## Methodology

The project follows these main stages:

1. **Data Loading and Validation:** Inspect the metadata, image availability and data integrity.
2. **Exploratory Data Analysis:** Analyze age distributions and visualize sample images.
3. **Data Preparation:** Split the dataset into training, validation and test subsets.
4. **Image Preprocessing:** Resize images to 224 × 224 pixels and apply ResNet50 preprocessing.
5. **Model Development:** Build a regression architecture using pretrained ResNet50.
6. **Model Training:** Train the regression layers and investigate fine-tuning.
7. **Model Evaluation:** Evaluate predictions using MAE, RMSE and R².

## Model Architecture

The project uses ResNet50 pretrained on ImageNet as the convolutional backbone.

The regression architecture includes:

- ResNet50 feature extractor.
- Global Average Pooling.
- Dense layer with 256 neurons and ReLU activation.
- Dropout layer (0.3).
- Linear output layer for continuous age prediction.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Pillow
- Scikit-learn
- TensorFlow / Keras
- ResNet50

## Repository Structure

```text
age-prediction-from-facial-images/
│
├── age_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

The project uses a dataset containing facial images and corresponding age labels.

The original dataset is not included in this repository. It must be obtained separately, and users should comply with its original licensing and usage conditions.

Expected directory structure:

```text
datasets/
└── faces/
    ├── labels.csv
    └── final_files/
        └── [facial images]
```

## Evaluation

Model performance is assessed using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between predicted and actual ages.
- **Root Mean Squared Error (RMSE):** Gives greater weight to larger prediction errors.
- **R²:** Measures the proportion of target variance explained by the model.

Additional analysis examines prediction errors and performance across age groups.

## Limitations and Responsible Use

Age estimation from facial appearance is inherently approximate. Predictions may be affected by image quality, lighting, facial expressions, dataset representation and individual differences.

The model should not be considered a reliable method for identity verification, legal age verification or other high-stakes decisions.

## Author

**José Daniel Celis Lozano**

- GitHub: [DanielCelis512](https://github.com/DanielCelis512)
- LinkedIn: [jose-daniel-celis-lozano](https://www.linkedin.com/in/jose-daniel-celis-lozano/)
