# Voorbereiding op de oude MacBook Pro

**Doel:** alles wat in Git terechtkomt alvast bouwen en testen, zodat het straks ongewijzigd naar de M720q gaat. De VM zelf gooi je daarna weg.

**Uitgangspunt:** MacBook Pro eind 2013, quadcore i7, 16 GB, macOS Sonoma via OpenCore Legacy Patcher (OCLP).

**Tijd:** reken op 4 tot 6 avonden. Dat is een schatting; de eerste keer duurt alles langer, en dat is prima.

**Niet doen op deze Mac:** Windows-VM's bouwen (de evaluatielicentie gaat dan al lopen) en aanvalstools of malware draaien.

---

## Hoe je deze handleiding leest

- **Codeblokken** bevatten commando's. Een regel die met `#` begint, is uitleg. Je mag die meekopiëren: de shell slaat alles na `#` over.
- Boven elk blok staat **waar** je het typt:
  - **(Mac)**: in de app Terminal op je Mac. Openen: Cmd+spatie, typ `Terminal`, Enter.
  - **(VM)**: in de Debian-VM, meestal via een SSH-verbinding vanuit Terminal op je Mac.
- Tekst tussen `< >` vervang je door je eigen waarde, **zonder** de haakjes. Voorbeeld: `ssh <gebruiker>@<ip>` wordt `ssh ash@192.168.1.50`.
- Plakken in Terminal: Cmd+V. Daarna Enter.
- **Klaar als:** onder elke stap staat hoe je controleert dat het gelukt is. Ga pas door als dat klopt.
- Zie je iets anders dan beschreven? Kijk eerst in **Problemen oplossen** onderaan. Staat het er niet bij, kopieer dan de **hele** foutmelding (als tekst, niet als foto) en vraag het.

## Begrippen

| Begrip | Betekenis |
| --- | --- |
| VM (virtuele machine) | Een complete computer die als programma op je Mac draait, met eigen besturingssysteem, geheugen en schijf. |
| VirtualBox | Het programma dat VM's draait. |
| ISO | Een bestand dat een installatie-dvd nabootst. Je "stopt" het in de VM om Debian te installeren. |
| Debian | Een Linux-distributie: stabiel, veel gebruikt op servers. |
| Terminal / shell | Het venster waarin je commando's typt. |
| SSH | Versleuteld inloggen op een andere computer via Terminal. Ook GitHub gebruikt SSH-sleutels. |
| SSH-sleutelpaar | Twee bestanden: een **privésleutel** (blijft altijd op je apparaat) en een **publieke sleutel** (die mag je delen, bijvoorbeeld met GitHub). |
| `sudo` | "Voer dit uit als beheerder." Vraagt om **je eigen** wachtwoord. |
| apt | De pakketbeheerder van Debian: installeert en werkt software bij. |
| Docker / container | Een container is een afgeschermd pakketje met een programma en alles wat het nodig heeft. Docker draait containers. |
| Image | De "bouwtekening" van een container, die Docker downloadt. |
| Volume | Opslag van een container die blijft bestaan als de container stopt. |
| Docker Compose | Start meerdere containers tegelijk volgens één bestand (`docker-compose.yml`). |
| Poort | Een "deurnummer" op een computer. Kibana luistert op poort 5601, syslog op 514. |
| Git / commit / push / pull | Git houdt versies bij. Een **commit** is een opslagpunt, **push** stuurt commits naar GitHub, **pull** haalt ze op. |
| Repo | Een map die door Git wordt bijgehouden. |

---

## Stap 1. Repo op GitHub (30 minuten)

> Deze stap heb je al gedaan. Hij staat hier voor de volledigheid.

1. Zet MFA aan op je GitHub-account, als dat nog niet zo is.
2. Maak een **privé** repo `home-soc` aan, zonder README.
3. **(Mac)** Maak een SSH-sleutel en voeg hem toe aan GitHub:

