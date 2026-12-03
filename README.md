# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-03 23:49:17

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

- [3D-aware Video Generation](#3d-aware-video-generation) (15 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (44 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (355 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (14 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (130 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (14 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (29 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (119 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (53 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (129 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (234 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (53 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (17 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (87 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (131 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: benchmark, novel view, video diffusion, dit  
- **[WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969v1)**  
  Authors: Lifu Wei, Songhe Wang, Shixun Huang, Siyuan Chen, Heng Zhang, Weijia Zeng, Caoliwen Wang, Yuyang Wang, Kwang Moo Yi, Chuang Gan, Bo Dong, Xiao Cui, Chao Liu, David J. Miller, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00969v1.pdf)  
  Keywords: dynamics, video generation, physical, simulation, physics, physical simulation, novel view, controllable  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: world model, video generation, dit, multi-view video, efficient  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v2)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v2.pdf)  
  Keywords: dynamics, video generation, dit, layout, simulation, physics, trajectory, multi-view video  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v2)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v2.pdf)  
  Keywords: multi-view video, video generation, physical, dit  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: world model, video generation, physical, camera control, interactive, long video, novel view, controllable  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: 3d consistent, benchmark, dit  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: video generation, diffusion transformer, video diffusion, dit, multi-view video, controllable  
- **[VG3R: Video Generation Model for Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2611.28520v2)**  
  Authors: Jingong Chen, Qingwen Zhang, Linlian Jiang, Xinxin Zuo, Yang Wang, Chulwoo Pack, Kyle Gao, Patric Jensfelt, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28520v2.pdf) | [![GitHub](https://img.shields.io/github/stars/KTH-RPL/VG3R?style=social)](https://github.com/KTH-RPL/VG3R)  
  Keywords: video generation, denoising, novel view  
- **[OffBeat: Multicoset Sampling for 4D Capture Beyond the Camera Frame Rate](https://arxiv.org/abs/2611.26347v1)**  
  Authors: Chi-Wei Lee, An-Kai Chen, Cheng-Han Chiang, Yi-Chun Chang, Po-Chih Kuo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26347v1.pdf)  
  Keywords: frame interpolation, novel view, video diffusion  

### Applications

- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: video generation, dit, benchmark, identity, film  
- **[Inverse VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822v1)**  
  Authors: Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03822v1.pdf)  
  Keywords: dynamics, film, benchmark, dit  
- **[DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation](https://arxiv.org/abs/2612.03782v1)**  
  Authors: Hefei Mei, Longrong Yang, Shanshan Zhao, Lunhao Duan, Qing-Guo Chen, Zhao Xu, Weihua Luo, Shengjie Jin, Minjing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03782v1.pdf)  
  Keywords: t2v, video generation, film  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: video synthesis, video generation, diffusion model, world model, video diffusion, dit, autoregressive, simulation, distillation, interactive, autonomous driving, evaluation, controllable  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: text-to-video, diffusion transformer, video diffusion, dit, benchmark, film, multi-modal, evaluation, video editing  
- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018v1)**  
  Authors: Chenxing Jiang, Zihao Yang, Zhaohai Li, Xinyu Fang, Shifeng Liu, Songtao Jiang, Shuming Liu, Xin Zhou, Zongchuang Zhao, Zichao Nie, Sibo Song, Sirui Zhao, Bang Zhang, Yawen Zeng, Shaofeng Zhang, Dayiheng Liu, Fei Huang, Yu Cheng, Bo Zheng, Xiaoyong Zhu, Houwen Peng, Zhibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02018v1.pdf)  
  Keywords: video generation, dit, layout, physical, creative, benchmark, evaluation, controllable  
