# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

> Last Update: 2026-12-08 09:52:52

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
- [Applications](#applications) (47 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (345 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (17 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (123 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (13 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (34 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (112 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (50 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (130 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (238 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (49 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (20 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (7 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (86 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (137 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: multi-view video, action-conditioned, dit, world model, video generation, architecture, physical, efficient, dynamics  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: novel view, super-resolution, image-to-video, video enhancement, video restoration, temporal consistency, benchmark  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: diffusion model, novel view, dit, video diffusion, camera control, architecture, trajectory, benchmark  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: video diffusion, novel view, benchmark, dit  
- **[WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969v2)**  
  Authors: Lifu Wei, Songhe Wang, Shixun Huang, Siyuan Chen, Heng Zhang, Weijia Zeng, Caoliwen Wang, Yuyang Wang, Kwang Moo Yi, Chuang Gan, Bo Dong, Xiao Cui, Chao Liu, David J. Miller, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00969v2.pdf)  
  Keywords: novel view, simulation, physical simulation, video generation, physical, controllable, physics, dynamics  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: multi-view video, dit, world model, video generation, efficient  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v3)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v3.pdf)  
  Keywords: multi-view video, simulation, dit, video generation, trajectory, layout, physics, dynamics  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v2)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v2.pdf)  
  Keywords: multi-view video, video generation, physical, dit  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: novel view, world model, video generation, camera control, physical, interactive, controllable, long video  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: benchmark, 3d consistent, dit  

### Applications

- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, video synthesis, dit, film  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, dit, film, distillation, interactive, long-form, t2v, streaming  
- **[EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning](https://arxiv.org/abs/2612.10496v1)**  
  Authors: Run Ling, Jing Wang, Jian Lu, Ao Ma, Ke Cao, Wei Feng, Zhanjie Zhang, Hao Wang, Jinghe Hu, Guibing Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10496v1.pdf)  
  Keywords: creative, video generation, identity, dit  
- **[CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies](https://arxiv.org/abs/2612.08975v1)**  
  Authors: Xiangze Meng, Hua Xuan Qin, Rui Yu, Xinyue Wang, Anyi Rao, Pan Hui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08975v1.pdf)  
  Keywords: interactive, text-to-video, video generation, creative  
- **[TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models](https://arxiv.org/abs/2612.08782v1)**  
  Authors: Tao An, Shuaiyan Liu, Wensheng Jin, Tao Xie, Lijun Zhao, Ruifeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08782v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Dovisya/TASC?style=social)](https://github.com/Dovisya/TASC)  
  Keywords: autonomous driving, dit, video diffusion, video generation, world model, latent video, trajectory, controllable  
- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, simulation, world model, interactive, physics, robotics, text-to-video  
- **[PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association](https://arxiv.org/abs/2612.06674v1)**  
  Authors: Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi, Tara Javidi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06674v1.pdf)  
  Keywords: diffusion model, autonomous driving, dit, video diffusion, physics  
- **[Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223v2)**  
  Authors: Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06223v2.pdf)  
  Keywords: efficient, robotics, architecture, dit  
- **[PRProducer: Automated Video Creation with a Human-Like Creative Workflow](https://arxiv.org/abs/2612.05608v1)**  
  Authors: Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng, Yixiao Fang, Xianfang Zeng, Yuchen Zhang, Yiying Yang, Tiehua Zhang, Gang Yu, Xingjun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05608v1.pdf)  
  Keywords: creative, dit, video generation, style, advertising  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: dit, film, video generation, identity, benchmark  

### Architecture & Efficiency

*Showing the latest 50 out of 345 papers*

- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, world model, video generation, physical, trajectory, efficient, physics, dynamics  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: dit, video diffusion, world model, interactive, multi-modal, benchmark  
- **[Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps](https://arxiv.org/abs/2612.11698v1)**  
  Authors: Chih-Hao Lin, Jin Huang, Haoxiang Li, Shenlong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11698v1.pdf)  
  Keywords: diffusion transformer, dit  
