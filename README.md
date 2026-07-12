# Digit Recognizer with CNN

CNN image classification project for handwritten digit recognition.

## Why I Built This

Digit recognition is a classic computer vision problem and a good way to practice CNN basics with structured image data.

## Workflow

- loaded pixel data from CSV
- reshaped each row into a 28x28 image
- normalized pixel values
- built and trained a CNN model
- checked validation accuracy and training curves

## Result

The CNN reached about **0.98 validation accuracy**, which made it one of the stronger computer vision projects.

## What I Learned

I learned how tabular pixel data can be converted into image tensors and used in a CNN model. It was a clean bridge between tabular data and deep learning.

## Files

- `digit-recognizer-cnn.ipynb` - project notebook
- `README.md` - project summary
- `requirements.txt` - required Python libraries

## Tools

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Matplotlib

## Possible Improvements

- add more visual prediction examples
- save the trained model
- create a small digit upload app
