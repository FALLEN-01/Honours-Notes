# 🧾 WEEK 12 – MASTER NOTES (COMPLETE)

# 🔷 1. MEAN SHIFT (CLUSTERING)

## 🔹 Core Idea

Mode-seeking algorithm → finds density peaks  

## 🔹 Key Concepts

- No need for K  
- No shape assumption  
- Works on arbitrary clusters  

## 🔹 Update Rule

$x_{new} = x_{old} + m(x)$  

## 🔹 Mean Shift Vector

Weighted mean − current point  

## 🔹 Key Insight

Mean Shift = Gradient Ascent (adaptive step size)  

## 🔹 Important Parameter

$h$ = bandwidth (window size)  

## 🔹 Intuition

Climb density → reach cluster center  


# 🔷 2. OPTICAL FLOW (FLOWNET)

## 🔹 Problem

Estimate motion between two frames  

## 🔹 FlowNet

CNN predicts flow directly $(u, v)$ per pixel  

## 🔹 Types

- FlowNetS → simple  
- FlowNetC → correlation-based  

## 🔹 FlowNet 2.0

Stacked networks → iterative refinement  

## 🔹 Key Insight

Warp → reduce motion → refine flow  


# 🔷 3. SEMANTIC SEGMENTATION (FCN)

## 🔹 Definition

Label each pixel  

## 🔹 Architecture

Encoder → Decoder  

## 🔹 Output

Multiple maps (one per class)  

## 🔹 Loss

Per-pixel cross entropy  

## 🔹 Metric

$IoU = \frac{A \cap B}{A \cup B}$  

## 🔹 Problem

- Blurry boundaries  
- Loss of detail  


# 🔷 4. ADVANCED SEGMENTATION (DEEPLAB)

## 🔹 Problem with FCN

Downsampling loses resolution  

## 🔹 Solutions

### Transposed Convolution

Learnable upsampling  

### Dilated Convolution

Increase receptive field without downsampling  

### ASPP

Multi-scale feature extraction  

### CRF

Refine boundaries  

## 🔹 Key Insight

Maintain resolution + capture context  


# 🔷 5. OBJECT DETECTION

## 🔹 Task

Detect multiple objects + bounding boxes  

## 🔹 RCNN Pipeline

Region proposals → CNN → SVM → regression  

## 🔹 Problems

- Slow  
- Not end-to-end  
- Repeated computation  


## 🔹 Fast RCNN

Single CNN → ROI pooling → classification + regression  

## 🔹 Key Improvements

- Faster  
- End-to-end  
- Shared computation  

## 🔹 Important Concepts

- IoU  
- ROI Pooling  
- NMS  

## 🔹 Key Insight

Compute once → reuse features  


# 🔷 6. IMAGE CAPTIONING

## 🔹 Task

Generate sentence from image  

## 🔹 Architecture

CNN → RNN/LSTM  

## 🔹 Key Idea

Predict words sequentially  

## 🔹 Probability Model

$P(S) = \prod P(S_t \mid \text{previous}, \text{image})$  


# 🔷 7. ATTENTION MECHANISM

## 🔹 Problem

Model doesn’t know where to look  

## 🔹 Solution

Focus on relevant regions  

## 🔹 Mechanism

$z = \sum A_i V_i$  

## 🔹 Types

- Hard attention  
- Soft attention  

## 🔹 Key Insight

Attention is learned (not supervised)  


# 🔷 8. FAILURE & IMPROVEMENTS

## 🔹 Issues

- Wrong object detection  
- Dataset bias  
- Poor attention  

## 🔹 Fix

Combine with object detection  


# 🔷 9. FINAL BIG PICTURE

## 🔹 Evolution

| Stage      | Idea                 |
|------------|----------------------|
| Mean Shift | Classical clustering |
| FlowNet    | Deep motion          |
| FCN        | Pixel classification |
| DeepLab    | Better segmentation  |
| RCNN       | Object detection     |
| Captioning | Vision + Language    |


# 🔥 CORE EXAM SUMMARY

Mean Shift:

Mode-seeking clustering  

FlowNet:

CNN for optical flow  

FCN:

Pixel-wise classification  

DeepLab:

Dilated conv + ASPP + CRF  

Fast RCNN:

Feature map reuse + ROI pooling  

Captioning:

CNN + RNN + Attention  


# 🧠 FINAL INTUITION

Week 12 = Transition to MODERN COMPUTER VISION  

Pattern:

Classical → Deep Learning → End-to-End Systems  

Ultimate Idea:

Vision is no longer separate tasks  
→ It is unified learning (motion + objects + language)  