- **[WorldBind: Explicit Correspondence Makes 4D Composition Easy](https://arxiv.org/abs/2612.11686v1)**  
  Authors: Jiahan Zhang, Shaoteng Liu, Tianyu Wang, Chongjian Ge, Soo Ye Kim, Yijun Li, Yuqian Zhou, Zhifei Zhang, Haodong Li, Zhe Lin, Anand Bhattad  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11686v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://worldbind.github.io)  
  Keywords: dit  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: multi-view video, action-conditioned, dit, world model, video generation, architecture, physical, efficient, dynamics  
- **[Inference-Time Self-Aligned Drift for Few-Step Flow Matching](https://arxiv.org/abs/2612.11580v1)**  
  Authors: Shigui Li, Jian Xu, Wei Chen, Junmei Yang, Fei Wang, Daiguo Zhou, Delu Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11580v1.pdf)  
  Keywords: evaluation, dit, flow matching, video generation, temporal consistency, efficient  
- **[AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation](https://arxiv.org/abs/2612.11383v1)**  
  Authors: Jiahao Tian, Qingsong Xie, Zhifeng Li, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11383v1.pdf)  
  Keywords: diffusion transformer, dit, video diffusion, video generation, acceleration  
- **[VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319v1)**  
  Authors: Yihan Su, Yuhao Quan, Xiaoyu Xiao, Haoran Zhang, Xubo Yang, Tao Huang, Wei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11319v1.pdf)  
  Keywords: simulation, evaluation, physical simulation, dit, video generation, world model, physical, physics-aware, benchmark, physics, dynamics  
- **[Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222v1)**  
  Authors: Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11222v1.pdf)  
  Keywords: world model, simulation, video generation, dit  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, video synthesis, dit, film  

### Audio & Multi-modal

- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: dit, video diffusion, world model, interactive, multi-modal, benchmark  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: video diffusion, multi-modal, dit, diffusion transformer  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: dit, video generation, talking head, identity, speech-driven  
- **[ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649v1)**  
  Authors: Xintao Pang, Wei Li, Sihan Huang, Ting Qiu, Luyi Han, Yue Sun, Cheng Lu, Aaron Fenster, Chan-Tong Lam, Tao Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05649v1.pdf)  
  Keywords: architecture, sound  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: diffusion model, dit, denoising, video generation, trajectory, sound, streaming, acceleration  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: diffusion transformer, evaluation, dit, film, video diffusion, multi-modal, benchmark, video editing, text-to-video  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, dit, denoising, video generation, avatar, body motion, benchmark  
- **[GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215v1)**  
  Authors: Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00215v1.pdf)  
  Keywords: diffusion model, simulation, dit, video diffusion, world model, physical, sound  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: video editing, video generation, dit, sound  
- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: efficient, video generation, sound, distillation  

### Controllable Generation

*Showing the latest 50 out of 123 papers*

- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, world model, video generation, physical, trajectory, efficient, physics, dynamics  
- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531v1)**  
  Authors: Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10531v1.pdf)  
  Keywords: image-to-video, video generation, physical, trajectory, i2v, physics  
- **[Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325v1)**  
  Authors: Kai Wu, Lesi Wei, Xinji Tan, Shuning Jia, Jiabo Zhan, Hao Yu, Chun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10325v1.pdf)  
  Keywords: evaluation, dit, flow matching, video diffusion, denoising, video generation, world model, trajectory, distillation, streaming, autoregressive  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: diffusion model, evaluation, dit, video diffusion, video synthesis, trajectory, video editing  
- **[MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation](https://arxiv.org/abs/2612.10066v1)**  
  Authors: Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10066v1.pdf)  
  Keywords: motion control, dit, video generation, trajectory, controllable, identity  
- **[CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt](https://arxiv.org/abs/2612.09374v1)**  
  Authors: Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09374v1.pdf)  
  Keywords: dit, video generation, camera control, trajectory, video-to-video  