```bash
# Maak een nieuw sleutelpaar (ed25519 is het moderne, veilige type); -C zet een label in de sleutel zodat je hem later herkent.
# Vraagt waar je hem opslaat: druk Enter voor de standaardplek. Vraagt daarna twee keer om een wachtzin: kies er een en zet hem in KeePassXC.
# Je ziet niets verschijnen terwijl je de wachtzin typt. Dat is normaal.
ssh-keygen -t ed25519 -C "home-soc macbook"

# Laat macOS de wachtzin onthouden in de sleutelhanger, zodat je hem niet steeds hoeft te typen
ssh-add --apple-use-keychain ~/.ssh/id_ed25519

# Kopieer de PUBLIEKE helft van de sleutel naar het klembord; die plak je bij GitHub (de privésleutel deel je nooit)
pbcopy < ~/.ssh/id_ed25519.pub

# Test de verbinding; bij succes antwoordt GitHub met "Hi Computerror2026/home-soc! You've successfully authenticated"
ssh -T git@github.com
```

   Plak de sleutel op GitHub: open je repo > **Settings** (tabblad bovenaan) > **Deploy keys** (menu links) > **Add deploy key**. Geef hem een titel, plak de sleutel bij **Key**, zet het vinkje **Allow write access** aan en klik **Add key**.

   Bij de allereerste verbinding vraagt Terminal: `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Controleer dat de getoonde vingerafdruk `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU` is. Klopt hij, typ dan `yes` en Enter. Klopt hij niet, stop dan.

4. **(Mac)** Pak de starterkit uit naar de map `home-soc` in je thuismap en push hem:

```bash
# Ga naar de map van de starterkit (~ betekent: je thuismap)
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

**Klaar als:** je op github.com in je repo de mappen `docs`, `elastic` enzovoort ziet, en er **geen** bestand `.env` tussen staat.

### Later wijzigingen naar GitHub sturen

Dit doe je na elke stap waarin je iets aan de repo hebt veranderd.

```bash
# (Mac) Ga naar je repo
cd ~/home-soc

# Toon wat er gewijzigd is: rood = nog niet klaargezet, groen = klaargezet
git status

# Zet alle wijzigingen in deze map klaar (de punt betekent "alles hier"); controleer eerst dat er geen .env of wachtwoord in de lijst staat
git add .

# Maak een opslagpunt met een omschrijving van wat je deed
git commit -m "Korte omschrijving"

# Stuur het naar GitHub; je ziet "Writing objects: 100%" en als laatste regel "main -> main"
git push
```

---

## Stap 2. VirtualBox en een Debian-VM (1 tot 2 avonden)

### 2a. VirtualBox installeren

1. Ga in Safari naar **virtualbox.org** > **Downloads**.
2. Klik onder "VirtualBox platform packages" op **macOS / Intel hosts**. Er wordt een `.dmg`-bestand gedownload (ongeveer 150 MB). Let op: **niet** "Apple Silicon hosts"; je oude Mac heeft een Intel-processor.
3. Open het `.dmg`-bestand in je map Downloads. Er opent een venster. Dubbelklik op **VirtualBox.pkg**.
4. Klik door het installatieprogramma: **Ga door** > **Installeer**. Vul je Mac-wachtwoord in als daarom gevraagd wordt.
5. Krijg je een melding dat "systeemsoftware van ontwikkelaar Oracle America" is geblokkeerd? Open dan  > **Systeeminstellingen** > **Privacy en beveiliging**, scrol naar beneden en klik bij die melding op **Sta toe**. Herstart daarna je Mac.
6. Start VirtualBox vanuit de map Programma's.

**Klaar als:** het venster "Oracle VirtualBox Manager" opent zonder foutmelding.

**Lukt het niet** (bijvoorbeeld de melding komt niet, of VMs starten niet met een fout over een "kernel driver")? Dat kan door OCLP komen. Stop dan en gebruik UTM (mac.getutm.app), dat geen systeemextensie nodig heeft. Vraag om de UTM-variant van deze stap; de rest van de handleiding blijft gelijk.

### 2b. De Debian-ISO downloaden

1. Ga naar https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/
2. Download het bestand dat eindigt op **`-amd64-netinst.iso`** (ongeveer 750 MB). Download in dezelfde map ook **`SHA512SUMS`**.
3. **(Mac)** Controleer dat de download heel en echt is:

```bash
# Ga naar je map Downloads
cd ~/Downloads

# Bereken de controlesom van de ISO; het resultaat is een lange reeks letters en cijfers
shasum -a 512 debian-*-amd64-netinst.iso

# Toon de regel uit SHA512SUMS die bij de netinst-ISO hoort, om te vergelijken
grep netinst SHA512SUMS
```

**Klaar als:** de lange reeks uit beide commando's precies gelijk is. Vergelijk de eerste en laatste 8 tekens; dat is in de praktijk genoeg.

### 2c. De VM aanmaken

1. Klik in VirtualBox op **New** (of **Nieuw**).
2. Op de pagina **Name and Operating System**:
   - **Name:** `home-soc-prep`
   - **ISO Image:** klik op het pijltje > **Other…** en kies de netinst-ISO in Downloads.
   - Type en versie vult VirtualBox meestal zelf in: **Linux**, **Debian (64-bit)**. Staat er iets anders, zet het dan zo.
   - Zet het vinkje **Install OS Using Unattended Installation** (of "Unattended Install") **uit**. Je installeert zelf, zodat je weet wat er gebeurt en zelf bepaalt wat er wel en niet op komt.
