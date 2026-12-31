# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-31 05:02:45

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

- [3D-aware Video Generation](#3d-aware-video-generation) (25 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (46 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (343 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (19 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (133 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (20 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (46 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (100 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (59 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (134 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (208 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (53 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (21 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (77 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (132 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764v1)**  
  Authors: Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid, Daneyal Rafique, Irtaza Khalid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47764v1.pdf)  
  Keywords: physical, 3d video, controllable, autonomous driving, video generation, simulation, physics, video diffusion, robotics  
- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: camera control, diffusion model, video generation, evaluation, multi-view video  
- **[HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors](https://arxiv.org/abs/2612.45443v1)**  
  Authors: Zimu Zhang, Chenghong Li, Ziming Quan, Lingwei Dang, Wei Min, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45443v1.pdf)  
  Keywords: diffusion model, novel view, dit, multi-view video, video diffusion  
- **[STAGEs: Static-Temporal Adaptive Gaussian Estimation](https://arxiv.org/abs/2612.42756v1)**  
  Authors: Yinglong Li, Donghui Shen, Xiaoyu Zhang, Zhichao Ye, Hongyu Wu, Lili Wang, Aimin Hao, Guofeng Zhang, Haomin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42756v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://inspatio.github.io/stages)  
  Keywords: multi-view video  
- **[DrivENVS: Generative Novel View Synthesis from Monocular Driving Videos](https://arxiv.org/abs/2612.41578v1)**  
  Authors: Phuc D. A. Nguyen, Samin Khan, Ming C. Lin, Sudipta N. Sinha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41578v1.pdf)  
  Keywords: diffusion model, novel view, dit, efficient, video diffusion  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: camera control, world model, novel view, autoregressive, layout, trajectory, streaming  
- **[Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing](https://arxiv.org/abs/2612.37715v1)**  
  Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37715v1.pdf)  
  Keywords: diffusion model, trajectory, video diffusion, multi-view video  
- **[View4D: Synchronized Multi-View Video Generation in the Open World](https://arxiv.org/abs/2612.35197v2)**  
  Authors: Yunzhi Yan, Zhen Xu, Haotong Lin, Yifu Zhang, Sida Peng, Yi Jiang, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35197v2.pdf)  
  Keywords: trajectory, world model, multi-view video, video generation  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: denoising, novel view, dynamics, video generation  
- **[KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models](https://arxiv.org/abs/2612.34143v1)**  
  Authors: Quanhui Tang, Daiguo Zhou, Peng Zhang, Fei Wang, Jian Luan, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34143v1.pdf)  
  Keywords: world model, controllable, 3d-aware, dit, trajectory, dynamics, benchmark, identity, video diffusion  

### Applications

- **[Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764v1)**  
  Authors: Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid, Daneyal Rafique, Irtaza Khalid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47764v1.pdf)  
  Keywords: physical, 3d video, controllable, autonomous driving, video generation, simulation, physics, video diffusion, robotics  
- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391v1)**  
  Authors: Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45391v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://reelvolve.github.io)  
  Keywords: dit, creative, video generation  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: interactive, avatar, autoregressive, video generation, dit, distillation, film, streaming, video editing  
- **[CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](https://arxiv.org/abs/2612.44984v1)**  
  Authors: Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44984v1.pdf)  
  Keywords: controllable, video generation, dit, creative, dynamics, film  
- **[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398v2)**  
  Authors: Genmo Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44398v2.pdf)  
  Keywords: physical, world model, simulation, dit, distillation, dynamics, benchmark, robotics  
- **[AdMuse Playable: An Agent for Automated Interactive Ad Production](https://arxiv.org/abs/2612.42888v1)**  
  Authors: Tianyu Chang, Shiyu Tian, Tong Guo, Xinru Zhang, Peng Shi, Yafeng Ma, Jiajin He, Qinglin Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42888v1.pdf)  
  Keywords: creative, interactive  
- **[Natural Image and Video Foundation Models Become Strong and Scalable 3D Medical Segmenters](https://arxiv.org/abs/2612.42442v1)**  
  Authors: Yuwen Chen, Guillaume Chabin, Sasa Grbic, Han Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42442v1.pdf)  
  Keywords: medical, benchmark  
- **[ReSightDrive:Learning from Privileged Futures and Sample Disagreement in World-Action Models](https://arxiv.org/abs/2612.43213v1)**  
  Authors: Yuhao Su, Boyang Jia, Wanjun Du, Jiawei Pan, Yang Li, Shunli Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43213v1.pdf)  
  Keywords: physical, autonomous driving, dit, distillation, trajectory, efficient  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: physical, world model, interactive, architecture, controllable, autonomous driving, style, video generation, simulation, trajectory, video diffusion  
- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373v1)**  
  Authors: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37373v1.pdf)  
  Keywords: video generation, evaluation, film, benchmark, identity  

