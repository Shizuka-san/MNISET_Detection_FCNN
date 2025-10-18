# MNISET_Detection_FCNN
This project trains an Artificial Neural Network (ANN) to recognize handwritten digits from the MNIST dataset. It’s an example of supervised Machine Learning using TensorFlow and Keras.

--Code Description

Data Loading
The MNIST dataset is imported from tensorflow.keras.datasets.
It contains 60,000 training images and 10,000 test images, each representing a digit (0–9) in 28×28 pixels.

Visualization
The code displays several sample images from the test set to show the original handwritten digits.

Data Preprocessing

Each image is flattened into a 784-dimensional vector (28×28).

Pixel values are normalized between 0 and 1.

Labels (0–9) are converted to one-hot encoded vectors (10 binary positions).

Model Creation
The model is a Sequential Neural Network made of:

Two hidden layers with 128 neurons each and ReLU activation

One output layer with 10 neurons and Softmax activation

Compilation & Training

Loss function: categorical_crossentropy

Optimizer: SGD (Stochastic Gradient Descent)

Metric: accuracy
The model is trained for 5 epochs with a batch size of 200.

Evaluation
After training, the code:

Measures training time

Predicts the digits from the test set

Calculates the model accuracy

Prediction Visualization
The program displays several test images with the predicted digit shown below each one.

--Technologies Used

Python 3

TensorFlow / Keras

NumPy

Matplotlib

Scikit-learn

--Expected Results

The model typically reaches around 92–95% accuracy after a few epochs, depending on the chosen parameters.
