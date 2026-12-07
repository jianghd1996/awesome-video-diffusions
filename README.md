# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-07 06:18:21

## 📰 Latest Updates

🚀 **[2026-02] Project Launched — v1.0**
- Adapted from [awesome-gaussians](https://github.com/limingwei/awesome-gaussians) framework for tracking video diffusion research
- **Unified CLI**: Single entry point `python main.py` with subcommands: `init`, `search`, `suggest`, `export-bib`, `readme`
- **Interactive Configuration Wizard**: Run `python main.py init` to set up keywords, domains, time range, and API keys step-by-step
- **Custom Time Range Filtering**: Support relative periods (`6m`, `1y`, `2y`) and absolute date ranges
- **Smart Link Extraction**: Automatically extracts and classifies GitHub, project page, dataset, video, demo, and HuggingFace links from paper abstracts
- **BibTeX Export**: Fetch BibTeX from arXiv and export to `.bib` files with category/date filters
- **LLM Keyword Suggestion**: Paste a few paper titles or arXiv IDs, and an LLM automatically generates optimized search keywords
- **arXiv Domain Filtering**: Restrict searches to specific arXiv categories (e.g., `cs.CV`, `cs.AI`, `cs.MM`)
- **16 Research Categories**: Comprehensive taxonomy covering T2V, I2V, video editing, controllable generation, world models, and more

- View detailed updates: [News.md](News.md) 📋

---

## Categories

- [3D-aware Video Generation](#3d-aware-video-generation) (14 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (46 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (341 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (15 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (126 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (15 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (33 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (111 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (51 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (133 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (240 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (52 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (16 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (87 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (128 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, video restoration, image-to-video, temporal consistency, benchmark, novel view, video enhancement  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: camera control, diffusion model, video diffusion, architecture, benchmark, novel view, dit, trajectory  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: video diffusion, benchmark, novel view, dit  
- **[WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969v2)**  
  Authors: Lifu Wei, Songhe Wang, Shixun Huang, Siyuan Chen, Heng Zhang, Weijia Zeng, Caoliwen Wang, Yuyang Wang, Kwang Moo Yi, Chuang Gan, Bo Dong, Xiao Cui, Chao Liu, David J. Miller, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00969v2.pdf)  
  Keywords: simulation, physics, physical simulation, novel view, video generation, physical, controllable, dynamics  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: multi-view video, efficient, video generation, dit, world model  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v3)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v3.pdf)  
  Keywords: layout, multi-view video, simulation, physics, video generation, dit, trajectory, dynamics  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v2)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v2.pdf)  
  Keywords: physical, multi-view video, video generation, dit  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: camera control, long video, video generation, novel view, physical, controllable, world model, interactive  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: 3d consistent, benchmark, dit  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: multi-view video, video diffusion, video generation, dit, diffusion transformer, controllable  

### Applications

- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, text-to-video, robotics, simulation, physics, world model, interactive  
- **[PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association](https://arxiv.org/abs/2612.06674v1)**  
  Authors: Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi, Tara Javidi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06674v1.pdf)  
  Keywords: autonomous driving, diffusion model, video diffusion, physics, dit  
- **[Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223v2)**  
  Authors: Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06223v2.pdf)  
  Keywords: robotics, architecture, efficient, dit  
- **[PRProducer: Automated Video Creation with a Human-Like Creative Workflow](https://arxiv.org/abs/2612.05608v1)**  
  Authors: Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng, Yixiao Fang, Xianfang Zeng, Yuchen Zhang, Yiying Yang, Tiehua Zhang, Gang Yu, Xingjun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05608v1.pdf)  
  Keywords: creative, dit, style, video generation, advertising  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: film, benchmark, video generation, dit, identity  
- **[3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822v2)**  
  Authors: Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03822v2.pdf)  
  Keywords: film, benchmark, dynamics, dit  
