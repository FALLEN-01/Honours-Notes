# 🧾 WEEK 6 – SUPER MASTER NOTES (FINAL)

# 🔷 1. INTRODUCTION TO FEATURE DETECTION

## 🔹 What is a Feature?

A distinct, identifiable part of an image


### Examples:

- Edges
- Lines
- Corners
- Blobs


## 🔹 Important

Features are:

- generic (not object-specific)
- usable across different images


# 🔷 2. WHY FEATURES ARE NEEDED

## 🔹 Core Goal

Match points across images


## 🔹 Applications (VERY IMPORTANT)

### 🔸 Image Stitching (Panorama)

- Align multiple images
- Uses feature matching + homography


### 🔸 Stereo Vision

- Compute depth using:
  - triangulation


### 🔸 Object Recognition

- Represent objects using features


### 🔸 Tracking (Video)

- Track objects across frames


# 🔷 3. DETECTOR vs DESCRIPTOR

## 🔹 Detector

Finds where features are


## 🔹 Descriptor

Describes what feature looks like


Both are REQUIRED


# 🔷 4. PROPERTIES OF GOOD FEATURES (VERY IMPORTANT)

- Repeatable
- Distinct
- Local
- Accurate
- Many
- Efficient


# 🔷 5. INVARIANCE vs COVARIANCE

## 🔹 Photometric → Invariance

- Lighting change → feature unchanged


## 🔹 Geometric → Covariance

- Rotation/scale → feature transforms accordingly


# 🔷 6. HARRIS CORNER DETECTOR (VERY IMPORTANT)

## 🔹 Core Idea

Corner =Intensity changes in ALL directions


## 🔹 Structure Matrix

$$
R =
\begin{bmatrix}
\sum I_x^2 & \sum I_x I_y \\
\sum I_x I_y & \sum I_y^2
\end{bmatrix}
$$


## 🔹 Eigenvalue Interpretation

- Flat → small, small  
- Edge → large, small  
- Corner → large, large  


## 🔹 Harris Response

$$
M = \det(R) - \kappa (\text{trace}(R))^2
$$


## 🔹 Decision

- $M > 0$ → corner  
- $M < 0$ → edge  
- $M \approx 0$ → flat  


## 🔹 Pipeline

1. Compute gradients  
2. Compute products  
3. Gaussian smoothing  
4. Compute R  
5. Compute M  
6. Threshold  
7. Non-max suppression  


## 🔹 Sub-pixel Refinement

Improve accuracy using:

- Taylor expansion  
- Hessian matrix  


## 🔹 Properties

### Advantages

- Rotation invariant  
- Good localization  


### Limitations

- NOT scale invariant  
- Weak descriptor  


# 🔷 7. MATCHING USING HARRIS

## 🔹 Method

- Extract patches  
- Compare using correlation  


## 🔹 Improvements

- Normalize patches  
- Align using orientation  


# 🔷 8. BLOB DETECTION

## 🔹 Blob Definition

Region with significant structure  


## 🔹 Why Needed?

Corners are NOT enough  


# 🔷 9. SCALE-SPACE THEORY (VERY IMPORTANT)

## 🔹 Representation

$$
L(x,y,\sigma) = G(x,y,\sigma) * I(x,y)
$$


Image analyzed at different scales  


## 🔹 Meaning of σ

- Small σ → fine details  
- Large σ → coarse structures  


## 🔹 Key Insight
- Feature size ≈ σ


# 🔷 10. LAPLACIAN OF GAUSSIAN (LoG)

## 🔹 Uses

- Edge detection → zero crossing  
- Blob detection → extrema  


## 🔹 Problem

$$
\text{Response} \propto \frac{1}{\sigma^2}
$$


Not scale invariant  


# 🔷 11. NORMALIZED LoG (VERY IMPORTANT)

## 🔹 Formula

$$
\sigma^2 \nabla^2 L
$$


## 🔹 Purpose

Makes response scale invariant  


# 🔷 12. BLOB DETECTION IN SCALE SPACE

## 🔹 Process

1. Compute LoG at multiple σ  
2. Find extrema in:
   - x, y  
   - σ  


## 🔹 Detection Rule

Compare with: 26 neighbors



## 🔹 Output

Keypoint =

- location (x, y)  
- scale (σ)  


## 🔹 Visualization

Circles:

- center → location  
- radius → scale  


# 🔷 13. SCALE MATCHING CONDITION

$$
\sigma = \frac{R}{\sqrt{2}}
$$


Maximum response when:
Filter scale = blob size



# 🔷 14. WHY GAUSSIAN IS USED

- No artifacts  
- Smooth scaling  
- Theoretically optimal  


# 🔷 15. CORE DETECTION IDEA

Detection happens when:
Probe size matches structure size



# 🔷 16. CONNECTION TO SIFT

## 🔹 SIFT uses:

- Scale-space  
- DoG (approx LoG)  
- Extrema detection  


# 🔥 FINAL CORE UNDERSTANDING (EXAM GOLD)

Feature detection pipeline:
Detect → Describe → Match



Harris:


Finds corners (NO scale invariance)



Blob detection:


Finds regions across scales



Scale-space:


(x, y, σ) → complete representation



Detection rule:


Extrema in 3D space (x, y, σ)



Normalization:


$σ² ∇²L → makes detection scale invariant$


# 🧠 FINAL INTUITION

- Harris → finds “interesting points”  
- Blob detection → finds “interesting regions”  

Scale is the missing piece  

Final idea:

WHERE + AT WHAT SCALE
