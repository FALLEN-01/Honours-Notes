# 🧾 WEEK 11 – COMPLETE MASTER NOTES

# 🔷 1. MULTI-VIEW GEOMETRY (PLANE SWEEP)

## 🔹 Core Idea

Estimate depth using multiple virtual planes  

## 🔹 Key Formula

$H = K \left(R - \frac{T n^T}{d}\right) K^{-1}$

## 🔹 Important Points

- No feature matching used  
- Homography is geometry-based  
- Works for each depth plane separately  

## 🔹 Key Insight

Correct depth → images align  
Wrong depth → misalignment  

## 🔹 Cost Volume

Low variance → correct depth  
High variance → wrong depth  


# 🔷 2. STEREO + MATCHING PROBLEMS

## 🔹 Epipolar Search

- Search along epipolar line  
- Reduces 2D → 1D search  

## 🔹 Challenges

Low texture  
Occlusion  
Noise  
Illumination changes  

## 🔹 Solution

Smoothness constraint  

Nearby pixels → similar depth  


# 🔷 3. DEEP LEARNING FOR STEREO

## 🔹 Goal

Learn disparity directly from images  

## 🔹 Types

### Supervised

- Needs ground truth disparity  

### Unsupervised

- Uses reconstruction loss  

## 🔹 Key Idea

Left-right consistency  

Correct disparity → warped image ≈ original  


# 🔷 4. ADVANCED DEEP LEARNING (SFM)

## 🔹 Semi-supervised

Sparse depth + consistency loss  

## 🔹 Context Learning

- Spatial Pyramid Pooling (SPP)  
- Dilated Convolution  

## 🔹 Multi-view Stereo

Plane sweep + feature volume  

## 🔹 Monocular SFM

- Depth CNN  
- Pose CNN  

## 🔹 Training Idea

Reconstruction error = supervision  


# 🔷 5. OPTICAL FLOW

## 🔹 Definition

Apparent motion of brightness patterns  

## 🔹 Key Concepts

| Concept      | Meaning         |
|--------------|-----------------|
| Scene Flow   | Real 3D motion  |
| Motion Field | Projection      |
| Optical Flow | Observed motion |

## 🔹 Output

$(u, v)$ per pixel  

## 🔹 Important Insight

Optical flow ≠ true motion  


# 🔷 6. OPTICAL FLOW EQUATION

## 🔹 Brightness Constancy

$I(x + \Delta x, y + \Delta y, t + \Delta t) = I(x,y,t)$

## 🔹 Final Equation

$u I_x + v I_y + I_t = 0$

## 🔹 Problem

1 equation, 2 unknowns  


# 🔷 7. APERTURE PROBLEM

## 🔹 Idea

Only motion perpendicular to edge is visible  

## 🔹 Result

- Infinite solutions  
- Cannot determine full motion  


# 🔷 8. LUCAS–KANADE METHOD

## 🔹 Key Assumption

Flow is constant in small window  

## 🔹 Solution

- Use multiple pixels  
- Solve using least squares  

## 🔹 Final Solution

$u = (A^T A)^{-1} A^T b$

## 🔹 Key Matrix

$A^T A$ = gradient covariance matrix  

## 🔹 Eigenvalue Insight

| Case         | Meaning          |
|--------------|------------------|
| λ₁, λ₂ small | Flat → bad       |
| One large    | Edge → ambiguous |
| Both large   | Corner → best    |


# 🔷 9. LARGE MOTION PROBLEM

## 🔹 Issue

Lucas–Kanade assumes small motion  

## 🔹 Solution

Pyramidal Optical Flow  

## 🔹 Steps

Downsample → compute → upsample → warp → refine  

## 🔹 Key Idea

Convert large motion → small motion  


# 🔷 10. IMAGE SEGMENTATION

## 🔹 Definition

Group pixels into meaningful regions  

## 🔹 Output

Label per pixel  

## 🔹 Based on

- Color  
- Texture  
- Intensity  


# 🔷 11. K-MEANS CLUSTERING

## 🔹 Idea

Assign pixel to nearest centroid  

## 🔹 Objective

Minimize SSE  

## 🔹 Problems

- Needs K  
- Hard assignment  
- Spherical clusters  


# 🔷 12. GMM (GAUSSIAN MIXTURE MODEL)

## 🔹 Idea

Probabilistic version of K-means  

## 🔹 Model

$P(x) = \sum \pi_c \mathcal{N}(x; \mu_c, \Sigma_c)$

## 🔹 Key Features

- Soft assignment  
- Elliptical clusters  
- Models uncertainty  


# 🔷 13. EM ALGORITHM

## 🔹 E-Step

Compute responsibilities $R_{ic}$  

## 🔹 M-Step

Update $\pi, \mu, \Sigma$  

## 🔹 Loop

Repeat until convergence  


# 🔷 14. MEAN SHIFT

## 🔹 Idea

Clustering WITHOUT knowing K  

## 🔹 Properties

- Non-parametric  
- No shape assumption  
- Handles complex clusters  


# 🔥 FINAL COMPARISON

| Method     | Type           | Key Feature   |
|------------|----------------|--------------|
| K-Means    | Hard           | Simple        |
| GMM        | Soft           | Probabilistic |
| Mean Shift | Non-parametric | Flexible      |


# 🔥 COMPLETE CORE UNDERSTANDING

Depth estimation:

Correct depth → best alignment across views  

Optical flow:

$u I_x + v I_y + I_t = 0$  

Problem:

Aperture problem (underdetermined)  

Solution:

Lucas–Kanade (multi-pixel)  

Improvement:

Pyramidal approach (handles large motion)  

Segmentation:

Clustering in feature space  

K-means vs GMM:

Hard vs Soft assignment  

EM algorithm:

E-step → responsibilities  
M-step → update parameters  

Advanced:

Mean Shift → no need for K  


# 🧠 FINAL INTUITION

Depth:

Make views consistent  

Motion:

Infer from brightness change  

Flow:

Use multiple pixels to remove ambiguity  

Segmentation:

Group similar pixels  

Learning:

Replace hand-crafted rules with data-driven models  


# 🚀 FINAL STATUS

WEEK 11 COMPLETE