- **[DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation](https://arxiv.org/abs/2612.03782v1)**  
  Authors: Hefei Mei, Longrong Yang, Shanshan Zhao, Lunhao Duan, Qing-Guo Chen, Zhao Xu, Weihua Luo, Shengjie Jin, Minjing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03782v1.pdf)  
  Keywords: film, video generation, t2v  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: autoregressive, autonomous driving, diffusion model, video synthesis, simulation, video diffusion, evaluation, video generation, dit, distillation, controllable, world model, interactive  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: multi-modal, video editing, text-to-video, video diffusion, film, evaluation, benchmark, dit, diffusion transformer  
- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018v2)**  
  Authors: Chenxing Jiang, Zihao Yang, Zhaohai Li, Xinyu Fang, Shifeng Liu, Songtao Jiang, Shuming Liu, Xin Zhou, Zongchuang Zhao, Zichao Nie, Sibo Song, Sirui Zhao, Bang Zhang, Yawen Zeng, Shaofeng Zhang, Dayiheng Liu, Fei Huang, Yu Cheng, Bo Zheng, Xiaoyong Zhu, Houwen Peng, Zhibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02018v2.pdf)  
  Keywords: layout, creative, evaluation, benchmark, video generation, dit, physical, controllable  

### Architecture & Efficiency

*Showing the latest 50 out of 341 papers*

- **[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)**  
  Authors: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07941v1.pdf)  
  Keywords: denoising, architecture, dynamics, world model  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: architecture, survey, dit  
- **[Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940v1)**  
  Authors: Chengzu Li, Shasha Li, Seokhwan Kim, Hejie Cui, Ziyu Guo, Ivan Vulić, Igor Shelvinskyi, Anna Korhonen, Sercan O Arik  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06940v1.pdf)  
  Keywords: benchmark, video generation, dit  
- **[PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association](https://arxiv.org/abs/2612.06674v1)**  
  Authors: Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi, Tara Javidi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06674v1.pdf)  
  Keywords: autonomous driving, diffusion model, video diffusion, physics, dit  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: image-to-video, simulation, evaluation, benchmark, dit, physical, world model  
- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: autoregressive, diffusion model, video diffusion, architecture, efficient, dit, world model  
- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, video editing, denoising, efficient, video generation, dit  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, video diffusion, evaluation, video generation, dit, distillation, dynamics, interactive  
- **[Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223v2)**  
  Authors: Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06223v2.pdf)  
  Keywords: robotics, architecture, efficient, dit  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: camera control, diffusion model, video diffusion, architecture, benchmark, novel view, dit, trajectory  

### Audio & Multi-modal

- **[ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649v1)**  
  Authors: Xintao Pang, Wei Li, Sihan Huang, Ting Qiu, Luyi Han, Yue Sun, Cheng Lu, Aaron Fenster, Chan-Tong Lam, Tao Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05649v1.pdf)  
  Keywords: sound, architecture  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, diffusion model, denoising, streaming, sound, video generation, dit, trajectory  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: multi-modal, video editing, text-to-video, video diffusion, film, evaluation, benchmark, dit, diffusion transformer  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: body motion, denoising, avatar, audio-driven, benchmark, video generation, dit  
- **[GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215v1)**  
  Authors: Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00215v1.pdf)  
  Keywords: diffusion model, simulation, video diffusion, sound, dit, physical, world model  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: sound, video editing, video generation, dit  
- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: distillation, sound, efficient, video generation  
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v3)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text-to-video  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: layout, sound, physics, video generation, dit  
- **[StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation](https://arxiv.org/abs/2611.28902v2)**  
  Authors: Xinglong Xu, Yuxia Zhu, Siyuan Li, Lixu Tian, Xiaofei Zhao, Yuxin Liu, Caijun Jia, Jintao Chen, Bihui Yu, Alden Cai, Asher Qin, Jingxuan Wei, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28902v2.pdf)  
  Keywords: film, sound, benchmark, dit  

### Controllable Generation

*Showing the latest 50 out of 126 papers*

- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: camera control, diffusion model, denoising, video synthesis, video diffusion, video generation, identity  
- **[TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation](https://arxiv.org/abs/2612.06538v1)**  
  Authors: Zerui Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06538v1.pdf)  
  Keywords: simulation, physics, evaluation, benchmark, video generation, physical, trajectory  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: camera control, diffusion model, video diffusion, architecture, benchmark, novel view, dit, trajectory  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, dynamics, diffusion model, text-to-video, streaming, video diffusion, trajectory, distillation, world model  