- **[WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency](https://arxiv.org/abs/2612.00270v1)**  
  Authors: Tarık Buğra Akbaş, Sude Önder, Omer Burak Cinar, Yağmur Türkmen, Sinan Kalkan, Jiaee Cheong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00270v1.pdf) | [![GitHub](https://img.shields.io/github/stars/yagmurtrkmn/WM-Trust?style=social)](https://github.com/yagmurtrkmn/WM-Trust) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sudeonder.github.io/wm-trust)  
  Keywords: world model, denoising, dynamics, dit, robotics, evaluation  
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: world model, diffusion transformer, video diffusion, dit, robotics, benchmark, efficient, controllable  
- **[DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production](https://arxiv.org/abs/2612.00084v1)**  
  Authors: Dong Xie, Jiaosai Li, Zhilan Yang, Jingkang Wang, Yuyao Kong, Haochen Zhao, Chen Zhu, Jian Peng, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00084v1.pdf)  
  Keywords: video generation, dit, layout, creative, architecture, identity, style  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: world model, video generation, physical, physics, film, acceleration, evaluation  

### Architecture & Efficiency

*Showing the latest 50 out of 355 papers*

- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: dynamics, video generation, diffusion model, video diffusion, dit, evaluation, image-to-video  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: video generation, text-to-video, video diffusion, dit, autoregressive, distillation, diffusion model, image-to-video  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: video generation, denoising, dit, sound, streaming, trajectory, acceleration, diffusion model  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: video generation, dit, benchmark, identity, film  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: world model, dynamics, dit, camera control, distillation, efficient  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: world model, video generation, dit, benchmark, long video  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: video generation, video diffusion, dit, layout, motion control, trajectory, identity, diffusion model, controllable  
- **[Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135v1)**  
  Authors: Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang, Nuno Vasconcelos, Haozheng Luo, Xingyi Yang, Yijiang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04135v1.pdf)  
  Keywords: world model, dynamics, dit, action-conditioned, physical, simulation, benchmark  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  

### Audio & Multi-modal

- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: video generation, denoising, dit, sound, streaming, trajectory, acceleration, diffusion model  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: text-to-video, diffusion transformer, video diffusion, dit, benchmark, film, multi-modal, evaluation, video editing  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: video generation, denoising, dit, audio-driven, benchmark, avatar, body motion  
- **[GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215v1)**  
  Authors: Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00215v1.pdf)  
  Keywords: world model, video diffusion, dit, sound, physical, simulation, diffusion model  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: video generation, sound, video editing, dit  
- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: video generation, efficient, distillation, sound  
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v3)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text-to-video  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: video generation, sound, layout, dit, physics  
- **[StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation](https://arxiv.org/abs/2611.28902v2)**  
  Authors: Xinglong Xu, Yuxia Zhu, Siyuan Li, Lixu Tian, Xiaofei Zhao, Yuxin Liu, Caijun Jia, Jintao Chen, Bihui Yu, Alden Cai, Asher Qin, Jingxuan Wei, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28902v2.pdf)  
  Keywords: film, sound, benchmark, dit  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: denoising, video diffusion, streaming, simulation, distillation, interactive, benchmark, avatar, audio-driven, diffusion model  

### Controllable Generation

*Showing the latest 50 out of 130 papers*

- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: video generation, denoising, dit, sound, streaming, trajectory, acceleration, diffusion model  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: world model, dynamics, dit, camera control, distillation, efficient  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: video generation, video diffusion, dit, layout, motion control, trajectory, identity, diffusion model, controllable  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: video synthesis, video generation, diffusion model, world model, video diffusion, dit, autoregressive, simulation, distillation, interactive, autonomous driving, evaluation, controllable  
- **[Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](https://arxiv.org/abs/2612.03175v1)**  
  Authors: Yunyi Chen, Yang Gao, Wuyang Li, Yu-Cheng Chou, Xingrui Wang, Jiahao Wang, Jinghao Zheng, Shengze Jiang, Alexandre Alahi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03175v1.pdf)  
  Keywords: video generation, video diffusion, physical, autoregressive, streaming, trajectory, diffusion model  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: world model, video diffusion, dit, trajectory, body motion  
- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018v1)**  
  Authors: Chenxing Jiang, Zihao Yang, Zhaohai Li, Xinyu Fang, Shifeng Liu, Songtao Jiang, Shuming Liu, Xin Zhou, Zongchuang Zhao, Zichao Nie, Sibo Song, Sirui Zhao, Bang Zhang, Yawen Zeng, Shaofeng Zhang, Dayiheng Liu, Fei Huang, Yu Cheng, Bo Zheng, Xiaoyong Zhu, Houwen Peng, Zhibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02018v1.pdf)  
  Keywords: video generation, dit, layout, physical, creative, benchmark, evaluation, controllable  
