# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-16 11:00:57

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

- [3D-aware Video Generation](#3d-aware-video-generation) (20 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (51 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (348 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (19 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (129 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (13 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (39 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (102 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (49 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (133 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (225 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (44 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (21 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (75 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (132 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: video diffusion, diffusion model, novel view, physical  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, video generation, world model, multi-view video, dit, dynamics, physical  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v2)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v2.pdf)  
  Keywords: video generation, interactive, controllable, evaluation, simulation, layout, world model, multi-view video, benchmark  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: evaluation, diffusion transformer, efficient, dit, benchmark, video diffusion, novel view  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: controllable, sound, diffusion model, world model, dit, video diffusion, novel view  
- **[Free360Head: Continuous-View Full-Head Generation via 3D-Aware Guidance](https://arxiv.org/abs/2612.19307v1)**  
  Authors: Weichao Liu, Weijie Wang, Jichao Zhang, Jingbo Zhang, Zhenyu Wu, Zheng Gu, Kun Wang, Bruno Lepri, Weizhi Nie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19307v1.pdf)  
  Keywords: video generation, diffusion transformer, depth-guided, trajectory, dit, video diffusion, identity, 3d-aware  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: efficient, video generation, benchmark, novel view  
- **[Atlas: Autoregressive View Synthesis from Reconstruction to Generation](https://arxiv.org/abs/2612.12474v1)**  
  Authors: Atlas Team, Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12474v1.pdf)  
  Keywords: diffusion model, dit, benchmark, autoregressive, novel view  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: video generation, world model, efficient, multi-view video, dit, dynamics, physical, architecture, action-conditioned  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: super-resolution, temporal consistency, video enhancement, image-to-video, video restoration, benchmark, novel view  

### Applications

*Showing the latest 50 out of 51 papers*

- **[World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587v1)**  
  Authors: Xilai Li, Lei Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24587v1.pdf)  
  Keywords: world model, dynamics, medical, physical  
- **[Everyone's a Director: A Trip to the Moon, recreated by 4.8 Million Votes](https://arxiv.org/abs/2612.24058v1)**  
  Authors: Mehul Agarwal, Gauri Agarwal, Aryaman Jain, Jean Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24058v1.pdf)  
  Keywords: film  
- **[DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving](https://arxiv.org/abs/2612.22613v1)**  
  Authors: Zhenjie Yang, Xinqi Wang, Haochen Tian, Caojun Wang, Shaofeng Zhang, Xiaosong Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22613v1.pdf)  
  Keywords: video generation, autonomous driving, trajectory, dynamics, benchmark, architecture  
- **[GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space](https://arxiv.org/abs/2612.22137v1)**  
  Authors: Sibing Yang, Haoang Lu, Zhenye Wang, Junnan Qi, Jianbo Zhao, Jie Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22137v1.pdf)  
  Keywords: autonomous driving, video generation, efficient, dynamics, architecture  
- **[JoLI: Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v2)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v2.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: video generation, autonomous driving, world model, trajectory, dit, architecture  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: film, diffusion model, trajectory, dit, image-to-video  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, efficient, video-to-video, medical  
- **[Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464v1)**  
  Authors: Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15464v1.pdf)  
  Keywords: image animation, dit, film  
- **[RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021v2)**  
  Authors: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14021v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://allenai.github.io/RobotDLSS)  
  Keywords: dit, robotics, simulation, evaluation  
- **[Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)**  
  Authors: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13678v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://program2video.github.io)  
  Keywords: video generation, interactive, controllable, diffusion transformer, layout, dit, physics, benchmark, video diffusion, identity, creative  

### Architecture & Efficiency

*Showing the latest 50 out of 348 papers*

- **[RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer](https://arxiv.org/abs/2612.24571v1)**  
  Authors: Haonan Li, Linxin Guo, Hongyuan Liang, Haojie Ren, Yu Tang, Simeng Tao, Jian Wen, Hao Yang, Xiaoya Yang, Dehai Yu, Huajian Yu, Yihan Zhang, Zhu Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24571v1.pdf)  
  Keywords: distillation, diffusion transformer, denoising  
- **[Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans](https://arxiv.org/abs/2612.24569v1)**  
  Authors: Chenxi Song, YuJie Yan, Jiuyun Zhang, Zirui Li, Minghui Hu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24569v1.pdf)  
  Keywords: layout, video generation, dit, style  
