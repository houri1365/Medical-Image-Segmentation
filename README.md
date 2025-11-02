# 🧠 Brain MRI Segmentation  
### (FLAIR Abnormality Detection)

This repository contains deep learning experiments for **automatic brain tumor segmentation on MRI images**, using several encoder–decoder architectures (**U-Net**, **U-Net++**, **FPN**) with different backbones.

---

## 🔬 What FLAIR Is
- **FLAIR** (Fluid-Attenuated Inversion Recovery) is a type of **T2-weighted MRI sequence**.  
- It’s optimized to **null the bright signal of CSF (cerebrospinal fluid)**, making other fluid-containing abnormalities (e.g., edema, demyelination, gliosis) stand out clearly.  
- It’s particularly valuable in detecting **white matter lesions** that may be hidden in conventional T2 MRI.

---

## 🧠 What “Abnormality Detection” Means
In medical imaging and deep learning contexts:
- It’s the process of **identifying regions that differ from normal brain tissue** — often hyperintense (bright) regions in FLAIR images.  
- These abnormalities can indicate:
  - 🧬 Tumors (e.g., gliomas)  
  - 🧩 Multiple sclerosis lesions  
  - 💥 Strokes or infarcts  
  - 💧 Edema or infections  
  - 🧠 Traumatic brain injury effects  

---

## 📊 Why It’s Important
- Essential for **early diagnosis and treatment planning** in brain disorders.  
- **Automating this detection** using AI improves accuracy, speed, and reproducibility over manual segmentation.

---

## 📚 Dataset  
**Name:** LGG MRI Segmentation  

This dataset contains **brain MRI images** together with **manual FLAIR abnormality segmentation masks**, obtained from **The Cancer Imaging Archive (TCIA)**.  
It includes **110 patients** from *The Cancer Genome Atlas (TCGA)* lower-grade glioma collection with FLAIR sequences and genomic cluster data available.

### 🧾 Publications Using This Dataset
- Mateusz Buda, Ashirbani Saha, Maciej A. Mazurowski,  
  *“Association of genomic subtypes of lower-grade gliomas with shape features automatically extracted by a deep learning algorithm.”*  
  _Computers in Biology and Medicine_, 2019.  
- Maciej A. Mazurowski et al.,  
  *“Radiogenomics of lower-grade glioma: algorithmically-assessed tumor shape is associated with tumor genomic subtypes and patient outcomes in a multi-institutional study with The Cancer Genome Atlas data.”*  
  _Journal of Neuro-Oncology_, 2017.

### 📋 Dataset Summary
| Attribute | Description |
|------------|--------------|
| 🧩 Modality | FLAIR MRI |
| 🧬 Labels | Manual abnormality masks |
| 👩‍⚕️ Patients | 110 |
| 📄 Metadata | `data.csv` (contains genomic clusters and patient-level information) |

**Source:** (https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation)

---

## 🧩 Model Comparison & Results

| Rank | Model | Dice | IoU | Inference Time (s) |
|------|--------|------|-----|-------------------|
| 🥇 1 | U-Net (ResNet-101) | **0.9113** | **0.8841** | 6.51 |
| 🥈 2 | FPN (EfficientNet-B7) | 0.9093 | 0.8789 | **4.91** |
| 🥉 3 | U-Net++ (EfficientNet-B7) | 0.9073 | 0.8802 | 7.43 |
| 4 | U-Net (MobileOne-S4) | 0.9070 | 0.8786 | **4.10** |
| 5 | U-Net (SegFormer Encoder) | 0.9059 | 0.8781 | 17.60 |
| 6 | FPN (ResNet-101) | 0.8859 | 0.8545 | 4.03 |

**Metric Definitions:**

Dice = 2 × |Prediction ∩ Ground Truth| / (|Prediction| + |Ground Truth|)

IoU = |Prediction ∩ Ground Truth| / |Prediction ∪ Ground Truth|

---

## 🔍 Key Insights
- **U-Net++ (ResNet-101)** achieved the **highest Dice and IoU**, offering the best segmentation accuracy.  
- **FPN (EfficientNet-B7)** delivered nearly equivalent results with **faster inference time**.  
- **SegFormer Encoder** performed competitively but was **slower**, limiting real-time applicability.

---

**Author:** [Houri Razavi]  
**Contact:** [hourirazavi@gmail.com]  
**GitHub:** [github.com/houri1365]

