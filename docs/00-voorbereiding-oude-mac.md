# Voorbereiding op de oude MacBook Pro

Doel: alles wat in Git terechtkomt alvast bouwen en testen, zodat het straks ongewijzigd naar de M720q gaat.
De VM zelf gooi je daarna weg.

Uitgangspunt: MacBook Pro eind 2013, quadcore i7, 16 GB, macOS Sonoma via OpenCore Legacy Patcher.
Reken op 3 tot 5 avonden. Dat is een schatting.

**Niet doen op deze Mac:** Windows-VM's bouwen (de evaluatielicentie gaat lopen) en aanvalstools of malware draaien.

Elk commando heeft een regel uitleg erboven, beginnend met `#`. Die regel kun je gewoon mee kopiëren: de shell slaat alles na `#` over.

---

## Stap 1. Repo op GitHub (30 minuten)

1. Zet MFA aan op je GitHub-account, als dat nog niet zo is.
2. Maak een **privé** repo `home-soc` aan, zonder README.
3. Maak op je Mac een SSH-sleutel en voeg hem toe aan GitHub:

```bash
# Maak een nieuw sleutelpaar (ed25519 is het moderne, veilige type); -C zet een label in de sleutel zodat je hem later herkent
ssh-keygen -t ed25519 -C "home-soc macbook"

# Laat macOS de wachtzin van de sleutel onthouden in de sleutelhanger, zodat je hem niet steeds hoeft te typen
ssh-add --apple-use-keychain ~/.ssh/id_ed25519

# Kopieer de PUBLIEKE helft van de sleutel naar het klembord; die plak je bij GitHub (de privésleutel deel je nooit)
pbcopy < ~/.ssh/id_ed25519.pub

# Test de verbinding: GitHub antwoordt met je naam als de sleutel klopt (geen shell-toegang is normaal)
ssh -T git@github.com
```

   Plak de sleutel bij de repo onder Settings > Deploy keys en vink **"Allow write access"** aan. Een deploy key werkt alleen voor deze ene repo; dat is veiliger dan een sleutel voor je hele account.

   GitHub's ED25519-vingerafdruk is `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`. Krijg je bij de eerste verbinding een andere, ga dan niet verder.

4. Pak de starterkit uit op je Mac en push hem:

```bash
# Ga naar de map van de starterkit
cd ~/home-soc

# Maak van deze map een Git-repository, met "main" als naam van de hoofdtak
git init -b main

# Zet alle bestanden klaar voor de eerste vastlegging (.gitignore houdt geheimen zoals .env buiten de deur)
git add .

# Leg de klaargezette bestanden vast als eerste versie, met een korte omschrijving
git commit -m "Starterkit home-soc"

# Koppel je lokale repo aan de repo op GitHub, onder de naam "origin"
git remote add origin git@github.com:Computerror2026/home-soc.git

# Stuur je vastleggingen naar GitHub; -u onthoudt de koppeling, zodat later "git push" genoeg is
git push -u origin main
```

5. Controleer op GitHub dat er **geen** `.env` in de repo staat.

## Stap 2. VirtualBox en een Debian-VM (1 avond)

1. Installeer VirtualBox 7 voor Intel-Macs. Sta de systeemextensie toe in Systeeminstellingen > Privacy en beveiliging, en herstart.
   - Lukt dat niet met OpenCore Legacy Patcher, gebruik dan UTM. Dat heeft geen systeemextensie nodig.
2. Download de Debian 13 "netinst"-ISO voor amd64 van debian.org.
3. Maak een VM: **4 vCPU, 8 GB RAM, 60 GB schijf**, netwerk **Bridged Adapter**. Bridged betekent dat de VM een eigen adres in je thuisnetwerk krijgt, zodat je Mac en je router hem rechtstreeks kunnen bereiken.
4. Installeer Debian. Kies bij softwareselectie **alleen** "SSH server" en "standard system utilities", geen bureaublad. Zonder bureaublad scheelt dat ongeveer 1 GB geheugen.
5. Zoek het IP-adres op en log vanaf je Mac in:

```bash
# (in de VM) Toon de netwerkinterfaces en hun adressen; zoek het adres achter "inet" bij de interface die niet "lo" heet
ip a

# (op je Mac) Log via SSH in op de VM; vanaf nu werk je vanuit Terminal op je Mac
ssh <gebruiker>@<ip-van-de-vm>
```

