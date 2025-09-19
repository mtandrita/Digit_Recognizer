# ✍️ Digit Recognizer: A Deep Learning Approach
##Project Overview
**This project tackles a classic computer vision problem: classifying handwritten digits from the MNIST dataset. Using a Convolutional Neural Network (CNN) built with TensorFlow and Keras, the goal is to accurately identify digits from 0 to 9. This project showcases the end-to-end machine learning pipeline, from data exploration and preprocessing to model building, training, and making predictions for a Kaggle submission.**

---


## Dataset
The dataset used is the Digit Recognizer competition data from Kaggle. It consists of:

**train.csv:** A set of 42,000 images, each with a corresponding label (the digit it represents). The images are stored as a flattened array of 784 pixel values (28x28 pixels).

**test.csv:** A set of 28,000 images without labels, which are used for making predictions and submitting to the competition.

---

## Methodology
The solution follows a structured machine learning workflow:

Exploratory Data Analysis (EDA) 📊: We started by loading the data, inspecting its structure, and visualizing sample images to confirm the pixel data. We also checked the distribution of the labels to ensure the dataset was balanced.

Data Preprocessing: The raw pixel data was prepared for the model by:

Normalization: Scaling pixel values from the range [0, 255] to [0, 1].

Reshaping: Converting the 1D pixel arrays into a 3D tensor of shape (28, 28, 1), suitable for a CNN.

One-Hot Encoding: Transforming the integer labels into a binary vector format (e.g., 5 becomes [0, 0, 0, 0, 0, 1, 0, 0, 0, 0]).

Model Building: A CNN was chosen due to its effectiveness in recognizing patterns in image data. The model architecture includes:

Multiple Convolutional (Conv2D) layers to extract features.

Max-Pooling (MaxPooling2D) layers to reduce dimensionality.

A Flatten layer to prepare the data for the final classification layers.

Dense layers with a Softmax activation function to output the final digit probabilities.

----

**Training & Prediction:** The model was compiled using the Adam optimizer and categorical_crossentropy loss. After training, it was used to predict the labels for the test set, and the results were formatted for a Kaggle submission.
---
## Key Technologies
**Python:** The core programming language.

**Pandas:** For data manipulation and analysis.

**NumPy:** For numerical operations, especially array reshaping.

**TensorFlow & Keras:** For building and training the deep learning model.

**Matplotlib & Seaborn:** For data visualization.

---

## How to Run the Project
**Clone the repository:**

git clone [https://github.com/mtandrita/Digit_Recognizer/](https://github.com/mtandrita/Digit_Recognizer/)
cd Digit_Recognizer

**Install dependencies:**

pip install pandas numpy tensorflow matplotlib seaborn

**Download the data:**

Go to the Kaggle Digit Recognizer competition page.

Download train.csv and test.csv.

Place these files in your project directory.

Run the Jupyter Notebook or Python script to execute the code.

## Acknowledgments
This project was built using data from the Kaggle Digit Recognizer competition. Special thanks to the Kaggle community for providing a platform and a benchmark problem to practice machine learning skills.
