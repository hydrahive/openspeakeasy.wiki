<!-- wiki-sync: erzeugt aus docs/manual/konzepte/protokoll.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/manual/konzepte/protokoll.md` im Repository erzeugt (Stand: entwurf). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# Protokoll und Schnittstellen im Überblick

> **Status: Entwurf** – Das Protokoll wird mit M1 festgelegt (Schema unter `protocol/schemas/`). Bis dahin gilt: Nur die in [Schnittstellen](Server-Schnittstellen-des-Servers) aufgelisteten Endpunkte existieren.

Die Planung legt sechs Nahtstellen fest, die früh feststehen müssen, damit spätere Funktionen eigenständig hinzukommen können. Begründung und Einzelheiten stehen im [Entwicklungsplan](https://github.com/hydrahive/shipit-connect/blob/main/docs/plan/entwicklungsplan.md) (Abschnitt 5.7).

| Nr. | Nahtstelle | Stand |
|---|---|---|
| N1 | Kennungen (`@name:servername`, `!zufall:servername`) | **gebaut**, siehe [Kennungen und Begriffe](Konzepte-Kennungen-und-Begriffe) |
| N2 | Ereignis-Hülle (`event_id`, `seq`, `sender`, `type`, `content`, `enc`, `ts`, `prev_hash`, `sig`) | geplant (M1) |
| N3 | Eine zentrale Rechtefunktion `can(benutzer, aktion, ressource)` | geplant (M1) |
| N4 | Ein Echtzeit-Kanal (WebSocket) mit Fortsetzungsposition | geplant (M1) |
| N5 | Kurzlebige Fähigkeits-Token (Medien, Editor, Fernhilfe) | geplant (M1) |
| N6 | Medien-Sitzung als einheitlicher Typ | geplant (M1) |

Die Version der Client-Server-Schnittstelle (`api_version`) steht in `GET /config`. Sie ändert sich nur bei inkompatiblen Änderungen.
