name: Feature Request
description: Propose a new feature, improvement, or workflow enhancement for Schenary.
title: "feat: "
labels:
  - enhancement
body:
  - type: markdown
    attributes:
      value: |
        Thanks for suggesting an improvement to Schenary! Please describe the problem clearly so we can evaluate how it fits the single-user design and architecture.

  - type: dropdown
    id: surface
    attributes:
      label: Affected Surface
      description: Which part(s) of the project would this feature touch?
      multiple: true
      options:
        - "api (Rust / Axum)"
        - "web (Next.js / PWA)"
        - "desktop (Tauri v2 Island)"
        - "supabase (Migrations / RLS)"
        - "docker / deployment"
        - "docs"
    validations:
      required: true

  - type: textarea
    id: problem
    attributes:
      label: Problem Statement
      description: What problem or limitation are you running into?
      placeholder: I'm trying to ... but currently ...
    validations:
      required: true

  - type: textarea
    id: solution
    attributes:
      label: Proposed Solution
      description: Describe how you envision this working (UI, API contract, scheduling rule, etc.).
    validations:
      required: true

  - type: textarea
    id: alternatives
    attributes:
      label: Alternatives Considered
      description: Any workarounds or alternative approaches you've thought about.
    validations:
      required: false

  - type: textarea
    id: context
    attributes:
      label: Additional Context
      description: Mockups, examples, or references to existing docs (`docs/PRD.md`, `docs/DESIGN.md`, etc.).
    validations:
      required: false
