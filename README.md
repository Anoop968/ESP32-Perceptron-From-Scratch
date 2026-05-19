# ESP32-Perceptron-From-Scratch
A lightweight, optimized Perceptron machine learning model built from scratch in C++ and deployed on an ESP32 for Edge AI/TinyML applications.
# ESP32-Perceptron-From-Scratch 🧠🔋

A lightweight, optimized implementation of a single-layer Perceptron machine learning model built completely from scratch in C++ and deployed on an ESP32 microcontroller using the Wokwi simulator. 

This project demonstrates the fundamentals of **TinyML (Edge AI)** by training a neural node to learn logical gates directly in the device's hardware memory without relying on heavy external frameworks or cloud APIs.

---

## 🚀 The Embedded Challenge & Optimizations

Running iterative training algorithms on constrained edge hardware like the ESP32 introduces unique challenges, such as tight clock cycles and the hardware **Watchdog Timer (WDT)**. This implementation optimizes standard ML code for embedded deployment through:

* **Loop Reduction (4x to 2x):** Streamlined standard training logic from 4 deeply nested loops (Epochs, Samples, Features, Targets) down to just **2 clean loops** (Epochs and Samples) by manually expanding the feature math.
* **WDT Safety:** Integrated strategic background processing management (`delay()` / `yield()`) to allow the ESP32 to handle internal operating system tasks during heavy training phases, preventing hardware crashes.
* **Single-Execution Training:** Placed the iterative training sequence entirely inside `setup()` to compute weights and biases exactly once. This leaves `loop()` open for efficient, lightweight live inference.

---

## 📐 Mathematical Architecture

The neuron calculates a continuous linear score ($z$) based on its input features, corresponding weights, and an adjusting bias factor:

$$z = (x_1 \cdot w_1) + (x_2 \cdot w_2) + b$$



It then passes this score through a discrete **Step Activation Function** implemented via an efficient ternary conditional operator to produce a binary decision ($0$ or $1$):

```cpp
int y_predicted = (z >= 0) ? 1 : 0;
# ESP32-Perceptron-From-Scratch 🧠🔋

A lightweight, optimized implementation of a single-layer Perceptron machine learning model built completely from scratch in C++ and deployed on an ESP32 microcontroller using the Wokwi simulator. 

This project demonstrates the fundamentals of **TinyML (Edge AI)** by training a neural node to learn logical gates directly in the device's hardware memory without relying on heavy external frameworks or cloud APIs.

---

## 🚀 The Embedded Challenge & Optimizations

Running iterative training algorithms on constrained edge hardware like the ESP32 introduces unique challenges, such as tight clock cycles and the hardware **Watchdog Timer (WDT)**. This implementation optimizes standard ML code for embedded deployment through:

* **Loop Reduction (4x to 2x):** Streamlined standard training logic from 4 deeply nested loops (Epochs, Samples, Features, Targets) down to just **2 clean loops** (Epochs and Samples) by manually expanding the feature math.
* **WDT Safety:** Integrated strategic background processing management (`delay()` / `yield()`) to allow the ESP32 to handle internal operating system tasks during heavy training phases, preventing hardware crashes.
* **Single-Execution Training:** Placed the iterative training sequence entirely inside `setup()` to compute weights and biases exactly once. This leaves `loop()` open for efficient, lightweight live inference.

---

## 📐 Mathematical Architecture

The neuron calculates a continuous linear score ($z$) based on its input features, corresponding weights, and an adjusting bias factor:

$$z = (x_1 \cdot w_1) + (x_2 \cdot w_2) + b$$

It then passes this score through a discrete **Step Activation Function** implemented via an efficient ternary conditional operator to produce a binary decision ($0$ or $1$):

```cpp
int y_predicted = (z >= 0) ? 1 : 0;
int x[4][2] = {{0,0}, {0,1}, {1,0}, {1,1}};
int y[4] = {0, 0, 0, 1}; // AND Gate Truth Table

float bias = 0.0;
float weights[2] = {0.0, 0.0};
float learningRate = 0.1; 
int epochs = 10;
Starting:
Training Completed!
Final Weight 0: 0.20
Final Weight 1: 0.10
Final Bias: -0.20
🔮 Future Roadmap
[ ] Convert the architecture to a Multi-Layer Perceptron (MLP) to solve non-linear problems like the XOR gate.

[ ] Interface live analog pins (e.g., soil moisture and temperature sensors) to control physical relays using the trained model parameters.