- **[GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling](https://arxiv.org/abs/2612.24557v1)**  
  Authors: Shuoyan Wei, Feng Li, Man Liu, Zeyu Xiao, Huihui Bai, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24557v1.pdf)  
  Keywords: video generation, super-resolution, diffusion model, efficient, dit, benchmark, upscaling  
- **[Benchmarking Video Reward Models Against Human Preference](https://arxiv.org/abs/2612.24019v1)**  
  Authors: Xianpan Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24019v1.pdf)  
  Keywords: dit, video generation, benchmark  
- **[UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990v1)**  
  Authors: Chenghao Liu, Haoyu Liu, WenKai Zhang, Yilun Sun, Yuanxiang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23990v1.pdf)  
  Keywords: dit, physical, architecture  
- **[CineMuse: Learning Cinematic Language from References for Multi-Shot Video Creation](https://arxiv.org/abs/2612.23824v1)**  
  Authors: Chubin Chen, Yang Jin, Kaixing Yang, Weilun Feng, Kun Xu, Dan Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23824v1.pdf)  
  Keywords: video generation, dit, architecture  
- **[SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision](https://arxiv.org/abs/2612.23533v1)**  
  Authors: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23533v1.pdf)  
  Keywords: video generation, trajectory, dit, benchmark, physical  
- **[Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313v1)**  
  Authors: Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23313v1.pdf)  
  Keywords: evaluation, diffusion transformer, super-resolution, streaming, efficient, dit, benchmark, video diffusion  
- **[GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors](https://arxiv.org/abs/2612.22925v1)**  
  Authors: Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22925v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gen-map.github.io)  
  Keywords: distillation, video generation, diffusion transformer, diffusion model, benchmark, architecture, video diffusion  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: video generation, controllable, outpainting, diffusion model, dit, autoregressive, video diffusion, camera control  

### Audio & Multi-modal

- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: sound, video generation, benchmark, evaluation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: interactive, avatar, diffusion model, autoregressive, video diffusion, audio-driven  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: distillation, sound, evaluation, music video  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: controllable, sound, diffusion model, world model, dit, video diffusion, novel view  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: sound, efficient  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, trajectory, dit, evaluation  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: interactive, world model, dit, benchmark, video diffusion, multi-modal  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: video diffusion, multi-modal, dit, diffusion transformer  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: video generation, talking head, dit, speech-driven, identity  
- **[ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649v1)**  
  Authors: Xintao Pang, Wei Li, Sihan Huang, Ting Qiu, Luyi Han, Yue Sun, Cheng Lu, Aaron Fenster, Chan-Tong Lam, Tao Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05649v1.pdf)  
  Keywords: sound, architecture  

### Controllable Generation

*Showing the latest 50 out of 129 papers*

- **[MELT: Unifying Light, Mechanics, and Heat for Realistic Visual Simulation from and over Images](https://arxiv.org/abs/2612.24867v1)**  
  Authors: Qianfan Shen, Chih-Hao Lin, Shenlong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24867v1.pdf)  
  Keywords: dynamics, simulation, controllable, physical  
- **[Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans](https://arxiv.org/abs/2612.24569v1)**  
  Authors: Chenxi Song, YuJie Yan, Jiuyun Zhang, Zirui Li, Minghui Hu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24569v1.pdf)  
  Keywords: layout, video generation, dit, style  
- **[KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105v1)**  
  Authors: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang, Weicheng Fang, Liangyu Wang, Kun Zhan, Nanfei Ye, Yu Liu, Cheng Zhuo, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24105v1.pdf)  
  Keywords: trajectory, benchmark, evaluation  
- **[SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision](https://arxiv.org/abs/2612.23533v1)**  
  Authors: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23533v1.pdf)  
  Keywords: video generation, trajectory, dit, benchmark, physical  
- **[Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](https://arxiv.org/abs/2612.22942v1)**  
  Authors: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22942v1.pdf)  
  Keywords: layout, simulation  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: video generation, controllable, outpainting, diffusion model, dit, autoregressive, video diffusion, camera control  
- **[DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving](https://arxiv.org/abs/2612.22613v1)**  
  Authors: Zhenjie Yang, Xinqi Wang, Haochen Tian, Caojun Wang, Shaofeng Zhang, Xiaosong Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22613v1.pdf)  
  Keywords: video generation, autonomous driving, trajectory, dynamics, benchmark, architecture  
