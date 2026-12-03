# UK Gender Pay Gap Explorer

**Every UK employer with 250 or more staff must publish its gender pay gap each year. This project combines all 94,206 official reports from 15,725 employers (2017 to 2025) to answer three questions: is the gap closing, where is it widest, and what drives it?**

[![Live app](https://img.shields.io/badge/Live_app-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://uk-gender-pay-gap.streamlit.app/)
[![tests](https://github.com/obaid-raja/uk-gender-pay-gap/actions/workflows/tests.yml/badge.svg)](https://github.com/obaid-raja/uk-gender-pay-gap/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Data](https://img.shields.io/badge/Data-GOV.UK_gender_pay_gap_service-1d70b8)
![Updated](https://img.shields.io/badge/Data_to-2025-555)

[![The app: look up any employer's pay gap against its sector and the UK](docs/app.png)](https://uk-gender-pay-gap.streamlit.app/)

<sub>Look up any employer in the [live app](https://uk-gender-pay-gap.streamlit.app/) and compare it with its sector and the UK. The free host sleeps when idle; if you see a "wake up" button, it takes about 30 seconds.</sub>

## At a glance

| 11.5% → 8.3% | 77.5% | 55% vs 42% | 0.59 vs 0.10 |
|:---:|:---:|:---:|:---:|
| median gap at the same 4,904 employers, 2017 to 2025 | of employers still paid men more in 2025 (77.1% in 2017) | women's share of the lowest-paid and highest-paid quarters of jobs | correlation of the gap with women's share at the top, against their share overall |

## The question

The headline gender pay gap is reported every year, but the headline hides two problems. The mix of reporting employers changes from year to year, so the trend can mislead. And a single number says nothing about what an employer could change. I wanted a fair trend and a clear answer to what actually drives an employer's gap, useful to an HR team rather than just interesting.

## Key findings

**1. The gap is closing slowly.** Among the **4,904 employers that reported in every year**, the median hourly gap fell from 11.5% to 8.3%, and 61% of them narrowed their gap. Tracking the same employers matters: the all-employer figure starts lower (9.3%) because the mix of reporting employers changes.

![Median pay gap, all employers and the same employers every year](outputs/figures/1_trend.png)

**2. But most employers still pay men more.** 77.5% of employers had a gap in men's favour in 2025, almost the same share as in 2017 (77.1%). Gaps got smaller rather than disappearing.

**3. Sector matters a lot.** Education (23.0%), Construction (21.7%) and Finance & insurance (20.0%) have the widest median gaps. Health & social work (0.0%) and Hospitality (0.1%) have almost none.

![Median pay gap by sector](outputs/figures/2_sectors.png)

**4. The gap is about who holds the top jobs, not how many women an employer has.** In the average employer, women hold 55% of the lowest-paid quarter of jobs but only 42% of the highest-paid quarter. That difference explains about a third of the variation in gaps between employers (correlation **0.59**, against **0.10** for the share of women overall). Each 10-point drop in women's share at the top relative to the bottom goes with a gap about 6 points wider. Education is a clear example: women are 81% of the lowest-paid quarter but 67% of the highest.

![Women's share of each pay quarter](outputs/figures/3_quartiles.png)

![Women's under-representation at the top against the pay gap](outputs/figures/4_top_quarter.png)

## What this means for an employer

The same lever works across sectors: **the gap closes when more women move into the highest-paid roles**, not just when more women are hired. An HR team should track women's share of each pay quarter alongside the headline gap, and look at promotion rates and the pipeline into senior roles.

## How I built it

```mermaid
flowchart LR
    A[GOV.UK<br/>9 yearly CSVs<br/>2017 to 2025] --> B[Stack and tidy;<br/>drop names, emails<br/>and addresses]
    B --> C[Sector from<br/>SIC 2007 codes]
    C --> D[Balanced panel:<br/>same employers<br/>every year]
    D --> E[Trend, sectors<br/>and drivers]
    E --> F[Charts, tables<br/>and Streamlit app]
```

- **Personal data removed on load.** The `ResponsiblePerson` column names an individual and often their email, so it is dropped along with addresses. A test checks that none reaches the repository.
- **Sector.** From the first SIC 2007 code each employer lists. The download drops leading zeros (`1470` is `01470`), so codes are padded first. Code `1` marks public bodies with no code (councils, NHS trusts, universities). A missing code is filled from the same employer's other years.
- **Fair trend.** All reporting employers compared with a **balanced panel** (only employers present in all nine years), so employers joining or leaving don't distort the trend.
- **Drivers.** Each employer's median gap is correlated with its overall share of women, and with women's share of the lowest-paid quarter minus their share of the highest-paid quarter.

**Tools:** Python, pandas, Matplotlib, Plotly, Streamlit, pytest, GitHub Actions

<details>
<summary><b>Assumptions and limitations</b></summary>

- **A pay gap is not unequal pay.** It compares the average woman with the average man at an employer, not people doing the same job. It mostly shows who does which jobs.
- Gaps are employer-reported and not audited. Some reports contain implausible values, so the analysis uses **medians**, which extreme values affect less.
- **2019 had only 7,055 reports** because enforcement was suspended during COVID-19. The balanced panel is unaffected.
- Sector uses only the first SIC code an employer lists; 31% of employers list more than one.
- Only employers with 250+ staff must report, so small firms are not covered.
- Correlation is not causation: under-representation at the top goes with larger gaps, but this data cannot show why women are under-represented.

</details>

<details>
<summary><b>Run it yourself</b></summary>

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
streamlit run app.py              # the app, using the processed data in data/processed/
python run_analysis.py            # tables and charts
python run_analysis.py --rebuild  # re-download the raw CSVs from GOV.UK and rebuild
pip install pytest && pytest      # 7 tests: SIC mapping, personal data removed, balanced panel, the app runs
```

```
gpg/              data.py (download, tidy, sectors) · analysis.py · figures.py
app.py            Streamlit app
run_analysis.py
data/processed/   gpg_reports.csv.gz (all reports, personal data removed)
outputs/          figures/ and tables/
tests/
```

</details>

## Why I built this

People analytics comes down to the same skills as any other analysis: combine messy yearly files correctly, compare like with like, and separate what the headline number shows from what is really driving it. I wanted a project on fully public, official UK data where the answer is something an HR team could act on.

---

Data: [GOV.UK Gender pay gap service](https://gender-pay-gap.service.gov.uk/), public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
Built by **Obaid Ullah Masood Raja** · [LinkedIn](https://www.linkedin.com/in/raja-obaid) · [More projects](https://github.com/obaid-raja)
