<!-- wiki-sync: erzeugt aus docs/manual/README.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/manual/README.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-09). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# Handbuch OpenSpeakeasy

> **Neu hier?** → **[Loslegen – Server, Apps und Updates](Anleitungen-Loslegen-Server-Apps-und-Updates)**: wo es die Desktop-App für
> Windows und Linux gibt, wie man sie installiert, wie man einen Server aufsetzt und aktuell hält.

OpenSpeakeasy ist ein selbst gehostetes Kommunikationssystem, das mehrere Teams auf eigenen Servern installieren können. Jeder Server ist ein **Knoten** mit eigenen Konten, Räumen und Daten. Menschen nutzen ihn im Browser oder in der Desktop-App für Windows und Linux (Handy-Apps sind geplant); Agenten sollen ihn über eine API und MCP benutzen (**geplant**, Entwurf: [ADR 0012](ADR-0012-Knoten-Agenten-und-Verzeichnis-Entwurf)). Jeder Betreiber hostet seinen eigenen Server; Server teilen keine Räume ([ADR 0013](ADR-0013-Keine-Foederation)), ein Client verbindet sich aber mit mehreren Servern (geplant, M7).

> **Wo steht das Projekt?** Es ist im Aufbau und erst als Vorabversion verfügbar. **Gebaut** sind: Server mit Einrichtungsassistent und Installationsskript, Konten und Einladungen, Räume und Textnachrichten in Echtzeit, Direktnachrichten (meist Ende-zu-Ende verschlüsselt), verschlüsselte private Räume, mehrere Geräte je Konto, Anhänge, Anwesenheit, Hinweise bei neuen Nachrichten, **Sprachgespräche zu zweit** und **offene Sprachkanäle** mit Push-to-Talk, dazu Web-Client und Desktop-App. Geprüft ist das mit automatischen Tests auf **einem Rechner**; Gespräche aus getrennten Netzen und der Betrieb bei fremden Betreibern sind **nicht** systematisch belegt. **Noch nicht gebaut:** Kamera, Bildschirmfreigabe, Editor, Fernhilfe, Handy-Apps, macOS-App, Agenten-Zugang und MCP. Jede Seite trägt im Kopf ihren Stand; Seiten über Nichtvorhandenes sind als **geplant** gekennzeichnet. Der Gesamtfahrplan steht im [Entwicklungsplan](https://github.com/hydrahive/openspeakeasy/blob/main/docs/plan/entwicklungsplan.md).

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
| Browser (Desktop) | [Web-Client](Clients-Web-Client-Desktopbrowser) | aktuell (Nachrichten, Direktnachrichten, Anrufe, Sprachkanäle, Hinweise) |
| Windows, Linux | [Desktop-Client](Clients-Desktop-Client-Windows-Linux) | aktuell (erste Version, unsigniert; macOS geplant) |
| Android, iPhone | [Mobile Clients](Clients-Mobile-Clients-Android-iPhone) | geplant (M9) |
| Hilfe für fremde Rechner | [Fernhilfe-Helfer](Clients-Fernhilfe-Helfer) | geplant (M6) |

## Aufgaben (Schritt für Schritt)

[Loslegen – Server, Apps und Updates](Anleitungen-Loslegen-Server-Apps-und-Updates). Weitere Anleitungen entstehen mit den Funktionen, siehe [Anleitungen](Anleitungen).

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
