<!-- wiki-sync: erzeugt aus docs/adr/README.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/adr/README.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-05). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# Architekturentscheidungen (ADR)

Jede wichtige Entscheidung bekommt eine kurze Seite mit Datum, Begründung und Folgen. Geändert wird nie die alte Seite, sondern eine neue Entscheidung ersetzt sie (die alte bekommt den Vermerk „ersetzt durch …“).

| Nr. | Entscheidung | Datum |
|---|---|---|
| [0001](ADR-0001-Keine-festen-Adressen-im-Code) | Keine festen Adressen im Code | 2026-12-05 |
| [0002](ADR-0002-Go-PostgreSQL-AGPL-3-0-or-later) | Go, PostgreSQL, AGPL-3.0-or-later | 2026-12-05 |
| [0003](ADR-0003-Ein-massgeblicher-Heimserver-pro-Raum) | Ein maßgeblicher Heimserver pro Raum (abgelöst durch 0013) | 2026-12-05 |
| [0004](ADR-0004-Ereignis-Huelle-Rechtefunktion-und-Echtzeit-Kanal) | Ereignis-Hülle, Rechtefunktion und Echtzeit-Kanal (Bildung der `event_id` teilweise ersetzt durch 0005) | 2026-12-05 |
| [0005](ADR-0005-Loeschen-entfernt-den-Inhalt-Bearbeiten-Threads) | Löschen entfernt den Inhalt, Bearbeiten, Threads | 2026-12-05 |
| [0006](ADR-0006-Direktnachrichten-Ungelesen-Zaehler-Erwaehnungen) | Direktnachrichten, Ungelesen-Zähler, Erwähnungen | 2026-12-05 |
| [0007](ADR-0007-Adresse-aus-der-Anfrage-Host-Modus) | Adresse aus der Anfrage (Host-Modus) | 2026-12-05 |
| [0008](ADR-0008-Anwesenheit-online-offline) | Anwesenheit (online / offline) | 2026-12-05 |
| [0009](ADR-0009-Anhaenge) | Anhänge | 2026-12-05 |
| [0010](ADR-0010-Eigener-Medienserver-SFU-auf-Pion) | Eigener Medienserver (SFU) auf Pion, Anrufverwaltung, Fähigkeits-Token | 2026-12-05 |
| [0011](ADR-0011-Installation-durch-Fremde) | Installation durch Fremde: Plattform, mitgebrachte Datenbank, HTTPS (Entwurf, zwei Fragen offen) | 2026-12-06 |
| [0012](ADR-0012-Knoten-Agenten-und-Verzeichnis-Entwurf) | Knoten, Agenten und Verzeichnis (Entwurf) | 2026-12-06 |
| [0013](ADR-0013-Keine-Foederation) | Keine Föderation | 2026-12-06 |
| [0014](ADR-0014-Erweiterungsmodule-Entwurf) | Erweiterungsmodule (Entwurf) | 2026-12-06 |
| [0015](ADR-0015-Name-OpenSpeakeasy) | Name OpenSpeakeasy | 2026-12-06 |
| [0016](ADR-0016-Gruppenverschluesselung-MLS-mit-ts-mls) | Gruppenverschlüsselung: MLS mit ts-mls | 2026-12-07 |

Neue Entscheidung: Datei `NNNN-kurztitel.md` anlegen und hier eintragen.
