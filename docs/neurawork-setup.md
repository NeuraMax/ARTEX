# ARTEX bei Neurawork — Setup & „geht / geht nicht / warum"

Dieser Fork trägt zwei kleine Code-Anpassungen gegenüber Upstream (siehe unten) und
diese Doku. Zweck: wer ARTEX fürs Pentesting aufsetzt, soll **nicht dieselbe Tour
machen müssen wie wir**. Die eigentliche Funktion ist unverändert Upstream
(`BaaRai/ARTEX`, AGPL-3.0).

> ⚠️ Keine Secrets in diesem Repo. Keys, Passwörter und Ziel-URLs kommen zur
> Laufzeit aus der Umgebung bzw. aus Infisical — nie committen. `.env` ist
> gitignored; Vorlage ist `.env.example`.

---

## Was dieser Fork gegenüber Upstream ändert

| Änderung | Datei | Warum | Upstream |
|---|---|---|---|
| Agent bekommt im Prompt den Container-Workdir (`/workspace/…`), nicht den Panel-Host-Pfad (`/app/…`) | `agent/worker.go` | Im Sandbox-Modus schreibt der Agent sonst in ein read-only `/app`; Zwischenartefakte (Response-Bodies, Skripte) gehen still verloren | PR vorgeschlagen |
| Failover bei Provider-Content-Policy-Verweigerung (HTTP 400) | `llmpool/pool.go` | OpenAI verweigert Offensiv-Prompts deterministisch (`cyber_policy`, HTTP 400). Upstream failt bei 400 **nie** über → die Kette läuft tot, obwohl ein nicht-verweigerndes Fallback-Modell dahinter steht | PR vorgeschlagen |

Beides ist upstream als PR eingereicht; wenn gemergt, fällt dieser Fork wieder auf
reines Upstream zurück.

---

## Die drei Dinge, an denen wir Zeit verloren haben

### 1. Modell-Zwang: offenes Modell in den Lead, nicht OpenAI
OpenAI (und Daybreak-gated Modelle) verweigern Offensiv-Security **strukturell** mit
HTTP 400 `cyber_policy`. Das ist keine Fehlkonfiguration, das ist Policy.

- **Lead-Profil = stärkstes nicht-verweigerndes Modell.** Bei uns ein offenes Modell
  über einen OpenAI-kompatiblen Provider (Endpoint `…/openai/v1`, Key als Umgebungs-
  variable, Katalog unter `…/v1/models`).
- **qwen o. Ä. nur als Fallback**, nicht als einziges Modell — zu schwach für die
  Planungs-/Decomposition-Pfade (erfindet Pfade, schreibt an falsche Orte).
- Mehrere Profile anlegen und als Kette binden; das aktive Profil ist der Kettenkopf.
  Mit dem Content-Policy-Failover-Patch oben fällt eine `cyber_policy`-Verweigerung
  automatisch auf das nächste Profil.

### 2. Sandbox vs. Traffic-Capture — bewusster Trade-off
- `ARTEX_SANDBOX=required`: Worker laufen isoliert. **Gebundenes HTTP-Traffic-Capture
  funktioniert hier nicht** — der Recording-Proxy bindet auf dem Panel-Loopback
  (`127.0.0.1:8788`), den die isolierten Worker nicht erreichen. Findings stützen sich
  dann auf **Command-Output-Evidence**, nicht auf mitgeschnittenen HTTP-Verkehr.
- `ARTEX_SANDBOX=off`: Capture funktioniert, aber ohne Container-Isolation.
- Das ist ein MVP-Scope-Cut von Upstream, kein Bug. Details / Diskussion im Issue
  gegen Upstream. Für Demos mit sichtbarem Traffic → `off`; für isolierte Läufe →
  `required` und Findings über Command-Output lesen.

### 3. Pause-Bug: immer aus aktuellem Upstream bauen
Ein früher Stand hatte einen Bug, bei dem ein Runner-Exec-ctx-Abbruch (langer Befehl /
Run-Budget) fälschlich als „runner unavailable" gewertet wurde und den Task in einen
nicht-resumebaren `paused`-Zustand kippte. **Upstream ist das bereits gefixt** — wer
ein altes Image fährt, läuft trotzdem in die Falle. Also: aktuellen Stand bauen, nicht
ein altes Image weiterverwenden.

---

## Setup-Schritte (Docker Compose)

1. **Unter WSL2 auf nativem ext4 arbeiten, nicht unter `/mnt/c`.** Ein Bind-Mount von
   `/mnt/c` kommt mit `0777` herein und hebelt den Isolations-Selftest der Sandbox aus.
   Also Repo z. B. nach `~/ARTEX` klonen, nicht in einen Windows-Pfad.
2. `cp .env.example .env` und ausfüllen — Provider-Keys, `POSTGRES_PASSWORD`,
   `ARTEX_RUNNER_TOKEN`, `ARTEX_SECRET_KEY`. Werte aus Infisical ziehen, nicht
   hardcoden. `.env` bleibt lokal.
3. `docker compose up -d --build` (aktueller Stand — siehe Pause-Bug oben).
4. Panel öffnen (`http://127.0.0.1:8787`), Auth initialisieren, einloggen.
5. **LLM-Profile anlegen** (offenes Modell als Lead, Fallback dahinter) und das
   Lead-Profil aktiv setzen.
6. Ziel nur gegen **autorisierte** Systeme freigeben (Target-Gate / Exemptions). Die
   Ziel-URL steht bewusst nicht in diesem Repo — eigenes, freigegebenes Ziel eintragen.

---

## Was hier bewusst **nicht** drin ist
- Keine API-Keys, Tokens oder Passwörter.
- Keine Ziel-URL / kein konkretes Testobjekt.
- Keine internen Hostnames oder Infisical-Werte (nur Pfad-Konvention als Referenz).

Eigene autorisierte Ziele und eigene Credentials verwenden.