3. Op de pagina **Specify Virtual Hardware** (of "Hardware"):
   - **Base Memory:** `8192` MB
   - **Processors:** `4`
   - **Use EFI:** **uit** laten.
4. Op de pagina voor de virtuele harde schijf: **Create a Virtual Hard Disk Now**, **Disk Size** `60` GB. Het bestand groeit pas als het vol raakt; het neemt dus niet meteen 60 GB in beslag.
5. Klik **Finish**. De VM staat nu links in de lijst.
6. Selecteer de VM en klik **Settings** > **Network** > **Adapter 1**:
   - **Attached to:** **Bridged Adapter**
   - **Name:** de verbinding die je Mac nu gebruikt: **Wi-Fi (en0)** of je ethernetadapter.
   - Klik **OK**.

   *Waarom bridged?* Dan krijgt de VM een eigen adres in je thuisnetwerk, net als een echte computer. Je Mac en je Zyxel-router kunnen hem zo rechtstreeks bereiken (nodig in stap 6).

### 2d. Debian installeren

Klik **Start**. Er opent een venster met het Debian-installatiemenu. In het installatieprogramma werk je met het toetsenbord: **pijltjes** om te kiezen, **spatie** om een vinkje aan of uit te zetten, **Tab** om naar de knoppen te springen, **Enter** om te bevestigen.

> Klik je in het VM-venster, dan "vangt" de VM je muis en toetsenbord. Loslaten: druk de **linker Cmd-toets**. De toets staat rechtsonder in het VM-venster.

| Scherm | Wat je kiest | Waarom |
| --- | --- | --- |
| Installer menu | **Install** (niet "Graphical install", al werkt dat ook) | Snel en eenvoudig. |
| Select a language | **English** | Foutmeldingen in het Engels zijn veel beter te googelen. |
| Select your location | **other** > **Europe** > **Netherlands** | Goede tijdzone. |
| Configure locales | **United States - en_US.UTF-8** | Past bij Engels. |
| Keyboard | **American English** | Standaard Mac-indeling (US). |
| Hostname | `soc-prep` | Naam van de VM in je netwerk. |
| Domain name | leeg laten, Enter | Niet nodig thuis. |
| Root password | **Leeg laten**, twee keer Enter | Dan krijgt je eigen gebruiker automatisch beheerrechten via `sudo`. Dat is veiliger en makkelijker. |
| Full name / username | bijvoorbeeld `ash` | Dit is je inlognaam. |
| Password | een sterk wachtwoord, **in KeePassXC zetten** | Je typt het bij inloggen en bij `sudo`. |
| Partition disks | **Guided - use entire disk** > de enige schijf > **All files in one partition** > **Finish partitioning and write changes to disk** > **Yes** | Wist alleen de virtuele schijf, niet je Mac. |
| Scan extra installation media? | **No** | |
| Debian archive mirror country | **Netherlands** > **deb.debian.org** | Snelle download. |
| HTTP proxy | leeg laten, Enter | |
| Popularity contest | **No** | Geen gebruiksgegevens delen. |
| Software selection | Zie hieronder | |
| Install GRUB boot loader? | **Yes** > **/dev/sda** | Zonder dit start de VM niet. |
| Installation complete | **Continue** | De VM herstart. |

**Software selection, belangrijk:** standaard staan "Debian desktop environment" en "GNOME" aan. Zet die **uit** (pijltje erheen, spatie). Zet **SSH server** en **standard system utilities** **aan**. Het ziet er dan zo uit:

```
[ ] Debian desktop environment
[ ] ... GNOME
...
[*] SSH server
[*] standard system utilities
```

Spring met **Tab** naar **Continue** en druk Enter. Zonder bureaublad scheelt het ongeveer 1 GB geheugen, en een server heeft er geen.

De installatie downloadt pakketten en duurt 10 tot 20 minuten.

**Start na de herstart opnieuw het installatiemenu?** Dan zit de ISO er nog in. Sluit de VM (Machine > ACPI Shutdown, of het venster sluiten > Power off), haal de ISO weg via Settings > Storage > de cd-schijf > schijfje-icoon rechts > **Remove Disk from Virtual Drive**, en start opnieuw.

**Klaar als:** je een zwart scherm ziet met `soc-prep login:`. Typ je gebruikersnaam, Enter, je wachtwoord (je ziet niets tijdens het typen), Enter. Je ziet nu iets als `ash@soc-prep:~$`. Dat heet de **prompt**: de VM wacht op een commando.