- **[Code-as-VAE: Executable Program Latents for Video Reconstruction](https://arxiv.org/abs/2612.22347v1)**  
  Authors: Hongzhu Yi, Yujia Yang, Yuanxiang Wang, Tong Li, Zhenyu Guan, Tianyu Zong, Jiahuan Chen, Chenxi Bao, Tiankun Yang, Xinming Wang, Ruilin Gao, BingKang Shi, Zining Wang, Yibo Wang, Hao Liu, Jungang Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22347v1.pdf)  
  Keywords: latent video, controllable, diffusion model, dit, video diffusion  
- **[RACE: Refresh-Anchored Cache for Diffusion Acceleration](https://arxiv.org/abs/2612.21869v1)**  
  Authors: Yu He, Haoyang Tong, Fang Li, Lichen Ma, Luohang Liu, Jingling Fu, Zhen Chen, Jinbao Xue, Ke Zhang, Junshi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21869v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ysng123/RACE?style=social)](https://github.com/ysng123/RACE)  
  Keywords: video generation, flow matching, trajectory, dit, acceleration  
- **[SurgForecast: Motion-Aware Adaptation of Video Priors for 3D Surgical Instrument Forecasting](https://arxiv.org/abs/2612.21190v1)**  
  Authors: Adway Kanhere, S. Swaroop Vedula, Shameema Sikder, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21190v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://adwaykanhere.github.io/surgforecast)  
  Keywords: trajectory, video generation  

### Human & Character Animation

- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: interactive, avatar, diffusion model, autoregressive, video diffusion, audio-driven  
- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: human motion, dit, evaluation  
- **[Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)**  
  Authors: Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13701v1.pdf)  
  Keywords: video generation, evaluation, world model, dit, body motion  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: film, avatar, dit, video editing, style, identity  
- **[MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011v1)**  
  Authors: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13011v1.pdf)  
  Keywords: video generation, world model, trajectory, dit, body motion, dynamics  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: video generation, talking head, dit, speech-driven, identity  
- **[RoomActor: Metric Human Motion from a Single Photograph and a Sentence](https://arxiv.org/abs/2612.08348v1)**  
  Authors: Jingong Chen, Sanghyeon Jun, Yunhao Cheng, Vikas Dhiman, Peiyu Li, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08348v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/RoomActor)  
  Keywords: human motion, benchmark  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: human motion, video generation, simulation, physical simulation, dit, image-to-video, physics, dynamics, benchmark, physical, i2v  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: evaluation, denoising, trajectory, dit, gesture, acceleration, dynamics, benchmark, physical, video diffusion, action-conditioned  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: video generation, denoising, avatar, dit, body motion, benchmark, audio-driven  

### Image-to-Video Generation

- **[HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396v1)**  
  Authors: Hao Ai, Qi Cai, Jingwen Chen, Yang Chen, Chengmin Gao, Zijian Gong, Dong Li, Yehao Li, Chang Liu, Tao Mei, Yingwei Pan, Yi Peng, Zhaofan Qiu, Zhen Shen, Leilei Shi, Liwu Xu, Jing Wang, Shipeng Wang, Yimeng Wang, Ting Yao, Kai Yu, Yiheng Zhang, Rui Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22396v1.pdf)  
  Keywords: video generation, interactive, image-to-video, dynamics, physical, video diffusion  
- **[DecepTIV: A Large-Scale Benchmark for Robust Detection of T2V and I2V Synthetic Videos](https://arxiv.org/abs/2612.22041v1)**  
  Authors: Sotirios Stamnas, Vitomir Štruc, Victor Sanchez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22041v1.pdf)  
  Keywords: evaluation, t2v, dit, image-to-video, benchmark, text-to-video, i2v  
- **[GeoReact: Learning and Evaluating Geometry-Conditioned Physical Video Continuation](https://arxiv.org/abs/2612.20925v1)**  
  Authors: Ya Gao, Conghan Yue, Yifei Song, Jiaxin Li, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20925v1.pdf)  
  Keywords: simulation, trajectory, dit, image-to-video, physics, benchmark, physical, i2v  
- **[TanPPO: 4-Bit Reinforcement Learning for Diffusion Models](https://arxiv.org/abs/2612.20643v1)**  
  Authors: Darius O. Simon, Yang Ouyang, Ethan Liang Rong, Jianfei Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20643v1.pdf)  
  Keywords: video generation, evaluation, denoising, diffusion model, physical, i2v  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: film, diffusion model, trajectory, dit, image-to-video  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: video generation, diffusion transformer, diffusion model, trajectory, dit, image-to-video, benchmark, video diffusion, camera control  
- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: i2v, video generation, image-to-video, temporal consistency  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: distillation, i2v, diffusion model, t2v, dit, video diffusion  
- **[Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464v1)**  
  Authors: Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15464v1.pdf)  
  Keywords: image animation, dit, film  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: video generation, evaluation, dit, motion control, physical, i2v, identity  

