
---
title: ""
summary: "Professional profile of Dr David Collins Owuor, genomic epidemiologist and bioinformatician working in pathogen genomics, molecular surveillance and public health."
date: 2026-11-24
type: landing

sections:
  # 1. Professional biography
  - block: resume-biography-3
    content:
      username: me
      text: ""
      button:
        url: uploads/resume.pdf
        text: 
      headings:
        about: Professional Summary
        education: Education
        interests: Interests
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  # 2. Selected publications
  - block: collection
    id: papers
    content:
      title: "Recent Publications"
      text: |
        [![ORCID](https://img.shields.io/badge/ORCID-0000--0002--7830--5475-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-7830-5475)

        <img src="/images/projects/ORCID.png"
             alt="ORCID"
             style="width:100%; max-width:800px; height:auto; display:block; margin:20px auto; border-radius:12px;">

        [👉 Explore my ORCID profile](https://orcid.org/0000-0002-7830-5475)
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: citation
      columns: 1
  
  # 3. Selected research projects
  - block: markdown
    id: github-projects
    content:
      title: "🥼 Featured Research Projects 🔬"
      text: |
        [![GitHub](https://img.shields.io/badge/GitHub-Explore%20all%20projects-181717?logo=github&logoColor=white)](https://github.com/DCollinsOwuor)

        ### 🦠 Poliovirus Genomic Epidemiology

        <img src="/images/projects/influenza.jpg"
             alt="Influenza Genomic Epidemiology"
             style="width:100%; max-width:800px; height:auto; display:block; margin:20px auto; border-radius:12px;">

        [👉 Explore my GitHub Repository](https://github.com/DCollinsOwuor/H1N1pdm09_Kenya_Phylodynamics)

    design:
      columns: 1

  # 4. Gemini AI
  - block: gemini-chat
    id: ask-ai
    content:
      title: 🧬 Ask My AI Research Assistant
      subtitle: Query my genomic epidemiology research, publications, experience, grants, and volunteering
      placeholder: Ask about poliovirus genomics, bioinformatics pipelines, or my CV...
   
---

