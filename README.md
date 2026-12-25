# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-25 04:41:49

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

- [3D-aware Video Generation](#3d-aware-video-generation) (21 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (43 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (340 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (19 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (131 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (17 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (47 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (95 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (58 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (137 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (216 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (52 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (24 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (76 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (129 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: layout, novel view, world model, streaming, autoregressive, camera control, trajectory  
- **[Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing](https://arxiv.org/abs/2612.37715v1)**  
  Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37715v1.pdf)  
  Keywords: video diffusion, trajectory, diffusion model, multi-view video  
- **[View4D: Synchronized Multi-View Video Generation in the Open World](https://arxiv.org/abs/2612.35197v2)**  
  Authors: Yunzhi Yan, Zhen Xu, Haotong Lin, Yifu Zhang, Sida Peng, Yi Jiang, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35197v2.pdf)  
  Keywords: trajectory, video generation, world model, multi-view video  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: denoising, novel view, video generation, dynamics  
- **[KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models](https://arxiv.org/abs/2612.34143v1)**  
  Authors: Quanhui Tang, Daiguo Zhou, Peng Zhang, Fei Wang, Jian Luan, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34143v1.pdf)  
  Keywords: 3d-aware, benchmark, world model, controllable, video diffusion, identity, dit, trajectory, dynamics  
- **[MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation](https://arxiv.org/abs/2612.33958v1)**  
  Authors: Yifan Niu, Yang-Tian Sun, Haoran Feng, Lu Sheng, Yan-Pei Cao, Zehuan Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33958v1.pdf)  
  Keywords: video generation, denoising, multi-view video, distillation, dynamics  
- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: video generation, benchmark, physical, world model, camera control, video synthesis, interactive, dit, 4d generation, temporal consistency, dynamics  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: physical, video diffusion, diffusion model, novel view  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: video generation, physical, world model, dit, multi-view video, distillation, dynamics  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v2)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v2.pdf)  
  Keywords: evaluation, video generation, layout, benchmark, world model, controllable, interactive, multi-view video, simulation  

### Applications

- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  
- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373v1)**  
  Authors: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37373v1.pdf)  
  Keywords: evaluation, video generation, benchmark, identity, film  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: motion control, evaluation, video generation, video editing, image-to-video, robotics, video diffusion, diffusion model, dit, simulation  
- **[The Pygmalion Problem in Video Generation Models](https://arxiv.org/abs/2612.35704v1)**  
  Authors: Xujun Che, Ritabrata Chakraborty, Rajatsubhra Chakraborty, Shuhan Yuan, Chenglong Fu, Depeng Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35704v1.pdf)  
  Keywords: video generation, benchmark, denoising, world model, robotics  
- **[CineDirector: Grounding Narrative Progression in Observation for Multi-Shot Video Generation](https://arxiv.org/abs/2612.33548v1)**  
  Authors: Anqi Li, Junhao Du, Xinyuan Chen, Guo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33548v1.pdf)  
  Keywords: film, video generation  
- **[Seeing Is Not Understanding: Where Vision-Language Models Fall Short in Surgical Video Analysis](https://arxiv.org/abs/2612.32050v1)**  
  Authors: Krirk Nirunwiroj, Nikhil Sharma, Angad Sandhu, Kai Zhang, Ibrahim Dehshini Ali, Vishal M. Patel, Everardo Hernandez-Quintela, S. Swaroop Vedula, Shameema Sikder, Daniel Khashabi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32050v1.pdf)  
  Keywords: medical, benchmark  
- **[GMWorld: Geometry-Aware Multimodal Generation for Autonomous Driving](https://arxiv.org/abs/2612.28461v1)**  
  Authors: Jinlong Wang, Yuang Jia, Junhong Lin, Linhui Wang, Siyuan Lu, Yaoyi Li, Lin Cheng, Wei Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28461v1.pdf)  
  Keywords: autonomous driving, evaluation, video generation, simulation  
