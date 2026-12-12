# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-12 13:43:20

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
- [Applications](#applications) (50 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (352 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (18 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (126 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (14 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (40 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (108 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (50 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (136 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (232 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (46 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (20 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (7 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (79 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (141 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: multi-view video, physical, dynamics, video generation, world model, distillation, dit  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, multi-view video, evaluation, layout, video generation, world model, controllable, simulation, interactive  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, video diffusion, evaluation, diffusion transformer, novel view, efficient, dit  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: diffusion model, video diffusion, sound, novel view, world model, controllable, dit  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: efficient, benchmark, novel view, video generation  
- **[Atlas: Autoregressive View Synthesis from Reconstruction to Generation](https://arxiv.org/abs/2612.12474v1)**  
  Authors: Atlas Team, Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12474v1.pdf)  
  Keywords: diffusion model, benchmark, novel view, autoregressive, dit  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: multi-view video, physical, dynamics, video generation, world model, efficient, action-conditioned, architecture, dit  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: benchmark, video restoration, super-resolution, novel view, video enhancement, image-to-video, temporal consistency  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v2)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v2.pdf)  
  Keywords: video diffusion, benchmark, trajectory, camera control, novel view, architecture, dit, diffusion model  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: video diffusion, novel view, benchmark, dit  

### Applications

- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: trajectory, video generation, world model, autonomous driving, architecture, dit  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: diffusion model, trajectory, film, image-to-video, dit  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: video-to-video, medical, efficient, education  
- **[Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464v1)**  
  Authors: Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15464v1.pdf)  
  Keywords: image animation, film, dit  
- **[RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021v1)**  
  Authors: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14021v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://allenai.github.io/RobotDLSS)  
  Keywords: robotics, simulation, evaluation, dit  
- **[Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)**  
  Authors: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13678v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://program2video.github.io)  
  Keywords: identity, benchmark, video diffusion, diffusion transformer, layout, video generation, physics, controllable, creative, interactive, dit  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: identity, video editing, style, avatar, film, dit  
- **[ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation](https://arxiv.org/abs/2612.13049v1)**  
  Authors: Xingyue Wang, Jiun Tian Hoe, Ping Hu, Yap-Peng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13049v1.pdf)  
  Keywords: video diffusion, layout, robotics, video generation, world model, dit  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, film, video synthesis, dit  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, long-form, streaming, film, distillation, interactive, dit, t2v  

### Architecture & Efficiency

*Showing the latest 50 out of 352 papers*

- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, video diffusion, physical, video generation, distillation, frame interpolation, dit  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: physical, video generation, video-to-video, text-driven video, dit  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: multi-view video, physical, dynamics, video generation, world model, distillation, dit  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: trajectory, video generation, world model, autonomous driving, architecture, dit  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, video diffusion, evaluation, diffusion transformer, novel view, efficient, dit  
- **[PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990v1)**  
  Authors: Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16990v1.pdf)  
  Keywords: world model, interactive, video generation, dit  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: diffusion model, trajectory, film, image-to-video, dit  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion transformer, trajectory, camera control, video generation, image-to-video, dit, diffusion model  
- **[Planopolis: From a Single Layout to a Realistic 3D Urban World](https://arxiv.org/abs/2612.16851v1)**  
  Authors: Sangoh Kim, Jinhyeok Choi, Soojong Jeon, Youngjin Shin, Yoonchan Kim, Namwoo Kim, Donghyun Yoon, Yoonjin Yoon, Seungryong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16851v1.pdf)  
  Keywords: layout, video diffusion, dit  
- **[Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction](https://arxiv.org/abs/2612.16728v1)**  
  Authors: Adarsh Kappiyath, Xiatian Zhu, Lu Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16728v1.pdf)  
  Keywords: architecture  

### Audio & Multi-modal

- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: music video, evaluation, sound, distillation  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: diffusion model, video diffusion, sound, novel view, world model, controllable, dit  
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631v1)**  
  Authors: Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15631v1.pdf) | [![GitHub](https://img.shields.io/github/stars/QwenLM/Qwen-SVG?style=social)](https://github.com/QwenLM/Qwen-SVG)  
  Keywords: efficient, sound  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, evaluation, trajectory, dit  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: video diffusion, benchmark, multi-modal, world model, interactive, dit  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: video diffusion, multi-modal, diffusion transformer, dit  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, video generation, talking head, dit  
- **[ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649v1)**  
  Authors: Xintao Pang, Wei Li, Sihan Huang, Ting Qiu, Luyi Han, Yue Sun, Cheng Lu, Aaron Fenster, Chan-Tong Lam, Tao Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05649v1.pdf)  
  Keywords: architecture, sound  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: diffusion model, sound, trajectory, video generation, streaming, acceleration, dit, denoising  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, video diffusion, evaluation, diffusion transformer, text-to-video, video editing, multi-modal, film, dit  

### Controllable Generation

*Showing the latest 50 out of 126 papers*

- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: trajectory, video generation, world model, autonomous driving, architecture, dit  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, multi-view video, evaluation, layout, video generation, world model, controllable, simulation, interactive  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: diffusion model, trajectory, film, image-to-video, dit  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion transformer, trajectory, camera control, video generation, image-to-video, dit, diffusion model  
- **[Planopolis: From a Single Layout to a Realistic 3D Urban World](https://arxiv.org/abs/2612.16851v1)**  
  Authors: Sangoh Kim, Jinhyeok Choi, Soojong Jeon, Youngjin Shin, Yoonchan Kim, Namwoo Kim, Donghyun Yoon, Yoonjin Yoon, Seungryong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16851v1.pdf)  
  Keywords: layout, video diffusion, dit  
- **[Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199v1)**  
  Authors: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16199v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://freemotion-video.github.io)  
  Keywords: identity, camera control, dynamics, trajectory  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: diffusion model, video diffusion, sound, novel view, world model, controllable, dit  
- **[EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation](https://arxiv.org/abs/2612.15791v1)**  
  Authors: Bikram Boote, Ozgur Kara, Junho Kim, James M Rehg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15791v1.pdf)  
  Keywords: video diffusion, video generation, trajectory  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, evaluation, trajectory, dit  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: identity, video diffusion, long video, layout, dynamics, video generation, autoregressive, dit, denoising  

### Human & Character Animation

- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: human motion, evaluation, dit  
- **[Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)**  
  Authors: Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13701v1.pdf)  
  Keywords: evaluation, video generation, world model, body motion, dit  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: identity, video editing, style, avatar, film, dit  
- **[MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011v1)**  
  Authors: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13011v1.pdf)  
  Keywords: trajectory, dynamics, video generation, world model, body motion, dit  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, video generation, talking head, dit  
- **[RoomActor: Metric Human Motion from a Single Photograph and a Sentence](https://arxiv.org/abs/2612.08348v1)**  
  Authors: Jingong Chen, Sanghyeon Jun, Yunhao Cheng, Vikas Dhiman, Peiyu Li, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08348v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/RoomActor)  
  Keywords: benchmark, human motion  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, physical, human motion, video generation, dynamics, physics, physical simulation, image-to-video, i2v, simulation, dit  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: gesture, video diffusion, benchmark, evaluation, trajectory, physical, dynamics, action-conditioned, acceleration, dit, denoising  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, benchmark, video generation, avatar, dit, body motion, denoising  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: video diffusion, trajectory, world model, body motion, dit  

### Image-to-Video Generation

- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: diffusion model, trajectory, film, image-to-video, dit  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion transformer, trajectory, camera control, video generation, image-to-video, dit, diffusion model  
- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: temporal consistency, image-to-video, video generation, i2v  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: diffusion model, video diffusion, distillation, i2v, dit, t2v  
- **[Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464v1)**  
  Authors: Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15464v1.pdf)  
  Keywords: image animation, film, dit  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: identity, evaluation, physical, video generation, i2v, motion control, dit  
- **[FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)**  
  Authors: Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13637v1.pdf)  
  Keywords: benchmark, evaluation, physical, video generation, image-to-video, i2v, temporal consistency  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: diffusion transformer, text-to-video, video editing, layout, video generation, streaming, video-to-video, image-to-video, dit, denoising  
- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531v2)**  
  Authors: Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10531v2.pdf)  
  Keywords: trajectory, physical, video generation, physics, image-to-video, i2v  
- **[Omni2Vec: From Omni-Modal Language Models to Unified Embeddings](https://arxiv.org/abs/2612.09747v1)**  
  Authors: Xuan Lu, Haohang Huang, Qiang Li, Weixiong Lin, Anhao Zhao, Junlong Tong, Yuxuan Zhang, Rui Meng, Xiaoyu Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09747v1.pdf) | [![GitHub](https://img.shields.io/github/stars/EIT-NLP/Omni2Vec?style=social)](https://github.com/EIT-NLP/Omni2Vec)  
  Keywords: distillation, evaluation, i2v  

### Long Video Generation

*Showing the latest 50 out of 108 papers*

- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: temporal consistency, image-to-video, video generation, i2v  
- **[SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation](https://arxiv.org/abs/2612.15740v1)**  
  Authors: Bowen Lin, Zhenghui Guo, Fanjiang Ye, Boyuan Zhang, Sheng Di, Chengming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15740v1.pdf) | [![GitHub](https://img.shields.io/github/stars/linbowen0719-beep/SuBitKV?style=social)](https://github.com/linbowen0719-beep/SuBitKV)  
  Keywords: video generation, dit, autoregressive  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: identity, video diffusion, long video, layout, dynamics, video generation, autoregressive, dit, denoising  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: identity, benchmark, video generation, streaming, interactive, dit  
- **[From Local Scores to Local Laws: Limits and Guarantees of Temporal Locality in Video Diffusion](https://arxiv.org/abs/2612.14941v1)**  
  Authors: Junwei Su, Xingyu Xia, Shan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14941v1.pdf)  
  Keywords: video diffusion, denoising, dit, autoregressive  
- **[DipMem: Hour-Scale Narrative Video Generation via Text-Guided Retrieval of Diversity-Preserving Memory](https://arxiv.org/abs/2612.14514v1)**  
  Authors: Qixin Hu, Youngrae Kim, Hong-En Chen, C. -C. Jay Kuo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14514v1.pdf)  
  Keywords: video diffusion, video generation, autoregressive  
- **[FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)**  
  Authors: Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13637v1.pdf)  
  Keywords: benchmark, evaluation, physical, video generation, image-to-video, i2v, temporal consistency  
- **[Improving Hybrid Attention for Efficient Autoregressive Video Generation](https://arxiv.org/abs/2612.13428v1)**  
  Authors: Liuzhou Zhang, Disen Lan, Harold Haodong Chen, Yuanlei Wang, Jingwen Wu, Kexu Cheng, Zhenhao Zhang, Haoqin Hong, Xinye Li, Harry Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13428v1.pdf)  
  Keywords: efficient, distillation, video generation, autoregressive  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: diffusion transformer, text-to-video, video editing, layout, video generation, streaming, video-to-video, image-to-video, dit, denoising  
- **[Atlas: Autoregressive View Synthesis from Reconstruction to Generation](https://arxiv.org/abs/2612.12474v1)**  
  Authors: Atlas Team, Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12474v1.pdf)  
  Keywords: diffusion model, benchmark, novel view, autoregressive, dit  

### Personalization & Customization

- **[Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199v1)**  
  Authors: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16199v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://freemotion-video.github.io)  
  Keywords: identity, camera control, dynamics, trajectory  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: identity, video diffusion, long video, layout, dynamics, video generation, autoregressive, dit, denoising  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: identity, benchmark, video generation, streaming, interactive, dit  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: identity, evaluation, physical, video generation, i2v, motion control, dit  
- **[DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion](https://arxiv.org/abs/2612.14313v1)**  
  Authors: Jie Qin, Yiming Hao, Jiayi Zhu, Zhongjin Luo, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14313v1.pdf)  
  Keywords: identity, dynamics, video synthesis, motion control, dit  
- **[Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models](https://arxiv.org/abs/2612.14180v1)**  
  Authors: Nima Sedaghat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14180v1.pdf)  
  Keywords: diffusion model, video diffusion, benchmark, trajectory, style, dit  
- **[ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation](https://arxiv.org/abs/2612.13992v1)**  
  Authors: Shweta Bhardwaj, Ankit Khedia, Rachana Yalla, Navaneeth Bodla, Tianyi Zhou, Tom Goldstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13992v1.pdf)  
  Keywords: identity, benchmark, evaluation, physical, video generation, dit  
- **[Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)**  
  Authors: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13678v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://program2video.github.io)  
  Keywords: identity, benchmark, video diffusion, diffusion transformer, layout, video generation, physics, controllable, creative, interactive, dit  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: identity, video editing, style, avatar, film, dit  
- **[Evaluating and Optimizing Scene Constraints in Video Generation](https://arxiv.org/abs/2612.13012v1)**  
  Authors: Wenhao Che, Bolun Chu, Haolang Lu, Guoshun Nan, Junning Liu, Yuanlong Yu, Jialin Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13012v1.pdf)  
  Keywords: identity, benchmark, evaluation, text-to-video, dynamics, video generation, dit  

### Physical Understanding

*Showing the latest 50 out of 136 papers*

- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, video diffusion, physical, video generation, distillation, frame interpolation, dit  
- **[MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342v1)**  
  Authors: Guangzhao He, Linyi Jin, Pratul P. Srinivasan, Hadar Averbuch-Elor, Wei-Chiu Ma, George Kopanas, Noah Snavely, Aleksander Holynski, Jonathan T. Barron, Philipp Henzler, Dor Verbin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17342v1.pdf)  
  Keywords: benchmark, physical  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: physical, video generation, video-to-video, text-driven video, dit  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: multi-view video, physical, dynamics, video generation, world model, distillation, dit  
- **[Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences](https://arxiv.org/abs/2612.16259v1)**  
  Authors: Haoyuan Xia, Hui Li, Chunyu Li, Chaoyang Zhang, Hongyan Xiang, Baoyou Chen, Dong Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16259v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fudan-generative-vision/EmoPref?style=social)](https://github.com/fudan-generative-vision/EmoPref)  
  Keywords: evaluation, dynamics, video generation, dit  
- **[Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199v1)**  
  Authors: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16199v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://freemotion-video.github.io)  
  Keywords: identity, camera control, dynamics, trajectory  
- **[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v2)**  
  Authors: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15208v2.pdf)  
  Keywords: benchmark, physical, dynamics, video generation, simulation, dit  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: identity, video diffusion, long video, layout, dynamics, video generation, autoregressive, dit, denoising  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: identity, evaluation, physical, video generation, i2v, motion control, dit  
- **[Latent Motion Alignment for Video Diffusion](https://arxiv.org/abs/2612.14631v1)**  
  Authors: Nick Stracke, Kolja Bauer, Björn Ommer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14631v1.pdf)  
  Keywords: video diffusion, dynamics, diffusion model  

### Surveys & Benchmarks

*Showing the latest 50 out of 232 papers*

- **[MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342v1)**  
  Authors: Guangzhao He, Linyi Jin, Pratul P. Srinivasan, Hadar Averbuch-Elor, Wei-Chiu Ma, George Kopanas, Noah Snavely, Aleksander Holynski, Jonathan T. Barron, Philipp Henzler, Dor Verbin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17342v1.pdf)  
  Keywords: benchmark, physical  
