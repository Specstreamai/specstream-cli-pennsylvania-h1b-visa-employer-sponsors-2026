# Pennsylvania H1B Visa Employer Sponsors 2026 v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US H1B Visa Employer Sponsors v2 Directory** (181,852 total rows across US H1B visa employer sponsorship lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Pennsylvania H1B Visa Employer Sponsors 2026 v2"
```

## Sample Schema

Columns: `employer`, `city`, `state_name`, `occupation`, `top_titles`, `certified_cases`, `median_wage`, `yr_slug`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-h1b-visa-employer-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