### Long Video Generation

*Showing the latest 50 out of 102 papers*

- **[MOSAICache: Heterogeneous Memory for Long-Video Generation](https://arxiv.org/abs/2612.23678v1)**  
  Authors: Suyang Hou, Rui Zhao, Binyan Chen, Alex Jinpeng Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23678v1.pdf)  
  Keywords: autoregressive, video generation, evaluation  
- **[Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313v1)**  
  Authors: Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23313v1.pdf)  
  Keywords: evaluation, diffusion transformer, super-resolution, streaming, efficient, dit, benchmark, video diffusion  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: video generation, controllable, outpainting, diffusion model, dit, autoregressive, video diffusion, camera control  
- **[StreamPart: Fine-Grained and Dynamic Pipeline Partitioning for Multi-GPU Streaming Video Diffusion](https://arxiv.org/abs/2612.22465v1)**  
  Authors: Han Meng, Hexiao Duan, Jiakun Fan, Yuxuan Xia, Guoying Zhu, Dong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22465v1.pdf)  
  Keywords: video diffusion, diffusion model, streaming, autoregressive  
- **[MRFlow: Autoregressive 3D Brain MRI Generation from Radiology Reports](https://arxiv.org/abs/2612.22081v1)**  
  Authors: Teodora Spasojević, Jiayi Wang, Ömer Faruk Durugöl, Mischa Dombrowski, Felix Nützel, Xiaoliang Wang, Aleksandra Kulbaka, Sezgin Er, Ibrahim Ethem Hamamci, Suprosanna Shit, Utku Türkbey, Hadrien Reynaud, Bjoern Menze, Bernhard Kainz  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22081v1.pdf) | [![GitHub](https://img.shields.io/github/stars/teodoraspasojevic/MRFlow?style=social)](https://github.com/teodoraspasojevic/MRFlow)  
  Keywords: autoregressive, video generation, dit  
- **[Reshaping RoPE Phase of Sink Frames for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.21777v1)**  
  Authors: Shuai Ma, Lei Tu, Nanxing Hu, Hongyu Li, Zhuoliang Kang, Xiaoming Wei, Guoliang Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21777v1.pdf)  
  Keywords: autoregressive, video generation  
- **[Hot-Swapping On-Screen Content in Streaming Video Generation](https://arxiv.org/abs/2612.21682v1)**  
  Authors: Hengyuan Cao, Mingyu Qi, Mingxuan Liu, Yunhong Lu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21682v1.pdf)  
  Keywords: video generation, interactive, dit, benchmark, streaming  
- **[CanoST: Learning Canonical Generative States for Continuous Space-Time Video Super-Resolution](https://arxiv.org/abs/2612.21557v1)**  
  Authors: Geunhyuk Youk, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21557v1.pdf)  
  Keywords: super-resolution, temporal consistency, diffusion model, benchmark, upscaling, video diffusion  
- **[Spatially-Grounded Long Video Generation with Self Geometry Forcing](https://arxiv.org/abs/2612.21014v1)**  
  Authors: Chenguo Lin, Panwang Pan, Bowen Xue, Ruijie Lu, Yuchen Lin, Chenxin Li, Brandon Y. Feng, Yadong Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21014v1.pdf)  
  Keywords: distillation, video generation, long video, diffusion transformer, diffusion model, dit, architecture, video diffusion, camera control  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: interactive, avatar, diffusion model, autoregressive, video diffusion, audio-driven  

### Personalization & Customization

- **[Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans](https://arxiv.org/abs/2612.24569v1)**  
  Authors: Chenxi Song, YuJie Yan, Jiuyun Zhang, Zirui Li, Minghui Hu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24569v1.pdf)  
  Keywords: layout, video generation, dit, style  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v1)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v1.pdf)  
  Keywords: distillation, video generation, style, subject-driven, video style transfer  
- **[Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199v1)**  
  Authors: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16199v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://freemotion-video.github.io)  
  Keywords: identity, trajectory, dynamics, camera control  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: video generation, long video, denoising, layout, dit, dynamics, autoregressive, video diffusion, identity  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: video generation, interactive, dit, benchmark, streaming, identity  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: video generation, evaluation, dit, motion control, physical, i2v, identity  
