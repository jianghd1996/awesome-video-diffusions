# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-01 14:20:58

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
- [Applications](#applications) (40 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (352 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (13 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (134 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (13 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (30 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (114 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (56 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (124 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (235 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (48 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (21 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (8 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (92 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (128 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: efficient, multi-view video, dit, world model, video generation  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v2)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v2.pdf)  
  Keywords: physics, layout, simulation, multi-view video, dit, video generation, dynamics, trajectory  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v2)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v2.pdf)  
  Keywords: dit, video generation, physical, multi-view video  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: camera control, long video, controllable, novel view, world model, video generation, physical, interactive  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: benchmark, dit, 3d consistent  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: controllable, video diffusion, multi-view video, dit, video generation, diffusion transformer  
- **[VG3R: Video Generation Model for Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2611.28520v2)**  
  Authors: Jingong Chen, Qingwen Zhang, Linlian Jiang, Xinxin Zuo, Yang Wang, Chulwoo Pack, Kyle Gao, Patric Jensfelt, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28520v2.pdf) | [![GitHub](https://img.shields.io/github/stars/KTH-RPL/VG3R?style=social)](https://github.com/KTH-RPL/VG3R)  
  Keywords: video generation, denoising, novel view  
- **[OffBeat: Multicoset Sampling for 4D Capture Beyond the Camera Frame Rate](https://arxiv.org/abs/2611.26347v1)**  
  Authors: Chi-Wei Lee, An-Kai Chen, Cheng-Han Chiang, Yi-Chun Chang, Po-Chih Kuo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26347v1.pdf)  
  Keywords: frame interpolation, video diffusion, novel view  
- **[VideoRNG: Relightable Neural Gaussians from Generative Video Models](https://arxiv.org/abs/2611.25338v1)**  
  Authors: Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Ravi Ramamoorthi, Zahra Montazeri, Miloš Hašan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25338v1.pdf)  
  Keywords: novel view, video diffusion, physical, interactive  
- **[WaveView: The Novel View Is in the Noise](https://arxiv.org/abs/2611.23994v1)**  
  Authors: Kaiwen Wang, Jan-Hendrik Pauls, Yinzhe Shen, Frank Bieder, Christoph Stiller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23994v1.pdf)  
  Keywords: diffusion model, architecture, layout, video diffusion, benchmark, novel view  

### Applications

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: efficient, controllable, video diffusion, benchmark, dit, world model, robotics, diffusion transformer  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: physics, film, evaluation, acceleration, world model, video generation, physical  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autoregressive, efficient, video diffusion, distillation, denoising, simulation, dit, autonomous driving, trajectory  
- **[LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945v1)**  
  Authors: Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou, Kun Zhan, Qilong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38945v1.pdf)  
  Keywords: architecture, efficient, evaluation, benchmark, autonomous driving, world model, video generation  
- **[Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030v1)**  
  Authors: Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37030v1.pdf)  
  Keywords: film, long-form, video generation, evaluation  
- **[J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds](https://arxiv.org/abs/2611.35165v1)**  
  Authors: Pauline Nässlander, Willem Verbeke, Adam Lilja, Fredrik Kahl, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35165v1.pdf)  
  Keywords: autonomous driving, distillation, physical, architecture  
- **[EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving](https://arxiv.org/abs/2611.35159v1)**  
  Authors: Philip Jacobson, Xin Ye, Jiaming Liu, Sungheon Park, Xinyue Wang, Zhen Li, Yimeng Zhang, Burhan Yaman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35159v1.pdf)  
  Keywords: text-to-video, architecture, evaluation, benchmark, autonomous driving, trajectory  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: evaluation, benchmark, world model, video generation, physical, robotics  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: autoregressive, efficient, acceleration, video generation, robotics  
- **[One Take, Many Cameras: Audio-Grounded Shot Synthesis for Dialogue Re-Cinematography](https://arxiv.org/abs/2611.33147v1)**  
  Authors: Anthony Chen, Naomi Ken Korem, Matan Ben-Yosef, Tavi Halperin, Urska Jelercic, Ofir Bibi, Daniel Cohen-Or, Or Patashnik, Maneesh Agrawala  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33147v1.pdf)  
  Keywords: benchmark, film, diffusion model, dit  

### Architecture & Efficiency

