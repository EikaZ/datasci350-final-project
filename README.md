# Economic Growth, Health, Fertility, and Women's Work in Six Pacific-Rim Countries, 2000-2023

DATASCI 350 final project by Erica Cao, Sylvie Hu, Bonnie Tan, and Eika Zhou.

## Research question

How is economic development related to population health, fertility, and women's participation in the workforce in China, Japan, South Korea, Canada, the United States, and Mexico between 2000 and 2023?

## Data

Four indicators from the World Bank World Development Indicators, pulled once through the World Bank Indicators API (v2) and saved in `data/raw/`: GDP per capita (PPP), life expectancy at birth, total fertility rate, and female labor force participation. The report reads only these saved files and never calls the API.

## Dependencies and Dockerfile

All Python packages are pinned to exact versions in `requirements.txt` to keep the environment consistent. We added `Jinja2==3.1.6` because pandas requires it to format the report's tables using `.style`.

The Dockerfile provided in the starter repository was used without any changes.

## Reproduce the report

You need Docker. From the top folder of the repository, run:

```bash
docker build -t datasci350-project .
docker run --rm -v "$(pwd)/output:/project/output" datasci350-project
```

The rendered report appears at `output/report.html`.

## Repository structure

| Path | Contents |
|---|---|
| `report.qmd` | The Quarto report |
| `data/raw/` | Saved API responses (`*_raw.json`) and tidy tables (`*.csv`), one pair per indicator |
| `scripts/pull_data.py` | Pulls the four indicators from the API (already run; no need to run it again) |
| `Dockerfile` | Builds the container that renders the report |
| `requirements.txt` | Python packages, pinned to exact versions |

## A note on commit history

We had different committing habits: some of us committed after adding or editing each chunk, while others wrote their part locally and committed it all at once. As a result, the number of commits per person varies, even though we aimed to share the work evenly. The Contribution statement at the end of `report.qmd` describes each member's part.

## Word Count

Our total word count is: 2,340

Word count excluding contribution statement and AI acknowledgement is: 1,969

Both counts exclude code, tables, captions, and headings.