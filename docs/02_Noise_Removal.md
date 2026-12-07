# Project 02 — Point Cloud Cleaning & Noise Removal

[← Project Index](../README.md) · [View Jupyter Notebook](../notebooks/02_Noise_Removal.ipynb)

## Overview

Comparison of Statistical Outlier Removal (SOR) and Radius Outlier Removal (ROR) on a KITTI automotive LiDAR frame. The analysis examines local point spacing, filter sensitivity, and how the share of removed points changes with distance from the sensor.

## Methods

- Compute nearest-neighbor distances and inspect the distribution through the 99th percentile.
- Visualize unusually isolated points as candidates for further inspection.
- Apply **SOR** with 20 neighbors and `std_ratio=2.0`; compare ratios of 1.0, 1.5, 2.0, and 3.0.
- Apply **ROR** with at least 5 points inside a 0.50-meter radius; compare radii of 0.25, 0.50, 0.75, and 1.00 meters.
- Compare retained point counts and removal percentages across methods.
- Analyze removal rates by sensor-distance bands.
- Export cleaned point clouds, CSV summaries, and retained point indices.

## Visualization

### Original vs. SOR vs. ROR

![Original, statistical-filtered, and radius-filtered LiDAR point clouds](../outputs/figures/project_02/before_after_cleaning.png)

## Additional Figures

### Nearest-Neighbor Distance Distribution

![Nearest-neighbor distance distribution](../outputs/figures/project_02/nearest_neighbor_distances.png)

### SOR Parameter Comparison

![SOR parameter comparison](../outputs/figures/project_02/sor_parameter_comparison.png)

### ROR Parameter Comparison

![ROR parameter comparison](../outputs/figures/project_02/ror_parameter_comparison.png)

### Filter Comparison

![Comparison of original, SOR, and ROR retained point counts](../outputs/figures/project_02/filter_comparison.png)

### Point Removal by Distance

![Point removal by distance from the sensor](../outputs/figures/project_02/removal_by_distance.png)

## Outputs

- **Figures:** `outputs/figures/project_02/`
- **Cleaned point clouds:** `outputs/point_clouds/project_02/` (`sor_cleaned.ply`, `ror_cleaned.ply`)
- **Statistics and retained indices:** `outputs/results/project_02/`
- **Notebook:** `notebooks/02_Noise_Removal.ipynb`

## Notes

Spatial outliers are not necessarily sensor errors. Sparse returns from distant or small objects may be removed even when valid. The filter comparison should therefore consider geometric preservation as well as the percentage of points removed.

**Next:** Project 03 — Ground Plane Segmentation
