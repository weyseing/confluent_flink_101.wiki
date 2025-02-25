# Description
- This is to check SQL statement of Flink tables.

# Guide
### Confluent Console: -
- Go to `Flink > compute pool > Statements associated with this pool`
- Click on the statement
- Click `SQL Content`

> ![image](https://github.com/user-attachments/assets/432663e2-5186-4e37-bf73-04a306aad9c9)

### SQL Client: -
- Run SQL below in SQL Client.
    > ```sql
    > SHOW CREATE TABLE <TABLE NAME>;
    > ```