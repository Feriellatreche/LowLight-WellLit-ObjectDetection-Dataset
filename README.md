
# Low-Light and Well-Lit Object Detection Dataset

## Overview

This project focuses on preparing a paired image dataset for object detection under different lighting conditions.

The dataset contains images representing the same scenes under two illumination conditions:
- **Low-Light:** Images captured under low-light conditions.
- **Well-Lit:** Images captured under normal or well-lit conditions.

The purpose is to provide an organized and annotated dataset for future object detection experiments under varying lighting conditions.

## Target Object Classes

The dataset contains four object detection classes:

| Class ID | Class Name |
|----------|------------|
| 0 | phone |
| 1 | cup |
| 2 | plate |
| 3 | book |

Lighting conditions are treated separately from object detection classes.

## Dataset Description

The planned dataset consists of:

- 200 paired scenes.
- 200 Low-Light images.
- 200 Well-Lit images.
- 400 images in total.

Each scene is represented by two images captured under different lighting conditions.

## Image Naming Convention

The filenames follow a simple naming convention:

| Scene ID | Well-Lit Image | Low-Light Image |
|----------|----------------|-----------------|
| 6 | 6.jpg | 6L.jpg |
| 7 | 7.jpg | 7L.jpg |
| 8 | 8.jpg | 8L.jpg |

**Naming rules:**
- A filename without `L` represents a Well-Lit image.
- A filename ending with `L` represents a Low-Light image.
- Images sharing the same numerical identifier belong to the same scene pair.

## Dataset Organization

The original dataset is organized into three subsets:

```text
Dataset/
├── train/
│   ├── Low_Light/
│   └── Well_Lit/
├── valid/
│   ├── Low_Light/
│   └── Well_Lit/
├── test/
│   ├── Low_Light/
│   └── Well_Lit/
└── Data_collection.pdf
```

## Dataset Splitting

The planned splitting strategy follows a 70% / 20% / 10% ratio:

| Subset | Scene Pairs | Images |
|--------|-------------|--------|
| Train | 140 | 280 |
| Valid | 40 | 80 |
| Test | 20 | 40 |
| **Total** | **200** | **400** |

**Important:** Paired images from the same scene must remain in the same subset to preserve the correspondence between lighting conditions and prevent data leakage.

## Data Annotation

Object annotations are prepared using **Roboflow**.

Each target object is labeled with a bounding box and assigned to one of the four object classes:

- phone
- cup
- plate
- book

The same class definitions are used for both lighting conditions.

## Dataset Export

The dataset is intended for export in YOLO format, including:
- Images
- Bounding-box annotation files
- Dataset configuration file (`data.yaml`)

## Tools

- **Roboflow:** Image annotation and dataset management.
- **YOLO Format:** Object detection annotation format.
- **GitHub:** Project version control and sharing.

## Project Scope

This repository focuses on dataset preparation, including image collection, organization, annotation, splitting, and export.

Model training and performance evaluation are outside the scope of this repository.

## Author

**Feriel Latreche**

## Academic Context

University of El Oued  
Faculty of Exact Sciences  
Computer Science Department