- **[Free360Head: Continuous-View Full-Head Generation via 3D-Aware Guidance](https://arxiv.org/abs/2612.19307v1)**  
  Authors: Weichao Liu, Weijie Wang, Jichao Zhang, Jingbo Zhang, Zhenyu Wu, Zheng Gu, Kun Wang, Bruno Lepri, Weizhi Nie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19307v1.pdf)  
  Keywords: video generation, diffusion transformer, depth-guided, trajectory, dit, video diffusion, identity, 3d-aware  
- **[DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion](https://arxiv.org/abs/2612.14313v1)**  
  Authors: Jie Qin, Yiming Hao, Jiayi Zhu, Zhongjin Luo, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14313v1.pdf)  
  Keywords: video synthesis, dit, motion control, dynamics, identity  
- **[Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models](https://arxiv.org/abs/2612.14180v1)**  
  Authors: Nima Sedaghat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14180v1.pdf)  
  Keywords: diffusion model, trajectory, dit, benchmark, style, video diffusion  
- **[ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation](https://arxiv.org/abs/2612.13992v1)**  
  Authors: Shweta Bhardwaj, Ankit Khedia, Rachana Yalla, Navaneeth Bodla, Tianyi Zhou, Tom Goldstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13992v1.pdf)  
  Keywords: video generation, evaluation, dit, benchmark, physical, identity  

### Physical Understanding

*Showing the latest 50 out of 133 papers*

- **[MELT: Unifying Light, Mechanics, and Heat for Realistic Visual Simulation from and over Images](https://arxiv.org/abs/2612.24867v1)**  
  Authors: Qianfan Shen, Chih-Hao Lin, Shenlong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24867v1.pdf)  
  Keywords: dynamics, simulation, controllable, physical  
- **[World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587v1)**  
  Authors: Xilai Li, Lei Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24587v1.pdf)  
  Keywords: world model, dynamics, medical, physical  
- **[UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990v1)**  
  Authors: Chenghao Liu, Haoyu Liu, WenKai Zhang, Yilun Sun, Yuanxiang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23990v1.pdf)  
  Keywords: dit, physical, architecture  
- **[SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision](https://arxiv.org/abs/2612.23533v1)**  
  Authors: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23533v1.pdf)  
  Keywords: video generation, trajectory, dit, benchmark, physical  
- **[DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving](https://arxiv.org/abs/2612.22613v1)**  
  Authors: Zhenjie Yang, Xinqi Wang, Haochen Tian, Caojun Wang, Shaofeng Zhang, Xiaosong Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22613v1.pdf)  
  Keywords: video generation, autonomous driving, trajectory, dynamics, benchmark, architecture  
- **[HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396v1)**  
  Authors: Hao Ai, Qi Cai, Jingwen Chen, Yang Chen, Chengmin Gao, Zijian Gong, Dong Li, Yehao Li, Chang Liu, Tao Mei, Yingwei Pan, Yi Peng, Zhaofan Qiu, Zhen Shen, Leilei Shi, Liwu Xu, Jing Wang, Shipeng Wang, Yimeng Wang, Ting Yao, Kai Yu, Yiheng Zhang, Rui Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22396v1.pdf)  
  Keywords: video generation, interactive, image-to-video, dynamics, physical, video diffusion  
- **[GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space](https://arxiv.org/abs/2612.22137v1)**  
  Authors: Sibing Yang, Haoang Lu, Zhenye Wang, Junnan Qi, Jianbo Zhao, Jie Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22137v1.pdf)  
  Keywords: autonomous driving, video generation, efficient, dynamics, architecture  
- **[StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos](https://arxiv.org/abs/2612.21135v1)**  
  Authors: Qiwei Wang, Xiangting Meng, Xingxing Zuo, Yujiao Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21135v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eacsai.github.io/StereoHOI-page)  
  Keywords: dit, physical  
- **[GeoReact: Learning and Evaluating Geometry-Conditioned Physical Video Continuation](https://arxiv.org/abs/2612.20925v1)**  
  Authors: Ya Gao, Conghan Yue, Yifei Song, Jiaxin Li, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20925v1.pdf)  
  Keywords: simulation, trajectory, dit, image-to-video, physics, benchmark, physical, i2v  
- **[TanPPO: 4-Bit Reinforcement Learning for Diffusion Models](https://arxiv.org/abs/2612.20643v1)**  
  Authors: Darius O. Simon, Yang Ouyang, Ethan Liang Rong, Jianfei Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20643v1.pdf)  
  Keywords: video generation, evaluation, denoising, diffusion model, physical, i2v  

### Surveys & Benchmarks

*Showing the latest 50 out of 225 papers*