### 2e. IP-adres opzoeken en inloggen vanaf je Mac

**(VM)** Typ in het VM-venster:

```bash
# Toon de netwerkadressen van de VM
ip a
```

Je ziet twee blokken. Negeer `lo` (dat is de VM zelf). Zoek het blok `enp0s3` en daarin de regel die begint met `inet`, bijvoorbeeld `inet 192.168.1.50/24`. Het IP-adres is het deel vóór de `/`: `192.168.1.50`. Schrijf ook het adres achter `link/ether` op (iets als `08:00:27:ab:cd:ef`); dat is het MAC-adres, nodig voor de router.

**(Mac)** Open Terminal en log in op de VM:

```bash
# Log via SSH in op de VM; vervang gebruiker en IP door die van jou
ssh <gebruiker>@<ip-van-de-vm>
```

De eerste keer vraagt Terminal `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Dat is normaal bij een nieuwe machine: typ `yes`, Enter. Vul daarna je VM-wachtwoord in.

**Klaar als:** de prompt in Terminal op je Mac verandert in `ash@soc-prep:~$`. Vanaf nu werk je **alleen nog vanuit Terminal op je Mac**: daar kun je kopiëren en plakken, in het VM-venster niet. Het VM-venster mag je minimaliseren, maar niet sluiten. Uitloggen uit de VM: typ `exit`.

### 2f. Vast IP-adres in de Zyxel

Anders kan de router de VM na een herstart een ander adres geven, en dan klopt de rest niet meer.

1. Open in je browser de webpagina van je Zyxel (meestal `http://192.168.1.1`) en log in als beheerder.
2. Zoek de DHCP-instellingen. Bij de VMG8825 is dat meestal **Network Setting** > **Home Networking** > tabblad **Static DHCP** (de naam kan per firmware iets afwijken).
3. Klik **Static DHCP Configuration** of **Add new**, vul het MAC-adres uit stap 2e in en het IP-adres dat de VM nu heeft. Sla op.

**Klaar als:** de VM in die lijst staat. Herstart de VM (`sudo reboot`), wacht een minuut en log opnieuw in met `ssh`. Lukt dat met hetzelfde adres, dan is het goed.

---

## Stap 3. Docker en kernelinstelling (30 tot 60 minuten)

Alles in deze stap typ je **(VM)**, via SSH vanaf je Mac.

**Over `sudo`:** de eerste keer vraagt het `[sudo] password for ash:`. Typ je **VM-wachtwoord**; je ziet niets tijdens het typen. Daarna onthoudt het je wachtwoord 15 minuten.

**Plak de commando's één blok per keer**, of beter: één commando per keer, en kijk of het zonder foutmelding eindigt. Een regel met `E:` of `error` betekent dat er iets mis is. Een regel met `W:` is een waarschuwing en meestal onschuldig.

```bash
# Ververs de lijst met beschikbare pakketten en installeer hulpmiddelen: certificaten, curl (downloaden) en git (versiebeheer)
sudo apt update && sudo apt install -y ca-certificates curl git

# Maak een map voor de handtekeningsleutels van externe pakketbronnen, met de juiste rechten
sudo install -m 0755 -d /etc/apt/keyrings

# Download de officiële sleutel van Docker; daarmee controleert apt dat pakketten echt van Docker komen
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

# Maak de sleutel leesbaar voor apt
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Het volgende commando is één lange regel. Kopieer hem in zijn geheel:

```bash
# Voeg de pakketbron van Docker toe, met automatisch de juiste processorarchitectuur en Debian-versie
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Dit commando toont niets als het goed gaat. Geen uitvoer is hier dus een goed teken.

```bash
# Lees de nieuwe bron in en installeer Docker, de bijbehorende onderdelen en de Compose-plugin (duurt 1 tot 3 minuten)
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Voeg je gebruiker toe aan de groep "docker", zodat je Docker zonder sudo kunt gebruiken (werkt pas na opnieuw inloggen)
sudo usermod -aG docker $USER
```

Log nu uit en weer in, anders werkt de groepswijziging niet:

```bash
# Log uit uit de VM; je bent dan weer in Terminal op je Mac
exit

# (Mac) Log opnieuw in op de VM
ssh <gebruiker>@<ip-van-de-vm>

# (VM) Toon de groepen waar je lid van bent; "docker" moet in de lijst staan
groups

# Start een piepkleine testcontainer; die downloadt een image en print "Hello from Docker!"
docker run hello-world
```

