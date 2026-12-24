# JustDNS Dokumentation

Alle Anleitungen zu **JustDNS**, dem selbst gehosteten DNS-Filter für dein Netzwerk. Jede Anleitung erklärt, was eine Funktion macht und wie du sie Klick für Klick bedienst.

Neu hier? Beginne mit [Installation](guides/installation.md), dann [Ersteinrichtung](guides/setup.md) und [Die Übersicht](guides/overview.md).

## Erste Schritte

| Anleitung | Worum es geht |
| --- | --- |
| [Installation](guides/installation.md) | Docker, Raspberry Pi, Unraid, Proxmox oder NAS: der passende Weg für deine Umgebung |
| [JustDNS in Docker](guides/docker.md) | Images, Volumes, Ports, Compose-Optionen und Sicherheitseinstellungen |
| [Raspberry Pi](guides/raspberry-pi.md) | Installation auf einem Pi mit 64-Bit-System, welche Modelle passen |
| [LXC ohne Docker](guides/lxc.md) | Als systemd-Dienst im Debian-LXC, Pfade, Updates, Port 53 |
| [Ersteinrichtung](guides/setup.md) | Der Einrichtungs-Assistent, dein Admin-Konto, das Anmelden |
| [Die Übersicht](guides/overview.md) | Das Live-Dashboard: Zähler, Diagramm, aktivste Clients |
| [Geräte](guides/devices.md) | Gib den Clients im Netzwerk sprechende Namen |
| [Übernahme aus Pi-hole und AdGuard](guides/uebernahme.md) | Listen, Regeln und Geräte aus einer vorhandenen Installation holen |

## Sehen was passiert

| Anleitung | Worum es geht |
| --- | --- |
| [Das Protokoll](guides/query-log.md) | Was gefragt wurde, von welchem Gerät, wie es beantwortet wurde |
| [Entscheidungs-Trace](guides/decision-trace.md) | Warum eine Anfrage geblockt wurde, mit Sprung zur Regel |
| [Statistik](guides/stats.md) | Anfragen, Cache-Quote, Blockierungen, Latenz im Zeitverlauf |
| [Privatsphäre-Dashboard](guides/privacy-trackers.md) | Mit welchen Firmen jedes Gerät redet |
| [Land und Netz (GeoIP)](guides/geoip.md) | Land und Netz (ASN) hinter jeder Antwort, offline |
| [Weltkarte](guides/world-map.md) | Wohin die Geräte telefonieren, Länder und Netze beobachten |
| [Geplante Berichte](guides/reports.md) | Tägliche oder wöchentliche Zusammenfassungen als HTML oder CSV |
| [Zustand](guides/health.md) | Je Knoten RAM, Festplatte, DNS, Version und Updater |
| [System und Diagnose](guides/system-logs.md) | Support-Bundle, Zeitleiste, Fehler nachstellen |
| [Prometheus-Metriken](guides/metrics.md) | Betriebskennzahlen unter /metrics für externes Monitoring |

## Filtern und schützen

| Anleitung | Worum es geht |
| --- | --- |
| [Sperr- und Erlauben-Listen](guides/lists.md) | Blocklisten abonnieren, einzelne Domains sperren oder erlauben |
| [Erweiterte Adblock-Syntax](guides/extended-syntax.md) | Ausnahmen mit @@ sowie $important, $dnstype und $denyallow |
| [Dienste sperren](guides/blocked-services.md) | Ganze Dienste mit einem Schalter, netzweit oder je Gerät |
| [Phishing-Schutz](guides/phishing.md) | Nachahmer-Domains und frisch registrierte Domains erkennen |
| [Richtlinien je Gerät und Gruppe](guides/policies.md) | Eigene Filterregeln für ein Gerät oder eine Gruppe |
| [Zeitpläne](guides/schedules.md) | Filterung nach Wochenplan pausieren oder verschärfen |
| [DNS-Rewrites](guides/rewrites.md) | Eigene Namen aus festen Adressen beantworten |
| [Browser-Härtung](guides/browser-hardening.md) | Die HTTP-Sicherheits-Header, die das Dashboard sendet |

