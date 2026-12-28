# OSFS-CASE1
Scientific image analysis and data management project

# OSFS – CASE 1
## Scientific Image Analysis and Data Management

### 1. Project Overview

This project focuses on the analysis of microscopy images using image processing and quantitative analysis methods.

The objective is to evaluate the images, organize the experimental data, document the methods and ensure the reproducibility of the analysis.

### 2. Objectives

- Analyze IHC and IF images.
- Measure stained surface areas.
- Evaluate fluorescence intensity.
- Assess cell viability.
- Identify and correct errors in measurement data.
- Compare the results and establish a collective verdict.
- Apply the FAIR principles to scientific data management.

### 3. Team Contributions

The project is divided into four responsibilities:

- Student A: Git and GitHub management, project organization and final documentation.
- Student B: IHC image analysis using Fiji and Colour Deconvolution.
- Student C: IF image analysis and VIAB cell counting.
- Student D: Python data verification, correction and visualization.

### 4. Methods

#### 4.1 IHC Analysis

Fiji is used to perform Colour Deconvolution with the H DAB vector.

A single threshold is selected for the nine images. The stained surface percentage is measured and recorded in Fiji results.csv.

Thresholds 0–75, 0–150 and the selected threshold are compared on one image.

#### 4.2 IF Analysis

The Split Channels function is used to separate the image channels.

The red channel is selected and the mean_red measurement is obtained without applying a threshold.

#### 4.3 VIAB Analysis

Green and red cells are counted using Analyze Particles.

The counting results are organized into four tables.

#### 4.4 Python Processing

Google Colab is used to inspect measurements_raw.csv, identify errors and correct them in a separate copy.

Four CSV files and two graphs are generated.

## 5. FAIR Grid – Research Data Management

| FAIR Principle | Objective | Application in the Project | Evidence |
|---|---|---|---|
| Findable | Make data easy to find. | Files are organized using clear and descriptive names. | Organized GitHub repository and file structure. |
| Accessible | Make data accessible to authorized users. | Project files are stored in the GitHub repository. | GitHub repository link and access permissions. |
| Interoperable | Ensure data can be used by different tools. | Measurements are saved in CSV format. | CSV files compatible with Fiji, Python and spreadsheet software. |
| Reusable | Allow data to be checked and reused. | Methods, parameters and data corrections are documented. | README, analysis parameters, original data and SHA-256 fingerprints. |

### 6. Results and Evidence

This section presents the results obtained by the four team members.

It includes:
- IHC measurements for nine images.
- IF measurements for three images.
- VIAB counting results for two images.
- Four CSV files.
- Two graphs.
- Fiji screenshots and supporting tables.

### 7. Comparison and Verdict

The team compares the results obtained through IHC, IF and VIAB analyses.

The final verdict is based on the experimental evidence and the consistency of the measurements.

Each conclusion must be supported by a documented result.

### 8. Limitations

Potential limitations include image quality, staining variability, threshold selection, segmentation errors and measurement uncertainty.

### 9. Reproducibility and Data Integrity

Git and GitHub are used to manage project versions and document changes.

SHA-256 fingerprints are used to verify the integrity of the original images.

Original images and source files must remain unchanged.

### 10. AI Assistance

Any use of artificial intelligence must be declared, including the tasks for which it was used.

AI-generated suggestions must be checked and validated by the students.

### 11. Conclusion

This project combines microscopy image analysis, quantitative measurements and scientific data management.

The use of Fiji, Python, Git and GitHub provides a structured workflow and supports data traceability and reproducibility.
