# PostgreSQL_CDC_to_Kafka

Continuously captures changes on the PostgreSQL `Customer` table using Talend CDC, serializes each change to XML, converts it to a byte array, and produces it to the Kafka topic `Customer_Updates`.

![Job screenshot](images/PostgreSQL_CDC_to_Kafka.png)

## Flow

`tInfiniteLoop_1` (iterate) → `PostgreSQL CDC` (tPostgresqlCDC on `Customer`) → `serializeData` (tWriteXMLField) → `convertToBytesArray` (tJavaRow) → `Produce Data to Kafka` (tKafkaOutput, topic `Customer_Updates`, Kafka 3.2.3, ByteArray serializers).

## Components

| Component | Label | Purpose |
|---|---|---|
| tInfiniteLoop | tInfiniteLoop_1 | Keeps CDC capture running continuously |
| tPostgresqlCDC | PostgreSQL CDC | Captures inserts/updates/deletes via Talend CDC subscriber tables (repository connection `PostgreSQL_CDC`) |
| tWriteXMLField | serializeData | Serializes the change record to XML |
| tJavaRow | convertToBytesArray | Converts the XML string to a byte array for Kafka |
| tKafkaOutput | Produce Data to Kafka | Produces messages to topic `Customer_Updates` |

## Notes

- No schema registry is in use: serializers are ByteArray, despite AVRO labels in the component configuration.
- Broker address is a placeholder (`localhost:9092`); set your own before running.
