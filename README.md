# SFCF-Net
##Project Introduction
<img width="1125" height="391" alt="image" src="https://github.com/user-attachments/assets/3e8d1d10-46ce-4816-aab3-487421fc421b" />
Abstract—Remote sensing change detection (RSCD) is an important technique for extracting information about changes to the surface from bi-temporal remote sensing images. However, existing RSCD datasets are primarily based on satellite images, and those built from high-resolution UAV images are scarce. Therefore, this paper proposes a high-resolution, UAV-based change detection dataset (UAV-CD). Due to the high resolution of UAV images, more noise is introduced in the form of shadows, lighting variations and fine-grained detail changes, making high-resolution UAV image change detection methods more susceptible to such noise and reducing detection accuracy. To overcome these challenges, we propose SFCF-Net. This introduces a Single-scale Global Feature Enhancement Module (SGFEM) to capture global contextual information from a single-scale perspective. The Multi-scale Dynamic Feature Integration Module (MDFIM) dynamically integrates semantic and structural information at different scales to effectively mitigate the problem of semantic inconsistency in single-scale features. The Multi-receptive Field Local Feature Fusion Module (MFLFM) aggregates local detail information through multi-scale convolutions to compensate for the lack of edge detail perception in global modelling. Experimental results on the UAV-CD, LEVIR-CD and CDD datasets demonstrate that SFCF-Net outperforms other baseline change detection networks, achieving detection accuracies of 92.73%, 92.95% and 90.84% respectively.
##Datasets

### 1. 数据集概述（Dataset Overview）
#### 核心信息
- **覆盖区域**：青岛崂山区
- **图像对数量**：1028
- **图像大小**：512×512
- **分辨率**：0.06 
- **时间跨度**：1年
- **划分**：train:val:test=8:1:1
- **实例**：<img width="512" height="512" alt="297" src="https://github.com/user-attachments/assets/f3601fc7-2072-4586-8be4-f7944891e844" /><img width="512" height="512" alt="297" src="https://github.com/user-attachments/assets/8a86f2a6-2016-472d-a9a0-2e6d94ea61a9" />


### 2. 数据获取（Data Access）
#### 2.1 下载方式