*Showing the latest 50 out of 352 papers*

- **[DiffRAC: Repetitive Action Counting with Video Diffusion Motion Priors](https://arxiv.org/abs/2611.41907v1)**  
  Authors: Junyuan Xiao, Guangmo Yi, Jingqi Tian, Cheng Chen, Lionel Z. Wang, Wenming Yang, Xinjie Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41907v1.pdf)  
  Keywords: dit, video diffusion, diffusion model, diffusion transformer  
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: efficient, controllable, video diffusion, benchmark, dit, world model, robotics, diffusion transformer  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: camera control, video-to-video, benchmark, dit, video generation, motion control, trajectory  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: benchmark, world model, dit, evaluation  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: dit, sound, video generation, video editing  
- **[Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561v1)**  
  Authors: Harshana Weligampola, Tharindu Wickramasinghe, Yu Yuan, Stanley H. Chan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41561v1.pdf)  
  Keywords: benchmark, video generation, dynamics, dit  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: efficient, multi-view video, dit, world model, video generation  
- **[EmoRama3D: A Human-Annotated Dataset for Affective Perception in 3D Environments](https://arxiv.org/abs/2611.41312v1)**  
  Authors: Qiqi Liu, Shengqi Dang, Jiaxin Li, Chenxi Zhang, Nan Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41312v1.pdf)  
  Keywords: dit  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: evaluation, benchmark, dit, video generation, video editing  
- **[Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement](https://arxiv.org/abs/2611.41273v1)**  
  Authors: Rui Wang, Haofei Xu, Quentin Lohmeyer, Siyu Tang, Mirko Meboldt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41273v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://batfacewayne.github.io/Fix4D.io)  
  Keywords: benchmark, trajectory, dit, long video  

### Audio & Multi-modal

- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: dit, sound, video generation, video editing  
- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: efficient, sound, video generation, distillation  
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v1)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text-to-video  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: physics, layout, sound, dit, video generation  
- **[StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation](https://arxiv.org/abs/2611.28902v2)**  
  Authors: Xinglong Xu, Yuxia Zhu, Siyuan Li, Lixu Tian, Xiaofei Zhao, Yuxin Liu, Caijun Jia, Jintao Chen, Bihui Yu, Alden Cai, Asher Qin, Jingxuan Wei, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28902v2.pdf)  
  Keywords: benchmark, sound, film, dit  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: diffusion model, video diffusion, distillation, simulation, denoising, benchmark, avatar, interactive, streaming, audio-driven  
- **[Découpage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation](https://arxiv.org/abs/2611.18866v1)**  
  Authors: Yifan Wang, Hao Ouyang, Qiuyu Wang, Yihao Meng, Wen Wang, Zeyue Tian, Yichong Lu, Hanlin Wang, Qingyan Bai, Zichen Liu, Yujun Shen, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18866v1.pdf)  
  Keywords: diffusion model, long-form, video diffusion, sound, benchmark, dit, video generation, dynamics  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: temporal consistency, distillation, evaluation, avatar, video generation, audio-driven  
- **[A General Concept-based Decomposition for Vision-Language Embeddings](https://arxiv.org/abs/2611.15195v1)**  
  Authors: Simone Alberto Peirone, Ortal Senouf, Francesca Pistilli, Giuseppe Averta, Pascal Frossard  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.15195v1.pdf)  
  Keywords: benchmark, concept, multi-modal  
