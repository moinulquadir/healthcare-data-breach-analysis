# Healthcare Data Breach Analysis (HHS OCR, 2010–present)

**Status: work in progress.** Capstone case study for the Google Data Analytics Professional Certificate, following the course's six phases: Ask, Prepare, Process, Analyze, Share, Act.

## Data source

U.S. Department of Health and Human Services, Office for Civil Rights – [Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf): breaches of unsecured protected health information affecting 500 or more individuals. Public data.

## 1. Ask

**Business task:** help a healthcare compliance director decide where to focus breach-prevention effort and budget, using public breach data.

**Questions and my hypotheses (written before looking at the data):**

| # | Question | My hypothesis |
|---|---|---|
| 1 | Do breaches caused by outside attackers (hacking) affect more patients than breaches from inside access, theft or loss? | Yes – outside attacks affect more patients |
| 2 | Which data locations (email, network server, laptop, paper, etc.) are breached most often, and which affect the most patients? | Network servers and email |
| 3 | What share of breaches involve a vendor (business associate), and do those breaches affect more patients? | Vendors are involved in some breaches |
| 4 | Are breaches increasing over time, and which type of organization reports the most? | Increasing; healthcare providers report the most |

**Known limits of the data (from planning):** the dataset does not record how long a breach lasted, the attacker's motive, how the attacker logged in, or whether data was published.

## 2. Prepare
*Where the data came from, download date, what each column means, and its limitations – to be written.*

## 3. Process
*Cleaning steps and the tools used – to be written.*

## 4. Analyze
*Queries and findings – to be written.*

## 5. Share
*Charts and key results – to be written.*

## 6. Act
*Recommendations for a compliance or security leader – to be written.*

## Repository layout

| Folder | Contents |
|---|---|
| `data/raw/` | Original download (not committed; see Prepare for how to get it) |
| `data/clean/` | Cleaned dataset |
| `sql/` | Analysis queries |
| `notebooks/` | Cleaning and analysis notebooks |
| `reports/` | Charts and final summary |
