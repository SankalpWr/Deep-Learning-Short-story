# Deep-Learning-Short-story

# Medium Article - https://medium.com/@wahanesankalp29/from-molecules-to-models-foundation-models-in-molecular-property-prediction-c4377ba7a88f

# Video Presentation - https://drive.google.com/file/d/1ry1VGuGtG_4N_vhoHy_oWfBYewayz4fR/view?usp=sharing

# Presentation - https://docs.google.com/presentation/d/1u4rMCt7ODBc6Mq6Y5POPWELL73_SsdiQgV6b1QxWiw4/edit?usp=sharing





📘 Molecular Property Prediction in the Foundation Model Era
📌 Overview
This repository contains my short story assignment (research review + reproduction) on:

“A Systematic Survey and Benchmark of Deep Learning for Molecular Property Prediction in the Foundation Model Era (2026)”

The project explores how deep learning—especially foundation models—is transforming molecular property prediction across domains such as drug discovery, materials science, and chemistry automation.

🎯 Objectives
Understand the evolution of molecular AI

Analyze modern architectures (GNNs, Transformers, Foundation Models)

Study benchmarking challenges and evaluation methods

Reproduce a simplified experiment using molecular datasets

Present insights through:

Medium article

Slide deck

Video explanation

📂 Repository Structure
.
├── README.md
├── medium_article_link.txt
├── slides/
│   └── presentation.pdf
├── video/
│   └── presentation_link.txt
├── figures/
│   ├── figure1_evolution.png
│   ├── figure2_representations.png
│   ├── figure3_pipeline.png
│   ├── figure4_benchmarking.png
├── autoresearch/
│   └── experiment.ipynb
├── results/
│   └── results_analysis.png
🧠 Summary of the Paper
The paper provides a systematic survey of molecular property prediction methods, organized into four major paradigms:

Quantum Methods – highly accurate but computationally expensive
Descriptor-based ML – fast but limited generalization
Geometric Deep Learning – graph-based learning of molecular structure
Foundation Models – large-scale, multimodal pretrained models
It also highlights:

The importance of molecular representations (1D, 2D, 3D, multimodal)
Advances in model architectures (GNNs, Transformers, Hybrid models)
Critical flaws in benchmarking and evaluation
📊 Key Insights
Model performance is highly dependent on evaluation strategy

Random data splits often overestimate performance

Time-based splits provide more realistic evaluation

Foundation models enable few-shot learning and generalization

Future progress depends on:

Physics-aware learning

Uncertainty estimation

Better benchmarks

🧪 Reproduction Work
A simplified experiment was conducted using a molecular dataset to compare model performance.

Setup:
Dataset: MoleculeNet (or similar)

Models:

Random Forest (baseline)

Graph-based model (if implemented)

Evaluation:
Metrics: RMSE / Accuracy / ROC-AUC
Comparison of performance across models
Goal:
To demonstrate how model choice and data representation impact prediction performance.


This article presents:

A simplified explanation of the survey paper
Visual diagrams for better understanding
Insights and critical analysis
🎞️ Presentation Slides
Slides explaining:

Evolution of molecular AI
Model architectures
Benchmarking issues
Applications and future directions
📂 Located in /slides

🎥 Video Explanation
A 15–20 minute presentation explaining the paper and findings.



🖼️ Figures Included
Figure 1: Evolution of Molecular Property Prediction
Figure 2: Molecular Representation Modalities
Figure 3: End-to-End Pipeline
Figure 4: Benchmarking & Data Splitting Impact
⚠️ Challenges Identified
Poor dataset quality in benchmarks
Lack of realistic evaluation
Black-box nature of models
Limited real-world validation
🔮 Future Directions
Physics-aware machine learning
Uncertainty-calibrated models
Multimodal foundation models
Realistic benchmark ecosystems
📚 Reference
Li, Z. et al. (2026) A Systematic Survey and Benchmark of Deep Learning for Molecular Property Prediction in the Foundation Model Era arXiv:2604.16586

👤 Author
Sankalp Wahane, Course: Deep Learning Instructor: Vijay Eranti

