# 🧾 WEEK 8 – SUPER MASTER NOTES (FINAL EXAM DOCUMENT)

# 🔥 0. BIG PICTURE (VERY IMPORTANT)

Shift in Week 8:

From: Feature Detection & Matching  
To: Geometry + 3D Understanding

Core Goal:

Use matched points → understand scene structure & camera motion


# 🔷 1. GEOMETRY IN COMPUTER VISION

## 🔹 Input

- Image 1
- Image 2
- Feature correspondences

## 🔹 Goal

Understand spatial relationship between images

## 🔹 Key Assumption (Initial)

Scene is planar (flat)

## 🔹 When valid?

- Flat surfaces (walls, paper)
- Far scenes (low depth variation)

## 🔷 Applications (VERY IMPORTANT)

### Image Alignment
Align images from different views

### Change Detection
Detect differences after alignment

### Panorama Creation
Stitch multiple images

### Data Augmentation
Apply transforms for ML

### Zoom
Digital zoom = interpolation (no new info)


# 🔷 2. LIMITATION OF 2D GEOMETRY

Fails for general 3D scenes

Reason:
- Depth variation
- Parallax


# 🔷 3. CAMERA MOTION

## 🔹 6 DOF

- Translation → Tx, Ty, Tz
- Rotation → Rx, Ry, Rz

## 🔹 Key Effect

Translation → Parallax → Depth information

## 🔹 Disparity

- Near → large shift
- Far → small shift


# 🔷 4. DEPTH FROM MULTIPLE VIEWS

## 🔹 Key Idea

Each image gives a ray

Two rays intersect:
→ 3D point (Triangulation)

## 🔹 Requirement

Correct feature matching


# 🔷 5. STEREO & SfM

## 🔹 Stereo Vision

- Two cameras
- Compute disparity → depth

## 🔹 Structure from Motion

- Multiple images
- Recover 3D + camera motion

## 🔹 Limitation

Depth ambiguity (scale problem)


# 🔷 6. 2D GEOMETRIC TRANSFORMATIONS

## 🔹 General Form

$(x_t, y_t) = f(x_s, y_s)$

## 🔹 Types

### Translation

$x_t = x_s + T_x,\quad y_t = y_s + T_y$

Preserves shape

### Rotation

$$
\begin{bmatrix}
x_t \\
y_t
\end{bmatrix}
=
\begin{bmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta
\end{bmatrix}
\begin{bmatrix}
x_s \\
y_s
\end{bmatrix}
$$

Rigid transform

### Scaling

$x_t = Sx_s,\quad y_t = Sy_s$

Shape preserved (not size)

## 🔹 Similarity Transform

Scale + Rotation + Translation


# 🔷 7. IMAGE WARPING (VERY IMPORTANT)

## 🔹 Mapping Problem

Source → Target → creates holes ❌  
Target → Source → best method ✅

## 🔹 Interpolation

Nearest Neighbor:
- Fast, rough

Bilinear:
- Weighted average of 4 neighbors


# 🔷 8. AFFINE TRANSFORMATION

## 🔹 Form

$x' = Ax + By + T_x,\quad y' = Cx + Dy + T_y$

## 🔹 Properties

- Parallel lines preserved
- Angles NOT preserved

## 🔹 Parameters

6 parameters


# 🔷 9. HOMOGENEOUS COORDINATES (VERY IMPORTANT)

## 🔹 Idea

$(x, y) → (x, y, 1)$

## 🔹 Conversion

$x = \frac{X}{Z},\quad y = \frac{Y}{Z}$

## 🔹 Why?

All transforms → matrix multiplication


# 🔷 10. HOMOGRAPHY (MOST IMPORTANT)

## 🔹 Form

$x' = Hx$

(H is 3×3)

## 🔹 DOF

8 DOF (scale ambiguity)

## 🔹 Works when

Planar scene OR pure rotation

## 🔹 Applications

- Image stitching
- AR
- Perspective correction


# 🔷 11. HOMOGRAPHY ESTIMATION

## 🔹 Equation

$AH = 0$

## 🔹 Minimum points

4 correspondences

## 🔹 Problem

Outliers

## 🔹 Solution → RANSAC

Steps:
1. Pick 4 points
2. Compute H
3. Count inliers
4. Repeat
5. Choose best H
6. Recompute using all inliers

## 🔹 Final Solve

SVD → smallest singular vector


# 🔷 12. ROTATIONAL HOMOGRAPHY

## 🔹 Condition

Translation = 0

## 🔹 Formula

$H = K R K^{-1}$

## 🔹 Insight

No parallax → works even for 3D


# 🔷 13. PINHOLE CAMERA MODEL

## 🔹 Projection

$x = \frac{fX}{Z},\quad y = \frac{fY}{Z}$

## 🔹 Key Idea

Divide by depth → perspective effect


# 🔷 14. CAMERA PARAMETERS

## 🔹 Intrinsic (K)

- Focal length
- Principal point
- Pixel scaling
- Skew

## 🔹 Extrinsic

- Rotation (R)
- Translation (T)


# 🔷 15. INTRINSIC MATRIX

$$
K =
\begin{bmatrix}
f & S & P_x \\
0 & \alpha f & P_y \\
0 & 0 & 1
\end{bmatrix}
$$

## 🔹 Meaning

- f → focal length
- Px, Py → center shift
- α → pixel ratio
- S → skew


# 🔷 16. EXTRINSIC MATRIX

$X_c = R(X_w - C)$

OR

$[R | T]$


# 🔷 17. PROJECTION MATRIX (VERY IMPORTANT)

## 🔹 Final Equation

$x = P X$

## 🔹 Where

$P = K[R | T]$

## 🔹 Meaning

3D world → 2D image

## 🔹 Size

3×4

## 🔹 Important

Defined up to scale


# 🔷 18. FULL CAMERA PIPELINE

World Point (Xw)  
→ Apply [R | T]  
→ Camera coordinates  
→ Apply K  
→ Homogeneous image  
→ Normalize  
→ Final (x, y)


# 🔷 19. KEY DIFFERENCE (VERY IMPORTANT)

| Concept           | Meaning       |
|------------------|--------------|
| Homography       | Image ↔ Image |
| Projection Matrix| 3D → Image    |


# 🔥 FINAL CORE FORMULAS

Projection:
$x = \frac{fX}{Z},\quad y = \frac{fY}{Z}$

Homography:
$x' = Hx$

Projection Matrix:
$x = K[R|T]X$


# 🧠 FINAL INTUITION

Matched points → Geometry → Depth → 3D → Camera Model

Flow:
2D Transform → Affine → Homography → Projection → 3D Understanding


# 🚀 FINAL STATUS

COMPLETE WEEK 8