- **[GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation](https://arxiv.org/abs/2612.01998v1)**  
  Authors: Xingyu Zhang, Yingjie Yin, Shihao Wang, Chenguang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01998v1.pdf)  
  Keywords: video generation, streaming, autoregressive, trajectory, t2v, efficient  
- **[Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment](https://arxiv.org/abs/2612.01879v1)**  
  Authors: Yuxuan Yan, Na Lu, Zexing Wu, Zhuohao Li, Ruofan Yan, Zhilin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01879v1.pdf)  
  Keywords: dynamics, video generation, denoising, layout, trajectory, efficient  

### Human & Character Animation

- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: video generation, denoising, dit, audio-driven, benchmark, avatar, body motion  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: world model, video diffusion, dit, trajectory, body motion  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: dynamics, video diffusion, dit, physical, autoregressive, streaming, motion control, distillation, avatar, controllable  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, image-to-video, dit  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: denoising, video diffusion, streaming, simulation, distillation, interactive, benchmark, avatar, audio-driven, diffusion model  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: video generation, benchmark, avatar, education, gesture, evaluation  
- **[MAVE: Reconstructing Editable 3D Blockouts from Film Shots](https://arxiv.org/abs/2611.22464v2)**  
  Authors: Yifan Chang, Jian Yang, Jiangnan Shao, Xiaofeng Wang, Zhaoxin Fan, Renjing Xu, Ming Lu, Xingang Wang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22464v2.pdf) | [![GitHub](https://img.shields.io/github/stars/yfChang-cv/MAVE?style=social)](https://github.com/yfChang-cv/MAVE)  
  Keywords: video generation, dit, layout, benchmark, human motion, film  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: video generation, distillation, audio-driven, avatar, temporal consistency, evaluation  
- **[Few-Step Streaming Video Generation via Condition Shifting](https://arxiv.org/abs/2611.14033v1)**  
  Authors: Deyuan Liu, Jungang Li, Kaiwen Zheng, Kai Jiang, Jintao Chen, Yaole Wang, Ming Lin, Tao Lin, Jianfei Chen, Jun Zhu, Jintao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.14033v1.pdf)  
  Keywords: video generation, dit, streaming, distillation, avatar, evaluation  

### Image-to-Video Generation

- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: dynamics, video generation, diffusion model, video diffusion, dit, evaluation, image-to-video  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: video generation, text-to-video, video diffusion, dit, autoregressive, distillation, diffusion model, image-to-video  
- **[Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation](https://arxiv.org/abs/2612.01465v2)**  
  Authors: Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, Mengchen Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01465v2.pdf)  
  Keywords: i2v, video generation, dit, benchmark, t2v  
- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: i2v, video generation, dit, layout, benchmark, image-to-video  
- **[Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels](https://arxiv.org/abs/2611.40215v1)**  
  Authors: Minghao Tian, Yifei Wang, Feng Wang, Chen Wei, Alan Yuille  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40215v1.pdf)  
  Keywords: i2v, video generation, physical, dit, image-to-video  
- **[The Latent Clock: Predicting and Repairing Collision Failure in Video Generation](https://arxiv.org/abs/2611.39271v1)**  
  Authors: Taoran Fu, Ziqian Wang, Haoyang Wu, Huanyao Zhang, Ji Jiang, Jiepeng Zhou, Long Bai, Qinghua Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39271v1.pdf)  
  Keywords: i2v, video generation, latent video  
- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: video diffusion, dit, diffusion model, image-to-video, controllable  
- **[Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916v1)**  
  Authors: Yanzhe Hu, Xiang Li, Yuzheng Zhang, Qiuyue Li, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36916v1.pdf)  
  Keywords: dynamics, video generation, physical, physics, physics-aware, evaluation, image-to-video  
- **[HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation](https://arxiv.org/abs/2611.35731v1)**  
  Authors: Haruki Yajima, Ching-Chun Chang, Futa Waseda, Isao Echizen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35731v1.pdf)  
  Keywords: i2v, video generation, concept, image-to-video  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: i2v, denoising, image-to-video, dit, temporal consistency, efficient, video editing  

### Long Video Generation

*Showing the latest 50 out of 119 papers*

- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: video generation, text-to-video, video diffusion, dit, autoregressive, distillation, diffusion model, image-to-video  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: video generation, denoising, dit, sound, streaming, trajectory, acceleration, diffusion model  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: world model, video generation, dit, benchmark, long video  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: diffusion model, text-to-video, autoregressive, distillation, evaluation  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: video synthesis, video generation, diffusion model, world model, video diffusion, dit, autoregressive, simulation, distillation, interactive, autonomous driving, evaluation, controllable  
- **[Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation](https://arxiv.org/abs/2612.03240v1)**  
  Authors: Jaa-Yeon Lee, Jong Chul Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03240v1.pdf)  
  Keywords: video generation, denoising, video diffusion, dit, autoregressive, long video, temporal consistency, diffusion model  
- **[Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](https://arxiv.org/abs/2612.03175v1)**  
  Authors: Yunyi Chen, Yang Gao, Wuyang Li, Yu-Cheng Chou, Xingrui Wang, Jiahao Wang, Jinghao Zheng, Shengze Jiang, Alexandre Alahi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03175v1.pdf)  
  Keywords: video generation, video diffusion, physical, autoregressive, streaming, trajectory, diffusion model  
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428v1)**  
  Authors: Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin, Zirui Lang, Guian Fang, Haoqin Hong, Xuyang Liu, Yuxuan Tian, Chaoran Feng, Yue Su, Enjun Du, Shihong Huang, Yuzhe Chen, Jiarui Chen, Jiaxin Fang, Kexu Cheng, Hanqing Wang, Xiangnan Wu, Jingwen Wu, Haojing Chen, Ye Huang, Zhenhao Zhang, Siyuan Li, Dengpeng Wu, Haodong Chen, Disen Lan, Yuanlei Wang, Tinghe Zhang, Wulin Xie, Shu Wu, Yan Huang, Yanbiao Ma, Shaofeng Zhang, Yuchao Gu, Kevin Qinghong Lin, Zhijie Deng, Fangqiang Ding, Linfeng Zhang, Wai Lam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02428v1.pdf)  
  Keywords: video generation, text-to-video, dit, streaming, physics, evaluation  
