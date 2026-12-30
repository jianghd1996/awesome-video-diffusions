# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-30 04:59:08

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
- [Audio & Multi-modal](#audio-&-multi-modal) (20 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (129 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (19 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (45 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (100 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (59 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (132 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (205 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (53 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (23 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (76 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (132 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: evaluation, camera control, multi-view video, video generation, diffusion model  
- **[HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors](https://arxiv.org/abs/2612.45443v1)**  
  Authors: Zimu Zhang, Chenghong Li, Ziming Quan, Lingwei Dang, Wei Min, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45443v1.pdf)  
  Keywords: multi-view video, video diffusion, dit, diffusion model, novel view  
- **[STAGEs: Static-Temporal Adaptive Gaussian Estimation](https://arxiv.org/abs/2612.42756v1)**  
  Authors: Yinglong Li, Donghui Shen, Xiaoyu Zhang, Zhichao Ye, Hongyu Wu, Lili Wang, Aimin Hao, Guofeng Zhang, Haomin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42756v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://inspatio.github.io/stages)  
  Keywords: multi-view video  
- **[DrivENVS: Generative Novel View Synthesis from Monocular Driving Videos](https://arxiv.org/abs/2612.41578v1)**  
  Authors: Phuc D. A. Nguyen, Samin Khan, Ming C. Lin, Sudipta N. Sinha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41578v1.pdf)  
  Keywords: video diffusion, dit, efficient, diffusion model, novel view  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: camera control, autoregressive, trajectory, world model, streaming, novel view, layout  
- **[Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing](https://arxiv.org/abs/2612.37715v1)**  
  Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37715v1.pdf)  
  Keywords: trajectory, diffusion model, video diffusion, multi-view video  
- **[View4D: Synchronized Multi-View Video Generation in the Open World](https://arxiv.org/abs/2612.35197v2)**  
  Authors: Yunzhi Yan, Zhen Xu, Haotong Lin, Yifu Zhang, Sida Peng, Yi Jiang, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35197v2.pdf)  
  Keywords: trajectory, world model, multi-view video, video generation  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: novel view, denoising, dynamics, video generation  
- **[KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models](https://arxiv.org/abs/2612.34143v1)**  
  Authors: Quanhui Tang, Daiguo Zhou, Peng Zhang, Fei Wang, Jian Luan, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34143v1.pdf)  
  Keywords: benchmark, trajectory, video diffusion, world model, dit, identity, controllable, 3d-aware, dynamics  
- **[MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation](https://arxiv.org/abs/2612.33958v1)**  
  Authors: Yifan Niu, Yang-Tian Sun, Haoran Feng, Lu Sheng, Yan-Pei Cao, Zehuan Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33958v1.pdf)  
  Keywords: multi-view video, denoising, video generation, distillation, dynamics  

### Applications

- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391v1)**  
  Authors: Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45391v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://reelvolve.github.io)  
  Keywords: creative, dit, video generation  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: film, autoregressive, dit, video generation, streaming, avatar, interactive, distillation, video editing  
- **[CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](https://arxiv.org/abs/2612.44984v1)**  
  Authors: Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44984v1.pdf)  
  Keywords: film, creative, dit, video generation, controllable, dynamics  
- **[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398v1)**  
  Authors: Genmo Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44398v1.pdf)  
  Keywords: benchmark, robotics, world model, dit, physical, distillation, dynamics, simulation  
- **[AdMuse Playable: An Agent for Automated Interactive Ad Production](https://arxiv.org/abs/2612.42888v1)**  
  Authors: Tianyu Chang, Shiyu Tian, Tong Guo, Xinru Zhang, Peng Shi, Yafeng Ma, Jiajin He, Qinglin Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42888v1.pdf)  
  Keywords: interactive, creative  
- **[Natural Image and Video Foundation Models Become Strong and Scalable 3D Medical Segmenters](https://arxiv.org/abs/2612.42442v1)**  
  Authors: Yuwen Chen, Guillaume Chabin, Sasa Grbic, Han Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42442v1.pdf)  
  Keywords: benchmark, medical  
- **[ReSightDrive:Learning from Privileged Futures and Sample Disagreement in World-Action Models](https://arxiv.org/abs/2612.43213v1)**  
  Authors: Yuhao Su, Boyang Jia, Wanjun Du, Jiawei Pan, Yang Li, Shunli Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43213v1.pdf)  
  Keywords: autonomous driving, trajectory, dit, physical, efficient, distillation  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: autonomous driving, trajectory, video diffusion, world model, video generation, architecture, controllable, style, physical, interactive, simulation  
- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373v1)**  
  Authors: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37373v1.pdf)  
  Keywords: evaluation, film, benchmark, identity, video generation  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: evaluation, robotics, image-to-video, video diffusion, dit, video generation, motion control, diffusion model, video editing, simulation  

### Architecture & Efficiency

*Showing the latest 50 out of 343 papers*

- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: controllable, streaming, dit, video generation  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: benchmark, world model, dit, controllable, interactive  
- **[DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution](https://arxiv.org/abs/2612.46459v1)**  
  Authors: Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46459v1.pdf)  
  Keywords: super-resolution, dit  
- **[GuideStar: Architecture-Native Spatial Guidance for Space-Time Autoregression Video Generation](https://arxiv.org/abs/2612.46257v1)**  
  Authors: Shanhui Mo, Yuanpeng Chen, Jingyi Tang, Yue Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46257v1.pdf)  
  Keywords: temporal consistency, autoregressive, dit, video generation, architecture, layout  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: trajectory, denoising, acceleration, dit, efficient, diffusion model, text-to-video  
- **[LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields](https://arxiv.org/abs/2612.46125v1)**  
  Authors: Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46125v1.pdf)  
  Keywords: evaluation, video diffusion, diffusion transformer, dit  
- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: diffusion transformer, dit, identity, video generation, avatar, distillation, audio-driven  
- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)**  
  Authors: Xinghua Lou, Junjie Wang, Yitong Hong, Gezhong Pan, Yifan Yang, Yunxin Li, Xin Tao, Baotian Hu, Zhuotao Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45908v1.pdf)  
  Keywords: evaluation, benchmark, video generation, t2v, distillation  
- **[ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay](https://arxiv.org/abs/2612.45857v1)**  
  Authors: Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45857v1.pdf)  
  Keywords: physical, simulation, dit, video generation  
- **[Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](https://arxiv.org/abs/2612.45812v1)**  
  Authors: Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45812v1.pdf)  
  Keywords: benchmark, trajectory, dit, video generation, physics  

### Audio & Multi-modal

- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: diffusion transformer, dit, identity, video generation, avatar, distillation, audio-driven  
- **[DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics](https://arxiv.org/abs/2612.44874v1)**  
  Authors: Tal Grutman, Tali Ilovitsh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44874v1.pdf) | [![GitHub](https://img.shields.io/github/stars/talg2324/dust?style=social)](https://github.com/talg2324/dust)  
  Keywords: sound, dit, efficient, physics, simulation  
- **[Hearing Where It Is Seen: Training-free Joint Generation of 360-degree Video and Object-level Spatial Audio for Virtual Reality](https://arxiv.org/abs/2612.44450v1)**  
  Authors: Minjae Kim, Sanghyun Seo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44450v1.pdf)  
  Keywords: diffusion model, video diffusion, physical, sound  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: multi-modal, image-to-video, dit, video generation, t2v, i2v  
- **[DragAV: Motion-Controllable Joint Audio-Video Generation](https://arxiv.org/abs/2612.34078v1)**  
  Authors: Guangzhao Li, Jiaming Wang, Huayu Zheng, Qingyan Wei, Xiufeng Song, Yunan Ding, Chaoyang Zhang, Xiaohong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34078v1.pdf)  
  Keywords: sound, benchmark, trajectory, dit, video generation, controllable  
- **[HAVABench: A Fine-Grained Benchmark for Human-Centric Joint Audio-Video Generation](https://arxiv.org/abs/2612.24081v1)**  
  Authors: Zijin Zhou, Zihan Jin, Yi Jiang, Yitian Tu, Jiadi Su, Ethan Chern, Pengfei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24081v1.pdf)  
  Keywords: benchmark, evaluation, sound, video generation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: autoregressive, video diffusion, diffusion model, avatar, interactive, audio-driven  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: evaluation, music video, distillation, sound  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: sound, video diffusion, world model, dit, controllable, diffusion model, novel view  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: efficient, sound  

### Controllable Generation

*Showing the latest 50 out of 129 papers*

- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: evaluation, camera control, multi-view video, video generation, diffusion model  
- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: controllable, streaming, dit, video generation  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: benchmark, world model, dit, controllable, interactive  
- **[GuideStar: Architecture-Native Spatial Guidance for Space-Time Autoregression Video Generation](https://arxiv.org/abs/2612.46257v1)**  
  Authors: Shanhui Mo, Yuanpeng Chen, Jingyi Tang, Yue Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46257v1.pdf)  
  Keywords: temporal consistency, autoregressive, dit, video generation, architecture, layout  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: trajectory, denoising, acceleration, dit, efficient, diffusion model, text-to-video  
- **[Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](https://arxiv.org/abs/2612.45812v1)**  
  Authors: Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45812v1.pdf)  
  Keywords: benchmark, trajectory, dit, video generation, physics  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, benchmark, dit, video generation, dynamics, physics, simulation  
- **[CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](https://arxiv.org/abs/2612.44984v1)**  
  Authors: Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44984v1.pdf)  
  Keywords: film, creative, dit, video generation, controllable, dynamics  
- **[WanDrive: Factorized Conditioning for Multi-View Driving Video Generation](https://arxiv.org/abs/2612.44723v1)**  
  Authors: Zihang Li, Qian Ye, Zhen Wang, Rongshen Hu, Xiaoqiang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44723v1.pdf)  
  Keywords: controllable, dit, layout, video generation  
- **[Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation](https://arxiv.org/abs/2612.44258v1)**  
  Authors: Shubo Lin, Yuyang Wanyan, Shanshan Zhao, Shiyin Lu, Weiming Hu, Qing-Guo Chen, Zhao Xu, Weihua Luo, Jin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44258v1.pdf)  
  Keywords: evaluation, benchmark, trajectory, dit, video generation, efficient, t2v, text-to-video  

### Human & Character Animation

- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: diffusion transformer, dit, identity, video generation, avatar, distillation, audio-driven  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: film, autoregressive, dit, video generation, streaming, avatar, interactive, distillation, video editing  
- **[EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)**  
  Authors: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37754v1.pdf)  
  Keywords: body motion, trajectory, flow matching, world model, simulation  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: body motion, benchmark, image-to-video, dit, video generation, physical  
- **[Joi C1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v2)**  
  Authors: Zhengjia Li, Mingjun Zhao, Xiaopeng Sun, Siqi Chen, Jie Yang, Haolan Chen, Yanyifan Wang, Zhehao Fan, Jia He, Xiangheng He, Junjie Zhang, Wenbin Liu, Jinbo Huang, Wenqi Wang, Peng Cao, Jian Tang, Jiang Bian, Zang Li, Yu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35768v2.pdf)  
  Keywords: dit, streaming, avatar, interactive, super-resolution, distillation  
