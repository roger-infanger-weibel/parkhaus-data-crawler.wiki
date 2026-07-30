# Neue AI-Parking-Lösung: FastAPI-App `FastAPI-ML/` mit Prognose, Genauigkeits-Monitoring und Chatbot

## Kontext

Die bestehende Lösung (Scanner alle 15 Min → MySQL `pls_fetch_current`, Wetter/Events in `weather_forecasts`/`local_events`/`event_parkhaus`, einfache Flask-Anzeige) zeigt nur Ist-Daten. Gewünscht ist eine moderne, AI-gestützte Lösung in einem **neuen Ordner**: intelligentere Prognose (historische Daten + Wetter + Events), Überwachung der Prognosegenauigkeit für 1h/2h/4h/8h pro Parkhaus, pro Stadt und im Total, plus ein Chat-Assistent.

Entscheide des Users: **regelbasierter Chatbot (kein LLM, aber LLM-nachrüstbar)**, **Baseline + ML-Modell (LightGBM)**, **FastAPI + leichtes Web-UI ohne Build-Schritt**, **UI auf Deutsch**.

Die neue App liest die bestehenden Tabellen nur (read-only) und schreibt ausschliesslich in neue `ai_*`-Tabellen. Sie läuft auf Port 8080 neben der bestehenden Flask-App (Port 80). Keine Änderungen an `scanner/` oder `flask/`.

Detaillierter Design-Entwurf: `C:\Users\Hp\.claude\plans\eager-hugging-cray-agent-aed9740a1c8cb5bda.md` (bei der Umsetzung als Referenz lesen — enthält vollständige DDL, Feature-Tabellen, Intent-Listen).

## Architektur-Eckpunkte

### Ordnerstruktur `FastAPI-ML/`
- `main.py` (FastAPI + Lifespan startet Scheduler), `config.py` (nutzt Root-`.env`, gleiche Variablen wie Flask-App inkl. Fallback `DB_DATABASE` → prod), `db.py` (Connection-Pool, prod/test-Switch per `?env=` wie bisher), `schema.sql` + `init_db.py`
- `core/`: `identity.py` (Parkhaus-ID-Mapping), `data_access.py` (alle Lese-Queries), `timeutil.py` (Europe/Zurich, 15-Min-Raster)
- `forecast/`: `features.py`, `baseline.py`, `ml_model.py`, `train.py`, `predict.py`, `evaluate.py`
- `chatbot/`: `engine.py` (Facade, LLM-austauschbar), `entities.py`, `intents.py`, `handlers.py`, `responses.py`
- `api/`: Router `routes_meta`, `routes_forecast`, `routes_accuracy`, `routes_chat`
- `jobs/scheduler.py` (APScheduler in-process)
- `static/`: `index.html` (Prognose), `accuracy.html` (Genauigkeit), `chat.html` (Chat), `js/`, `css/` — Bootstrap 5 + Chart.js via CDN
- `scripts/`: `generate_sample_data.py`, `backfill_predictions.py`
- `tests/` (pytest), `models_store/` (joblib-Artefakte, gitignored), `requirements.txt`, `README.md`, `.env.example`

### Identity-Mapping (kritische Grundlage)
Kanonischer Schlüssel = `(city, pls_id)` aus `pls_fetch_current`. Tabelle `ai_parkhaus_map` verbindet zu `parkhaeuser.id` via: (a) exakte ID (Basel), (b) normalisierte Containment-Logik portiert aus [web_server.py:47](flask/web_server.py:47) (Luzern), (c) Wort-Set-Vergleich für Berns umgekehrte Wortreihenfolge, (d) NULL wenn kein Match (prognostizierbar, aber ohne Event-Verknüpfung). Täglich aktualisiert; alle Module joinen nur über diese Tabelle.

### Neue DB-Tabellen (`schema.sql`, idempotent)
- `ai_parkhaus_map` — ID-Mapping inkl. `match_method`
- `ai_model_runs` — Trainingsläufe (Holdout-MAE, Params, Artefakt-Pfad, `is_active`)
- `ai_predictions` — jede Prognose (created_at, target_time, horizon 1/2/4/8, model_type baseline/ml, predicted_free/occ; nach Reifung: actual_free, abs_err_free/occ; UNIQUE-Key macht Wiederholungen idempotent)
- `ai_accuracy_daily` — Tagesaggregate pro Parkhaus / Stadt (`pls_id=''`) / Gesamt (`city=''`): n, MAE (Plätze), MAE (Belegungs-Prozentpunkte), RMSE, Bias
- `ai_chat_log` — Chat-Verlauf (Intent, Entitäten)

