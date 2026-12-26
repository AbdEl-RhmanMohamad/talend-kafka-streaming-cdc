# Kafka_Streaming_Consumer

Spark Streaming job that consumes customer change messages from the Kafka topic `Customer_Updates`, extracts the XML fields, and loads them into the PostgreSQL `customer_target` table via JDBC.

![Job screenshot](images/Kafka_Streaming_Consumer.png)

## Flow

`Read Messages from Kafka` (tKafkaInput, consumer group `mygroup`, smallest offset) → `Convert XML Field to Rows` (tExtractXMLField) → `Load Data to PostgreSQL DB` (tJDBCOutput into `customer_target`), with `tJDBCConfiguration_1` holding the JDBC connection settings.

## Components

| Component | Label | Purpose |
|---|---|---|
| tKafkaInput | Read Messages from Kafka | Spark Streaming Kafka source, topic `Customer_Updates` |
| tExtractXMLField | Convert XML Field to Rows | Extracts customer fields from the XML payload |
| tJDBCOutput | Load Data to PostgreSQL DB | Loads rows into PostgreSQL `customer_target` |
| tJDBCConfiguration | tJDBCConfiguration_1 | JDBC connection configuration for the output |

## Notes

- Reading from the smallest offset replays the topic from the beginning, which suits the demo; production consumers would track committed offsets.
- Broker and JDBC endpoints are placeholders; set your own before running.
