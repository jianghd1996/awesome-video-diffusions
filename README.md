# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-11-29 05:41:19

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

- [3D-aware Video Generation](#3d-aware-video-generation) (16 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (42 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (356 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (13 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (133 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (17 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (33 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (123 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (64 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (124 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (235 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (58 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (20 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (10 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (98 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (134 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: physical, long video, controllable, camera control, world model, interactive, video generation, novel view  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: 3d consistent, dit, benchmark  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: multi-view video, controllable, diffusion transformer, dit, video diffusion, video generation  
- **[VG3R: Video Generation Model for Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2611.28520v2)**  
  Authors: Jingong Chen, Qingwen Zhang, Linlian Jiang, Xinxin Zuo, Yang Wang, Chulwoo Pack, Kyle Gao, Patric Jensfelt, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28520v2.pdf) | [![GitHub](https://img.shields.io/github/stars/KTH-RPL/VG3R?style=social)](https://github.com/KTH-RPL/VG3R)  
  Keywords: novel view, video generation, denoising  
- **[OffBeat: Multicoset Sampling for 4D Capture Beyond the Camera Frame Rate](https://arxiv.org/abs/2611.26347v1)**  
  Authors: Chi-Wei Lee, An-Kai Chen, Cheng-Han Chiang, Yi-Chun Chang, Po-Chih Kuo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26347v1.pdf)  
  Keywords: frame interpolation, video diffusion, novel view  
- **[VideoRNG: Relightable Neural Gaussians from Generative Video Models](https://arxiv.org/abs/2611.25338v1)**  
  Authors: Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Ravi Ramamoorthi, Zahra Montazeri, Miloš Hašan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25338v1.pdf)  
  Keywords: video diffusion, interactive, novel view, physical  
- **[WaveView: The Novel View Is in the Noise](https://arxiv.org/abs/2611.23994v1)**  
  Authors: Kaiwen Wang, Jan-Hendrik Pauls, Yinzhe Shen, Frank Bieder, Christoph Stiller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23994v1.pdf)  
  Keywords: benchmark, diffusion model, architecture, layout, video diffusion, novel view  
- **[SE-Mem: Semantic-Episodic Memory for Scene-Consistent Generative View Synthesis](https://arxiv.org/abs/2611.00658v1)**  
  Authors: Changsong Lei, Yihan Li, Yu-Hui Wen, Huankun Sheng, Ming Li, Yeying Fan, Minnan Luo, Yong-Jin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.00658v1.pdf)  
  Keywords: benchmark, evaluation, dit, interactive, novel view  
- **[Aligning Misaligned Benchmarks for Single-View Novel View Synthesis](https://arxiv.org/abs/2610.38349v1)**  
  Authors: Yang-Che Tseng, Erqun Dong, Jeong-gi Kwak, Gopal Sharma, Shakiba Kheradmand, Stephan Garbin, Hossam Isack, Kwang Moo Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.38349v1.pdf)  
  Keywords: dit, novel view, benchmark, evaluation  
- **[GroundControl: Satellite-Conditioned Multi-View Diffusion for Reconstruction-Free Novel View Synthesis](https://arxiv.org/abs/2610.37545v1)**  
  Authors: Akshay Krishnan, Matias Turkulainen, Jamie Wynn, Zawar Qureshi, Mohamed Sayed, Guillermo Garcia-Hernando, Sara Vicente, James Hays, Michael Firman, Daniyar Turmukhambetov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37545v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://nianticspatial.github.io/groundcontrol)  
  Keywords: diffusion model, dit, layout, video diffusion, novel view  

### Applications

- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: physical, robotics, benchmark, evaluation, world model, video generation  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: efficient, robotics, autoregressive, video generation, acceleration  
- **[One Take, Many Cameras: Audio-Grounded Shot Synthesis for Dialogue Re-Cinematography](https://arxiv.org/abs/2611.33147v1)**  
  Authors: Anthony Chen, Naomi Ken Korem, Matan Ben-Yosef, Tavi Halperin, Urska Jelercic, Ofir Bibi, Daniel Cohen-Or, Or Patashnik, Maneesh Agrawala  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33147v1.pdf)  
  Keywords: diffusion model, dit, film, benchmark  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: frame interpolation, benchmark, diffusion model, dit, video diffusion, film  
- **[Contact Geometry for Generative Models: An Unbalanced Optimal Transport Formulation](https://arxiv.org/abs/2611.32547v1)**  
  Authors: Andrea Testa, Søren Hauberg, Andras Gabor Kupcsik, Tamim Asfour, Leonel Rozo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32547v1.pdf)  
  Keywords: dynamics, video generation, medical, robotics  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: robotics, benchmark, diffusion model, architecture, autonomous driving, camera control, dit, world model, image-to-video, video diffusion, video generation, action-conditioned  
- **[AdProducer: Towards Agentic Advertising Video Generation](https://arxiv.org/abs/2611.31466v1)**  
  Authors: Kunyang Li, Chaoyang Wang, Mubarak Shah, Yuzhang Shang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31466v1.pdf)  
  Keywords: advertising, evaluation, creative, dit, video generation  
- **[CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613v2)**  
  Authors: Junyan Lin, Jianqi Ma, Shujie Duan, Hanxin Zhu, Zhihao Hu, Jinming Liu, Shuai Li, Jun Zhang, Xin Jin, Chang Wen Chen, Weidong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30613v2.pdf)  
  Keywords: film, benchmark, video generation, autoregressive, layout, interactive  
- **[TesseraFlow: Scalable Video Diffusion for Dynamic Medical Imaging Inverse Problems](https://arxiv.org/abs/2611.29099v1)**  
  Authors: Atakan Topcu, Mohammadhossein Momeni, Alfredo De Goyeneche, Michael Lustig  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29099v1.pdf)  
  Keywords: medical, video diffusion, latent video, evaluation  
- **[XShot: Cross-Shot Video Object Insertion from a Reference Video](https://arxiv.org/abs/2611.28942v1)**  
  Authors: Bangxun Tang, Chen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28942v1.pdf)  
  Keywords: video diffusion, film, diffusion transformer, dit  

### Architecture & Efficiency

*Showing the latest 50 out of 356 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: streaming, diffusion model, dynamics, camera control, dit, layout, video diffusion, video generation, trajectory  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: efficient, image-to-video, dit, temporal consistency, video editing, i2v, denoising  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: physical, streaming, motion control, autoregressive, dynamics, controllable, avatar, dit, distillation, video diffusion  
- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1)**  
  Authors: Jiachen An, Sijie Zhao, Le Li, Hongyu Liu, Zhiyuan Li, Tianyu Yang, Xiaoyu Kong, Xunliang Cai, Yong Zhang, Chi-Man Pun, Xiaoming Wei, Xiaodong Cun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34912v1.pdf)  
  Keywords: efficient, streaming, diffusion model, dit, distillation, video diffusion, interactive, acceleration  
