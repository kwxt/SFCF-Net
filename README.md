# SFCF-Net
## Project Introduction
<img width="1125" height="391" alt="image" src="https://github.com/user-attachments/assets/3e8d1d10-46ce-4816-aab3-487421fc421b" />
Abstract—Remote sensing change detection (RSCD) is an important technique for extracting information about changes to the surface from bi-temporal remote sensing images. However, existing RSCD datasets are primarily based on satellite images, and those built from high-resolution UAV images are scarce. Therefore, this paper proposes a high-resolution, UAV-based change detection dataset (UAV-CD). Due to the high resolution of UAV images, more noise is introduced in the form of shadows, lighting variations and fine-grained detail changes, making high-resolution UAV image change detection methods more susceptible to such noise and reducing detection accuracy. To overcome these challenges, we propose SFCF-Net. This introduces a Single-scale Global Feature Enhancement Module (SGFEM) to capture global contextual information from a single-scale perspective. The Multi-scale Dynamic Feature Integration Module (MDFIM) dynamically integrates semantic and structural information at different scales to effectively mitigate the problem of semantic inconsistency in single-scale features. The Multi-receptive Field Local Feature Fusion Module (MFLFM) aggregates local detail information through multi-scale convolutions to compensate for the lack of edge detail perception in global modelling. 

## Datasets
### 1. Dataset Overview
#### Key Information
- **Coverage Area**：Laoshan District, Qingdao
- **Number of Image Pairs**：1028
- **Image Size**：512×512
- **Resolution**：0.06 
- **Time Span**：1 year
- **Split**：train:val:test=8:1:1
- **Instances**：

<p align="center">
  <img src="https://github.com/user-attachments/assets/8a86f2a6-2016-472d-a9a0-2e6d94ea61a9" width="200" alt="T1">
  <img src="https://github.com/user-attachments/assets/f3601fc7-2072-4586-8be4-f7944891e844" width="200" alt="T2">
  <img src="https://github.com/user-attachments/assets/b26f7b3d-0a21-46b9-aea5-bca5196e1a66" width="200" alt="Label">
</p>
<p align="center">
  <em>说明：第一幅图为T1时期，第二幅图为T2时期，第三幅图为Label</em>
</p>

### 2. Data Access
#### 2.1 Download methods