- **[Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators](https://arxiv.org/abs/2612.17285v1)**  
  Authors: Qianqi Yan, Jinru Han, Kaizhi Zheng, Yuhang Gan, Xin Eric Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17285v1.pdf)  
  Keywords: benchmark  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, multi-view video, evaluation, layout, video generation, world model, controllable, simulation, interactive  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, video diffusion, evaluation, diffusion transformer, novel view, efficient, dit  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion transformer, trajectory, camera control, video generation, image-to-video, dit, diffusion model  
- **[Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424v1)**  
  Authors: Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16424v1.pdf)  
  Keywords: human motion, evaluation, dit  
- **[Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences](https://arxiv.org/abs/2612.16259v1)**  
  Authors: Haoyuan Xia, Hui Li, Chunyu Li, Chaoyang Zhang, Hongyan Xiang, Baoyou Chen, Dong Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16259v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fudan-generative-vision/EmoPref?style=social)](https://github.com/fudan-generative-vision/EmoPref)  
  Keywords: evaluation, dynamics, video generation, dit  
- **[AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135v1)**  
  Authors: Sichen Zhu, Leslie Famularo, Andrea Fanelli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16135v1.pdf)  
  Keywords: music video, evaluation, sound, distillation  
- **[Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258v1)**  
  Authors: Yifang Pan, Rishabh Dabral, Karan Singh, Christian Theobalt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15258v1.pdf)  
  Keywords: speech-driven, evaluation, trajectory, dit  
