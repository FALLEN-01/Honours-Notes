# 🧾 WEEK 10 – STRUCTURE FROM MOTION (SFM)

# 🔥 SUPER MASTER NOTES (FULL)

# 🔷 1. WHAT IS SFM?

## 🔹 Definition

Structure = 3D scene  
Motion = Camera motion  

SFM = Recover 3D structure + camera motion from images  

## 🔹 Key Idea

- Camera motion is unknown  
- 3D structure is unknown  

Solve BOTH together  

## 🔹 Stereo vs SFM

| Stereo        | SFM             |
|---------------|-----------------|
| Known cameras | Unknown cameras |
| 2 views       | Multi-view      |
| Easy          | Hard            |


# 🔷 2. MULTI-VIEW GEOMETRY

≥ 3 images → reconstruct 3D  

## 🔹 Why multiple views?

- More accuracy  
- Handles occlusion  
- Covers full scene  

## 🔹 Output

3D Point Cloud  


# 🔷 3. 2-VIEW SFM PIPELINE

1. Detect features  
2. Match correspondences  
3. Estimate F  
4. Compute E  
5. Recover (R, T)  
6. Triangulate points  
7. Apply chirality  


# 🔷 4. FUNDAMENTAL MATRIX (F)

Relates corresponding points between images  

- No calibration needed  
- From correspondences  


# 🔷 5. ESSENTIAL MATRIX (E)

## 🔹 Definition

$E = [T]_\times R$

## 🔹 Relation

$E = K^T F K$

## 🔹 Properties

Two singular values equal, one = 0  

## 🔹 Meaning

E = calibrated version of F  


# 🔷 6. POSE RECOVERY (R, T)

## 🔹 From E (via SVD)

### Translation

$T = \pm U_3$

### Rotation

$R = U W V^T$  

$R = U W^T V^T$

## 🔥 Total Solutions

4 possible (R, T)  


# 🔷 7. CHIRALITY CONDITION

## 🔹 Rule

Points must lie in front of camera (Z > 0)  

## 🔹 Process

1. Try all 4 solutions  
2. Triangulate  
3. Choose valid one  


# 🔷 8. SCALE AMBIGUITY

Depth is NOT absolute  

Only relative structure known  


# 🔷 9. TRIANGULATION

## 🔹 Goal

Recover 3D point from 2 views  

## 🔹 Equation

$x \times (P X) = 0$

## 🔹 Linear System

$A X = 0$

## 🔹 Solve

SVD → smallest singular vector  

## 🔹 Use

Pose selection + sparse reconstruction  


# 🔷 10. UNCALIBRATED SFM

## 🔹 Only F known

## 🔹 Projection matrices

$P_L = [I \mid 0]$  

$P_R = [[e']_\times F \mid e']$

## 🔹 Not unique

Multiple valid solutions  


# 🔷 11. STRUCTURAL AMBIGUITY

## 🔹 Calibrated case

Similarity ambiguity  

- Scale  
- Rotation  
- Translation  

## 🔹 Uncalibrated case

Projective ambiguity  

- Shape distorted  
- Parallel lines lost  


# 🔷 12. MULTI-VIEW SFM

## 🔹 Approaches

### Sequential

- Frame-by-frame  
- Error accumulates  

### Batch (Better)

Solve all views together  


# 🔷 13. FACTORIZATION METHOD

## 🔹 Measurement Matrix

$W = 2F \times Q$

## 🔹 Form

$W = M S + T$

## 🔹 After centering

$\tilde{W} = M S$

## 🔹 Rank

Rank ≤ 3  


## 🔹 Solve using SVD

$W = U \Sigma V^T$

## 🔹 Recover

$M = U_3 \Sigma_3^{1/2}$  

$S = \Sigma_3^{1/2} V_3^T$

## 🔹 Ambiguity

Affine ambiguity  


# 🔷 14. BUNDLE ADJUSTMENT

## 🔹 Definition

Optimize structure + motion jointly  

## 🔹 Objective

Minimize reprojection error  

## 🔹 Error

Observed − projected point  

## 🔹 Optimization

- Non-linear  
- Levenberg–Marquardt  

## 🔹 Insight

Factorization → initial  
Bundle adjustment → final accurate  


# 🔷 15. DENSE RECONSTRUCTION

## 🔹 Goal

Depth for EVERY pixel  


# 🔷 16. PLANE SWEEP STEREO

## 🔹 Idea

Test multiple depth planes  

## 🔹 Steps

1. Define depth range  
2. Create parallel planes  
3. Compute homography for each plane  
4. Warp images  
5. Check photo-consistency  
6. Choose best depth  

## 🔹 Homography

$H = K \left(R - \frac{T n^T}{d}\right) K^{-1}$

## 🔹 Decision Rule

Best match → correct depth  

## 🔹 Output

Dense depth map + full 3D  


# 🔷 17. COMPLETE SFM PIPELINE

1. Feature detection  
2. Matching  
3. Estimate F  
4. Compute E  
5. Recover (R, T)  
6. Triangulation (sparse)  
7. Multi-view SFM  
8. Bundle Adjustment  
9. Plane Sweep → dense reconstruction  


# 🔥 CORE EXAM POINTS

$E = [T]_\times R$  

$E = K^T F K$  

4 pose solutions  

Chirality → Z > 0  

Triangulation → $A X = 0$  

Factorization → $W = MS$  

Rank ≤ 3  

Bundle Adjustment → minimize reprojection error  

Plane Sweep → depth via consistency  


# 🧠 FINAL INTUITION

SFM is:

Images → Geometry → Optimization → 3D  

Key truths:

- Motion unknown  
- Structure unknown  
- Solve jointly  

Biggest idea:

Correct 3D = configuration that best explains ALL images  

Final takeaway:

SFM = Geometry + Linear Algebra + Optimization  
