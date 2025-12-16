# Deep Clustering Survey: From the Prior Perspective

## 🎥 Video Presentation
[![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Presentation-red?style=for-the-badge&logo=youtube)](https://youtu.be/syoKsFrWXhs)

**Watch the full presentation:** [https://youtu.be/syoKsFrWXhs](https://youtu.be/syoKsFrWXhs)

---

## CMPE 255 - Short Story Assignment

**Author:** Nitish  
**Course:** CMPE 255 - Data Mining  
**Topic:** A Survey on Deep Clustering: From the Prior Perspective

---

## 📄 Paper Information

- **Title:** A Survey on Deep Clustering: From the Prior Perspective
- **Authors:** Yiding Lu, Haobin Li, Yunfan Li, Yijie Lin, Xi Peng
- **Institution:** College of Computer Science, Sichuan University, China
- **Published:** arXiv:2406.19602v2 (July 2024)
- **Paper Link:** [https://arxiv.org/abs/2406.19602](https://arxiv.org/abs/2406.19602)

---

## 📋 Overview

This repository contains materials for the CMPE 255 Short Story Assignment based on the survey paper "A Survey on Deep Clustering: From the Prior Perspective." The paper provides a comprehensive review of deep clustering methods by categorizing them into **six types of prior knowledge**:

1. **Structure Prior** - Data structure assumptions (manifold, subspace learning)
2. **Distribution Prior** - Instances from different clusters follow distinct distributions
3. **Augmentation Invariance Prior** - Leveraging data augmentation techniques
4. **Neighborhood Consistency Prior** - Neighboring samples share similar cluster assignments
5. **Pseudo Label Prior** - High-confidence predictions as supervision signals
6. **External Knowledge Prior** - Textual descriptions and external information

---

## 🎯 Key Contributions of the Survey

- First comprehensive survey categorizing deep clustering from the **prior knowledge perspective**
- Identifies two evolution trends: 
  - **Mining to Constructing** priors
  - **Internal to External** knowledge
- Provides benchmark results on 5 widely-used datasets
- Covers 100+ deep clustering methods with detailed analysis

---

## 📁 Repository Structure

```
├── README.md                          # This file
├── 2406.19602v2.pdf                   # Original survey paper
├── deep_clustering_notebook.ipynb    # Comprehensive implementation notebook
├── INSTRUCTIONS.md                    # Step-by-step completion guide
├── slides/
│   └── slide_content.md              # Slide deck content/outline
│   └── deep_clustering_survey.pptx   # Presentation slides (create from outline)
├── video/
│   └── presentation_video.mp4        # 10-15 minute presentation video
└── images/
    └── [visualization images]        # Figures and diagrams
```

---

## 🔗 Links

| Resource | Link |
|----------|------|
| **Medium Article** | [To be published] |
| **SlideShare Presentation** | [To be published] |
| **Original Paper** | [arXiv:2406.19602](https://arxiv.org/abs/2406.19602) |
| **GitHub Repository** | [This repository] |

---

## 📊 Datasets Used in the Survey

| Dataset | Classes | Samples | Image Size |
|---------|---------|---------|------------|
| CIFAR-10 | 10 | 60,000 | 32×32 |
| CIFAR-100 | 20 | 60,000 | 32×32 |
| STL-10 | 10 | 13,000 | 96×96 |
| ImageNet-10 | 10 | 13,000 | 96×96 |
| ImageNet-Dogs | 15 | 19,500 | 96×96 |

---

## 📈 Key Metrics

The survey evaluates methods using three standard clustering metrics:
- **ACC (Accuracy)** - Clustering accuracy with optimal assignment
- **NMI (Normalized Mutual Information)** - Information-theoretic measure
- **ARI (Adjusted Rand Index)** - Similarity between clustering results

---

## 🏆 Top Performing Methods (from Survey)

| Method | Prior Type | CIFAR-10 ACC | Key Innovation |
|--------|------------|--------------|----------------|
| SCAN | Neighborhood | 88.3% | Semantic clustering with nearest neighbors |
| CC | Augmentation | 79.0% | Contrastive clustering |
| TCL | External | 88.7% | Text-guided clustering with CLIP |
| SPICE | Pseudo Label | 90.1% | Self-training with pseudo labels |

---

## 🔮 Future Research Directions

1. **Scalability** - Handling large-scale datasets efficiently
2. **Robustness** - Dealing with noisy and incomplete data
3. **Multi-modal Clustering** - Integrating diverse data types
4. **Theoretical Understanding** - Better analysis of deep clustering
5. **Real-world Applications** - Domain-specific adaptations

---

## 📚 References

```
@article{lu2024survey,
  title={A Survey on Deep Clustering: From the Prior Perspective},
  author={Lu, Yiding and Li, Haobin and Li, Yunfan and Lin, Yijie and Peng, Xi},
  journal={arXiv preprint arXiv:2406.19602},
  year={2024}
}
```

---

## 📝 Assignment Deliverables Checklist

- [x] GitHub repository with public access
- [x] Proper README file
- [ ] Medium article (published)
- [ ] SlideShare presentation (published)
- [ ] 10-15 minute video presentation
- [ ] All links submitted to spreadsheet

---

## 📧 Contact

For questions about this assignment, please contact the repository owner.

---

*This repository is created for educational purposes as part of CMPE 255 coursework at San Jose State University.*
