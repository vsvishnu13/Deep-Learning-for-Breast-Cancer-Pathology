# Deep Learning for Breast Cancer Pathology

## Pipeline Architecture

```mermaid
flowchart LR
    A[Tissue slide image] --> B[Week 1: cut into patches and fix colors]
    B --> C[Week 2: find immune cells]
    B --> D[Week 3: outline tumor and stroma]
    C --> E[Week 4: combine into a TIL score]
    D --> E
```

## Overview

Tumor-infiltrating lymphocytes (TILs) are immune cells that move into a tumor. In some breast cancers, more TILs is linked to better outcomes, so doctors want to measure them. Today a pathologist estimates it by eye, which is slow and varies between people.

**Our goal:** Build a pipeline that does it automatically.

## Project Roadmap

| Week | Theme | You will build |
| :--- | :--- | :--- |
| **1** | Digital pathology and image preprocessing | A patch extraction and stain-normalization pipeline |
| **2** | Cell detection with YOLO | A model that finds lymphocytes and plasma cells |
| **3** | Tissue segmentation with U-Net | A model that outlines tumor and stroma |
| **4** | TIL scoring and integration | An end-to-end pipeline that outputs a TIL score |
