# Data Science Portfolio — WANG MENGCHEN (MC641561)

A responsive static portfolio website for the CISC7204 Data Science and Data
Visualization course, University of Macau. It presents selected regression and
visualization projects, their research questions, findings, limitations, and
links to the corresponding public repositories.

## Structure

```
data-science-portfolio/
├── index.html            # Single-page portfolio (the GitHub Pages site)
├── README.md
├── .nojekyll             # Disable Jekyll processing for plain static HTML
└── assets/
    ├── data-fieldnotes.png
    ├── house_boxplot.png
    ├── house_regplot.png
    ├── insurance_smoker.png
    └── auto_sales.png
```

## Project repositories linked from this site

- House Sale Price Prediction (featured project):
  <https://github.com/wangmengchen1/data-science-project>
- Assignment 01 work:
  <https://github.com/wangmengchen1/CISC7204-Assignment01-MC641561>
- Assignment 02 work:
  <https://github.com/wangmengchen1/CISC7204-MC641561-2026GitHub>

## Local preview

Open `index.html` directly in a browser, or run a local server:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000/>.

## Deployment (GitHub Pages)

1. Push this repository to GitHub as `data-science-portfolio`.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select
   branch `main` and folder `/ (root)`, then save.
4. The live site is published at
   <https://wangmengchen1.github.io/data-science-portfolio/>.

## Responsible sharing

No passwords, API keys, personal data, or restricted datasets are committed in
this repository. Course datasets are used for educational purposes only.
