Date from db in the format of 01 Jan, 2017
```sql
SELECT DATE_FORMAT(table.date, '%e %b, %Y') as normalized_date FROM table
```
