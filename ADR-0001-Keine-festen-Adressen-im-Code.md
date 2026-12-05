<!-- wiki-sync: erzeugt aus docs/adr/0001-keine-festen-adressen.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/adr/0001-keine-festen-adressen.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-05). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# ADR 0001: Keine festen Adressen im Code

Datum: 2026-12-05 · Status: gilt

## Entscheidung

Im Repository stehen keine festen IP-Adressen oder Domains eines Betreibers. Alle Adressen sind Konfiguration. Servername (Identität) und öffentliche Adresse sind getrennt.

## Begründung

Das Projekt liegt öffentlich in Git und soll von beliebigen Betreibern betrieben werden; mehrere unabhängige Server müssen aus demselben Build laufen. Vorgabe des Projektinhabers.

## Folgen

Pflichtwerte ohne Standard, Prüfwerkzeug `check-addresses`, Ende-zu-Ende-Tests T17/T18. Regeln: [Adressregel](Entwicklung-Adressregel-keine-festen-Adressen-im-Code).
