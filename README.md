# India Cell Tower Geographic Clustering Using DBSCAN

## Project Overview

This project applies **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** to geographical cell tower data from India.

The main objective is to identify geographical clusters of cell towers, discover areas with high tower concentration, and detect isolated locations using an unsupervised machine learning approach.

The project also uses the **K-Distance Graph and KneeLocator** to estimate an appropriate epsilon (`eps`) value for DBSCAN.

## Objectives

- Identify geographical patterns in cell tower distribution.
- Discover dense geographical regions.
- Detect isolated cell tower locations.
- Estimate the optimal epsilon value using the Elbow Method.
- Apply DBSCAN for geographical clustering.
- Visualize the clustering results.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- KneeLocator

## Algorithm

**DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**

DBSCAN groups data points based on their density and identifies outliers as noise.

Parameters:
- `eps`: Maximum neighbourhood distance.
- `min_samples`: Minimum number of points required to form a dense region.

This project uses Haversine distance to calculate geographical distances between latitude and longitude coordinates.

## Project Workflow

1. Import Necessary Modules
2. Dataset Loading
3. Feature Selection (Latitude and Longitude)
4. Optimal Epsilon Estimation using K-Distance Graph
5. Real DBSCAN Model with Optimal Epsilon
6. Cluster Visualization
7. Cluster and Noise Point Analysis
8. Export Clustered Dataset

## Optimal Epsilon Selection

The K-Distance Graph is used to estimate a suitable epsilon value.

The KneeLocator library helps identify the elbow point in the sorted nearest-neighbour distances.

This provides a data-driven starting point for selecting the DBSCAN epsilon parameter.

## Real-World Applications

- Telecom network planning.
- Identifying geographical tower density.
- Understanding infrastructure distribution.
- Detecting isolated infrastructure locations.
- Supporting geographical coverage analysis.

## Dataset

The project uses an India Cell Tower geographical dataset in CSV format.

**Features used:**
- Latitude (`lat`)
- Longitude (`long`)

Note: The dataset is not included in this repository because of its large file size.

## How to Run

1. Clone this repository:

   `git clone YOUR_GITHUB_REPOSITORY_URL`

2. Install the required libraries:

   `pip install pandas numpy matplotlib scikit-learn kneed`

3. Open the notebook in Google Colab or Jupyter Notebook.

4. Upload the CSV dataset.

5. Run the notebook cells in the given order.

## Project Outcome

The project demonstrates how DBSCAN can be applied to real-world geographical data to discover density-based clusters and identify noise points.


BCA | Artificial Intelligence and Robotics

GitHub: [@vibhasree792007-pixel](https://github.com/vibhasree792007-pixel)
