---
title: Wildfire Danger Prediction and Understanding With Deep Learning

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Spyros Kondylatos
- Ioannis Prapas
- Michele Ronco
- Ioannis Papoutsis
- Gustau Camps‐Valls
- María Piles
- Miguel‐Ángel Fernández‐Torres
- Nuno Carvalhais

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: ['Equal Contribution','Equal Contribution']

date: '2022-09-16'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2023-11-06T10:26:25.726964Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Geophysical Research Letters*'
publication_short: ''

doi: 10.1029/2022GL099368

abstract: Abstract Climate change exacerbates the occurence of extreme droughts and
  heatwaves, increasing the frequency and intensity of large wildfires across the
  globe. Forecasting wildfire danger and uncovering the drivers behind fire events
  become central for understanding relevant climate‐land surface feedback and aiding
  wildfire management. In this work, we leverage Deep Learning (DL) to predict the
  next day's wildfire danger in a fire‐prone part of the Eastern Mediterranean and
  explainable Artificial Intelligence (xAI) to diagnose model attributions. We implement
  DL models that capture the temporal and spatio‐temporal context, generalize well
  for extreme wildfires, and demonstrate improved performance over the traditional
  Fire Weather Index. Leveraging xAI, we identify the substantial contribution of
  wetness‐related variables and unveil the temporal focus of the models. The variability
  of the contribution of the input variables across wildfire events hints into different
  wildfire mechanisms. The presented methodology paves the way to more robust, accurate,
  and trustworthy data‐driven anticipation of wildfires. ,  Plain Language Summary
  Climate change drives the aggravation of wildfires globally. In this context, it
  is crucial to better predict and understand wildfires. Our work proposes methods
  to accurately forecast wildfire danger and hints into the mechanisms that drive
  it. We use Machine Learning (ML) to predict next‐day wildfire danger, using meteorological,
  vegetation, and human‐related data, improving the results of the widely used Fire
  Weather Index, which is based only on meteorological forecasts. We then look to
  understand what the models have learned and how the different conditioning factors
  contribute to the final prediction. We find that ML models focus more on soil moisture
  and relative humidity for their predictions. They also take into account the cumulative
  temperature and precipitation, as well as the last day's wind speed and the relative
  humidity in the 2 days preceding fire ignition. These associations lead to new,
  data‐driven ways to anticipate wildfires. ,  Key Points    When forecasting fires
  that lead to large burned areas, Deep Learning models indicate higher predictive
  skill than the Fire Weather Index   Soil moisture, Normalized Difference Vegetation
  Index, and weather are the most important predictors; changes in their importance
  across events reveal diverse wildfire types   Models' explainability uncovers physically‐consistent
  associations and temporal dynamics of the fire drivers

# Summary. An optional shortened abstract.
summary: ''

tags: [wildfires, deep learning, xAI]

# Display this page in a list of Featured pages?
featured: false

# Links
url_pdf: ''
url_code: 'https://github.com/Orion-AI-Lab/wildfire_forecasting'
url_dataset: 'https://zenodo.org/records/6475592'
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

categories: ['Code']

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

# Publication image
# Add an image named `featured.jpg/png` to your page's folder then add a caption below.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects: ['internal-project']` links to `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
links:
- name: URL
  url: https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2022GL099368
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.
