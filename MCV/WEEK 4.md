# 🧾 WEEK 4 – SUPER MASTER NOTES (FINAL)

# 🔥 PART 1: CNN MECHANICS

## 🔹 Multi-Channel Convolution

### Formula

$$
y_{ij} =
\sum_{m=0}^{k_1-1} \sum_{n=0}^{k_2-1} \sum_{c=1}^{C}
x(i-m, j-n, c) \cdot h(m,n,c)
$$

### Key Points

- Convolution operates on:
  - Spatial dimensions (height, width)
  - Depth (channels)

- Filter size:
$$
k_1 \times k_2 \times C
$$

### Important

- RGB image → ( C = 3 )
- Output depth = number of filters ( K )


## 🔹 Parameter Sharing

- Same filter used across all locations
- Reduces parameters drastically


## 🔹 Local Connectivity

- Each neuron sees only local region
- Reduces computation


## 🔹 CNN Block
- Convolution → ReLU → Pooling


## 🔹 ReLU

- Introduces non-linearity
- Avoids vanishing gradient
- Fast computation


## 🔹 Pooling

### Types:

- Max pooling → picks maximum
- Average pooling → average

### Properties:

- No learnable parameters
- Reduces spatial size


## 🔹 Stride

- Step size of filter
- Larger stride → smaller output


## 🔹 Padding

- Adds zeros to preserve size


## 🔹 Output Size Formula

$$
W_2 = \frac{W_1 - F + 2P}{S} + 1
$$

$$
H_2 = \frac{H_1 - F + 2P}{S} + 1
$$

$$
D_2 = K
$$


## 🔹 Parameters in CNN

$$
F \times F \times D_1 \times K + K
$$


# 🔥 PART 2: CNN ARCHITECTURES

## 🔹 AlexNet

- First successful deep CNN (2012)
- Input: (227 \times 227 \times 3)

### Key Features:

- ReLU activation
- Dropout
- Data augmentation

### Key Insight

FC layers dominate parameters (~57M out of 60M)


## 🔹 ZFNet

- Improved AlexNet via:
  - smaller filters
  - better stride

Same architecture, better tuning


## 🔹 VGGNet

### Key Idea:

Use small filters (3×3) + deep network

### Why?

- Fewer parameters
- More non-linearity

### Drawback:

- Huge parameters (~120M)


## 🔹 GoogLeNet (Inception)

### Key Ideas:

- Parallel filters
- 1×1 convolution
- Global Average Pooling

### Inception Module:

- 1×1
- 3×3
- 5×5
- Pooling

All in parallel

### Key Insight

High accuracy with very few parameters (~5M)


## 🔹 ResNet

### Problem:

Deep networks degrade

### Solution:

Residual learning

$$
H(x) = F(x) + x
$$

### Key Feature:

- Skip connections

### Benefit:

- Solves vanishing gradient
- Enables very deep networks


## 🔹 DenseNet

### Idea:

Every layer connected to every other

### Difference from ResNet:

- ResNet → addition
- DenseNet → concatenation

### Benefit:

- Strong feature reuse


# 🔥 PART 3: RNN

## 🔹 Why RNN?

- Handles sequential data
- Maintains memory


## 🔹 RNN Equation

$$
h_t = f(W h_{t-1} + U x_t)
$$

$$
o_t = V h_t
$$


## 🔹 Key Concepts

- Hidden state = memory
- Weight sharing across time


## 🔹 Applications

- NLP
- Speech
- Translation
- Captioning


## 🔹 Problem

Vanishing gradient


# 🔥 PART 4: RNN ADVANCED

## 🔹 Loss Function

$$
L = \sum_{t=1}^{T} L_t
$$


## 🔹 Training

- Backpropagation Through Time (BPTT)


## 🔹 Architectures

- One-to-many
- Many-to-one
- Many-to-many


# 🔥 PART 5: ENCODER–DECODER

## 🔹 Concept
- Input → Encoder → Feature → Decoder → Output


## 🔹 Examples

### Image Captioning

- CNN → RNN

### Video Classification

- RNN → MLP

### VQA

- CNN + RNN → MLP


## 🔹 Feature Fusion

$$
[\text{Image Feature} ; \text{Text Feature}]
$$


# 🔥 PART 6: LSTM (VERY IMPORTANT)

## 🔹 Why LSTM?

- Fixes vanishing gradient
- Handles long-term dependencies


## 🔹 Core Components

### Cell State ( C_t )

- Long-term memory

### Hidden State ( h_t )

- Short-term memory


## 🔹 Gates

### Forget Gate

$$
f_t = \sigma(W_f [h_{t-1}, x_t] + b_f)
$$


### Input Gate

$$
i_t = \sigma(W_i [h_{t-1}, x_t] + b_i)
$$

$$
\tilde{C}_t = \tanh(W_c [h_{t-1}, x_t] + b_c)
$$


### Cell Update

$$
C_t = f_t \cdot C_{t-1} + i_t \cdot \tilde{C}_t
$$


### Output Gate

$$
o_t = \sigma(W_o [h_{t-1}, x_t] + b_o)
$$


### Hidden State

$$
h_t = o_t \cdot \tanh(C_t)
$$


## 🔹 Key Insight

LSTM = controlled memory system


## 🔹 Gradient Highway

- Cell state allows:
  - stable gradient flow


# 🔥 FINAL SUMMARY (EXAM GOLD)

## 🔹 CNN

- Spatial learning
- Feature extraction

## 🔹 RNN

- Temporal learning
- Sequence modeling

## 🔹 Encoder–Decoder

- Converts input → output sequence

## 🔹 LSTM

- Solves long-term dependency


# 🧠 FINAL CORE IDEA

Deep Learning = Combination of:

- CNN → features
- RNN → sequence
- MLP → decision
