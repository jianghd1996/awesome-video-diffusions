# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-22 05:37:12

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

- [3D-aware Video Generation](#3d-aware-video-generation) (19 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (49 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (343 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (18 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (132 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (15 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (46 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (98 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (50 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (135 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (228 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (47 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (21 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (72 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (131 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: temporal consistency, benchmark, world model, 4d generation, dynamics, camera control, dit, video generation, interactive, physical, video synthesis  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: video diffusion, physical, novel view, diffusion model  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: world model, dynamics, multi-view video, dit, video generation, physical, distillation  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v2)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v2.pdf)  
  Keywords: controllable, benchmark, world model, simulation, multi-view video, video generation, interactive, layout, evaluation  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, novel view, video diffusion, dit, diffusion transformer, efficient, evaluation  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: controllable, world model, novel view, sound, video diffusion, dit, diffusion model  
- **[Free360Head: Continuous-View Full-Head Generation via 3D-Aware Guidance](https://arxiv.org/abs/2612.19307v1)**  
  Authors: Weichao Liu, Weijie Wang, Jichao Zhang, Jingbo Zhang, Zhenyu Wu, Zheng Gu, Kun Wang, Bruno Lepri, Weizhi Nie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19307v1.pdf)  
  Keywords: video diffusion, identity, dit, 3d-aware, video generation, trajectory, diffusion transformer, depth-guided  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: benchmark, novel view, video generation, efficient  
- **[Atlas: Autoregressive View Synthesis from Reconstruction to Generation](https://arxiv.org/abs/2612.12474v1)**  
  Authors: Atlas Team, Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12474v1.pdf)  
  Keywords: benchmark, novel view, dit, autoregressive, diffusion model  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: world model, dynamics, architecture, multi-view video, dit, video generation, physical, efficient, action-conditioned  

### Applications

- **[CineDirector: Grounding Narrative Progression in Observation for Multi-Shot Video Generation](https://arxiv.org/abs/2612.33548v1)**  
  Authors: Anqi Li, Junhao Du, Xinyuan Chen, Guo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33548v1.pdf)  
  Keywords: film, video generation  
- **[Seeing Is Not Understanding: Where Vision-Language Models Fall Short in Surgical Video Analysis](https://arxiv.org/abs/2612.32050v1)**  
  Authors: Krirk Nirunwiroj, Nikhil Sharma, Angad Sandhu, Kai Zhang, Ibrahim Dehshini Ali, Vishal M. Patel, Everardo Hernandez-Quintela, S. Swaroop Vedula, Shameema Sikder, Daniel Khashabi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32050v1.pdf)  
  Keywords: benchmark, medical  
- **[GMWorld: Geometry-Aware Multimodal Generation for Autonomous Driving](https://arxiv.org/abs/2612.28461v1)**  
  Authors: Jinlong Wang, Yuang Jia, Junhong Lin, Linhui Wang, Siyuan Lu, Yaoyi Li, Lin Cheng, Wei Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28461v1.pdf)  
  Keywords: simulation, autonomous driving, video generation, evaluation  
- **[Beyond Motion Style Similarity: Camera Motion Plagiarism Detection and Localization in Generative Videos](https://arxiv.org/abs/2612.27918v1)**  
  Authors: Chengguo Zhang, Ping Ping, Zhiying Zhu, Zhenxing Qian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27918v1.pdf) | [![GitHub](https://img.shields.io/github/stars/charles335cs/CineGuard++?style=social)](https://github.com/charles335cs/CineGuard++)  
  Keywords: film, video generation, trajectory, style  
- **[WorldMax: Agentic Long Video Generation from a Code World](https://arxiv.org/abs/2612.25832v1)**  
  Authors: Renhua Ding, Jingwen Zhang, Xiao Yang, Kun He, Zhengwei Fang, Kang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25832v1.pdf) | [![GitHub](https://img.shields.io/github/stars/jankinf/WorldMax?style=social)](https://github.com/jankinf/WorldMax)  
  Keywords: film, long video, video generation, video synthesis, long-form  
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
  Keywords: benchmark, dynamics, architecture, autonomous driving, video generation, trajectory  
- **[GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space](https://arxiv.org/abs/2612.22137v1)**  
  Authors: Sibing Yang, Haoang Lu, Zhenye Wang, Junnan Qi, Jianbo Zhao, Jie Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22137v1.pdf)  
  Keywords: dynamics, architecture, autonomous driving, video generation, efficient  
- **[JoLI: Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v2)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v2.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: world model, architecture, dit, autonomous driving, video generation, trajectory  

### Architecture & Efficiency

*Showing the latest 50 out of 343 papers*

- **[FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372v1)**  
  Authors: Qihang Peng, Jiawen Qian, Chunjiang Ge, Yuchong Sun, Chenye Yang, Dian Zheng, Xuhong Huang, Hang Zhang, Shuai Bai, Que Shen, Dayiheng Liu, Hongsheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33372v1.pdf)  
  Keywords: benchmark, dynamics, dit, video generation, physical, evaluation  
- **[Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era](https://arxiv.org/abs/2612.33287v1)**  
  Authors: Shichao Li, Xinyu Li, Jinghang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33287v1.pdf)  
  Keywords: benchmark, video synthesis, efficient  
- **[Which Layer Said It? Text Attribution and Evidence Selection in Video Question Answering](https://arxiv.org/abs/2612.33140v1)**  
  Authors: Kairan Zhou, Lemin Fang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33140v1.pdf)  
  Keywords: dit  
- **[Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942v1)**  
  Authors: Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu, Shuo Huang, Jihong Zhang, Xu-Cheng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32942v1.pdf)  
  Keywords: temporal consistency, dynamics, video diffusion, denoising, dit, style, diffusion transformer  
- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation](https://arxiv.org/abs/2612.32805v1)**  
  Authors: Zhongyi Cai, Zhanbo Huang, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32805v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, physical  
- **[Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators](https://arxiv.org/abs/2612.32684v1)**  
  Authors: Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman, Naji Khosravan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32684v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://quandao10.github.io/pixel-perceiver)  
  Keywords: latent video, video diffusion, diffusion transformer, layout, diffusion model  
- **[Act by Drawing: Robot Actions as Pixels for World Action Models](https://arxiv.org/abs/2612.32223v1)**  
  Authors: Runzhong Huang, Jiayi Su, Xiaoqian Cheng, Mi Yan, Shengliang Deng, Xiaoguang Zhao, Zhizheng Zhang, He Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32223v1.pdf)  
  Keywords: dit, video generation  
- **[Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding](https://arxiv.org/abs/2612.32047v1)**  
  Authors: Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang, Jian Liu, Weiqiang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32047v1.pdf)  
  Keywords: identity, benchmark, dit  
- **[Orlando: One Video Generator for Sign Language Production and Understanding](https://arxiv.org/abs/2612.31740v1)**  
  Authors: Alexandru Buburuzan, Ryan Wong, Puneet K. Dokania, Andrew Zisserman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31740v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://alexbubu.com/orlando)  
  Keywords: dit, video generation  

### Audio & Multi-modal

- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: benchmark, sound, video generation, evaluation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: video diffusion, avatar, interactive, audio-driven, autoregressive, diffusion model  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: music video, distillation, sound, evaluation  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: controllable, world model, novel view, sound, video diffusion, dit, diffusion model  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: sound, efficient  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, dit, trajectory, evaluation  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: benchmark, world model, video diffusion, dit, multi-modal, interactive  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: video diffusion, dit, diffusion transformer, multi-modal  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, dit, video generation, talking head  
- **[ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649v1)**  
  Authors: Xintao Pang, Wei Li, Sihan Huang, Ting Qiu, Luyi Han, Yue Sun, Cheng Lu, Aaron Fenster, Chan-Tong Lam, Tao Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05649v1.pdf)  
  Keywords: sound, architecture  

### Controllable Generation

*Showing the latest 50 out of 132 papers*

- **[GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation](https://arxiv.org/abs/2612.32805v1)**  
  Authors: Zhongyi Cai, Zhanbo Huang, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32805v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, physical  
- **[Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators](https://arxiv.org/abs/2612.32684v1)**  
  Authors: Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman, Naji Khosravan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32684v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://quandao10.github.io/pixel-perceiver)  
  Keywords: latent video, video diffusion, diffusion transformer, layout, diffusion model  
- **[SwiftCam: Retaking Dynamic Videos from One Moving View to Another](https://arxiv.org/abs/2612.32054v1)**  
  Authors: Bin Han, Hanmo Zhang, Yeying Jin, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32054v1.pdf)  
  Keywords: video diffusion, trajectory, evaluation  
- **[ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation](https://arxiv.org/abs/2612.30852v1)**  
  Authors: Jiawei Zhang, Yu Liu, Luyang Tang, Jiaqi Chen, Yongchang Zhang, Mingchao Sun, Hongyu Pan, Mu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30852v1.pdf)  
  Keywords: dynamics, video diffusion, camera control, identity, dit, video generation, diffusion transformer, layout  
- **[PhysEvent: Learning Physical Dynamics from Privileged Event Observations](https://arxiv.org/abs/2612.30109v1)**  
  Authors: Shuo Zhang, Tianlin Zhang, Guiqin Zhao, Hengtong Hu, Biyang Liu, Jianxin Huang, Yifei Qian, Fengxiang Yang, Yang Cai, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30109v1.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, physical, distillation, image-to-video, physics  
- **[AMoMo: The Future as a Query for World Motion Models](https://arxiv.org/abs/2612.29449v1)**  
  Authors: Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29449v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yubel426.github.io/AMoMo)  
  Keywords: video diffusion, dit, diffusion transformer, trajectory  
- **[PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](https://arxiv.org/abs/2612.29356v2)**  
  Authors: Zhongjing Du, Xuehan Hou, Lei Zhu, Xiao Chen, Yuxuan Chen, Zhihao Li, Hongbo Jin, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29356v2.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, diffusion transformer, efficient, diffusion model, evaluation  
- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: temporal consistency, benchmark, world model, 4d generation, dynamics, camera control, dit, video generation, interactive, physical, video synthesis  
- **[DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191v1)**  
  Authors: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29191v1.pdf)  
  Keywords: world model, simulation, video diffusion, denoising, video generation, layout  
- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: controllable, architecture, video prediction, video generation, trajectory, text-to-video, depth-guided  

### Human & Character Animation

- **[See as I Move, Move as I See: World Modeling with Human Motion](https://arxiv.org/abs/2612.28024v1)**  
  Authors: Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28024v1.pdf)  
  Keywords: dit, world model, human motion, video generation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: video diffusion, avatar, interactive, audio-driven, autoregressive, diffusion model  
- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: dit, human motion, evaluation  
- **[Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)**  
  Authors: Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13701v1.pdf)  
  Keywords: world model, body motion, dit, video generation, evaluation  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: film, identity, dit, avatar, style, video editing  
- **[MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011v1)**  
  Authors: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13011v1.pdf)  
  Keywords: world model, body motion, dynamics, dit, video generation, trajectory  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, dit, video generation, talking head  
- **[RoomActor: Metric Human Motion from a Single Photograph and a Sentence](https://arxiv.org/abs/2612.08348v1)**  
  Authors: Jingong Chen, Sanghyeon Jun, Yunhao Cheng, Vikas Dhiman, Peiyu Li, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08348v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/RoomActor)  
  Keywords: benchmark, human motion  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: i2v, benchmark, dynamics, human motion, simulation, dit, physical simulation, video generation, physical, image-to-video, physics  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: benchmark, dynamics, gesture, video diffusion, denoising, dit, trajectory, acceleration, physical, action-conditioned, evaluation  

### Image-to-Video Generation

- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[How Should We Loop a Video Diffusion Transformer?](https://arxiv.org/abs/2612.32796v1)**  
  Authors: Haomin Zuo, Qiyang Zhou, Li Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32796v1.pdf)  
  Keywords: i2v, video diffusion, denoising, diffusion transformer, text-to-video, image-to-video  
- **[Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer](https://arxiv.org/abs/2612.30295v1)**  
  Authors: Jiayang Xu, Majun Zhang, Siyu Chen, Changhao Pan, Zehan Wang, Xiaoda Yang, Fan Zhuo, Chenyuhao Wen, Zhou Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30295v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://reveris123.github.io/reveris)  
  Keywords: distillation, dit, image-to-video  
- **[PhysEvent: Learning Physical Dynamics from Privileged Event Observations](https://arxiv.org/abs/2612.30109v1)**  
  Authors: Shuo Zhang, Tianlin Zhang, Guiqin Zhao, Hengtong Hu, Biyang Liu, Jianxin Huang, Yifei Qian, Fengxiang Yang, Yang Cai, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30109v1.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, physical, distillation, image-to-video, physics  
- **[Rollout Endpoint Supervision for Image and Video Generation with Flow Matching](https://arxiv.org/abs/2612.28260v1)**  
  Authors: Zhihan Gao, Jiaqing Hu, Yaowu Hu, Peng Chen, Zhenyu Gao, Hongjia Wu, Hongxin Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28260v1.pdf)  
  Keywords: i2v, flow matching, video generation, evaluation  
- **[Can Video Generators Simulate Strategic Behavior?](https://arxiv.org/abs/2612.27842v1)**  
  Authors: Han Yi, Yulu Pan, Gedas Bertasius  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27842v1.pdf)  
  Keywords: physical, video generation, image-to-video  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: image-to-video, video diffusion, video-to-video, dit, video generation, trajectory, autoregressive, text-to-video, distillation, diffusion model, streaming  
- **[Comparing Blind Restoration and Image-to-Video Generation for Identity Verification under Face Degradation](https://arxiv.org/abs/2612.26883v1)**  
  Authors: Yen Nguyen Thi, Huyen Dao Thi, Hieu Vu Dinh, Cong Tran, Nam Vu Hoai, Hassan Ugail  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26883v1.pdf)  
  Keywords: identity, video generation, image-to-video, evaluation  
- **[Cameras Inside My Heads: In-Head Ray Encoding for Video Diffusion Transformers](https://arxiv.org/abs/2612.26568v1)**  
  Authors: Samuel Rota Bulò, Lorenzo Bertoni, Denis Rozumny, Duncan Zauss, Peter Kontschieder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26568v1.pdf)  
  Keywords: video diffusion, camera control, video generation, trajectory, diffusion transformer, text-to-video, image-to-video  
- **[HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396v1)**  
  Authors: Hao Ai, Qi Cai, Jingwen Chen, Yang Chen, Chengmin Gao, Zijian Gong, Dong Li, Yehao Li, Chang Liu, Tao Mei, Yingwei Pan, Yi Peng, Zhaofan Qiu, Zhen Shen, Leilei Shi, Liwu Xu, Jing Wang, Shipeng Wang, Yimeng Wang, Ting Yao, Kai Yu, Yiheng Zhang, Rui Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22396v1.pdf)  
  Keywords: dynamics, video diffusion, video generation, interactive, physical, image-to-video  

### Long Video Generation

*Showing the latest 50 out of 98 papers*

- **[Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942v1)**  
  Authors: Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu, Shuo Huang, Jihong Zhang, Xu-Cheng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32942v1.pdf)  
  Keywords: temporal consistency, dynamics, video diffusion, denoising, dit, style, diffusion transformer  
- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[NeuRender: Photorealistic Generative Rendering from Engine Signals](https://arxiv.org/abs/2612.31579v1)**  
  Authors: Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31579v1.pdf)  
  Keywords: benchmark, simulation, video diffusion, style, diffusion model, streaming  
- **[Video KV Cache Compression via Coverage-Aware Selection](https://arxiv.org/abs/2612.31482v1)**  
  Authors: Kunwoong Kim, JB Kim, Suhyeok Jang, Woomin Song, Sihyun Yu, Daewon Choi, Jinwoo Shin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31482v1.pdf)  
  Keywords: benchmark, video generation, streaming, efficient  
- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: temporal consistency, benchmark, world model, 4d generation, dynamics, camera control, dit, video generation, interactive, physical, video synthesis  
- **[RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590v1)**  
  Authors: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28590v1.pdf)  
  Keywords: benchmark, world model, video prediction, dit, video generation, diffusion transformer, physical, efficient, distillation, action-conditioned, streaming, evaluation  
- **[GenLoop: Adaptive Looped Diffusion Transformer for Video Generation](https://arxiv.org/abs/2612.28061v1)**  
  Authors: Shuyao Shang, Qiushi Yang, Zihao Wang, Xiaoyuan Zhang, Lin Song, Haoyang Huang, Lue Fan, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28061v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, diffusion transformer, autoregressive, distillation  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: image-to-video, video diffusion, video-to-video, dit, video generation, trajectory, autoregressive, text-to-video, distillation, diffusion model, streaming  
- **[ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](https://arxiv.org/abs/2612.25882v1)**  
  Authors: Wenchuan Wang, Shaojin Wu, Mengqi Huang, Zhongwei Zhang, Xiaoxiao Sheng, Tianyu Huang, Keyu Tu, Zhendong Mao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25882v1.pdf)  
  Keywords: benchmark, dit, video generation, distillation, streaming  
- **[WorldMax: Agentic Long Video Generation from a Code World](https://arxiv.org/abs/2612.25832v1)**  
  Authors: Renhua Ding, Jingwen Zhang, Xiao Yang, Kun He, Zhengwei Fang, Kang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25832v1.pdf) | [![GitHub](https://img.shields.io/github/stars/jankinf/WorldMax?style=social)](https://github.com/jankinf/WorldMax)  
  Keywords: film, long video, video generation, video synthesis, long-form  

### Personalization & Customization

- **[Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942v1)**  
  Authors: Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu, Shuo Huang, Jihong Zhang, Xu-Cheng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32942v1.pdf)  
  Keywords: temporal consistency, dynamics, video diffusion, denoising, dit, style, diffusion transformer  
- **[Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding](https://arxiv.org/abs/2612.32047v1)**  
  Authors: Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang, Jian Liu, Weiqiang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32047v1.pdf)  
  Keywords: identity, benchmark, dit  
- **[NeuRender: Photorealistic Generative Rendering from Engine Signals](https://arxiv.org/abs/2612.31579v1)**  
  Authors: Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31579v1.pdf)  
  Keywords: benchmark, simulation, video diffusion, style, diffusion model, streaming  
- **[ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation](https://arxiv.org/abs/2612.30852v1)**  
  Authors: Jiawei Zhang, Yu Liu, Luyang Tang, Jiaqi Chen, Yongchang Zhang, Mingchao Sun, Hongyu Pan, Mu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30852v1.pdf)  
  Keywords: dynamics, video diffusion, camera control, identity, dit, video generation, diffusion transformer, layout  
- **[Beyond Motion Style Similarity: Camera Motion Plagiarism Detection and Localization in Generative Videos](https://arxiv.org/abs/2612.27918v1)**  
  Authors: Chengguo Zhang, Ping Ping, Zhiying Zhu, Zhenxing Qian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27918v1.pdf) | [![GitHub](https://img.shields.io/github/stars/charles335cs/CineGuard++?style=social)](https://github.com/charles335cs/CineGuard++)  
  Keywords: film, video generation, trajectory, style  
- **[Comparing Blind Restoration and Image-to-Video Generation for Identity Verification under Face Degradation](https://arxiv.org/abs/2612.26883v1)**  
  Authors: Yen Nguyen Thi, Huyen Dao Thi, Hieu Vu Dinh, Cong Tran, Nam Vu Hoai, Hassan Ugail  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26883v1.pdf)  
  Keywords: identity, video generation, image-to-video, evaluation  
- **[Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans](https://arxiv.org/abs/2612.24569v1)**  
  Authors: Chenxi Song, YuJie Yan, Jiuyun Zhang, Zirui Li, Minghui Hu, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24569v1.pdf)  
  Keywords: layout, dit, video generation, style  
- **[A Place to Think: The Reasoning Workspace of Video Generators](https://arxiv.org/abs/2612.32314v1)**  
  Authors: Sebastian Stapf, Pablo Acuaviva, Ahmad Rahimi, Aram Davtyan, Alexandre Alahi, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32314v1.pdf)  
  Keywords: denoising, concept, dynamics, physical  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v2)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v2.pdf)  
  Keywords: video style transfer, video generation, style, distillation, subject-driven  
- **[Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199v2)**  
  Authors: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16199v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://freemotion-video.github.io)  
  Keywords: identity, camera control, dynamics, trajectory  

### Physical Understanding

*Showing the latest 50 out of 135 papers*

- **[FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372v1)**  
  Authors: Qihang Peng, Jiawen Qian, Chunjiang Ge, Yuchong Sun, Chenye Yang, Dian Zheng, Xuhong Huang, Hang Zhang, Shuai Bai, Que Shen, Dayiheng Liu, Hongsheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33372v1.pdf)  
  Keywords: benchmark, dynamics, dit, video generation, physical, evaluation  
- **[Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942v1)**  
  Authors: Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu, Shuo Huang, Jihong Zhang, Xu-Cheng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32942v1.pdf)  
  Keywords: temporal consistency, dynamics, video diffusion, denoising, dit, style, diffusion transformer  
- **[GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation](https://arxiv.org/abs/2612.32805v1)**  
  Authors: Zhongyi Cai, Zhanbo Huang, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32805v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, physical  
- **[ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation](https://arxiv.org/abs/2612.30852v1)**  
  Authors: Jiawei Zhang, Yu Liu, Luyang Tang, Jiaqi Chen, Yongchang Zhang, Mingchao Sun, Hongyu Pan, Mu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30852v1.pdf)  
  Keywords: dynamics, video diffusion, camera control, identity, dit, video generation, diffusion transformer, layout  
- **[PhysEvent: Learning Physical Dynamics from Privileged Event Observations](https://arxiv.org/abs/2612.30109v1)**  
  Authors: Shuo Zhang, Tianlin Zhang, Guiqin Zhao, Hengtong Hu, Biyang Liu, Jianxin Huang, Yifei Qian, Fengxiang Yang, Yang Cai, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30109v1.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, physical, distillation, image-to-video, physics  
- **[EnactPhys: Executing Evolving Physical Processes in Video Diffusion](https://arxiv.org/abs/2612.29952v1)**  
  Authors: Zhaoyi Zhang, Sitong Fang, Jiayi Zhou, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29952v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://enactphys.github.io)  
  Keywords: benchmark, simulation, video diffusion, architecture, dit, video generation, physical, physics  
- **[OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation](https://arxiv.org/abs/2612.29445v1)**  
  Authors: Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli, Pinar Yanardag  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29445v1.pdf)  
  Keywords: benchmark, dynamics, video generation, physical, physics  
- **[PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](https://arxiv.org/abs/2612.29356v2)**  
  Authors: Zhongjing Du, Xuehan Hou, Lei Zhu, Xiao Chen, Yuxuan Chen, Zhihao Li, Hongbo Jin, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29356v2.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, diffusion transformer, efficient, diffusion model, evaluation  
- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: temporal consistency, benchmark, world model, 4d generation, dynamics, camera control, dit, video generation, interactive, physical, video synthesis  
- **[Phy-Judger: Learned Physics Rewards for Joint Prompt and Video RL](https://arxiv.org/abs/2612.28916v1)**  
  Authors: Hui Li, Jun Dan, Chaojie Mao, Yiyi Liao, Yu Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28916v1.pdf)  
  Keywords: simulation, dit, video generation, physical, physics, evaluation  

### Surveys & Benchmarks

*Showing the latest 50 out of 228 papers*

- **[FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372v1)**  
  Authors: Qihang Peng, Jiawen Qian, Chunjiang Ge, Yuchong Sun, Chenye Yang, Dian Zheng, Xuhong Huang, Hang Zhang, Shuai Bai, Que Shen, Dayiheng Liu, Hongsheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33372v1.pdf)  
  Keywords: benchmark, dynamics, dit, video generation, physical, evaluation  
- **[Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era](https://arxiv.org/abs/2612.33287v1)**  
  Authors: Shichao Li, Xinyu Li, Jinghang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33287v1.pdf)  
  Keywords: benchmark, video synthesis, efficient  
- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[SwiftCam: Retaking Dynamic Videos from One Moving View to Another](https://arxiv.org/abs/2612.32054v1)**  
  Authors: Bin Han, Hanmo Zhang, Yeying Jin, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32054v1.pdf)  
  Keywords: video diffusion, trajectory, evaluation  
- **[Seeing Is Not Understanding: Where Vision-Language Models Fall Short in Surgical Video Analysis](https://arxiv.org/abs/2612.32050v1)**  
  Authors: Krirk Nirunwiroj, Nikhil Sharma, Angad Sandhu, Kai Zhang, Ibrahim Dehshini Ali, Vishal M. Patel, Everardo Hernandez-Quintela, S. Swaroop Vedula, Shameema Sikder, Daniel Khashabi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32050v1.pdf)  
  Keywords: benchmark, medical  
- **[Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding](https://arxiv.org/abs/2612.32047v1)**  
  Authors: Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang, Jian Liu, Weiqiang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32047v1.pdf)  
  Keywords: identity, benchmark, dit  
- **[NeuRender: Photorealistic Generative Rendering from Engine Signals](https://arxiv.org/abs/2612.31579v1)**  
  Authors: Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31579v1.pdf)  
  Keywords: benchmark, simulation, video diffusion, style, diffusion model, streaming  
- **[Video KV Cache Compression via Coverage-Aware Selection](https://arxiv.org/abs/2612.31482v1)**  
  Authors: Kunwoong Kim, JB Kim, Suhyeok Jang, Woomin Song, Sihyun Yu, Daewon Choi, Jinwoo Shin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31482v1.pdf)  
  Keywords: benchmark, video generation, streaming, efficient  
- **[PaperContract: Coordinated Paper-to-Video Generation and Localized Revision via a Persistent State](https://arxiv.org/abs/2612.30112v1)**  
  Authors: Jingqi Wu, Zheng Li, Xiang Li, Ming-Ming Cheng, Shikun Feng, Shiqi Yu, Qinghe Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30112v1.pdf)  
  Keywords: benchmark, dit, video generation  
- **[Evaluating Situated Affordances in Egocentric Video](https://arxiv.org/abs/2612.29982v1)**  
  Authors: Jia Li, Abdullah Khajamohideen, Ngoc Thien Dang Nguyen, Damien Delgado, Feiyu Du, Wenjie Zhao, Joel Gurivireddy, Jon E. Froehlich, Yuhang Zhao, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29982v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jiali-home.github.io/egoaffordance)  
  Keywords: benchmark  

### Text-to-Video Generation

- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[How Should We Loop a Video Diffusion Transformer?](https://arxiv.org/abs/2612.32796v1)**  
  Authors: Haomin Zuo, Qiyang Zhou, Li Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32796v1.pdf)  
  Keywords: i2v, video diffusion, denoising, diffusion transformer, text-to-video, image-to-video  
- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: controllable, architecture, video prediction, video generation, trajectory, text-to-video, depth-guided  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: image-to-video, video diffusion, video-to-video, dit, video generation, trajectory, autoregressive, text-to-video, distillation, diffusion model, streaming  
- **[Timing Is Not Enough: Mitigating Concurrent Action Omission in Video Generation](https://arxiv.org/abs/2612.26978v1)**  
  Authors: Chaewon Park, Sehwa Lee, Jaeyeon Kang, Kunhee Kim, Kibeom Hong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26978v1.pdf)  
  Keywords: text-to-video, video generation  
- **[Improving Video Generation with Learned Dense Rewards](https://arxiv.org/abs/2612.26930v1)**  
  Authors: Hongchi Xia, Zhonghao Wang, Xiang Li, Akash Gokul, Jinwei Gu, Chen-Hsuan Lin, Ming-Yu Liu, Qianli Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26930v1.pdf)  
  Keywords: t2v, dit, video generation, distillation, evaluation  
- **[Cameras Inside My Heads: In-Head Ray Encoding for Video Diffusion Transformers](https://arxiv.org/abs/2612.26568v1)**  
  Authors: Samuel Rota Bulò, Lorenzo Bertoni, Denis Rozumny, Duncan Zauss, Peter Kontschieder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26568v1.pdf)  
  Keywords: video diffusion, camera control, video generation, trajectory, diffusion transformer, text-to-video, image-to-video  
- **[Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video Generation](https://arxiv.org/abs/2612.25958v1)**  
  Authors: Lionel Deng, Muyuan Lin, Jason Chen, Muyao Chen, Xiran Chen, Yinuo Chen, Jingyi Chi, Xinyue Deng, Yuanshu Hu, Henry Huang, Yuchen Jia, Zeyu Jiang, Power Law, Nan Li, Wenxi Li, Xiaoyu Li, Jack Lin, Chengyu Liu, Ethan Liu, Jingyi Liu, Xiaoran Liu, Yiran Liu, Yuanxi Luo, Jensen Ma, Zhixia Pan, Zimo Qu, Yuchen Ren, Limpid Si, Jasper Tian, Ruoxi Tian, Chenyu Wang, Xuanchen Wang, Yiran Wang, Chenxi Xu, Zimo Xu, Yiran Ye, Kevin Zhang, Ryan Zhang, Zixuan Zhang, Jingran Zhou, Snow Yuri, Daquan Zhou, Changhu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25958v1.pdf)  
  Keywords: architecture, dit, video generation, physical, text-to-video  
- **[DecepTIV: A Large-Scale Benchmark for Robust Detection of T2V and I2V Synthetic Videos](https://arxiv.org/abs/2612.22041v1)**  
  Authors: Sotirios Stamnas, Vitomir Štruc, Victor Sanchez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22041v1.pdf)  
  Keywords: t2v, i2v, benchmark, dit, text-to-video, image-to-video, evaluation  
- **[LatentCycle: Multi-Step Correspondence Guidance for Coherent Video Generation](https://arxiv.org/abs/2612.19919v1)**  
  Authors: Silpa Vadakkeeveetil Sreelatha, Shravan Nayak, Serge Belongie, Muhammad Awais, Anjan Dutta  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19919v1.pdf)  
  Keywords: t2v, video diffusion, video generation, text-to-video, diffusion model  

### Video Editing

- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: image-to-video, video diffusion, video-to-video, dit, video generation, trajectory, autoregressive, text-to-video, distillation, diffusion model, streaming  
- **[Agentic Programming of Articulated Motion for Video Authoring and Editing](https://arxiv.org/abs/2612.25288v1)**  
  Authors: Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25288v1.pdf)  
  Keywords: benchmark, dit, video generation, video editing, motion control  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v2)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v2.pdf)  
  Keywords: video style transfer, video generation, style, distillation, subject-driven  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: simulation, video diffusion, interactive, video translation, diffusion model  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: text-driven video, dit, video-to-video, video generation, physical  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, video-to-video, medical, efficient  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: denoising, video-to-video, dit, video generation, diffusion transformer, video editing, text-to-video, layout, image-to-video, streaming  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: film, identity, dit, avatar, style, video editing  
- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: video editing, dit, physical  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: video diffusion, dit, trajectory, video editing, video synthesis, diffusion model, evaluation  

### Video Inpainting & Completion

- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: controllable, architecture, video prediction, video generation, trajectory, text-to-video, depth-guided  
- **[RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590v1)**  
  Authors: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28590v1.pdf)  
  Keywords: benchmark, world model, video prediction, dit, video generation, diffusion transformer, physical, efficient, distillation, action-conditioned, streaming, evaluation  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: controllable, outpainting, video diffusion, camera control, dit, video generation, autoregressive, diffusion model  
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
  Keywords: temporal consistency, benchmark, world model, dynamics, simulation, video prediction, dit, video generation  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: video prediction, dynamics, video generation, efficient  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v2)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v2.pdf)  
  Keywords: world model, video prediction, dit, video generation, physical  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: latent video, long video, video prediction, video generation, diffusion transformer  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: benchmark, denoising, video prediction, video generation, trajectory, efficient, distillation, evaluation  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 72 papers*

- **[Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942v1)**  
  Authors: Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu, Shuo Huang, Jihong Zhang, Xu-Cheng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32942v1.pdf)  
  Keywords: temporal consistency, dynamics, video diffusion, denoising, dit, style, diffusion transformer  
- **[GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation](https://arxiv.org/abs/2612.32805v1)**  
  Authors: Zhongyi Cai, Zhanbo Huang, Yu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32805v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, physical  
- **[How Should We Loop a Video Diffusion Transformer?](https://arxiv.org/abs/2612.32796v1)**  
  Authors: Haomin Zuo, Qiyang Zhou, Li Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32796v1.pdf)  
  Keywords: i2v, video diffusion, denoising, diffusion transformer, text-to-video, image-to-video  
- **[PhysEvent: Learning Physical Dynamics from Privileged Event Observations](https://arxiv.org/abs/2612.30109v1)**  
  Authors: Shuo Zhang, Tianlin Zhang, Guiqin Zhao, Hengtong Hu, Biyang Liu, Jianxin Huang, Yifei Qian, Fengxiang Yang, Yang Cai, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30109v1.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, physical, distillation, image-to-video, physics  
- **[PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](https://arxiv.org/abs/2612.29356v2)**  
  Authors: Zhongjing Du, Xuehan Hou, Lei Zhu, Xiao Chen, Yuxuan Chen, Zhihao Li, Hongbo Jin, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29356v2.pdf)  
  Keywords: dynamics, denoising, dit, video generation, trajectory, diffusion transformer, efficient, diffusion model, evaluation  
- **[DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191v1)**  
  Authors: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29191v1.pdf)  
  Keywords: world model, simulation, video diffusion, denoising, video generation, layout  
- **[GenLoop: Adaptive Looped Diffusion Transformer for Video Generation](https://arxiv.org/abs/2612.28061v1)**  
  Authors: Shuyao Shang, Qiushi Yang, Zihao Wang, Xiaoyuan Zhang, Lin Song, Haoyang Huang, Lue Fan, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28061v1.pdf)  
  Keywords: denoising, dit, video generation, trajectory, diffusion transformer, autoregressive, distillation  
- **[RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer](https://arxiv.org/abs/2612.24571v2)**  
  Authors: Haonan Li, Linxin Guo, Hongyuan Liang, Haojie Ren, Yu Tang, Simeng Tao, Jian Wen, Hao Yang, Xiaoya Yang, Dehai Yu, Huajian Yu, Yihan Zhang, Zhu Zhang, Liangjie Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24571v2.pdf)  
  Keywords: diffusion transformer, distillation, denoising  
- **[GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling](https://arxiv.org/abs/2612.24557v1)**  
  Authors: Shuoyan Wei, Feng Li, Man Liu, Zeyu Xiao, Huihui Bai, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24557v1.pdf)  
  Keywords: benchmark, upscaling, dit, video generation, efficient, super-resolution, diffusion model  
- **[Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313v1)**  
  Authors: Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23313v1.pdf)  
  Keywords: benchmark, video diffusion, dit, diffusion transformer, efficient, super-resolution, streaming, evaluation  

### World Models & Simulation

*Showing the latest 50 out of 131 papers*

- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: t2v, i2v, benchmark, temporal consistency, world model, dit, text-to-video, image-to-video, evaluation  
- **[NeuRender: Photorealistic Generative Rendering from Engine Signals](https://arxiv.org/abs/2612.31579v1)**  
  Authors: Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31579v1.pdf)  
  Keywords: benchmark, simulation, video diffusion, style, diffusion model, streaming  
- **[EnactPhys: Executing Evolving Physical Processes in Video Diffusion](https://arxiv.org/abs/2612.29952v1)**  
  Authors: Zhaoyi Zhang, Sitong Fang, Jiayi Zhou, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29952v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://enactphys.github.io)  
  Keywords: benchmark, simulation, video diffusion, architecture, dit, video generation, physical, physics  
- **[Generative World Chronology](https://arxiv.org/abs/2612.29737v1)**  
  Authors: Zhongtao Wang, Qingtian Zhu, Kaiwen Gao, Huishan Au, Xizhe Cao, Hao Zhou, Yisong Chen, Meng Gai, Fei Zhu, Sheng Li, Guoping Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29737v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhongtaowang.github.io/GenerativeWorldChronology)  
  Keywords: benchmark, world model, video generation  
- **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238v1)**  
  Authors: Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29238v1.pdf)  
  Keywords: temporal consistency, benchmark, world model, 4d generation, dynamics, camera control, dit, video generation, interactive, physical, video synthesis  