- **[A foundation model of visual brain activity across modalities and species](https://arxiv.org/abs/2612.24909v1)**  
  Authors: Dongyang Li, Fan Ye, Liyuan Wang, Xiaoxuan Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24909v1.pdf)  
  Keywords: benchmark, evaluation  
- **[GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling](https://arxiv.org/abs/2612.24557v1)**  
  Authors: Shuoyan Wei, Feng Li, Man Liu, Zeyu Xiao, Huihui Bai, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24557v1.pdf)  
  Keywords: video generation, super-resolution, diffusion model, efficient, dit, benchmark, upscaling  
- **[KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105v1)**  
  Authors: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang, Weicheng Fang, Liangyu Wang, Kun Zhan, Nanfei Ye, Yu Liu, Cheng Zhuo, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24105v1.pdf)  
  Keywords: trajectory, benchmark, evaluation  
- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: sound, video generation, benchmark, evaluation  
- **[Benchmarking Video Reward Models Against Human Preference](https://arxiv.org/abs/2612.24019v1)**  
  Authors: Xianpan Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24019v1.pdf)  
  Keywords: dit, video generation, benchmark  
- **[MOSAICache: Heterogeneous Memory for Long-Video Generation](https://arxiv.org/abs/2612.23678v1)**  
  Authors: Suyang Hou, Rui Zhao, Binyan Chen, Alex Jinpeng Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23678v1.pdf)  
  Keywords: autoregressive, video generation, evaluation  
- **[SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision](https://arxiv.org/abs/2612.23533v1)**  
  Authors: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23533v1.pdf)  
  Keywords: video generation, trajectory, dit, benchmark, physical  
- **[Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313v1)**  
  Authors: Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23313v1.pdf)  
  Keywords: evaluation, diffusion transformer, super-resolution, streaming, efficient, dit, benchmark, video diffusion  
- **[GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors](https://arxiv.org/abs/2612.22925v1)**  
  Authors: Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22925v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gen-map.github.io)  
  Keywords: distillation, video generation, diffusion transformer, diffusion model, benchmark, architecture, video diffusion  
- **[DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving](https://arxiv.org/abs/2612.22613v1)**  
  Authors: Zhenjie Yang, Xinqi Wang, Haochen Tian, Caojun Wang, Shaofeng Zhang, Xiaosong Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22613v1.pdf)  
  Keywords: video generation, autonomous driving, trajectory, dynamics, benchmark, architecture  

### Text-to-Video Generation

- **[DecepTIV: A Large-Scale Benchmark for Robust Detection of T2V and I2V Synthetic Videos](https://arxiv.org/abs/2612.22041v1)**  
  Authors: Sotirios Stamnas, Vitomir Štruc, Victor Sanchez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22041v1.pdf)  
  Keywords: evaluation, t2v, dit, image-to-video, benchmark, text-to-video, i2v  
- **[LatentCycle: Multi-Step Correspondence Guidance for Coherent Video Generation](https://arxiv.org/abs/2612.19919v1)**  
  Authors: Silpa Vadakkeeveetil Sreelatha, Shravan Nayak, Serge Belongie, Muhammad Awais, Anjan Dutta  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19919v1.pdf)  
  Keywords: video generation, diffusion model, t2v, text-to-video, video diffusion  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: video generation, dit, video-to-video, physical, text-driven video  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: distillation, i2v, diffusion model, t2v, dit, video diffusion  
- **[Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration](https://arxiv.org/abs/2612.14816v2)**  
  Authors: Yifeng Luo, Dacheng Wen, Yingnan Cong, Liang Lan, Yupeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14816v2.pdf)  
  Keywords: dit, t2v, benchmark, text-to-video  
- **[Rig Attention: Training-Free Multi-Camera Video Generation](https://arxiv.org/abs/2612.14551v1)**  
  Authors: Or Greenberg, Michael Green, Eran Kishon, Dan Levi, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14551v1.pdf)  
  Keywords: video generation, diffusion model, dit, text-to-video, video diffusion  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: video generation, diffusion transformer, denoising, layout, dit, video editing, image-to-video, video-to-video, text-to-video, streaming  
- **[Evaluating and Optimizing Scene Constraints in Video Generation](https://arxiv.org/abs/2612.13012v1)**  
  Authors: Wenhao Che, Bolun Chu, Haolang Lu, Guoshun Nan, Junning Liu, Yuanlong Yu, Jialin Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13012v1.pdf)  
  Keywords: video generation, evaluation, dit, dynamics, benchmark, text-to-video, identity  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: distillation, interactive, film, diffusion transformer, diffusion model, t2v, dit, long-form, streaming  
