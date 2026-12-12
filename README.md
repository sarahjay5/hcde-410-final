# What Affects How Long Shelter Dogs Stay?
HCDE 410, A7 Final Project Report. Sarah Jayagaran.

Analysis of what is associated with how long dogs stay at the Austin Animal Center before a live outcome (adoption, return to owner, or transfer), focusing on age group and black vs. non-black coat color after accounting for intake condition.

## Files
- `A7.ipynb`: full report and code (run top to bottom)
- `A4.ipynb`, `A5.ipynb`: earlier project milestones
- `requirements.txt`: Python packages
- `LICENSE`: license for the code in this repo

## Data
Austin Animal Center Intakes and Outcomes (10/01/2013 to 05/05/2025), City of Austin Open Data Portal (retrieved November 15, 2026; re-exported December 10, 2026):

- Intakes: https://data.austintexas.gov/d/wter-evkm
- Outcomes: https://data.austintexas.gov/d/9t4d-g238

The CSV files are not included in this repository; the City of Austin portal is the source. Download both and put them in a folder named `Austin Animal data/` next to the notebook. The notebook's first code cell lists the exact filenames it expects. Data use is governed by the City of Austin Open Data Portal Terms of Use. The found-location field is dropped on load and never used.

## How to run
1. Use Python 3.13 and install the packages: `pip install -r requirements.txt`
2. Open `A7.ipynb` and choose Restart Kernel and Run All Cells (takes a few minutes). The random seed is fixed (410).

## AI use
See the AI Usage section at the end of `A7.ipynb`.