- **[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v2)**  
  Authors: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15208v2.pdf)  
  Keywords: benchmark, physical, dynamics, video generation, simulation, dit  

### Text-to-Video Generation

- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: physical, video generation, video-to-video, text-driven video, dit  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: diffusion model, video diffusion, distillation, i2v, dit, t2v  
- **[Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration](https://arxiv.org/abs/2612.14816v1)**  
  Authors: Yifeng Luo, Dacheng Wen, Yingnan Cong, Liang Lan, Yupeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14816v1.pdf)  
  Keywords: benchmark, dit, text-to-video, t2v  
- **[Rig Attention: Training-Free Multi-Camera Video Generation](https://arxiv.org/abs/2612.14551v1)**  
  Authors: Or Greenberg, Michael Green, Eran Kishon, Dan Levi, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14551v1.pdf)  
  Keywords: diffusion model, video diffusion, text-to-video, video generation, dit  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: diffusion transformer, text-to-video, video editing, layout, video generation, streaming, video-to-video, image-to-video, dit, denoising  
- **[Evaluating and Optimizing Scene Constraints in Video Generation](https://arxiv.org/abs/2612.13012v1)**  
  Authors: Wenhao Che, Bolun Chu, Haolang Lu, Guoshun Nan, Junning Liu, Yuanlong Yu, Jialin Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13012v1.pdf)  
  Keywords: identity, benchmark, evaluation, text-to-video, dynamics, video generation, dit  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, long-form, streaming, film, distillation, interactive, dit, t2v  
- **[Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation](https://arxiv.org/abs/2612.10879v1)**  
  Authors: Yijing Cui, Conglang Zhang, Zihao Yang, Zhanpeng Ouyang, Zhiyu Shen, Kaicheng Zhang, Yanqi Bao, Weiqiang Ren, Qian Zhang, Zhen Dong, Zhengqing Chen, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10879v1.pdf)  
  Keywords: efficient, video generation, text-to-video, distillation  
- **[Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182v1)**  
  Authors: Dongze Wu, Litong Liu, Hongyu Xue, Jing Qi, Xuanzhou Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10182v1.pdf)  
  Keywords: diffusion model, video diffusion, text-to-video, temporal consistency, dit, denoising  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: video diffusion, long video, evaluation, diffusion transformer, text-to-video, video generation, image-to-video, dit  

### Video Editing

- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: physical, video generation, video-to-video, text-driven video, dit  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: video-to-video, medical, efficient, education  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: diffusion transformer, text-to-video, video editing, layout, video generation, streaming, video-to-video, image-to-video, dit, denoising  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: identity, video editing, style, avatar, film, dit  
- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: physical, video editing, dit  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: video diffusion, evaluation, video editing, trajectory, video synthesis, dit, diffusion model  
- **[CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt](https://arxiv.org/abs/2612.09374v1)**  
  Authors: Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09374v1.pdf)  
  Keywords: trajectory, camera control, video generation, video-to-video, dit  
- **[AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199v1)**  
  Authors: Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08199v1.pdf)  
  Keywords: benchmark, evaluation, video editing, video generation, controllable, dit, denoising  
- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: video editing, video generation, efficient, acceleration, dit, denoising  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, video diffusion, evaluation, diffusion transformer, text-to-video, video editing, multi-modal, film, dit  