- **[Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation](https://arxiv.org/abs/2612.10879v1)**  
  Authors: Yijing Cui, Conglang Zhang, Zihao Yang, Zhanpeng Ouyang, Zhiyu Shen, Kaicheng Zhang, Yanqi Bao, Weiqiang Ren, Qian Zhang, Zhen Dong, Zhengqing Chen, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10879v1.pdf)  
  Keywords: distillation, efficient, video generation, text-to-video  

### Video Editing

- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v1)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v1.pdf)  
  Keywords: distillation, video generation, style, subject-driven, video style transfer  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: interactive, simulation, diffusion model, video translation, video diffusion  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: video generation, dit, video-to-video, physical, text-driven video  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, efficient, video-to-video, medical  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: video generation, diffusion transformer, denoising, layout, dit, video editing, image-to-video, video-to-video, text-to-video, streaming  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: film, avatar, dit, video editing, style, identity  
- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: dit, video editing, physical  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: video synthesis, evaluation, diffusion model, trajectory, dit, video editing, video diffusion  
- **[CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt](https://arxiv.org/abs/2612.09374v1)**  
  Authors: Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09374v1.pdf)  
  Keywords: video generation, trajectory, dit, video-to-video, camera control  
- **[AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199v1)**  
  Authors: Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08199v1.pdf)  
  Keywords: video generation, controllable, evaluation, denoising, dit, video editing, benchmark  

### Video Inpainting & Completion

- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: video generation, controllable, outpainting, diffusion model, dit, autoregressive, video diffusion, camera control  
- **[Many Views, but When? Fusing Echocardiography Views During or After Pretraining](https://arxiv.org/abs/2612.21841v1)**  
  Authors: Simon Böhi, Andrea Agostini, Max Krähenmann, Julia E. Vogt, Thomas M. Sutter, Ece Ozkan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21841v1.pdf)  
  Keywords: video prediction  
- **[RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098v1)**  
  Authors: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren, Hongfeng Yu, Yixiao Wang, Xian Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20098v1.pdf) | [![GitHub](https://img.shields.io/github/stars/AICyberTeam/RingMo-World?style=social)](https://github.com/AICyberTeam/RingMo-World)  
  Keywords: video prediction, world model, video generation, architecture  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: video generation, simulation, temporal consistency, video prediction, world model, dit, dynamics, benchmark  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: video prediction, dynamics, efficient, video generation  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v2)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v2.pdf)  
  Keywords: video generation, video prediction, world model, dit, physical  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: latent video, video generation, long video, diffusion transformer, video prediction  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: distillation, video generation, evaluation, denoising, video prediction, trajectory, efficient, benchmark  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: simulation, video prediction, dit, benchmark, physical  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, evaluation, video prediction  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 75 papers*

- **[RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer](https://arxiv.org/abs/2612.24571v1)**  
  Authors: Haonan Li, Linxin Guo, Hongyuan Liang, Haojie Ren, Yu Tang, Simeng Tao, Jian Wen, Hao Yang, Xiaoya Yang, Dehai Yu, Huajian Yu, Yihan Zhang, Zhu Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24571v1.pdf)  
  Keywords: distillation, diffusion transformer, denoising  
- **[GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling](https://arxiv.org/abs/2612.24557v1)**  
  Authors: Shuoyan Wei, Feng Li, Man Liu, Zeyu Xiao, Huihui Bai, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24557v1.pdf)  
  Keywords: video generation, super-resolution, diffusion model, efficient, dit, benchmark, upscaling  
- **[Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313v1)**  
  Authors: Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23313v1.pdf)  
  Keywords: evaluation, diffusion transformer, super-resolution, streaming, efficient, dit, benchmark, video diffusion  
- **[SliderField: Fast Dense Sliders via Gaussian Random Fields](https://arxiv.org/abs/2612.22682v1)**  
  Authors: Yu Duan, Silong Yong, Soo Ye Kim, Yilin Wang, Zhixin Shu, Tianyu Wang, Mang Tik Chiu, Xu Ma, Ayush Shrivastava, Ding Liu, Lingzhi Zhang, Yuqian Zhou, Eli Shechtman, Sohrab Amirghodsi, Xiaohang Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22682v1.pdf)  
  Keywords: acceleration, dit, frame interpolation, denoising  
- **[CanoST: Learning Canonical Generative States for Continuous Space-Time Video Super-Resolution](https://arxiv.org/abs/2612.21557v1)**  
  Authors: Geunhyuk Youk, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21557v1.pdf)  
  Keywords: super-resolution, temporal consistency, diffusion model, benchmark, upscaling, video diffusion  
