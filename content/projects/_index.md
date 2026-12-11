---
title: 'Projects'
date: 2024-05-19
type: landing

# Hide '… min read' on project pages
cascade:
  - target:
      kind: page
    params:
      reading_time: false

# Page sections
sections:
  - block: collection
    content:
      title: Selected Projects
      text: A selection of the research projects I have worked on, with my role, period and funder. Speech-based health assessment, which started with TAPAS, remains an active line of my work (see my 2026 papers on syllable stress in pathological and second-language speech).
      count: 0  # 0 displays all projects. (Change to a specific number like 12 or 20 if you prefer a limit).
      filters:
        folders:
          - projects
    design:
      view: article-grid
      fill_image: false
      columns: '3'
      show_date: false
      show_read_time: false
      show_read_more: false
---