- **[GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497v1)**  
  Authors: Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35497v1.pdf)  
  Keywords: video diffusion, dit, identity, diffusion model, avatar, dynamics  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v2)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v2.pdf)  
  Keywords: benchmark, image-to-video, human animation, video generation, physical, i2v  
- **[See as I Move, Move as I See: World Modeling with Human Motion](https://arxiv.org/abs/2612.28024v1)**  
  Authors: Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28024v1.pdf)  
  Keywords: world model, human motion, dit, video generation  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v2)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v2.pdf)  
  Keywords: autoregressive, video diffusion, diffusion model, avatar, interactive, audio-driven  
- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: evaluation, human motion, dit  

### Image-to-Video Generation

- **[Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772v1)**  
  Authors: Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou, Jiankang Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43772v1.pdf) | [![GitHub](https://img.shields.io/github/stars/mvp-ai-lab/Relay-Forcing?style=social)](https://github.com/mvp-ai-lab/Relay-Forcing)  
  Keywords: evaluation, camera control, trajectory, world model, dit, video generation, streaming, interactive, distillation, i2v  
- **[FreeID: Calibrating Attention for Identity Preservation in Image-conditioned T2I Models](https://arxiv.org/abs/2612.43222v1)**  
  Authors: Wongi Jeong, Seunggyu Lee, Suh Yoon Jeon, Kyungryeol Lee, Se Young Chun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43222v1.pdf)  
  Keywords: image-to-video, dit, identity, diffusion model, i2v  
- **[Anchor Frame Bridging for Coherent First-Last Frame Video Generation](https://arxiv.org/abs/2612.38254v1)**  
  Authors: Xuehan Hou, Meng Fan, Pengchong Qiao, Zesen Cheng, Yian Zhao, Lei Zhu, Kaiwen Cheng, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38254v1.pdf)  
  Keywords: temporal consistency, i2v, video generation  
- **[vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224v1)**  
  Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37224v1.pdf)  
  Keywords: body motion, benchmark, image-to-video, dit, video generation, physical  
- **[Event-Guided Preference Optimization for Laboratory Video Generation](https://arxiv.org/abs/2612.36521v1)**  
  Authors: Ruofei Bai, Enze Ye, He Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36521v1.pdf)  
  Keywords: benchmark, denoising, physical, video generation, i2v  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: evaluation, robotics, image-to-video, video diffusion, dit, video generation, motion control, diffusion model, video editing, simulation  
- **[Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654v1)**  
  Authors: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34654v1.pdf)  
  Keywords: multi-modal, image-to-video, dit, video generation, t2v, i2v  
- **[DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196v2)**  
  Authors: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34196v2.pdf)  
  Keywords: benchmark, image-to-video, human animation, video generation, physical, i2v  
- **[Motion Planning Before Pixel Synthesis in Image-to-Video Generation](https://arxiv.org/abs/2612.34189v1)**  
  Authors: Qingran Cai, Huaiyu Wu, Shaobo Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34189v1.pdf)  
  Keywords: image-to-video, video diffusion, denoising, video generation, motion control, physical, diffusion model, physics-aware, physics, i2v  
- **[Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905v1)**  
  Authors: Xinyun Liu, Mingyang Wu, Yi Nian, Siyuan Yang, Fangzhou Lin, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mts-bench.github.io)  
  Keywords: evaluation, temporal consistency, benchmark, image-to-video, world model, i2v, dit, t2v, text-to-video  

