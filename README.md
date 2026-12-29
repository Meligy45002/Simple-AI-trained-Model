# Simple AI-Trained Model — learning y = x + 2

**My first neural-network exercise in Keras: train a small multilayer perceptron to approximate the function `y = x + 2`.**

[Project page](https://meligy45002.github.io/Simple-AI-trained-Model/) · [Notebook](Task%201%20by%20Ahmed%20Mohamed%20Ezzat.ipynb)

## What the notebook does

1. **Create the data** — `x = np.arange(1, 1001)` and `y = x + 2` (1,000 input/target pairs).
2. **Build the network** — a `tf.keras.Sequential` model:

   | Layer | Units | Notes |
   | --- | --- | --- |
   | Dense | 1 | `input_shape=(1,)`, linear — the single input value |
   | Dense | 10 | hidden layer |
   | Dense | 10 | hidden layer |
   | Dense | 1 | linear output |

3. **Compile & train** — Adam optimiser, mean-squared-error loss, `model.fit(x, y, epochs=200)`.
4. **Predict** — `model.predict(np.array([500]))` returns **501.99**, against the true value of 502.

## Why this is a learning exercise

With 1,000 clean points, no noise, no train/test split and a single feature, the network is memorising a straight line rather than solving a real regression problem. It was written to practise the Keras workflow — data, `Sequential` model, `compile`, `fit`, `predict` — not to demonstrate a practical application.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "Task 1 by Ahmed Mohamed Ezzat.ipynb"
```

## Tech stack

`Python` · `TensorFlow / Keras` · `NumPy` · Jupyter

## License

[MIT](LICENSE)