- **[Beyond Motion Style Similarity: Camera Motion Plagiarism Detection and Localization in Generative Videos](https://arxiv.org/abs/2612.27918v1)**  
  Authors: Chengguo Zhang, Ping Ping, Zhiying Zhu, Zhenxing Qian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27918v1.pdf) | [![GitHub](https://img.shields.io/github/stars/charles335cs/CineGuard++?style=social)](https://github.com/charles335cs/CineGuard++)  
  Keywords: film, trajectory, video generation, style  
- **[WorldMax: Agentic Long Video Generation from a Code World](https://arxiv.org/abs/2612.25832v1)**  
  Authors: Renhua Ding, Jingwen Zhang, Xiao Yang, Kun He, Zhengwei Fang, Kang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25832v1.pdf) | [![GitHub](https://img.shields.io/github/stars/jankinf/WorldMax?style=social)](https://github.com/jankinf/WorldMax)  
  Keywords: video generation, long-form, video synthesis, long video, film  
- **[World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587v1)**  
  Authors: Xilai Li, Lei Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24587v1.pdf)  
  Keywords: dynamics, medical, physical, world model  

### Architecture & Efficiency

*Showing the latest 50 out of 340 papers*

- **[WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity](https://arxiv.org/abs/2612.41293v1)**  
  Authors: Man Jiang, Zhenshan Tan, Jialin Guan, Deyi Ji, Qi Zhu, Tianrun Chen, Lanyun Zhu, Xingyu Zhu, Xianyi Chen, Qi Cui, Cheng Chen, Yi Tan, Yanbin Hao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41293v1.pdf)  
  Keywords: dit, video synthesis, controllable  
- **[AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion](https://arxiv.org/abs/2612.41284v1)**  
  Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng, Jinhao Zhang, Penghao Zhao, Yuanbo Peng, Key Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41284v1.pdf)  
  Keywords: efficient, denoising, video diffusion, dit, distillation  
- **[HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283v1)**  
  Authors: Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41283v1.pdf)  
  Keywords: video generation, efficient, benchmark, architecture, dit, distillation  
- **[EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion](https://arxiv.org/abs/2612.41193v1)**  
  Authors: Hengyi Zhang, Jiayu Chen, Minyu Li, Maoliang Li, Yongyan Liu, Zihao Zheng, Guojie Luo, Xiang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41193v1.pdf)  
  Keywords: video generation, denoising, video diffusion, dit, trajectory, diffusion transformer  
- **[ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution](https://arxiv.org/abs/2612.41152v1)**  
  Authors: Alessio Spagnoletti, Yanhao Li, Pablo Arias, Gabriele Facciolo, Marcelo Pereyra, Andrés Almansa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41152v1.pdf)  
  Keywords: video diffusion, super-resolution, diffusion transformer, acceleration  
- **[World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084v1)**  
  Authors: Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang, Weiwei Xu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41084v1.pdf)  
  Keywords: video generation, physical, world model, controllable, video diffusion, diffusion model, interactive, dit, physics, dynamics  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: layout, video generation, video editing, video diffusion, autoregressive, diffusion model, dit, text-to-video, diffusion transformer  
- **[OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984v1)**  
  Authors: Hongyi Fu, Bin Wen, Kai Cheng, Haonan Fan, Changyi Liu, Zeyu Wang, Xuanyu Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40984v1.pdf)  
  Keywords: evaluation, video generation, dit  
- **[UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs](https://arxiv.org/abs/2612.40750v1)**  
  Authors: Zihao He, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40750v1.pdf)  
  Keywords: diffusion transformer, dit  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  

### Audio & Multi-modal

- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: i2v, video generation, t2v, image-to-video, dit, multi-modal  
- **[DragAV: Motion-Controllable Joint Audio-Video Generation](https://arxiv.org/abs/2612.34078v1)**  
  Authors: Guangzhao Li, Jiaming Wang, Huayu Zheng, Qingyan Wei, Xiufeng Song, Yunan Ding, Chaoyang Zhang, Xiaohong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34078v1.pdf)  
  Keywords: video generation, benchmark, controllable, sound, dit, trajectory  
- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: evaluation, video generation, sound, benchmark  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: avatar, audio-driven, autoregressive, video diffusion, diffusion model, interactive  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: sound, evaluation, music video, distillation  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: novel view, world model, controllable, video diffusion, diffusion model, dit, sound  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: sound, efficient  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, trajectory, evaluation, dit  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: benchmark, world model, video diffusion, interactive, dit, multi-modal  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: video diffusion, diffusion transformer, dit, multi-modal  

### Controllable Generation

*Showing the latest 50 out of 131 papers*