### Long Video Generation

*Showing the latest 50 out of 100 papers*

- **[Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967v1)**  
  Authors: Heyun Zhang, Yabo Chen, Haibin Huang, Chi Zhang, Yuan Shen, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46967v1.pdf)  
  Keywords: controllable, streaming, dit, video generation  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: benchmark, identity, video generation, streaming, interactive  
- **[GuideStar: Architecture-Native Spatial Guidance for Space-Time Autoregression Video Generation](https://arxiv.org/abs/2612.46257v1)**  
  Authors: Shanhui Mo, Yuanpeng Chen, Jingyi Tang, Yue Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46257v1.pdf)  
  Keywords: temporal consistency, autoregressive, dit, video generation, architecture, layout  
- **[Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](https://arxiv.org/abs/2612.46189v1)**  
  Authors: Yihan Guo, Xin Liu, Yanqing Zhu, Mu Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46189v1.pdf)  
  Keywords: video diffusion, long-form, autoregressive  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: film, autoregressive, dit, video generation, streaming, avatar, interactive, distillation, video editing  
- **[PaceKV: Progressive Coding of Shared Activations for Autoregressive Video Diffusion](https://arxiv.org/abs/2612.44317v1)**  
  Authors: Jun Ouyang, Shankai Chen, Feng Ding, Haisheng Fu, Siyu Zhu, Jie Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44317v1.pdf)  
  Keywords: video diffusion, autoregressive  
- **[Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772v1)**  
  Authors: Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou, Jiankang Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43772v1.pdf) | [![GitHub](https://img.shields.io/github/stars/mvp-ai-lab/Relay-Forcing?style=social)](https://github.com/mvp-ai-lab/Relay-Forcing)  
  Keywords: evaluation, camera control, trajectory, world model, dit, video generation, streaming, interactive, distillation, i2v  
- **[ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](https://arxiv.org/abs/2612.43692v1)**  
  Authors: Wenqi Ouyang, Yifan Zhou, Yuxi Wang, Yushi Lan, Zeqi Xiao, Xiaoyang Kang, Lei Yang, Shuai Yang, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43692v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vicky0522.github.io/recollage-webpage)  
  Keywords: autoregressive, benchmark, video diffusion, long video, dit, video generation, controllable, diffusion model, text-to-video  
- **[Subject-Consistent Multi-Shot Video Generation via Condition Selection](https://arxiv.org/abs/2612.43285v1)**  
  Authors: Kaixin Shen, Ruijie Quan, Jun Xiao, Yi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43285v1.pdf)  
  Keywords: long-form, autoregressive, dit, video generation  
- **[Beyond Code or Pixels: Spatiotemporal Orchestration for Controllable Long-Form Video Generation](https://arxiv.org/abs/2612.42579v1)**  
  Authors: Yihui Qu, Liming Tan, Ye Chen, Feifei Li, Feng Gu, XiaoYi Joye Mao, Dongjin Zhang, Bingbing Ni  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42579v1.pdf)  
  Keywords: temporal consistency, video diffusion, dit, video generation, controllable, diffusion model, video synthesis, layout, long-form  

### Personalization & Customization

*Showing the latest 50 out of 59 papers*

- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: benchmark, identity, video generation, streaming, interactive  
- **[Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation](https://arxiv.org/abs/2612.46015v1)**  
  Authors: Geonsu Lee, Hyuk-Gi Lee, Junseo Park, Seongtae Kim, Taewoo Kim, Younggun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46015v1.pdf)  
  Keywords: diffusion transformer, dit, identity, video generation, avatar, distillation, audio-driven  
- **[LiveHuman-Omni: Towards Unified Control of Human Appearance, Motion and Voice in Audiovisual Generation](https://arxiv.org/abs/2612.42025v1)**  
  Authors: Tengjie Li, Tao Liu, Xiyang Li, Rong Qin, Ke Lin, Shikui Tu, Youzheng Wu, Xiaodong He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42025v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tjielee.github.io/LiveHuman-Omni)  
  Keywords: identity, denoising, distillation, video generation  
- **[FoMo: Generative 4D Morphing for Motion Tracking](https://arxiv.org/abs/2612.42019v1)**  
  Authors: Yuzhuo Ao, Minyue Dai, Yumeng Li, Ying-Tian Liu, Yuan-Chen Guo, Yinghao Xu, Yan-Pei Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42019v1.pdf)  
  Keywords: trajectory, flow matching, identity, architecture, video generation  
- **[StyleSlot: Temporal Slot Separation and Scheduled Anti-CFG Distillation for Style Transfer](https://arxiv.org/abs/2612.41771v2)**  
  Authors: Enzo Vega, Rafael Carlos, Diego Espadero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41771v2.pdf)  
  Keywords: evaluation, subject-driven, dit, video generation, style, distillation  
- **[VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416v1)**  
  Authors: Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, Janibul Bashir  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41416v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaash-lab.github.io/VideoGEAR)  
  Keywords: benchmark, identity, dit, video generation, text-to-video  
- **[Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652v1)**  
  Authors: Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40652v1.pdf)  
  Keywords: autonomous driving, trajectory, video diffusion, world model, video generation, architecture, controllable, style, physical, interactive, simulation  
