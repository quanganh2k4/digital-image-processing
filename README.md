# AttenST: Image Style Transfer - Research & Reproduction

## 1. Project Overview
This repository contains the research, experimentation, and reproduction of the **AttenST** framework for Image Style Transfer. 
This project was conducted as part of the **Image Analysis and Processing (MTH10317)** course at VNU-HCM University of Science.

## 2. Acknowledgements & Credits
* **Original Paper:** [AttenST: A Training-Free Attention-Driven Style Transfer Framework with Pre-Trained Diffusion Models](https://arxiv.org/abs/2503.07307) by Bo Huang, Wenlun Xu, Qizhuo Han, Haodong Jing, and Ying Li (2025).
* **Original Codebase:** [HuanBor/AttenST](https://github.com/HuanBor/AttenST)
* *Disclaimer: The core model architecture and pre-trained weights belong to the original authors. My work focuses on setting up the environment, reproducing the results, and analyzing the framework's efficiency for academic and research purposes.*

## 3. My Contributions
* Configured the Deep Learning environment to run the pre-trained Stable Diffusion XL (SDXL) based model.
* Conducted systematic experiments with various custom inputs (content and style images) to test the model's feature extraction and blending capabilities.
* Logged experiment configurations and execution metrics for further analysis.
* Synthesized the underlying concepts into a comprehensive academic report and presentation.

## 4. Results

### Style Transfer Demonstration
Here is a direct example of the style transfer process using custom inputs:

| Content Image | Style Image | Output Result |
| :---: | :---: | :---: |
| <img src="assets/content-3.jpg" width="250"> | <img src="assets/style-3.jpg" width="250"> | <img src="assets/content-3_style-3.png" width="250"> |

### Experiment Batches
Below is a broader demonstration of the style transfer outputs from my experiment batches.

![Batch Results Demo](result/grid_batch_1.png)

* **Experiment Grids:** You can view more batch results in `grid_batch_2.png`, `grid_batch_3.png`, and `grid_batch_4.png`.
* **Individual Outputs:** All single generated images for each content-style pair are stored in the [`result/`](result/) directory.
* **Experiment Logs:** Detailed execution logs and results data are recorded in [`ket_qua_full.csv`](ket_qua_full.csv).

## 5. Documents
All academic materials and detailed analyses related to this project are stored in the [`docs/`](docs/) directory:
* [Project Report (HTML Version)](AttenST.html)
* [Academic Report (PDF)](docs/MTH10317_Report.pdf)
* [Presentation Slides (PDF)](docs/MTH10317_Slide_Presentation.pdf)
