
# nlp-05-web-documents-custom

[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](pyproject.toml)
[![CI](https://github.com/Brandon112123/nlp-05-web-documents-custom/actions/workflows/ci-python-zensical.yml/badge.svg)](https://github.com/Brandon112123/nlp-05-web-documents-custom/actions/workflows/ci-python-zensical.yml)
[![Documentation](https://img.shields.io/badge/docs-site-blue?logo=github)](https://brandon112123.github.io/nlp-05-web-documents-custom/)

[![uv managed](https://img.shields.io/badge/uv-managed-DE5FE9)](https://docs.astral.sh/uv/)
[![ty type checked](https://img.shields.io/badge/ty-type_checked-2F80ED)](https://docs.astral.sh/ty/)
[![Zensical docs](https://img.shields.io/badge/Zensical-docs-purple)](https://zensical.org/)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

> Acquire, validate, transform, and visualize HTML web document data using Python.

## Project Overview

Author: Brandon Smith

Date: 2026-11

This is the fifth project in the Web Mining and Applied NLP course.

My custom project compares the Korean War, Vietnam War, and Gulf War using information collected from Wikipedia. The project extracts military conflict information, organizes the data into a CSV file, and presents the results through a comparison chart and an interactive geographic dashboard.

This project introduces web document acquisition and structured information extraction from HTML.

The goal is to retrieve web pages, extract meaningful text and metadata, and save the results for analysis.

The project extends the EVTL pipeline approach introduced in Module 4 to work with HTML documents rather than JSON API responses.

The project is configured in [pyproject.toml](pyproject.toml).

## Data

The original example retrieves an academic paper's abstract page from [arXiv](https://arxiv.org/abs/2602.20021).

The source document contains information such as:

- Paper title.
- Authors.
- Abstract.
- Subject categories.
- Submission information.
- arXiv identifier.

The pipeline preserves the original HTML and produces a structured CSV dataset containing extracted metadata.

## Approach

The project uses a modular Python pipeline to acquire, validate, transform, and save HTML data.

The original pipeline has four stages:

- **Extract** - retrieve HTML from a web page.
- **Validate** - verify that required HTML elements exist.
- **Transform** - extract text and metadata into a structured dataset.
- **Load** - save the processed data to a CSV file.

The example uses Requests for HTTP acquisition, BeautifulSoup for HTML parsing, and Pandas for tabular data processing.

The Transform stage also calculates derived fields such as abstract word count and number of authors.

Explore these important project components:

- [pyproject.toml](pyproject.toml) - project identity, dependencies, and tool configuration.
- [src/nlp/pipeline_web_html.py](src/nlp/pipeline_web_html.py) - original EVTL pipeline orchestrator.
- [src/nlp/config.py](src/nlp/config.py) - example web page and path configuration.
- [src/nlp/stage01_extract.py](src/nlp/stage01_extract.py) - retrieve HTML.
- [src/nlp/stage02_validate.py](src/nlp/stage02_validate.py) - validate HTML structure.
- [src/nlp/stage03_transform.py](src/nlp/stage03_transform.py) - extract metadata and build a DataFrame.
- [src/nlp/stage04_load.py](src/nlp/stage04_load.py) - save processed results.
- [src/nlp/pipeline_military_conflicts.py](src/nlp/pipeline_military_conflicts.py) - custom military conflict pipeline.
- [src/nlp/create_chart.py](src/nlp/create_chart.py) - custom comparison chart.
- [tests/](tests/) - automated tests.
- [.github/workflows/](.github/workflows/) - automated testing and documentation deployment.
- [docs/](docs/) - project documentation.
- [zensical.toml](zensical.toml) - documentation configuration.

The goal is to understand how information is extracted from semi-structured web documents and transformed into analysis-ready data.

## Run the Original Example Project

Follow the [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/) to set up your machine and project environment.

From a VS Code terminal in the project root:

```shell
uv sync
uv run python -m nlp.pipeline_web_html
```

## Original Example Results

The pipeline retrieves an HTML document, validates its structure, extracts bibliographic information, and writes the results to a CSV file.

The resulting dataset includes text and metadata along with derived measures such as abstract word count and author count.

Successful execution produces:

```shell
========================
Pipeline executed successfully!
========================
```

The following files are created:

- `project.log` - pipeline execution log.
- `data/raw/case_raw.html` - original HTML document.
- `data/processed/case_processed.csv` - extracted and transformed data.

These artifacts provide evidence of successful HTML acquisition, validation, transformation, and persistence.

## Verification

Run the automated tests:

```shell
uv run python -m pytest
```

## D2: Small Technical Modification

I added an average word length calculation to `stage03_transform.py` to analyze the abstract.

I predicted the DataFrame would increase from 8 to 9 columns.

The pipeline ran successfully, showing an average word length of 6.98 characters and 9 columns.

I learned how to add a new calculation without changing the original pipeline.

## D3: Military Conflict Comparison

### About My Project

For my custom project, I compared the Korean War, Vietnam War, and Gulf War. I wanted to see how long each war lasted, where it happened, and what the outcome was.

I chose this topic because it relates to my military background and allowed me to apply web mining and data visualization techniques to a subject that interests me.

### Research Question

How do the Korean War, Vietnam War, and Gulf War compare in duration, geographic location, and outcome?

### Data and Tools

I collected information from Wikipedia using Python, Requests, and BeautifulSoup. I used Pandas to organize the data, Matplotlib to create a comparison chart, and Plotly to create an interactive dashboard and map.

Data sources:

- [Korean War](https://en.wikipedia.org/wiki/Korean_War)
- [Vietnam War](https://en.wikipedia.org/wiki/Vietnam_War)
- [Gulf War](https://en.wikipedia.org/wiki/Gulf_War)

### How to Run the Custom Project

Clone the repository and open it in VS Code.

From the project root, install the project dependencies:

```shell
uv sync
```

Run the custom military conflict pipeline:

```shell
uv run python -m nlp.pipeline_military_conflicts
```

Generate the comparison chart:

```shell
uv run python -m nlp.create_chart
```

### Expected Outputs

Successful execution creates the following files:

| File | Description |
|---|---|
| `data/processed/military_conflicts.csv` | Structured military conflict data |
| `military_conflicts_dashboard.html` | Interactive dashboard and geographic map |
| `docs/images/military_conflicts_chart.png` | Military conflict duration comparison chart |

Open `military_conflicts_dashboard.html` in a web browser to explore the interactive dashboard.

On macOS, you can also open the dashboard using:

```shell
open military_conflicts_dashboard.html
```

On Windows PowerShell:

```powershell
Start-Process military_conflicts_dashboard.html
```

### Results

The custom pipeline successfully extracted information for all three military conflicts and generated the CSV file, interactive dashboard, and comparison chart.

| Conflict | Duration (Days) | Duration (Years) |
|---|---:|---:|
| Korean War | 1,128 | 3.09 |
| Vietnam War | 7,120 | 19.49 |
| Gulf War | 210 | 0.57 |

The Vietnam War lasted the longest of the three conflicts, while the Gulf War had the shortest duration based on the selected dates.

### Comparison Chart

![Military Conflict Duration Comparison](docs/images/military_conflicts_chart.png)

### Interactive Dashboard

The interactive dashboard allows users to explore the geographic locations of the three military conflicts and view additional information about each conflict.

The dashboard provides another way to understand the data beyond the traditional CSV file and comparison chart.

### Interpretation

The results demonstrate significant differences in the duration of the three military conflicts.

The comparison chart makes these differences easier to understand, while the interactive map provides geographic context.

This project demonstrates how information collected from multiple web documents can be transformed into structured data and meaningful visualizations.

### Limitations

I only compared three military conflicts, and I manually selected the dates and map coordinates.

Different sources may define the beginning and end of a conflict differently, which can affect the calculated durations.

Wikipedia pages also have different HTML structures, making automated data extraction more challenging.

### What I Learned

I learned how to collect information from multiple websites, organize it into a structured dataset, and create both static and interactive visualizations.

In the future, I would like to compare additional military conflicts, improve the automated extraction process, and include more geographic and historical information.

## Project Documentation

The [hosted documentation site](https://brandon112123.github.io/nlp-05-web-documents-custom/) is published using Zensical and GitHub Pages.

The documentation site presents the project report, including the data, methods, results, visualizations, interpretation, and conclusions.

## CI/CD and GitHub Actions

This project includes continuous integration and continuous deployment (CI/CD) to check project files and publish the documentation.

GitHub Actions include:

- [CI: Python and Documentation Checks](https://github.com/Brandon112123/nlp-05-web-documents-custom/actions/workflows/ci-python-zensical.yml)
- [CD: Documentation Deployment](https://github.com/Brandon112123/nlp-05-web-documents-custom/actions/workflows/deploy-zensical.yml)

## Developer Reference

Follow the [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/) for **detailed instructions and troubleshooting**.

### Initialize and Update the Python Environment

With the project open in VS Code, open a VS Code terminal.

Paste each command and hit Enter or Return after running it.

```shell
uvx pup-clean --delete
uv self update
uv python pin 3.14
uv python install
uv lock --upgrade
uv sync
uv audit
```

### Set Up and Run Git Hooks

Set up and run the Git hooks to perform basic checks automatically before changes are pushed to GitHub.

```shell
uvx prek install --force
uvx prek update --freeze --cooldown-days 7

git add -A
uvx prek run --all-files
# Repeat if changes were made
uvx prek run --all-files
```

### Run Common Chores

Run linters, formatters, type checks, tests, and build the documentation.

```shell
uv run ruff check . --fix
uv run ruff format .

uv run ty check
uv run python -m pytest
uv run python -m zensical build
```

### Git Add, Commit, and Push to GitHub

After making useful changes, save your work to GitHub.

```shell
git add -A
git commit -m "describe your changes in quotes"
git push -u origin main
```

## Developer Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `Command+F` on macOS or `Ctrl+F` on Windows to find text within a file.

## Developer Tools

This project uses professional Python tools to support development, testing, documentation, and code quality.

- [uv](https://docs.astral.sh/uv/) - Python environments and dependencies.
- [Ruff](https://docs.astral.sh/ruff/) - Python linting and formatting, configured in [.ruff.toml](.ruff.toml).
- [ty](https://docs.astral.sh/ty/) - Python type checking.
- [pytest](https://docs.pytest.org/) - automated Python testing, configured in [.pytest.toml](.pytest.toml).
- [prek](https://prek.j178.dev/) - Git hooks and automated checks, configured in [prek.toml](prek.toml).
- [Zensical](https://zensical.org/) - project documentation, configured in [zensical.toml](zensical.toml).

## Links

- [Hosted Documentation](https://brandon112123.github.io/nlp-05-web-documents-custom/)
- [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/)
- [Citation](CITATION.cff)
- [License](LICENSE)
