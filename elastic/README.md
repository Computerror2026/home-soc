# elastic

Elasticsearch en Kibana in Docker Compose, single node, met TLS tussen beide.
Gebaseerd op Elastic's officiële Docker Compose-voorbeeld, teruggebracht naar één node.

## Starten

```bash
cp .env.example .env          # vul de wachtwoorden en ENCRYPTION_KEY in
docker compose up -d
docker compose ps             # wacht tot es01 en kibana "healthy" zijn (eerste keer 2 tot 5 minuten)
```

Kibana: `http://<ip-van-de-vm>:5601`, inloggen als `elastic` met het wachtwoord uit `.env`.

## Stoppen en opnieuw beginnen

```bash
docker compose down           # stopt, data blijft bewaard
docker compose down -v        # stopt en wist ALLE data en certificaten
```

## Upgraden

1. Maak een snapshot van de VM.
2. Verhoog `STACK_VERSION` in `.env` (alleen binnen dezelfde of de volgende minorversie).
3. `docker compose pull && docker compose up -d`.

## Bekende valkuilen

- **`vm.max_map_count` te laag:** Elasticsearch start niet. Zie de handleiding in `docs/`.
- **Kibana blijft "unhealthy":** meestal is het kibana_system-wachtwoord niet gezet. Bekijk `docker compose logs setup`.
- **Kibana draait over HTTP.** Prima op je eigen netwerk tijdens de voorbereiding; TLS voor Kibana komt op de M720q.

## Later in deze map

- `pipelines/`: ingest-pipelines, te beginnen met de Zyxel-parser
- `samples/`: voorbeeldregels van databronnen om pipelines mee te testen
- Fleet Server en Elastic Agent (fase 1 op de M720q)