### Architecture & Efficiency

*Showing the latest 50 out of 343 papers*

- **[ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](https://arxiv.org/abs/2612.48955v1)**  
  Authors: Minghe Li, Yang Sui, Xiao Jin, Yu Cheng, Bo Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48955v1.pdf)  
  Keywords: acceleration, autoregressive, video generation, efficient, i2v, denoising  
- **[Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805v1)**  
  Authors: Weiliang Huang, Huanrong Liu, Chengqin Wu, Bob Zhang, Yun Gu, Qi Dou, Guy Rosman, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48805v1.pdf)  
  Keywords: world model, video generation, dit, evaluation, trajectory, dynamics  
- **[DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](https://arxiv.org/abs/2612.48156v1)**  
  Authors: Jiaxin Wei, Jiancheng Wang, Xiong Wei, Boni Hu, Haoming Huang, Dongzhuo Wang, Wei Bi, Kaixuan Wang, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48156v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ZYT-AIM/DriveROM?style=social)](https://github.com/ZYT-AIM/DriveROM)  
  Keywords: controllable, autoregressive, video generation, simulation, dit, trajectory  
- **[Unified video compression for human and machine vision](https://arxiv.org/abs/2612.48144v1)**  
  Authors: Ruoke Yan, Yixin Gao, Fangqiu Yi, Yuanrong Wang, Jin Shang, Jiawei Shao, Chi Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48144v1.pdf)  
  Keywords: dit, diffusion model, benchmark  
- **[IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](https://arxiv.org/abs/2612.47745v1)**  
  Authors: Lei Huang, Zihan Zhu, Tong Ren, Zhengbo Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47745v1.pdf)  
  Keywords: physical, video generation, dit, dynamics, benchmark  
- **[Empowering Video Generators with High Dynamic Range via Decoupled Diffusion](https://arxiv.org/abs/2612.47711v1)**  
  Authors: Panjun Liu, Yuanshen Guan, Jiyuan Xia, Shida Sun, Yong Li, Zhiqiang Lang, Ruikang Xu, Chang Chen, Dehua Song, Fenglong Song, Zhiwei Xiong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47711v1.pdf)  
  Keywords: dit, video generation  
- **[SignDiT: Hand-Faithful Pose-Guided Video Generation for Sign Language](https://arxiv.org/abs/2612.47450v1)**  
  Authors: Zhewen He, Junyi Hu, Haomian Huang, Zhenhua Li, Yi Fang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47450v1.pdf)  
  Keywords: video generation, dit, pose-guided, human motion, identity  
- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: dit, streaming, controllable, video generation  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: world model, interactive, controllable, dit, benchmark  
- **[DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution](https://arxiv.org/abs/2612.46459v1)**  
  Authors: Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46459v1.pdf)  
  Keywords: dit, super-resolution  

### Audio & Multi-modal

- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: avatar, diffusion transformer, video generation, dit, distillation, identity, audio-driven  
- **[DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics](https://arxiv.org/abs/2612.44874v1)**  
  Authors: Tal Grutman, Tali Ilovitsh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44874v1.pdf) | [![GitHub](https://img.shields.io/github/stars/talg2324/dust?style=social)](https://github.com/talg2324/dust)  
  Keywords: simulation, dit, efficient, sound, physics  
- **[Hearing Where It Is Seen: Training-free Joint Generation of 360-degree Video and Object-level Spatial Audio for Virtual Reality](https://arxiv.org/abs/2612.44450v1)**  
  Authors: Minjae Kim, Sanghyun Seo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44450v1.pdf)  
  Keywords: physical, diffusion model, video diffusion, sound  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: video generation, dit, image-to-video, i2v, t2v, multi-modal  
- **[DragAV: Motion-Controllable Joint Audio-Video Generation](https://arxiv.org/abs/2612.34078v1)**  
  Authors: Guangzhao Li, Jiaming Wang, Huayu Zheng, Qingyan Wei, Xiufeng Song, Yunan Ding, Chaoyang Zhang, Xiaohong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34078v1.pdf)  
  Keywords: controllable, video generation, dit, trajectory, benchmark, sound  
- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: sound, evaluation, benchmark, video generation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: diffusion model, interactive, avatar, autoregressive, audio-driven, video diffusion  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: distillation, evaluation, music video, sound  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: diffusion model, world model, controllable, novel view, dit, sound, video diffusion  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: efficient, sound  

### Controllable Generation

*Showing the latest 50 out of 133 papers*

- **[Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805v1)**  
  Authors: Weiliang Huang, Huanrong Liu, Chengqin Wu, Bob Zhang, Yun Gu, Qi Dou, Guy Rosman, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48805v1.pdf)  
  Keywords: world model, video generation, dit, evaluation, trajectory, dynamics  
- **[CamDoctor: Benchmarking, Diagnosing, and Correcting Failures in Camera-Controlled Video Generation](https://arxiv.org/abs/2612.48447v1)**  
  Authors: Haoyu Tang, Lisheng Wen, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48447v1.pdf)  
  Keywords: evaluation, trajectory, benchmark, video generation  
- **[DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](https://arxiv.org/abs/2612.48156v1)**  
  Authors: Jiaxin Wei, Jiancheng Wang, Xiong Wei, Boni Hu, Haoming Huang, Dongzhuo Wang, Wei Bi, Kaixuan Wang, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48156v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ZYT-AIM/DriveROM?style=social)](https://github.com/ZYT-AIM/DriveROM)  
  Keywords: controllable, autoregressive, video generation, simulation, dit, trajectory  
- **[Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764v1)**  
  Authors: Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid, Daneyal Rafique, Irtaza Khalid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47764v1.pdf)  
  Keywords: physical, 3d video, controllable, autonomous driving, video generation, simulation, physics, video diffusion, robotics  
- **[Learning Motion Correspondence for Generative Line-Art Inbetweening](https://arxiv.org/abs/2612.47616v1)**  
  Authors: Yinhan Zhang, Xuyi Yang, Haoran Mo, Yue Ma, Zeyu Wang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47616v1.pdf)  
  Keywords: video synthesis, trajectory, benchmark  
- **[SignDiT: Hand-Faithful Pose-Guided Video Generation for Sign Language](https://arxiv.org/abs/2612.47450v1)**  
  Authors: Zhewen He, Junyi Hu, Haomian Huang, Zhenhua Li, Yi Fang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47450v1.pdf)  
  Keywords: video generation, dit, pose-guided, human motion, identity  
- **[PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](https://arxiv.org/abs/2612.47118v1)**  
  Authors: Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47118v1.pdf)  
  Keywords: depth-guided, world model, video generation  
- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: camera control, diffusion model, video generation, evaluation, multi-view video  
- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: dit, streaming, controllable, video generation  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: world model, interactive, controllable, dit, benchmark  

### Human & Character Animation

- **[SignDiT: Hand-Faithful Pose-Guided Video Generation for Sign Language](https://arxiv.org/abs/2612.47450v1)**  
  Authors: Zhewen He, Junyi Hu, Haomian Huang, Zhenhua Li, Yi Fang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47450v1.pdf)  
  Keywords: video generation, dit, pose-guided, human motion, identity  
- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: avatar, diffusion transformer, video generation, dit, distillation, identity, audio-driven  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: interactive, avatar, autoregressive, video generation, dit, distillation, film, streaming, video editing  
- **[EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)**  
  Authors: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37754v1.pdf)  
  Keywords: world model, flow matching, body motion, simulation, trajectory  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: physical, body motion, video generation, dit, image-to-video, benchmark  
