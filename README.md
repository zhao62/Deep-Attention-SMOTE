# Deep Attention SMOTE: Data augmentation with a learnable interpolation factor for imbalanced anomaly detection of gas turbines

*Dan Liu, Shisheng Zhong\*, Lin Lin, Minghang Zhao\*, Xuyun Fu, Xueyun Liu*  
*Harbin Institute of Technology*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.compind.2023.103972-blue)](https://doi.org/10.1016/j.compind.2023.103972)
[![Free PDF](https://img.shields.io/badge/PDF-Author's_Manuscript-brightgreen)](https://zhao62.github.io/Deep-Attention-SMOTE/Deep-Attention-SMOTE-Gas-Turbine-Liu-2023.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Deep-Attention-SMOTE/)
[![Journal](https://img.shields.io/badge/Computers_in_Industry_(Elsevier)-2023-orange)](https://doi.org/10.1016/j.compind.2023.103972)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Author's Manuscript)

* **Download Free PDF:** **[Deep-Attention-SMOTE-Gas-Turbine-Liu-2023.pdf](https://zhao62.github.io/Deep-Attention-SMOTE/Deep-Attention-SMOTE-Gas-Turbine-Liu-2023.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.compind.2023.103972)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Computers in Industry, Vol. 151, 103972 (2023), available online at https://doi.org/10.1016/j.compind.2023.103972. Made available under a [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) license for non-commercial use.*

---

## 🔍 Research Problem: Danger Areas in Imbalanced Anomaly Detection

In industrial **Prognostics and Health Management (PHM)** of aero gas turbines, operational data are heavily skewed toward healthy flights, while incipient abnormalities exhibit subtle variations that strongly overlap with normal states. 

Standard minority oversampling (SMOTE) generates synthetic samples by randomly interpolating between neighboring minority instances (`z_new = z + α(z̃ − z)`, with `α ~ U(0, 1)`). However, because interpolation factors are chosen at random, synthetic abnormal samples frequently fall into dense normal clusters—the so-called **"danger area"**—introducing noisy boundary points that mislead downstream classifiers.

<p align="center">
  <img src="fig1.png" alt="Fig. 1. 2D sketch maps of re-sampling and comparison between SMOTE and DA-SMOTE" width="80%">
</p>
<p align="center">
  <em>Fig. 1. Comparison between traditional random SMOTE interpolation (which easily falls into normal danger areas) and DA-SMOTE (which learns adaptive interpolation factors to steer synthetic samples away from normal clusters).</em>
</p>

---

## ⚙️ Methodology Overview (DA-SMOTE-ED)

To eliminate boundary noise while retaining rich majority information, we develop an attention-based hybrid re-sampling framework:

<p align="center">
  <img src="fig2.png" alt="Fig. 2. Overview of the proposed anomaly detection framework" width="82%">
</p>
<p align="center">
  <em>Fig. 2. Architecture of the anomaly detection framework integrating clustering-based under-sampling, DA-SMOTE-ED, and self-attention classification.</em>
</p>

1. **Information-Preserving Clustering Under-Sampling:** Rather than randomly deleting normal instances, K-Means clustering identifies representative cluster centers across majority samples, reducing class imbalance while preserving global operational distribution.
2. **Class-Separable Latent Mapping via Transformer Encoder–Decoder:** A multi-head self-attention Encoder–Decoder network maps under-sampled sequences into a latent feature space optimized via joint reconstruction and triplet-center losses, expanding inter-class margins.
3. **Learnable Interpolation Factor (DA-SMOTE):** Within the latent space, an attention sub-network dynamically predicts sample-specific interpolation factors (`α̂ ∈ (0, 1)`), actively guiding synthetic abnormal embeddings toward abnormal centers and away from majority clusters before decoding back to the original space.
4. **Self-Attention Classification (SANet):** A multi-head Transformer classifier is trained on the balanced, denoised dataset for end-to-end anomaly detection.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated on operational gas turbine flight monitoring data from an Asian airline and the modified benchmark **C-MAPSS** turbofan dataset (see full paper for detailed experiments, cluster sensitivity analyses, and t-SNE visualizations):

Qualitative Takeaways:
* **Steering Away from Majority Clusters:** Dynamically learning interpolation factors prevents synthetic minority samples from intruding into dense normal regions, overcoming the boundary-noise drawback of classical random SMOTE.
* **Hybrid Sampling Advantage:** Combining cluster-based representative selection with attention-guided latent oversampling achieves a better trade-off between retaining normal operating trends and enhancing fault detectability.
* **Cross-Disciplinary Applicability:** As a general-purpose re-sampling pipeline, **DA-SMOTE-ED** is directly applicable to **rotating machinery, aviation systems, wind power generation, medical diagnostics, credit fraud detection, and any highly imbalanced time-series domain suffering from inter-class overlap**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **Feature-level SMOTE (Expert Systems with Applications, 2024):** *Feature-level SMOTE: Augmenting fault samples in learnable feature space for imbalanced fault diagnosis of gas turbines* — [Project Page & Free PDF](https://zhao62.github.io/Feature-Level-SMOTE/)
* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **CCRL (Advanced Engineering Informatics, 2025):** *Continual contrastive reinforcement learning: Towards stronger agent for environment-aware fault diagnosis of aero-engines through long-term optimization under highly imbalance scenarios* — [Project Page & Free PDF](https://zhao62.github.io/Continual-Contrastive-Reinforcement-Learning/)
* **CUR-Estimator (Neurocomputing, 2025):** *CUR-Estimator: Towards reliable missing data imputation for aero-engine degradation process* — [Project Page & Free PDF](https://zhao62.github.io/CUR-Estimator/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)
* **DRSN (IEEE TII, 2020):** *Deep Residual Shrinkage Networks for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{liu2023deepattentionsmote,
  title={Deep attention SMOTE: Data augmentation with a learnable interpolation factor for imbalanced anomaly detection of gas turbines},
  author={Liu, Dan and Zhong, Shisheng and Lin, Lin and Zhao, Minghang and Fu, Xuyun and Liu, Xueyun},
  journal={Computers in Industry},
  volume={151},
  pages={103972},
  year={2023},
  publisher={Elsevier},
  doi={10.1016/j.compind.2023.103972}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Deep Attention SMOTE` · `SMOTE` · `Data Augmentation` · `Class Imbalance` · `Inter-Class Overlap` · `Anomaly Detection` · `Gas Turbine` · `PHM`