- **[TanPPO: 4-Bit Reinforcement Learning for Diffusion Models](https://arxiv.org/abs/2612.20643v1)**  
  Authors: Darius O. Simon, Yang Ouyang, Ethan Liang Rong, Jianfei Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20643v1.pdf)  
  Keywords: video generation, evaluation, denoising, diffusion model, physical, i2v  
- **[DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models](https://arxiv.org/abs/2612.19733v1)**  
  Authors: Zongze Li, Xiang Tang, Feiyu Shi, Hao Wu, Ke Li, Keliang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19733v1.pdf)  
  Keywords: video generation, evaluation, denoising, diffusion model, dit  
- **[ArchaeoRestore: 3D Archaeological Restoration via Text-Guided Video Generation](https://arxiv.org/abs/2612.18421v1)**  
  Authors: Yiming Du, Xuqin Wang, Yang Bai, Tao Wu, Zihao Zhu, Jianfei LI, Riccardo Marin, Gitta Kutyniok, David Rügamer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18421v1.pdf)  
  Keywords: video restoration, video generation, benchmark, evaluation  
- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: distillation, video generation, diffusion model, dit, frame interpolation, physical, video diffusion  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: video generation, long video, denoising, layout, dit, dynamics, autoregressive, video diffusion, identity  

### World Models & Simulation

*Showing the latest 50 out of 132 papers*

- **[MELT: Unifying Light, Mechanics, and Heat for Realistic Visual Simulation from and over Images](https://arxiv.org/abs/2612.24867v1)**  
  Authors: Qianfan Shen, Chih-Hao Lin, Shenlong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24867v1.pdf)  
  Keywords: dynamics, simulation, controllable, physical  
- **[World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587v1)**  
  Authors: Xilai Li, Lei Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24587v1.pdf)  
  Keywords: world model, dynamics, medical, physical  
- **[Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](https://arxiv.org/abs/2612.22942v1)**  
  Authors: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22942v1.pdf)  
  Keywords: layout, simulation  
- **[HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396v1)**  
  Authors: Hao Ai, Qi Cai, Jingwen Chen, Yang Chen, Chengmin Gao, Zijian Gong, Dong Li, Yehao Li, Chang Liu, Tao Mei, Yingwei Pan, Yi Peng, Zhaofan Qiu, Zhen Shen, Leilei Shi, Liwu Xu, Jing Wang, Shipeng Wang, Yimeng Wang, Ting Yao, Kai Yu, Yiheng Zhang, Rui Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22396v1.pdf)  
  Keywords: video generation, interactive, image-to-video, dynamics, physical, video diffusion  
- **[Hot-Swapping On-Screen Content in Streaming Video Generation](https://arxiv.org/abs/2612.21682v1)**  
  Authors: Hengyuan Cao, Mingyu Qi, Mingxuan Liu, Yunhong Lu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21682v1.pdf)  
  Keywords: video generation, interactive, dit, benchmark, streaming  
- **[GeoReact: Learning and Evaluating Geometry-Conditioned Physical Video Continuation](https://arxiv.org/abs/2612.20925v1)**  
  Authors: Ya Gao, Conghan Yue, Yifei Song, Jiaxin Li, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20925v1.pdf)  
  Keywords: simulation, trajectory, dit, image-to-video, physics, benchmark, physical, i2v  
- **[EvolveWM: Sustaining Continuous World State Evolution in World Models](https://arxiv.org/abs/2612.20739v1)**  
  Authors: Junjie Yang, Yixuan Ding, Ruijie Quan, Yi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20739v1.pdf)  
  Keywords: world model, dit  
- **[RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098v1)**  
  Authors: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren, Hongfeng Yu, Yixiao Wang, Xian Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20098v1.pdf) | [![GitHub](https://img.shields.io/github/stars/AICyberTeam/RingMo-World?style=social)](https://github.com/AICyberTeam/RingMo-World)  
  Keywords: video prediction, world model, video generation, architecture  
- **[Ariadne: Discrete Tokenization for the Physical Sciences on Arbitrary Domains](https://arxiv.org/abs/2612.19893v1)**  
  Authors: Levi Lingsch, Sepehr Mousavi, Laura De Lorenzis, Siddhartha Mishra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19893v1.pdf)  
  Keywords: efficient, video generation, simulation, physical  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: interactive, simulation, diffusion model, video translation, video diffusion  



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