- **[GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation](https://arxiv.org/abs/2612.01998v1)**  
  Authors: Xingyu Zhang, Yingjie Yin, Shihao Wang, Chenguang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01998v1.pdf)  
  Keywords: video generation, streaming, autoregressive, trajectory, t2v, efficient  

### Personalization & Customization

*Showing the latest 50 out of 53 papers*

- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: video generation, dit, benchmark, identity, film  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: video generation, video diffusion, dit, layout, motion control, trajectory, identity, diffusion model, controllable  
- **[GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798v2)**  
  Authors: Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01798v2.pdf)  
  Keywords: video generation, evaluation, identity  
- **[EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098v1)**  
  Authors: Yifei Jia, Pengjun Fang, Yazhou Xing, Jingyi Fa, Junhong Ruan, Runtao Liu, Yingqing He, Yaguang Wu, Xiangjun Huang, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00098v1.pdf)  
  Keywords: video generation, identity, interactive, long video  
- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: video generation, evaluation, identity, benchmark  
- **[DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production](https://arxiv.org/abs/2612.00084v1)**  
  Authors: Dong Xie, Jiaosai Li, Zhilan Yang, Jingkang Wang, Yuyao Kong, Haochen Zhao, Chen Zhu, Jian Peng, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00084v1.pdf)  
  Keywords: video generation, dit, layout, creative, architecture, identity, style  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: video generation, video diffusion, architecture, interactive, distillation, trajectory, identity  
- **[Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?](https://arxiv.org/abs/2611.38456v1)**  
  Authors: Zun Wang, Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Mohit Bansal, Shan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38456v1.pdf)  
  Keywords: dynamics, video generation, subject-driven, dit, architecture, identity, evaluation  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: diffusion transformer, video diffusion, dit, benchmark, identity, evaluation, video editing  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: world model, video generation, simulation, architecture, interactive, benchmark, efficient, style  

### Physical Understanding

*Showing the latest 50 out of 129 papers*

- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: dynamics, video generation, diffusion model, video diffusion, dit, evaluation, image-to-video  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: world model, dynamics, dit, camera control, distillation, efficient  
- **[Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135v1)**  
  Authors: Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang, Nuno Vasconcelos, Haozheng Luo, Xingyi Yang, Yijiang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04135v1.pdf)  
  Keywords: world model, dynamics, dit, action-conditioned, physical, simulation, benchmark  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  
