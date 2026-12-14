# Mazen Saad — CV / Résumé

**Junior Data Engineer** · PySpark · Databricks · Delta Lake · SQL · Kafka · AWS

📍 Alexandria, Egypt · ✉️ [linked5724@gmail.com](mailto:linked5724@gmail.com) · 📞 +20 122 073 4881
🔗 [linkedin.com/in/ace101](https://www.linkedin.com/in/ace101) · 💻 [github.com/ETLsmith-sys](https://github.com/ETLsmith-sys)

📄 **[Download my CV (PDF)](./Mazen_Saad_CV.pdf)**

---

## 👋 About Me

I'm a Junior Data Engineer who builds Medallion Data Lakehouse pipelines end to end —
from Change Data Capture and streaming ingestion, through dimensional modeling and
data-quality enforcement, to a Gold layer ready for analytics. I work mostly with
Python and PySpark on Databricks, Delta Lake and AWS, and I can independently design,
build and deploy a complete data engineering solution.

My flagship project is a CDC pipeline for a simulated last-mile delivery company:
65.2M shipments across 18 MongoDB collections, captured with Debezium on EC2, streamed
through Confluent Cloud Kafka and landed with Spark Declarative Pipelines on Databricks
(Bronze and Silver under Unity Catalog), including AUTO CDC with SCD Type 1 and Type 2
and a 323-rule YAML data contract.

Before data engineering I came from a self-taught backend background (Python, OOP,
data structures & algorithms). I'm currently completing my BSc in Management Information
Systems & Computer Science, expected June 2028.

## 🛠️ Technical Skills

| Category | Tools |
|---|---|
| **Programming & Query Languages** | Python (OOP), SQL (PostgreSQL) |
| **Big Data & Processing** | Apache Spark, PySpark, Spark SQL, Spark Declarative Pipelines (AUTO CDC), Delta Lake |
| **Streaming & CDC** | Apache Kafka (Confluent Cloud), Debezium (Change Data Capture), MongoDB |
| **Platform & Cloud** | Databricks, Unity Catalog, Amazon S3, AWS IAM, Amazon EC2, Docker, Docker Compose |
| **Data Engineering** | Medallion Architecture, dimensional modeling, SCD Type 1 & Type 2, data quality, ETL |
| **Tools** | Git, GitHub |

## 🚀 Projects

### Bosta Data Platform (Simulation) — 2026 · Present
*Personal project · Python, MongoDB, Debezium, Kafka, Databricks*
[github.com/ETLsmith-sys/bosta-data-platform](https://github.com/ETLsmith-sys/bosta-data-platform)

- Built a CDC pipeline for a simulated last-mile delivery company: 65.2M shipments across
  18 MongoDB collections, Debezium on EC2, Confluent Kafka, and Spark Declarative Pipelines
  on Databricks (Bronze and Silver under Unity Catalog). Not affiliated with Bosta; all data
  is generated.
- Implemented AUTO CDC with SCD Type 2 on merchants, couriers and pickup locations and
  SCD Type 1 elsewhere, ordered by (timestamp, ordinal, offset) so same-millisecond events
  stay in sequence; deletes are resolved from the Kafka key.
- Generated 21 injected data-quality issues with a ground-truth ledger, and wrote a 323-rule
  YAML data contract with each rule tagged by evidence source. Rules are not yet executed on
  Spark.
- **In progress:** data-issue detection engine, then a Gold layer with dbt.

## 💼 Experience

### Data Engineer (Freelance) — Bayt El-Cash · Aug 2026 – Nov 2026
*15-branch mobile-wallet company · Remote · developed on generated data matching the
company's schema, volume and defects*

- Built a Medallion Lakehouse on Databricks and AWS (S3 via IAM role, Unity Catalog) over
  35M+ transactions spanning 11 years, about 40% of them corrupted (missing balances,
  malformed phones, two date formats, broken sequences).
- Rebuilt missing balances and amounts with PySpark window functions partitioned by wallet
  and ordered by transaction, instead of dropping the rows.
- Modeled a Galaxy Schema (5 dimensions, 2 fact tables) and enforced 54 data-quality rules
  with `expect_all_or_fail` and `expect_all_or_drop`; one rule stops the pipeline when a
  branch's daily cash does not add up.

### Data Engineering Trainee — Data With Baraa · Nov 2025 – Aug 2026

- Completed the data engineering roadmap and a Bronze/Silver/Gold ERP and CRM capstone
  (about 60K sales rows, 18K customers) under mentor supervision.
- Wrote a reusable `QualityChecks` Python class for validation across pipeline layers.

## 🎓 Certificates

- Algorithms Analysis and Design from Scratch — Cloud Native Base Camp, 2024
- Data Structures Decode — 2024

## 🎓 Education

**BSc, Management Information Systems and Computer Science** — Oct 2024 – Jun 2028 (expected)

## 🌍 Languages

Arabic (native) · English (B1)