- **[HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction](https://arxiv.org/abs/2612.40471v1)**  
  Authors: Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40471v1.pdf)  
  Keywords: denoising, video diffusion, identity, video generation, diffusion model, latent video  
- **[CineRef: Cinematic Reference-Guided Video Generation](https://arxiv.org/abs/2612.39190v3)**  
  Authors: Qihang Zhou, Chuming Lin, Bin-Bin Gao, Feifan Xu, Xu Chen, Junwei Zhu, Chengjie Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39190v3.pdf)  
  Keywords: identity, dit, video generation  
- **[FreeID: Calibrating Attention for Identity Preservation in Image-conditioned T2I Models](https://arxiv.org/abs/2612.43222v1)**  
  Authors: Wongi Jeong, Seunggyu Lee, Suh Yoon Jeon, Kyungryeol Lee, Se Young Chun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43222v1.pdf)  
  Keywords: image-to-video, dit, identity, diffusion model, i2v  

### Physical Understanding

*Showing the latest 50 out of 132 papers*

- **[ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay](https://arxiv.org/abs/2612.45857v1)**  
  Authors: Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45857v1.pdf)  
  Keywords: physical, simulation, dit, video generation  
- **[Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](https://arxiv.org/abs/2612.45812v1)**  
  Authors: Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45812v1.pdf)  
  Keywords: benchmark, trajectory, dit, video generation, physics  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, benchmark, dit, video generation, dynamics, physics, simulation  
- **[CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects](https://arxiv.org/abs/2612.44984v1)**  
  Authors: Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44984v1.pdf)  
  Keywords: film, creative, dit, video generation, controllable, dynamics  
- **[DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics](https://arxiv.org/abs/2612.44874v1)**  
  Authors: Tal Grutman, Tali Ilovitsh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44874v1.pdf) | [![GitHub](https://img.shields.io/github/stars/talg2324/dust?style=social)](https://github.com/talg2324/dust)  
  Keywords: sound, dit, efficient, physics, simulation  
- **[Hearing Where It Is Seen: Training-free Joint Generation of 360-degree Video and Object-level Spatial Audio for Virtual Reality](https://arxiv.org/abs/2612.44450v1)**  
  Authors: Minjae Kim, Sanghyun Seo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44450v1.pdf)  
  Keywords: diffusion model, video diffusion, physical, sound  
- **[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398v1)**  
  Authors: Genmo Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44398v1.pdf)  
  Keywords: benchmark, robotics, world model, dit, physical, distillation, dynamics, simulation  
- **[1080p Video Transmission at 1 kbps](https://arxiv.org/abs/2612.44113v1)**  
  Authors: Xuelong Li, Xin Zhang, Yabo Chen, Haibin Huang, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44113v1.pdf)  
  Keywords: dit, dynamics  
- **[Does Representation Alignment Make Video Diffusion Models Understand Intuitive Physics Better?](https://arxiv.org/abs/2612.44044v1)**  
  Authors: Tuhin Subhra De, Ayub Nur  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44044v1.pdf)  
  Keywords: benchmark, trajectory, video diffusion, diffusion transformer, physical, diffusion model, physics  
- **[CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation](https://arxiv.org/abs/2612.43732v1)**  
  Authors: Fengyuan Sun, Hui Chen, Ao Wang, Dandan Zheng, Jingdong Chen, Jungong Han, Guiguang Ding  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43732v1.pdf)  
  Keywords: denoising, diffusion transformer, acceleration, dit, efficient, distillation, dynamics  

### Surveys & Benchmarks

*Showing the latest 50 out of 205 papers*

- **[PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)**  
  Authors: Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46997v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://pwp-360.github.io)  
  Keywords: evaluation, camera control, multi-view video, video generation, diffusion model  
- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: benchmark, world model, dit, controllable, interactive  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: benchmark, identity, video generation, streaming, interactive  
- **[LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields](https://arxiv.org/abs/2612.46125v1)**  
  Authors: Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46125v1.pdf)  
  Keywords: evaluation, video diffusion, diffusion transformer, dit  
- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)**  
  Authors: Xinghua Lou, Junjie Wang, Yitong Hong, Gezhong Pan, Yifan Yang, Yunxin Li, Xin Tao, Baotian Hu, Zhuotao Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45908v1.pdf)  
  Keywords: evaluation, benchmark, video generation, t2v, distillation  
- **[Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy](https://arxiv.org/abs/2612.45812v1)**  
  Authors: Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45812v1.pdf)  
  Keywords: benchmark, trajectory, dit, video generation, physics  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, benchmark, dit, video generation, dynamics, physics, simulation  