- **[CAST-Bench: Tracing Every Sound to Its Source in Multi-Shot Audio-Video Generation](https://arxiv.org/abs/2611.05422v1)**  
  Authors: Yucong Liu, Qi Tian, Shuyuan Tu, Kaihang Pan, Weijie Kong, Chao Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05422v1.pdf) | [![GitHub](https://img.shields.io/github/stars/yucong-liu/CAST-Bench-public?style=social)](https://github.com/yucong-liu/CAST-Bench-public)  
  Keywords: sound, evaluation, benchmark, video generation, identity  

### Controllable Generation

*Showing the latest 50 out of 134 papers*

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: efficient, controllable, video diffusion, benchmark, dit, world model, robotics, diffusion transformer  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: camera control, video-to-video, benchmark, dit, video generation, motion control, trajectory  
- **[Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement](https://arxiv.org/abs/2611.41273v1)**  
  Authors: Rui Wang, Haofei Xu, Quentin Lohmeyer, Siyu Tang, Mirko Meboldt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41273v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://batfacewayne.github.io/Fix4D.io)  
  Keywords: benchmark, trajectory, dit, long video  
- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: layout, i2v, benchmark, dit, video generation, image-to-video  
- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817v1)**  
  Authors: Qize Yu, Hanzhen Zhang, Yue Chen, Jiarui Lu, Tianxing Chen, Siqiao Huang, Wenxuan Song, Minghua He, Yuran Wang, Junbo Niu, Zhengyu Jia, Zhihui Shang, Bowen Ping, Xianming Liu, Haoang Li, Ping Luo, Shuchang Zhou, Zijian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40817v1.pdf)  
  Keywords: benchmark, dynamics, trajectory, dit  
- **[CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video](https://arxiv.org/abs/2611.40662v1)**  
  Authors: Sangjun Noh, Jongwon Kim, Dongwoo Nam, Donghyun Hwang, Kyoobin Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40662v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://dinnno.github.io/catch)  
  Keywords: dit, trajectory, physics  
- **[ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621v1)**  
  Authors: Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40621v1.pdf)  
  Keywords: video diffusion, trajectory, world model, video generation, diffusion transformer  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autoregressive, efficient, video diffusion, distillation, denoising, simulation, dit, autonomous driving, trajectory  
- **[ThinkerBell: Understanding Before Generation for Track-Conditioned Video Motion Editing](https://arxiv.org/abs/2611.40295v1)**  
  Authors: Minjung Shin, Sooyeon Go, Dongseok Shim, Takashi Shibuya, Shusuke Takahashi, Wei-Yao Wang, Youngjung Uh, Yuki Mitsufuji  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40295v1.pdf)  
  Keywords: benchmark, trajectory, dit  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, video diffusion, distillation, video generation, identity, interactive, trajectory  

### Human & Character Animation

- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, controllable, video diffusion, distillation, dit, avatar, physical, dynamics, motion control, streaming  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: dit, body motion, image-to-video  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: diffusion model, video diffusion, distillation, simulation, denoising, benchmark, avatar, interactive, streaming, audio-driven  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: evaluation, benchmark, gesture, avatar, video generation, education  
- **[MAVE: Reconstructing Editable 3D Blockouts from Film Shots](https://arxiv.org/abs/2611.22464v2)**  
  Authors: Yifan Chang, Jian Yang, Jiangnan Shao, Xiaofeng Wang, Zhaoxin Fan, Renjing Xu, Ming Lu, Xingang Wang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22464v2.pdf) | [![GitHub](https://img.shields.io/github/stars/yfChang-cv/MAVE?style=social)](https://github.com/yfChang-cv/MAVE)  
  Keywords: layout, film, benchmark, dit, video generation, human motion  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: temporal consistency, distillation, evaluation, avatar, video generation, audio-driven  
- **[Few-Step Streaming Video Generation via Condition Shifting](https://arxiv.org/abs/2611.14033v1)**  
  Authors: Deyuan Liu, Jungang Li, Kaiwen Zheng, Kai Jiang, Jintao Chen, Yaole Wang, Ming Lin, Tao Lin, Jianfei Chen, Jun Zhu, Jintao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.14033v1.pdf)  
  Keywords: distillation, evaluation, dit, avatar, video generation, streaming  
- **[Emo-LiveSync: Real-Time Universal Lip Synchronization with Explicit Emotion Control](https://arxiv.org/abs/2611.09074v1)**  
  Authors: Sangjoon Yu, Seungeun Lee, JoonHeyok Shin, Ji-Su Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.09074v1.pdf)  
  Keywords: efficient, film, avatar, video generation, motion control  
- **[EgoGeneralist: Unifying Egocentric Action-Video Tasks through Video-Native Modeling](https://arxiv.org/abs/2611.08477v3)**  
  Authors: Yanlin Jin, Bowen Yang, Cheng Zhang, Yifan Yang, Zhe Li, Jianfei Cai, Kai Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.08477v3.pdf)  
  Keywords: dit, video generation, dynamics, human motion, action-conditioned  
- **[EmoReward: Self-Evolving Reward Calibration for Emotional Video Generation RL](https://arxiv.org/abs/2611.06518v2)**  
  Authors: Mingzhe Zheng, Yue Wu, Jing Tan, Chang Zou, Dengyang Jiang, Zeyue Tian, Xuanhua He, Ryan Xu, Yunyang Ge, Sihui Ji, Yunlong Lin, Kaihang Pan, Hongru Yan, Sixiang Chen, Dianyi Wang, Julian Zhang, Weijie Kong, Changlin Li, Lanqing Guo, Zhao Zhong, Qifeng Chen, Harry Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.06518v2.pdf)  
  Keywords: video generation, body motion, evaluation  

### Image-to-Video Generation

- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: layout, i2v, benchmark, dit, video generation, image-to-video  
- **[Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels](https://arxiv.org/abs/2611.40215v1)**  
  Authors: Minghao Tian, Yifei Wang, Feng Wang, Chen Wei, Alan Yuille  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40215v1.pdf)  
  Keywords: i2v, dit, video generation, physical, image-to-video  
- **[The Latent Clock: Predicting and Repairing Collision Failure in Video Generation](https://arxiv.org/abs/2611.39271v1)**  
  Authors: Taoran Fu, Ziqian Wang, Haoyang Wu, Huanyao Zhang, Ji Jiang, Jiepeng Zhou, Long Bai, Qinghua Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39271v1.pdf)  
  Keywords: latent video, video generation, i2v  
- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: diffusion model, controllable, video diffusion, dit, image-to-video  
- **[Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916v1)**  
  Authors: Yanzhe Hu, Xiang Li, Yuzheng Zhang, Qiuyue Li, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36916v1.pdf)  
  Keywords: physics, evaluation, video generation, physical, dynamics, physics-aware, image-to-video  
- **[HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation](https://arxiv.org/abs/2611.35731v1)**  
  Authors: Haruki Yajima, Ching-Chun Chang, Futa Waseda, Isao Echizen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35731v1.pdf)  
  Keywords: concept, video generation, image-to-video, i2v  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: temporal consistency, i2v, efficient, denoising, dit, video editing, image-to-video  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: benchmark, video generation, text-to-video, image-to-video  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: dit, body motion, image-to-video  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: camera control, diffusion model, architecture, video diffusion, benchmark, dit, world model, video generation, autonomous driving, robotics, action-conditioned, image-to-video  

### Long Video Generation

*Showing the latest 50 out of 114 papers*

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909v1)**  
  Authors: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41909v1.pdf)  
  Keywords: autoregressive, diffusion model, video diffusion, video synthesis, video generation, interactive, streaming, diffusion transformer  