- **[Joi C1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v2)**  
  Authors: Zhengjia Li, Mingjun Zhao, Xiaopeng Sun, Siqi Chen, Jie Yang, Haolan Chen, Yanyifan Wang, Zhehao Fan, Jia He, Xiangheng He, Junjie Zhang, Wenbin Liu, Jinbo Huang, Wenqi Wang, Peng Cao, Jian Tang, Jiang Bian, Zang Li, Yu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35768v2.pdf)  
  Keywords: interactive, avatar, dit, distillation, super-resolution, streaming  
- **[GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497v1)**  
  Authors: Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35497v1.pdf)  
  Keywords: diffusion model, avatar, dit, dynamics, identity, video diffusion  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v2)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v2.pdf)  
  Keywords: physical, video generation, human animation, image-to-video, i2v, benchmark  
- **[See as I Move, Move as I See: World Modeling with Human Motion](https://arxiv.org/abs/2612.28024v1)**  
  Authors: Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28024v1.pdf)  
  Keywords: dit, world model, human motion, video generation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: diffusion model, interactive, avatar, autoregressive, audio-driven, video diffusion  

### Image-to-Video Generation

- **[ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](https://arxiv.org/abs/2612.48955v1)**  
  Authors: Minghe Li, Yang Sui, Xiao Jin, Yu Cheng, Bo Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48955v1.pdf)  
  Keywords: acceleration, autoregressive, video generation, efficient, i2v, denoising  
