# Awesome Vision-Language-Action (VLA) Model Papers

In this page, I provide a curated list of influential papers on Vision-Language-Action models for robotics and embodied AI. VLA models combine visual perception, language understanding, and action generation to enable robots to follow natural language instructions and generalize across tasks and environments. If there is a paper missing here, please open an issue or submit a pull request, and I would be happy to include it in this list.

# Background

Vision-Language-Action models represent a paradigm shift in robot learning — from task-specific policies to generalist models that leverage internet-scale pre-training. By unifying vision, language, and action within a single framework, VLAs aim to produce robot policies that generalize across diverse tasks, objects, embodiments, and environments. The field has seen rapid progress since 2022, with models scaling from single-task control to open-world manipulation.

# Table of Contents
[1. Foundational VLA Models](#foundational)
[2. Open-Source Generalist Policies](#generalist)
[3. Flow & Diffusion-Based Action Models](#diffusion)
[4. Efficient & Lightweight VLAs](#efficient)
[5. Reasoning-Enhanced VLAs](#reasoning)
[6. Spatial & 3D-Aware VLAs](#spatial)
[7. Language-Conditioned Planning & Control](#planning)
[8. Data, Benchmarks & Cross-Embodiment](#data)
[9. VLA Surveys](#surveys)

---

### 1. Foundational VLA Models <a name="foundational"></a>
* [RT-1: Robotics Transformer for real-world control at scale](https://arxiv.org/abs/2212.06817) (RSS, 2023)
* [RT-2: Vision-language-action models transfer web knowledge to robotic control](https://arxiv.org/abs/2307.15818) (CoRL, 2023)
* [PaLM-E: An embodied multimodal language model](https://arxiv.org/abs/2303.03378) (ICML, 2023)
* [A Generalist Agent (Gato)](https://arxiv.org/abs/2205.06175) (TMLR, 2022)
* [RT-H: Action hierarchies using language](https://arxiv.org/abs/2403.01823) (arXiv, 2024)
* [Octo: An open-source generalist robot policy](https://arxiv.org/abs/2405.12213) (RSS, 2024)

### 2. Open-Source Generalist Policies <a name="generalist"></a>
* [OpenVLA: An open-source vision-language-action model](https://arxiv.org/abs/2406.09246) (CoRL, 2024)
* [CrossFormer: Scaling cross-embodied learning — one policy for manipulation, navigation, locomotion and aviation](https://arxiv.org/abs/2408.11812) (CoRL, 2024)
* [RoboFlamingo: Vision-language foundation models as effective robot imitators](https://arxiv.org/abs/2311.01378) (ICLR, 2024)
* [HPT: Heterogeneous pre-trained transformers for generalist robotic control](https://arxiv.org/abs/2409.20537) (arXiv, 2024)
* [GR-2: A generative video-language-action model with web-scale knowledge for robot manipulation](https://arxiv.org/abs/2410.06158) (arXiv, 2024)
* [RoboVLM: Vision-language models for robotic manipulation](https://arxiv.org/abs/2410.07600) (arXiv, 2024)

### 3. Flow & Diffusion-Based Action Models <a name="diffusion"></a>
* [π₀: A vision-language-action flow model for general robot control](https://arxiv.org/abs/2410.24164) (arXiv, 2024)
* [π₀.₅: A vision-language-action model with open-world generalization](https://arxiv.org/abs/2504.16054) (arXiv, 2025)
* [Diffusion Policy: Visuomotor policy learning via action diffusion](https://arxiv.org/abs/2303.04137) (RSS, 2023)
* [ALOHA Unleashed: A simple recipe for robot dexterity](https://arxiv.org/abs/2410.13126) (arXiv, 2024)
* [Scaling Diffusion Transformer for generalist visual-language-action learning](https://arxiv.org/abs/2410.15959) (arXiv, 2024)
* [3D Diffusion Policy: Generalizable visuomotor policy learning via simple 3D representations](https://arxiv.org/abs/2403.03954) (RSS, 2024)
* [Learning fine-grained bimanual manipulation with low-cost hardware (ACT)](https://arxiv.org/abs/2304.13705) (RSS, 2023)

### 4. Efficient & Lightweight VLAs <a name="efficient"></a>
* [TinyVLA: Towards fast, data-efficient vision-language-action models for robotic manipulation](https://arxiv.org/abs/2409.12514) (arXiv, 2024)
* [OpenVLA-OFT: Fine-tuning vision-language-action models — optimizing speed and success](https://arxiv.org/abs/2502.19645) (arXiv, 2025)
* [A survey on efficient vision-language-action models](https://arxiv.org/abs/2510.24795) (arXiv, 2025)
* [GRAPE: Generalizing robot policy via preference alignment](https://arxiv.org/abs/2411.19309) (arXiv, 2024)

### 5. Reasoning-Enhanced VLAs <a name="reasoning"></a>
* [ECoT: Robotic control via embodied chain-of-thought reasoning](https://arxiv.org/abs/2407.08693) (CoRL, 2024)
* [TraceVLA: Visual trace prompting enhances spatial-temporal awareness for generalist robotic policies](https://arxiv.org/abs/2412.10345) (arXiv, 2024)
* [CogACT: A foundational vision-language-action model for synergizing cognition and action in robotic manipulation](https://arxiv.org/abs/2411.19650) (arXiv, 2024)
* [Embodied GPT: Vision-language pre-training via embodied chain of thought](https://arxiv.org/abs/2305.15021) (NeurIPS, 2023)
* [ManipLLM: Embodied multimodal large language model for object-centric robotic manipulation](https://arxiv.org/abs/2312.16217) (CVPR, 2024)

### 6. Spatial & 3D-Aware VLAs <a name="spatial"></a>
* [SpatialVLA: Exploring spatial representations for visual-language-action models](https://arxiv.org/abs/2501.15830) (arXiv, 2025)
* [3D-VLA: A 3D vision-language-action generative world model](https://arxiv.org/abs/2403.09631) (ICML, 2024)
* [RoboPoint: A vision-language model for spatial affordance prediction for robotics](https://arxiv.org/abs/2406.10721) (CoRL, 2024)
* [SuSIE: Zero-shot robotic manipulation with iterative visual-language grounding](https://arxiv.org/abs/2404.04474) (arXiv, 2024)

### 7. Language-Conditioned Planning & Control <a name="planning"></a>
* [SayCan: Do as I can, not as I say — grounding language in robotic affordances](https://arxiv.org/abs/2204.01691) (CoRL, 2022)
* [CLIPort: What and where pathways for robotic manipulation](https://arxiv.org/abs/2109.12098) (CoRL, 2022)
* [VIMA: General robot manipulation with multimodal prompts](https://arxiv.org/abs/2210.03094) (ICML, 2023)
* [UniPi: Learning universal policies via text-guided video generation](https://arxiv.org/abs/2302.00111) (NeurIPS, 2023)
* [LLARVA: Vision-action instruction tuning enhances robot learning](https://arxiv.org/abs/2406.11815) (arXiv, 2024)
* [Code as Policies: Language model programs for embodied control](https://arxiv.org/abs/2209.07753) (ICRA, 2023)

### 8. Data, Benchmarks & Cross-Embodiment <a name="data"></a>
* [Open X-Embodiment: Robotic learning datasets and RT-X models](https://arxiv.org/abs/2310.08864) (ICRA, 2024)
* [RoboCasa: Large-scale simulation of everyday tasks for generalist robots](https://arxiv.org/abs/2406.02523) (RSS, 2024)
* [LIBERO: Benchmarking knowledge transfer for lifelong robot learning](https://arxiv.org/abs/2306.03310) (NeurIPS, 2023)
* [SimplerEnv: Simulated manipulation policy evaluation environments for real robot setups](https://arxiv.org/abs/2405.05941) (arXiv, 2024)
* [DROID: A large-scale in-the-wild robot manipulation dataset](https://arxiv.org/abs/2403.12945) (RSS, 2024)

### 9. VLA Surveys <a name="surveys"></a>
* [A survey on vision-language-action models for embodied AI](https://arxiv.org/abs/2405.14093) (arXiv, 2024)
* [Large VLM-based vision-language-action models for robotic manipulation: A survey](https://arxiv.org/abs/2508.13073) (arXiv, 2025)
* [Vision-language-action models for robotics: A survey](https://vla-survey.github.io/) (arXiv, 2025)