- **[DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191v1)**  
  Authors: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29191v1.pdf)  
  Keywords: world model, simulation, video diffusion, denoising, video generation, layout  
- **[Phy-Judger: Learned Physics Rewards for Joint Prompt and Video RL](https://arxiv.org/abs/2612.28916v1)**  
  Authors: Hui Li, Jun Dan, Chaojie Mao, Yiyi Liao, Yu Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28916v1.pdf)  
  Keywords: simulation, dit, video generation, physical, physics, evaluation  
- **[UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions](https://arxiv.org/abs/2612.28897v1)**  
  Authors: Nicholas Waltz, Robbie Coomber, Marcus Hof, Alex Lebedev  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28897v1.pdf)  
  Keywords: benchmark, world model, architecture, dit, action-conditioned  
- **[PhyState: From RGB to Physics-Grounded 4D Latent World Models](https://arxiv.org/abs/2612.28870v1)**  
  Authors: Yuqun Wu, Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy, Henry Che, Wei Cao, Derek Hoiem, Shenlong Wang, Shimon Vainer, Mark Boss  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28870v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://phystate.github.io)  
  Keywords: world model, video generation, physics  
- **[Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675v1)**  
  Authors: Yajiao Xiong, Youyu Luan, Xiaoyu Zhou, Dingwei Xian, Yongtao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28675v1.pdf)  
  Keywords: interactive, video generation, trajectory, efficient  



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
