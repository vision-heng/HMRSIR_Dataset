<div align="center">

<h1 align="center">🛰️ HMRSIR-V2 Dataset 🛰️</h1>

<h3>High-Resolution Multimodal Remote Sensing Image Registration Benchmark Across Five Cross-Modal Scenarios</h3>

[Heng Yan](https://scholar.google.ch/citations?user=XOk4Cf0AAAAJ&hl=zh-CN&oi=ao)<sup>a</sup>, [Ailong Ma](https://scholar.google.com/citations?user=GPjZ_2gAAAAJ&hl=en)<sup>a *</sup>, [Yanfei Zhong](https://scholar.google.com/citations?user=Fm7XZ5AAAAAJ&hl=en)<sup>a</sup>

<sup>a</sup> State Key Laboratory of Information Engineering in Surveying, Mapping, and Remote Sensing (LIESMARS), Wuhan University

<p align="center">
  <a href="https://doi.org/10.1109/TGRS.2026.3760521"><img src="https://img.shields.io/badge/IEEE_TGRS_2026-10.1109%2FTGRS.2026.3760521-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE TGRS 2026"></a>
  <a href="https://doi.org/10.1109/TGRS.2024.3514305"><img src="https://img.shields.io/badge/IEEE_TGRS_2024-10.1109%2FTGRS.2024.3514305-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE TGRS 2024"></a>
  <img src="https://img.shields.io/badge/Modalities-5_Scenarios-0D9488?style=flat-square" alt="5 Modalities">
  <img src="https://img.shields.io/badge/Aligned_Pairs-25,912-2563EB?style=flat-square" alt="25,912 Pairs">
  <img src="https://img.shields.io/badge/Patch_Size-512×512-7C3AED?style=flat-square" alt="512x512">
  <img src="https://img.shields.io/badge/License-Academic_Only-DC2626?style=flat-square" alt="Academic Only">
</p>

</div>

---

## 🛎️ Updates
* **`Dec 2026`**: Our paper ***"Self-Supervised Modality Correlation Learning for Multimodal Remote Sensing Image Registration"*** has been accepted by ***IEEE Transactions on Geoscience and Remote Sensing (TGRS)*** ([DOI: 10.1109/TGRS.2026.3760521](https://doi.org/10.1109/TGRS.2026.3760521)), and the **HMRSIR-V2** benchmark dataset covering five cross-modal scenarios has been released!
* **`Dec 2024`**: Our paper ***"Progressive Symmetric Registration for Multimodal Remote Sensing Imagery"*** has been published in ***IEEE Transactions on Geoscience and Remote Sensing (TGRS)*** ([DOI: 10.1109/TGRS.2024.3514305](https://doi.org/10.1109/TGRS.2024.3514305)).

---

## ✨ Highlights

* 🌐 **Five Representative Cross-Modal Scenarios**: Systematically covers **`Optical–Optical`** (multi-temporal), **`Optical–SAR`**, **`Optical–TIR`**, **`Optical–LiDAR`**, and **`Optical–Map`** image registration tasks, capturing severe nonlinear radiometric differences (NRD), speckle noise, elevation/structural disparities, and temporal land-cover changes.
* 🎯 **High Spatial Resolution & Large Scale**: Comprises **`25,912`** pre-aligned high-resolution patch pairs (`512 × 512` pixels) spanning fine-grained spatial resolutions (`0.3 m`, `0.5 m`, `1.0 m`, and drone-borne imagery) across diverse urban, port, industrial, residential, and vegetated scenes in New Zealand, the Netherlands, and Germany.
* 📐 **Strict Non-Overlapping `8:1:1` Spatial Partition**: Partitioned spatially by geographic regions or building blocks into **`20,474`** training, **`2,582`** validation, and **`2,856`** test pairs (`8:1:1` ratio), preventing spatial data leakage and enabling rigorous out-of-region evaluation.
* 💎 **Broad Downstream Generalizability**: Serves as a unified benchmark for **multimodal remote sensing image registration**, **cross-modal keypoint/feature matching**, **self-supervised modality correlation learning**, and **multimodal image fusion**.

<p align="center">
  <img src="./figure/overall.png" alt="Overview of HMRSIR-V2 Benchmark Dataset" width="98%">
</p>

---

## 📊 Dataset Specifications & Construction Details

### Summary of the Five Sub-Datasets

| Sub-Dataset | Sensor Modalities | Study Area | Upstream Source & Year | Spatial Resolution | Patch Size | Train | Val | Test | Total Pairs |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Optical–Optical** | Multi-temporal Aerial Optical | Christchurch, New Zealand | WHU Building [1] (2018 & 2020) | `0.3 m` (from `0.075 m`) | `512 × 512` | 5,436 | 704 | 978 | **7,118** |
| **Optical–SAR** | Optical & Polarimetric SAR | Port of Rotterdam, Netherlands | SpaceNet 6 [2] (2020) | `0.5 m` | `512 × 512` | 2,183 | 272 | 272 | **2,727** |
| **Optical–TIR** | Drone RGB & Thermal Infrared | Karlsruhe, Germany | TBBR [3] (2019) | Cropped `1300²` → `512²` | `512 × 512` | 3,776 | 472 | 472 | **4,720** |
| **Optical–LiDAR** | Orthophoto & LiDAR DEM | North Rhine-Westphalia, Germany | GeoNRW [4] (2020) | `1.0 m` | `512 × 512` | 4,299 | 537 | 537 | **5,373** |
| **Optical–Map** | Aerial Optical & Vector Map | Christchurch, New Zealand | Aerial (2012) [1] & OSM [5] | `0.3 m` | `512 × 512` | 4,780 | 597 | 597 | **5,974** |
| **Total (HMRSIR-V2)** | **5 Cross-Modal Scenarios** | **4 Regions / 3 Countries** | — | **`0.3 m – 1.0 m`** | **`512 × 512`** | **20,474** | **2,582** | **2,856** | **25,912** |

### Sub-Dataset Construction Protocols

* **a) Optical–Optical**: Two pre-aligned aerial images covering Christchurch, New Zealand, captured in 2018 and 2020 with a scene size of `68,989 × 58,954` pixels and an original spatial resolution of `0.075 m`. Following the settings in [1], the image pair is downsampled to `0.3 m` spatial resolution and partitioned into three non-overlapping geographic sections according to an `8:1:1` area ratio, yielding **5,436** training, **704** validation, and **978** test patch pairs (`512 × 512` pixels).
* **b) Optical–SAR**: Constructed from `0.5 m` spatial resolution polarimetric SAR (PolSAR) and optical imagery in SpaceNet 6 [2], covering the Port of Rotterdam in the Netherlands (`37,745 × 29,591` pixels). Using the same `8:1:1` spatial area partitioning protocol, **2,183** training, **272** validation, and **272** test patch pairs (`512 × 512` pixels) are cropped.
* **c) Optical–TIR**: Built upon 2,360 pairs of drone-borne RGB and thermal infrared (TIR) images (`2,680 × 3,370` pixels) selected from the TBBR dataset [3], captured in 2019 across six large building blocks east of the Market Square in downtown Karlsruhe, Germany. Each building block is split in an `8:1:1` ratio by image count; two non-overlapping `1,300 × 1,300` patches are cropped from each image and resized to `512 × 512` pixels, forming **3,776** training, **472** validation, and **472** test pairs.
* **d) Optical–LiDAR**: Derived from the GeoNRW dataset [4], which provides 7,783 pairs of `1.0 m` orthorectified aerial optical images and LiDAR-derived digital elevation models (DEMs) across urban areas of North Rhine-Westphalia, Germany. All tiles are stitched into two large mosaics, from which 20 representative sub-image pairs covering diverse urban layouts are selected, spatially divided into three sections (`8:1:1`), and cropped into **4,299** training, **537** validation, and **537** test pairs (`512 × 512` pixels).
* **e) Optical–Map**: Constructed from the 2012 Christchurch aerial optical imagery [1] and corresponding vector map renderings from OpenStreetMap (OSM) [5]. Following the same `8:1:1` spatial partitioning and cropping pipeline as the Optical–Optical subset, **4,780** training, **597** validation, and **597** test patch pairs (`512 × 512` pixels) are obtained.

