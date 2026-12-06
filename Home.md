<!-- wiki-sync: erzeugt aus docs/manual/README.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/manual/README.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-05). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# Handbuch OpenSpeakeasy

OpenSpeakeasy ist ein selbst gehostetes Kommunikationssystem, das mehrere Teams auf eigenen Servern installieren können. Jeder Server ist ein **Knoten** mit eigenen Konten, Räumen und Daten. Menschen nutzen ihn im Web (Desktop- und Mobil-Clients sind geplant); Agenten sollen ihn über eine API und MCP benutzen (**geplant**, Entwurf: [ADR 0012](ADR-0012-Knoten-Agenten-und-Verzeichnis-Entwurf)). Funktionen: Text, Sprache und später Video, Bildschirmfreigabe, gemeinsamer Editor und Fernhilfe. Jeder Betreiber hostet seinen eigenen Server; Server teilen keine Räume ([ADR 0013](ADR-0013-Keine-Foederation)), ein Client verbindet sich aber mit mehreren Servern (geplant, M7).

> **Wo steht das Projekt?** Es ist im Aufbau (Meilenstein M1, noch nicht abgenommen: [Abnahmematrix](Entwicklung-Abnahmematrix-Meilenstein-M1-T1-bis-T18)). Heute gibt es einen Server (Knoten) mit Konten, Einladungen, Anmeldung, Räumen, Textnachrichten in Echtzeit, Direktnachrichten, Anhängen, Anwesenheit, Sicherung und einem **privaten Sprachgespräch** zwischen zwei Nutzern, dazu einen **Web-Client**. Das alles ist auf **einem Rechner** im Test belegt; ein Gespräch aus zwei getrennten Netzen und der Betrieb auf einem fremden Rechner sind **nicht** belegt. **Noch nicht gebaut** sind der Installationsassistent, Desktop- und Mobil-Clients, der Agenten-Zugang, MCP und der Austausch zwischen Knoten. Jede Seite trägt im Kopf ihren Stand; Seiten über Nichtvorhandenes sind als **geplant** gekennzeichnet. Der Gesamtfahrplan steht im [Entwicklungsplan](https://github.com/hydrahive/openspeakeasy/blob/main/docs/plan/entwicklungsplan.md).

## Ich betreibe einen Server

| Seite | Stand |
|---|---|
| [Server installieren](Server-installieren) | Entwurf |
| [Konfigurationsreferenz](Server-Konfigurationsreferenz) | erzeugt aus dem Code |
| [Server betreiben](Server-betreiben) | aktuell |
| [Schnittstellen des Servers](Server-Schnittstellen-des-Servers) | erzeugt aus dem Code |

## Ich benutze einen Client

| Client | Seite | Stand |
|---|---|---|
| Browser (Desktop) | [Web-Client](Clients-Web-Client-Desktopbrowser) | aktuell (Konten; Nachrichten und Anrufe noch nicht gebaut) |
| Windows, Linux, macOS | [Desktop-Client](Clients-Desktop-Client-Windows-Linux-macOS) | geplant (M6) |
| Android, iPhone | [Mobile Clients](Clients-Mobile-Clients-Android-iPhone) | geplant (M9) |
| Hilfe für fremde Rechner | [Fernhilfe-Helfer](Clients-Fernhilfe-Helfer) | geplant (M6) |

## Aufgaben (Schritt für Schritt)

Hier entstehen Anleitungen, sobald die Funktionen existieren, zum Beispiel „Jemandem bei einem Fehler helfen“ oder „Eine Fernhilfesitzung beenden“. Siehe [Anleitungen](Anleitungen).

## Wie das System gedacht ist

| Seite | Stand |
|---|---|
| [Kennungen und Begriffe](Konzepte-Kennungen-und-Begriffe) | aktuell |
| [Protokoll und Schnittstellen im Überblick](Konzepte-Protokoll-und-Schnittstellen-im-Ueberblick) | aktuell |

## Für Mitwirkende

- [Wie das Handbuch gepflegt wird](Entwicklung-Wie-das-Handbuch-gepflegt-wird)
- [Adressregel: keine festen Adressen im Code](Entwicklung-Adressregel-keine-festen-Adressen-im-Code)
- [Abhängigkeiten von Dritten (T15)](Entwicklung-Abhaengigkeiten-von-Dritten-T15)
- [Mitmachen](https://github.com/hydrahive/openspeakeasy/blob/main/CONTRIBUTING.md)

## So liest du den Stand einer Seite

| Stand | Bedeutung |
|---|---|
| **aktuell** | gegen die laufende Software geprüft, Prüfdatum im Kopf der Seite |
| **erzeugt** | entsteht automatisch aus dem Code und kann nicht abweichen |
| **geplant** | beschreibt eine Funktion, die es noch nicht gibt |
| **Entwurf** | unvollständig oder ungeprüft |