- **[RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine](https://arxiv.org/abs/2612.05501v1)**  
  Authors: Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05501v1.pdf)  
  Keywords: diffusion model, video diffusion, video generation, dit, trajectory  
- **[EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088v1)**  
  Authors: Gen Li, Jian Wang, Chengan He, Taein Kwon, Federica Bogo, Siyu Tang, Javier Romero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05088v1.pdf)  
  Keywords: layout, camera control, diffusion model, video diffusion, video generation, dit  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, t2v, denoising, video diffusion, dit, trajectory, i2v  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: layout, denoising, streaming, video diffusion, benchmark, dit, diffusion transformer, world model, interactive  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, denoising, video diffusion, gesture, evaluation, benchmark, dit, action-conditioned, physical, trajectory, dynamics  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, diffusion model, denoising, streaming, sound, video generation, dit, trajectory  

### Human & Character Animation

- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: physical, image-to-video, simulation, physics, benchmark, physical simulation, video generation, dit, human motion, dynamics, i2v  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, denoising, video diffusion, gesture, evaluation, benchmark, dit, action-conditioned, physical, trajectory, dynamics  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: body motion, denoising, avatar, audio-driven, benchmark, video generation, dit  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: body motion, video diffusion, dit, trajectory, world model  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, physical, dynamics, avatar, streaming, video diffusion, dit, distillation, controllable, motion control  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, image-to-video, dit  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: diffusion model, denoising, avatar, audio-driven, simulation, streaming, video diffusion, benchmark, distillation, interactive  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: education, avatar, gesture, evaluation, benchmark, video generation  
- **[MAVE: Reconstructing Editable 3D Blockouts from Film Shots](https://arxiv.org/abs/2611.22464v2)**  
  Authors: Yifan Chang, Jian Yang, Jiangnan Shao, Xiaofeng Wang, Zhaoxin Fan, Renjing Xu, Ming Lu, Xingang Wang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22464v2.pdf) | [![GitHub](https://img.shields.io/github/stars/yfChang-cv/MAVE?style=social)](https://github.com/yfChang-cv/MAVE)  
  Keywords: layout, film, benchmark, video generation, dit, human motion  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: avatar, audio-driven, temporal consistency, evaluation, video generation, distillation  

### Image-to-Video Generation

- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, video restoration, image-to-video, temporal consistency, benchmark, novel view, video enhancement  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: image-to-video, simulation, evaluation, benchmark, dit, physical, world model  
- **[LayersAsFrames: Image Layer Decomposition as Video Generation](https://arxiv.org/abs/2612.06004v1)**  
  Authors: Raghudeep Gadde, Manushree Vasu, Varun Jampani, Deepti Ghadiyaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06004v1.pdf)  
  Keywords: diffusion model, image-to-video, video generation, dit, i2v  
- **[Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation](https://arxiv.org/abs/2612.05475v1)**  
  Authors: Yu-Feng Chen, Wei-Han Chen, Chun-Shien Lu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05475v1.pdf)  
  Keywords: image-to-video, i2v, video generation, dit  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: physical, image-to-video, simulation, physics, benchmark, physical simulation, video generation, dit, human motion, dynamics, i2v  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, t2v, denoising, video diffusion, dit, trajectory, i2v  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, text-to-video, image-to-video, evaluation, video generation  
- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: diffusion model, image-to-video, video diffusion, evaluation, video generation, dit, dynamics  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, diffusion model, text-to-video, image-to-video, video diffusion, video generation, dit, distillation  
- **[Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation](https://arxiv.org/abs/2612.01465v2)**  
  Authors: Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, Mengchen Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01465v2.pdf)  
  Keywords: t2v, benchmark, video generation, dit, i2v  

### Long Video Generation

*Showing the latest 50 out of 111 papers*

- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, video restoration, image-to-video, temporal consistency, benchmark, novel view, video enhancement  
- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: autoregressive, diffusion model, video diffusion, architecture, efficient, dit, world model  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, dynamics, diffusion model, text-to-video, streaming, video diffusion, trajectory, distillation, world model  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, text-to-video, image-to-video, evaluation, video generation  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: layout, denoising, streaming, video diffusion, benchmark, dit, diffusion transformer, world model, interactive  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, diffusion model, text-to-video, image-to-video, video diffusion, video generation, dit, distillation  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, diffusion model, denoising, streaming, sound, video generation, dit, trajectory  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: benchmark, long video, video generation, dit, world model  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: simulation, temporal consistency, benchmark, video generation, dit, video prediction, dynamics, world model  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: autoregressive, diffusion model, text-to-video, evaluation, distillation  

### Personalization & Customization

*Showing the latest 50 out of 51 papers*

- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: camera control, diffusion model, denoising, video synthesis, video diffusion, video generation, identity  
- **[Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation](https://arxiv.org/abs/2612.05610v1)**  
  Authors: Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05610v1.pdf)  
  Keywords: identity, benchmark, video generation  
- **[PRProducer: Automated Video Creation with a Human-Like Creative Workflow](https://arxiv.org/abs/2612.05608v1)**  
  Authors: Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng, Yixiao Fang, Xianfang Zeng, Yuchen Zhang, Yiying Yang, Tiehua Zhang, Gang Yu, Xingjun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05608v1.pdf)  
  Keywords: creative, dit, style, video generation, advertising  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: film, benchmark, video generation, dit, identity  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: layout, diffusion model, video diffusion, video generation, dit, identity, trajectory, controllable, motion control  
- **[Objev: A Unified Object-Centric Decision Model](https://arxiv.org/abs/2612.04416v1)**  
  Authors: Kaining Ying, Henghui Ding  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04416v1.pdf)  
  Keywords: style  
- **[GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798v2)**  
  Authors: Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01798v2.pdf)  
  Keywords: identity, evaluation, video generation  
- **[EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098v1)**  
  Authors: Yifei Jia, Pengjun Fang, Yazhou Xing, Jingyi Fa, Junhong Ruan, Runtao Liu, Yingqing He, Yaguang Wu, Xiangjun Huang, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00098v1.pdf)  
  Keywords: identity, long video, video generation, interactive  
- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: evaluation, identity, benchmark, video generation  
- **[DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production](https://arxiv.org/abs/2612.00084v1)**  
  Authors: Dong Xie, Jiaosai Li, Zhilan Yang, Jingkang Wang, Yuyao Kong, Haochen Zhao, Chen Zhu, Jian Peng, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00084v1.pdf)  
  Keywords: layout, creative, architecture, video generation, dit, identity, style  

### Physical Understanding

*Showing the latest 50 out of 133 papers*

- **[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)**  
  Authors: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07941v1.pdf)  
  Keywords: denoising, architecture, dynamics, world model  
- **[CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890v1)**  
  Authors: Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07890v1.pdf)  
  Keywords: dynamics, video synthesis, benchmark, video generation  
- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, text-to-video, robotics, simulation, physics, world model, interactive  
- **[PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association](https://arxiv.org/abs/2612.06674v1)**  
  Authors: Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi, Tara Javidi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06674v1.pdf)  
  Keywords: autonomous driving, diffusion model, video diffusion, physics, dit  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: image-to-video, simulation, evaluation, benchmark, dit, physical, world model  
- **[TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation](https://arxiv.org/abs/2612.06538v1)**  
  Authors: Zerui Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06538v1.pdf)  
  Keywords: simulation, physics, evaluation, benchmark, video generation, physical, trajectory  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, video diffusion, evaluation, video generation, dit, distillation, dynamics, interactive  
- **[IPE: Inverse Physics Engine for Video](https://arxiv.org/abs/2612.06280v2)**  
  Authors: Nuo Chen, Bangya Liu, Jian Zhang, Guandao Yang, Wuyang Chen, Atlas Wang, Leonidas Guibas, Gordon Wetzstein, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06280v2.pdf)  
  Keywords: physical, physics, benchmark, dynamics  
