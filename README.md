# Zhaojie Chai

**Physics-Informed AI for Therapeutic Design and Discovery**

I am a Postdoctoral Research Associate in the [CRUNCH Group](https://sites.brown.edu/crunch-group/) of Prof. [George Em Karniadakis](https://sites.brown.edu/crunch-group/faculty/), Division of Applied Mathematics, Brown University. I obtained my Ph.D. from the University of Connecticut.

I develop physics-informed AI and multiscale computational models to understand disease mechanisms and advance therapeutic design and discovery. My work combines mechanistic simulation, scientific machine learning, and experimental or clinical data to infer biological parameters, quantify uncertainty, and predict cellular and tissue responses.

My current research builds on red blood cell biomechanics and blood rheology, including sickle cell and Gaucher disease, and extends toward evaluating drug efficacy and modeling medical devices. I use particle-based simulation and physics-informed learning to connect molecular and cellular processes with clinically relevant behavior. My longer-term goal is to develop predictive, interpretable AI methods for therapeutic design.

Related work includes particle methods (molecular dynamics and dissipative particle dynamics in LAMMPS on CPUs and GPUs), reinforcement learning and AI agents for science, complex fluids, and heat and mass transfer.

**Methods:** Scientific machine learning · PINNs / PIKANs · Neural networks · DeepONet · Deep reinforcement learning · AI agents · JAX · Dissipative particle dynamics · Molecular dynamics

[Website](https://zhaojiec.github.io) · [ORCID](https://orcid.org/0000-0001-6571-247X) · [LinkedIn](https://www.linkedin.com/in/zhaojiechai)

## Software

- [PINN-PIKAN-JAX-Crunch-George-Karniadakis](https://github.com/ZhaojieC/PINN-PIKAN-JAX-Crunch-George-Karniadakis): physics-informed neural networks (PINNs) and Kolmogorov-Arnold networks (PIKANs) in JAX that infer the parameters of a macrophage signaling model, with uncertainty quantification (*PNAS Nexus*, 2026).
- [ParticleGym-Crunch-George-Karniadakis](https://github.com/ZhaojieC/ParticleGym-Crunch-George-Karniadakis) ([documentation](https://zhaojiec.github.io/ParticleGym-Crunch-George-Karniadakis/)): physics-based particle simulations as fast reinforcement-learning environments in JAX, in 2D and 3D: crowds, games, swimmers, cells.
- [cellgemma-bench](https://github.com/ZhaojieC/cellgemma-bench) — Evaluate CellGemma prompt coverage, specificity and inference cost using stored responses. [Reproduce the preprint without a GPU](https://github.com/ZhaojieC/cellgemma-bench/tree/main/single_gene) · [BibTeX](https://github.com/ZhaojieC/cellgemma-bench/blob/main/CellGemma.bib)
- RBC-DPD-LAMMPS: a red blood cell model (dissipative particle dynamics) for LAMMPS, on CPUs and on one NVIDIA GPU, with five small examples (*Biophysical Journal*, 2026). The repository is currently private.
- [Drone-Encircle-Crunch-George-Karniadakis](https://github.com/ZhaojieC/Drone-Encircle-Crunch-George-Karniadakis): a multi-agent drone encirclement prototype built on ParticleGym.

## Publications

\* equal contribution

### Peer-reviewed

1. Quantifying the biophysical properties of red blood cells in Gaucher disease. **Zhaojie Chai**, Marine de Person, Pierre A. Buffet, Melanie Franco, George Em Karniadakis. *Biophysical Journal 125(23), 6766-6785, 2026*. [Pub](https://doi.org/10.1016/j.bpj.2026.10.021) [arXiv](https://arxiv.org/abs/2608.24021)
1. Quantifying the biophysical properties of stomatocytes in health and disease. **Zhaojie Chai**\*, Jianlu Zheng\*, He Li, Ming Dao, George Em Karniadakis. *Biophysical Journal 125(23), 6578-6601, 2026*. [Pub](https://doi.org/10.1016/j.bpj.2026.10.007) [arXiv](https://arxiv.org/abs/2606.05227)
1. A multiscale signaling-biophysical framework reveals mechanisms of macrophage-mediated RBC clearance in sickle cell and Gaucher disease. **Zhaojie Chai**\*, Nazanin Ahmadi Daryakenari\*, George Em Karniadakis. *PNAS Nexus 5(10), pgag348, 2026*. [Pub](https://doi.org/10.1093/pnasnexus/pgag348) [Physical Sciences Collection](https://academic.oup.com/pnasnexus/pages/physical-sciences-collection) [Code](https://github.com/ZhaojieC/PINN-PIKAN-JAX-Crunch-George-Karniadakis)
1. In silico biophysics and rheology of blood and red blood cells in Gaucher disease. **Zhaojie Chai**, Guansheng Li, Papa Alioune Ndour, Philippe Connes, Pierre A. Buffet, Melanie Franco, George Em Karniadakis. *PLOS Computational Biology 21(9), e1012705, 2025*. [Pub](https://doi.org/10.1371/journal.pcbi.1012705) [bioRxiv](https://doi.org/10.1101/2024.12.10.627687)
1. Dynamics of the axon plasma membrane skeleton. **Zhaojie Chai**, Shiju Gu, George Lykotrafitis. *Soft Matter 19(14), 2514-2528, 2023*. [Pub](https://doi.org/10.1039/d2sm01602h)
1. The periodic axon membrane skeleton leads to Na nanodomains but does not impact action potentials. **Zhaojie Chai**, Anastasios V. Tzingounis, George Lykotrafitis. *Biophysical Journal 121(18), 3334-3344, 2022*. [Pub](https://doi.org/10.1016/j.bpj.2022.08.027)
1. Deep reinforcement learning with a particle dynamics environment applied to emergency evacuation of a room with obstacles. Yihao Zhang, **Zhaojie Chai**, George Lykotrafitis. *Physica A 571, 125845, 2021*. [Pub](https://doi.org/10.1016/j.physa.2021.125845) [arXiv](https://arxiv.org/abs/2012.00065)

### Preprints

1. A stress-independent medium factor in red blood cell deformation in shear and extension. **Zhaojie Chai**, Hannah P. Palahnuk, Nicolas A. Tobin, Keefe B. Manning, George Em Karniadakis. *bioRxiv preprint, 2026*. [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.12.16.774335v1) [Data](https://zenodo.org/records/24538845)
1. Asking the Cell-Response Language Model CellGemma: Prompt Coverage, Specificity and Inference Cost. **Zhaojie Chai**, George Em Karniadakis. *bioRxiv preprint, 2026*. [Paper](https://doi.org/10.64898/2026.12.11.773294) · [Code and data](https://github.com/ZhaojieC/cellgemma-bench) · [BibTeX](https://github.com/ZhaojieC/cellgemma-bench/blob/main/CellGemma.bib)
1. Polymerization kinetics and the shape of sickled red cells. **Zhaojie Chai**\*, Jianlu Zheng\*, He Li, Ming Dao, George Em Karniadakis. *arXiv:2612.08288, 2026*. [arXiv](https://arxiv.org/abs/2612.08288)
1. Receptor abundance alone underpredicts red blood cell adhesion in Gaucher disease. **Zhaojie Chai**, Pierre A. Buffet, Melanie Franco, George Em Karniadakis. *arXiv:2611.27960, 2026*. [arXiv](https://arxiv.org/abs/2611.27960)
1. Splenic retention of echinocytes in stored blood and disease. **Zhaojie Chai**\*, Jianlu Zheng\*, He Li, Ming Dao, George Em Karniadakis. *arXiv:2611.16241, 2026*. [arXiv](https://arxiv.org/abs/2611.16241)
1. The typical red cell makes too little vacuole material for coalescence to build the large vacuoles of pocked cells. **Zhaojie Chai**\*, Jianlu Zheng\*, He Li, Ming Dao, George Em Karniadakis. *arXiv:2610.22646, 2026*. [arXiv](https://arxiv.org/abs/2610.22646)
1. Quantifying reticulocyte biomechanics in health and disease. **Zhaojie Chai**\*, Jianlu Zheng\*, He Li, Ming Dao, George Em Karniadakis. *arXiv:2607.21810, 2026*. [arXiv](https://arxiv.org/abs/2607.21810)
1. GRAFT-ATHENA: Self-improving agentic teams for autonomous discovery and evolutionary numerical algorithms. Juan Diego Toscano, **Zhaojie Chai**, George Em Karniadakis. *arXiv:2605.11117, 2026*. [arXiv](https://arxiv.org/abs/2605.11117)
1. A deep reinforcement learning model based on deterministic policy gradient for collective neural crest cell migration. Yihao Zhang, **Zhaojie Chai**, Yubing Sun, George Lykotrafitis. *arXiv:2007.03190, 2020*. [arXiv](https://arxiv.org/abs/2007.03190)