- **[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398v1)**  
  Authors: Genmo Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44398v1.pdf)  
  Keywords: benchmark, robotics, world model, dit, physical, distillation, dynamics, simulation  
- **[Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation](https://arxiv.org/abs/2612.44258v1)**  
  Authors: Shubo Lin, Yuyang Wanyan, Shanshan Zhao, Shiyin Lu, Weiming Hu, Qing-Guo Chen, Zhao Xu, Weihua Luo, Jin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44258v1.pdf)  
  Keywords: evaluation, benchmark, trajectory, dit, video generation, efficient, t2v, text-to-video  
- **[Does Representation Alignment Make Video Diffusion Models Understand Intuitive Physics Better?](https://arxiv.org/abs/2612.44044v1)**  
  Authors: Tuhin Subhra De, Ayub Nur  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44044v1.pdf)  
  Keywords: benchmark, trajectory, video diffusion, diffusion transformer, physical, diffusion model, physics  

### Text-to-Video Generation

*Showing the latest 50 out of 53 papers*

- **[BlockFit: Fitting Block Summaries for Sparse Video Attention](https://arxiv.org/abs/2612.46412v1)**  
  Authors: Runzhou Jiang, Sheng Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46412v1.pdf)  
  Keywords: text-to-video, video generation  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: trajectory, denoising, acceleration, dit, efficient, diffusion model, text-to-video  
- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)**  
  Authors: Xinghua Lou, Junjie Wang, Yitong Hong, Gezhong Pan, Yifan Yang, Yunxin Li, Xin Tao, Baotian Hu, Zhuotao Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45908v1.pdf)  
  Keywords: evaluation, benchmark, video generation, t2v, distillation  
- **[Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation](https://arxiv.org/abs/2612.44258v1)**  
  Authors: Shubo Lin, Yuyang Wanyan, Shanshan Zhao, Shiyin Lu, Weiming Hu, Qing-Guo Chen, Zhao Xu, Weihua Luo, Jin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44258v1.pdf)  
  Keywords: evaluation, benchmark, trajectory, dit, video generation, efficient, t2v, text-to-video  
- **[ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](https://arxiv.org/abs/2612.43692v1)**  
  Authors: Wenqi Ouyang, Yifan Zhou, Yuxi Wang, Yushi Lan, Zeqi Xiao, Xiaoyang Kang, Lei Yang, Shuai Yang, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43692v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vicky0522.github.io/recollage-webpage)  
  Keywords: autoregressive, benchmark, video diffusion, long video, dit, video generation, controllable, diffusion model, text-to-video  
- **[VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416v1)**  
  Authors: Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, Janibul Bashir  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41416v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaash-lab.github.io/VideoGEAR)  
  Keywords: benchmark, identity, dit, video generation, text-to-video  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: autoregressive, video diffusion, diffusion transformer, dit, video generation, diffusion model, layout, text-to-video, video editing  
- **[PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation](https://arxiv.org/abs/2612.38532v1)**  
  Authors: Tianyi Li, Zhengyu Fang, Xiaoge Zhang, Kaiyu Tang, Huiyuan Chen, Yuzhong Chen, Zhimeng Jiang, Yuanxi Li, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38532v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://shphoebus.github.io/PhyMem)  
  Keywords: video diffusion, diffusion transformer, dit, video generation, physical, diffusion model, dynamics, text-to-video  
- **[VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)**  
  Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37737v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PolyU-VCLab/VOVR?style=social)](https://github.com/PolyU-VCLab/VOVR)  
  Keywords: temporal consistency, diffusion transformer, dit, video restoration, t2v, diffusion model, super-resolution, text-to-video  
- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**  
  Authors: Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37228v1.pdf)  
  Keywords: dit, video generation, physical, video synthesis, physical simulation, dynamics, text-to-video, simulation  

### Video Editing

- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: film, autoregressive, dit, video generation, streaming, avatar, interactive, distillation, video editing  
- **[Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068v1)**  
  Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41068v1.pdf)  
  Keywords: autoregressive, video diffusion, diffusion transformer, dit, video generation, diffusion model, layout, text-to-video, video editing  
- **[Perceive, Remember, Respond: Towards Interactive Streaming Video Generation](https://arxiv.org/abs/2612.43209v1)**  
  Authors: Haoran Jia, Qingyu Shi, Ziye Li, Haiyi Qiu, Jinrong Zhang, Yueyi Sun, Fang Li, Kai Zou, Jinbin Bai, Xiangpeng Yang, Xingyuan Bu, Hualiang Wang, Kai Wang, Henghui Ding, Jason Li, Jianlong Wu, Yunhai Tong, Shuicheng Yan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43209v1.pdf)  
  Keywords: benchmark, world model, dit, video generation, streaming, interactive, video editing  
- **[Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39604v1.pdf)  
  Keywords: benchmark, dit, video generation, physical, dynamics, physics, video editing, simulation  
