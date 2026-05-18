# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Machine Learning for Beginners — Microsoft's 12-week, 26-lesson curriculum covering classic ML with Python (Scikit-learn) and R. Educational content, not production code. Clarity over optimization.

## Key Commands

### Python Lessons
```bash
jupyter notebook notebook.ipynb          # Open a lesson notebook
pip install scikit-learn pandas numpy matplotlib seaborn  # Core ML deps
```

### R Lessons
```bash
# In R console: install.packages(c("tidyverse", "tidymodels", "caret"))
# R files are in solution/R/ as .rmd or .ipynb
```

### Quiz App (quiz-app/)
```bash
npm install && npm run serve   # Dev server at :8080
npm run build                  # Production build
npm run lint                   # Lint and auto-fix
```

### Documentation
```bash
docsify serve                  # Docs site at :3000
npm run convert                # Generate PDF
```

## Architecture

9 topic directories (`1-Introduction/` through `9-Real-World/`) each containing numbered lesson subfolders. Every lesson follows the same structure:

```
lesson-folder/
├── README.md           # Lesson content (markdown)
├── notebook.ipynb      # Python Jupyter notebook
├── assignment.md       # Practice exercises
├── solution/
│   ├── Python/         # Python solutions
│   └── R/              # R solutions (.rmd/.ipynb)
└── images/             # Visual assets
```

Other key directories:
- `quiz-app/` — Vue.js 3 quiz application (pre/post-lesson assessments)
- `translations/` and `translated_images/` — **auto-generated, do not edit manually**
- `sketchnotes/` — Visual learning aids
- `3-Web-App/` — Flask web app for ML model deployment

## Important Conventions

- **Translations are automated** via Co-op Translator GitHub Actions. Never manually edit files in `translations/` or `translated_images/`.
- **PR title format**: `[Section] Brief description` (e.g., `[Regression] Fix typo in lesson 5`)
- Lessons are self-contained and can be completed independently
- Python code follows PEP 8; notebooks should include markdown cells explaining concepts
- The remote `origin` points to `microsoft/ML-For-Beginners` (read-only). Push to `myfork` (`XiangCao1998/ML-For-Beginners`) instead. Working branch is `learning`.

## CI/CD

- `stale.yml` — auto-closes stale issues/PRs
- `lock.yml` — locks closed issues
- Translation workflow runs on push to `main` — not relevant for fork workflow