- **[Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813v1)**  
  Authors: Dezhi Luo, Fengyuan Yu, Haotian Zhang, Zehong Zhao, Ran Ji, Siyuan An, Huayi Qin, Qingying Gao, Zhongang Cai, Lei Yang, Ziqi Huang, Ruisi Wang, Maijunxian Wang, Hokin Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34813v1.pdf)  
  Keywords: video generation, dit, denoising  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: efficient, physical, physics, streaming, video generation, dynamics, controllable, world model, interactive  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: physics, sound, dit, layout, video generation  
- **[ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457v1)**  
  Authors: Zhenchen Tang, Haolin Lu, Songlin Yang, Xiaotong Zhao, Ran Zhang, Bo Peng, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao, Jing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34457v1.pdf)  
  Keywords: benchmark, evaluation, dit, layout, video generation  
- **[Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435v1)**  
  Authors: Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang, Haodong Li, Tingyang Xiao, Wenhao Hu, Zhizhong Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34435v1.pdf)  
  Keywords: physical, evaluation, dit, world model, layout, action-conditioned  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: physical, dit, world model, video prediction, video generation  

### Audio & Multi-modal

- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: physics, sound, dit, layout, video generation  
- **[StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation](https://arxiv.org/abs/2611.28902v1)**  
  Authors: Xinglong Xu, Yuxia Zhu, Siyuan Li, Lixu Tian, Xiaofei Zhao, Yuxin Liu, Caijun Jia, Jintao Chen, Bihui Yu, Alden Cai, Asher Qin, Jingxuan Wei, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28902v1.pdf)  
  Keywords: dit, film, benchmark, sound  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: benchmark, streaming, diffusion model, avatar, audio-driven, distillation, video diffusion, interactive, denoising, simulation  
- **[Découpage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation](https://arxiv.org/abs/2611.18866v1)**  
  Authors: Yifan Wang, Hao Ouyang, Qiuyu Wang, Yihao Meng, Wen Wang, Zeyue Tian, Yichong Lu, Hanlin Wang, Qingyan Bai, Zichen Liu, Yujun Shen, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18866v1.pdf)  
  Keywords: benchmark, sound, diffusion model, long-form, dynamics, dit, video diffusion, video generation  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: evaluation, avatar, temporal consistency, distillation, video generation, audio-driven  
- **[A General Concept-based Decomposition for Vision-Language Embeddings](https://arxiv.org/abs/2611.15195v1)**  
  Authors: Simone Alberto Peirone, Ortal Senouf, Francesca Pistilli, Giuseppe Averta, Pascal Frossard  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.15195v1.pdf)  
  Keywords: benchmark, multi-modal, concept  
