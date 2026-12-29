name: Bug Report
description: Report a reproducible bug in Schenary (API, Web/PWA, Desktop Island, or Database).
title: "fix: "
labels:
  - bug
body:
  - type: markdown
    attributes:
      value: |
        Thanks for reporting a bug!

        **Security warning:** If this is a security vulnerability, **do not** open a public issue. Please report it privately via [Security Advisories](https://github.com/andi-nugroho/schenary-api/security/advisories/new) or follow [SECURITY.md](https://github.com/andi-nugroho/schenary-api/blob/main/SECURITY.md).

        Never paste secrets, API keys, JWT tokens, or real `DATABASE_URL` values in this form.

  - type: dropdown
    id: surface
    attributes:
      label: Affected Surface
      description: Which part of the repository is affected?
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
    id: description
    attributes:
      label: Description
      description: A clear and concise summary of what happened.
      placeholder: Describe the bug clearly...
    validations:
      required: true

  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      description: Exact steps needed to reproduce the issue.
      placeholder: |
        1. Go to '...'
        2. Send / click '...'
        3. Observe '...'
    validations:
      required: true

  - type: textarea
    id: expected
    attributes:
      label: Expected Behavior
      description: What did you expect to happen instead?
    validations:
      required: true

  - type: textarea
    id: environment
    attributes:
      label: Environment
      description: Share relevant runtime and device details.
      placeholder: |
        - OS: (e.g. Windows 11, macOS 15, Android 15, iOS 18)
        - Browser / Client: (e.g. Edge, Chrome, Safari PWA, Desktop Island v0.1.1)
        - Runtime versions: (e.g. Rust 1.100, Node 22, ffmpeg version)
        - Timezone: (e.g. Asia/Jakarta, Asia/Makassar)
    validations:
      required: false

  - type: textarea
    id: logs
    attributes:
      label: Logs or Screenshots
      description: Optional error messages, HTTP status codes, or screenshots (redact all secrets and personal data).
      render: text
    validations:
      required: false

  - type: checkboxes
    id: confirm
    attributes:
      label: Checklist
      options:
        - label: I have removed all secrets, tokens, keys, and private URLs from this report.
          required: true
        - label: I have verified this is not a security vulnerability (otherwise reported privately).
          required: true