- **[Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772v1)**  
  Authors: Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou, Jiankang Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43772v1.pdf) | [![GitHub](https://img.shields.io/github/stars/mvp-ai-lab/Relay-Forcing?style=social)](https://github.com/mvp-ai-lab/Relay-Forcing)  
  Keywords: camera control, world model, interactive, video generation, dit, evaluation, i2v, trajectory, distillation, streaming  
- **[FreeID: Calibrating Attention for Identity Preservation in Image-conditioned T2I Models](https://arxiv.org/abs/2612.43222v1)**  
  Authors: Wongi Jeong, Seunggyu Lee, Suh Yoon Jeon, Kyungryeol Lee, Se Young Chun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43222v1.pdf)  
  Keywords: diffusion model, dit, image-to-video, i2v, identity  
- **[Anchor Frame Bridging for Coherent First-Last Frame Video Generation](https://arxiv.org/abs/2612.38254v1)**  
  Authors: Xuehan Hou, Meng Fan, Pengchong Qiao, Zesen Cheng, Yian Zhao, Lei Zhu, Kaiwen Cheng, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38254v1.pdf)  
  Keywords: temporal consistency, i2v, video generation  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: physical, body motion, video generation, dit, image-to-video, benchmark  
- **[Event-Guided Preference Optimization for Laboratory Video Generation](https://arxiv.org/abs/2612.36521v1)**  
  Authors: Ruofei Bai, Enze Ye, He Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36521v1.pdf)  
  Keywords: physical, video generation, i2v, benchmark, denoising  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: diffusion model, video generation, simulation, dit, evaluation, image-to-video, motion control, video editing, video diffusion, robotics  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: video generation, dit, image-to-video, i2v, t2v, multi-modal  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v2)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v2.pdf)  
  Keywords: physical, video generation, human animation, image-to-video, i2v, benchmark  
- **[Motion Planning Before Pixel Synthesis in Image-to-Video Generation](https://arxiv.org/abs/2612.34189v1)**  
  Authors: Qingran Cai, Huaiyu Wu, Shaobo Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34189v1.pdf)  
  Keywords: physical, diffusion model, video generation, image-to-video, i2v, motion control, physics, denoising, physics-aware, video diffusion  

### Long Video Generation

*Showing the latest 50 out of 100 papers*

- **[ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](https://arxiv.org/abs/2612.48955v1)**  
  Authors: Minghe Li, Yang Sui, Xiao Jin, Yu Cheng, Bo Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48955v1.pdf)  
  Keywords: acceleration, autoregressive, video generation, efficient, i2v, denoising  
- **[DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](https://arxiv.org/abs/2612.48156v1)**  
  Authors: Jiaxin Wei, Jiancheng Wang, Xiong Wei, Boni Hu, Haoming Huang, Dongzhuo Wang, Wei Bi, Kaixuan Wang, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48156v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ZYT-AIM/DriveROM?style=social)](https://github.com/ZYT-AIM/DriveROM)  
  Keywords: controllable, autoregressive, video generation, simulation, dit, trajectory  
- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: dit, streaming, controllable, video generation  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: interactive, video generation, benchmark, streaming, identity  
- **[GuideStar: Architecture-Native Spatial Guidance for Space-Time Autoregression Video Generation](https://arxiv.org/abs/2612.46257v1)**  
  Authors: Shanhui Mo, Yuanpeng Chen, Jingyi Tang, Yue Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46257v1.pdf)  
  Keywords: architecture, temporal consistency, autoregressive, video generation, layout, dit  
- **[Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](https://arxiv.org/abs/2612.46189v1)**  
  Authors: Yihan Guo, Xin Liu, Yanqing Zhu, Mu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46189v1.pdf)  
  Keywords: video diffusion, autoregressive, long-form  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: interactive, avatar, autoregressive, video generation, dit, distillation, film, streaming, video editing  
- **[PaceKV: Progressive Coding of Shared Activations for Autoregressive Video Diffusion](https://arxiv.org/abs/2612.44317v1)**  
  Authors: Jun Ouyang, Shankai Chen, Feng Ding, Haisheng Fu, Siyu Zhu, Jie Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44317v1.pdf)  
  Keywords: video diffusion, autoregressive  
- **[Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772v1)**  
  Authors: Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou, Jiankang Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43772v1.pdf) | [![GitHub](https://img.shields.io/github/stars/mvp-ai-lab/Relay-Forcing?style=social)](https://github.com/mvp-ai-lab/Relay-Forcing)  
  Keywords: camera control, world model, interactive, video generation, dit, evaluation, i2v, trajectory, distillation, streaming  
- **[ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](https://arxiv.org/abs/2612.43692v1)**  
  Authors: Wenqi Ouyang, Yifan Zhou, Yuxi Wang, Yushi Lan, Zeqi Xiao, Xiaoyang Kang, Lei Yang, Shuai Yang, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43692v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vicky0522.github.io/recollage-webpage)  
  Keywords: diffusion model, long video, controllable, autoregressive, text-to-video, video generation, dit, benchmark, video diffusion  

### Personalization & Customization

*Showing the latest 50 out of 59 papers*

- **[SignDiT: Hand-Faithful Pose-Guided Video Generation for Sign Language](https://arxiv.org/abs/2612.47450v1)**  
  Authors: Zhewen He, Junyi Hu, Haomian Huang, Zhenhua Li, Yi Fang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47450v1.pdf)  
  Keywords: video generation, dit, pose-guided, human motion, identity  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: interactive, video generation, benchmark, streaming, identity  
- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: avatar, diffusion transformer, video generation, dit, distillation, identity, audio-driven  
- **[LiveHuman-Omni: Towards Unified Control of Human Appearance, Motion and Voice in Audiovisual Generation](https://arxiv.org/abs/2612.42025v1)**  
  Authors: Tengjie Li, Tao Liu, Xiyang Li, Rong Qin, Ke Lin, Shikui Tu, Youzheng Wu, Xiaodong He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42025v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tjielee.github.io/LiveHuman-Omni)  
  Keywords: denoising, identity, distillation, video generation  
- **[FoMo: Generative 4D Morphing for Motion Tracking](https://arxiv.org/abs/2612.42019v1)**  
  Authors: Yuzhuo Ao, Minyue Dai, Yumeng Li, Ying-Tian Liu, Yuan-Chen Guo, Yinghao Xu, Yan-Pei Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42019v1.pdf)  
  Keywords: architecture, flow matching, video generation, trajectory, identity  
- **[StyleSlot: Temporal Slot Separation and Scheduled Anti-CFG Distillation for Style Transfer](https://arxiv.org/abs/2612.41771v2)**  
  Authors: Enzo Vega, Rafael Carlos, Diego Espadero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41771v2.pdf)  
  Keywords: subject-driven, style, video generation, dit, distillation, evaluation  
- **[VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416v1)**  
  Authors: Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, Janibul Bashir  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41416v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaash-lab.github.io/VideoGEAR)  
  Keywords: text-to-video, dit, video generation, benchmark, identity  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: physical, world model, interactive, architecture, controllable, autonomous driving, style, video generation, simulation, trajectory, video diffusion  
- **[HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction](https://arxiv.org/abs/2612.40471v1)**  
  Authors: Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40471v1.pdf)  
  Keywords: diffusion model, latent video, video generation, denoising, identity, video diffusion  
- **[CineRef: Cinematic Reference-Guided Video Generation](https://arxiv.org/abs/2612.39190v3)**  
  Authors: Qihang Zhou, Chuming Lin, Bin-Bin Gao, Feifan Xu, Xu Chen, Junwei Zhu, Chengjie Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39190v3.pdf)  
  Keywords: dit, identity, video generation  

### Physical Understanding

*Showing the latest 50 out of 134 papers*

- **[Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805v1)**  
  Authors: Weiliang Huang, Huanrong Liu, Chengqin Wu, Bob Zhang, Yun Gu, Qi Dou, Guy Rosman, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48805v1.pdf)  
  Keywords: world model, video generation, dit, evaluation, trajectory, dynamics  
