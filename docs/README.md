# Vs. System Card Browser

Static browser for the original card database. No dependencies or API key required.

## Run locally

From the repository root, run `python -m http.server 8000 --directory docs` and visit http://localhost:8000. Internet access is required to load the pinned archive data and images from GitHub.

## Publish

After merging the feature branch, choose Settings > Pages > Deploy from a branch > master > /docs > Save. Only the small docs directory is published; the multi-gigabyte archive stays in the repository. The expected project URL is https://unrealkakeman89.github.io/vs_system_database/ (not live until Pages is enabled).

## Data

The site reads the original JSON at commit 097e2b93147ed3ea8f621a99c58b588007c4349e. Cost, ATK and DEF are sorted numerically; blank stats are kept separate from zero. Braced cost values are sorted by their numeric value but displayed verbatim. Images are indexed by matching set and card code or normalized card name/version; unmatched cards display a placeholder. The archive contains 4381 rows, with 4349 matched image rows. Some images may be absent or mislabelled in the original archive. Fan spreadsheet import is not included in this first version.