**Klaar als:** je `Hello from Docker!` ziet staan. Zie je `permission denied ... docker.sock`, dan ben je niet opnieuw ingelogd of klopt `usermod` niet; zie Problemen oplossen.

Zet nu de kernelinstelling die Elasticsearch nodig heeft:

```bash
# Schrijf de instelling naar een configuratiebestand, zodat hij ook na een herstart blijft gelden;
# Elasticsearch heeft veel "memory maps" nodig en weigert te starten als dit getal te laag is
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf

# Laad alle sysctl-bestanden opnieuw, zodat de instelling meteen actief is
sudo sysctl --system

# Controle: toont de huidige waarde
sysctl vm.max_map_count
```

**Klaar als:** het laatste commando `vm.max_map_count = 262144` toont.

**Tip:** maak nu in VirtualBox een **snapshot** van de VM (selecteer de VM > het menu-icoon naast de naam > **Snapshots** > **Take**, naam `docker-klaar`). Gaat er later iets mis, dan kun je hiernaar terug.

---

## Stap 4. Elastic starten (1 avond)

### 4a. De VM toegang geven tot je repo

De VM heeft een eigen sleutel nodig om je privé repo op te halen. Alleen lezen is genoeg: je bewerkt bestanden op je Mac en haalt ze in de VM op.

```bash
# (VM) Maak een sleutelpaar voor de VM; druk drie keer Enter (standaardplek, geen wachtzin: de VM gebruikt hem onbeheerd)
ssh-keygen -t ed25519 -C "home-soc vm"

# Toon de publieke sleutel; selecteer de hele regel (begint met ssh-ed25519) en kopieer met Cmd+C
cat ~/.ssh/id_ed25519.pub
```

Voeg hem toe op GitHub: repo > **Settings** > **Deploy keys** > **Add deploy key**, titel `soc-prep VM`, plak de sleutel, laat **Allow write access UIT**, klik **Add key**. Je hebt nu twee deploy keys: één voor je Mac (schrijven) en één voor de VM (alleen lezen).

```bash
# (VM) Haal een kopie van de repo op; bij de vraag over de vingerafdruk: controleer SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU en typ yes
git clone git@github.com:Computerror2026/home-soc.git

# Ga naar de map met de Elastic-configuratie
cd home-soc/elastic

# Toon de bestanden in deze map (-a toont ook verborgen bestanden die met een punt beginnen); je ziet o.a. docker-compose.yml en .env.example
ls -a
```

**Klaar als:** `ls -a` de bestanden `docker-compose.yml` en `.env.example` toont.

### 4b. Wachtwoorden en sleutel invullen

Maak in KeePassXC twee nieuwe items, **"lab elastic"** en **"lab kibana_system"**. Gebruik de wachtwoordgenerator met **alleen hoofdletters, kleine letters en cijfers**, lengte **24**.

> **Waarom geen speciale tekens?** Tekens als `$ ' " \ # !` en spaties breken het `.env`-bestand of het setup-script. Een `$` wordt bijvoorbeeld gelezen als "hier komt een variabele". 24 tekens uit letters en cijfers zijn ruim sterk genoeg.

```bash
# (VM) Maak je eigen instellingenbestand op basis van het voorbeeld; .env staat in .gitignore en komt dus nooit in Git
cp .env.example .env

# Maak een willekeurige sleutel van 64 tekens voor Kibana; selecteer en kopieer de uitvoer
openssl rand -hex 32

# Open .env in de teksteditor nano
nano .env
```

**Werken in nano:**
- Je beweegt met de **pijltjestoetsen**; de muis werkt niet.
- Ga naar de regel `ELASTIC_PASSWORD=` en plak het wachtwoord direct achter het `=`-teken, **zonder spaties en zonder aanhalingstekens**: `ELASTIC_PASSWORD=Ab3dEf...`.
- Doe hetzelfde bij `KIBANA_PASSWORD=` (het tweede wachtwoord) en `ENCRYPTION_KEY=` (de uitvoer van `openssl`).
- Opslaan: **Ctrl+O** (letter O), dan **Enter** om de bestandsnaam te bevestigen.
- Afsluiten: **Ctrl+X**.
- Let op: het is **Ctrl**, niet Cmd.

```bash
# Controle: toont alleen de drie regels die je hebt ingevuld; achter elk "=" moet nu een waarde staan
grep -E "PASSWORD|ENCRYPTION_KEY" .env
```

Laat de overige waarden in `.env` staan zoals ze zijn. Ze zijn afgestemd op deze VM: Elasticsearch krijgt 2 GB heap.