- **[Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764v1)**  
  Authors: Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid, Daneyal Rafique, Irtaza Khalid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47764v1.pdf)  
  Keywords: physical, 3d video, controllable, autonomous driving, video generation, simulation, physics, video diffusion, robotics  
- **[IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](https://arxiv.org/abs/2612.47745v1)**  
  Authors: Lei Huang, Zihan Zhu, Tong Ren, Zhengbo Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47745v1.pdf)  
  Keywords: physical, video generation, dit, dynamics, benchmark  
- **[PixelWorld: Physically Consistent Video Generation with Pixel Programming](https://arxiv.org/abs/2612.47147v1)**  
  Authors: Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47147v1.pdf)  
  Keywords: physical, diffusion model, world model, video generation, simulation, dynamics, benchmark, physics, video diffusion  
- **[ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay](https://arxiv.org/abs/2612.45857v1)**  
  Authors: Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45857v1.pdf)  
  Keywords: simulation, physical, dit, video generation  
- **[Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](https://arxiv.org/abs/2612.45812v1)**  
  Authors: Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45812v1.pdf)  
  Keywords: video generation, dit, trajectory, benchmark, physics  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, video generation, simulation, dit, dynamics, benchmark, physics  
- **[CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](https://arxiv.org/abs/2612.44984v1)**  
  Authors: Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44984v1.pdf)  
  Keywords: controllable, video generation, dit, creative, dynamics, film  