## DNS

| Anleitung | Worum es geht |
| --- | --- |
| [Einstellungen](guides/settings.md) | Resolver, Tempo, Block-Antwort, Safe Search, Protokollierung |
| [Verschlüsseltes Client-DNS](guides/encrypted-dns.md) | Geräte erreichen JustDNS per DoT und DoH |
| [DNSSEC-Validierung](guides/dnssec.md) | Signaturen prüfen und manipulierte Antworten abweisen |
| [Rekursive Auflösung](guides/recursive-dns.md) | Ab den Root-Servern selbst auflösen statt weiterleiten |
| [Conditional Forwarding](guides/conditional-forwarding.md) | Zonen und Netze an eigene DNS-Server weiterleiten |

## Module

| Anleitung | Worum es geht |
| --- | --- |
| [JustHome](guides/justhome.md) | Startseiten fürs Heimnetz mit eigener Adresse |
| [JustPort](guides/justport.md) | Kurze Namen statt IP und Port, Weiterleitung oder Reverse Proxy |
| [JustZone](guides/justzone.md) | Eigene Zonen mit Wildcards, CNAME und TTL je Eintrag |
| [JustConnect](guides/justconnect.md) | SSH zu deinen Geräten im Browser, Rechte je Benutzer |
| [JustConnect Scripts](guides/justconnect-scripts.md) | Befehle auf mehreren Servern ausführen und vergleichen |
| [JustACME](guides/justacme.md) | Zertifikate von Let's Encrypt oder ZeroSSL per DNS-01 |
| [JustDHCP](guides/dhcp.md) | Eingebauter DHCPv4-Server mit mehreren Pools und Leases |
| [JustGeo](guides/justgeo.md) | Anfragen und Antworten nach Land und ASN filtern |
| [JustSpeed](guides/justspeed.md) | DNS-Geschwindigkeit messen und vergleichen |

## Betrieb

| Anleitung | Worum es geht |
| --- | --- |
| [Benutzer, Rollen und MFA](guides/users-roles-mfa.md) | Konten, Rechte, Zwei-Faktor-Anmeldung und API-Tokens |
| [Passwort und MFA zurücksetzen](guides/password-reset.md) | Zugang per Kommandozeile oder Umgebungsvariable zurückholen |
| [Zertifikate](guides/certificates.md) | Der Zertifikatsspeicher für DoT, DoH und die Module |
| [Verschlüsselung im Ruhezustand](guides/secrets-at-rest.md) | Konten und geheime Einstellungen liegen verschlüsselt auf der Platte |
| [Benachrichtigungen](guides/notifications.md) | Webhook und E-Mail bei Ausfall, Update oder ablaufendem Zertifikat |
| [Aktualisieren](guides/updates.md) | Prüfen und mit einem Klick updaten, mit Sicherung davor |
| [Sicherung und Wiederherstellung](guides/backup.md) | Die ganze Konfiguration in eine Datei und zurück |
| [Hochverfügbarkeit](guides/high-availability.md) | Bis zu acht Knoten, die synchron bleiben und alle antworten |

## Integration

| Anleitung | Worum es geht |
| --- | --- |
| [Home Assistant](guides/home-assistant.md) | JustDNS in Home Assistant anzeigen und steuern |
| [MCP Connector](guides/mcp.md) | Lesender Zugriff für externe Werkzeuge |

## Hilfe

- [Webseite](https://www.justdns.justfuture.at) mit Überblick über alle Funktionen
- [Änderungsverlauf](https://github.com/bonderaustriaAT/JustDNS/blob/main/CHANGELOG.de.md)
- [Fehler melden](https://github.com/bonderaustriaAT/JustDNS/issues)
