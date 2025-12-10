# PointCloud-PowerLine-Detection
Abstract / Technical Overview:
To address the challenge of automated safety inspection in power transmission scenarios, this project introduces a specialized structure-aware point cloud segmentation framework. The pipeline operates in two stages:
Semantic Extraction: Utilizing deep learning representations to precisely segment the tower main body, filtering out vegetation and noise.
Structural Diagnosis: A novel Slicing-based Centroid Analysis (SCA) module is implemented. By computing the centroids of hierarchical cross-sections and applying polynomial curve fitting to the spatial trajectory, the system establishes a digital baseline for the tower's posture. This allows for the immediate identification of structural anomalies, such as tilting or buckling, based on trajectory deviations.
<img width="1717" height="590" alt="image" src="https://github.com/user-attachments/assets/72112587-3004-475d-82c4-4f557adaf628" />