- **[DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics](https://arxiv.org/abs/2612.44874v1)**  
  Authors: Tal Grutman, Tali Ilovitsh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44874v1.pdf) | [![GitHub](https://img.shields.io/github/stars/talg2324/dust?style=social)](https://github.com/talg2324/dust)  
  Keywords: simulation, dit, efficient, sound, physics  
- **[Hearing Where It Is Seen: Training-free Joint Generation of 360-degree Video and Object-level Spatial Audio for Virtual Reality](https://arxiv.org/abs/2612.44450v1)**  
  Authors: Minjae Kim, Sanghyun Seo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44450v1.pdf)  
  Keywords: physical, diffusion model, video diffusion, sound  

### Surveys & Benchmarks

*Showing the latest 50 out of 208 papers*

- **[Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805v1)**  
  Authors: Weiliang Huang, Huanrong Liu, Chengqin Wu, Bob Zhang, Yun Gu, Qi Dou, Guy Rosman, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48805v1.pdf)  
  Keywords: world model, video generation, dit, evaluation, trajectory, dynamics  
- **[CamDoctor: Benchmarking, Diagnosing, and Correcting Failures in Camera-Controlled Video Generation](https://arxiv.org/abs/2612.48447v1)**  
  Authors: Haoyu Tang, Lisheng Wen, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48447v1.pdf)  
  Keywords: evaluation, trajectory, benchmark, video generation  
- **[Unified video compression for human and machine vision](https://arxiv.org/abs/2612.48144v1)**  
  Authors: Ruoke Yan, Yixin Gao, Fangqiu Yi, Yuanrong Wang, Jin Shang, Jiawei Shao, Chi Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48144v1.pdf)  
  Keywords: dit, diffusion model, benchmark  
- **[IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](https://arxiv.org/abs/2612.47745v1)**  
  Authors: Lei Huang, Zihan Zhu, Tong Ren, Zhengbo Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47745v1.pdf)  
  Keywords: physical, video generation, dit, dynamics, benchmark  
- **[Learning Motion Correspondence for Generative Line-Art Inbetweening](https://arxiv.org/abs/2612.47616v1)**  
  Authors: Yinhan Zhang, Xuyi Yang, Haoran Mo, Yue Ma, Zeyu Wang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47616v1.pdf)  
  Keywords: video synthesis, trajectory, benchmark  
- **[PixelWorld: Physically Consistent Video Generation with Pixel Programming](https://arxiv.org/abs/2612.47147v1)**  
  Authors: Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47147v1.pdf)  
  Keywords: physical, diffusion model, world model, video generation, simulation, dynamics, benchmark, physics, video diffusion  
- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: camera control, diffusion model, video generation, evaluation, multi-view video  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: world model, interactive, controllable, dit, benchmark  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: interactive, video generation, benchmark, streaming, identity  
- **[LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields](https://arxiv.org/abs/2612.46125v1)**  
  Authors: Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46125v1.pdf)  
  Keywords: dit, evaluation, diffusion transformer, video diffusion  

### Text-to-Video Generation

*Showing the latest 50 out of 53 papers*

- **[BlockFit: Fitting Block Summaries for Sparse Video Attention](https://arxiv.org/abs/2612.46412v1)**  
  Authors: Runzhou Jiang, Sheng Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46412v1.pdf)  
  Keywords: text-to-video, video generation  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: diffusion model, acceleration, text-to-video, dit, trajectory, efficient, denoising  
- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)**  
  Authors: Xinghua Lou, Junjie Wang, Yitong Hong, Gezhong Pan, Yifan Yang, Yunxin Li, Xin Tao, Baotian Hu, Zhuotao Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45908v1.pdf)  
  Keywords: video generation, distillation, evaluation, benchmark, t2v  
- **[Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation](https://arxiv.org/abs/2612.44258v1)**  
  Authors: Shubo Lin, Yuyang Wanyan, Shanshan Zhao, Shiyin Lu, Weiming Hu, Qing-Guo Chen, Zhao Xu, Weihua Luo, Jin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44258v1.pdf)  
  Keywords: text-to-video, video generation, dit, evaluation, trajectory, efficient, benchmark, t2v  
- **[ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](https://arxiv.org/abs/2612.43692v1)**  
  Authors: Wenqi Ouyang, Yifan Zhou, Yuxi Wang, Yushi Lan, Zeqi Xiao, Xiaoyang Kang, Lei Yang, Shuai Yang, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43692v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vicky0522.github.io/recollage-webpage)  
  Keywords: diffusion model, long video, controllable, autoregressive, text-to-video, video generation, dit, benchmark, video diffusion  
- **[VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416v1)**  
  Authors: Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, Janibul Bashir  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41416v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaash-lab.github.io/VideoGEAR)  
  Keywords: text-to-video, dit, video generation, benchmark, identity  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: diffusion model, diffusion transformer, autoregressive, text-to-video, video generation, layout, dit, video editing, video diffusion  
- **[PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation](https://arxiv.org/abs/2612.38532v1)**  
  Authors: Tianyi Li, Zhengyu Fang, Xiaoge Zhang, Kaiyu Tang, Huiyuan Chen, Yuzhong Chen, Zhimeng Jiang, Yuanxi Li, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38532v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://shphoebus.github.io/PhyMem)  
  Keywords: physical, diffusion model, diffusion transformer, text-to-video, video generation, dit, dynamics, video diffusion  
- **[VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)**  
  Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37737v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PolyU-VCLab/VOVR?style=social)](https://github.com/PolyU-VCLab/VOVR)  
  Keywords: diffusion model, temporal consistency, diffusion transformer, video restoration, text-to-video, dit, t2v, super-resolution  
- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**  
  Authors: Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37228v1.pdf)  
  Keywords: physical, text-to-video, video synthesis, dit, simulation, video generation, dynamics, physical simulation  

