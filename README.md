# Medicinal Plant Leaf Dataset – Comprehensive Analysis

## Overview

This repository contains a comprehensive dataset analysis and characterization pipeline for a medicinal plant leaf image dataset comprising 13 medicinal plant species.

The project focuses on evaluating the dataset's structural organization, class distribution, image quality, data integrity, feature-space characteristics, inter-class similarity, and the distribution of original and augmented images.

A pretrained ResNet50 model is employed as a deep feature extractor to investigate the representation characteristics and separability of different medicinal plant species.

The analysis is implemented using Python in a Jupyter Notebook and is designed to generate statistical summaries, publication-quality figures, and CSV-based analytical results.

## Research Objectives

The primary objectives of this project are:

- Explore the directory structure and organization of the medicinal plant dataset.
- Visualize representative images from each medicinal plant species.
- Analyze the class-wise distribution of original images.
- Evaluate image quality through brightness, contrast, and sharpness measurements.
- Verify dataset integrity by identifying corrupted images, exact duplicates, and image resolution inconsistencies.
- Extract deep visual representations using pretrained ResNet50.
- Evaluate feature-space complexity using clustering metrics and class compactness.
- Investigate class separability using PCA, t-SNE, and UMAP.
- Examine inter-class relationships through cosine similarity analysis.
- Compare the class-wise distribution of original and augmented images.

## Dataset Information

The dataset consists of medicinal plant leaf images organized into species-specific directories.

- **Number of species:** 13
- **Dataset type:** Medicinal plant leaf images
- **Image format:** JPG, JPEG, and PNG
- **Dataset organization:** Class-wise directory structure
- **Feature extraction:** ImageNet-pretrained ResNet50

Each species is represented by an individual directory, where the directory name serves as the corresponding class label.

The notebook analyzes both the original dataset and a separately stored augmented dataset.

## Project Structure

```text
Medicinal-Plant-Leaf-Analysis/
│
├── medical-images-own.ipynb
│
├── README.md
│
├── outputs/
│   ├── Figure1_Representative_Species.png
│   ├── Figure2_Class_Distribution.png
│   ├── Figure4_Image_Quality_Assessment.png
│   ├── Figure7_PCA_tSNE_UMAP.png
│   ├── Figure8_Class_Similarity_Heatmap.png
│   │
│   ├── Table1_Medicinal_Plant_Species.csv
│   ├── Table3_Class_Distribution.csv
│   └── Table6_Dataset_Complexity_Metrics.csv
│
└── dataset/
    ├── Original_Dataset/
    │   ├── Species_01/
    │   ├── Species_02/
    │   └── ...
    │
    └── Augmented_Dataset/
        ├── Species_01/
        ├── Species_02/
        └── ...
```

*Note: The directory structure above is illustrative. The notebook currently uses Kaggle dataset paths, and the output directory must be created separately if you want to organize generated files inside `outputs/`.*

## Methodology

### Step 1: Dataset Directory Exploration

Examines the dataset directory structure, including class folders and representative image filenames.

### Step 2: Representative Image Visualization

Displays one randomly selected representative leaf image from each of the 13 medicinal plant species.

The resulting visualization provides an overview of the visual characteristics and morphological differences between species.

### Step 3: Class-wise Dataset Summary

Generates a class-wise summary containing:

- Class ID
- Scientific name
- Folder name
- Number of original images

The resulting table is exported as a CSV file.

### Step 4: Class Distribution Analysis

Evaluates the distribution of original images across the medicinal plant species.

A bar chart is generated to illustrate the number of images available in each category and identify potential class imbalance.

### Step 5: Image Quality Assessment

Evaluates image quality using three quantitative measurements:

| Metric | Measurement |
|---|---|
| Brightness | Mean grayscale intensity |
| Contrast | Standard deviation of grayscale intensity |
| Sharpness | Variance of Laplacian |

Histograms and kernel density estimation (KDE) curves are used to visualize the distributions of these measurements.

### Step 6: Dataset Integrity Verification

Performs dataset integrity checks using:

- Corrupted image detection.
- Exact duplicate identification using MD5 hashing.
- Image resolution consistency analysis.

The notebook reports the total number of images, corrupted images, exact duplicates, resolution consistency, and detected image resolutions.

### Step 7: Deep Feature Extraction and Dataset Complexity Analysis

Uses ImageNet-pretrained ResNet50 as a feature extractor.

**Feature extraction configuration:**

- Architecture: ResNet50
- Pretrained weights: ImageNet
- Classification head: Removed
- Global average pooling: Enabled
- Input image resolution: 224 × 224
- Feature representation: 2048-dimensional vector

The extracted feature representations are used for:

