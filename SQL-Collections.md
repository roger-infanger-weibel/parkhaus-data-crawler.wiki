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

```text
('bernparkhausbahnhof', 'Bern Parkhaus Bahnhof')
('bernparkhauscasino', 'Bern Parkhaus Casino')
('bernparkhausmetro', 'Bern Parkhaus Metro')
('bernparkhausrathaus', 'Bern Parkhaus Rathaus')
```

## Events pro Tag

```sql
python3 -c "
from db_utils import get_connection
conn = get_connection()
cursor = conn.cursor()
cursor.execute('''SELECT DISTINCT DATE(start_time), COUNT(*) 
                  FROM local_events 
                  WHERE start_time >= '2026-08-18'
                  GROUP BY DATE(start_time)
                  ORDER BY DATE(start_time)
                  LIMIT 10''')
print('Nächste Event-Tage:')
for date_val, cnt in cursor.fetchall():
    print(f'  {date_val}: {cnt} Events')
conn.close()
"
```

```
Nächste Event-Tage:
  2026-08-19: 2 Events
  2026-08-20: 2 Events
  2026-08-21: 2 Events
  2026-08-22: 8 Events
  2026-08-23: 3 Events
  2026-08-24: 1 Events
  2026-08-26: 5 Events
  2026-08-27: 7 Events
  2026-08-28: 5 Events
  2026-08-29: 5 Events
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

```text
('Pensioniertentag Coop Ostschweiz', 'OLMA Messen', 'stgallen', datetime.datetime(2026, 8, 19, 9, 0), 'messe')
('Öffentliche Führung', 'Tonhalle', 'zurich', datetime.datetime(2026, 8, 19, 14, 0), 'klassik')
```