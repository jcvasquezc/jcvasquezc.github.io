---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      # Title shown before your name in the heading only (publications use the plain name)
      name_prefix: Dr.
      # One-line positioning statement shown under your role
      tagline: Speech AI that works for every voice, and can be trusted.
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: 'Research'
      text: |-
        <div class="not-prose" style="position:relative;left:50%;transform:translateX(-50%);width:min(1100px,92vw);">
        My research is about trustworthy speech AI for real-world and atypical voices. I study four questions about a voice:
        <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
        <div class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-6 dark:border-gray-700 dark:bg-gray-800/50">
        <div class="mb-3 text-3xl">❤️</div>
        <p class="m-0 mb-1 text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">AI for Healthcare</p>
        <h3 class="m-0 mb-2 text-lg font-semibold leading-snug">What does a voice reveal about health?</h3>
        <p class="m-0 text-sm leading-relaxed text-gray-600 dark:text-gray-300">Speech, handwriting and gait biomarkers for patients affected by neurodegenerative and mental diseases.</p>
        <div class="mt-auto flex flex-wrap gap-2 pt-4">
        <a href="tags/pathological-speech-processing/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Pathological Speech Processing</a>
        <a href="tags/parkinsons-disease/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Parkinson's Disease</a>
        <a href="tags/alzheimers-disease/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Alzheimer's Disease</a>
        <a href="tags/gait-processing/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Gait Processing</a>
        <a href="tags/handwriting-processing/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Handwriting Processing</a>
        </div>
        </div>
        <div class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-6 dark:border-gray-700 dark:bg-gray-800/50">
        <div class="mb-3 text-3xl">🎙️</div>
        <p class="m-0 mb-1 text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">Speech & Multimodal AI</p>
        <h3 class="m-0 mb-2 text-lg font-semibold leading-snug">What was said?</h3>
        <p class="m-0 text-sm leading-relaxed text-gray-600 dark:text-gray-300">Multilingual ASR, generative speech and language models, speech-driven avatar animation.</p>
        <div class="mt-auto flex flex-wrap gap-2 pt-4">
        <a href="tags/automatic-speech-recognition/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Automatic Speech Recognition</a>
        <a href="tags/large-language-models/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Large Language Models</a>
        <a href="tags/facial-avatar-animation/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Facial Avatar Animation</a>
        </div>
        </div>
        <div class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-6 dark:border-gray-700 dark:bg-gray-800/50">
        <div class="mb-3 text-3xl">🙂</div>
        <p class="m-0 mb-1 text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">Emotion & HCI</p>
        <h3 class="m-0 mb-2 text-lg font-semibold leading-snug">How is it said?</h3>
        <p class="m-0 text-sm leading-relaxed text-gray-600 dark:text-gray-300">Emotion-aware, personalized, human-centered interaction.</p>
        <div class="mt-auto flex flex-wrap gap-2 pt-4">
        <a href="tags/emotion-recognition/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Emotion Recognition</a>
        <a href="tags/affective-computing/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Affective Computing</a>
        <a href="tags/human-machine-interaction/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Human Machine Interaction</a>
        </div>
        </div>
        <div class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-6 dark:border-gray-700 dark:bg-gray-800/50">
        <div class="mb-3 text-3xl">🛡️</div>
        <p class="m-0 mb-1 text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">Security & Biometrics</p>
        <h3 class="m-0 mb-2 text-lg font-semibold leading-snug">Who is speaking, and is it real?</h3>
        <p class="m-0 text-sm leading-relaxed text-gray-600 dark:text-gray-300">Voice anti-spoofing and speaker verification.</p>
        <div class="mt-auto flex flex-wrap gap-2 pt-4">
        <a href="tags/biometrics/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Biometrics</a>
        <a href="tags/antispoofing/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Antispoofing</a>
        <a href="tags/digital-security/" class="rounded-full border border-gray-300 px-3 py-1 text-xs no-underline hover:border-primary-500 hover:text-primary-600 dark:border-gray-600">Digital Security</a>
        </div>
        </div>
        </div>
        </div>
    design:
      columns: '1'

  - block: markdown
    id: awards
    content:
      title: 'Selected Awards'
      text: |-
        <div class="not-prose grid gap-4 sm:grid-cols-3">
        <a href="publications/vasquez-2026-vicomtech/" class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-5 no-underline hover:border-primary-500 dark:border-gray-700 dark:bg-gray-800/50">
        <span class="text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">ICASSP 2026</span>
        <span class="mt-1 text-base font-semibold leading-snug text-gray-900 dark:text-white">1st place, WildSpoof SASV Challenge</span>
        <span class="mt-1 text-sm text-gray-600 dark:text-gray-300">Spoofing-aware speaker verification against in-the-wild voice cloning and TTS attacks.</span>
        </a>
        <a href="publications/vasquez-2024-vicomtech/" class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-5 no-underline hover:border-primary-500 dark:border-gray-700 dark:bg-gray-800/50">
        <span class="text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">IberSPEECH 2024</span>
        <span class="mt-1 text-base font-semibold leading-snug text-gray-900 dark:text-white">Best system, Albayzín BBS-S2T Challenge</span>
        <span class="mt-1 text-sm text-gray-600 dark:text-gray-300">Bilingual Basque–Spanish code-switching speech recognition.</span>
        </a>
        <a href="publications/vasquez-2019-convolutional/" class="flex flex-col rounded-xl border border-gray-200 bg-gray-50 p-5 no-underline hover:border-primary-500 dark:border-gray-700 dark:bg-gray-800/50">
        <span class="text-xs font-semibold uppercase tracking-wide text-primary-600 dark:text-primary-400">CIARP 2018</span>
        <span class="mt-1 text-base font-semibold leading-snug text-gray-900 dark:text-white">Best Paper Award</span>
        <span class="mt-1 text-sm text-gray-600 dark:text-gray-300">Deep learning to assess Parkinson's disease from speech.</span>
        </a>
        </div>
        <p class="mt-4 text-center text-sm"><a class="text-primary-600 hover:underline" href="experience/#awards">All awards and grants →</a></p>
    design:
      columns: '1'
      css_class: 'max-w-5xl mx-auto px-4'

  - block: tag_cloud
    id: tags
    content:
      title: Research Topics & Keywords
      # Taxonomy to display: tag or category
      taxonomy: tag
    design:
      columns: '1'
      spacing:
        padding: ['20px', '0', '40px', '0']
      # 'clear-both' ensures it renders cleanly below any floated sections above
      css_class: 'clear-both max-w-5xl mx-auto px-4'

  - block: collection
    id: publications
    content:
      title: Featured Publications
      count: 6
      filters:
        folders:
          - publications
        featured_only: true
    design:
      show_read_time: false
      view: article-grid
      columns: 3
  - block: collection
    content:
      title: Recent Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation


  - block: collection
    id: projects
    content:
      title: Recent Projects
      count: 6
      filters:
        folders:
          - projects
    design:
      show_read_time: false
      view: article-grid
      columns: 3
  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: ''
      page_type: blog
      count: 3
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      columns: '1'
      view: card
      show_read_time: false
      spacing:
        padding: ['20px', '0', '20px', '0']

---
