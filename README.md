# Rahil Halai · Interactive ID Badge

A single-page personal profile styled as a hanging ID badge. Built for internship applications. It flips to show selected projects.

**Live site:** [rahilhalai.in](https://rahilhalai.in)

## Features

- Hanging badge with a strap and a swing-in animation
- 3D card flip between the profile and a projects view
- Light and dark themes. It follows your system setting, and your choice is saved.
- One-click "Copy Email" and resume download
- Live Mumbai local time
- Responsive layout for mobile, tablet and desktop
- Respects `prefers-reduced-motion`
- No frameworks, no build step, no dependencies

## Featured projects

| Project | Stack |
| --- | --- |
| NLP-Based Startup and Investor Matching Platform: SBERT semantic matching, plus a fine-tuned English–Hindi model (BLEU 28.83 → 52.81) | Python, Flask, React, PyTorch |
| MoneyPlanAI, AI-Powered Financial Advisor: published research with loan eligibility, credit score and retirement planning modules | Flutter, FastAPI, Firebase, Random Forest |
| Banking Transaction Analytics ETL Pipeline | Python, Pandas, PostgreSQL, Streamlit |

## Project structure

```
.
├── index.html   # Markup, styles and scripts in one file
├── rahil.png    # Profile photo
└── resume.pdf   # Downloadable resume
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy

The site is static, so any static host works. Examples: GitHub Pages, Vercel, Netlify.

For GitHub Pages: go to **Settings → Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.

## Contact

- Email: [halairahil7@gmail.com](mailto:halairahil7@gmail.com)
- GitHub: [@RahilHalai7](https://github.com/RahilHalai7)
- Portfolio: [rahilhalai.in](https://rahilhalai.in)
