<!-- wiki-sync: erzeugt aus docs/adr/0002-sprache-datenbank-lizenz.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/adr/0002-sprache-datenbank-lizenz.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-05). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# ADR 0002: Go, PostgreSQL, AGPL-3.0-or-later

Datum: 2026-12-05 · Status: gilt

## Entscheidung

Server in Go, Datenbank PostgreSQL. Eigener Code unter AGPL-3.0-or-later; Schemata und Bot-SDK unter Apache-2.0.

## Begründung

Go: eine statische Datei, einfache Nebenläufigkeit. PostgreSQL: Volltextsuche und Mehrbenutzerbetrieb. AGPL verhindert geschlossene Dienst-Forks; offene Schemata erleichtern fremde Clients und Bots. Siehe [Entwicklungsplan](https://github.com/hydrahive/shipit-connect/blob/main/docs/plan/entwicklungsplan.md), Abschnitt 1.3.

## Folgen

Abhängigkeiten werden einzeln mit Lizenz in [THIRD_PARTY.md](https://github.com/hydrahive/shipit-connect/blob/main/THIRD_PARTY.md) geführt. Bibliotheken mit unverträglicher Lizenz sind ausgeschlossen.