- K-means clustering.
- Silhouette score calculation.
- Davies–Bouldin index calculation.
- Calinski–Harabasz index calculation.
- Class centroid computation.
- Class compactness analysis.

The analysis identifies the most compact and least compact species in the extracted feature space.

### Step 8: Feature Space Visualization

Investigates the distribution and separability of the extracted ResNet50 representations using three dimensionality reduction techniques:

1. **Principal Component Analysis (PCA):** Linear dimensionality reduction.
2. **t-distributed Stochastic Neighbor Embedding (t-SNE):** Nonlinear visualization of local neighborhood structures.
3. **Uniform Manifold Approximation and Projection (UMAP):** Nonlinear manifold-based dimensionality reduction.

All three techniques project the high-dimensional feature representations into a two-dimensional space.

### Step 9: Inter-Class Similarity Analysis

Calculates class centroids using the extracted ResNet50 feature representations.

Cosine similarity is then calculated between class centroids to investigate inter-class visual representation similarities.

A hierarchically clustered similarity heatmap is generated to illustrate the relationships between medicinal plant species.

### Step 10: Original and Augmented Dataset Comparison

Compares the number of original and augmented images available for each medicinal plant species.

The analysis generates a class-wise comparison table containing:

- Class ID
- Medicinal plant species
- Number of original images
- Number of augmented images

The resulting table helps evaluate the distribution and balancing characteristics of the augmented dataset.

## Technologies and Libraries

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| TensorFlow / Keras | ResNet50 feature extraction |
| OpenCV | Image processing and quality assessment |
| NumPy | Numerical computation |
| Pandas | Dataset statistics and tabular analysis |
| Matplotlib | Data visualization |
| Seaborn | Similarity heatmap visualization |
| Scikit-learn | Clustering, metrics, and dimensionality reduction |
| SciPy | Statistical analysis and KDE |
| Pillow | Image loading and verification |
| UMAP-learn | Nonlinear dimensionality reduction |
| tqdm | Progress monitoring |

## Installation

Install the required Python packages:

```bash
pip install numpy pandas matplotlib seaborn
pip install tensorflow opencv-python
pip install scikit-learn scipy pillow tqdm
pip install umap-learn
```

## Execution Instructions

### Option 1: Google Colab

1. Open Google Colab.
2. Upload `medical-images-own.ipynb`.
3. Mount or upload the medicinal plant leaf dataset.
4. Update the dataset directory paths.
5. Execute the notebook cells sequentially.
6. Collect the generated figures and CSV files.

### Option 2: Kaggle Notebook

1. Open Kaggle Notebooks.
2. Add the medicinal plant leaf dataset as an input.
3. Upload the notebook.
4. Verify the dataset directory paths.
5. Execute all notebook cells sequentially.
6. Download the generated analytical outputs.

## Expected Outputs

The notebook generates the following analytical outputs:

| Output | Description |
|---|---|
| Figure 1 | Representative images of 13 medicinal plant species |
| Figure 2 | Original dataset class distribution |
| Figure 4 | Brightness, contrast, and sharpness distributions |
| Figure 7 | PCA, t-SNE, and UMAP feature-space visualizations |
| Figure 8 | ResNet50-based inter-class similarity heatmap |
| Table 1 | Class-wise original image summary |
| Table 3 | Original versus augmented image distribution |
| Table 6 | Dataset complexity and feature-space metrics |

Figures are saved at 600 DPI where specified in the notebook.

## Reproducibility Notes

- The notebook uses ImageNet-pretrained ResNet50 weights.
- A fixed random state of 42 is used for K-means, PCA, t-SNE, and UMAP configurations where specified.
- Image preprocessing follows the ResNet50 preprocessing function provided by TensorFlow Keras.
- Dataset paths must be updated according to the execution environment.
- The augmented dataset must be available separately for the final comparison stage.
- Some visualizations use randomly selected representative images, so their selection may vary between executions.

## Important Notes

This repository focuses on dataset characterization and feature-space analysis rather than developing or training a new classification architecture.

The clustering metrics and dimensionality reduction visualizations are intended to investigate the structure of pretrained feature representations. They should not be interpreted as direct evidence of supervised classification performance.

All reported numerical findings should be obtained by executing the notebook against the actual dataset.

## License and Citation

Please refer to the original medicinal plant leaf dataset repository for its licensing and citation requirements.

If you use this analysis pipeline or its generated results in academic research, please cite the original dataset and acknowledge the corresponding dataset authors.

---

**Project:** Medicinal Plant Leaf Dataset – Comprehensive Analysis  
**Implementation:** Python / Jupyter Notebook  
**Feature Extractor:** ImageNet-pretrained ResNet50  
**Primary Objective:** Dataset Characterization and Deep Feature-Space Analysis
