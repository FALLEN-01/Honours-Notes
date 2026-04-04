# 🧾 WEEK 7 – SUPER MASTER NOTES (FINAL)

# 🔷 1. INTRODUCTION TO SIFT

## 🔹 What is SIFT?

A feature detection + description algorithm


## 🔹 Goal
Detect and match features across images



## 🔹 Key Properties

- Scale invariant  
- Rotation invariant  
- Robust to illumination & noise  


## 🔹 Developed by

David Lowe  


## 🔹 Core Idea

Combine:

- Scale-space  
- Blob detection  
- Gradient-based descriptor
   
# 🔷 2. SIFT PIPELINE (VERY IMPORTANT)
Scale-space → Keypoint Detection → Orientation → Descriptor → Matching



# 🔷 3. SCALE-SPACE & DoG

## 🔹 Problem with LoG

Accurate but slow  


## 🔹 Solution

Use Difference of Gaussian (DoG)  


## 🔹 Definition

$$
DoG = G(k\sigma) - G(\sigma)
$$


## 🔹 Key Insight
$$DoG ≈ σ² ∇²L (LoG)$$



# 🔷 4. GAUSSIAN PYRAMID

## 🔹 Process
Blur → Downsample → Repeat



## 🔹 Terminology

Octave = scale change by factor of 2  


## 🔹 Why Needed?

- Efficient multi-scale detection  
- Faster computation  


# 🔷 5. KEYPOINT DETECTION (VERY IMPORTANT)

## 🔹 Method

Find extrema in:
(x, y, σ)


## 🔹 Rule

Compare with:
26 neighbors


Keep if:
- local maxima/minima  


# 🔷 6. KEYPOINT FILTERING

## 🔹 Remove:

- low contrast points  
- unstable points  


## 🔹 Refinement

Sub-pixel accuracy using Taylor expansion  


# 🔷 7. ORIENTATION ASSIGNMENT

## 🔹 Goal

Achieve rotation invariance  


## 🔹 Method

- Take neighborhood (~16×16)  
- Compute gradients  
- Build histogram  


## 🔹 Details

36 bins (10° each)  


## 🔹 Rule

Peak → dominant orientation  


## 🔹 Special Case

Multiple peaks (≥80%) → multiple orientations  


# 🔷 8. SIFT DESCRIPTOR (MOST IMPORTANT)

## 🔹 Step 1: Region Selection

16×16 window around keypoint  


## 🔹 Step 2: Divide Region
4 × 4 = 16 blocks


## 🔹 Step 3: Orientation Histogram

8 bins per block  


## 🔹 Step 4: Descriptor Formation

$$
16 \times 8 = 128
$$


Final:
128D feature vector


## 🔹 Step 5: Normalization

- Unit length normalization  
- Thresholding (0.2)  
- Re-normalization  


## 🔹 Invariance

- Rotation → relative angles  
- Scale → scale-space  
- Illumination → normalization  


# 🔷 9. MATCHING USING SIFT

## 🔹 Method

- Compute descriptors  
- Compare using Euclidean distance  


## 🔹 Best Match

Minimum distance  


# 🔷 10. INTRODUCTION TO SURF

## 🔹 Motivation

SIFT is accurate but slow  


## 🔹 Goal
Make SIFT faster


# 🔷 11. INTEGRAL IMAGE (VERY IMPORTANT)

## 🔹 Definition

$$
I_\Sigma(x,y) = \sum_{i \le x} \sum_{j \le y} I(i,j)
$$


## 🔹 Key Property

Rectangle sum:
A + D − (B + C)



## 🔹 Advantage


Constant-time computation



# 🔷 12. BOX FILTERS IN SURF

## 🔹 Replace

Gaussian → Box filters  


## 🔹 Approximate

Second derivatives (LoG)  


# 🔷 13. SCALE HANDLING IN SURF

## 🔹 Instead of pyramid:


Increase filter size



## 🔹 Example

9×9 → 15×15 → 21×21  


# 🔷 14. HESSIAN-BASED DETECTOR (VERY IMPORTANT)

## 🔹 Matrix

$$
H =
\begin{bmatrix}
L_{xx} & L_{xy} \\
L_{xy} & L_{yy}
\end{bmatrix}
$$


## 🔹 Determinant

$$
\text{Det}(H) = D_{xx}D_{yy} - 0.9(D_{xy})^2
$$


## 🔹 Interpretation

- Flat → Low  
- Edge → Low  
- Blob → High  


# 🔷 15. SURF KEYPOINT DETECTION

## 🔹 Rule

Local maxima in:


3 × 3 × 3 neighborhood



# 🔷 16. ORIENTATION IN SURF

## 🔹 Method

Use Haar wavelets  


## 🔹 Process

- Compute ( dx, dy )  
- Gaussian weighting  
- 30° bins  
- Vector sum  


## 🔹 Orientation

Largest vector magnitude  


# 🔷 17. SURF DESCRIPTOR

## 🔹 Step 1

Take region:


20S × 20S



## 🔹 Step 2

Align with orientation  


## 🔹 Step 3

Divide into 4×4  


## 🔹 Step 4

For each region:

$$
\sum dx,\ \sum dy,\ \sum |dx|,\ \sum |dy|
$$


## 🔹 Final Descriptor

$$
16 \times 4 = 64
$$


Final:


64D vector



## 🔹 Normalization

Unit vector  


# 🔷 18. SIFT vs SURF (IMPORTANT)

| Feature    | SIFT     | SURF           |
|------------|----------|----------------|
| Descriptor | 128D     | 64D            |
| Speed      | Slow     | Fast           |
| Accuracy   | High     | Slightly lower |
| Filters    | Gaussian | Box            |


# 🔷 19. EXTRA: Histogram of Oriented Gradients

## 🔹 Idea

- Similar to SIFT  
- Dense descriptor  


## 🔹 Application

Human detection  


# 🔥 FINAL CORE UNDERSTANDING (EXAM GOLD)

SIFT:


Accurate + Robust + Expensive



SURF:


Fast + Approximate + Practical



Keypoint:


(x, y, σ, θ)



Detection:


Extrema in scale-space



Descriptor:


Encodes local gradient/response structure



Matching:


Compare feature vectors



# 🧠 FINAL INTUITION

- SIFT → “Understand image deeply”  
- SURF → “Do it fast enough to use in real systems”  


Core idea of Week 7:


Detect → Describe → Match (Robustly across scale & rotation)
