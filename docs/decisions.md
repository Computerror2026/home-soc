# Beslissingen

Korte log van architectuurkeuzes. Nieuwste bovenaan. Per keuze: wat, waarom, en wanneer we hem heroverwegen.

| Datum | Beslissing | Waarom | Heroverwegen als |
| --- | --- | --- | --- |
| 2026-12-15 | Terraform, TheHive en een documentatiesite uitgesteld of geschrapt | Veel werk, weinig leerwaarde voor een SOC-lead | De Luchtmacht een van deze gebruikt |
| 2026-12-15 | Elastic en SOC-tools in Docker Compose binnen Debian-VM's; Windows, OPNsense en Kali als VM's | Makkelijk upgraden en herbouwen vanuit Git | Blijkt dat de Luchtmacht packages of ECK gebruikt: dan een sprint daarop |
| 2026-12-15 | Lab op een Lenovo M720q (i5-8400T, 64 GB) met Proxmox, altijd aan; MacBook is alleen werkplek | Echte AD, alle aanvalstests toegestaan, volledige isolatie | Lokale AI belangrijk wordt (dan AI-box erbij) |
| 2026-12-15 | Elastic Basic (gratis) | Zelfde product als de Luchtmacht; connectors, ML, AI en Workflows zijn betaald | Workflows testen we in de 30-dagen-trial |
| 2026-12-15 | Thuisrouter Zyxel VMG8825-T50 stuurt syslog (UDP 514) | Eerste eigen databron en parser | Provider zet de instelling terug (regel: geen logs in 1 uur) |
| 2026-12-17 | Voorbereiding op de oude MacBook Pro (2013): alleen wat in Git terechtkomt | VM's worden op de M720q opnieuw opgebouwd | - |
