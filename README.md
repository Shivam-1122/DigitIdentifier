# Handwritten Digit Recognition

A simple handwritten digit recognition project using TensorFlow/Keras and OpenCV. The model is trained on MNIST and predicts digits drawn with the mouse.

## Files

- `digit_identifier.ipynb` – trains and saves the model as `digit_model.keras`.
- `write.ipynb` – opens a drawing window and predicts the drawn digit.

## Requirements

```bash
pip install tensorflow opencv-python numpy scikit-learn
```

## How to Run

1. Run `digit_identifier.ipynb` to train the model.
2. The model is saved as `digit_model.keras`.
3. Run `write.ipynb` to open the drawing window.
4. Draw a digit with the left mouse button and press `Q` to close the window.
5. Run the prediction cells to see the result.

Keep `digit_model.keras` in the same folder as the notebooks.