- **[Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement](https://arxiv.org/abs/2611.41273v1)**  
  Authors: Rui Wang, Haofei Xu, Quentin Lohmeyer, Siyu Tang, Mirko Meboldt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41273v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://batfacewayne.github.io/Fix4D.io)  
  Keywords: benchmark, trajectory, dit, long video  
- **[Semantic Delta Tokens for Autoregressive Video Generation](https://arxiv.org/abs/2611.40891v1)**  
  Authors: Liyu Jia, Mingyuan Zhang, Wang Lin, Weijia Wu, Xiaoyu He, Hanwang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40891v1.pdf)  
  Keywords: autoregressive, diffusion model, physics, long video, video generation, physical, dynamics  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autoregressive, efficient, video diffusion, distillation, denoising, simulation, dit, autonomous driving, trajectory  
- **[StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451v1)**  
  Authors: Junwei Zhou, Yuyao Zhang, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40451v1.pdf)  
  Keywords: long video, evaluation, dit, world model, video generation, interactive  
- **[Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming](https://arxiv.org/abs/2611.40169v1)**  
  Authors: Henry Kam, Bingxuan Li, Colin Groth, Finley Torrens, Sai Qian Zhang, Qi Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40169v1.pdf)  
  Keywords: autoregressive, diffusion model, super-resolution, video diffusion, denoising, video generation, streaming  
- **[RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions](https://arxiv.org/abs/2611.39933v1)**  
  Authors: Jialiang Feng, Shengxin Liu, Yong Du, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39933v1.pdf)  
  Keywords: temporal consistency, diffusion model, efficient, video diffusion, dit  