### 4c. Starten

```bash
# Start alle containers op de achtergrond (-d); de eerste keer worden eerst de images gedownload (ongeveer 1,5 GB, enkele minuten)
docker compose up -d
```

Je ziet voortgangsbalken voor het downloaden en daarna regels als `Container elastic-es01-1  Started`.

```bash
# Toon de status van de containers
docker compose ps
```

Wacht 2 tot 5 minuten en herhaal `docker compose ps` (pijltje omhoog + Enter herhaalt het vorige commando). Het is goed als je dit ziet:

- `es01`: **Up … (healthy)**
- `kibana`: **Up … (healthy)**
- `setup`: staat niet meer in de lijst, of als **Exited (0)**. Dat is goed: die container doet zijn werk en stopt.

Staat er na 10 minuten nog `(health: starting)` of `unhealthy`, kijk dan in Problemen oplossen.

### 4d. Inloggen in Kibana

Open op je Mac in Safari: `http://<ip-van-de-vm>:5601`. Log in met gebruikersnaam `elastic` en het wachtwoord uit "lab elastic" in KeePassXC.

Kibana kan bij de eerste keer vragen of je met voorbeelddata wilt beginnen ("Welcome to Elastic"). Kies **Explore on my own**.

**Klaar als:** je in Kibana bent ingelogd en `docker compose ps` beide containers als healthy toont.

**Containers stoppen en starten** (bijvoorbeeld voordat je je Mac afsluit):

```bash
# (VM, in de map home-soc/elastic) Stop de containers netjes; je data blijft bewaard
docker compose stop

# Start ze later weer
docker compose start
```

Zet de VM daarna uit met `sudo poweroff`. De containers starten na het aanzetten van de VM vanzelf weer (`restart: unless-stopped`), tenzij je ze met `stop` hebt gestopt.

---

## Stap 5. ES|QL oefenen (doorlopend)

ES|QL is de querytaal van Elastic, vergelijkbaar met KQL in Sentinel of SPL in Splunk: je begint bij een bron en zet er stappen achter met `|`.

1. Voorbeelddata laden: klik in Kibana bovenaan in de zoekbalk, typ `sample data` en kies het resultaat **Sample data**. Klik bij **Sample web logs** op **Add data**. Na een halve minuut staat er **View data**.
2. Open het menu (☰ linksboven) > **Discover**.
3. Schakel naar ES|QL: klik rechtsboven op **Try ES|QL** of kies bij de taalkeuze **ES|QL**. (De plek van deze knop verschilt per Kibana-versie.)
4. Zet rechtsboven de tijdkiezer op **Last 1 year** of ruimer, anders zie je mogelijk niets.
5. Wis de query in het invoerveld, plak een van de queries hieronder en klik **▶ Run** (of Cmd+Enter).

In ES|QL begint uitleg met `//`.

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

**Klaar als:** je een tabel met resultaten ziet. Een rode foutmelding als `Unknown column [...]` betekent dat een veldnaam niet bestaat: kijk in de veldlijst links wat er wel is.

Leg elke vraag en query vast in `docs/esql-oefeningen.md` op je Mac en push hem (zie "Later wijzigingen naar GitHub sturen" in stap 1). Doel: 10 vragen voor 18 januari.

---

## Stap 6. Zyxel-logs als voorbeeld vastleggen (1 avond)

### 6a. Syslog aanzetten in de router

1. Log in op de webpagina van je Zyxel.
2. Ga naar **Maintenance** > **Log Setting** (Nederlands: **Onderhoud** > **Logboekinstelling**).
3. Zet **Syslog Logging** aan, **Mode** op **Remote** (of "Extern"), **Syslog Server** = **het IP van je VM**, **UDP Port** = `514`.
4. Vink aan: Account, Attack, Firewall, HTTP, UPNP, DHCP Server, WAN-DHCP, PPPoE, System, TR-069, Wireless. Laat uit: xDSL, Voice, IGMP, ACL, MAC Filter.
5. Klik **Apply**.

### 6b. Berichten opvangen in de VM

```bash
# (VM) Installeer netcat, een eenvoudig hulpmiddel om netwerkverkeer te ontvangen of te versturen
sudo apt install -y netcat-openbsd

# Luister (-l) op UDP-poort 514 (-u) en blijf luisteren na elk bericht (-k);
# tee toont alles op het scherm én schrijft het naar een bestand. sudo is nodig voor poorten onder 1024
sudo nc -klu 514 | tee ~/zyxel-samples.log
```