- **[Beyond Similarity: Rethinking Temporal Modeling for AI-Generated Video Detection](https://arxiv.org/abs/2612.05826v2)**  
  Authors: Wei Shang, Zhiyuan Li, Jincheng Huang, Dongliang Zhu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05826v2.pdf)  
  Keywords: evaluation, dynamics, video generation  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, dynamics, diffusion model, text-to-video, streaming, video diffusion, trajectory, distillation, world model  

### Surveys & Benchmarks

*Showing the latest 50 out of 240 papers*

- **[CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890v1)**  
  Authors: Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07890v1.pdf)  
  Keywords: dynamics, video synthesis, benchmark, video generation  
- **[GeoStitch: One Geometry to Stitch Them All](https://arxiv.org/abs/2612.07843v1)**  
  Authors: Yihua Li, Mingyang Song, Yuanwen Yue, Hyojun Go, Konrad Schindler, Zixiang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07843v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://geostitch.github.io)  
  Keywords: evaluation  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: architecture, survey, dit  
- **[Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940v1)**  
  Authors: Chengzu Li, Shasha Li, Seokhwan Kim, Hejie Cui, Ziyu Guo, Ivan Vulić, Igor Shelvinskyi, Anna Korhonen, Sercan O Arik  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06940v1.pdf)  
  Keywords: benchmark, video generation, dit  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, video restoration, image-to-video, temporal consistency, benchmark, novel view, video enhancement  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: image-to-video, simulation, evaluation, benchmark, dit, physical, world model  
- **[TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation](https://arxiv.org/abs/2612.06538v1)**  
  Authors: Zerui Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06538v1.pdf)  
  Keywords: simulation, physics, evaluation, benchmark, video generation, physical, trajectory  
- **[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322v1)**  
  Authors: Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06322v1.pdf)  
  Keywords: benchmark  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, video diffusion, evaluation, video generation, dit, distillation, dynamics, interactive  
- **[IPE: Inverse Physics Engine for Video](https://arxiv.org/abs/2612.06280v2)**  
  Authors: Nuo Chen, Bangya Liu, Jian Zhang, Guandao Yang, Wuyang Chen, Atlas Wang, Leonidas Guibas, Gordon Wetzstein, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06280v2.pdf)  
  Keywords: physical, physics, benchmark, dynamics  

### Text-to-Video Generation

*Showing the latest 50 out of 52 papers*

- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, text-to-video, robotics, simulation, physics, world model, interactive  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, dynamics, diffusion model, text-to-video, streaming, video diffusion, trajectory, distillation, world model  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, t2v, denoising, video diffusion, dit, trajectory, i2v  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, text-to-video, image-to-video, evaluation, video generation  
- **[The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640v1)**  
  Authors: Hebao Zhu, Xun Lyu, Pu Ren, Dongxia Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04640v1.pdf)  
  Keywords: text-to-video, physics, evaluation, video generation, dit, physical  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, diffusion model, text-to-video, image-to-video, video diffusion, video generation, dit, distillation  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: autoregressive, diffusion model, text-to-video, evaluation, distillation  
- **[AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856v1)**  
  Authors: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03856v1.pdf)  
  Keywords: dit, evaluation, video generation, t2v  
- **[DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation](https://arxiv.org/abs/2612.03782v1)**  
  Authors: Hefei Mei, Longrong Yang, Shanshan Zhao, Lunhao Duan, Qing-Guo Chen, Zhao Xu, Weihua Luo, Shengjie Jin, Minjing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03782v1.pdf)  
  Keywords: film, video generation, t2v  
- **[The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation](https://arxiv.org/abs/2612.03512v1)**  
  Authors: Wenzhe Xu, Yunqi Xue, Zefeng Chen, Zhijiang Li, Jindong Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03512v1.pdf)  
  Keywords: t2v, video generation, text-to-video  

### Video Editing

- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, video editing, denoising, efficient, video generation, dit  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: multi-modal, video editing, text-to-video, video diffusion, film, evaluation, benchmark, dit, diffusion transformer  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: camera control, benchmark, video generation, dit, video-to-video, trajectory, motion control  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: sound, video editing, video generation, dit  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: video editing, evaluation, benchmark, video generation, dit  
- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**  
  Authors: Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40463v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://szy-young.github.io/vmedit)  
  Keywords: video editing, video generation, dit  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: video editing, video diffusion, identity, evaluation, benchmark, dit, diffusion transformer  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: identity, benchmark, video editing, dit  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: video editing, image-to-video, denoising, temporal consistency, efficient, dit, i2v  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: layout, robotics, video generation, identity, video-to-video, trajectory  