- **[Verify What Matters: Cost-Aware Long Video Generation with GIVER](https://arxiv.org/abs/2611.39307v1)**  
  Authors: Zinuo Zhang, Jian Yang, Xincan Wang, Yanchi Chen, Fanye Kong, Zhaoxin Fan, Xiaofeng Wang, Guan Huang, Borui Zhang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39307v1.pdf)  
  Keywords: long video, evaluation, dit, video generation, physical  
- **[Taming Video Generative Models for One-Step Mask-Free Video Overlay Removal](https://arxiv.org/abs/2611.38788v1)**  
  Authors: Zijie Lou, Xiangwei Feng, Jifei Che, Xiaochao Qu, Luoqi Liu, Ting Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38788v1.pdf)  
  Keywords: temporal consistency  
- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, video generation, denoising, evaluation  

### Personalization & Customization

*Showing the latest 50 out of 56 papers*

- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: benchmark, video generation, identity, evaluation  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, video diffusion, distillation, video generation, identity, interactive, trajectory  
- **[Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?](https://arxiv.org/abs/2611.38456v1)**  
  Authors: Zun Wang, Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Mohit Bansal, Shan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38456v1.pdf)  
  Keywords: architecture, evaluation, dit, video generation, dynamics, subject-driven, identity  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: video diffusion, evaluation, benchmark, dit, video editing, identity, diffusion transformer  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, efficient, simulation, benchmark, world model, video generation, interactive, style  
- **[HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation](https://arxiv.org/abs/2611.35731v1)**  
  Authors: Haruki Yajima, Ching-Chun Chang, Futa Waseda, Isao Echizen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35731v1.pdf)  
  Keywords: concept, video generation, image-to-video, i2v  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: benchmark, video editing, identity, dit  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: autoregressive, long video, benchmark, video generation, interactive, identity  
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: benchmark, video generation, identity, long video  
- **[On-Policy Codec Distillation for Efficient All-in-One Video Generation](https://arxiv.org/abs/2611.31184v1)**  
  Authors: Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31184v1.pdf)  
  Keywords: diffusion model, efficient, video diffusion, distillation, denoising, dit, video generation, identity  

### Physical Understanding

*Showing the latest 50 out of 124 papers*

- **[Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561v1)**  
  Authors: Harshana Weligampola, Tharindu Wickramasinghe, Yu Yuan, Stanley H. Chan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41561v1.pdf)  
  Keywords: benchmark, video generation, dynamics, dit  
- **[RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation](https://arxiv.org/abs/2611.41540v1)**  
  Authors: Puxin Yan, Hui-Ze Tan, Yuanzheng Zhao, Liu Liu, Hongyi Chen, Badi Li, Ruicheng Zhang, Sicheng Yu, Zhizhong Su, Wei Sui, Yi Ma, Yuan Liu, Yizhou Yu, Shenghua Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41540v1.pdf)  
  Keywords: physical  
- **[Semantic Delta Tokens for Autoregressive Video Generation](https://arxiv.org/abs/2611.40891v1)**  
  Authors: Liyu Jia, Mingyuan Zhang, Wang Lin, Weijia Wu, Xiaoyu He, Hanwang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40891v1.pdf)  
  Keywords: autoregressive, diffusion model, physics, long video, video generation, physical, dynamics  
- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817v1)**  
  Authors: Qize Yu, Hanzhen Zhang, Yue Chen, Jiarui Lu, Tianxing Chen, Siqiao Huang, Wenxuan Song, Minghua He, Yuran Wang, Junbo Niu, Zhengyu Jia, Zhihui Shang, Bowen Ping, Xianming Liu, Haoang Li, Ping Luo, Shuchang Zhou, Zijian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40817v1.pdf)  
  Keywords: benchmark, dynamics, trajectory, dit  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: physics, film, evaluation, acceleration, world model, video generation, physical  
