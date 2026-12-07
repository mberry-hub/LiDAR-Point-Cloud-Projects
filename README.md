# Automotive LiDAR Processing & 3D Perception

<p align="center">
  <img src="outputs/figures/project_02/before_after_cleaning.png" alt="Original vs SOR vs ROR LiDAR point clouds" width="100%">
</p>

A series of Python projects for processing automotive LiDAR point clouds from the KITTI Vision Benchmark Suite. The series starts with point-cloud exploration and cleaning and builds toward an integrated 3D perception pipeline.

## Project Index

| # | Project | Status |
|---|---|---|
| 01 | [Point Cloud Exploration](docs/01_Point_Cloud_Exploration.md) | Completed |
| 02 | [Point Cloud Cleaning & Noise Removal](docs/02_Noise_Removal.md) | In Progress |
| 03 | Ground Plane Segmentation | Planned |
| 04 | Obstacle Clustering | Planned |
| 05 | 3D Bounding Box Generation | Planned |
| 06 | Multi-frame LiDAR Visualization | Planned |
| 07 | Object Detection Evaluation | Planned |
| 08 | Integrated LiDAR Perception Pipeline | Planned |

## Dataset

The first two projects use Velodyne LiDAR point clouds from KITTI Raw Data, specifically the urban driving sequence `2011_09_26_drive_0048`. The notebooks analyze a single frame from this sequence. The raw sensor data is available separately from KITTI.

## Project 01 — Point Cloud Exploration

Explores how points are distributed in a LiDAR frame using a bird’s-eye view, distance and reflectance histograms, spatial filtering, and voxel downsampling. The notebook compares point counts across voxel sizes and illustrates how preprocessing can reduce detail on small or distant objects.

## Project 02 — Point Cloud Cleaning & Noise Removal

Compares statistical outlier removal (SOR) and radius outlier removal (ROR). The notebook analyzes nearest-neighbor distances, evaluates different filter settings, and measures how the share of removed points varies with distance from the sensor. Outputs include a side-by-side comparison of the original cloud and both filtered clouds, CSV summaries, and NumPy arrays of retained point indices.

## Repository Layout

- `notebooks/` contains the analysis notebooks.
- `outputs/figures/project_01/` contains the exploration figures.
- `outputs/figures/project_02/` contains the noise removal figures.
- `outputs/results/project_02/` contains the filter summaries and retained point indices.

## Technology Stack

Python, NumPy, Pandas, Matplotlib, and Open3D. The notebooks were developed in PyCharm and Jupyter Notebook.