- **[Dual-PAG: Bidirectional Perturbed-Attention Guidance for Residue-Free Video Editing](https://arxiv.org/abs/2612.36471v1)**  
  Authors: Jeongseon Oh, Suwoong Yeom, ChangHee Yang, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36471v1.pdf)  
  Keywords: video editing, text-driven video, dit  
- **[Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404v1)**  
  Authors: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant, Chih-Hao Lin, Wei-Lin Hsiao, Yanyu Li, Paul Debevec, Jiajun Wu, Ning Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36404v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://eyeline-labs.github.io/Swivel)  
  Keywords: evaluation, robotics, image-to-video, video diffusion, dit, video generation, motion control, diffusion model, video editing, simulation  
- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**  
  Authors: Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu, Hao Liang, Zishan Shu, Jiahui Liang, Weikang Li, Yunfang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36125v2.pdf)  
  Keywords: benchmark, temporal consistency, video editing, dit  
- **[Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)**  
  Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27215v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/genair/causal-pdd)  
  Keywords: video-to-video, autoregressive, trajectory, video diffusion, image-to-video, dit, video generation, diffusion model, streaming, distillation, text-to-video  
- **[Agentic Programming of Articulated Motion for Video Authoring and Editing](https://arxiv.org/abs/2612.25288v2)**  
  Authors: Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25288v2.pdf)  
  Keywords: benchmark, dit, motion control, video generation, video editing  
- **[Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806v2)**  
  Authors: Shiwen Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20806v2.pdf)  
  Keywords: subject-driven, video generation, style, distillation, video style transfer  

### Video Inpainting & Completion

- **[CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925v2)**  
  Authors: Feiyang Fu, Jianrong Zhang, Hehe Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36925v2.pdf) | [![GitHub](https://img.shields.io/github/stars/feiyangfu/CoRe-WAM?style=social)](https://github.com/feiyangfu/CoRe-WAM)  
  Keywords: efficient, dit, video prediction, distillation  
- **[Scene-to-Scene Translation in 3D with Video Generative Priors](https://arxiv.org/abs/2612.36757v1)**  
  Authors: Yuheng Liu, Xinke Li, Lingxiao Li, Ning Yu, Xiaohui Xie, Paul Debevec, Roshni Cooper, Yiwei Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36757v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yuheng.ink/project-page/scene-to-scene)  
  Keywords: video completion, dit  
- **[CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071v1)**  
  Authors: Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34071v1.pdf)  
  Keywords: autoregressive, video prediction, video diffusion, physical, physics, simulation  
- **[StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130v1)**  
  Authors: Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29130v1.pdf)  
  Keywords: video prediction, trajectory, depth-guided, video generation, architecture, controllable, text-to-video  
- **[RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590v1)**  
  Authors: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28590v1.pdf)  
  Keywords: evaluation, video prediction, benchmark, world model, diffusion transformer, action-conditioned, dit, video generation, efficient, physical, streaming, distillation  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: outpainting, camera control, autoregressive, video diffusion, dit, video generation, controllable, diffusion model  
- **[Many Views, but When? Fusing Echocardiography Views During or After Pretraining](https://arxiv.org/abs/2612.21841v1)**  
  Authors: Simon Böhi, Andrea Agostini, Max Krähenmann, Julia E. Vogt, Thomas M. Sutter, Ece Ozkan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21841v1.pdf)  
  Keywords: video prediction  