- **[CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video](https://arxiv.org/abs/2611.40662v1)**  
  Authors: Sangjun Noh, Jongwon Kim, Dongwoo Nam, Donghyun Hwang, Kyoobin Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40662v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://dinnno.github.io/catch)  
  Keywords: dit, trajectory, physics  
- **[Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels](https://arxiv.org/abs/2611.40215v1)**  
  Authors: Minghao Tian, Yifei Wang, Feng Wang, Chen Wei, Alan Yuille  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40215v1.pdf)  
  Keywords: i2v, dit, video generation, physical, image-to-video  
- **[SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance](https://arxiv.org/abs/2611.39719v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Songlin Fan, Yue Han, WeiYao Zhang, Chenchi Luo, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39719v1.pdf)  
  Keywords: physics, controllable, video diffusion, benchmark, dit, video generation, physical  
- **[MIRA: Multi-dimensional Reward Alignment for Hand-Object Interaction Video Generation](https://arxiv.org/abs/2611.39679v1)**  
  Authors: Zhenhao Zhang, Dengpeng Wu, Lingwei Dang, Jiajun Zhang, Wei Min, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39679v1.pdf)  
  Keywords: dit, video generation, physical  
- **[Verify What Matters: Cost-Aware Long Video Generation with GIVER](https://arxiv.org/abs/2611.39307v1)**  
  Authors: Zinuo Zhang, Jian Yang, Xincan Wang, Yanchi Chen, Fanye Kong, Zhaoxin Fan, Xiaofeng Wang, Guan Huang, Borui Zhang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39307v1.pdf)  
  Keywords: long video, evaluation, dit, video generation, physical  

### Surveys & Benchmarks

*Showing the latest 50 out of 235 papers*

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: efficient, controllable, video diffusion, benchmark, dit, world model, robotics, diffusion transformer  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: camera control, video-to-video, benchmark, dit, video generation, motion control, trajectory  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: benchmark, world model, dit, evaluation  
- **[Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561v1)**  
  Authors: Harshana Weligampola, Tharindu Wickramasinghe, Yu Yuan, Stanley H. Chan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41561v1.pdf)  
  Keywords: benchmark, video generation, dynamics, dit  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: evaluation, benchmark, dit, video generation, video editing  
- **[Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement](https://arxiv.org/abs/2611.41273v1)**  
  Authors: Rui Wang, Haofei Xu, Quentin Lohmeyer, Siyu Tang, Mirko Meboldt  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41273v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://batfacewayne.github.io/Fix4D.io)  
  Keywords: benchmark, trajectory, dit, long video  
- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: benchmark, video generation, identity, evaluation  
- **[Training-free steering of video diffusion models for functional object interaction](https://arxiv.org/abs/2611.41195v1)**  
  Authors: Jaime Corsetti, Francesco Giuliari, Davide Boscaini, Fabio Poiesi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41195v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion model, denoising  
- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: layout, i2v, benchmark, dit, video generation, image-to-video  
- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817v1)**  
  Authors: Qize Yu, Hanzhen Zhang, Yue Chen, Jiarui Lu, Tianxing Chen, Siqiao Huang, Wenxuan Song, Minghua He, Yuran Wang, Junbo Niu, Zhengyu Jia, Zhihui Shang, Bowen Ping, Xianming Liu, Haoang Li, Ping Luo, Shuchang Zhou, Zijian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40817v1.pdf)  
  Keywords: benchmark, dynamics, trajectory, dit  

### Text-to-Video Generation

- **[Will It Render? Learned Attention Steering for Object Presence in Text-to-Video](https://arxiv.org/abs/2611.40949v1)**  
  Authors: Ben Fishman, Dvir Samuel, Gal Chechik, Idan Schwartz  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40949v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://benf22.github.io/will-it-render)  
  Keywords: diffusion model, video diffusion, text-to-video  
- **[Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation](https://arxiv.org/abs/2611.39442v1)**  
  Authors: HaoYuan Ma, Haoxiang Zhao, Tianqin Zhu, Pinyue Hao, Li Zhang, Jie Gao, Zhiyuan Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39442v1.pdf)  
  Keywords: diffusion model, layout, video diffusion, denoising, evaluation, dit, video generation, text-to-video  
- **[LLM Is a Good Conditioner: End-to-End Sign Language Video Generation with VQ-Diffusion](https://arxiv.org/abs/2611.39377v1)**  
  Authors: Xiao Liu, Shiwei Gan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39377v1.pdf)  
  Keywords: dit, diffusion model, video generation, text-to-video  
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v1)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text-to-video  
- **[Scene-Graph Steering for Video Diffusion Models](https://arxiv.org/abs/2611.37241v1)**  
  Authors: Leonardo Stoppani, Donald Shenaj, Davide Bacciu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37241v1.pdf)  
  Keywords: t2v, diffusion model, architecture, layout, video diffusion, benchmark, video generation, text-to-video  
- **[EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving](https://arxiv.org/abs/2611.35159v1)**  
  Authors: Philip Jacobson, Xin Ye, Jiaming Liu, Sungheon Park, Xinyue Wang, Zhen Li, Yimeng Zhang, Burhan Yaman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35159v1.pdf)  
  Keywords: text-to-video, architecture, evaluation, benchmark, autonomous driving, trajectory  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: benchmark, video generation, text-to-video, image-to-video  
- **[SceneDesigner++: A Unified 9-DoF Pose Control Framework for T2I and T2V Generation](https://arxiv.org/abs/2611.34461v1)**  
  Authors: Xincheng Shuai, Zhenyuan Qin, Henghui Ding, Dacheng Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34461v1.pdf)  
  Keywords: benchmark, t2v, text-to-video  
- **[Teaching Time Without Losing General Retrieval: Adapting Multimodal Embeddings for Time-Sensitive Video Retrieval](https://arxiv.org/abs/2611.32971v1)**  
  Authors: Toya Oyama, Rainer Lienhart, Shin'ichi Satoh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32971v1.pdf)  
  Keywords: benchmark, text-to-video  
- **[TokenMatte: Unlocking T2V Diffusion Priors for Pixel-Native Video Matting](https://arxiv.org/abs/2611.32675v1)**  
  Authors: Zanyi Wang, Dengyang Jiang, Fengfei Yu, Shilong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32675v1.pdf)  
  Keywords: t2v, video diffusion, dit, diffusion transformer, text-to-video  

### Video Editing

- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: camera control, video-to-video, benchmark, dit, video generation, motion control, trajectory  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: dit, sound, video generation, video editing  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: evaluation, benchmark, dit, video generation, video editing  
- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**  
  Authors: Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40463v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://szy-young.github.io/vmedit)  
  Keywords: dit, video generation, video editing  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: video diffusion, evaluation, benchmark, dit, video editing, identity, diffusion transformer  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: benchmark, video editing, identity, dit  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: temporal consistency, i2v, efficient, denoising, dit, video editing, image-to-video  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: layout, video-to-video, video generation, identity, robotics, trajectory  
- **[TOGO: Take One Image Editor, Get One Video Editor for Free](https://arxiv.org/abs/2611.28397v1)**  
  Authors: Yixuan Luo, Jose Caballero, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28397v1.pdf)  
  Keywords: dit, video editing  
- **[V2VFusion: Text-Controlled Video-to-Video Diffusion for Degradation-Aware Video Fusion](https://arxiv.org/abs/2611.27063v1)**  
  Authors: Jiajun Chen, Han Xu, Yunfei Huang, Zhuoya Zhang, Guangcan Liu, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27063v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ChenDoubleJ/V2VFusion?style=social)](https://github.com/ChenDoubleJ/V2VFusion)  
  Keywords: controllable, video diffusion, video-to-video, dit, dynamics  

### Video Inpainting & Completion

- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: video prediction, dit, world model, video generation, physical  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: long video, video prediction, video generation, latent video, diffusion transformer  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: video prediction, efficient, distillation, denoising, evaluation, benchmark, video generation, trajectory  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: video prediction, simulation, benchmark, dit, physical  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, evaluation, video prediction  
- **[FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video](https://arxiv.org/abs/2611.05062v2)**  
  Authors: Jeremy Collins, Namra Patel, Ayush Agarwal, Shitij Govil, Animesh Garg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05062v2.pdf)  
  Keywords: efficient, video generation, video prediction  
- **[Synthetic Realities: Evaluating Human Ability to Distinguish AIGenerated Videos from Real Footage](https://arxiv.org/abs/2611.01990v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, KwanMyung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01990v1.pdf)  
  Keywords: outpainting, film, evaluation, video synthesis, text-to-video, image-to-video  
- **[Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal](https://arxiv.org/abs/2611.01578v2)**  
  Authors: Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01578v2.pdf)  
  Keywords: video diffusion, video inpainting, evaluation  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 92 papers*

- **[Training-free steering of video diffusion models for functional object interaction](https://arxiv.org/abs/2611.41195v1)**  
  Authors: Jaime Corsetti, Francesco Giuliari, Davide Boscaini, Fabio Poiesi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41195v1.pdf)  
  Keywords: benchmark, video diffusion, diffusion model, denoising  
- **[KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control](https://arxiv.org/abs/2611.40827v1)**  
  Authors: Mo Song, Sen Dong, Ruiliang Zhou, Zhijie Yang, Yan Wang, Yuanzhe Li, Qinqin Chen, Jingyu Xin, Kang He, Chengru Song, Hayden Kwok-Hay So  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40827v1.pdf)  
  Keywords: efficient, video generation, diffusion model, denoising  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autoregressive, efficient, video diffusion, distillation, denoising, simulation, dit, autonomous driving, trajectory  
- **[Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming](https://arxiv.org/abs/2611.40169v1)**  
  Authors: Henry Kam, Bingxuan Li, Colin Groth, Finley Torrens, Sai Qian Zhang, Qi Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40169v1.pdf)  
  Keywords: autoregressive, diffusion model, super-resolution, video diffusion, denoising, video generation, streaming  
- **[Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation](https://arxiv.org/abs/2611.39442v1)**  
  Authors: HaoYuan Ma, Haoxiang Zhao, Tianqin Zhu, Pinyue Hao, Li Zhang, Jie Gao, Zhiyuan Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39442v1.pdf)  
  Keywords: diffusion model, layout, video diffusion, denoising, evaluation, dit, video generation, text-to-video  
- **[Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models](https://arxiv.org/abs/2611.38491v1)**  
  Authors: Rohith Peddi, Shravan Shanmugam, Likhitha Pallapothula, Ayush Shrivastava, Parag Singla, Vibhav Gogate  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38491v1.pdf)  
  Keywords: denoising, evaluation, dit, video generation, physical, dynamics, trajectory  
- **[Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574v1)**  
  Authors: Wenxiao Wu, Yukang Feng, Yachen Gao, Chengming Xu, Moran Li, Jingyu Li, Ming Xie, Xiaobin Hu, Xinwei Sun, Jing-Hao Xue, Nong Sang, Yanwei Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37574v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Wu-Wenxiao/CCache?style=social)](https://github.com/Wu-Wenxiao/CCache)  
  Keywords: denoising, acceleration, video synthesis, video generation, dynamics  
- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, video generation, denoising, evaluation  
- **[Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models](https://arxiv.org/abs/2611.36634v1)**  
  Authors: Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36634v1.pdf)  
  Keywords: autoregressive, diffusion model, architecture, denoising, benchmark, video generation  
- **[Diff4Diff: Differential Activation Quantization for Diffusion Transformers](https://arxiv.org/abs/2611.36272v1)**  
  Authors: Philippe Bich, Chiara Boretti, Hyun-Min Chang, Lukas Cavigelli, Lorenz K Muller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36272v1.pdf) | [![GitHub](https://img.shields.io/github/stars/huawei-csl/MACaQ?style=social)](https://github.com/huawei-csl/MACaQ)  
  Keywords: dit, diffusion transformer, denoising, evaluation  

### World Models & Simulation

*Showing the latest 50 out of 128 papers*

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909v1)**  
  Authors: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41909v1.pdf)  
  Keywords: autoregressive, diffusion model, video diffusion, video synthesis, video generation, interactive, streaming, diffusion transformer  
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: efficient, controllable, video diffusion, benchmark, dit, world model, robotics, diffusion transformer  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: benchmark, world model, dit, evaluation  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: efficient, multi-view video, dit, world model, video generation  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: physics, film, evaluation, acceleration, world model, video generation, physical  
- **[ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621v1)**  
  Authors: Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40621v1.pdf)  
  Keywords: video diffusion, trajectory, world model, video generation, diffusion transformer  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autoregressive, efficient, video diffusion, distillation, denoising, simulation, dit, autonomous driving, trajectory  
- **[StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451v1)**  
  Authors: Junwei Zhou, Yuyao Zhang, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40451v1.pdf)  
  Keywords: long video, evaluation, dit, world model, video generation, interactive  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, video diffusion, distillation, video generation, identity, interactive, trajectory  
- **[From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936v1)**  
  Authors: Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39936v1.pdf)  
  Keywords: distillation, simulation, benchmark, dit, video synthesis, video generation, world model, action-conditioned  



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