- **[Different Students, Different Physics: Teacher-Student Comparisons on Physics-IQ Verified](https://arxiv.org/abs/2612.09119v1)**  
  Authors: Raghav Kachroo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09119v1.pdf)  
  Keywords: evaluation, image-to-video, physics, physical, distillation, benchmark, i2v, layout  
- **[TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models](https://arxiv.org/abs/2612.08782v1)**  
  Authors: Tao An, Shuaiyan Liu, Wensheng Jin, Tao Xie, Lijun Zhao, Ruifeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08782v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Dovisya/TASC?style=social)](https://github.com/Dovisya/TASC)  
  Keywords: autonomous driving, dit, video diffusion, video generation, world model, latent video, trajectory, controllable  
- **[CODaC: Controlling Objects, Dynamics and Cameras in Video Generation](https://arxiv.org/abs/2612.08504v1)**  
  Authors: Mukund Varma T, Alex Trevithick, Liyuan Zhu, Shalini De Mello, Ravi Ramamoorthi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08504v1.pdf)  
  Keywords: dit, dynamics, video generation, trajectory  
- **[Fail to See or Fail to Reason? Probing VLMs on Driving VQA with Tool-Derived Scene Text](https://arxiv.org/abs/2612.08390v1)**  
  Authors: Jie Zhu, Xingpeng Sun, Yibo Yang, Xin Li, Wenbin He, Xiaoming Liu, Liu Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08390v1.pdf)  
  Keywords: layout, controllable, dit  

### Human & Character Animation

- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: dit, video generation, talking head, identity, speech-driven  
- **[RoomActor: Metric Human Motion from a Single Photograph and a Sentence](https://arxiv.org/abs/2612.08348v1)**  
  Authors: Jingong Chen, Sanghyeon Jun, Yunhao Cheng, Vikas Dhiman, Peiyu Li, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08348v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/RoomActor)  
  Keywords: benchmark, human motion  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: simulation, physical simulation, dit, image-to-video, video generation, physical, human motion, benchmark, i2v, physics, dynamics  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: evaluation, action-conditioned, dit, video diffusion, denoising, physical, trajectory, benchmark, acceleration, gesture, dynamics  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, dit, denoising, video generation, avatar, body motion, benchmark  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: dit, video diffusion, world model, trajectory, body motion  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: motion control, dit, video diffusion, physical, distillation, avatar, controllable, streaming, dynamics, autoregressive  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: image-to-video, body motion, dit  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: diffusion model, audio-driven, simulation, video diffusion, denoising, distillation, avatar, interactive, streaming, benchmark  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: evaluation, video generation, avatar, education, benchmark, gesture  

### Image-to-Video Generation

- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531v1)**  
  Authors: Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10531v1.pdf)  
  Keywords: image-to-video, video generation, physical, trajectory, i2v, physics  
- **[Omni2Vec: From Omni-Modal Language Models to Unified Embeddings](https://arxiv.org/abs/2612.09747v1)**  
  Authors: Xuan Lu, Haohang Huang, Qiang Li, Weixiong Lin, Anhao Zhao, Junlong Tong, Yuxuan Zhang, Rui Meng, Xiaoyu Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09747v1.pdf) | [![GitHub](https://img.shields.io/github/stars/EIT-NLP/Omni2Vec?style=social)](https://github.com/EIT-NLP/Omni2Vec)  
  Keywords: i2v, evaluation, distillation  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: diffusion transformer, evaluation, dit, video diffusion, image-to-video, video generation, long video, text-to-video  
- **[Different Students, Different Physics: Teacher-Student Comparisons on Physics-IQ Verified](https://arxiv.org/abs/2612.09119v1)**  
  Authors: Raghav Kachroo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09119v1.pdf)  
  Keywords: evaluation, image-to-video, physics, physical, distillation, benchmark, i2v, layout  
- **[SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916v1)**  
  Authors: Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06916v1.pdf)  
  Keywords: novel view, super-resolution, image-to-video, video enhancement, video restoration, temporal consistency, benchmark  
- **[SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567v1)**  
  Authors: Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li, Tao Li, Zilin Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06567v1.pdf)  
  Keywords: simulation, evaluation, dit, image-to-video, world model, physical, benchmark  
