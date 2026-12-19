# OpenEditor

Block-based engineering document editor with branching, schema validation, multi-agent review, cross-doc drift scanning, and GitHub repo storage.

The built app is published on the `editor` branch and served with GitHub Pages: https://tonyorg.github.io/OpenEditor/

## GitHub storage

In the app, open **Model & Privacy settings → GitHub Storage** and enter owner, repo, branch, folder and a fine-grained token with **Contents: Read and write** on that repo only. Docs are committed as `<folder>/<doc-id>.json`. The token and Gemini key stay in your browser's local storage.