Het scherm blijft nu "hangen". Dat is goed: het wacht op berichten. Doe nu op de router dingen die logregels opleveren: uitloggen en weer inloggen, één keer met een fout wachtwoord inloggen, een telefoon opnieuw met de wifi verbinden. Je ziet regels verschijnen die beginnen met iets als `<134>`.

Heb je 20 tot 50 regels, stop dan met **Ctrl+C**.

**Klaar als:** `wc -l ~/zyxel-samples.log` (telt de regels in het bestand) meer dan 20 toont. Zie je na 5 minuten niets, kijk dan in Problemen oplossen.

### 6c. De regels naar je Mac halen en anonimiseren

```bash
# (Mac, NIET in de VM: typ eerst "exit" als je nog in de VM zit)
# Kopieer het bestand via SSH van de VM naar de map samples in je repo (scp = secure copy)
scp <gebruiker>@<ip-van-de-vm>:~/zyxel-samples.log ~/home-soc/elastic/samples/zyxel.log

# Open het bestand in TextEdit
open -a TextEdit ~/home-soc/elastic/samples/zyxel.log
```

Vervang in TextEdit (**Wijzig** > **Zoek** > **Zoek en vervang**, of Cmd+Option+F):
- je **publieke IP-adres** door `203.0.113.10` (een adres dat speciaal voor documentatie bedoeld is). Je publieke IP-adres vind je op de statuspagina van je Zyxel bij "WAN IP" of "Internet".
- namen van apparaten of personen (bijvoorbeeld "iPhone-van-…") door iets algemeens als `phone01`.

Sla op met Cmd+S. Krijg je de vraag in welk formaat: kies **platte tekst** en laat de extensie `.log` staan.

### 6d. De parser bouwen in Kibana

Open in Kibana het menu ☰ > **Management** > **Dev Tools**. Links typ je verzoeken, rechts komt het antwoord. Wis wat er links staat en plak:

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

Vervang `<plak hier een regel uit zyxel.log>` door een echte regel, **binnen** de aanhalingstekens. Staat er in die regel zelf een `"`, zet er dan een `\` voor. Klik op het ▶-pijltje naast `POST`.

JSON kent geen commentaar, dus de uitleg staat hier:
- `POST _ingest/pipeline/_simulate` vraagt Elasticsearch om een pipeline uit te proberen, zonder iets op te slaan.
- `processors` zijn de stappen van de pipeline. `grok` knipt tekst op met patronen: `%{SYSLOG5424PRI}` herkent de prioriteit aan het begin van een syslog-regel (zoals `<134>`), en `%{GREEDYDATA:zyxel.raw}` stopt de rest in het veld `zyxel.raw`.
- `docs` bevat de voorbeeldregels. Je kunt er meer toevoegen, gescheiden door een komma.

**Klaar als (eerste versie):** rechts een antwoord staat met `zyxel.raw` en zonder `"error"`. Breid daarna de processors stap voor stap uit tot tijd, categorie, bron-IP, gebruiker en actie in eigen velden staan. Dit is een leerstap: vraag gerust om hulp met je (geanonimiseerde) voorbeeldregels.

Sla de werkende pipeline op je Mac op als `elastic/pipelines/zyxel.json` en push hem.

### 6e. Router

Laat syslog aan of zet het uit tot de M720q draait. Zonder ontvanger gaan de berichten verloren; verder gebeurt er niets.

**Klaar als:** `zyxel.json` en `zyxel.log` in Git staan en de pipeline voor elke voorbeeldregel de belangrijkste velden uitsplitst.

### Nieuwste versie ophalen in de VM

```bash
# (VM) Ga naar de repo en haal de laatste wijzigingen van GitHub op
cd ~/home-soc && git pull
```

---

## Stap 7. Zonder hardware (doorlopend)

- Kies 2 of 3 dreigingsactoren die defensie targeten, en noteer per actor de belangrijkste ATT&CK-technieken in `docs/dreigingsactoren.md`.
- Begin aan je SOC-werkwijze in `docs/werkwijze.md`: triage, prioriteringsmatrix, escalatie, levenscyclus van een use case.
- Lees je in op Sigma en Elastic's detection-rules-repo.

---

## Problemen oplossen

### Git en GitHub

| Melding | Oorzaak | Oplossing |
| --- | --- | --- |
| `Permission denied (publickey)` | GitHub herkent je sleutel niet. | Controleer of de publieke sleutel als deploy key bij de repo staat. Op de Mac: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` en opnieuw proberen. |
| `The key you are authenticating with has been marked as read only` | Deploy key zonder schrijfrechten. | Op de Mac: verwijder de deploy key en voeg hem opnieuw toe met **Allow write access**. In de VM is dit juist goed: daar push je niet. |
| `not a git repository` | Je zit in de verkeerde map. | `cd ~/home-soc` |
| `nothing to commit, working tree clean` | Niets gewijzigd. | Geen probleem. |
| `rejected ... fetch first` | GitHub heeft wijzigingen die jij nog niet hebt. | `git pull`, daarna `git push`. |
| Vreemd tekstscherm na `git pull` ("Merge branch …") | Git opent een editor voor een samenvoegbericht. | Typ `:wq` en Enter. |

