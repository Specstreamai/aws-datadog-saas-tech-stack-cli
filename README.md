# AWS and Datadog SaaS Tech Stack CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `b2b-tech-stack-segment-lists` catalog, covering **487 verified records** in the full dataset.

* **Full downloadable CSV dataset (487 rows):** [https://specstream.ai/data/b2b-tech-stack-segment-lists/amazon-web-services-and-datadog-da20-companies](https://specstream.ai/data/b2b-tech-stack-segment-lists/amazon-web-services-and-datadog-da20-companies)
* **Browse all b2b tech stack segment lists datasets:** [https://specstream.ai/data/b2b-tech-stack-segment-lists](https://specstream.ai/data/b2b-tech-stack-segment-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai](https://specstream.ai)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
```

## Schema

| Column | Description |
| --- | --- |
| `Company Name` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Domain` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Authority Score` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Referring Domains` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Segment` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Vendor Stack Count` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Stack Categories` | Structured field from the live SpecStream b2b tech stack segment lists dataset |
| `Source` | Structured field from the live SpecStream b2b tech stack segment lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/b2b-tech-stack-segment-lists)
