---
title: Wildfire Spread Forecasting With Deep Learning
authors:
- Nikolaos Anastasiou
- Spyros Kondylatos
- Ioannis Papoutsis
date: '2026-04-01'
publishDate: '2025-09-24T07:23:04.817650Z'
publication_types:
- article-journal
publication: '*IEEE Access* (IEEE GRSS Article of the Week)'
doi: 10.1109/ACCESS.2026.3679978
abstract: Accurate prediction of wildfire spread is crucial for effective risk management,
  emergency response, and strategic resource allocation. In this study, we present
  a deep learning (DL)-based framework for forecasting the final extent of burned
  areas, using data available at the time of ignition. We leverage a spatio-temporal
  dataset that covers the Mediterranean region from 2006 to 2022, incorporating remote
  sensing data, meteorological observations, vegetation maps, land cover classifications,
  anthropogenic factors, topography data, and thermal anomalies. To evaluate the influence
  of temporal context, we conduct an ablation study examining how the inclusion of
  pre- and post-ignition data affects model performance, benchmarking the temporal-aware
  DL models against a baseline trained exclusively on ignition-day inputs. Our results
  indicate that multi-day observational data substantially improve predictive accuracy.
  Particularly, the best-performing model, incorporating a temporal window of four
  days before to five days after ignition, improves both the F1 score and the Intersection
  over Union by almost 5% in comparison to the baseline on the test dataset. We publicly
  release our dataset and models to enhance research into data-driven approaches for
  wildfire modeling and response.
tags:
- Computer Science - Machine Learning
- Computer Science - Computer Vision and Pattern Recognition
links:
- name: URL
  url: https://ieeexplore.ieee.org/document/11471730/
- name: arXiv
  url: https://arxiv.org/abs/2505.17556
url_code: 'https://github.com/Orion-AI-Lab/WildFireSpread'
categories: ['Code']
---