- **[Inverse VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822v1)**  
  Authors: Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03822v1.pdf)  
  Keywords: dynamics, film, benchmark, dit  
- **[Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471v1)**  
  Authors: Xin Li, Yuchen Xie, Hao Jiang, Wei Chow, Jia-Wang Bian, Chau Yuen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03471v1.pdf)  
  Keywords: video generation, text-to-video, simulation, physics, acceleration  
- **[Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](https://arxiv.org/abs/2612.03175v1)**  
  Authors: Yunyi Chen, Yang Gao, Wuyang Li, Yu-Cheng Chou, Xingrui Wang, Jiahao Wang, Jinghao Zheng, Shengze Jiang, Alexandre Alahi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03175v1.pdf)  
  Keywords: video generation, video diffusion, physical, autoregressive, streaming, trajectory, diffusion model  
- **[LogicDirector: Enforcing Temporal Composition in Text-to-Video Generation](https://arxiv.org/abs/2612.02684v1)**  
  Authors: Yujiang Pu, Zixu Cheng, Shaogang Gong, Handong Zhao, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02684v1.pdf)  
  Keywords: dynamics, video generation, text-to-video, benchmark, t2v, evaluation  
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428v1)**  
  Authors: Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin, Zirui Lang, Guian Fang, Haoqin Hong, Xuyang Liu, Yuxuan Tian, Chaoran Feng, Yue Su, Enjun Du, Shihong Huang, Yuzhe Chen, Jiarui Chen, Jiaxin Fang, Kexu Cheng, Hanqing Wang, Xiangnan Wu, Jingwen Wu, Haojing Chen, Ye Huang, Zhenhao Zhang, Siyuan Li, Dengpeng Wu, Haodong Chen, Disen Lan, Yuanlei Wang, Tinghe Zhang, Wulin Xie, Shu Wu, Yan Huang, Yanbiao Ma, Shaofeng Zhang, Yuchao Gu, Kevin Qinghong Lin, Zhijie Deng, Fangqiang Ding, Linfeng Zhang, Wai Lam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02428v1.pdf)  
  Keywords: video generation, text-to-video, dit, streaming, physics, evaluation  

### Surveys & Benchmarks

*Showing the latest 50 out of 234 papers*

- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: dynamics, video generation, diffusion model, video diffusion, dit, evaluation, image-to-video  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: video generation, dit, benchmark, identity, film  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: world model, video generation, dit, benchmark, long video  
- **[Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135v1)**  
  Authors: Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang, Nuno Vasconcelos, Haozheng Luo, Xingyi Yang, Yijiang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04135v1.pdf)  
  Keywords: world model, dynamics, dit, action-conditioned, physical, simulation, benchmark  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: diffusion model, text-to-video, autoregressive, distillation, evaluation  
- **[AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856v1)**  
  Authors: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03856v1.pdf)  
  Keywords: t2v, video generation, evaluation, dit  
- **[Inverse VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822v1)**  
  Authors: Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03822v1.pdf)  
  Keywords: dynamics, film, benchmark, dit  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: video synthesis, video generation, diffusion model, world model, video diffusion, dit, autoregressive, simulation, distillation, interactive, autonomous driving, evaluation, controllable  

### Text-to-Video Generation

*Showing the latest 50 out of 53 papers*

- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: video generation, text-to-video, video diffusion, dit, autoregressive, distillation, diffusion model, image-to-video  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: diffusion model, text-to-video, autoregressive, distillation, evaluation  
- **[AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856v1)**  
  Authors: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03856v1.pdf)  
  Keywords: t2v, video generation, evaluation, dit  
- **[DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation](https://arxiv.org/abs/2612.03782v1)**  
  Authors: Hefei Mei, Longrong Yang, Shanshan Zhao, Lunhao Duan, Qing-Guo Chen, Zhao Xu, Weihua Luo, Shengjie Jin, Minjing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03782v1.pdf)  
  Keywords: t2v, video generation, film  
- **[The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation](https://arxiv.org/abs/2612.03512v1)**  
  Authors: Wenzhe Xu, Yunqi Xue, Zefeng Chen, Zhijiang Li, Jindong Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03512v1.pdf)  
  Keywords: t2v, video generation, text-to-video  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: text-to-video, diffusion transformer, video diffusion, dit, benchmark, film, multi-modal, evaluation, video editing  