6. Geef de VM in je Zyxel-router een vaste DHCP-reservering, zodat het IP-adres niet verandert.

## Stap 3. Docker en kernelinstelling (30 minuten)

Docker Engine volgens de officiële installatie voor Debian:

```bash
# Ververs de lijst met beschikbare pakketten en installeer hulpmiddelen: certificaten, curl (downloaden) en git
sudo apt update && sudo apt install -y ca-certificates curl git

# Maak een map voor de handtekeningsleutels van externe pakketbronnen, met de juiste rechten
sudo install -m 0755 -d /etc/apt/keyrings

# Download de officiële sleutel van Docker; daarmee controleert apt dat pakketten echt van Docker komen
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

# Maak de sleutel leesbaar voor apt
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Voeg de pakketbron van Docker toe, met automatisch de juiste processorarchitectuur en Debian-versie
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Lees de nieuwe bron in en installeer Docker, de bijbehorende onderdelen en de Compose-plugin
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Voeg je gebruiker toe aan de groep "docker", zodat je Docker zonder sudo kunt gebruiken (werkt na opnieuw inloggen)
sudo usermod -aG docker $USER
```

Log uit en weer in. Zet dan de kernelinstelling die Elasticsearch nodig heeft:

```bash
# Schrijf de instelling naar een configuratiebestand, zodat hij ook na een herstart blijft gelden;
# Elasticsearch heeft veel "memory maps" nodig en weigert te starten als dit getal te laag is
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf

# Laad alle sysctl-bestanden opnieuw, zodat de instelling meteen actief is
sudo sysctl --system
```

## Stap 4. Elastic starten (1 avond)

De VM heeft een eigen sleutel nodig om de privé repo op te halen. Alleen lezen is genoeg: je bewerkt bestanden op je Mac.

```bash
# (in de VM) Maak een sleutelpaar voor de VM; voeg de publieke sleutel toe als tweede deploy key, ZONDER schrijfrechten
ssh-keygen -t ed25519 -C "home-soc vm"

# Toon de publieke sleutel, zodat je hem kunt kopiëren naar GitHub
cat ~/.ssh/id_ed25519.pub

# Haal een kopie van de repo op naar de VM
git clone git@github.com:Computerror2026/home-soc.git

# Ga naar de map met de Elastic-configuratie
cd home-soc/elastic

# Maak je eigen instellingenbestand op basis van het voorbeeld; .env staat in .gitignore en komt dus nooit in Git
cp .env.example .env

# Maak een willekeurige sleutel van 64 tekens voor Kibana; kopieer de uitvoer naar ENCRYPTION_KEY in .env
openssl rand -hex 32

# Open .env in een eenvoudige teksteditor en vul de wachtwoorden en de sleutel in (opslaan: Ctrl+O, afsluiten: Ctrl+X)
nano .env

# Start alle containers op de achtergrond (-d); de eerste keer worden eerst de images gedownload
docker compose up -d

# Toon de status van de containers; wacht tot es01 en kibana op "healthy" staan
docker compose ps
```

De eerste keer duurt het 2 tot 5 minuten voor alles "healthy" is. De container `setup` stopt vanzelf als hij klaar is; dat is normaal.
Open op je Mac `http://<ip-van-de-vm>:5601` en log in als `elastic`.

Gaat het mis, kijk dan in de logboeken:

```bash
# Toon wat de setup-container deed: certificaten maken en het kibana_system-wachtwoord zetten
docker compose logs setup

# Toon de laatste 50 regels van Elasticsearch, waar de meeste opstartfouten staan
docker compose logs --tail 50 es01
```

**Klaar als:** je bent ingelogd in Kibana en `docker compose ps` toont alles als healthy.

## Stap 5. ES|QL oefenen (doorlopend)

1. Laad in Kibana de voorbeelddata "Sample web logs" (zoek in Kibana op "sample data").
2. Open Discover, schakel over naar ES|QL en probeer onderstaande queries. In ES|QL begint uitleg met `//`.

```esql
// Lees uit de index met voorbeeld-weblogs
FROM kibana_sample_data_logs
// Tel het aantal verzoeken per land van herkomst
| STATS requests = COUNT(*) BY geo.src
// Zet de landen met de meeste verzoeken bovenaan
| SORT requests DESC
// Toon alleen de top 10
| LIMIT 10
```