### Video Editing

- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: interactive, avatar, autoregressive, video generation, dit, distillation, film, streaming, video editing  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: diffusion model, diffusion transformer, autoregressive, text-to-video, video generation, layout, dit, video editing, video diffusion  
- **[Perceive, Remember, Respond: Towards Interactive Streaming Video Generation](https://arxiv.org/abs/2612.43209v1)**  
  Authors: Haoran Jia, Qingyu Shi, Ziye Li, Haiyi Qiu, Jinrong Zhang, Yueyi Sun, Fang Li, Kai Zou, Jinbin Bai, Xiangpeng Yang, Xingyuan Bu, Hualiang Wang, Kai Wang, Henghui Ding, Jason Li, Jianlong Wu, Yunhai Tong, Shuicheng Yan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43209v1.pdf)  
  Keywords: world model, interactive, video generation, dit, benchmark, streaming, video editing  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: physical, video generation, simulation, dit, dynamics, benchmark, physics, video editing  
- **[Dual-PAG: Bidirectional Perturbed-Attention Guidance for Residue-Free Video Editing](https://arxiv.org/abs/2612.36471v1)**  
  Authors: Jeongseon Oh, Suwoong Yeom, ChangHee Yang, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36471v1.pdf)  
  Keywords: dit, text-driven video, video editing  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: diffusion model, video generation, simulation, dit, evaluation, image-to-video, motion control, video editing, video diffusion, robotics  
- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**  
  Authors: Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu, Hao Liang, Zishan Shu, Jiahui Liang, Weikang Li, Yunfang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36125v2.pdf)  
  Keywords: dit, temporal consistency, video editing, benchmark  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: diffusion model, autoregressive, text-to-video, video generation, dit, image-to-video, trajectory, video-to-video, distillation, streaming, video diffusion  
- **[Agentic Programming of Articulated Motion for Video Authoring and Editing](https://arxiv.org/abs/2612.25288v2)**  
  Authors: Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25288v2.pdf)  
  Keywords: video generation, dit, motion control, benchmark, video editing  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v2)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v2.pdf)  
  Keywords: subject-driven, style, video generation, distillation, video style transfer  

### Video Inpainting & Completion

- **[CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925v2)**  
  Authors: Feiyang Fu, Jianrong Zhang, Hehe Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36925v2.pdf) | [![GitHub](https://img.shields.io/github/stars/feiyangfu/CoRe-WAM?style=social)](https://github.com/feiyangfu/CoRe-WAM)  
  Keywords: dit, distillation, video prediction, efficient  
- **[Scene-to-Scene Translation in 3D with Video Generative Priors](https://arxiv.org/abs/2612.36757v1)**  
  Authors: Yuheng Liu, Xinke Li, Lingxiao Li, Ning Yu, Xiaohui Xie, Paul Debevec, Roshni Cooper, Yiwei Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36757v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yuheng.ink/project-page/scene-to-scene)  
  Keywords: dit, video completion  
- **[CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071v1)**  
  Authors: Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34071v1.pdf)  
  Keywords: physical, autoregressive, simulation, video prediction, physics, video diffusion  
- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: architecture, controllable, text-to-video, video generation, video prediction, trajectory, depth-guided  
- **[RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590v1)**  
  Authors: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28590v1.pdf)  
  Keywords: physical, world model, diffusion transformer, video generation, dit, evaluation, video prediction, action-conditioned, efficient, benchmark, distillation, streaming  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: camera control, diffusion model, controllable, autoregressive, video generation, dit, outpainting, video diffusion  
- **[Many Views, but When? Fusing Echocardiography Views During or After Pretraining](https://arxiv.org/abs/2612.21841v1)**  
  Authors: Simon Böhi, Andrea Agostini, Max Krähenmann, Julia E. Vogt, Thomas M. Sutter, Ece Ozkan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21841v1.pdf)  
  Keywords: video prediction  
