# 🧾 WEEK 5 – SUPER MASTER NOTES (FINAL)

# 🔷 1. LOW-LEVEL VISION (FOUNDATION)

## 🔹 What is Low-Level Vision?

Deals with basic image processing operations


### Includes:

- Filtering
- Edge detection
- Noise removal
- Feature extraction


## 🔹 Goal

Extract useful structure from raw pixels


## 🔹 What are Features?

Distinct, repeatable image structures


### Examples:

- Edges
- Corners
- Blobs


## 🔹 Key Insight

Good features are:

- Local
- Distinct
- Repeatable


# 🔷 2. IMAGE FILTERING (CORE CONCEPT)

## 🔹 What is Filtering?

Apply a kernel (small matrix) over image


## 🔹 Mathematical Form (Convolution)

$$
g(m,n) = \sum f(m',n') \cdot h(m-m', n-n')
$$


## 🔹 Interpretation

Output = weighted sum of neighborhood


# 🔷 3. LSI SYSTEMS (THEORY)

## 🔹 Conditions

### 1. Linearity

- Output scales/adds

### 2. Shift Invariance

- Same operation everywhere


## 🔹 Result

Any LSI system = Convolution


# 🔷 4. IMPULSE RESPONSE

## 🔹 Key Idea

Image = sum of impulses


## 🔹 Impulse:

- 1 at one pixel
- 0 elsewhere


## 🔹 System Output

Impulse → filter itself  

Filter = impulse response


# 🔷 5. FILTER TYPES

## 🔸 (A) Box Filter

$$
\frac{1}{9}
\begin{bmatrix}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1
\end{bmatrix}
$$


## 🔹 Effect

- Smooth image
- Remove noise


## 🔸 (B) Gaussian Filter (VERY IMPORTANT)

## 🔹 Formula

$$
G(x,y) =
\frac{1}{2\pi\sigma^2}
e^{-\frac{x^2+y^2}{2\sigma^2}}
$$


## 🔹 Properties

- Center-weighted
- Smooth, natural blur


## 🔹 Sigma (σ)

- Small → less blur  
- Large → heavy blur  


## 🔸 (C) Edge Filters

## 🔹 Gradient Filter

$$
[1\quad 0\quad -1]
$$

Detects intensity change


## 🔸 (D) Sobel Filter

$$
\begin{bmatrix}
1 & 2 & 1 \\
0 & 0 & 0 \\
-1 & -2 & -1
\end{bmatrix}
$$


## 🔹 Key Idea

- Smooth along edge
- Differentiate across edge


# 🔷 6. SEPARABLE FILTERS (IMPORTANT)

## 🔹 Definition

$$
h(x,y) = h_1(x)\cdot h_2(y)
$$


## 🔹 Advantage

Reduces computation drastically


# 🔷 7. SECOND-ORDER DERIVATIVES

## 🔹 Laplacian

$$
\nabla^2 f =
\frac{\partial^2 f}{\partial x^2} +
\frac{\partial^2 f}{\partial y^2}
$$


## 🔹 Property

Detects zero crossings


## 🔹 Zero Crossing

Edge location = where sign changes


# 🔷 8. LoG (LAPLACIAN OF GAUSSIAN)

## 🔹 Idea

Smooth + detect edges


## 🔹 Why?

- Laplacian is noise sensitive
- Gaussian reduces noise


## 🔹 Insight

LoG = band-pass filter


# 🔷 9. DoG (DIFFERENCE OF GAUSSIAN)

$$
DoG = G(\sigma) - G(k\sigma)
$$


## 🔹 Key Idea

Approximation of LoG


# 🔷 10. IMAGE SHARPENING

## 🔹 Unsharp Masking

$$
I_{sharp} = I + \lambda (I - I_{blur})
$$


## 🔹 Meaning

Extract + boost high-frequency details


# 🔷 11. DENOISING

## 🔸 Gaussian Noise

Use:

- Averaging
- Gaussian filter


## 🔸 Salt & Pepper Noise

Use:

- Median filter


## 🔹 Median Filter

- Non-linear
- Removes outliers


# 🔷 12. FREQUENCY DOMAIN (VERY IMPORTANT)

## 🔹 Key Idea

$$
g = f * h \quad \Longleftrightarrow \quad G = F \cdot H
$$

Convolution → multiplication


## 🔹 Frequency Meaning

- Low → smooth regions  
- High → edges/details  


## 🔸 Filters

Low-pass → blur  
High-pass → edges  
Band-pass → structure  


# 🔷 13. HYBRID IMAGES

$$
I = LPF(I_1) + HPF(I_2)
$$


## 🔹 Effect

- Near → details  
- Far → smooth image  


# 🔷 14. SAMPLING & ALIASING

## 🔹 Problem

Downsampling → distortion


## 🔹 Solution

Blur before sampling


# 🔷 15. EDGE DETECTION

## 🔹 Gradient

$$
|\nabla g| = \sqrt{g_x^2 + g_y^2}
$$


## 🔹 Direction

$$
\theta = \tan^{-1}(g_y/g_x)
$$


## 🔹 Problems

- Noise amplification
- Thick edges


# 🔷 16. CANNY EDGE DETECTOR (VERY IMPORTANT)

## 🔹 Steps

1. Gaussian smoothing  
2. Gradient  
3. Non-max suppression  
4. Double threshold  
5. Hysteresis  


## 🔹 Output

Thin, accurate edges


# 🔷 17. DEEP EDGE DETECTION

## 🔹 Example

Holistically-Nested Edge Detection


## 🔹 Key Ideas

- CNN-based
- Multi-scale learning
- Deep supervision


# 🔷 18. HOUGH TRANSFORM (VERY IMPORTANT)

## 🔹 Goal

Detect lines from edge points


## 🔹 Equation

$$
\rho = x\cos\theta + y\sin\theta
$$


## 🔹 Key Idea

- Point → sinusoidal curve  
- Line → intersection  


## 🔹 Steps

1. Create (ρ, θ) space  
2. For each edge pixel → vote  
3. Accumulate votes  
4. Find peaks  


## 🔹 Advantages

- Robust to noise  
- Handles occlusion  


## 🔹 Limitations

- No segment length  
- Needs thresholding  


# 🔥 FINAL CORE UNDERSTANDING (EXAM GOLD)

Image = combination of frequencies  

Filtering = selecting information  

Edge = intensity change  

Always:

Smooth → Detect → Refine



Gradient → detects edges  
Laplacian → finds exact location  
Canny → best classical method  

Hough → converts points → shapes  