Metriken: **MAE in freien Plätzen** (intuitiv) + **MAE in Belegungs-Prozentpunkten** (grössenvergleichbar) + Bias. Bewusst kein MAPE (`free≈0` zur Stosszeit lässt MAPE explodieren). Skill-Score `1 − MAE_ml/MAE_baseline` wird im API on-the-fly berechnet.

### Prognose
- **Ziel**: Belegungsquote `occ = (total−free)/total` (0..1), Rückrechnung in freie Plätze über letztes `total`; ermöglicht ein globales Modell über Häuser sehr unterschiedlicher Grösse.
- **Baseline**: historischer Mittelwert pro (Parkhaus, Wochentag, Stunde, Viertelstunde) über 8 Wochen mit Fallback-Kette, plus Event-Bonus (aus `local_events.peak_occupancy_bonus`) und Regen-Zuschlag.
- **ML**: **ein globales Modell pro Horizont (4 Modelle)**, LightGBM `objective='regression_l1'`, mit Import-Fallback auf sklearn `HistGradientBoostingRegressor` hinter identischem Wrapper (falls LightGBM-Installation auf dem Server scheitert). Features: Kalender (sin/cos Stunde/Wochentag), Lags (occ jetzt/1h/2h/24h/7d), Rolling Means, Saison-Prior, Wetter (Temp, Niederschlag), Events (aktiv/bald/Bonus), Kategorien `city` + `pls_key`, `log(total)`. NaN-Lags bleiben NaN (beide Libraries können das nativ).
- **Training** täglich 03:30 (+ CLI): 120 Tage Fenster, letzte 14 Tage Holdout; neuer Lauf wird nur aktiviert, wenn nicht >10 % schlechter als der aktive (Schutz vor Datenausfällen). Letzte 7 Artefakte pro Horizont behalten.
- **Prognose-Job** alle 15 Min um :05/:20/:35/:50 (5 Min nach Scanner-Schreibzeitpunkt): ~110 Häuser × 4 Horizonte × 2 Modelle ≈ 880 Zeilen/Zyklus.
- **Evaluations-Job** um :10/:25/:40/:55: matcht gereifte Prognosen gegen nächstgelegenen Ist-Wert (±20 Min Toleranz), schreibt Fehler, aggregiert `ai_accuracy_daily` neu.

### Scheduler
APScheduler `AsyncIOScheduler` im FastAPI-Lifespan (uvicorn `--workers 1`, per `AI_SCHEDULER_ENABLED=0` abschaltbar): predict (:05…), evaluate (:10…), Mapping-Refresh 03:15, Retrain 03:30 (im Thread-Pool). Jobs einzeln try/except-gekapselt; `/api/health` zeigt letzte/nächste Läufe.

### API (alle mit `?env=prod|test` wie bisher)
- Meta: `/api/health`, `/api/environments`, `/api/cities`, `/api/parkings/{city}`
- Forecast: `/api/forecast/current/{city}`, `/api/forecast/parkhaus/{city}/{pls_id}?hours=24`, `/api/forecast/best/{city}?at=…` (Empfehlung, auch vom Chatbot genutzt)
- Accuracy: `/api/accuracy/summary?days=14`, `/api/accuracy/parkhaus/{city}`, `/api/accuracy/timeseries?scope=global|city:…|ph:…`, `/api/accuracy/runs`
- Chat: `POST /api/chat` `{message, session_id}` → `{reply, intent, entities, payload}`

### Web-UI (Deutsch, statisch, CDN)
- **Prognose** (`index.html`): Stadt-Auswahl, Tabelle pro Haus mit Frei-jetzt + farbigen Prognose-Badges +1h/+2h/+4h/+8h (Umschalter KI/Basis), Wetter-Glyphen, Event-Badge; Klick → Chart.js-Detail (Ist 24h + Prognosepunkte, Baseline gestrichelt / ML durchgezogen), Events + Stundenwetter.
- **Genauigkeit** (`accuracy.html`): KPI-Karten (MAE pro Horizont, ML vs. Basis, Skill-Score), Balkendiagramm MAE pro Stadt/Horizont, Zeitreihe Tages-MAE (Scope Gesamt/Stadt/Parkhaus), sortierbare Parkhaus-Tabelle, Trainingsläufe.
- **Chat** (`chat.html`): Chat-Bubbles, Vorschlags-Chips, strukturierte Payload-Karten (Empfehlungsliste, Mini-Prognosetabelle).
- prod/test-Umschalter in der Navbar (localStorage), wie in der bestehenden App.