### Video Inpainting & Completion

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: simulation, temporal consistency, benchmark, video generation, dit, video prediction, dynamics, world model  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: video prediction, efficient, dynamics, video generation  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: physical, video generation, dit, video prediction, world model  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: latent video, long video, video generation, diffusion transformer, video prediction  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: denoising, evaluation, benchmark, video generation, efficient, video prediction, trajectory, distillation  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: physical, simulation, benchmark, dit, video prediction  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, video prediction, evaluation  
- **[FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video](https://arxiv.org/abs/2611.05062v2)**  
  Authors: Jeremy Collins, Namra Patel, Ayush Agarwal, Shitij Govil, Animesh Garg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05062v2.pdf)  
  Keywords: video prediction, efficient, video generation  
- **[Synthetic Realities: Evaluating Human Ability to Distinguish AIGenerated Videos from Real Footage](https://arxiv.org/abs/2611.01990v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, KwanMyung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01990v1.pdf)  
  Keywords: text-to-video, image-to-video, video synthesis, outpainting, film, evaluation  
- **[Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal](https://arxiv.org/abs/2611.01578v2)**  
  Authors: Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01578v2.pdf)  
  Keywords: video diffusion, video inpainting, evaluation  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 87 papers*

- **[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)**  
  Authors: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07941v1.pdf)  
  Keywords: denoising, architecture, dynamics, world model  
- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: camera control, diffusion model, denoising, video synthesis, video diffusion, video generation, identity  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, video restoration, image-to-video, temporal consistency, benchmark, novel view, video enhancement  
- **[CanvasDrift: Ultra-High-Resolution Generation with Few-Step Diffusion Models via Cross-Scale Self-Verification](https://arxiv.org/abs/2612.06508v1)**  
  Authors: Yuyao Zhang, Junwei Zhou, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06508v1.pdf)  
  Keywords: denoising, diffusion model  
- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, video editing, denoising, efficient, video generation, dit  
- **[More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906v1)**  
  Authors: Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05906v1.pdf)  
  Keywords: denoising, benchmark, video generation, dit  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, t2v, denoising, video diffusion, dit, trajectory, i2v  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: layout, denoising, streaming, video diffusion, benchmark, dit, diffusion transformer, world model, interactive  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, denoising, video diffusion, gesture, evaluation, benchmark, dit, action-conditioned, physical, trajectory, dynamics  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, diffusion model, denoising, streaming, sound, video generation, dit, trajectory  

### World Models & Simulation

*Showing the latest 50 out of 128 papers*

- **[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)**  
  Authors: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07941v1.pdf)  
  Keywords: denoising, architecture, dynamics, world model  
- **[EIDORA: The Embedding Space Explorer for Collection Data](https://arxiv.org/abs/2612.07877v1)**  
  Authors: Tillmann Ohm  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07877v1.pdf)  
  Keywords: interactive  
- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, text-to-video, robotics, simulation, physics, world model, interactive  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: image-to-video, simulation, evaluation, benchmark, dit, physical, world model  
- **[TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation](https://arxiv.org/abs/2612.06538v1)**  
  Authors: Zerui Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06538v1.pdf)  
  Keywords: simulation, physics, evaluation, benchmark, video generation, physical, trajectory  
- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: autoregressive, diffusion model, video diffusion, architecture, efficient, dit, world model  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, video diffusion, evaluation, video generation, dit, distillation, dynamics, interactive  
- **[One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638v1)**  
  Authors: Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo, Kefu Xu, Congjing Ran, Bin Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05638v1.pdf)  
  Keywords: benchmark, world model, video generation  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, dynamics, diffusion model, text-to-video, streaming, video diffusion, trajectory, distillation, world model  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: physical, image-to-video, simulation, physics, benchmark, physical simulation, video generation, dit, human motion, dynamics, i2v  



