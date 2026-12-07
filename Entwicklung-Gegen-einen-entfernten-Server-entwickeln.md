<!-- wiki-sync: erzeugt aus docs/entwicklung/client-entwicklung.md (nicht von Hand ändern) -->
> Diese Seite wird automatisch aus `docs/entwicklung/client-entwicklung.md` im Repository erzeugt (Stand: aktuell, geprüft am 2026-12-07). Änderungen bitte dort vornehmen; Änderungen im Wiki werden beim nächsten Lauf überschrieben.

# Gegen einen entfernten Server entwickeln

Für die Arbeit an einem Client (vor allem am Web-Client) brauchst du einen laufenden Server mit echten
Antworten — ohne selbst `make build`, eine Datenbank und einen Einrichtungsassistenten durchlaufen zu
müssen. Im Team gibt es dafür einen gemeinsamen Test-Server; die Adresse bekommst du von der Person,
die ihn betreibt.

> **Gemeinsamer Server, keine echten Daten.** Er wird bei jeder Aktualisierung kurz neu gestartet
> ([`deploy/update.sh`](#update-des-servers)) und dient nur dem Ausprobieren. Lege kein Konto an, dem
> du vertraulichen Inhalt zutraust.

## Konto anlegen

Ein Konto entsteht nur über eine **Einladung**. Bitte die Person mit Besitzer-Rolle auf dem
Test-Server um einen Einladungslink (Seite `#/verwaltung` im Web-Client, Abschnitt Einladungen) oder
führe `speakeasyd invite` auf dem Server aus. Öffne den Link im Browser und folge der Registrierung.

## Den Web-Client gegen den entfernten Server starten

```sh
cd clients/web
npm ci
SPEAKEASY_DEV_BACKEND=https://<adresse-des-testservers> npm run dev
```

`vite dev` leitet dann `/api` (einschließlich des WebSocket-Echtzeit-Kanals `/api/v1/ws`), `/config`
und `/.well-known` an diese Adresse weiter; alles andere (die Oberfläche selbst) liefert weiterhin
Vite mit Hot-Reload. Ohne `SPEAKEASY_DEV_BACKEND` verhält sich `npm run dev` wie vorher (kein eigener
Server, nur die Oberfläche).

Anmeldung und der Echtzeit-Kanal funktionieren dabei genauso wie im echten Betrieb: Der Server prüft
bei jeder ändernden Anfrage und beim Aufbau der WebSocket-Verbindung die Kopfzeile `Origin` **exakt**
gegen seine eigene Adresse ([`internal/httpapi/auth.go`](https://github.com/hydrahive/openspeakeasy/blob/main/internal/httpapi/auth.go) `sameOrigin`,
[`internal/httpapi/ws.go`](https://github.com/hydrahive/openspeakeasy/blob/main/internal/httpapi/ws.go) `wsOriginOK`) — das ist der eingebaute
CSRF-Schutz und wird für die Entwicklung nicht gelockert. Der Proxy (`clients/web/vite.config.ts`)
schreibt deshalb `Origin` auf die Adresse des entfernten Servers um, bevor die Anfrage dort ankommt.
Das Sitzungs-Cookie (`__Host-speakeasy_session`, `Secure`, `SameSite=Strict`) speichert dein Browser
trotzdem: `localhost`/`127.0.0.1` gelten auch über `http` als vertrauenswürdige Adresse, und das
Cookie wird ja tatsächlich von genau der Adresse gesetzt, von der die Antwort kam (`changeOrigin`).
Geprüft mit einem echten, per `SPEAKEASY_TLS=self` per `https` laufenden Server als Stellvertreter für
einen entfernten Server und einem echten Browser (Chromium): Registrierung, Anmeldung und der
Echtzeit-Kanal liefern über den Proxy dieselben Antworten wie eine direkte Anfrage an den Server.

## Wo die Schnittstellen stehen

- [Schnittstellen](Server-Schnittstellen-des-Servers): jeder HTTP-Endpunkt mit Methode, Pfad, nötigem
  Recht und Kurzbeschreibung.
- [Protokoll und Schnittstellen im Überblick](Konzepte-Protokoll-und-Schnittstellen-im-Ueberblick): Ereignis-Hülle,
  Rechte, Echtzeit-Kanal, Anrufe, Direktnachrichten, Anhänge, Anwesenheit — der Zusammenhang hinter
  den einzelnen Endpunkten.
- `protocol/schemas/`: die maschinenlesbaren JSON-Schemas (Entwurf 2020-12) für die Ereignis-Hülle und
  die Nachrichten des Echtzeit-Kanals. Ein Test im Server prüft sie gegen den echten Nachrichtenverkehr.

> **Die Nachrichten-API ändert sich mit M2** (Ende-zu-Ende-Verschlüsselung, [ADR 0016](ADR-0016-Gruppenverschluesselung-MLS-mit-ts-mls)):
> Inhalte werden künftig verschlüsselt übertragen. Verlasse dich beim Client nicht auf den heutigen
> Klartext-Inhalt von `chat.message.v1`, ohne die jeweils aktuelle Schnittstellenseite zu prüfen.

## Update des Servers

Wer den gemeinsamen Test-Server betreibt, aktualisiert ihn mit einem Befehl auf den neuesten `main`:

```sh
sudo deploy/update.sh
```

Das Skript lädt die neueste gebaute Programmdatei (GitHub-Release `nightly`, automatisch aus `main`
gebaut, siehe `.github/workflows/release-nightly.yml`), prüft ihre SHA-256-Summe, sichert den
laufenden Stand, tauscht die Programmdatei und startet den Dienst neu; schlägt der Neustart oder die
Gesundheitsprüfung (`/healthz`) fehl, geht es automatisch auf die vorherige Programmdatei zurück.
`deploy/update.sh -n` zeigt nur, was passieren würde. Einzelheiten und Einstellungen stehen im
Kopfkommentar des Skripts.