- **[RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098v1)**  
  Authors: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren, Hongfeng Yu, Yixiao Wang, Xian Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20098v1.pdf) | [![GitHub](https://img.shields.io/github/stars/AICyberTeam/RingMo-World?style=social)](https://github.com/AICyberTeam/RingMo-World)  
  Keywords: architecture, world model, video prediction, video generation  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: temporal consistency, video prediction, benchmark, world model, dit, video generation, dynamics, simulation  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: efficient, dynamics, video prediction, video generation  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 76 papers*

- **[DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution](https://arxiv.org/abs/2612.46459v1)**  
  Authors: Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46459v1.pdf)  
  Keywords: super-resolution, dit  
- **[DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1)**  
  Authors: Morunliu Yang, Xiaoyang Weng, Yanyan Lu, Xuan Sun, Jin Tao, Kaien Peng, Juntao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46222v1.pdf)  
  Keywords: trajectory, denoising, acceleration, dit, efficient, diffusion model, text-to-video  
- **[CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation](https://arxiv.org/abs/2612.43732v1)**  
  Authors: Fengyuan Sun, Hui Chen, Ao Wang, Dandan Zheng, Jingdong Chen, Jungong Han, Guiguang Ding  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43732v1.pdf)  
  Keywords: denoising, diffusion transformer, acceleration, dit, efficient, distillation, dynamics  
- **[LTX2.5-SVS: Toward Streaming Joint Singing and Video Generation](https://arxiv.org/abs/2612.42539v1)**  
  Authors: Gaobin Yang, YingJie Sun, Zhihao Lai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42539v1.pdf)  
  Keywords: autoregressive, denoising, video diffusion, dit, video generation, streaming, distillation  
- **[LiveHuman-Omni: Towards Unified Control of Human Appearance, Motion and Voice in Audiovisual Generation](https://arxiv.org/abs/2612.42025v1)**  
  Authors: Tengjie Li, Tao Liu, Xiyang Li, Rong Qin, Ke Lin, Shikui Tu, Youzheng Wu, Xiaodong He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42025v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tjielee.github.io/LiveHuman-Omni)  
  Keywords: identity, denoising, distillation, video generation  
- **[SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation](https://arxiv.org/abs/2612.42023v1)**  
  Authors: Jia Li, Xiaomeng Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42023v1.pdf)  
  Keywords: temporal consistency, autoregressive, benchmark, denoising, dit, video generation, interactive  
- **[Causality Lives Between Steps: What Autoregressive Video Diffusion Needs from Its Past](https://arxiv.org/abs/2612.41961v1)**  
  Authors: Zekun Zhang, Yixiang Cai, Zhenyi Deng, Tianle Liu, Tianxiang Wang, Zhengyang Huang, Yuxi Liu, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41961v1.pdf)  
  Keywords: denoising, diffusion model, video diffusion, autoregressive  
- **[SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion](https://arxiv.org/abs/2612.41851v1)**  
  Authors: Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang, Xiuyuan Ma, Bing Wang, Guang Chen, Hangjun Ye, Zehua Ma, Weiming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41851v1.pdf)  
  Keywords: autoregressive, trajectory, video diffusion, world model, denoising, diffusion model, streaming, interactive, distillation  
- **[AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion](https://arxiv.org/abs/2612.41284v1)**  
  Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng, Jinhao Zhang, Penghao Zhao, Yuanbo Peng, Key Zhang, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41284v1.pdf)  
  Keywords: denoising, video diffusion, dit, efficient, distillation  
- **[EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion](https://arxiv.org/abs/2612.41193v1)**  
  Authors: Hengyi Zhang, Jiayu Chen, Minyu Li, Maoliang Li, Yongyan Liu, Zihao Zheng, Guojie Luo, Xiang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41193v1.pdf)  
  Keywords: trajectory, video diffusion, diffusion transformer, denoising, dit, video generation  

### World Models & Simulation

*Showing the latest 50 out of 132 papers*

- **[CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951v1)**  
  Authors: Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46951v1.pdf)  
  Keywords: benchmark, world model, dit, controllable, interactive  
- **[StreamingR2V: Towards Long and Interactive Reference-to-Video Generation](https://arxiv.org/abs/2612.46912v1)**  
  Authors: Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46912v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sr2v-demo.github.io/) | [![Demo](https://img.shields.io/badge/-Demo-brightgreen)](https://sr2v-demo.github.io)  
  Keywords: benchmark, identity, video generation, streaming, interactive  
- **[ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay](https://arxiv.org/abs/2612.45857v1)**  
  Authors: Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45857v1.pdf)  
  Keywords: physical, simulation, dit, video generation  
- **[Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)**  
  Authors: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45392v1.pdf)  
  Keywords: camera control, benchmark, dit, video generation, dynamics, physics, simulation  
- **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409v1)**  
  Authors: Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45409v1.pdf)  
  Keywords: film, autoregressive, dit, video generation, streaming, avatar, interactive, distillation, video editing  
- **[DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics](https://arxiv.org/abs/2612.44874v1)**  
  Authors: Tal Grutman, Tali Ilovitsh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44874v1.pdf) | [![GitHub](https://img.shields.io/github/stars/talg2324/dust?style=social)](https://github.com/talg2324/dust)  
  Keywords: sound, dit, efficient, physics, simulation  
- **[Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398v1)**  
  Authors: Genmo Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44398v1.pdf)  
  Keywords: benchmark, robotics, world model, dit, physical, distillation, dynamics, simulation  
- **[Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772v1)**  
  Authors: Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou, Jiankang Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43772v1.pdf) | [![GitHub](https://img.shields.io/github/stars/mvp-ai-lab/Relay-Forcing?style=social)](https://github.com/mvp-ai-lab/Relay-Forcing)  
  Keywords: evaluation, camera control, trajectory, world model, dit, video generation, streaming, interactive, distillation, i2v  
- **[AdMuse Playable: An Agent for Automated Interactive Ad Production](https://arxiv.org/abs/2612.42888v1)**  
  Authors: Tianyu Chang, Shiyu Tian, Tong Guo, Xinru Zhang, Peng Shi, Yafeng Ma, Jiajin He, Qinglin Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42888v1.pdf)  
  Keywords: interactive, creative  
- **[SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation](https://arxiv.org/abs/2612.42023v1)**  
  Authors: Jia Li, Xiaomeng Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42023v1.pdf)  
  Keywords: temporal consistency, autoregressive, benchmark, denoising, dit, video generation, interactive  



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