## Classic Papers
- **[Video Diffusion Models](https://arxiv.org/abs/2204.03458)** (NeurIPS 2022)  
  Authors: Jonathan Ho, Tim Salimans, Alexey Gritsenko, William Chan, Mohammad Norouzi, David J. Fleet  
  Keywords: Video Diffusion, Generative Model, Unconditional Video Generation

- **[Align your Latents: High-Resolution Video Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2304.08818)** (CVPR 2023)  
  Authors: Andreas Blattmann, Robin Rombach, Huan Ling, Tim Dockhorn, Seung Wook Kim, Sanja Fidler, Karsten Kreis  
  Keywords: Latent Video Diffusion, Text-to-Video, High-Resolution

- **[Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets](https://arxiv.org/abs/2311.15127)** (2023)  
  Authors: Andreas Blattmann, Tim Dockhorn, Sumith Kulal, Daniel Menber, Maciej Kilian, Dominik Lorenz, et al.  
  Code: 🔗 [GitHub](https://github.com/Stability-AI/generative-models)  
  Keywords: Image-to-Video, Latent Video Diffusion, Large-Scale Training

- **[Sora: Video Generation Models as World Simulators](https://openai.com/research/video-generation-models-as-world-simulators)** (OpenAI, 2024)  
  Authors: OpenAI  
  Keywords: Text-to-Video, World Simulator, Diffusion Transformer, Long Video

- **[CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer](https://arxiv.org/abs/2408.06072)** (2024)  
  Authors: Zhuoyi Yang, Jiayan Teng, Wendi Zheng, Ming Ding, Shiyu Huang, et al.  
  Code: 🔗 [GitHub](https://github.com/THUDM/CogVideo)  
  Keywords: Text-to-Video, Diffusion Transformer, Expert Transformer

## Open Source Projects
- [CogVideo](https://github.com/THUDM/CogVideo) - Text-to-video generation with CogVideoX series models (Tsinghua & Zhipu AI)
- [Open-Sora](https://github.com/hpcaitech/Open-Sora) - Open-source Sora-like video generation framework
- [Open-Sora-Plan](https://github.com/PKU-YuanGroup/Open-Sora-Plan) - Reproducing Sora with an open-source plan
- [HunyuanVideo](https://github.com/Tencent/HunyuanVideo) - Tencent's large-scale video generation model
- [Wan2.1](https://github.com/Wan-Video/Wan2.1) - Alibaba's open-source video generation model
- [AnimateDiff](https://github.com/guoyww/AnimateDiff) - Animate personalized text-to-image models without specific tuning
- [Stable Video Diffusion](https://github.com/Stability-AI/generative-models) - Stability AI's video generation models
- [ModelScope Text-to-Video](https://github.com/modelscope/modelscope) - ModelScope text-to-video synthesis

## Tutorials & Blogs
- [Video Generation Models as World Simulators](https://openai.com/research/video-generation-models-as-world-simulators) - OpenAI's Sora technical report
- [A Survey on Video Diffusion Models](https://arxiv.org/abs/2310.10647) - Comprehensive survey on video diffusion
- [Diffusion Models: A Comprehensive Survey](https://arxiv.org/abs/2209.00796) - Foundation knowledge on diffusion models

## 📋 Project Features

### 🛠️ Core Features
- **Unified CLI** (`main.py`): Single entry point with `init`, `search`, `suggest`, `export-bib`, `readme` subcommands
- **Interactive Config Wizard**: Guided setup for keywords, domains, time range, and API keys via `python main.py init`
- **Custom Search Keywords**: Configure keywords for title, abstract, or both; with arXiv domain filtering (`cs.CV`, `cs.AI`, `cs.MM`, etc.)
- **Time Range Filtering**: Relative periods (`30d`, `6m`, `1y`, `2y`) or absolute date ranges (`YYYY-MM-DD` to `YYYY-MM-DD`)
- **Smart Link Extraction**: Auto-classifies URLs from abstracts into GitHub, project page, dataset, video, demo, HuggingFace links
- **BibTeX Export**: Fetch BibTeX from arXiv official API; export to `.bib` files with category and date filters
- **LLM Keyword Suggestion**: Input paper titles or arXiv IDs to auto-generate optimized search keywords via OpenAI-compatible API
- **Automated Paper Collection**: Daily automatic crawling with GitHub Actions
- **Intelligent Classification**: Auto-categorize papers into 16 topics (T2V, I2V, Video Editing, Controllable Generation, World Models, etc.)

### 🛠️ Technical Features
- **Robust Error Handling**: Multi-layer retry and fallback strategies ensure stable operation
- **GitHub Actions Integration**: Automated CI/CD workflows for daily updates
- **Multi-type Link Badges**: README entries display PDF, GitHub (with stars), Project, Dataset, Video, Demo, HuggingFace, and Citation badges
- **Detailed Logging**: Comprehensive logging for debugging and monitoring
- **Cross-Platform**: Support for Windows/Linux/macOS

### 📚 Data Output
- **Paper JSON files** (`data/papers_YYYY-MM-DD.json`): Full paper metadata with title, authors, abstract, links, keywords, BibTeX
- **BibTeX files** (`output/*.bib`): Ready-to-use bibliography files for LaTeX
- **Auto-generated README**: Categorized and formatted paper listings

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Interactive Setup (Recommended)

```bash
python main.py init
```

This wizard walks you through:
- Setting search keywords (for title, abstract, or both)
- Selecting arXiv domains (e.g., `cs.CV`, `cs.AI`, `cs.MM`)
- Configuring time range (relative like `6m`/`1y`, or absolute dates)
- Setting max results
- Optionally configuring an OpenAI-compatible API key for keyword suggestion

### 3. Search Papers

```bash
# Search with settings from user_config.json
python main.py search

# Override: fetch 200 papers from the last 6 months, include BibTeX
python main.py search --max-results 200 --recent 6m --bibtex

# Search with absolute date range
python main.py search --date-from 2024-01-01 --date-to 2025-01-01

# Include citation counts from Semantic Scholar
python main.py search --citations
```

### 4. Export BibTeX

```bash
# Export all papers from the latest data file
python main.py export-bib --output output/references.bib

# Export only "Text-to-Video Generation" papers
python main.py export-bib --category "Text-to-Video Generation" --output output/t2v.bib

# Export papers from a specific date range
python main.py export-bib --date-from 2024-06-01 --date-to 2025-01-01 --output output/recent.bib
```

### 5. LLM Keyword Suggestion

```bash
# Generate keywords from paper titles
python main.py suggest --titles "Video Diffusion Models" "Stable Video Diffusion"

# Generate from arXiv IDs (auto-fetches titles)
python main.py suggest --arxiv-ids 2204.03458 2311.15127

# Auto-write suggested keywords to config
python main.py suggest --titles "Sora" "CogVideoX" --apply

# Use a custom API endpoint (e.g., DeepSeek)
python main.py suggest --titles "Paper Title" --base-url https://api.deepseek.com/v1 --api-key sk-xxx --model deepseek-chat
```

### 6. Generate README

```bash
# Basic README
python main.py readme

# Include latest papers section and abstracts
python main.py readme --show-latest --show-abstracts
```

### Configuration File

All settings are stored in `data/user_config.json`:

```json
{
  "search": {
    "keywords": {
      "both_abstract_and_title": ["video diffusion", "video generation", "text-to-video"],
      "abstract_only": ["diffusion model video generation"],
      "title_only": ["video generation", "video diffusion"]
    },
    "domains": ["cs.CV", "cs.AI", "cs.MM"],
    "time_range": {
      "mode": "relative",
      "relative": "1y"
    },
    "max_results": 500
  },
  "api_keys": {
    "openai_api_key": "",
    "openai_base_url": "https://api.openai.com/v1",
    "openai_model": "gpt-4o-mini"
  }
}
```

## Contribution Guidelines
Feel free to submit Pull Requests to improve this list! Please follow these formats:
- Paper entry format: `**[Paper Title](link)** - Brief description`
- Project entry format: `[Project Name](link) - Project description`

## License
[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) 