- **[LayersAsFrames: Image Layer Decomposition as Video Generation](https://arxiv.org/abs/2612.06004v1)**  
  Authors: Raghudeep Gadde, Manushree Vasu, Varun Jampani, Deepti Ghadiyaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06004v1.pdf)  
  Keywords: diffusion model, dit, image-to-video, video generation, i2v  
- **[Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation](https://arxiv.org/abs/2612.05475v1)**  
  Authors: Yu-Feng Chen, Wei-Han Chen, Chun-Shien Lu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05475v1.pdf)  
  Keywords: image-to-video, video generation, i2v, dit  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: simulation, physical simulation, dit, image-to-video, video generation, physical, human motion, benchmark, i2v, physics, dynamics  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: dit, video diffusion, denoising, trajectory, t2v, acceleration, i2v  

### Long Video Generation

*Showing the latest 50 out of 112 papers*

- **[Inference-Time Self-Aligned Drift for Few-Step Flow Matching](https://arxiv.org/abs/2612.11580v1)**  
  Authors: Shigui Li, Jian Xu, Wei Chen, Junmei Yang, Fei Wang, Daiguo Zhou, Delu Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11580v1.pdf)  
  Keywords: evaluation, dit, flow matching, video generation, temporal consistency, efficient  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, dit, film, distillation, interactive, long-form, t2v, streaming  
- **[StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration](https://arxiv.org/abs/2612.10628v1)**  
  Authors: Runguo Li, Zhixuan Liang, Xuhan Sheng, Hongye Yang, Dezhen Lu, Chuangqi Li, Fei Shen, Chuang Yang, Xiaoshuai Hao, Li Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10628v1.pdf)  
  Keywords: dit, video diffusion, video generation, distillation, acceleration, autoregressive  
- **[Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325v1)**  
  Authors: Kai Wu, Lesi Wei, Xinji Tan, Shuning Jia, Jiabo Zhan, Hao Yu, Chun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10325v1.pdf)  
  Keywords: evaluation, dit, flow matching, video diffusion, denoising, video generation, world model, trajectory, distillation, streaming, autoregressive  
- **[Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182v1)**  
  Authors: Dongze Wu, Litong Liu, Hongyu Xue, Jing Qi, Xuanzhou Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10182v1.pdf)  
  Keywords: diffusion model, dit, video diffusion, denoising, temporal consistency, text-to-video  
- **[Global Time, Local Blocks: Generating Minute-Long Videos from Action Schedules](https://arxiv.org/abs/2612.10133v1)**  
  Authors: Yang Chen, Chengsong Qu, Runting Li, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10133v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vibe-hust.github.io/timeweave_page)  
  Keywords: identity, long video, dit  
- **[Upshot: Measuring and Repairing Action Consequences in Game World Models](https://arxiv.org/abs/2612.09260v1)**  
  Authors: Xi He, Feiyu Du, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09260v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xh-xihe.github.io/upshot)  
  Keywords: diffusion model, video diffusion, world model, latent video, autoregressive  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: diffusion transformer, evaluation, dit, video diffusion, image-to-video, video generation, long video, text-to-video  
- **[Agent-Controlled Visual Memory for Video Generation](https://arxiv.org/abs/2612.09161v1)**  
  Authors: Sungheon Jeong, Ryozo Masukawa, Sanggeon Yun, Mohsen Imani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09161v1.pdf)  
  Keywords: video generation, identity, long video, dit  
- **[Draw Once, Tell the Story: Multi-Shot Video Generation from a Single Character Sketch](https://arxiv.org/abs/2612.09101v1)**  
  Authors: Arkaprabha Basu, Chaitat Utintu, Yi-Zhe Song  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09101v1.pdf)  
  Keywords: benchmark, video generation, identity, temporal consistency  

### Personalization & Customization