### VirtualBox en Debian

| Probleem | Oplossing |
| --- | --- |
| VM start niet: "kernel driver not installed" of "rc=-1908" | De systeemextensie is niet toegestaan. Privacy en beveiliging > **Sta toe**, herstart. Lukt dat niet onder OCLP: gebruik UTM. |
| Installatiemenu verschijnt opnieuw na installatie | ISO nog gekoppeld: zie stap 2d. |
| `ip a` toont bij `enp0s3` geen `inet`-regel | Geen adres van de router. Controleer dat de netwerkadapter **Bridged** is op de juiste verbinding (Wi-Fi of ethernet). Werkt bridged via wifi niet, probeer een ethernetkabel. |
| `ssh: connect to host … Connection refused` | SSH-server niet geïnstalleerd. In de VM: `sudo apt install -y openssh-server`. |
| `ssh: … Operation timed out` | Verkeerd IP-adres of de VM staat uit. Controleer met `ip a` in de VM. |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | Normaal als je de VM opnieuw hebt geïnstalleerd op hetzelfde IP. Op de Mac: `ssh-keygen -R <ip-van-de-vm>` (verwijdert de oude vingerafdruk) en opnieuw inloggen. |
| `ash is not in the sudoers file` | Je hebt bij installatie toch een root-wachtwoord gezet. Log in als root met `su -`, typ `usermod -aG sudo ash`, `exit`, en log opnieuw in. |

### Docker en Elastic

| Probleem | Oplossing |
| --- | --- |
| `permission denied while trying to connect to the Docker daemon socket` | Je bent na `usermod` niet opnieuw ingelogd. `exit` en opnieuw `ssh`. Controleer met `groups`. |
| `es01` blijft "starting" of stopt, met `max virtual memory areas vm.max_map_count [65530] is too low` in `docker compose logs --tail 50 es01` | Stap 3 (kernelinstelling) opnieuw doen. |
| `es01` stopt met `exit code 137` | Te weinig geheugen. Controleer dat de VM 8 GB heeft en `ES_HEAP=2g` in `.env` staat. |
| `setup` toont steeds `Set ELASTIC_PASSWORD in the .env file` | Wachtwoord niet ingevuld of `.env` niet opgeslagen. Controleer met `grep PASSWORD .env`. |
| `kibana` blijft unhealthy | Kijk in `docker compose logs setup`: staat er geen `All done!`, dan is het kibana_system-wachtwoord niet gezet. Vaak door een speciaal teken in het wachtwoord. |
| Wachtwoord gewijzigd in `.env`, maar inloggen lukt niet | Wachtwoorden worden alleen de eerste keer ingesteld. Begin opnieuw: `docker compose down -v` (wist alle Elastic-data en certificaten in deze VM) en daarna `docker compose up -d`. |
| Kibana-pagina laadt niet in Safari | Gebruik `http://` (niet `https://`) en poort `5601`. Controleer met `docker compose ps` dat kibana healthy is. |

**Logboeken bekijken:**

```bash
# (VM, in de map home-soc/elastic) Toon wat de setup-container deed: certificaten maken en het kibana_system-wachtwoord zetten
docker compose logs setup

# Toon de laatste 50 regels van Elasticsearch, waar de meeste opstartfouten staan
docker compose logs --tail 50 es01

# Toon de laatste 50 regels van Kibana
docker compose logs --tail 50 kibana
```

### Zyxel-syslog

| Probleem | Oplossing |
| --- | --- |
| Na 5 minuten geen regels in `nc` | Controleer in de router het IP van de VM en poort 514, en dat je op **Apply** hebt geklikt. Doe iets dat zeker een logregel geeft, zoals uit- en inloggen op de router. Controleer of de VM nog hetzelfde IP heeft (`ip a`). |
| `nc: Address already in use` | Er luistert al iets op poort 514, bijvoorbeeld een `nc` die nog draait. Sluit dat venster of herstart de VM. |
| `scp: No such file or directory` | Je typte het `scp`-commando in de VM in plaats van op je Mac. Typ `exit` en probeer opnieuw. |