- **[WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity](https://arxiv.org/abs/2612.41293v1)**  
  Authors: Man Jiang, Zhenshan Tan, Jialin Guan, Deyi Ji, Qi Zhu, Tianrun Chen, Lanyun Zhu, Xingyu Zhu, Xianyi Chen, Qi Cui, Cheng Chen, Yi Tan, Yanbin Hao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41293v1.pdf)  
  Keywords: dit, video synthesis, controllable  
- **[EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion](https://arxiv.org/abs/2612.41193v1)**  
  Authors: Hengyi Zhang, Jiayu Chen, Minyu Li, Maoliang Li, Yongyan Liu, Zihao Zheng, Guojie Luo, Xiang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41193v1.pdf)  
  Keywords: video generation, denoising, video diffusion, dit, trajectory, diffusion transformer  
- **[World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084v1)**  
  Authors: Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang, Weiwei Xu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41084v1.pdf)  
  Keywords: video generation, physical, world model, controllable, video diffusion, diffusion model, interactive, dit, physics, dynamics  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: layout, video generation, video editing, video diffusion, autoregressive, diffusion model, dit, text-to-video, diffusion transformer  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: layout, novel view, world model, streaming, autoregressive, camera control, trajectory  
- **[PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](https://arxiv.org/abs/2612.37847v1)**  
  Authors: Cheng Yang, Chen Shi, Li Jiang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37847v1.pdf)  
  Keywords: layout, video generation, world model, video diffusion, camera control, diffusion model, interactive, trajectory  
- **[EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)**  
  Authors: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37754v1.pdf)  
  Keywords: world model, body motion, flow matching, simulation, trajectory  
- **[Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing](https://arxiv.org/abs/2612.37715v1)**  
  Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37715v1.pdf)  
  Keywords: video diffusion, trajectory, diffusion model, multi-view video  

### Human & Character Animation

- **[EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)**  
  Authors: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37754v1.pdf)  
  Keywords: world model, body motion, flow matching, simulation, trajectory  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: video generation, benchmark, physical, image-to-video, body motion, dit  
- **[Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v1)**  
  Authors: Zhengjia Li, Mingjun Zhao, Xiaopeng Sun, Siqi Chen, Jie Yang, Haolan Chen, Yanyifan Wang, Zhehao Fan, Jia He, Xiangheng He, Junjie Zhang, Wenbin Liu, Jinbo Huang, Peng Cao, Jian Tang, Jiang Bian, Zang Li, Yu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35768v1.pdf)  
  Keywords: avatar, controllable, streaming, super-resolution, interactive, distillation  
- **[GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497v1)**  
  Authors: Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35497v1.pdf)  
  Keywords: avatar, video diffusion, identity, diffusion model, dit, dynamics  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v1)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v1.pdf)  
  Keywords: i2v, video generation, benchmark, physical, image-to-video, human animation  
- **[See as I Move, Move as I See: World Modeling with Human Motion](https://arxiv.org/abs/2612.28024v1)**  
  Authors: Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28024v1.pdf)  
  Keywords: dit, video generation, world model, human motion  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: avatar, audio-driven, autoregressive, video diffusion, diffusion model, interactive  
- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: evaluation, dit, human motion  
- **[Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)**  
  Authors: Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13701v1.pdf)  
  Keywords: evaluation, video generation, world model, body motion, dit  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: video editing, avatar, style, identity, dit, film  

### Image-to-Video Generation

- **[Anchor Frame Bridging for Coherent First-Last Frame Video Generation](https://arxiv.org/abs/2612.38254v1)**  
  Authors: Xuehan Hou, Meng Fan, Pengchong Qiao, Zesen Cheng, Yian Zhao, Lei Zhu, Kaiwen Cheng, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38254v1.pdf)  
  Keywords: i2v, temporal consistency, video generation  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: video generation, benchmark, physical, image-to-video, body motion, dit  
- **[Event-Guided Preference Optimization for Laboratory Video Generation](https://arxiv.org/abs/2612.36521v1)**  
  Authors: Ruofei Bai, Enze Ye, He Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36521v1.pdf)  
  Keywords: i2v, video generation, benchmark, denoising, physical  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: motion control, evaluation, video generation, video editing, image-to-video, robotics, video diffusion, diffusion model, dit, simulation  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: i2v, video generation, t2v, image-to-video, dit, multi-modal  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v1)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v1.pdf)  
  Keywords: i2v, video generation, benchmark, physical, image-to-video, human animation  
