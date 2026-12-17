# home-soc

Persoonlijk SOC-lab: Elastic als SIEM, detectie-als-code, SOAR, threat intel en kwetsbaarheidsbeheer.
Doel: hands-on expertise opbouwen voor een rol als senior security engineer/lead.

Het plan staat in "Home SOC plan v3" (Claude Doc). Deze repo is de enige bron van waarheid:
alles wat in het lab draait, moet hieruit opnieuw op te bouwen zijn.

## Structuur

| Map | Inhoud |
| --- | --- |
| `infra/` | Opbouwbeschrijving van Proxmox, OPNsense en de VM's; later Ansible voor de agents |
| `elastic/` | Docker Compose voor Elasticsearch en Kibana, ingest-pipelines, agent-policies |
| `detections/` | Regels als code (Elastic en Sigma), testdata, ATT&CK-mapping |
| `playbooks/` | Shuffle-workflows (export) |
| `runbooks/` | Werkinstructies voor analisten, in Markdown |
| `docs/` | Handleidingen, beslissingen (`decisions.md`), notities van innovatiesprints |

## Drie regels

1. **Geen geheimen in Git.** Wachtwoorden, tokens en sleutels horen in je wachtwoordkluis of in `.env` (staat in `.gitignore`).
2. **Elke handmatige wijziging wordt vastgelegd.** Klik je iets in Kibana of Proxmox, exporteer het of beschrijf het in `docs/`.
3. **Niets van de opdracht.** Geen namen, IP-plannen, regels of screenshots van de Luchtmacht of andere klanten.

## Beginnen

Start met [docs/00-voorbereiding-oude-mac.md](docs/00-voorbereiding-oude-mac.md).
