# 🧾 WEEK 9 – MASTER NOTES (FINAL)

# 🔥 0. BIG PICTURE

Stereo Vision → Recover 3D from 2 images

Images → Correspondence → Epipolar Geometry → F → Disparity → Depth → 3D


# 🔷 1. STEREO VISION

## 🔹 Idea

Use two views to compute depth

## 🔹 Setup

- Camera centers: ( C, C' )
- Baseline = distance between cameras

## 🔹 Key Insight

Single image → no depth  
Two images → depth possible  


# 🔷 2. CORE PROBLEM: CORRESPONDENCE

## 🔹 Given

Point ( x ) in image 1

## 🔹 Find

Point ( x' ) in image 2

## 🔹 Difficulty

Unknown location → large 2D search  


# 🔷 3. TRIANGULATION

## 🔹 Idea

- Each image → ray  
- Rays intersect → 3D point  

Correct matches → correct 3D  


# 🔷 4. EPIPOLAR GEOMETRY

## 🔹 Key Idea

Correspondence lies on a line  

## 🔹 Result

2D search → 1D search  


## 🔹 Definitions

### Epipolar Line

Line where match must lie  

### Epipole

Projection of one camera center in other image  

### Epipolar Plane

Plane through C, C′, X  


## 🔹 Key Property

All epipolar lines pass through epipole  


# 🔷 5. DISPARITY

## 🔹 Definition

$d = x - x'$

## 🔹 Insight

| Depth | Disparity |
|-------|----------|
| Near  | Large    |
| Far   | Small    |


# 🔷 6. FUNDAMENTAL MATRIX (F)

## 🔹 Definition

Maps point → epipolar line  

## 🔹 Core Equation

$x'^T F x = 0$

## 🔹 Mapping

$l' = F x$  

$l = F^T x'$  


## 🔹 Properties

- Rank = 2  
- DOF = 7  
- Depends on camera motion  
- Independent of scene  


## 🔹 Epipole Properties

$F e = 0$  

$F^T e' = 0$  


# 🔷 7. DERIVATION OF F

## 🔹 Back-projection

$X(Z) = Z K^{-1} x$

## 🔹 Final Result

$F = K_R^{-T} [T]_\times R K_L^{-1}$


## 🔹 Key Idea

F encodes camera motion algebraically  


# 🔷 8. SPECIAL CASES

## 🔹 Parallel Cameras

- $y' = y$  
- Horizontal lines  
- Epipole at infinity  


## 🔹 Forward Motion

- Radial lines  
- Epipole at center  


## 🔹 Rectification

Convert images → horizontal epipolar lines  


# 🔷 9. 8-POINT ALGORITHM

## 🔹 Goal

Estimate F from correspondences  

## 🔹 Steps

1. Collect ≥ 8 points  
2. Build matrix A  
3. Solve Af = 0  
4. Use SVD  
5. Reshape → F  


## 🔹 Rank Fix

Set smallest singular value = 0  


# 🔷 10. DEPTH FROM DISPARITY

## 🔹 Formula

$Z = \frac{fB}{d}$

## 🔹 Key Insight

Depth ∝ 1 / disparity  


# 🔷 11. FULL PIPELINE

1. Camera calibration  
2. Capture images  
3. Feature matching  
4. Estimate F  
5. Rectification  
6. Correspondence  
7. Disparity  
8. Depth  
9. Depth map  


# 🔷 12. PRACTICAL CHALLENGES

- Wrong matches  
- Occlusion  
- Textureless regions  
- Noise  


# 🔷 13. FINAL CORE IDEAS

Match → Constrain → Solve → Reconstruct  

F → geometry  
d → shift  
Z → depth  


# 🧠 FINAL INTUITION

- One image → ray  
- Two images → intersection  

Stereo = measure shift → get depth  


# 🔥 EXAM GOLD SUMMARY

## Must remember:

$x'^T F x = 0$  

$Z = \frac{fB}{d}$  


F → point to line  
Disparity → inverse depth  