### Chatbot (regelbasiert, Deutsch)
Pipeline: Preprocessing (Umlaut-Faltung) → Entitäten (Stadt-Keywords, Parkhaus fuzzy via Identity-Helfer + difflib, deutsche Zeitausdrücke: „morgen um 19 Uhr", „in 2 Stunden", „Freitag Abend", „heute Mittag") → Intents (geordnete Regeln: Begrüssung/Hilfe, aktuelle Verfügbarkeit, Prognose, beste-Parkhaus-Empfehlung, Wetter, Events, Genauigkeit, Fallback mit Beispielfragen) → Handler (rufen dieselben Service-Funktionen wie das API) → deutsche Antwort-Templates. Slot-Filling (fehlende Stadt wird nachgefragt, Session-TTL 15 Min). `ChatEngine`-Facade, damit später ein `LLMEngine` nur Klassifikation/Rendering ersetzt — Handler liefern bereits strukturierte Daten.

## Lokale Entwicklung & Verifikation (Windows)

1. SQL-Dump `ph_fetch_test_2026-07-15_19-22-47.sql.zip` in lokale MariaDB/MySQL importieren (Training/Backtest); `.env` lokal auf `AI_DEFAULT_ENV=test`.
2. `scripts/generate_sample_data.py --until-now`: synthetische 15-Min-Daten + Wetter bis jetzt → Live-Loop (predict/evaluate) lokal end-to-end testbar.
3. `scripts/backfill_predictions.py --days 14`: simuliert vergangene Prognosen + evaluiert sie → Genauigkeits-Dashboard sofort gefüllt.
4. pytest: Unit-Tests (Identity mit echten Namenspaaren Basel/Luzern/Bern, deutsche Zeitausdrücke tabellengetrieben, Feature-Raster/Lags, Baseline-Fallbacks, Chat-Intents inkl. Slot-Filling); DB-Integrationstests (markiert, auto-skip ohne DB): generate → train → predict → evaluate → Asserts auf `ai_predictions`/`ai_accuracy_daily`; API via TestClient.
5. Sanity-Gate nach erstem Training auf echten Dump-Daten: ML-Holdout-MAE ≤ Baseline für h=1 und h=2, sonst nicht deployen.
6. Manuell: `uvicorn main:app --port 8080`, drei Seiten öffnen, Beispielfragen an den Chatbot, `/api/health` prüfen (auch über Browser-Preview verifizierbar).

## Deployment (Server 87.106.222.137)
`git pull` → `pip install -r FastAPI-ML/requirements.txt` → `python FastAPI-ML/init_db.py --env prod` → einmalig `python -m forecast.train --env prod` → `uvicorn main:app --host 0.0.0.0 --port 8080 --workers 1` (Startskript in `linux-cmd/`, Firewall-Port 8080, Hinweis im README). Bis zum ersten Training liefert der Predictor nur Baseline-Zeilen (graceful degradation).

## Umsetzungsreihenfolge
1. Gerüst: `config.py`, `db.py`, `main.py` (nur health), `schema.sql`, `init_db.py`, `requirements.txt`
2. `core/identity.py` + Tests (gegen Dump-Daten verifizieren)
3. `core/data_access.py`, `core/timeutil.py`
4. `scripts/generate_sample_data.py` (macht alles lokal testbar)
5. `forecast/features.py`, `baseline.py` + Tests
6. `ml_model.py`, `train.py`; erstes Training, Sanity-Gate prüfen
7. `predict.py`, `evaluate.py`, `backfill_predictions.py`
8. API-Router
9. Scheduler + Lifespan; ~1 h lokal laufen lassen
10. UI: Prognose → Genauigkeit → gemeinsames JS/CSS
11. Chatbot (entities → intents → handlers → responses → engine → route → chat.html)
12. README, `.gitignore`, Root-README-Hinweis, `linux-cmd`-Skript; kompletter pytest-Lauf + manuelle Checkliste