- **[Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471v1)**  
  Authors: Xin Li, Yuchen Xie, Hao Jiang, Wei Chow, Jia-Wang Bian, Chau Yuen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03471v1.pdf)  
  Keywords: video generation, text-to-video, simulation, physics, acceleration  
- **[LogicDirector: Enforcing Temporal Composition in Text-to-Video Generation](https://arxiv.org/abs/2612.02684v1)**  
  Authors: Yujiang Pu, Zixu Cheng, Shaogang Gong, Handong Zhao, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02684v1.pdf)  
  Keywords: dynamics, video generation, text-to-video, benchmark, t2v, evaluation  
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428v1)**  
  Authors: Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin, Zirui Lang, Guian Fang, Haoqin Hong, Xuyang Liu, Yuxuan Tian, Chaoran Feng, Yue Su, Enjun Du, Shihong Huang, Yuzhe Chen, Jiarui Chen, Jiaxin Fang, Kexu Cheng, Hanqing Wang, Xiangnan Wu, Jingwen Wu, Haojing Chen, Ye Huang, Zhenhao Zhang, Siyuan Li, Dengpeng Wu, Haodong Chen, Disen Lan, Yuanlei Wang, Tinghe Zhang, Wulin Xie, Shu Wu, Yan Huang, Yanbiao Ma, Shaofeng Zhang, Yuchao Gu, Kevin Qinghong Lin, Zhijie Deng, Fangqiang Ding, Linfeng Zhang, Wai Lam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02428v1.pdf)  
  Keywords: video generation, text-to-video, dit, streaming, physics, evaluation  
- **[GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation](https://arxiv.org/abs/2612.01998v1)**  
  Authors: Xingyu Zhang, Yingjie Yin, Shihao Wang, Chenguang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01998v1.pdf)  
  Keywords: video generation, streaming, autoregressive, trajectory, t2v, efficient  

### Video Editing

- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: text-to-video, diffusion transformer, video diffusion, dit, benchmark, film, multi-modal, evaluation, video editing  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: video generation, dit, camera control, video-to-video, motion control, benchmark, trajectory  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: video generation, sound, video editing, dit  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: video generation, dit, benchmark, evaluation, video editing  
- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**  
  Authors: Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40463v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://szy-young.github.io/vmedit)  
  Keywords: video generation, video editing, dit  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: diffusion transformer, video diffusion, dit, benchmark, identity, evaluation, video editing  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: video editing, identity, benchmark, dit  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: i2v, denoising, image-to-video, dit, temporal consistency, efficient, video editing  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: video generation, layout, video-to-video, robotics, trajectory, identity  
- **[TOGO: Take One Image Editor, Get One Video Editor for Free](https://arxiv.org/abs/2611.28397v1)**  
  Authors: Yixuan Luo, Jose Caballero, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28397v1.pdf)  
  Keywords: video editing, dit  

### Video Inpainting & Completion

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: dynamics, video generation, efficient, video prediction  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: world model, video generation, physical, dit, video prediction  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: video generation, diffusion transformer, latent video, video prediction, long video  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: video generation, denoising, distillation, benchmark, video prediction, trajectory, efficient, evaluation  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: physical, dit, simulation, benchmark, video prediction  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video prediction, evaluation, video diffusion  
- **[FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video](https://arxiv.org/abs/2611.05062v2)**  
  Authors: Jeremy Collins, Namra Patel, Ayush Agarwal, Shitij Govil, Animesh Garg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05062v2.pdf)  
  Keywords: video generation, efficient, video prediction  
