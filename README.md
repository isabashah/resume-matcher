# Resume Matcher

An AI-powered project for matching candidate resumes with job descriptions and supporting candidate ranking.

## Project Overview

Resume Matcher AI aims to analyse candidate profiles and job requirements, identify relevant skills, and support fair and explainable candidate ranking.

The current project focuses on building a reproducible foundation using synthetic candidate and job data.

## Current Features

- Synthetic candidate profile generation
- Synthetic job posting generation
- Application outcome generation
- Reproducible data generation using a fixed random seed
- Automated tests using pytest
- Python-based project structure

## Dataset

The synthetic dataset contains:

| Dataset | Records |
|---|---:|
| Candidates | 300 |
| Job postings | 60 |
| Application outcomes | 1,200 |

The generated data is synthetic and does not represent real applicants or actual hiring outcomes.

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd resume-matcher-ai
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Generate Synthetic Data

Set the Python source path in PowerShell:

```powershell
$env:PYTHONPATH = "src"
```

Run the data generator:

```bash
python -m matcher.data_gen --seed 42
```

## Run Tests

```bash
python -m pytest -v
```

## Project Structure

```text
resume-matcher-ai/
├── src/
│   └── matcher/
│       ├── data_gen.py
│       ├── taxonomy/
│       ├── ranking/
│       ├── safety/
│       └── api/
├── tests/
│   └── test_data_gen.py
├── data/
│   └── synthetic/
├── requirements.txt
├── README.md
└── .gitignore
```

## Development Status

**Current stage:** Initial project setup and synthetic dataset generation.

Future development will include skill taxonomy, candidate ranking, fairness and safety checks, and API development.