- **[Motion Planning Before Pixel Synthesis in Image-to-Video Generation](https://arxiv.org/abs/2612.34189v1)**  
  Authors: Qingran Cai, Huaiyu Wu, Shaobo Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34189v1.pdf)  
  Keywords: i2v, motion control, video generation, denoising, physics-aware, physical, image-to-video, video diffusion, diffusion model, physics  
- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: i2v, evaluation, benchmark, t2v, image-to-video, world model, temporal consistency, dit, text-to-video  
- **[How Should We Loop a Video Diffusion Transformer?](https://arxiv.org/abs/2612.32796v1)**  
  Authors: Haomin Zuo, Qiyang Zhou, Li Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32796v1.pdf)  
  Keywords: i2v, denoising, image-to-video, video diffusion, text-to-video, diffusion transformer  
- **[Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer](https://arxiv.org/abs/2612.30295v1)**  
  Authors: Jiayang Xu, Majun Zhang, Siyu Chen, Changhao Pan, Zehan Wang, Xiaoda Yang, Fan Zhuo, Chenyuhao Wen, Zhou Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30295v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://reveris123.github.io/reveris)  
  Keywords: dit, image-to-video, distillation  

### Long Video Generation

*Showing the latest 50 out of 95 papers*

- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: layout, video generation, video editing, video diffusion, autoregressive, diffusion model, dit, text-to-video, diffusion transformer  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: layout, novel view, world model, streaming, autoregressive, camera control, trajectory  
- **[StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090v1)**  
  Authors: Yanzuo Lu, Tian Ye, Yitong Li, Shuchen Xue, Haozhe Liu, Jiankang Deng, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39090v1.pdf)  
  Keywords: denoising, distillation, world model, streaming, video diffusion, interactive, physics, simulation  
- **[Anchor Frame Bridging for Coherent First-Last Frame Video Generation](https://arxiv.org/abs/2612.38254v1)**  
  Authors: Xuehan Hou, Meng Fan, Pengchong Qiao, Zesen Cheng, Yian Zhao, Lei Zhu, Kaiwen Cheng, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38254v1.pdf)  
  Keywords: i2v, temporal consistency, video generation  
- **[EverMem: Online Updating and Evolving World States for Long Video Generation](https://arxiv.org/abs/2612.37775v1)**  
  Authors: Yukai Shi, Xiaohang Zhan, Soo Ye Kim, Hyeonho Jeong, Yao-Chih Lee, Yijun Li, Yan Kang, Ding Liu, Zhe Lin, Heung-Yeung Shum, Yuqian Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37775v1.pdf)  
  Keywords: long video, video generation, dit  
- **[VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)**  
  Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37737v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PolyU-VCLab/VOVR?style=social)](https://github.com/PolyU-VCLab/VOVR)  
  Keywords: t2v, text-to-video, super-resolution, diffusion model, dit, temporal consistency, diffusion transformer, video restoration  
- **[POT-RAG: Patch-Level Optimal Transport for Retrieval-Augmented Long Video Generation](https://arxiv.org/abs/2612.37429v1)**  
  Authors: Zhizun Zeng, Dongsheng Wang, Dandan Guo, Miaoge Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37429v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://POT-RAG.github.io/POT-RAG)  
  Keywords: autoregressive, long video, video generation, dit  
- **[VoxelMem: video generation with 4D voxel control and memory](https://arxiv.org/abs/2612.36479v1)**  
  Authors: Zhiyuan Zhang, Jingbo Zhang, Zhitong Huang, Qi Sun, Haitao Lin, Shenghao Zhang, Yuzhen Liu, Jing Liao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36479v1.pdf)  
  Keywords: layout, video generation, controllable, streaming, identity, long video  
- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**  
  Authors: Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu, Hao Liang, Zishan Shu, Jiahui Liang, Weikang Li, Yunfang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36125v2.pdf)  
  Keywords: video editing, temporal consistency, dit, benchmark  

### Personalization & Customization

*Showing the latest 50 out of 58 papers*

- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  
- **[HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction](https://arxiv.org/abs/2612.40471v1)**  
  Authors: Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40471v1.pdf)  
  Keywords: video generation, denoising, latent video, video diffusion, identity, diffusion model  
- **[CineRef: Cinematic Reference-Guided Video Generation](https://arxiv.org/abs/2612.39190v2)**  
  Authors: Qihang Zhou, Chuming Lin, Bin-Bin Gao, Feifan Xu, Xu Chen, Junwei Zhu, Chengjie Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39190v2.pdf)  
  Keywords: identity, video generation, dit  
- **[MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307v1)**  
  Authors: Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38307v1.pdf)  
  Keywords: evaluation, video generation, physical, world model, identity, dit, dynamics  
- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373v1)**  
  Authors: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37373v1.pdf)  
  Keywords: evaluation, video generation, benchmark, identity, film  
- **[VoxelMem: video generation with 4D voxel control and memory](https://arxiv.org/abs/2612.36479v1)**  
  Authors: Zhiyuan Zhang, Jingbo Zhang, Zhitong Huang, Qi Sun, Haitao Lin, Shenghao Zhang, Yuzhen Liu, Jing Liao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36479v1.pdf)  
  Keywords: layout, video generation, controllable, streaming, identity, long video  
- **[SAX: Advancing Video Diffusion Models for Sequential Action Execution](https://arxiv.org/abs/2612.36432v1)**  
  Authors: Haoyu Wang, Baorui Ma, Donglin Di, Shiliang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36432v1.pdf)  
  Keywords: concept, video diffusion, diffusion model, distillation, diffusion transformer  
- **[GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497v1)**  
  Authors: Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35497v1.pdf)  
  Keywords: avatar, video diffusion, identity, diffusion model, dit, dynamics  
- **[ViGen: Learning to Navigate Generated Video Trajectories for Dynamic Image Editing](https://arxiv.org/abs/2612.34284v1)**  
  Authors: Lihui Luo, Joongwon Chae, Zichen Liang, Peipei Ran, Peiwu Qin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34284v1.pdf)  
  Keywords: dit, style  
- **[VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers](https://arxiv.org/abs/2612.34255v1)**  
  Authors: Lai Wei, Yatai Li, Junhao Zhou, Xing Wang, Jin Wang, Xiaoyu Chen, Xuerui Qiu, Xiangyu Zou, Jun Lan, Huijia Zhu, Weiqiang Wang, Yue Wang, Linghe Kong, Weiran Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34255v1.pdf)  
  Keywords: evaluation, video generation, denoising, style, autoregressive, flow matching, dit  

### Physical Understanding

*Showing the latest 50 out of 137 papers*

- **[World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084v1)**  
  Authors: Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang, Weiwei Xu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41084v1.pdf)  
  Keywords: video generation, physical, world model, controllable, video diffusion, diffusion model, interactive, dit, physics, dynamics  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: video generation, benchmark, video editing, physical, dit, physics, simulation, dynamics  
- **[StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090v1)**  
  Authors: Yanzuo Lu, Tian Ye, Yitong Li, Shuchen Xue, Haozhe Liu, Jiankang Deng, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39090v1.pdf)  
  Keywords: denoising, distillation, world model, streaming, video diffusion, interactive, physics, simulation  
- **[ConvT3: Structured State Kernels for Convolutional State Space Models](https://arxiv.org/abs/2612.38631v1)**  
  Authors: Jaeyoung Hong, Yun Young Choi, Joohwan Ko, Minseon Gwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38631v1.pdf)  
  Keywords: video generation, physical, dynamics, efficient  
- **[PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation](https://arxiv.org/abs/2612.38532v1)**  
  Authors: Tianyi Li, Zhengyu Fang, Xiaoge Zhang, Kaiyu Tang, Huiyuan Chen, Yuzhong Chen, Zhimeng Jiang, Yuanxi Li, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38532v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://shphoebus.github.io/PhyMem)  
  Keywords: video generation, dynamics, physical, video diffusion, diffusion model, dit, text-to-video, diffusion transformer  
- **[MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307v1)**  
  Authors: Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38307v1.pdf)  
  Keywords: evaluation, video generation, physical, world model, identity, dit, dynamics  
- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**  
  Authors: Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37228v1.pdf)  
  Keywords: video generation, physical, dit, video synthesis, simulation, text-to-video, physical simulation, dynamics  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: video generation, benchmark, physical, image-to-video, body motion, dit  

### Surveys & Benchmarks

*Showing the latest 50 out of 216 papers*

- **[HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283v1)**  
  Authors: Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41283v1.pdf)  
  Keywords: video generation, efficient, benchmark, architecture, dit, distillation  
- **[OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984v1)**  
  Authors: Hongyi Fu, Bin Wen, Kai Cheng, Haonan Fan, Changyi Liu, Zeyu Wang, Xuanyu Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40984v1.pdf)  
  Keywords: evaluation, video generation, dit  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: video generation, benchmark, video editing, physical, dit, physics, simulation, dynamics  
