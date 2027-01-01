# Talend Kafka Streaming CDC

A showcase of **streaming change data capture (CDC)** built with **Talend Studio 8.0.1**: synthetic customer data is loaded into PostgreSQL, captured continuously with Talend CDC, serialized to XML, produced to an Apache Kafka topic, then consumed by a Spark Streaming job and loaded into a PostgreSQL target table. Built to demonstrate how the streaming workflow was designed, not as a production deployment.

> **Privacy and security note:** Sensitive data, credentials, server names, host addresses, and local file paths have been altered or replaced with placeholders for privacy and security. The customer data is generated dummy data only. Set your own PostgreSQL and Kafka values in the component and metadata settings before running.

## Stack

- Talend Studio 8.0.1 — Standard jobs + Spark Streaming job
- PostgreSQL (source `Customer` table, target `customer_target` table, Talend CDC subscriber tables)
- Apache Kafka 3.2.3 — topic `Customer_Updates`, ByteArray serializers
- Spark Streaming (`tKafkaInput` → `tExtractXMLField` → `tJDBCOutput`)
- XML as the message payload format

## Architecture

```mermaid
flowchart LR
    A[Generate_Customer_Data<br/>tRowGenerator dummy customers] --> B[(PostgreSQL<br/>Customer table)]
    B --> C[PostgreSQL_CDC_to_Kafka<br/>tInfiniteLoop + tPostgresqlCDC]
    C --> D[tWriteXMLField<br/>serialize to XML]
    D --> E[tJavaRow<br/>convert to byte array]
    E --> F{{Kafka topic<br/>Customer_Updates}}
    F --> G[Kafka_Streaming_Consumer<br/>Spark Streaming tKafkaInput]
    G --> H[tExtractXMLField]
    H --> I[(PostgreSQL<br/>customer_target)]
```

## Jobs

| Job | Type | Purpose | Documentation |
|---|---|---|---|
| `Generate_Customer_Data` | Standard | Generate dummy customers (first name, last name, city) and load into PostgreSQL `Customer` | [docs/jobs/Generate_Customer_Data.md](docs/jobs/Generate_Customer_Data.md) |
| `PostgreSQL_CDC_to_Kafka` | Standard | Continuous CDC capture on `Customer`, XML serialization, produce to Kafka topic `Customer_Updates` | [docs/jobs/PostgreSQL_CDC_to_Kafka.md](docs/jobs/PostgreSQL_CDC_to_Kafka.md) |
| `Kafka_Streaming_Consumer` | Spark Streaming | Consume `Customer_Updates`, extract XML fields, load into PostgreSQL `customer_target` via JDBC | [docs/jobs/Kafka_Streaming_Consumer.md](docs/jobs/Kafka_Streaming_Consumer.md) |

Run order: `Generate_Customer_Data` first to seed the source table, then start `Kafka_Streaming_Consumer`, then `PostgreSQL_CDC_to_Kafka` to stream changes.

## Repository layout

- `talend-project/TalendKafkaStreamingCDC/` — the Talend project (standard jobs under `process/Streaming_CDC_Pipeline/`, Spark Streaming job under `process_storm/Streaming_CDC_Pipeline/`, PostgreSQL metadata connections)
- `docs/jobs/` — per-job documentation with job screenshots

## Importing into Talend Studio

The import archive root must be named `PROJ1` to match the project label inside `talend.project`, so use the prepared import zip rather than importing this folder directly:

1. In Studio, create/open a local project, then **File > Import Items**.
2. Choose **Select archive file** and pick `TalendKafkaStreamingCDC-import.zip`.
3. Select the three jobs and the metadata connections, then Finish.
4. Replace placeholder hosts, users, passwords, and the Kafka broker (`localhost:9092`) with your own before running.

## Design decisions

- **CDC instead of polling queries** — `tPostgresqlCDC` with Talend subscriber tables captures inserts/updates/deletes on `Customer` as they happen; `tInfiniteLoop` keeps the capture running continuously.
- **Repository metadata** — PostgreSQL connections (`PostgreSQL_Source`, `PostgreSQL_CDC`) and the `Customer` schema (with CDC activated) are defined once in the repository and reused by the jobs.
- **XML payload** — changes are serialized with `tWriteXMLField` and converted to a byte array in `tJavaRow`, so the Kafka message is self-describing and the consumer can extract fields with `tExtractXMLField`.
- **Spark Streaming consumer** — `tKafkaInput` reads from the smallest offset with a named consumer group, so the demo replays the topic from the beginning; micro-batches load into `customer_target` via JDBC.
- Components are labelled and grouped with canvas notes explaining each stage.

## Limitations

- The producer loop is a simple infinite loop for demonstration; production CDC would use proper scheduling, monitoring, and error handling.
- All endpoints and credentials are placeholders (`localhost`, `demo_user`, `CHANGE_ME`).
- Job screenshots are the Preview Pictures from generated Studio documentation.

## License

Copyright (c) 2026 Abdelrhman Ashraf Mohamad. All rights reserved. This is a portfolio showcase for review and evaluation only — no permission to use, copy, modify, or distribute without prior written permission. See [LICENSE](LICENSE).

---

**Abdelrhman Mohamad** — Data Engineer | Qlik Talend Core Certified

[GitHub Profile](https://github.com/AbdEl-RhmanMohamad) · [LinkedIn](https://www.linkedin.com/in/abdelrhmanmohamad) · [Tableau Public](https://public.tableau.com/app/profile/abdelrhman.mohamad)
