# Job Search Filter & Scoring Pipeline

A Jupyter Notebook pipeline that collects job postings, filters out roles outside the target region or role type, detects English workplace signals, and ranks opportunities using a rule-based score.

## Overview

Instead of browsing job boards manually across multiple tabs, this notebook centralizes search queries, filtering rules, and scoring weights in one place and exports ranked postings to CSV for review.

## Features

- **Centralized configuration:** Adjust target titles, French regional locations, exclusion rules, and score weights in a single cell.
- **Rate-limit-aware collection:** Fetches listings via `python-jobspy` with randomized delays between queries and URL/title deduplication.
- **Hard exclusions + scoring:** Filters out internships/apprenticeships, excluded locations, and strict French-only requirements, then ranks remaining roles by keyword hits, regional match, and English workplace indicators.
- **CSV export:** Writes scored results to `filtered_jobs_lille.csv`.

## Requirements

- Python 3.10+
- `pandas`
- `python-jobspy`

Install dependencies:

```bash
pip install -U pandas python-jobspy
