# 🧠 README 4: Deep Learning (DL) — Complete Learning Guide

---

## 🗺️ DL Learning Roadmap (Flowchart)

```
START
  │
  ▼
[Prerequisites]
  ├── Python, NumPy, Pandas
  └── ML basics (regression, classification)
  │
  ▼
[Neural Network Basics]
  ├── Perceptron
  ├── Activation Functions
  └── Backpropagation
  │
  ▼
[Frameworks]
  ├── TensorFlow / Keras
  └── PyTorch
  │
  ▼
[DL Architectures]
  ├── ANN (Feedforward)
  ├── CNN (Images)
  ├── RNN / LSTM (Sequences, Text)
  └── Transformer (Modern NLP)
  │
  ▼
[Advanced Topics]
  ├── Transfer Learning
  ├── Object Detection (YOLO)
  └── Generative Models (GAN, Diffusion)
  │
  ▼
[Projects & Deployment]
END
```

---

## 📚 Stage 1: Neural Network Basics (Week 1–2)

### How a Neuron Works
```
Inputs → [Weighted Sum] → [Activation Function] → Output

   x1 ─┐
   x2 ─┼─→ Σ(w·x + b) → ReLU(z) → output
   x3 ─┘
```

### Activation Functions
| Function | Formula | When to Use |
|----------|---------|-------------|
| ReLU | max(0, x) | Hidden layers (default) |
| Sigmoid | 1/(1+e^-x) | Binary output |
| Softmax | e^x / Σe^x | Multi-class output |
| Tanh | (e^x - e^-x)/(e^x + e^-x) | RNNs |

---

## 📚 Stage 2: Building Neural Networks (Week 3–4)

### Keras (Beginner Friendly)
```python
import tensorflow as tf
from tensorflow import keras

# Build Model
model = keras.Sequential([
    keras.layers.Dense(128, activation="relu", input_shape=(20,)),
    keras.layers.Dropout(0.3),
    keras.layers.Dense(64, activation="relu"),
    keras.layers.Dense(1, activation="sigmoid")  # Binary output
])

# Compile
model.compile(
    optimizer="adam",
    loss="binary_crossentropy",
    metrics=["accuracy"]
)

# Train
history = model.fit(
    X_train, y_train,
    epochs=50,
    batch_size=32,
    validation_split=0.2
)
```

---

## 📚 Stage 3: CNN — Convolutional Neural Networks (Week 5)

### CNN Architecture
```
Input Image (28×28)
    │
    ▼
[Conv Layer] → Extract features (edges, shapes)
    │
    ▼
[Pooling Layer] → Reduce size (Max Pooling)
    │
    ▼
[Flatten] → Convert 2D → 1D
    │
    ▼
[Dense Layer] → Learn patterns
    │
    ▼
Output (10 classes for digits)
```

### CNN Code — MNIST Digits
```python
model = keras.Sequential([
    keras.layers.Conv2D(32, (3,3), activation="relu", input_shape=(28,28,1)),
    keras.layers.MaxPooling2D(2,2),
    keras.layers.Conv2D(64, (3,3), activation="relu"),
    keras.layers.MaxPooling2D(2,2),
    keras.layers.Flatten(),
    keras.layers.Dense(128, activation="relu"),
    keras.layers.Dense(10, activation="softmax")  # 10 digits
])

model.compile(optimizer="adam", loss="sparse_categorical_crossentropy", metrics=["accuracy"])
model.fit(X_train, y_train, epochs=10)
```

---

## 📚 Stage 4: RNN / LSTM — Sequence Data (Week 6)

### When to Use
- Time series prediction
- Text generation
- Sentiment analysis

### LSTM Code — Sentiment Analysis
```python
from tensorflow.keras.layers import LSTM, Embedding

model = keras.Sequential([
    Embedding(10000, 64),          # Vocabulary → Vectors
    LSTM(128, return_sequences=False),
    keras.layers.Dense(1, activation="sigmoid")
])

model.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"])
```

---

## 📚 Stage 5: Transfer Learning (Week 7)

### Concept
```
Pre-trained Model (trained on millions of images)
    │
    ▼
Remove last layer
    │
    ▼
Add your own output layer
    │
    ▼
Train only your new layers (fine-tuning)
→ Saves time, needs less data!
```

### Code with VGG16
```python
base_model = keras.applications.VGG16(weights="imagenet", include_top=False, input_shape=(224,224,3))
base_model.trainable = False  # Freeze pretrained layers

model = keras.Sequential([
    base_model,
    keras.layers.GlobalAveragePooling2D(),
    keras.layers.Dense(5, activation="softmax")  # 5 custom classes
])
```

---

## 🛠️ Projects to Build

1. **Handwritten Digit Classifier** — MNIST + CNN
2. **Cat vs Dog Classifier** — CNN + Transfer Learning
3. **Movie Review Sentiment** — LSTM
4. **Stock Price Forecasting** — LSTM Time Series
5. **Face Mask Detector** — CNN + OpenCV

---

## 📖 Free Resources

- TensorFlow: https://www.tensorflow.org/tutorials
- Fast.ai: https://course.fast.ai
- Papers With Code: https://paperswithcode.com

---

## ✅ Checklist

- [ ] Understand Perceptron and Backpropagation
- [ ] Build ANN for tabular data
- [ ] Build CNN for image classification
- [ ] Build LSTM for text or time series
- [ ] Use Transfer Learning once
- [ ] Deploy a model as web app
