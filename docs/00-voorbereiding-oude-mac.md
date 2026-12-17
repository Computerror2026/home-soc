# Voorbereiding op de oude MacBook Pro

Doel: alles wat in Git terechtkomt alvast bouwen en testen, zodat het straks ongewijzigd naar de M720q gaat.
De VM zelf gooi je daarna weg.

Uitgangspunt: MacBook Pro eind 2013, quadcore i7, 16 GB, macOS Sonoma via OpenCore Legacy Patcher.
Reken op 3 tot 5 avonden. Dat is een schatting.

**Niet doen op deze Mac:** Windows-VM's bouwen (de evaluatielicentie gaat lopen) en aanvalstools of malware draaien.

---

## Stap 1. Repo op GitHub (30 minuten)

1. Zet MFA aan op je GitHub-account, als dat nog niet zo is.
2. Maak een **privé** repo `home-soc` aan, zonder README.
3. Pak de starterkit uit op je Mac en push hem:

```bash
cd ~/home-soc
git init -b main
git add .
git commit -m "Starterkit home-soc"
git remote add origin git@github.com:<jouw-gebruikersnaam>/home-soc.git
git push -u origin main
```

4. Controleer op GitHub dat er **geen** `.env` in de repo staat.

## Stap 2. VirtualBox en een Debian-VM (1 avond)

1. Installeer VirtualBox 7 voor Intel-Macs. Sta de systeemextensie toe in Systeeminstellingen > Privacy en beveiliging, en herstart.
   - Lukt dat niet met OpenCore Legacy Patcher, gebruik dan UTM. Dat heeft geen systeemextensie nodig.
2. Download de Debian 13 "netinst"-ISO voor amd64 van debian.org.
3. Maak een VM: **4 vCPU, 8 GB RAM, 60 GB schijf**, netwerk **Bridged Adapter** (zodat je Mac en je router de VM kunnen bereiken).
4. Installeer Debian. Kies bij softwareselectie **alleen** "SSH server" en "standard system utilities", geen bureaublad.
5. Zoek het IP-adres op (`ip a` in de VM) en log vanaf je Mac in: `ssh <gebruiker>@<ip-van-de-vm>`.
6. Geef de VM in je Zyxel-router een vaste DHCP-reservering, zodat het IP niet verandert.

## Stap 3. Docker en kernelinstelling (30 minuten)

Docker Engine volgens de officiële installatie voor Debian:

```bash
sudo apt update && sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
```

Log uit en weer in. Zet dan de kernelinstelling die Elasticsearch nodig heeft, ook na een herstart:

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

## Stap 4. Elastic starten (1 avond)

```bash
git clone https://github.com/<jouw-gebruikersnaam>/home-soc.git
cd home-soc/elastic
cp .env.example .env
nano .env        # wachtwoorden invullen; ENCRYPTION_KEY maken met: openssl rand -hex 32
docker compose up -d
docker compose ps
```

Wacht tot `es01` en `kibana` op "healthy" staan; de eerste keer duurt dat 2 tot 5 minuten.
Open op je Mac `http://<ip-van-de-vm>:5601` en log in als `elastic`.

Voor een privé repo vraagt `git clone` om inloggegevens. Gebruik een fine-grained token met alleen leesrechten op deze repo, of een SSH-deploykey.

**Klaar als:** je bent ingelogd in Kibana en `docker compose ps` toont alles als healthy.

## Stap 5. ES|QL oefenen (doorlopend)

1. Laad in Kibana de voorbeelddata "Sample web logs" (zoek in Kibana op "sample data").
2. Open Discover, schakel over naar ES|QL en probeer:

```esql
FROM kibana_sample_data_logs
| STATS requests = COUNT(*) BY geo.src
| SORT requests DESC
| LIMIT 10
```

```esql
FROM kibana_sample_data_logs
| WHERE bytes > 10000
| KEEP clientip, url, bytes
| SORT bytes DESC
| LIMIT 20
```

Bestaat een veldnaam niet, kijk dan in de veldlijst links. Leg elke vraag en query vast in `docs/esql-oefeningen.md`. Doel: 10 vragen voor 18 januari.

## Stap 6. Zyxel-logs als voorbeeld vastleggen (1 avond)

1. Zet in de Zyxel (Logboekinstelling) Syslog Logging aan, Modus Extern, Syslog-server = **het IP van de VM**, UDP-poort 514. Vink de categorieën aan die in plan v3 staan.
2. Vang op de VM een tijdje de berichten op:

```bash
sudo apt install -y netcat-openbsd
sudo nc -klu 514 | tee ~/zyxel-samples.log
```

   Log in op de router, wijzig iets kleins, verbind een apparaat met de wifi: zo krijg je verschillende soorten regels. Stop met Ctrl+C.
3. Kopieer 20 tot 50 regels naar `elastic/samples/zyxel.log` in je repo. Vervang je publieke IP-adres door `203.0.113.10`.
4. Bouw de parser in Kibana > Dev Tools met `_simulate`, zodat je niets hoeft te installeren:

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      { "grok": { "field": "message", "patterns": ["%{SYSLOG5424PRI}%{GREEDYDATA:zyxel.raw}"] } }
    ]
  },
  "docs": [
    { "_source": { "message": "<plak hier een regel uit zyxel.log>" } }
  ]
}
```

   Breid de processors stap voor stap uit tot de velden netjes gescheiden zijn (tijd, categorie, bron-IP, gebruiker, actie).
5. Sla de werkende pipeline op als `elastic/pipelines/zyxel.json` in je repo.
6. Zet syslog in de router weer uit tot de M720q draait, of laat hem aan: zonder ontvanger gaan de berichten verloren, verder gebeurt er niets.

**Klaar als:** `zyxel.json` staat in Git en splitst voor elke voorbeeldregel de belangrijkste velden uit.

## Stap 7. Zonder hardware (doorlopend)

- Kies 2 of 3 dreigingsactoren die defensie targeten, en noteer per actor de belangrijkste ATT&CK-technieken in `docs/dreigingsactoren.md`.
- Begin aan je SOC-werkwijze in `docs/werkwijze.md`: triage, prioriteringsmatrix, escalatie, levenscyclus van een use case.
- Lees je in op Sigma en Elastic's detection-rules-repo.
