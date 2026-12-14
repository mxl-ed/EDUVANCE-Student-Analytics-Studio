<div align="center">

<img src="assets/eduvance-banner.svg" alt="EDUVANCE — Student Analytics Studio" width="100%">

### Make every student story count.

**EDUVANCE** is a browser-based student analytics workspace for exploring academic datasets, understanding data quality, applying transparent cleaning operations, and communicating evidence through interactive visualizations.

<a href="https://mxl-ed.github.io/EDUVANCE-Student-Analytics-Studio/" target="_blank"><strong>🚀 OPEN LIVE APPLICATION</strong></a> · [View source on GitHub](https://github.com/mxl-ed/EDUVANCE-Student-Analytics-Studio)

</div>

---

## Project overview

Student performance is shaped by multiple interacting factors. EDUVANCE provides an approachable analytical workflow for inspecting academic records, preparing data, exploring distributions and relationships, and documenting observations without hiding the underlying data.

This repository currently ships as a static web application. Dataset processing happens locally in the user's browser; uploaded files are not sent to a server.

## Features

- CSV upload with file validation and helpful parsing errors.
- Included clearly labeled **synthetic demonstration dataset**.
- Dataset overview: row/column counts, missing values, duplicate rows, field types.
- Searchable and sortable dataset preview with pagination.
- Data cleaning: missing-value imputation/removal, duplicate removal, type conversion, row filtering, and numeric outlier review/removal.
- Before/after dataset quality summaries and cleaned CSV download.
- Exploratory statistics, category frequencies, correlations, and distributions.
- Data-driven visualization studio with selectable columns and chart types.
- Evidence-focused insights generated from the currently loaded dataset.
- Project methodology and exportable project report.
- Responsive dark interface, optional light theme, keyboard-accessible controls, and reduced-motion support.

## Run locally

No build step or package installation is required.

1. Clone the repository.
2. Open `index.html` in a modern browser, or start a local static server:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Live application

**Launch EDUVANCE:** https://mxl-ed.github.io/EDUVANCE-Student-Analytics-Studio/

The link above is the GitHub Pages address for this repository. If it does not open yet, check **Settings → Pages** and confirm the deployment source is GitHub Actions.

## Deployment

A GitHub Actions workflow in `.github/workflows/deploy.yml` publishes the static site to GitHub Pages on pushes to `main`.

To enable it, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. The live URL is only considered verified after the workflow succeeds and the deployed site is opened successfully.

## Data and privacy

The built-in academic dataset is synthetic and is included only to demonstrate the analytical workflow. It is not a real student record and must not be interpreted as evidence about an actual institution or student population.

When you upload a CSV, processing occurs in the current browser session. The application does not upload it to a server. Do not upload identifiable student records or other sensitive personal information to a shared/public device.

No third-party dataset source or license is asserted for the included synthetic sample.

## Submission workflow limitation

The project brief describes a persistent submission and review queue. This repository currently has no backend, database, or authentication service. EDUVANCE therefore does **not** pretend to submit URLs or show false review statuses. A secure implementation requires server-side validation, persistent storage, authenticated reviewer identities, and server-side role authorization. Those features are not represented as complete in this static version.

## Analytical methodology

1. **Frame** a specific question before selecting metrics.
2. **Inspect** source notes, field meanings, dimensions, data types, missingness, and duplicates.
3. **Prepare** a working copy and document transformations.
4. **Explore** distributions, category counts, and pairwise relationships when suitable.
5. **Visualize** the observed values with appropriate axes, units, and filters.
6. **Interpret** patterns cautiously. Correlation does not establish causation.

The application focuses on descriptive analysis. It does not currently claim predictive machine-learning capability or validated educational assessment.

## Architecture

- Semantic HTML, CSS, and vanilla JavaScript.
- Client-side CSV parsing and analysis.
- SVG-based charts drawn from the active dataset.
- GitHub Pages for optional static hosting.
- GitHub Actions for deployment.

## Limitations and next steps

- No cloud synchronization or persistent accounts.
- No submission/reviewer workflow until a secure backend is configured.
- No predictive modeling in this release.
- Very large datasets may be constrained by browser memory and CSV parsing time.
- Statistical summaries are exploratory and should be interpreted in the context of sampling, measurement, and data provenance.

## License

No open-source license has been added yet. Unless a license is added, the repository's contents are not granted additional reuse rights by this README.