```esql
// Lees uit dezelfde index
FROM kibana_sample_data_logs
// Houd alleen verzoeken over van meer dan 10.000 bytes
| WHERE bytes > 10000
// Toon alleen de kolommen die je nodig hebt
| KEEP clientip, url, bytes
// Grootste verzoeken eerst
| SORT bytes DESC
// Maximaal 20 resultaten
| LIMIT 20
```

Bestaat een veldnaam niet, kijk dan in de veldlijst links. Leg elke vraag en query vast in `docs/esql-oefeningen.md`. Doel: 10 vragen voor 18 januari.

## Stap 6. Zyxel-logs als voorbeeld vastleggen (1 avond)

1. Zet in de Zyxel (Logboekinstelling) Syslog Logging aan, Modus Extern, Syslog-server = **het IP van de VM**, UDP-poort 514. Vink de categorieën aan die in plan v3 staan.
2. Vang op de VM een tijdje de berichten op:

```bash
# Installeer netcat, een eenvoudig hulpmiddel om netwerkverkeer te ontvangen of te versturen
sudo apt install -y netcat-openbsd

# Luister (-l) op UDP-poort 514 (-u) en blijf luisteren na elk bericht (-k);
# tee toont alles op het scherm én schrijft het naar een bestand. sudo is nodig voor poorten onder 1024
sudo nc -klu 514 | tee ~/zyxel-samples.log
```

   Log in op de router, wijzig iets kleins, verbind een apparaat met de wifi: zo krijg je verschillende soorten regels. Stop met Ctrl+C.
3. Kopieer 20 tot 50 regels naar `elastic/samples/zyxel.log` in je repo (op je Mac). Vervang je publieke IP-adres door `203.0.113.10`, een adres dat speciaal voor documentatie bedoeld is.
4. Bouw de parser in Kibana > Dev Tools met `_simulate`. Daarmee test je een pipeline op voorbeeldregels zonder dat er iets wordt opgeslagen:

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

   JSON kent geen commentaar, dus de uitleg staat hier:
   - `POST _ingest/pipeline/_simulate` vraagt Elasticsearch om een pipeline uit te proberen.
   - `processors` zijn de stappen van de pipeline. `grok` knipt tekst op met patronen: `%{SYSLOG5424PRI}` herkent de prioriteit aan het begin van een syslog-regel (zoals `<134>`), en `%{GREEDYDATA:zyxel.raw}` stopt de rest in het veld `zyxel.raw`.
   - `docs` bevat de voorbeeldregels. Het antwoord laat per regel zien welke velden eruit komen.

   Breid de processors stap voor stap uit tot de velden netjes gescheiden zijn (tijd, categorie, bron-IP, gebruiker, actie).
5. Sla de werkende pipeline op als `elastic/pipelines/zyxel.json` in je repo.
6. Zet syslog in de router weer uit tot de M720q draait, of laat hem aan: zonder ontvanger gaan de berichten verloren, verder gebeurt er niets.

**Klaar als:** `zyxel.json` staat in Git en splitst voor elke voorbeeldregel de belangrijkste velden uit.

Wijzigingen op je Mac vastleggen en naar GitHub sturen:

```bash
# Toon welke bestanden gewijzigd of nieuw zijn
git status

# Zet de nieuwe of gewijzigde bestanden klaar
git add elastic/samples/zyxel.log elastic/pipelines/zyxel.json

# Leg ze vast met een omschrijving van wat je deed
git commit -m "Zyxel: voorbeeldregels en eerste parser"

# Stuur de vastlegging naar GitHub
git push
```

En op de VM de nieuwste versie ophalen:

```bash
# Haal de laatste wijzigingen van GitHub op en voeg ze samen met je lokale kopie
git pull
```

## Stap 7. Zonder hardware (doorlopend)

- Kies 2 of 3 dreigingsactoren die defensie targeten, en noteer per actor de belangrijkste ATT&CK-technieken in `docs/dreigingsactoren.md`.
- Begin aan je SOC-werkwijze in `docs/werkwijze.md`: triage, prioriteringsmatrix, escalatie, levenscyclus van een use case.
- Lees je in op Sigma en Elastic's detection-rules-repo.
