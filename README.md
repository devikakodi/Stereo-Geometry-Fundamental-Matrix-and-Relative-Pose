# Stereo Geometry: Fundamental Matrix and Relative Pose Estimation

## Overview
This project focuses on estimating geometric relationships between two camera views using classical stereo vision techniques. Given a pair of images captured from different viewpoints, the system computes the **Fundamental Matrix**, visualizes **epipolar geometry**, and recovers the **relative camera pose (rotation and translation)** using known camera intrinsics.

The pipeline demonstrates the full progression from 2D feature correspondences to 3D camera motion estimation, using ArUco markers for robust point matching and OpenCV-based geometry solvers.

<img width="774" height="216" alt="Screenshot 2026-01-22 at 3 43 24 PM" src="https://github.com/user-attachments/assets/dbe75339-d8f8-4cb0-8d02-fd59a50785d3" />


## Tasks Implemented

### Task1: Fundamental Matrix Estimation
- Detected ArUco markers (6×6 dictionary) in both left and right images  
- Extracted corresponding corner points across views  
- Estimated the **Fundamental Matrix (F)** using RANSAC  
- Filtered outliers using the inlier mask from `cv2.findFundamentalMat()`
  
<img width="328" height="69" alt="Screenshot 2026-01-22 at 3 48 24 PM" src="https://github.com/user-attachments/assets/b318f481-c536-4b31-ad3d-a993201f37b7" />

The Fundamental Matrix encodes the epipolar constraint between the two images.

### Task2: Epipolar Line Visualization
- Computed epipolar lines for inlier correspondences using `cv2.computeCorrespondEpilines()`  
- Drew epipolar lines and corresponding feature points on both images  
- Saved visualizations showing geometric consistency across views  

<img width="705" height="225" alt="Screenshot 2026-01-22 at 3 53 06 PM" src="https://github.com/user-attachments/assets/496f8759-2da7-4295-b523-6d5f15145519" />

This step validates the correctness of the estimated Fundamental Matrix.
### Task3: Relative Pose Estimation
- Used precomputed **camera intrinsics (K)** from calibration images obtained from chessboard images provided with the dataset  
- Converted the Fundamental Matrix into the **Essential Matrix (E)** using  \[
  E = K^T F K
  \]
- Recovered relative **rotation (R)** and **translation (t)** using `cv2.recoverPose()`  
- Verified pose estimation using inlier correspondences  
<img width="495" height="115" alt="Screenshot 2026-01-22 at 3 55 22 PM" src="https://github.com/user-attachments/assets/83014895-d39e-4a7f-ab7b-c0f49fa0702e" />

The Essential Matrix enables metric pose recovery when camera intrinsics are known.
<img width="474" height="239" alt="Screenshot 2026-01-22 at 3 55 47 PM" src="https://github.com/user-attachments/assets/e6163a62-9d52-4da6-b9a5-c29f14df28af" />

## How to Run the Code

1. Clone or download the repository and navigate to the `Stereo_Geometry` directory  
2. Ensure the following Python packages are available:
   - OpenCV (`cv2`)
   - NumPy
   - Matplotlib  
3. Open the notebook:
   ```bash
   jupyter notebook Main_code.ipynb