- **[Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353v1)**  
  Authors: Guanxu Chen, Qihao Lin, Jingyi Yang, Xiaoya Lu, Xuhao Hu, Bo Zhang, Xia Hu, Zhuan Shi, Jing Shao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39353v1.pdf)  
  Keywords: evaluation  
- **[See2Work: Benchmarking Working Agents in Realistic Visual Workspaces](https://arxiv.org/abs/2612.39200v1)**  
  Authors: Zhen Fang, Xinyu Liu, Zhiming Zhang, Yiran Zhu, Qisheng Su, Haodong Li, Yongxuan Lv, Ziyan Liu, Kou Shi, Yixuan Ye, Zehui Chen, Lin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39200v1.pdf)  
  Keywords: evaluation, dit, benchmark  
- **[KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337v1)**  
  Authors: Dongyun Zou, Yixin Dong, Junxian Guo, Song Bian, Hongyi Jin, Yahui Cui, Avery Huang, Mengmeng Sun, Alan Wang, Junlin Liu, Haozheng Fan, Zihao Ye, Junru Shao, Ruyi Xu, Xingyang Li, Sihao Liu, Xiaoyu Zhang, Lesheng Jin, Jiacheng Yang, Tianqi Chen, Luis Ceze, Song Han, Ligeng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38337v1.pdf) | [![GitHub](https://img.shields.io/github/stars/NVlabs/kda?style=social)](https://github.com/NVlabs/kda)  
  Keywords: evaluation, video generation  
- **[MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307v1)**  
  Authors: Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38307v1.pdf)  
  Keywords: evaluation, video generation, physical, world model, identity, dit, dynamics  
- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373v1)**  
  Authors: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37373v1.pdf)  
  Keywords: evaluation, video generation, benchmark, identity, film  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: video generation, benchmark, physical, image-to-video, body motion, dit  

### Text-to-Video Generation

*Showing the latest 50 out of 52 papers*

- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: layout, video generation, video editing, video diffusion, autoregressive, diffusion model, dit, text-to-video, diffusion transformer  
- **[PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation](https://arxiv.org/abs/2612.38532v1)**  
  Authors: Tianyi Li, Zhengyu Fang, Xiaoge Zhang, Kaiyu Tang, Huiyuan Chen, Yuzhong Chen, Zhimeng Jiang, Yuanxi Li, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38532v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://shphoebus.github.io/PhyMem)  
  Keywords: video generation, dynamics, physical, video diffusion, diffusion model, dit, text-to-video, diffusion transformer  
- **[VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)**  
  Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37737v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PolyU-VCLab/VOVR?style=social)](https://github.com/PolyU-VCLab/VOVR)  
  Keywords: t2v, text-to-video, super-resolution, diffusion model, dit, temporal consistency, diffusion transformer, video restoration  
- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**  
  Authors: Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37228v1.pdf)  
  Keywords: video generation, physical, dit, video synthesis, simulation, text-to-video, physical simulation, dynamics  
- **[ProMoA-VPO: Progressive Multi-Objective Alignment for Video Prompt Optimization](https://arxiv.org/abs/2612.37096v1)**  
  Authors: Ji-Hye Oh, Hyun Jung Lee, Eunjung Jo, Tae-Eui Kam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37096v1.pdf)  
  Keywords: text-to-video, evaluation, t2v, dit  
- **[Dual-PAG: Bidirectional Perturbed-Attention Guidance for Residue-Free Video Editing](https://arxiv.org/abs/2612.36471v1)**  
  Authors: Jeongseon Oh, Suwoong Yeom, ChangHee Yang, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36471v1.pdf)  
  Keywords: text-driven video, video editing, dit  
- **[States Before Pixels: Large-scale Text-to-Video Generation in Representation Space](https://arxiv.org/abs/2612.35523v1)**  
  Authors: Tianxing Wu, Yuanzheng Ci, Kaixin Ding, Xin Tao, Pengfei Wan, Ziwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35523v1.pdf)  
  Keywords: video generation, denoising, flow matching, dit, text-to-video, dynamics  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: i2v, video generation, t2v, image-to-video, dit, multi-modal  
- **[Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion](https://arxiv.org/abs/2612.34419v1)**  
  Authors: Nannan Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34419v1.pdf)  
  Keywords: evaluation, video generation, denoising, t2v, video diffusion, diffusion model, text-to-video  