- **[CAST-Bench: Tracing Every Sound to Its Source in Multi-Shot Audio-Video Generation](https://arxiv.org/abs/2611.05422v1)**  
  Authors: Yucong Liu, Qi Tian, Shuyuan Tu, Kaihang Pan, Weijie Kong, Chao Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05422v1.pdf) | [![GitHub](https://img.shields.io/github/stars/yucong-liu/CAST-Bench-public?style=social)](https://github.com/yucong-liu/CAST-Bench-public)  
  Keywords: benchmark, sound, evaluation, identity, video generation  
- **[VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation](https://arxiv.org/abs/2610.35864v2)**  
  Authors: Muxi Diao, Wenbin Xu, Lele Yang, Xuyang Ma, Yuzhe Chen, Jiankang Chen, Kaiyu Jiang, Changyi Liu, Haoyu Zhang, Hongyi Fu, Jianxiong Wang, Tianke Zhang, Haonan Fan, Yingxin Li, Bingyi Li, Xu Wang, Xuanyu Zheng, Bin Wen, Tingting Gao, Han Li, Wentao Zhang, Weiran Xu, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.35864v2.pdf)  
  Keywords: video generation, benchmark, evaluation, sound  
- **[HobbyLM: A Sparse Mixture-of-Experts Model Family on a Hobby Budget](https://arxiv.org/abs/2610.34582v1)**  
  Authors: Harish Santhanalakshmi Ganesan, Hariharan M. S., Prabhurajhan R  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.34582v1.pdf)  
  Keywords: benchmark, architecture, diffusion transformer, sound  
- **[AudioLift: Audio-Driven Single Image to Full-Head Gaussian Avatar via Multi-view Video Generation](https://arxiv.org/abs/2610.31747v1)**  
  Authors: Zhuoyuan Jiang, Weijie Lyu, Xiaoyuan Wang, Tiancheng Shen, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.31747v1.pdf)  
  Keywords: video generation, avatar, multi-view video, audio-driven  

### Controllable Generation

*Showing the latest 50 out of 133 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: streaming, diffusion model, dynamics, camera control, dit, layout, video diffusion, video generation, trajectory  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: physical, streaming, motion control, autoregressive, dynamics, controllable, avatar, dit, distillation, video diffusion  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: efficient, physical, physics, streaming, video generation, dynamics, controllable, world model, interactive  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: physics, sound, dit, layout, video generation  
- **[ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457v1)**  
  Authors: Zhenchen Tang, Haolin Lu, Songlin Yang, Xiaotong Zhao, Ran Zhang, Bo Peng, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao, Jing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34457v1.pdf)  
  Keywords: benchmark, evaluation, dit, layout, video generation  
- **[Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435v1)**  
  Authors: Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang, Haodong Li, Tingyang Xiao, Wenhao Hu, Zhizhong Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34435v1.pdf)  
  Keywords: physical, evaluation, dit, world model, layout, action-conditioned  
- **[VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation](https://arxiv.org/abs/2611.34237v1)**  
  Authors: Xuanyu Zheng, Luoyuan Zhang, Yancheng Long, Haoyang Xu, Muxi Diao, Yuzhe Chen, Kaiyu Jiang, Bin Wen, Tingting Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34237v1.pdf)  
  Keywords: video generation, dit, trajectory  