### Video Inpainting & Completion

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: benchmark, video prediction, simulation, dynamics, video generation, world model, temporal consistency, dit  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: efficient, dynamics, video generation, video prediction  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v2)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v2.pdf)  
  Keywords: video prediction, physical, video generation, world model, dit  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: long video, latent video, video prediction, diffusion transformer, video generation  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: benchmark, evaluation, trajectory, video prediction, video generation, efficient, distillation, denoising  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: benchmark, video prediction, physical, simulation, dit  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, evaluation, video prediction  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 79 papers*

- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, video diffusion, physical, video generation, distillation, frame interpolation, dit  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: identity, video diffusion, long video, layout, dynamics, video generation, autoregressive, dit, denoising  
- **[From Local Scores to Local Laws: Limits and Guarantees of Temporal Locality in Video Diffusion](https://arxiv.org/abs/2612.14941v1)**  
  Authors: Junwei Su, Xingyu Xia, Shan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14941v1.pdf)  
  Keywords: video diffusion, denoising, dit, autoregressive  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: diffusion transformer, text-to-video, video editing, layout, video generation, streaming, video-to-video, image-to-video, dit, denoising  
- **[JanusWorld: Your World Generator is Also a World Memorizer](https://arxiv.org/abs/2612.13205v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Shengbin Guo, Shaofeng Zhang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13205v1.pdf)  
  Keywords: video diffusion, diffusion transformer, denoising, world model, dit  
- **[Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers](https://arxiv.org/abs/2612.13017v1)**  
  Authors: Jingru Li, Zhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13017v1.pdf)  
  Keywords: video diffusion, trajectory, diffusion transformer, denoising, dit  
- **[StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation](https://arxiv.org/abs/2612.12344v1)**  
  Authors: Qirui Chen, Lunjie Zhu, Yumeng Zhang, Jun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12344v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion transformer, video generation, acceleration, dit, denoising  
- **[Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning](https://arxiv.org/abs/2612.12018v1)**  
  Authors: Lin Zhao, Xinru Jiang, Zhengang Li, Hyeonho Jeong, Hongwu Peng, Haoran You, Ohiremen Dibua, Yan Kang, Xue Lin, Yifan Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12018v1.pdf)  
  Keywords: layout, video generation, streaming, dit, denoising  
- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: trajectory, physical, dynamics, video generation, physics, world model, efficient, denoising  
- **[Coarse-to-Sparse Diffusion for Efficient Image and Video Generation](https://arxiv.org/abs/2612.10446v1)**  
  Authors: Howard Xiao, Weiwei Wu, Gordon Wetzstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10446v1.pdf)  
  Keywords: diffusion model, diffusion transformer, video generation, efficient, distillation, denoising  

### World Models & Simulation

*Showing the latest 50 out of 141 papers*

- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: multi-view video, physical, dynamics, video generation, world model, distillation, dit  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: trajectory, video generation, world model, autonomous driving, architecture, dit  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, multi-view video, evaluation, layout, video generation, world model, controllable, simulation, interactive  
- **[PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990v1)**  
  Authors: Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16990v1.pdf)  
  Keywords: world model, interactive, video generation, dit  
- **[CultureSim: Diverse Cultural Visual Generation via Perspective Simulation](https://arxiv.org/abs/2612.16032v1)**  
  Authors: Tianci Wu, Xiaolin Chen, Jinxin Guo, Han Liu, Yinwei Wei, Huaiwen Zhang, Mong-Li Lee, Wynne Hsu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16032v1.pdf)  
  Keywords: simulation, video generation, dit  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: diffusion model, video diffusion, sound, novel view, world model, controllable, dit  
- **[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v2)**  
  Authors: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15208v2.pdf)  
  Keywords: benchmark, physical, dynamics, video generation, simulation, dit  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: identity, benchmark, video generation, streaming, interactive, dit  
- **[RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021v1)**  
  Authors: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14021v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://allenai.github.io/RobotDLSS)  
  Keywords: robotics, simulation, evaluation, dit  
- **[Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)**  
  Authors: Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13701v1.pdf)  
  Keywords: evaluation, video generation, world model, body motion, dit  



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
