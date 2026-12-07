# Project 01 — Point Cloud Exploration

[← Project Index](../README.md) · [View Jupyter Notebook](../notebooks/01_LiDAR_Exploration.ipynb)

## Overview

Exploratory analysis of a Velodyne LiDAR point cloud from the KITTI urban driving sequence `2011_09_26_drive_0048`. The project examines point distributions, distance, reflectance, and how basic filtering and downsampling affect the scene.

## Methods

- Load a KITTI `.bin` frame containing XYZ coordinates and reflectance values.
- Inspect point count, attribute types, missing values, and descriptive statistics.
- Calculate spatial extent and distance from the LiDAR sensor.
- Visualize the point cloud in 2D with Matplotlib and in 3D with Open3D.
- Filter points to a 20-meter radius around the sensor.
- Compare point counts at voxel sizes of 0.10, 0.20, 0.50, and 1.00 meters.

## Visualizations

### Bird's-Eye View

![KITTI LiDAR bird's-eye view](../outputs/figures/project_01/birds_eye_view.png)

### Distance Distribution

![Distribution of LiDAR return distances](../outputs/figures/project_01/distance_distribution.png)

### Reflectance Distribution

![LiDAR reflectance distribution](../outputs/figures/project_01/reflectance_distribution.png)

### Voxel Downsampling

![Effect of voxel size on point count](../outputs/figures/project_01/voxel_comparison.png)

## Outputs

- **Figures:** `outputs/figures/project_01/`
- **Processed point clouds:** `outputs/point_clouds/project_01/` (`filtered_20m.ply` and `downsampled_20cm.ply`)
- **Notebook:** `notebooks/01_LiDAR_Exploration.ipynb`

## Notes

This project analyzes a single LiDAR frame. Distance filtering and voxel downsampling reduce the number of points but can remove detail from small or distant structures. No automated object detection is performed.

**Next:** [Project 02 — Point Cloud Cleaning & Noise Removal](02_Noise_Removal.md)