- **[WorldBridge: Bridging Scattered Views for Coherent 3D World Generation](https://arxiv.org/abs/2611.34079v1)**  
  Authors: Weilong Yan, Jingyu Hu, Hongli Xu, Yifan Zhan, Beibei Lin, Anbang Wang, Qinqian Lei, Jingwei Huang, Robby T. Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://davidyan2001.github.io/WorldBridge)  
  Keywords: controllable, benchmark, trajectory  
- **[SPARC: Geometry-Guided Attention Pruning for Long-Horizon Camera-Controlled Video Generation](https://arxiv.org/abs/2611.34064v1)**  
  Authors: Zesong Yang, Weikai Chen, Liyuan Cui, Yuan Li, Jiaxin Huang, Lutao Jiang, Runze Zhang, Yingda Yin, Xiaoyang Huang, Kai Yan, Keyang Luo, Xin Wang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34064v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zju3dv.github.io/SPARC)  
  Keywords: camera control, dit, diffusion transformer, distillation, video diffusion, video generation  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: benchmark, video synthesis, streaming, architecture, evaluation, distillation, interactive, trajectory, acceleration  

### Human & Character Animation

- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: physical, streaming, motion control, autoregressive, dynamics, controllable, avatar, dit, distillation, video diffusion  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, dit, image-to-video  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: benchmark, streaming, diffusion model, avatar, audio-driven, distillation, video diffusion, interactive, denoising, simulation  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: benchmark, gesture, evaluation, avatar, education, video generation  
- **[MAVE: Reconstructing Editable 3D Blockouts from Film Shots](https://arxiv.org/abs/2611.22464v2)**  
  Authors: Yifan Chang, Jian Yang, Jiangnan Shao, Xiaofeng Wang, Zhaoxin Fan, Renjing Xu, Ming Lu, Xingang Wang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22464v2.pdf) | [![GitHub](https://img.shields.io/github/stars/yfChang-cv/MAVE?style=social)](https://github.com/yfChang-cv/MAVE)  
  Keywords: film, benchmark, human motion, dit, layout, video generation  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: evaluation, avatar, temporal consistency, distillation, video generation, audio-driven  
- **[Few-Step Streaming Video Generation via Condition Shifting](https://arxiv.org/abs/2611.14033v1)**  
  Authors: Deyuan Liu, Jungang Li, Kaiwen Zheng, Kai Jiang, Jintao Chen, Yaole Wang, Ming Lin, Tao Lin, Jianfei Chen, Jun Zhu, Jintao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.14033v1.pdf)  
  Keywords: streaming, evaluation, dit, avatar, distillation, video generation  
- **[Emo-LiveSync: Real-Time Universal Lip Synchronization with Explicit Emotion Control](https://arxiv.org/abs/2611.09074v1)**  
  Authors: Sangjoon Yu, Seungeun Lee, JoonHeyok Shin, Ji-Su Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.09074v1.pdf)  
  Keywords: efficient, film, motion control, avatar, video generation  
- **[EgoGeneralist: Unifying Egocentric Action-Video Tasks through Video-Native Modeling](https://arxiv.org/abs/2611.08477v3)**  
  Authors: Yanlin Jin, Bowen Yang, Cheng Zhang, Yifan Yang, Zhe Li, Jianfei Cai, Kai Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.08477v3.pdf)  
  Keywords: human motion, dynamics, dit, action-conditioned, video generation  
- **[EmoReward: Self-Evolving Reward Calibration for Emotional Video Generation RL](https://arxiv.org/abs/2611.06518v2)**  
  Authors: Mingzhe Zheng, Yue Wu, Jing Tan, Chang Zou, Dengyang Jiang, Zeyue Tian, Xuanhua He, Ryan Xu, Yunyang Ge, Sihui Ji, Yunlong Lin, Kaihang Pan, Hongru Yan, Sixiang Chen, Dianyi Wang, Julian Zhang, Weijie Kong, Changlin Li, Lanqing Guo, Zhao Zhong, Qifeng Chen, Harry Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.06518v2.pdf)  
  Keywords: body motion, video generation, evaluation  

### Image-to-Video Generation

- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: efficient, image-to-video, dit, temporal consistency, video editing, i2v, denoising  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: video generation, benchmark, image-to-video, text-to-video  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, dit, image-to-video  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: robotics, benchmark, diffusion model, architecture, autonomous driving, camera control, dit, world model, image-to-video, video diffusion, video generation, action-conditioned  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: physical, benchmark, text-to-video, evaluation, dynamics, dit, world model, image-to-video, video generation  
- **[What One Sample Cannot See: Why Fewer Denoising Steps Can Score Higher on Physics Benchmarks](https://arxiv.org/abs/2611.25632v1)**  
  Authors: Yutao Li, Chen Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25632v1.pdf)  
  Keywords: physical, benchmark, physics, dit, world model, image-to-video, denoising  
- **[Physical Laws without Physics Loss? Probing Learned Dynamics in Video World Models through Forced Response](https://arxiv.org/abs/2611.25626v1)**  
  Authors: Yutao Li, Chen Wang, Wangmeng Zuo, Hui Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25626v1.pdf)  
  Keywords: physical, physics, dynamics, dit, world model, image-to-video  
- **[SceneTether: Activity-Gated Value Anchoring for Long-Horizon Autoregressive Image Animation](https://arxiv.org/abs/2611.28134v1)**  
  Authors: Matiur Rahman Minar, Seunghun Oh, Ganghyeon Jeong, Unsang Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28134v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minar09.github.io/scenetether)  
  Keywords: autoregressive, image animation, evaluation, denoising  
- **[HandWorldBench: A Unified Benchmark for Hand-Centric World Models](https://arxiv.org/abs/2611.24731v2)**  
  Authors: Zhaolu Wang, Jiacheng Xu, Lihong Wang, Shuqing Wang, Jianjie Fang, Ziyou Wang, Xvyuan Liu, Rongze Tang, Yiding Ma, Xin Zhang, Jiawei Chen, Wei Wu, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24731v2.pdf)  
  Keywords: physical, benchmark, evaluation, world model, image-to-video  
- **[Every Query Routes Itself: Accelerating Video Diffusion Transformers with Per-Query Routed Sparse Attention](https://arxiv.org/abs/2611.24479v1)**  
  Authors: Zhen Huang, Shuwei Li, Ruizhe Yao, Xinrui Chen, Danyi Liu, Haoyuan Liang, Zhiyu Ye, Qiuyan Sun, Bingwei Chen, Yiyuan Li, Xu Zhou, Haohuan Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24479v1.pdf)  
  Keywords: text-to-video, t2v, diffusion transformer, image-to-video, video diffusion, denoising  

### Long Video Generation

*Showing the latest 50 out of 123 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: streaming, diffusion model, dynamics, camera control, dit, layout, video diffusion, video generation, trajectory  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: efficient, image-to-video, dit, temporal consistency, video editing, i2v, denoising  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: physical, streaming, motion control, autoregressive, dynamics, controllable, avatar, dit, distillation, video diffusion  
- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1)**  
  Authors: Jiachen An, Sijie Zhao, Le Li, Hongyu Liu, Zhiyuan Li, Tianyu Yang, Xiaoyu Kong, Xunliang Cai, Yong Zhang, Chi-Man Pun, Xiaoming Wei, Xiaodong Cun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34912v1.pdf)  
  Keywords: efficient, streaming, diffusion model, dit, distillation, video diffusion, interactive, acceleration  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: benchmark, long video, video generation, autoregressive, identity, interactive  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: efficient, physical, physics, streaming, video generation, dynamics, controllable, world model, interactive  
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: video generation, benchmark, long video, identity  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: benchmark, video synthesis, streaming, architecture, evaluation, distillation, interactive, trajectory, acceleration  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: latent video, long video, diffusion transformer, video prediction, video generation  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: efficient, robotics, autoregressive, video generation, acceleration  

### Personalization & Customization

*Showing the latest 50 out of 64 papers*

- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: benchmark, long video, video generation, autoregressive, identity, interactive  
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: video generation, benchmark, long video, identity  
- **[On-Policy Codec Distillation for Efficient All-in-One Video Generation](https://arxiv.org/abs/2611.31184v1)**  
  Authors: Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31184v1.pdf)  
  Keywords: efficient, diffusion model, dit, identity, distillation, video diffusion, video generation, denoising  
- **[Diffutoon-2: Toon Shading with Video Diffusion Models](https://arxiv.org/abs/2611.30945v1)**  
  Authors: Yuze Sun, Zhongjie Duan, Yingda Chen, Jingjing Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30945v1.pdf)  
  Keywords: style, diffusion model, evaluation, dit, video diffusion, denoising  
- **[MSBench: Benchmarking Script-Controlled Multi-Shot Text-to-Video Generation](https://arxiv.org/abs/2611.29417v1)**  
  Authors: Tao Huang, ZiHao Liang, Junhao Liu, Junzhe Li, Yuancheng Wei, Sifan Zuo, Beiming Yu, Taojin Liu, Zhuoyang Li, Bing Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29417v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://totalhuang.github.io/MSBench-page)  
  Keywords: style, benchmark, text-to-video, evaluation, controllable, t2v, video generation  
- **[MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake](https://arxiv.org/abs/2611.31301v2)**  
  Authors: Shaina Raza, Mohamed Hafez, Ahmed Y. Radwan, Khalid Elgazzar, Kathryn Hume  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31301v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vectorinstitute.github.io/mozaic)  
  Keywords: video diffusion, benchmark, identity  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: robotics, layout, identity, video-to-video, video generation, trajectory  
- **[Refrain: Learning Multi-Shot Consistency from Inconsistent References for A$^2$O Video Generation](https://arxiv.org/abs/2611.27806v1)**  
  Authors: Hongru Yan, Yue Wu, Jian-Wei Zhang, Liangbin Xie, Mingzhe Zheng, Shenghua Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27806v1.pdf)  
  Keywords: video generation, dit, style, evaluation  
- **[MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation](https://arxiv.org/abs/2611.26164v1)**  
  Authors: Wei Li, Yiheng Zhang, Zhaofan Qiu, Ting Yao, Xiaoyan Sun, Tao Mei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26164v1.pdf)  
  Keywords: benchmark, diffusion model, dit, identity, video diffusion, video generation  
- **[TrajCal: Trajectory-Calibrated Time Schedules for Few-Step Flow Sampling](https://arxiv.org/abs/2611.25847v1)**  
  Authors: Junchi Zhang, Zihan Gu, Jiangcan Jia, Lulu Zhao, Wenbo Su, Hua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25847v1.pdf)  
  Keywords: style, flow matching, evaluation, video generation, trajectory  

### Physical Understanding

*Showing the latest 50 out of 124 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: streaming, diffusion model, dynamics, camera control, dit, layout, video diffusion, video generation, trajectory  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: physical, streaming, motion control, autoregressive, dynamics, controllable, avatar, dit, distillation, video diffusion  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: efficient, physical, physics, streaming, video generation, dynamics, controllable, world model, interactive  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: physics, sound, dit, layout, video generation  
- **[Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435v1)**  
  Authors: Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang, Haodong Li, Tingyang Xiao, Wenhao Hu, Zhizhong Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34435v1.pdf)  
  Keywords: physical, evaluation, dit, world model, layout, action-conditioned  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: physical, dit, world model, video prediction, video generation  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: physical, robotics, benchmark, evaluation, world model, video generation  
- **[Asset4D-Bench: Benchmarking Coding Agents for Editable 3D and 4D Reconstruction](https://arxiv.org/abs/2611.33728v1)**  
  Authors: Chengyi Sun, Deyuan Liu, Lei Zhao, Jungang Li, Qi Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33728v1.pdf)  
  Keywords: dynamics, dit, benchmark, trajectory  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: physical, long video, controllable, camera control, world model, interactive, video generation, novel view  
- **[DreamTour: Layout Steering for Training-Free World Exploration](https://arxiv.org/abs/2611.33378v1)**  
  Authors: Srikumar Sastry, Meher Gitika Karumuri, Chenqi Li, Sarosij Bose, Mellon Zhang, Allen Tu, Ziyang Long, Yen-Liang Lin, Alexander Schwing, Nathan Jacobs  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33378v1.pdf)  
  Keywords: autoregressive, dynamics, camera control, layout, world model, video diffusion, trajectory, denoising  

### Surveys & Benchmarks

*Showing the latest 50 out of 235 papers*

- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: benchmark, long video, video generation, autoregressive, identity, interactive  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: video generation, benchmark, image-to-video, text-to-video  
- **[SceneDesigner++: A Unified 9-DoF Pose Control Framework for T2I and T2V Generation](https://arxiv.org/abs/2611.34461v1)**  
  Authors: Xincheng Shuai, Zhenyuan Qin, Henghui Ding, Dacheng Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34461v1.pdf)  
  Keywords: t2v, benchmark, text-to-video  
- **[ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457v1)**  
  Authors: Zhenchen Tang, Haolin Lu, Songlin Yang, Xiaotong Zhao, Ran Zhang, Bo Peng, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao, Jing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34457v1.pdf)  
  Keywords: benchmark, evaluation, dit, layout, video generation  