- **[EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning](https://arxiv.org/abs/2612.10496v1)**  
  Authors: Run Ling, Jing Wang, Jian Lu, Ao Ma, Ke Cao, Wei Feng, Zhanjie Zhang, Hao Wang, Jinghe Hu, Guibing Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10496v1.pdf)  
  Keywords: creative, video generation, identity, dit  
- **[Global Time, Local Blocks: Generating Minute-Long Videos from Action Schedules](https://arxiv.org/abs/2612.10133v1)**  
  Authors: Yang Chen, Chengsong Qu, Runting Li, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10133v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vibe-hust.github.io/timeweave_page)  
  Keywords: identity, long video, dit  
- **[MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation](https://arxiv.org/abs/2612.10066v1)**  
  Authors: Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10066v1.pdf)  
  Keywords: motion control, dit, video generation, trajectory, controllable, identity  
- **[Beyond People and Vehicles: Generalizable Video Re-Identification of Everyday Objects](https://arxiv.org/abs/2612.09282v1)**  
  Authors: Susim Roy, Nikhil Kumar Jangamreddy, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09282v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://susimroy.github.io/PAIReD-website)  
  Keywords: benchmark, identity  
- **[Agent-Controlled Visual Memory for Video Generation](https://arxiv.org/abs/2612.09161v1)**  
  Authors: Sungheon Jeong, Ryozo Masukawa, Sanggeon Yun, Mohsen Imani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09161v1.pdf)  
  Keywords: video generation, identity, long video, dit  
- **[Draw Once, Tell the Story: Multi-Shot Video Generation from a Single Character Sketch](https://arxiv.org/abs/2612.09101v1)**  
  Authors: Arkaprabha Basu, Chaitat Utintu, Yi-Zhe Song  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09101v1.pdf)  
  Keywords: benchmark, video generation, identity, temporal consistency  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: dit, video generation, talking head, identity, speech-driven  
- **[World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation](https://arxiv.org/abs/2612.08479v1)**  
  Authors: Zaiwang Gu, Yingzhi Xia, Yanyu Xu, Jun Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08479v1.pdf)  
  Keywords: simulation, world model, video generation, interactive, identity  
- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: diffusion model, video diffusion, denoising, camera control, video generation, video synthesis, identity  
- **[Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation](https://arxiv.org/abs/2612.05610v2)**  
  Authors: Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05610v2.pdf)  
  Keywords: benchmark, video generation, identity  

### Physical Understanding

*Showing the latest 50 out of 130 papers*

- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, world model, video generation, physical, trajectory, efficient, physics, dynamics  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: multi-view video, action-conditioned, dit, world model, video generation, architecture, physical, efficient, dynamics  
- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416v1)**  
  Authors: Tiancheng Zhao, Peng Liu, Yibo Ma, Chunxin Fang, Kyusong Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11416v1.pdf)  
  Keywords: benchmark, evaluation, physical  
- **[VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319v1)**  
  Authors: Yihan Su, Yuhao Quan, Xiaoyu Xiao, Haoran Zhang, Xubo Yang, Tao Huang, Wei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11319v1.pdf)  
  Keywords: simulation, evaluation, physical simulation, dit, video generation, world model, physical, physics-aware, benchmark, physics, dynamics  
- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: video editing, physical, dit  
- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531v1)**  
  Authors: Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10531v1.pdf)  
  Keywords: image-to-video, video generation, physical, trajectory, i2v, physics  
- **[MXI-PhysICL: Adapting Robotic Manipulation to Unseen Physics from Routine Interactions](https://arxiv.org/abs/2612.10457v1)**  
  Authors: Shihao Zhou, Feng Yan, Jialong Peng, Rongji Li, Lin Ma, Chao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10457v1.pdf)  
  Keywords: diffusion transformer, flow matching, video diffusion, physical, physics  
- **[Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification](https://arxiv.org/abs/2612.10183v1)**  
  Authors: Liming Wan, Lisheng Wen, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10183v1.pdf)  
  Keywords: dit, video generation, world model, physical, benchmark, physics  