---

## 🖼️ Multimodal Sample Gallery

Representative co-registered image pairs (`512 × 512` pixels) across the five cross-modal scenarios in **HMRSIR-V2** (sliding **left** reveals *Modality 1 / Optical*, sliding **right** reveals *Modality 2 / Target*):

> [!TIP]
> 🖱️ **Interactive Mouse-Draggable Slider**: GitHub Markdown displays smooth auto-sliding previews below. Click the badge or any sample pair to open the **[Interactive Drag-Slider Web Gallery](https://vision-heng.github.io/HMRSIR_Dataset/)** and freely drag the circular **`↔`** handle with your mouse!

### 1. Optical–Optical (Multi-Temporal Aerial Imagery · 0.3 m · Christchurch, NZ)
<p align="center">
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_opt"><img src="./figure/sliders/opt_opt_1.gif" alt="Opt-Opt 1" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_opt"><img src="./figure/sliders/opt_opt_2.gif" alt="Opt-Opt 2" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_opt"><img src="./figure/sliders/opt_opt_3.gif" alt="Opt-Opt 3" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_opt"><img src="./figure/sliders/opt_opt_4.gif" alt="Opt-Opt 4" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_opt"><img src="./figure/sliders/opt_opt_5.gif" alt="Opt-Opt 5" width="19%"></a>
</p>

### 2. Optical–SAR (Aerial Optical & Polarimetric SAR · 0.5 m · Port of Rotterdam, NL)
<p align="center">
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_sar"><img src="./figure/sliders/opt_sar_1.gif" alt="Opt-SAR 1" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_sar"><img src="./figure/sliders/opt_sar_2.gif" alt="Opt-SAR 2" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_sar"><img src="./figure/sliders/opt_sar_3.gif" alt="Opt-SAR 3" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_sar"><img src="./figure/sliders/opt_sar_4.gif" alt="Opt-SAR 4" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_sar"><img src="./figure/sliders/opt_sar_5.gif" alt="Opt-SAR 5" width="19%"></a>
</p>

### 3. Optical–TIR (Drone RGB & Thermal Infrared · 512×512 · Karlsruhe, DE)
<p align="center">
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_tir"><img src="./figure/sliders/opt_tir_1.gif" alt="Opt-TIR 1" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_tir"><img src="./figure/sliders/opt_tir_2.gif" alt="Opt-TIR 2" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_tir"><img src="./figure/sliders/opt_tir_3.gif" alt="Opt-TIR 3" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_tir"><img src="./figure/sliders/opt_tir_4.gif" alt="Opt-TIR 4" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_tir"><img src="./figure/sliders/opt_tir_5.gif" alt="Opt-TIR 5" width="19%"></a>
</p>

### 4. Optical–LiDAR (Orthorectified Optical & LiDAR DEM · 1.0 m · NRW, Germany)
<p align="center">
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_lidar"><img src="./figure/sliders/opt_lidar_1.gif" alt="Opt-LiDAR 1" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_lidar"><img src="./figure/sliders/opt_lidar_2.gif" alt="Opt-LiDAR 2" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_lidar"><img src="./figure/sliders/opt_lidar_3.gif" alt="Opt-LiDAR 3" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_lidar"><img src="./figure/sliders/opt_lidar_4.gif" alt="Opt-LiDAR 4" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_lidar"><img src="./figure/sliders/opt_lidar_5.gif" alt="Opt-LiDAR 5" width="19%"></a>
</p>

### 5. Optical–Map (Aerial Optical & OpenStreetMap · 0.3 m · Christchurch, NZ)
<p align="center">
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_map"><img src="./figure/sliders/opt_map_1.gif" alt="Opt-Map 1" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_map"><img src="./figure/sliders/opt_map_2.gif" alt="Opt-Map 2" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_map"><img src="./figure/sliders/opt_map_3.gif" alt="Opt-Map 3" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_map"><img src="./figure/sliders/opt_map_4.gif" alt="Opt-Map 4" width="19%"></a>
  <a href="https://vision-heng.github.io/HMRSIR_Dataset/#opt_map"><img src="./figure/sliders/opt_map_5.gif" alt="Opt-Map 5" width="19%"></a>
</p>

---

## 📥 Data Download

* To download the **HMRSIR-V2** dataset, please fill out this **[Request Form](https://docs.google.com/forms/d/e/1FAIpQLScQX3WY0v8KaiNK59KqaTWLH9SdNDDQmsRAFtBnDM3FiHZVyw/viewform?usp=publish-editor)**.
* **Note**: We collect brief applicant statistics (name, institution, email, and research purpose) strictly for academic usage tracking. **The Google Drive download link for all five multimodal sub-datasets will be provided immediately after submitting the form.**

```text
HMRSIR-V2 Dataset
│
├── Optical-Optical/
│   ├── train/          # 5,436 aligned pairs (512 × 512)
│   ├── val/            #   704 aligned pairs (512 × 512)
│   └── test/           #   978 aligned pairs (512 × 512)
├── Optical-SAR/
│   ├── train/          # 2,183 aligned pairs (512 × 512)
│   ├── val/            #   272 aligned pairs (512 × 512)
│   └── test/           #   272 aligned pairs (512 × 512)
├── Optical-TIR/
│   ├── train/          # 3,776 aligned pairs (512 × 512)
│   ├── val/            #   472 aligned pairs (512 × 512)
│   └── test/           #   472 aligned pairs (512 × 512)
├── Optical-LiDAR/
│   ├── train/          # 4,299 aligned pairs (512 × 512)
│   ├── val/            #   537 aligned pairs (512 × 512)
│   └── test/           #   537 aligned pairs (512 × 512)
└── Optical-Map/
    ├── train/          # 4,780 aligned pairs (512 × 512)
    ├── val/            #   597 aligned pairs (512 × 512)
    └── test/           #   597 aligned pairs (512 × 512)
```

---

## 📜 Citation

> [!IMPORTANT]
> If you find the **HMRSIR / HMRSIR-V2** dataset useful in your research, **we kindly encourage you to cite both of our *IEEE Transactions on Geoscience and Remote Sensing (TGRS)* papers** below:

```bibtex
@ARTICLE{Yan2026SMCL,
  author  = {Yan, Heng and Ma, Ailong and Zhong, Yanfei},
  title   = {Self-Supervised Modality Correlation Learning for Multimodal Remote Sensing Image Registration},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  year    = {2026},
  doi     = {10.1109/TGRS.2026.3760521}
}

@ARTICLE{Yan2024PSR,
  author  = {Yan, Heng and Ma, Ailong and Zhong, Yanfei},
  title   = {Progressive Symmetric Registration for Multimodal Remote Sensing Imagery},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {63},
  pages   = {1--17},
  year    = {2024},
  doi     = {10.1109/TGRS.2024.3514305}
}
```

---

## 🤝 Acknowledgments & Source Datasets

We sincerely thank the authors, research institutions, and open-data initiatives of the upstream aerial, SAR, thermal, LiDAR, and cartographic datasets upon which **HMRSIR-V2** is constructed. Researchers using specific subsets are also encouraged to acknowledge the corresponding source datasets:

1. **WHU Building Dataset / Christchurch Aerial Imagery** (*Optical–Optical* & *Optical–Map*):  
   S. Ji, S. Wei, and M. Lu, "Fully convolutional networks for multisource building extraction from an open aerial and satellite imagery data set," *IEEE Transactions on Geoscience and Remote Sensing*, vol. 57, no. 1, pp. 574–586, 2018.
2. **SpaceNet 6 Multi-Sensor All-Weather Mapping Dataset** (*Optical–SAR*):  
   J. Shermeyer, D. Hogan, J. Brown, A. Van Etten, N. Weir, F. Pacifici, R. Hansch, A. Bastidas, S. Soenen, T. Bacastow *et al.*, "SpaceNet 6: Multi-sensor all weather mapping dataset," in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)*, 2020, pp. 196–197.
3. **TBBR (Thermal Bridges on Building Rooftops) Dataset** (*Optical–TIR*):  
   Z. Mayer, Y. Hou, J. Kahn, T. Beiersdörfer, and R. Volk, "Thermal bridges on building rooftops—hyperspectral (RGB + thermal + height) drone images of Karlsruhe, Germany, with thermal bridge annotations," 2021.
4. **GeoNRW Dataset** (*Optical–LiDAR*):  
   G. Baier, A. Deschemps, M. Schmitt, and N. Yokoya, "GeoNRW," 2020. [Online]. Available: https://dx.doi.org/10.21227/s5xq-b822
5. **OpenStreetMap** (*Optical–Map*):  
   OpenStreetMap Contributors, Map data copyrighted by OpenStreetMap contributors and available from https://www.openstreetmap.org.

---

## 🛠️ Copyright

The copyright of **HMRSIR-V2** belongs to the **Intelligent Data Extraction, Analysis and Applications of Remote Sensing (RSIDEA)** academic research group, State Key Laboratory of Information Engineering in Surveying, Mapping, and Remote Sensing (LIESMARS), Wuhan University. The HMRSIR-V2 dataset is released **strictly for non-commercial academic and research purposes only**, and publications using the dataset should cite our *IEEE TGRS* papers above; <font color="red"><b>any commercial use is strictly prohibited.</b></font> Any secondary development or redistribution based on HMRSIR-V2 must obtain prior written consent from RSIDEA.

---

## 🙋 Q & A

***For any questions or feedback regarding the dataset, please [contact us](mailto:yanheng0903@gmail.com) at **yanheng0903@gmail.com**.***