- **[Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering](https://arxiv.org/abs/2612.33823v1)**  
  Authors: Qianli Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33823v1.pdf)  
  Keywords: video generation, dynamics, t2v, physical, video diffusion, temporal consistency, identity, dit, text-to-video, diffusion transformer  

### Video Editing

- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: layout, video generation, video editing, video diffusion, autoregressive, diffusion model, dit, text-to-video, diffusion transformer  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: video generation, benchmark, video editing, physical, dit, physics, simulation, dynamics  
- **[Dual-PAG: Bidirectional Perturbed-Attention Guidance for Residue-Free Video Editing](https://arxiv.org/abs/2612.36471v1)**  
  Authors: Jeongseon Oh, Suwoong Yeom, ChangHee Yang, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36471v1.pdf)  
  Keywords: text-driven video, video editing, dit  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: motion control, evaluation, video generation, video editing, image-to-video, robotics, video diffusion, diffusion model, dit, simulation  
- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**  
  Authors: Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu, Hao Liang, Zishan Shu, Jiahui Liang, Weikang Li, Yunfang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36125v2.pdf)  
  Keywords: video editing, temporal consistency, dit, benchmark  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: trajectory, video generation, image-to-video, streaming, video diffusion, autoregressive, video-to-video, diffusion model, dit, distillation, text-to-video  
- **[Agentic Programming of Articulated Motion for Video Authoring and Editing](https://arxiv.org/abs/2612.25288v2)**  
  Authors: Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25288v2.pdf)  
  Keywords: motion control, video generation, benchmark, video editing, dit  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v2)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v2.pdf)  
  Keywords: video generation, video style transfer, style, distillation, subject-driven  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: video diffusion, diffusion model, interactive, simulation, video translation  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: text-driven video, video generation, physical, video-to-video, dit  

### Video Inpainting & Completion

- **[CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925v1)**  
  Authors: Feiyang Fu, Jianrong Zhang, Hehe Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36925v1.pdf) | [![GitHub](https://img.shields.io/github/stars/feiyangfu/CoRe-WAM?style=social)](https://github.com/feiyangfu/CoRe-WAM)  
  Keywords: video prediction, dit, efficient, distillation  
- **[Scene-to-Scene Translation in 3D with Video Generative Priors](https://arxiv.org/abs/2612.36757v1)**  
  Authors: Yuheng Liu, Xinke Li, Lingxiao Li, Ning Yu, Xiaohui Xie, Paul Debevec, Roshni Cooper, Yiwei Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36757v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yuheng.ink/project-page/scene-to-scene)  
  Keywords: video completion, dit  
- **[CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071v1)**  
  Authors: Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34071v1.pdf)  
  Keywords: physical, autoregressive, video diffusion, physics, simulation, video prediction  
- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: trajectory, video generation, architecture, controllable, depth-guided, text-to-video, video prediction  
- **[RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590v1)**  
  Authors: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28590v1.pdf)  
  Keywords: evaluation, video generation, video prediction, benchmark, efficient, physical, world model, streaming, action-conditioned, dit, distillation, diffusion transformer  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: video generation, controllable, video diffusion, autoregressive, camera control, diffusion model, dit, outpainting  
- **[Many Views, but When? Fusing Echocardiography Views During or After Pretraining](https://arxiv.org/abs/2612.21841v1)**  
  Authors: Simon Böhi, Andrea Agostini, Max Krähenmann, Julia E. Vogt, Thomas M. Sutter, Ece Ozkan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21841v1.pdf)  
  Keywords: video prediction  