- **[RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098v1)**  
  Authors: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren, Hongfeng Yu, Yixiao Wang, Xian Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20098v1.pdf) | [![GitHub](https://img.shields.io/github/stars/AICyberTeam/RingMo-World?style=social)](https://github.com/AICyberTeam/RingMo-World)  
  Keywords: architecture, video prediction, world model, video generation  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: world model, temporal consistency, video generation, simulation, dit, video prediction, dynamics, benchmark  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: video prediction, efficient, dynamics, video generation  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 77 papers*

- **[ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](https://arxiv.org/abs/2612.48955v1)**  
  Authors: Minghe Li, Yang Sui, Xiao Jin, Yu Cheng, Bo Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48955v1.pdf)  
  Keywords: acceleration, autoregressive, video generation, efficient, i2v, denoising  
- **[DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution](https://arxiv.org/abs/2612.46459v1)**  
  Authors: Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46459v1.pdf)  
  Keywords: dit, super-resolution  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: diffusion model, acceleration, text-to-video, dit, trajectory, efficient, denoising  
- **[CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation](https://arxiv.org/abs/2612.43732v1)**  
  Authors: Fengyuan Sun, Hui Chen, Ao Wang, Dandan Zheng, Jingdong Chen, Jungong Han, Guiguang Ding  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43732v1.pdf)  
  Keywords: diffusion transformer, acceleration, dit, distillation, efficient, dynamics, denoising  
- **[LTX2.5-SVS: Toward Streaming Joint Singing and Video Generation](https://arxiv.org/abs/2612.42539v1)**  
  Authors: Gaobin Yang, YingJie Sun, Zhihao Lai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42539v1.pdf)  
  Keywords: autoregressive, video generation, dit, distillation, denoising, streaming, video diffusion  
- **[LiveHuman-Omni: Towards Unified Control of Human Appearance, Motion and Voice in Audiovisual Generation](https://arxiv.org/abs/2612.42025v1)**  
  Authors: Tengjie Li, Tao Liu, Xiyang Li, Rong Qin, Ke Lin, Shikui Tu, Youzheng Wu, Xiaodong He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42025v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tjielee.github.io/LiveHuman-Omni)  
  Keywords: denoising, identity, distillation, video generation  
- **[SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation](https://arxiv.org/abs/2612.42023v1)**  
  Authors: Jia Li, Xiaomeng Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42023v1.pdf)  
  Keywords: interactive, temporal consistency, autoregressive, video generation, dit, benchmark, denoising  
- **[Causality Lives Between Steps: What Autoregressive Video Diffusion Needs from Its Past](https://arxiv.org/abs/2612.41961v1)**  
  Authors: Zekun Zhang, Yixiang Cai, Zhenyi Deng, Tianle Liu, Tianxiang Wang, Zhengyang Huang, Yuxi Liu, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41961v1.pdf)  
  Keywords: denoising, diffusion model, video diffusion, autoregressive  
- **[SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion](https://arxiv.org/abs/2612.41851v1)**  
  Authors: Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang, Xiuyuan Ma, Bing Wang, Guang Chen, Hangjun Ye, Zehua Ma, Weiming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41851v1.pdf)  
  Keywords: diffusion model, world model, interactive, autoregressive, distillation, trajectory, denoising, streaming, video diffusion  
- **[AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion](https://arxiv.org/abs/2612.41284v1)**  
  Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng, Jinhao Zhang, Penghao Zhao, Yuanbo Peng, Key Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41284v1.pdf)  
  Keywords: dit, distillation, efficient, denoising, video diffusion  

### World Models & Simulation

*Showing the latest 50 out of 132 papers*

- **[Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805v1)**  
  Authors: Weiliang Huang, Huanrong Liu, Chengqin Wu, Bob Zhang, Yun Gu, Qi Dou, Guy Rosman, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48805v1.pdf)  
  Keywords: world model, video generation, dit, evaluation, trajectory, dynamics  
- **[DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](https://arxiv.org/abs/2612.48156v1)**  
  Authors: Jiaxin Wei, Jiancheng Wang, Xiong Wei, Boni Hu, Haoming Huang, Dongzhuo Wang, Wei Bi, Kaixuan Wang, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48156v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ZYT-AIM/DriveROM?style=social)](https://github.com/ZYT-AIM/DriveROM)  
  Keywords: controllable, autoregressive, video generation, simulation, dit, trajectory  
- **[Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764v1)**  
  Authors: Raahim Arbaz, Walid Khalid, Muhammad Ibrahim Khalid, Daneyal Rafique, Irtaza Khalid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47764v1.pdf)  
  Keywords: physical, 3d video, controllable, autonomous driving, video generation, simulation, physics, video diffusion, robotics  
- **[PixelWorld: Physically Consistent Video Generation with Pixel Programming](https://arxiv.org/abs/2612.47147v1)**  
  Authors: Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47147v1.pdf)  
  Keywords: physical, diffusion model, world model, video generation, simulation, dynamics, benchmark, physics, video diffusion  
- **[PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](https://arxiv.org/abs/2612.47118v1)**  
  Authors: Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47118v1.pdf)  
  Keywords: depth-guided, world model, video generation  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: world model, interactive, controllable, dit, benchmark  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: interactive, video generation, benchmark, streaming, identity  
- **[ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay](https://arxiv.org/abs/2612.45857v1)**  
  Authors: Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45857v1.pdf)  
  Keywords: simulation, physical, dit, video generation  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, video generation, simulation, dit, dynamics, benchmark, physics  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: interactive, avatar, autoregressive, video generation, dit, distillation, film, streaming, video editing  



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
