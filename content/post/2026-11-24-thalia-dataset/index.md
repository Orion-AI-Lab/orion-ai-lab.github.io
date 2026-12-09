---
title: "New paper: Thalia, a global multi-modal dataset for volcanic activity monitoring"
view: compact
date: 2026-11-24
profile: false
people: ["nikolas-papadopoulos", "nikolaos-ioannis-bountos", "maria-sdraka", "andreas-karavias", "ioannis-papoutsis"]
summary: "Thalia, our global multi-modal InSAR dataset for volcanic activity monitoring, is published in Machine Learning: Earth."

---

We are very happy to share that our paper **"Thalia: A Global, Multi-Modal Dataset for Volcanic Activity Monitoring"** has been published in Machine Learning: Earth (IOP Publishing)!

Only a fraction of the world's volcanoes are continuously monitored with ground instruments. Interferometric SAR (InSAR) can reveal ground deformation, but its data is hard to interpret without expertise, with atmospheric delays producing signals that look like real deformation.

Thalia builds on Hephaestus, a dataset previously developed in our lab. It is organised as 38 datacubes covering 44 volcanoes over 2014-2021, at about 100 m resolution, and combines InSAR phase and coherence with topography and atmospheric variables, plus expert annotations of deformation type, intensity and extent.

Alongside the full datacubes, we release a ready-to-use WebDataset version on Hugging Face. Our benchmark shows what Thalia makes possible, from detecting deformation events to delineating their extent, and time-series modelling that further improves delineation.

- [Paper](https://iopscience.iop.org/article/10.1088/3049-4753/aeb0aa)
- [Code](https://github.com/Orion-AI-Lab/Thalia)
- [Dataset](https://huggingface.co/datasets/orion-ai-lab/Thalia)

Authors: [Nikolas Papadopoulos](https://orionlab.space.noa.gr/author/nikolas-papadopoulos/), [Nikolaos Ioannis Bountos](https://orionlab.space.noa.gr/author/nikolaos-ioannis-bountos/), [Maria Sdraka](https://orionlab.space.noa.gr/author/maria-sdraka/), [Andreas Karavias](https://orionlab.space.noa.gr/author/andreas-karavias/), Gustau Camps-Valls and [Ioannis Papoutsis](https://orionlab.space.noa.gr/author/ioannis-papoutsis/)

Thalia is another step in RS Lab's mission to bring machine learning and Earth sciences closer together toward reliable, global-scale early warning for volcanic activity, a mission also reflected in our [Pluto project](https://ircai.org/top100/entry/pluto/), recognised among the IRCAI Global Top 100 AI projects of 2022.

_This work has received funding from the Horizon Europe [ThinkingEarth](/projects/thinkingearth/) and [MeDiTwin](/projects/meditwin/) projects._

[See the post on LinkedIn](https://www.linkedin.com/posts/rslab-ntua_thalia-volcanic-activity-activity-7530911666792718336-c1fP)