- **[RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098v1)**  
  Authors: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren, Hongfeng Yu, Yixiao Wang, Xian Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20098v1.pdf) | [![GitHub](https://img.shields.io/github/stars/AICyberTeam/RingMo-World?style=social)](https://github.com/AICyberTeam/RingMo-World)  
  Keywords: video generation, video prediction, world model, architecture  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: video generation, dynamics, benchmark, world model, dit, simulation, temporal consistency, video prediction  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: video generation, video prediction, dynamics, efficient  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 76 papers*

- **[AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion](https://arxiv.org/abs/2612.41284v1)**  
  Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng, Jinhao Zhang, Penghao Zhao, Yuanbo Peng, Key Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41284v1.pdf)  
  Keywords: efficient, denoising, video diffusion, dit, distillation  
- **[EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion](https://arxiv.org/abs/2612.41193v1)**  
  Authors: Hengyi Zhang, Jiayu Chen, Minyu Li, Maoliang Li, Yongyan Liu, Zihao Zheng, Guojie Luo, Xiang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41193v1.pdf)  
  Keywords: video generation, denoising, video diffusion, dit, trajectory, diffusion transformer  
- **[ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution](https://arxiv.org/abs/2612.41152v1)**  
  Authors: Alessio Spagnoletti, Yanhao Li, Pablo Arias, Gabriele Facciolo, Marcelo Pereyra, Andrés Almansa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41152v1.pdf)  
  Keywords: video diffusion, super-resolution, diffusion transformer, acceleration  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction](https://arxiv.org/abs/2612.40471v1)**  
  Authors: Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40471v1.pdf)  
  Keywords: video generation, denoising, latent video, video diffusion, identity, diffusion model  
- **[StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090v1)**  
  Authors: Yanzuo Lu, Tian Ye, Yitong Li, Shuchen Xue, Haozhe Liu, Jiankang Deng, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39090v1.pdf)  
  Keywords: denoising, distillation, world model, streaming, video diffusion, interactive, physics, simulation  
- **[TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching](https://arxiv.org/abs/2612.39026v1)**  
  Authors: Hanxiao Sun, Mingxin Yang, Zebin He, Xintong Han, Chunchao Guo, Wenhan Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39026v1.pdf)  
  Keywords: denoising, video generation, diffusion transformer  
- **[VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)**  
  Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37737v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PolyU-VCLab/VOVR?style=social)](https://github.com/PolyU-VCLab/VOVR)  
  Keywords: t2v, text-to-video, super-resolution, diffusion model, dit, temporal consistency, diffusion transformer, video restoration  
- **[Event-Guided Preference Optimization for Laboratory Video Generation](https://arxiv.org/abs/2612.36521v1)**  
  Authors: Ruofei Bai, Enze Ye, He Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36521v1.pdf)  
  Keywords: i2v, video generation, benchmark, denoising, physical  
- **[Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v1)**  
  Authors: Zhengjia Li, Mingjun Zhao, Xiaopeng Sun, Siqi Chen, Jie Yang, Haolan Chen, Yanyifan Wang, Zhehao Fan, Jia He, Xiangheng He, Junjie Zhang, Wenbin Liu, Jinbo Huang, Peng Cao, Jian Tang, Jiang Bian, Zang Li, Yu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35768v1.pdf)  
  Keywords: avatar, controllable, streaming, super-resolution, interactive, distillation  

### World Models & Simulation

*Showing the latest 50 out of 129 papers*

- **[World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084v1)**  
  Authors: Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang, Weiwei Xu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41084v1.pdf)  
  Keywords: video generation, physical, world model, controllable, video diffusion, diffusion model, interactive, dit, physics, dynamics  
- **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)**  
  Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40964v1.pdf)  
  Keywords: evaluation, video generation, layout, denoising, autoregressive, physics, simulation, trajectory  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: video generation, physical, world model, controllable, architecture, style, video diffusion, interactive, simulation, autonomous driving, trajectory  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: video generation, benchmark, video editing, physical, dit, physics, simulation, dynamics  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: layout, novel view, world model, streaming, autoregressive, camera control, trajectory  
- **[StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090v1)**  
  Authors: Yanzuo Lu, Tian Ye, Yitong Li, Shuchen Xue, Haozhe Liu, Jiankang Deng, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39090v1.pdf)  
  Keywords: denoising, distillation, world model, streaming, video diffusion, interactive, physics, simulation  
- **[MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307v1)**  
  Authors: Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38307v1.pdf)  
  Keywords: evaluation, video generation, physical, world model, identity, dit, dynamics  
- **[PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](https://arxiv.org/abs/2612.37847v1)**  
  Authors: Cheng Yang, Chen Shi, Li Jiang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37847v1.pdf)  
  Keywords: layout, video generation, world model, video diffusion, camera control, diffusion model, interactive, trajectory  
- **[EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)**  
  Authors: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37754v1.pdf)  
  Keywords: world model, body motion, flow matching, simulation, trajectory  
- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**  
  Authors: Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37228v1.pdf)  
  Keywords: video generation, physical, dit, video synthesis, simulation, text-to-video, physical simulation, dynamics  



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
