# Week 03 - Deep Learning Lab

## Program 3: Handwritten Digit Classification using CNN (`program_3.ipynb`)

### Aim
To build and train a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify handwritten digits from the MNIST dataset.

### Dataset
The MNIST dataset from `keras.datasets.mnist` was used.

- Input shape: 28 x 28 grayscale images reshaped to `(28, 28, 1)`
- Classes: 10 digit classes (`0`–`9`)
- Preprocessing: Pixel values normalized by dividing by `255.0`

### Model
A `keras.Sequential` CNN with the following layers:

- `Conv2D(32, (3, 3), activation='relu', input_shape=(28, 28, 1))`
- `MaxPooling2D((2, 2))`
- `Conv2D(64, (3, 3), activation='relu')`
- `MaxPooling2D((2, 2))`
- `Conv2D(64, (3, 3), activation='relu')`
- `Flatten()`
- `Dense(64, activation='relu')`
- `Dense(10, activation='softmax')`

Training configuration:

- Optimizer: `adam`
- Loss function: `sparse_categorical_crossentropy`
- Metrics: `accuracy`
- Epochs: `5`

### Evaluation & Output
- Evaluates the trained model on `(x_test, y_test)` and prints `Test Accuracy`.
- Predicts the digit for the first test sample (`x_test[:1]`) using `argmax` and compares the predicted digit against the actual label (`y_test[0]`).