- **[Different Students, Different Physics: Teacher-Student Comparisons on Physics-IQ Verified](https://arxiv.org/abs/2612.09119v1)**  
  Authors: Raghav Kachroo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09119v1.pdf)  
  Keywords: evaluation, image-to-video, physics, physical, distillation, benchmark, i2v, layout  
- **[EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation](https://arxiv.org/abs/2612.08581v1)**  
  Authors: Dake Zhong, Choo Sin Wai, Jingye Zhang, Zhifang Liu, Siyao Xiao, Zirong Ding, Yuhong Zhang, Kangjie Chen, Dongbin Zhang, Guorui Song, Guocun Wang, Peng Jiao, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08581v1.pdf)  
  Keywords: dit, denoising, video generation, physical, efficient  

### Surveys & Benchmarks

*Showing the latest 50 out of 238 papers*

- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: dit, video diffusion, world model, interactive, multi-modal, benchmark  
- **[Inference-Time Self-Aligned Drift for Few-Step Flow Matching](https://arxiv.org/abs/2612.11580v1)**  
  Authors: Shigui Li, Jian Xu, Wei Chen, Junmei Yang, Fei Wang, Daiguo Zhou, Delu Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11580v1.pdf)  
  Keywords: evaluation, dit, flow matching, video generation, temporal consistency, efficient  
- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416v1)**  
  Authors: Tiancheng Zhao, Peng Liu, Yibo Ma, Chunxin Fang, Kyusong Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11416v1.pdf)  
  Keywords: benchmark, evaluation, physical  
- **[VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319v1)**  
  Authors: Yihan Su, Yuhao Quan, Xiaoyu Xiao, Haoran Zhang, Xubo Yang, Tao Huang, Wei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11319v1.pdf)  
  Keywords: simulation, evaluation, physical simulation, dit, video generation, world model, physical, physics-aware, benchmark, physics, dynamics  
- **[Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325v1)**  
  Authors: Kai Wu, Lesi Wei, Xinji Tan, Shuning Jia, Jiabo Zhan, Hao Yu, Chun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10325v1.pdf)  
  Keywords: evaluation, dit, flow matching, video diffusion, denoising, video generation, world model, trajectory, distillation, streaming, autoregressive  
- **[TianMu-Video: Advancing the Quality-Cost Pareto Frontier in E-Commerce Video Generation](https://arxiv.org/abs/2612.10308v1)**  
  Authors: TianMu Team, Qi Wang, Hairui Peng, Junhan Liu, Mengze Wei, Libin Ma, Baokun Pan, Xing Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10308v1.pdf)  
  Keywords: video generation, evaluation, dit, distillation  
- **[How Much of a Retrieval Gain Is Noise?](https://arxiv.org/abs/2612.10224v1)**  
  Authors: Raghav Kachroo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10224v1.pdf)  
  Keywords: benchmark  
- **[Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification](https://arxiv.org/abs/2612.10183v1)**  
  Authors: Liming Wan, Lisheng Wen, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10183v1.pdf)  
  Keywords: dit, video generation, world model, physical, benchmark, physics  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: diffusion model, evaluation, dit, video diffusion, video synthesis, trajectory, video editing  
- **[ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders](https://arxiv.org/abs/2612.09748v1)**  
  Authors: Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09748v1.pdf)  
  Keywords: video diffusion, benchmark, diffusion model  

### Text-to-Video Generation

- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, dit, film, distillation, interactive, long-form, t2v, streaming  
- **[Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation](https://arxiv.org/abs/2612.10879v1)**  
  Authors: Yijing Cui, Conglang Zhang, Zihao Yang, Zhanpeng Ouyang, Zhiyu Shen, Kaicheng Zhang, Yanqi Bao, Weiqiang Ren, Qian Zhang, Zhen Dong, Zhengqing Chen, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10879v1.pdf)  
  Keywords: efficient, text-to-video, video generation, distillation  
- **[Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182v1)**  
  Authors: Dongze Wu, Litong Liu, Hongyu Xue, Jing Qi, Xuanzhou Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10182v1.pdf)  
  Keywords: diffusion model, dit, video diffusion, denoising, temporal consistency, text-to-video  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: diffusion transformer, evaluation, dit, video diffusion, image-to-video, video generation, long video, text-to-video  