- **[Synthetic Realities: Evaluating Human Ability to Distinguish AIGenerated Videos from Real Footage](https://arxiv.org/abs/2611.01990v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, KwanMyung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01990v1.pdf)  
  Keywords: video synthesis, text-to-video, film, evaluation, outpainting, image-to-video  
- **[Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal](https://arxiv.org/abs/2611.01578v2)**  
  Authors: Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01578v2.pdf)  
  Keywords: evaluation, video diffusion, video inpainting  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 87 papers*

- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: video generation, denoising, dit, sound, streaming, trajectory, acceleration, diffusion model  
- **[Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation](https://arxiv.org/abs/2612.03240v1)**  
  Authors: Jaa-Yeon Lee, Jong Chul Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03240v1.pdf)  
  Keywords: video generation, denoising, video diffusion, dit, autoregressive, long video, temporal consistency, diffusion model  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: video generation, denoising, dit, audio-driven, benchmark, avatar, body motion  
- **[Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment](https://arxiv.org/abs/2612.01879v1)**  
  Authors: Yuxuan Yan, Na Lu, Zexing Wu, Zhuohao Li, Ruofan Yan, Zhilin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01879v1.pdf)  
  Keywords: dynamics, video generation, denoising, layout, trajectory, efficient  
- **[ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.01190v1)**  
  Authors: Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01190v1.pdf)  
  Keywords: autoregressive, video generation, denoising  
- **[WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency](https://arxiv.org/abs/2612.00270v1)**  
  Authors: Tarık Buğra Akbaş, Sude Önder, Omer Burak Cinar, Yağmur Türkmen, Sinan Kalkan, Jiaee Cheong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00270v1.pdf) | [![GitHub](https://img.shields.io/github/stars/yagmurtrkmn/WM-Trust?style=social)](https://github.com/yagmurtrkmn/WM-Trust) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sudeonder.github.io/wm-trust)  
  Keywords: world model, denoising, dynamics, dit, robotics, evaluation  
- **[Training-free steering of video diffusion models for functional object interaction](https://arxiv.org/abs/2611.41195v1)**  
  Authors: Jaime Corsetti, Francesco Giuliari, Davide Boscaini, Fabio Poiesi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41195v1.pdf)  
  Keywords: benchmark, denoising, diffusion model, video diffusion  
- **[KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control](https://arxiv.org/abs/2611.40827v1)**  
  Authors: Mo Song, Sen Dong, Ruiliang Zhou, Zhijie Yang, Yan Wang, Yuanzhe Li, Qinqin Chen, Jingyu Xin, Kang He, Chengru Song, Hayden Kwok-Hay So  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40827v1.pdf)  
  Keywords: efficient, video generation, diffusion model, denoising  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v3)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Tongyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v3.pdf)  
  Keywords: denoising, video diffusion, dit, autoregressive, simulation, distillation, trajectory, autonomous driving, efficient  

### World Models & Simulation

*Showing the latest 50 out of 131 papers*

- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: dynamics, denoising, video diffusion, action-conditioned, dit, physical, benchmark, trajectory, gesture, acceleration, evaluation  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: world model, dynamics, dit, camera control, distillation, efficient  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: world model, video generation, dit, benchmark, long video  
- **[Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135v1)**  
  Authors: Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang, Nuno Vasconcelos, Haozheng Luo, Xingyi Yang, Yijiang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04135v1.pdf)  
  Keywords: world model, dynamics, dit, action-conditioned, physical, simulation, benchmark  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, video generation, dynamics, dit, simulation, benchmark, video prediction, temporal consistency  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: video synthesis, video generation, diffusion model, world model, video diffusion, dit, autoregressive, simulation, distillation, interactive, autonomous driving, evaluation, controllable  
- **[Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471v1)**  
  Authors: Xin Li, Yuchen Xie, Hao Jiang, Wei Chow, Jia-Wang Bian, Chau Yuen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03471v1.pdf)  
  Keywords: video generation, text-to-video, simulation, physics, acceleration  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: world model, video diffusion, dit, trajectory, body motion  
- **[Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](https://arxiv.org/abs/2612.02878v1)**  
  Authors: Yuan Gao, Chen Li, Lim Yung Loon, Finn Rasmus Schäfer, Felix Jahncke, Mattia Piccinini, Qunying Song, Sebastian Schmidt, Johannes Betz  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02878v1.pdf)  
  Keywords: simulation, benchmark  
- **[PhysGenHOI: Physics-Conditioned Hand--Object Interaction Video Generation](https://arxiv.org/abs/2612.02329v1)**  
  Authors: Binzhu Xie, Sicheng Zhang, Hao Xu, Donghao Zhou, Muzammal Naseer, Pheng-Ann Heng, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02329v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://binzhuxie.github.io/PhysGenHOI)  
  Keywords: video generation, physical, dit, simulation, physics  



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
