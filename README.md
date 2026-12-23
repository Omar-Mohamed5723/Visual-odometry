# Stereo Visual Odometry with SuperPoint + LightGlue

A stereo visual odometry pipeline using learned feature matching
and PnP RANSAC, evaluated on the KITTI odometry benchmark.



---

##  Demo

![Trajectory comparison](result.png)

---

##  Problem & approach

Classical ORB-based odometry degrades in low-texture and low-light scenes.
This pipeline replaces handcrafted descriptors with SuperPoint keypoints
and LightGlue for robust cross-frame matching, feeding matched 3D–2D
correspondences into PnP RANSAC for pose estimation.

**Pipeline stages:**
1. SuperPoint keypoint detection — up to 2,048 keypoints per frame
2. LightGlue feature matching across temporal and stereo pairs
3. Stereo triangulation for 3D point reconstruction (disparity range: 0.5–120 px)
4. PnP RANSAC pose estimation (reprojection threshold: 2.0 px, confidence: 0.99)
5. Local bundle adjustment every 10 frames via Levenberg-Marquardt optimisation

---

##  Results on KITTI sequences 00 to 10

Scored with [kitti-odom-eval](https://github.com/Huangying-Zhan/kitti-odom-eval) (6-DoF alignment), May 2026. No loop closure.
Frames where PnP fails are filled with a constant-velocity model, so every frame has a pose.

| Sequence | Translational error (%) | Rotational error (deg/100 m) | ATE (m) |
|----------|-------------------------|------------------------------|---------|
| 00 | 2.95 | 1.18 | 34.78 |
| 01 (highway) | 16.41 | 1.18 | 142.79 |
| 02 | 2.03 | 0.75 | 42.37 |
| 03 | 1.81 | 0.55 | 14.93 |
| 04 | 1.49 | 0.69 | 4.81 |
| 05 | 1.58 | 0.75 | 9.34 |
| 06 | 1.48 | 0.58 | 3.28 |
| 07 | 2.37 | 1.63 | 5.16 |
| 08 | 1.90 | 0.74 | 13.29 |
| 09 | 1.78 | 0.44 | 7.60 |
| 10 | 0.86 | 0.45 | 4.64 |
| **Average without 01** | **1.83** | **0.78** | **14.02** |
| **Average, all 11** | **3.15** | **0.81** | **25.73** |

Sequence 01 is the only highway drive. The pipeline cannot track enough features there, and
339 of its 1,100 frame pairs fall back to the constant-velocity model.

---

##  Early version

The code in this repository and the trajectory plot above are the earlier coursework version.
It was run on KITTI raw drive `2011_09_30_drive_0018`, which is odometry sequence 05
(2,761 frames, about 2.2 km), and scored with a custom 2D position error, not the KITTI metric.

| Metric                    | Value     |
|---------------------------|-----------|
| Mean position error       | 27.68 m   |
| Median position error     | 26.67 m   |
| Max position error        | 51.65 m   |
| RMSE per axis             | 21.26 m   |

### Parameter sensitivity (early version, sequence 05)

| Configuration                      | Mean error (m) | Max error (m) | RMSE per axis (m) | Change in mean |
|------------------------------------|--------------|-------------|----------|------------|
| Baseline (2048 kpts, 30px, BA=10)  | 27.68        | 51.65       | 21.26    | —          |
| Keypoints = 512                    | 26.32        | 49.08       | 20.15    | −4.9%      |
| Keypoints = 1024                   | 27.91        | 206.93      | 21.45    | +0.8%      |
| Matching threshold = 10px          | 26.38        | 48.54       | 20.29    | −4.7%      |
| Matching threshold = 50px          | 26.56        | 51.06       | 20.62    | −4.0%      |
| Bundle adjustment = 5 frames       | 27.70        | 51.65       | 21.27    | +0.1%      |
| Bundle adjustment = 20 frames      | 27.65        | 51.65       | 21.26    | −0.1%      |




##  References

- SuperPoint: DeTone et al., CVPRW 2018 — [doi:10.1109/CVPRW.2018.00060](https://doi.org/10.1109/CVPRW.2018.00060)
- LightGlue: Lindenberger et al., ICCV 2023 — [doi:10.1109/ICCV51070.2023.01616](https://doi.org/10.1109/ICCV51070.2023.01616)
- KITTI dataset: Geiger et al., IJRR 2013
- PnP RANSAC: Fischler & Bolles, CACM 1981
