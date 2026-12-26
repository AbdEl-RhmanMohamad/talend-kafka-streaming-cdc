# Generate_Customer_Data

Generates synthetic customer records and loads them into the PostgreSQL `Customer` table, seeding the source system for the CDC pipeline. The table is created if it does not exist.

![Job screenshot](images/Generate_Customer_Data.png)

## Flow

`tRowGenerator_1` (dummy first name, last name, city via TalendDataGenerator) → `tDBOutput_1` (tPostgresqlOutput, `CREATE_IF_NOT_EXISTS`) → PostgreSQL `Customer` table.

## Components

| Component | Label | Purpose |
|---|---|---|
| tRowGenerator | tRowGenerator_1 | Generates dummy customer rows (First_Name, Last_Name, City) |
| tPostgresqlOutput | tDBOutput_1 | Loads rows into PostgreSQL `Customer` using repository connection `PostgreSQL_Source` |

## Notes

- Data is generated dummy data only — no real customer records.
- The `Customer` table schema is defined in repository metadata with CDC attached/activated, ready for the producer job.