- **[Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435v1)**  
  Authors: Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang, Haodong Li, Tingyang Xiao, Wenhao Hu, Zhizhong Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34435v1.pdf)  
  Keywords: physical, evaluation, dit, world model, layout, action-conditioned  
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: video generation, benchmark, long video, identity  
- **[TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration](https://arxiv.org/abs/2611.34261v1)**  
  Authors: Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34261v1.pdf)  
  Keywords: diffusion model, evaluation, video generation, denoising, acceleration  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: physical, robotics, benchmark, evaluation, world model, video generation  
- **[WorldBridge: Bridging Scattered Views for Coherent 3D World Generation](https://arxiv.org/abs/2611.34079v1)**  
  Authors: Weilong Yan, Jingyu Hu, Hongli Xu, Yifan Zhan, Beibei Lin, Anbang Wang, Qinqian Lei, Jingwei Huang, Robby T. Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://davidyan2001.github.io/WorldBridge)  
  Keywords: controllable, benchmark, trajectory  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: benchmark, video synthesis, streaming, architecture, evaluation, distillation, interactive, trajectory, acceleration  

### Text-to-Video Generation

*Showing the latest 50 out of 58 papers*

- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: video generation, benchmark, image-to-video, text-to-video  
- **[SceneDesigner++: A Unified 9-DoF Pose Control Framework for T2I and T2V Generation](https://arxiv.org/abs/2611.34461v1)**  
  Authors: Xincheng Shuai, Zhenyuan Qin, Henghui Ding, Dacheng Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34461v1.pdf)  
  Keywords: t2v, benchmark, text-to-video  
- **[Teaching Time Without Losing General Retrieval: Adapting Multimodal Embeddings for Time-Sensitive Video Retrieval](https://arxiv.org/abs/2611.32971v1)**  
  Authors: Toya Oyama, Rainer Lienhart, Shin'ichi Satoh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32971v1.pdf)  
  Keywords: benchmark, text-to-video  
- **[TokenMatte: Unlocking T2V Diffusion Priors for Pixel-Native Video Matting](https://arxiv.org/abs/2611.32675v1)**  
  Authors: Zanyi Wang, Dengyang Jiang, Fengfei Yu, Shilong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32675v1.pdf)  
  Keywords: text-to-video, dit, t2v, diffusion transformer, video diffusion  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: physical, benchmark, text-to-video, evaluation, dynamics, dit, world model, image-to-video, video generation  
- **[OnCache: Learning Dynamic Caching Schedules for Efficient Diffusion Inference](https://arxiv.org/abs/2611.29480v1)**  
  Authors: Zhikang Xie, Xichen Ye, Yifan Wu, Yuxuan Liu, Qianlong Wang, Haoshen Yu, Peizhu Gong, Weizhong Zhang, Cheng Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29480v1.pdf)  
  Keywords: efficient, diffusion model, evaluation, dynamics, t2v, dit, video generation, trajectory, denoising  
- **[HorizonFlow: Few-Step Video Distillation in 600 Iterations](https://arxiv.org/abs/2611.29431v1)**  
  Authors: Xianglong Guo, Haobo Xu, Zanyi Wang, Zhen Lei, Chang Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29431v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XIANGLONGGUO/HorizonFlow-repo?style=social)](https://github.com/XIANGLONGGUO/HorizonFlow-repo)  
  Keywords: dynamics, t2v, layout, distillation, video generation  
- **[MSBench: Benchmarking Script-Controlled Multi-Shot Text-to-Video Generation](https://arxiv.org/abs/2611.29417v1)**  
  Authors: Tao Huang, ZiHao Liang, Junhao Liu, Junzhe Li, Yuancheng Wei, Sifan Zuo, Beiming Yu, Taojin Liu, Zhuoyang Li, Bing Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29417v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://totalhuang.github.io/MSBench-page)  
  Keywords: style, benchmark, text-to-video, evaluation, controllable, t2v, video generation  
- **[Plan Big, Paint Small: Semantic-Aware Computation Allocation for Efficient Autoregressive Video Generation](https://arxiv.org/abs/2611.28402v1)**  
  Authors: Yixuan Luo, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28402v1.pdf)  
  Keywords: efficient, long video, autoregressive, t2v, video diffusion, video generation, denoising  
- **[Frequency-Synchronized Boundary Coupling for Training-Free Multi-Prompt Long Video Generation](https://arxiv.org/abs/2611.26098v1)**  
  Authors: Yipan Xu, Shuyong Gao, Jiyuan Fu, Keliang Yin, Jiayu Chen, Qianyu Guo, Yang Liu, Wenqiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26098v1.pdf)  
  Keywords: text-to-video, diffusion model, architecture, long video, dit, video generation  

### Video Editing

- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: efficient, image-to-video, dit, temporal consistency, video editing, i2v, denoising  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: robotics, layout, identity, video-to-video, video generation, trajectory  
- **[TOGO: Take One Image Editor, Get One Video Editor for Free](https://arxiv.org/abs/2611.28397v1)**  
  Authors: Yixuan Luo, Jose Caballero, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28397v1.pdf)  
  Keywords: dit, video editing  
- **[V2VFusion: Text-Controlled Video-to-Video Diffusion for Degradation-Aware Video Fusion](https://arxiv.org/abs/2611.27063v1)**  
  Authors: Jiajun Chen, Han Xu, Yunfei Huang, Zhuoya Zhang, Guangcan Liu, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27063v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ChenDoubleJ/V2VFusion?style=social)](https://github.com/ChenDoubleJ/V2VFusion)  
  Keywords: dynamics, controllable, dit, video-to-video, video diffusion  
- **[QASK-Edit: Adaptive Sparse Attention Across Queries and Key Sources for Efficient Video Editing](https://arxiv.org/abs/2611.20704v1)**  
  Authors: Hengrui Liu, Wenbo Xu, Ziqi Sheng, Wei lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.20704v1.pdf)  
  Keywords: efficient, dit, diffusion transformer, video editing, video generation  
- **[Back to Pixels: Lifting Latent Video Diffusion into Pixel Space](https://arxiv.org/abs/2611.17336v1)**  
  Authors: Yanke Song, Shuo Chen, Chris Rockwell, Guande He, Nan Liu, Desai Xie, Tianpei Gu, Yong-Hyun Park, Aryan V S, Dennis Yuren Menn, Ming-Hsuan Yang, Xun Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://chenshuo20.github.io/PixVid)  
  Keywords: latent video, controllable, diffusion transformer, dit, video editing, interactive, video diffusion, video generation  
- **[UniSpark: Exploring Hybrid Attention for Multimodal Understanding and Generation](https://arxiv.org/abs/2611.16517v1)**  
  Authors: Jiancheng Pan, Yuzheng Liu, Hengyuan Cao, Qiyuan Zhang, Yangyan Li, Biao Gong, Zheng Zhang, Ka Long Cheng, Xinyang Wang, Yujun Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.16517v1.pdf)  
  Keywords: video synthesis, flow matching, autoregressive, dit, video editing  
- **[AR-Edit: Training-Free Autoregressive Video Editing without Inversion](https://arxiv.org/abs/2611.09795v1)**  
  Authors: Hovhannes Margaryan, Quentin Bammey, Christian Sandor, Vicky Kalogeiton  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.09795v1.pdf)  
  Keywords: streaming, diffusion model, identity, autoregressive, dynamics, dit, video editing, video diffusion, interactive, denoising  
- **[FilmTogether: Cinematic Video Generation from Low-Cost Inputs](https://arxiv.org/abs/2611.00899v1)**  
  Authors: Shiying Zhang, Xiaobin Hu, Qianchi Zhang, Jiaqi Zhao, Xiaoda Yang, Bo Yin, Shuicheng Yan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.00899v1.pdf)  
  Keywords: film, video editing, dit, layout, identity, video generation  
- **[VidEdit3D: Flexible 3D Gaussian Editing with Video Diffusion](https://arxiv.org/abs/2610.35756v1)**  
  Authors: Yanming Yang, Chenxi Song, Tong Zhao, Juntao Xu, Wenhao Rao, Yiwen Chen, Yiwei Wang, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.35756v1.pdf)  
  Keywords: diffusion model, dynamics, dit, video editing, video diffusion, trajectory  

### Video Inpainting & Completion

- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: physical, dit, world model, video prediction, video generation  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: latent video, long video, diffusion transformer, video prediction, video generation  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
  Keywords: efficient, benchmark, evaluation, video prediction, distillation, video generation, trajectory, denoising  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: physical, benchmark, dit, video prediction, simulation  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video prediction, video diffusion, evaluation  
- **[FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video](https://arxiv.org/abs/2611.05062v2)**  
  Authors: Jeremy Collins, Namra Patel, Ayush Agarwal, Shitij Govil, Animesh Garg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05062v2.pdf)  
  Keywords: video prediction, efficient, video generation  
- **[Synthetic Realities: Evaluating Human Ability to Distinguish AIGenerated Videos from Real Footage](https://arxiv.org/abs/2611.01990v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, KwanMyung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01990v1.pdf)  
  Keywords: film, video synthesis, text-to-video, evaluation, image-to-video, outpainting  
- **[Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal](https://arxiv.org/abs/2611.01578v2)**  
  Authors: Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01578v2.pdf)  
  Keywords: video diffusion, evaluation, video inpainting  
- **[Learning to Correct Geometry in Generated Videos](https://arxiv.org/abs/2610.23856v1)**  
  Authors: Weijie Lyu, Tiancheng Shen, Jason Li, Yujing Wang, Xiaoyuan Wang, Haobo Yuan, Yizhou Zhao, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.23856v1.pdf)  
  Keywords: benchmark, video inpainting, dit, image-to-video, video-to-video, trajectory  
- **[Perceive, Predict, and Plan: a Unified World Action Model for Egocentric Dexterous Manipulation](https://arxiv.org/abs/2610.22363v2)**  
  Authors: Zirui Wu, Chen Guo, Tianjian Jiang, Zeren Jiang, Zeming Li, Lingchen Yang, Longteng Duan, Ying Xue, Handi Yin, Shenyuan Gao, Martin R. Oswald, Jun Zhang, Ping Tan, Jie Song  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.22363v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://p3-wam.pages.dev)  
  Keywords: architecture, evaluation, diffusion transformer, dit, video prediction, video diffusion, action-conditioned  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 98 papers*

- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: efficient, image-to-video, dit, temporal consistency, video editing, i2v, denoising  
- **[Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813v1)**  
  Authors: Dezhi Luo, Fengyuan Yu, Haotian Zhang, Zehong Zhao, Ran Ji, Siyuan An, Huayi Qin, Qingying Gao, Zhongang Cai, Lei Yang, Ziqi Huang, Ruisi Wang, Maijunxian Wang, Hokin Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34813v1.pdf)  
  Keywords: video generation, dit, denoising  
- **[TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration](https://arxiv.org/abs/2611.34261v1)**  
  Authors: Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34261v1.pdf)  
  Keywords: diffusion model, evaluation, video generation, denoising, acceleration  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
  Keywords: efficient, benchmark, evaluation, video prediction, distillation, video generation, trajectory, denoising  
- **[DreamTour: Layout Steering for Training-Free World Exploration](https://arxiv.org/abs/2611.33378v1)**  
  Authors: Srikumar Sastry, Meher Gitika Karumuri, Chenqi Li, Sarosij Bose, Mellon Zhang, Allen Tu, Ziyang Long, Yen-Liang Lin, Alexander Schwing, Nathan Jacobs  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33378v1.pdf)  
  Keywords: autoregressive, dynamics, camera control, layout, world model, video diffusion, trajectory, denoising  
- **[JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention](https://arxiv.org/abs/2611.33268v1)**  
  Authors: Yulun Wu, Zihan Min, Minshen Zhang, Kaiqin Kong, Ji Xie, Will Lin, Junda Chen, Wenxuan Tan, Aryan Kumar, Loay Rashid, Qingyu Yin, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33268v1.pdf)  
  Keywords: distillation, video generation, denoising  
- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: efficient, benchmark, evaluation, dynamics, dit, world model, denoising  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: frame interpolation, benchmark, diffusion model, dit, video diffusion, film  
- **[Residual Guidance for Real-Time Interactive Video Generation](https://arxiv.org/abs/2611.32820v1)**  
  Authors: NaHyeon Park, Kyeong-Hwan Moon, Youjin Jeon, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32820v1.pdf)  
  Keywords: streaming, video generation, dit, interactive, denoising  
- **[LRQ-Cache: Compressing Feature Caches in Video Diffusion via Low-Rank Approximation and Quantization](https://arxiv.org/abs/2611.32345v1)**  
  Authors: Ruizhe Yao, Zhen Huang, Songpan Gao, Danyi Liu, Zijian Cao, Weijie Zheng, Haohuan Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32345v1.pdf)  
  Keywords: video diffusion, diffusion transformer, denoising, dit  

### World Models & Simulation

*Showing the latest 50 out of 134 papers*

- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1)**  
  Authors: Jiachen An, Sijie Zhao, Le Li, Hongyu Liu, Zhiyuan Li, Tianyu Yang, Xiaoyu Kong, Xunliang Cai, Yong Zhang, Chi-Man Pun, Xiaoming Wei, Xiaodong Cun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34912v1.pdf)  
  Keywords: efficient, streaming, diffusion model, dit, distillation, video diffusion, interactive, acceleration  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: benchmark, long video, video generation, autoregressive, identity, interactive  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: efficient, physical, physics, streaming, video generation, dynamics, controllable, world model, interactive  
- **[Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435v1)**  
  Authors: Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang, Haodong Li, Tingyang Xiao, Wenhao Hu, Zhizhong Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34435v1.pdf)  
  Keywords: physical, evaluation, dit, world model, layout, action-conditioned  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: physical, dit, world model, video prediction, video generation  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: physical, robotics, benchmark, evaluation, world model, video generation  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: benchmark, video synthesis, streaming, architecture, evaluation, distillation, interactive, trajectory, acceleration  
- **[DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation](https://arxiv.org/abs/2611.33734v1)**  
  Authors: Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33734v1.pdf)  
  Keywords: evaluation, camera control, diffusion transformer, world model, dit, video generation, trajectory  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: physical, long video, controllable, camera control, world model, interactive, video generation, novel view  
- **[Playfulness as Feedback for Agentic Game Development](https://arxiv.org/abs/2611.33457v1)**  
  Authors: Weijia Mao, Kevin Qinghong Lin, Zhen Fang, Danze Chen, Dongxing Mao, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33457v1.pdf) | [![GitHub](https://img.shields.io/github/stars/showlab/Play2Evolve?style=social)](https://github.com/showlab/Play2Evolve)  
  Keywords: interactive, video generation  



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
