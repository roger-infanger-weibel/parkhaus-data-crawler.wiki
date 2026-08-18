## Mapping für Parkhaus Bern

```sql
python3 -c "
from db_utils import get_connection
conn = get_connection()
cursor = conn.cursor()
cursor.execute(\"SELECT id, name FROM parkhaeuser WHERE id LIKE '%bern%' OR name LIKE '%Bern%'\")
for r in cursor.fetchall():
    print(r)
conn.close()
"
```

## Aktuelle Events

```sql
python3 -c "
from db_utils import get_connection
conn = get_connection()
cursor = conn.cursor()
cursor.execute(\"SELECT title, venue, city, start_time, category FROM local_events WHERE DATE(start_time) = CURDATE() ORDER BY start_time\")
for r in cursor.fetchall():
    print(r)
conn.close()
"
```