- **[CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies](https://arxiv.org/abs/2612.08975v1)**  
  Authors: Xiangze Meng, Hua Xuan Qin, Rui Yu, Xinyue Wang, Anyi Rao, Pan Hui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08975v1.pdf)  
  Keywords: interactive, text-to-video, video generation, creative  
- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, simulation, world model, interactive, physics, robotics, text-to-video  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: diffusion model, video diffusion, world model, trajectory, distillation, streaming, dynamics, text-to-video, autoregressive  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: dit, video diffusion, denoising, trajectory, t2v, acceleration, i2v  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: evaluation, image-to-video, video generation, text-to-video, autoregressive  
- **[The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640v1)**  
  Authors: Hebao Zhu, Xun Lyu, Pu Ren, Dongxia Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04640v1.pdf)  
  Keywords: evaluation, dit, video generation, physical, physics, text-to-video  

### Video Editing

- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: video editing, physical, dit  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: diffusion model, evaluation, dit, video diffusion, video synthesis, trajectory, video editing  
- **[CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt](https://arxiv.org/abs/2612.09374v1)**  
  Authors: Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09374v1.pdf)  
  Keywords: dit, video generation, camera control, trajectory, video-to-video  
- **[AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199v1)**  
  Authors: Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08199v1.pdf)  
  Keywords: evaluation, dit, denoising, video generation, controllable, benchmark, video editing  
- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: dit, video editing, denoising, video generation, efficient, acceleration  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: diffusion transformer, evaluation, dit, film, video diffusion, multi-modal, benchmark, video editing, text-to-video  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: motion control, dit, video generation, video-to-video, camera control, trajectory, benchmark  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: video editing, video generation, dit, sound  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: evaluation, dit, video generation, benchmark, video editing  
- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**  
  Authors: Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40463v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://szy-young.github.io/vmedit)  
  Keywords: video editing, video generation, dit  

### Video Inpainting & Completion

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: simulation, dit, video generation, video prediction, world model, temporal consistency, benchmark, dynamics  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: efficient, video generation, video prediction, dynamics  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: dit, world model, video generation, video prediction, physical  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: diffusion transformer, video generation, video prediction, latent video, long video  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: evaluation, denoising, video generation, video prediction, trajectory, distillation, benchmark, efficient  
- **[G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2)**  
  Authors: Tianyuan Yuan, Baijun Ye, Shicheng Cao, Xing Nie, Xiaopeng Yu, Ke Dong, Zijie Zhao, Shenling Qiu, Yizhao Xu, Feiyang Xue, Haonan Liu, Haoyu Zhang, Haobo Jia, Zheng Liu, Bowen Zhang, Haodong Yang, Anqi Yang, Jiahui Niu, Yue Sun, Tailai Cheng, Jianpeng Yu, Yang Wen, Longhao Wei, Zibin Dong, Shiduo Zhang, Yicheng Liu, Hang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31822v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://www.galaxea-ai.com/model-g07.html)  
  Keywords: simulation, dit, video prediction, physical, benchmark  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, evaluation, video prediction  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 86 papers*

- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, world model, video generation, physical, trajectory, efficient, physics, dynamics  
- **[Coarse-to-Sparse Diffusion for Efficient Image and Video Generation](https://arxiv.org/abs/2612.10446v1)**  
  Authors: Howard Xiao, Weiwei Wu, Gordon Wetzstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10446v1.pdf)  
  Keywords: diffusion model, diffusion transformer, denoising, video generation, distillation, efficient  
- **[Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325v1)**  
  Authors: Kai Wu, Lesi Wei, Xinji Tan, Shuning Jia, Jiabo Zhan, Hao Yu, Chun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10325v1.pdf)  
  Keywords: evaluation, dit, flow matching, video diffusion, denoising, video generation, world model, trajectory, distillation, streaming, autoregressive  
