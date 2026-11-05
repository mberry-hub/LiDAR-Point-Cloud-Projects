
# Automotive LiDAR Processing & 3D Perception with Python

A progressive collection of hands-on projects exploring LiDAR point cloud processing, visualization, segmentation, and 3D object detection using Python and the KITTI Vision Benchmark dataset.

The goal of this repository is to develop practical experience with LiDAR data and build an understanding of the techniques used in autonomous vehicle perception systems.

Each project builds on previous work, progressing from exploratory data analysis to an integrated LiDAR perception pipeline.


# Project 01: KITTI LiDAR Point Cloud Explorer

## Overview

This project performs exploratory data analysis (EDA) on automotive LiDAR point cloud data from the KITTI Vision Benchmark.

The objective is to understand the structure, spatial distribution, and characteristics of LiDAR measurements through descriptive statistics, visualization, spatial filtering, and voxel downsampling.

The analysis focuses on a single LiDAR frame captured from an autonomous driving research vehicle.

## Dataset

**Source:** KITTI Vision Benchmark Suite

**Recording:** `2011_09_26_drive_0048`

**Category:** City

**Sensor:** Velodyne HDL-64E LiDAR

**Format:** Binary point cloud (.bin)

**Recording length:** 28 frames

**Dataset website:** https://www.cvlibs.net/datasets/kitti/

Each LiDAR point contains four attributes:

| Attribute | Description |
|-----------|-------------|
| X | Forward/backward position (meters) |
| Y | Left/right position (meters) |
| Z | Vertical position (meters) |
| Reflectance | LiDAR return reflectance value |

The dataset uses coordinates relative to the LiDAR sensor.

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Open3D

## Methodology

### 1. Data Loading and Inspection

Loaded KITTI binary point cloud data into a NumPy array and converted it to a Pandas DataFrame.

Examined:

- Point count and array dimensions
- Data types
- XYZ coordinates and reflectance
- Missing and non-finite values
- Duplicate records

### 2. Descriptive Statistics

Calculated statistical summaries of the point cloud, including:

- Minimum and maximum values
- Mean and median
- Standard deviation
- Spatial extent
- Euclidean distance from the LiDAR sensor

### 3. Point Cloud Visualization

Created 2D visualizations using Matplotlib and interactive 3D visualizations using Open3D.

Visualizations included:

- Bird's-eye view of the point cloud
- Distance distribution histogram
- Reflectance distribution histogram
- Height-colored 3D point cloud

### 4. Spatial Filtering

Applied a distance-based filter to retain points located within 20 meters of the LiDAR sensor.

Compared the number of points before and after filtering.

### 5. Voxel Downsampling

Applied voxel grid downsampling to reduce point cloud density.

Compared voxel sizes of:

- 0.10 meters
- 0.20 meters
- 0.50 meters
- 1.00 meters

Evaluated how voxel size affects the number of retained points and the level of geometric detail.

---

## Results and Visualizations

### 1. Bird's-Eye View

Top-down visualization of the LiDAR point cloud using X and Y coordinates, with points colored by their Z values.

![KITTI LiDAR Bird's-Eye View](outputs/figures/birds_eye_view.png)

### 2. Distance Distribution

Histogram showing the distribution of point distances from the LiDAR sensor.

![LiDAR Distance Distribution](outputs/figures/distance_distribution.png)

### 3. Reflectance Distribution

Histogram showing the frequency distribution of LiDAR reflectance measurements.

![LiDAR Reflectance Distribution](outputs/figures/reflectance_distribution.png)

### 4. Voxel Downsampling Comparison

Comparison of point counts after applying different voxel grid sizes.

![Voxel Downsampling Comparison](outputs/figures/voxel_comparison.png)

---





## Project Structure

```text
LiDAR/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_point_cloud_exploration.ipynb
│   ├── 02_noise_removal.ipynb
│   ├── 03_ground_segmentation.ipynb
│   ├── 04_obstacle_clustering.ipynb
│   ├── 05_bounding_boxes.ipynb
│   ├── 06_multiframe_visualization.ipynb
│   ├── 07_detection_evaluation.ipynb
│   └── 08_perception_pipeline.ipynb
├── src/
├── outputs/
│   ├── figures/
│   │   ├── birds_eye_view.png
│   │   ├── distance_distribution.png
│   │   ├── reflectance_distribution.png
│   │   └── voxel_comparison.png
│   ├── point_clouds/
│   └── results/
├── README.md
├── requirements.txt
└── .gitignore
```

Only completed notebooks and modules need to exist initially. Additional files will be added as the project series progresses.


## Limitations

This introductory project examines one LiDAR frame rather than the complete driving sequence.

The analysis focuses on point cloud exploration and preprocessing. It does not perform automated object detection or classification.

Voxel downsampling and spatial filtering reduce data volume but may remove details useful for identifying small or distant objects.

## Future Work

The next project will investigate point cloud cleaning and noise removal using statistical outlier removal and radius-based filtering.

Later projects will introduce:

- Ground plane segmentation
- Obstacle clustering
- 3D bounding boxes
- Multi-frame analysis
- Object detection evaluation
- Integrated LiDAR perception processing

