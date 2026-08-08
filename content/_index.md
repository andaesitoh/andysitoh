---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Biography
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: skills
    content:
      title: Skills
      text: ''
      # Choose a user to display skills from (a folder name within `content/authors/`)
      username: admin
    design:
      columns: '1'
  - block: experience
    content:
      title: Experience
      date_format: Jan 2006
      items:
        - title: Doctorate Student, Austin Health
          company: University of Melbourne
          company_url: 'https://www.unimelb.edu.au'
          location: Melbourne, Australia
          date_start: '2022-01-01'
          date_end: '2026-08-01'
          description: |2-
              Thesis: Arbitrary Associative Memory in Temporal Lobe Epilepsy with Hippocampal Sclerosis. 
        - title: Research Psychologist (Level B1), Heidelberg
          company: Austin Health
          company_url: 'https://www.austin.org.au'
          location: Melbourne, Australia
          date_start: '2025-08-01'
          date_end: ''
          description: |2-
              Co-authoring a scoping review synthesising evidence on the role of psychologists in public hospital settings, with implications for workforce planning and service design.
        - title: Research Assistant, Cognition Laboratory
          company: Florey Institute of Neuroscience and Mental Health
          company_url: 'https://florey.edu.au'
          location: Melbourne, Australia
          date_start: '2024-07-01'
          date_end: '2026-08-15'
          description: |2-
              Generating cognitive phenotyping data for the Australian Epilepsy Project by administering a standardised neuropsychological battery, contributing to one of the largest national epilepsy research programmes.
        - title: Data Science Research Assistant (Level A4), Headspace
          company: Orygen Youth Health
          company_url: 'https://www.orygen.org.au'
          location: Melbourne, Australia
          date_start: '2023-03-01'
          date_end: ''
          description: |2-
              Developed a machine learning pipeline using support vector machines to predict transition to first-episode psychosis in over 1,000 ultra-high-risk youth, using routinely collected clinical data to support scalable early-intervention decision-making.
        - title: Provisional Psychologist, Clinical Placements
          company: Austin Hospital, Royal Melbourne Hospital & Royal Children's Hospital
          company_url: ''
          location: Melbourne, Australia
          date_start: '2023-04-01'
          date_end: '2024-06-01'
          description: |2-
              Independently completed the full neuropsychological assessment cycle for approximately 50 patients across paediatric, adult, and older-adult populations, differentiating neurodegenerative, vascular, psychiatric, and neuroinflammatory presentations.
        - title: Tutor
          company: University of Melbourne
          company_url: 'https://www.unimelb.edu.au'
          location: Melbourne, Australia
          date_start: '2022-01-01'
          date_end: ''
          description: |2-
              Teaching neuropsychology, research methods, and clinical skills across six undergraduate and postgraduate subjects, averaging 50 students per semester with consistently positive evaluations.
    design:
      columns: '2'
  - block: accomplishments
    content:
      # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
      title: 'Accomplish&shy;ments'
      subtitle:
      # Date format: year-only, since exact months aren't tracked for these
      date_format: '2006'
      items:
        - title: MSPS Tutor Excellence Award
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2025-01-01'
          date_end: ''
          description: ''
          icon: award
          certificate_url: ''
          url: ''
        - title: Melbourne Research Scholarship
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2022-01-01'
          date_end: ''
          description: ''
          icon: award
          certificate_url: ''
          url: ''
        - title: Jeff Pressing Prize (Best Cognitive Psychology Thesis)
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2021-01-01'
          date_end: ''
          description: ''
          icon: award
          certificate_url: ''
          url: ''
        - title: Australian Psychological Society Prize (Valedictorian)
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2021-01-01'
          date_end: ''
          description: ''
          icon: award
          certificate_url: ''
          url: ''
        - title: Dwight Final Assessment Prize (Best Thesis)
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2021-01-01'
          date_end: ''
          description: ''
          icon: award
          certificate_url: ''
          url: ''
        - title: "Dean's Honours Roll (Top 1.5% of students)"
          organization: University of Melbourne
          organization_url: 'https://www.unimelb.edu.au'
          date_start: '2018-01-01'
          date_end: '2021-12-31'
          description: ''
          icon: award
          certificate_url: ''
          url: ''
    design:
      columns: '2'
  - block: collection
    id: publications
    content:
      title: Publications
      filters:
        folders:
          - publication
    design:
      columns: '2'
      view: card
  - block: contact
    id: contact
    content:
      title: Contact
      subtitle:
      text: |-
        Feel free to reach out via email or connect on LinkedIn.
      # Contact (add or remove contact options as necessary)
      email: andy.sitoh@unimelb.edu.au
      phone: '+61 435 777 355'
      contact_links:
        - icon: linkedin
          icon_pack: fab
          name: Connect on LinkedIn
          link: 'https://www.linkedin.com/in/andysitoh/'
      # Automatically link email and phone or display as text?
      autolink: true
      # Email form provider
      form:
        provider: netlify
        formspree:
          id:
        netlify:
          # Enable CAPTCHA challenge to reduce spam?
          captcha: false
    design:
      columns: '2'
---