- **[Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182v1)**  
  Authors: Dongze Wu, Litong Liu, Hongyu Xue, Jing Qi, Xuanzhou Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10182v1.pdf)  
  Keywords: diffusion model, dit, video diffusion, denoising, temporal consistency, text-to-video  
- **[JELLO: Learning to Loop Diffusion Transformers for Reward Alignment](https://arxiv.org/abs/2612.09015v1)**  
  Authors: Leo Zhu, Abhinav Shrivastava, Anirud Aggarwal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09015v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jello-diffusion.github.io)  
  Keywords: diffusion transformer, denoising, video generation, dit  
- **[GlanceAttn: Glance-Compensated Sparse Attention for Fast and Accurate Video Diffusion](https://arxiv.org/abs/2612.08952v1)**  
  Authors: Enhuai Liu, Yunke Wang, Chuyang Zhou, Yutong Wang, Chang Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08952v1.pdf)  
  Keywords: video diffusion, denoising, dit, diffusion transformer  
- **[EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation](https://arxiv.org/abs/2612.08581v1)**  
  Authors: Dake Zhong, Choo Sin Wai, Jingye Zhang, Zhifang Liu, Siyao Xiao, Zirong Ding, Yuhong Zhang, Kangjie Chen, Dongbin Zhang, Guorui Song, Guocun Wang, Peng Jiao, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08581v1.pdf)  
  Keywords: dit, denoising, video generation, physical, efficient  
- **[AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199v1)**  
  Authors: Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08199v1.pdf)  
  Keywords: evaluation, dit, denoising, video generation, controllable, benchmark, video editing  
- **[Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)**  
  Authors: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07941v1.pdf)  
  Keywords: architecture, dynamics, denoising, world model  
- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: diffusion model, video diffusion, denoising, camera control, video generation, video synthesis, identity  

### World Models & Simulation

*Showing the latest 50 out of 137 papers*

- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, world model, video generation, physical, trajectory, efficient, physics, dynamics  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: dit, video diffusion, world model, interactive, multi-modal, benchmark  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: multi-view video, action-conditioned, dit, world model, video generation, architecture, physical, efficient, dynamics  
- **[VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319v1)**  
  Authors: Yihan Su, Yuhao Quan, Xiaoyu Xiao, Haoran Zhang, Xubo Yang, Tao Huang, Wei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11319v1.pdf)  
  Keywords: simulation, evaluation, physical simulation, dit, video generation, world model, physical, physics-aware, benchmark, physics, dynamics  
- **[Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222v1)**  
  Authors: Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11222v1.pdf)  
  Keywords: world model, simulation, video generation, dit  
- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071v1)**  
  Authors: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11071v1.pdf)  
  Keywords: diffusion model, diffusion transformer, dit, film, distillation, interactive, long-form, t2v, streaming  
- **[Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325v1)**  
  Authors: Kai Wu, Lesi Wei, Xinji Tan, Shuning Jia, Jiabo Zhan, Hao Yu, Chun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10325v1.pdf)  
  Keywords: evaluation, dit, flow matching, video diffusion, denoising, video generation, world model, trajectory, distillation, streaming, autoregressive  
- **[Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification](https://arxiv.org/abs/2612.10183v1)**  
  Authors: Liming Wan, Lisheng Wen, Lei Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10183v1.pdf)  
  Keywords: dit, video generation, world model, physical, benchmark, physics  
- **[Upshot: Measuring and Repairing Action Consequences in Game World Models](https://arxiv.org/abs/2612.09260v1)**  
  Authors: Xi He, Feiyu Du, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09260v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xh-xihe.github.io/upshot)  
  Keywords: diffusion model, video diffusion, world model, latent video, autoregressive  
- **[CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies](https://arxiv.org/abs/2612.08975v1)**  
  Authors: Xiangze Meng, Hua Xuan Qin, Rui Yu, Xinyue Wang, Anyi Rao, Pan Hui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08975v1.pdf)  
  Keywords: interactive, text-to-video, video generation, creative  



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
