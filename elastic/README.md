# elastic

Elasticsearch en Kibana in Docker Compose, single node, met TLS tussen beide.
Gebaseerd op Elastic's officiële Docker Compose-voorbeeld, teruggebracht naar één node.

**Eerste keer?** Volg `docs/00-voorbereiding-oude-mac.md`, stap 3 en 4: daar staat elke stap uitgebreid, met wat je moet zien en wat je doet als het misgaat. Alle commando's hieronder typ je in de VM, in de map `home-soc/elastic`.

**Wachtwoorden in `.env`: alleen letters en cijfers**, minstens 20 tekens. Tekens als `$ ' " \ #` breken het setup-script.

## Starten

```bash
# Maak je eigen instellingenbestand; vul daarna de wachtwoorden en ENCRYPTION_KEY in (.env komt nooit in Git)
cp .env.example .env

# Start alle containers op de achtergrond
docker compose up -d

# Toon de status; wacht tot es01 en kibana "healthy" zijn (eerste keer 2 tot 5 minuten)
docker compose ps
```

Kibana: `http://<ip-van-de-vm>:5601`, inloggen als `elastic` met het wachtwoord uit `.env`.

## Stoppen en opnieuw beginnen

```bash
# Stop en verwijder de containers; de data in de volumes blijft bewaard
docker compose down

# Stop en verwijder de containers ÉN de volumes (-v): alle data en certificaten zijn dan weg
docker compose down -v
```

## Upgraden

1. Maak een snapshot van de VM.
2. Verhoog `STACK_VERSION` in `.env` (alleen binnen dezelfde of de volgende minorversie).
3. Haal de nieuwe images op en herstart de containers die veranderd zijn:

```bash
# Download de images van de versie die nu in .env staat
docker compose pull

# Start de containers opnieuw met de nieuwe images; ongewijzigde containers blijven draaien
docker compose up -d
```

## Bekende valkuilen

- **`vm.max_map_count` te laag:** Elasticsearch start niet. Zie de handleiding in `docs/`.
- **Kibana blijft "unhealthy":** meestal is het kibana_system-wachtwoord niet gezet. Bekijk `docker compose logs setup`.
- **Kibana draait over HTTP.** Prima op je eigen netwerk tijdens de voorbereiding; TLS voor Kibana komt op de M720q.

## Later in deze map

- `pipelines/`: ingest-pipelines, te beginnen met de Zyxel-parser
- `samples/`: voorbeeldregels van databronnen om pipelines mee te testen
- Fleet Server en Elastic Agent (fase 1 op de M720q)
