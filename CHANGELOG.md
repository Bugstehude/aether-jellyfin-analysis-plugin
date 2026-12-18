# Changelog

All notable changes to implementation and canonical contracts are recorded here.

## Unreleased

## [0.4.4.2] (2026-12-18)

- Scheduled 1.2 analysis now compares the stored frame width with the worker's
  effective output width. Small videos and height-limited videos can reuse their
  current analysis. Existing documents need no conversion or deletion.

## [0.4.4.1] (2026-12-17)

- Server analysis worker: an ffmpeg process terminated by a signal (OOM killer, decoder crash,
  container teardown) now fails the frame extraction instead of being treated as exit code 0,
  so a truncated frame stream can no longer produce a shortened stored analysis.
- Worker bundle `aether-analysis-worker.cjs` rebuilt from AETHER `7ee365e` (fix `81419f9`).
  The 1.2 worker bundle and its manifest are unchanged and intentionally not rebuilt. The source
  hashes pinned in `analysis-1.2-worker-manifest.json` for `worker-protocol.ts` and
  `director-cue.ts` deviate from the current AETHER sources because of AETHER PR #46; the bundle
  itself is byte-identical to 0.4.4.0 and must stay so: against AETHER `27404e7` the manifest also
  differs in `draft-audio.ts` and `draft-storage-job.ts` (the audio qualification from `5067944` is
  missing there), and a 1.2 bundle rebuilt from `27404e7` would have SHA `2bf65464` instead of
  `a7336896`. A rebuild is deferred to a separate release.
- No API, schema, permission or dependency changes.

## [0.4.4.0] (2026-10-26)

- Concurrent preset and device-profile writes are serialized; the preset quota and the
  last-write-wins contract hold under parallel requests.
- A cancelled journey-track upload keeps the previous bytes.
- Device profiles are limited to 256 KiB before JSON binding (Content-Length and chunked);
  oversized bodies still return 400.
- Null palette entries are rejected; invalid process timeouts are rejected before process start.
- Packaging stages canonical assets and verifies archive contents and hashes against the SBOM.
- No API, schema, permission or dependency changes.

## [0.4.3.0] (2026-10-12)

- Scheduled and manual cleanup remove orphan analyses for deleted Jellyfin items even with
  unlimited retention. Items still in the catalog, including other libraries or offline files,
  retain their analyses under the existing retention and capacity rules. Lookup errors roll back
  cleanup, and in-flight replacement sources remain protected.

## [0.4.2.0] (2026-10-06)

- 1.2 masters are published when only the audio is not qualified. The first live run lost image
  and cuts for 73 of 316 items because the worker refused unqualified audio.
  - Dense audio whose decoded PCM starts after media zero (AAC priming, WMA decoder delay) is
    admitted. Timestamps, coverage start and end, record count and onset positions are checked
    exactly against `streamOffsetUs`, which must equal the first decoded PCM PTS.
  - Legacy audio without a shared media-grid proof keeps its own grid and actual
    `firstOutputPts`; it is never attached to image frames. A claimed proof still requires zero
    start, contiguous PTS and zero first output PTS.
  - Audio that is not a complete measurement is stored as `decode-error` or `unsupported`,
    `completeness: absent`, with a fixed error code and the actual reference track, and without
    dense, onset, legacy or FFT data. Balanced/Compact are derived as for `no-track`.
- Component worker rebuilt from Aether `5067944`. Worker SHA-256
  `a73368967a47939f997af0208db83802df0f42703c689307c4a2117dc80b73e6`, producer revision
  `sha256:6603586eb4119d697574c430c3a13c178e9ce0f59221b9b2434f86177dc348e5`.

## [0.4.1.4] (2026-10-06)

- The background routine visits the newest additions first (date added descending, sort name as
  tie-break) instead of Jellyfin's default alphabetical order. A full pass over a large library
  takes long; recently added media is what gets watched next. Per-item behaviour is unchanged.
  Play history is per user and is not used for the server-wide order.

## [0.4.1.3] (2026-10-06)

- Jellyfin API keys authenticate as administrator without a user. Item endpoints resolved items
  only per user and answered `404 media-source-not-found` for them; administrators without a user
  now resolve items without a per-user visibility filter. Users keep the existing per-user check,
  anonymous requests keep the indistinguishable `404`.
- README: Jellyfin 12 `Authorization: MediaBrowser Token="…"` header and a per-item analysis example.

## [0.4.1.2] (2026-10-05)

- Fix 1.2 host validation rejecting common real AAC/MP4 sources (first live run: several of the
  first items). Each audio group is now checked exactly against its own documented worker rule:
  - dense coverage ends at `min(duration, round(samples))` instead of the uncapped sample end, so
    audio decoded a few milliseconds past the media duration is accepted
    (`audio-unverified-coverage-profile`);
  - legacy coverage ends at `min(duration, floor(samples))`; it no longer has to equal the dense
    coverage, which rounds the same sample end (`audio-legacy-coverage`);
  - the legacy window count is capped at the duration grid (`legacy-counters`), and the expected
    dense record count excludes windows whose centre time reaches the duration.
  No tolerance is introduced; the worker, wire contract and readers are unchanged.
- A non-zero worker exit additionally logs the exit code and the worker's own fixed error code
  (`{"error":"CODE"}` on stderr); all other stderr content stays out of the log.

## [0.4.1.1] (2026-10-05)

- Diagnostics only: when the host rejects a 1.2 worker component, a second warning logs a
  bounded timing summary (host and component duration, audio and legacy coverage, decoded sample
  end, PCM origin, legacy clock, cut coverage). Only numbers and fixed identifiers are logged;
  free text is masked. Analysis behaviour and validation are unchanged. First live run showed
  `audio-unverified-coverage-profile` and `audio-legacy-coverage` rejections on real AAC/MP4 sources.

## [0.4.1.0] (2026-10-05)

- F64 codec decode rejects sample counts beyond the left FFT padding
  (`validSamples <= min(2048, 2048 + windowStartSample)`), matching the Aether reader.
- 1.2 server runs log the actual FFmpeg/FFprobe paths and `-version` lines once per change, and
  failure warnings include fixed validator codes. `tools/capture-server-toolchain.sh` records the
  server toolchain and can run the Aether video regression with exactly these binaries.
- Fix 1.2 compositions for sources with a declared video stream duration (e.g. MP4). The bundled
  worker declared `coverageEndBasis: video-stream-end`, which the host rejects. Since Aether
  `3ae4964` cut coverage always ends at the last selected source PTS, and F64 records honour the
  left-padding sample rule on write and read.
- The component worker is rebuilt from Aether `5ae57ec`, which also computes the scaled frame size
  with exact integers (854×480 is measured at 480 instead of 478 px). Such sources are now retained
  by the routine instead of being re-measured on every run. Sources narrower than the configured
  width keep their own width and are still re-measured each run (known limitation).
  Worker SHA-256 `2bf65464adbd05dd38ccf558b29a0d475ab032268b57b0ec769905a5b678c02c`,
  producer revision `sha256:49ef7d3311998f3c15fbcf616bf6a247ea9ea3c48e2596cd3b6a3f817b99c7fd`.

## [0.4.0.1] (2026-10-05)

- Fix capability matrix wire keys under Jellyfin host serializers that preserve CLR property
  names. Real 12.1 first-use inspection found PascalCase rows despite the negotiated camelCase
  contract. A serializer-independent test now protects the runtime response.

## [0.4.0.0] (2026-10-05)

- First released `aether-visual/1.2.0` server composition from fresh, host-verified audio and
  video components. The packaged worker and producer revision are pinned. Existing 1.0/1.1
  and draft records keep their identities and bytes.
- Manual recalculation and regular routine use the same bounded, atomic composition path.
  A validated current target is retained after fresh host and track checks.
- Reader 1.2 can select stored 1.2/1.1/1.0. Older readers remain on the existing 1.0/1.1 matrix.
  GET/HEAD use matching representation ETags, independent F64 audio reduction and full legacy audio.
- Stable 1.2 writes require server jobs. Unverified uploads cannot relabel older measurements.
- First use prioritizes Aether Desktop. Device RAM, start latency and TV acceptance follow in
  live operation by Marc's explicit rollout decision. No completed device acceptance is claimed.

### Preparation included in this release

- Explicit bidirectional read compatibility for schema-v2 `aether-visual` analyses in versions
  `1.0.0` and `1.1.0`. Capabilities advertise the matrix. Batch status accepts optional
  `allowCompatible` and reports the actual selected algorithm. Exact read/write routes retain
  their version semantics. Compatible selection is rejected for batch deletion.
- Routine server runs upgrade older algorithm versions while their previous analyses remain
  readable. Current analyses are retained even without optional audio or with browser provenance.
- `recalculate=true` requests an explicit full analysis of only the requested media source.
  Job status and deduplication are scoped to that source.
- Source protection during replacement prevents retention/LRU eviction. Failed or cancelled
  upgrades retain the source, and an upload made during a long worker run wins over its result.
- Normative version contract and integration handover for Aether and AetherTV. No measurement
  algorithm bump, database migration or new audio/image features in this change.
- Isolated experimental Packed-F64 audio codec, independent sequential audio selection and
  shared wire goldens for offline 1.2 coordination. Not connected to production routes or
  jobs. Current measurement version, schema and advertised matrix remain unchanged.
- Isolated Full-v2 component validation, private staging and atomic draft composition with
  host fingerprint, actual source/target ETags and protected old records. Independent audio
  reduction, exact-time legacy attachment, source timeline anchors and concrete client fixtures.
  Not registered in production. Complete independent legacy audio is retained across details.
  Verified no-track and measured consumer profiles are checked. Reuse, additional audio time
  profiles and production activation remain follow-up work.
- Gated experimental host/worker integration with fresh Jellyfin source metadata, conservative
  FFprobe track matching, bounded shell-free execution, pinned private draft bundle and atomic
  component composition. Shared worker execution lease, shutdown cancellation and real offline
  smoke coverage. Default gate off, no production route/job switch or worker vendor update.

## [0.3.1.0] — 2026-09-12

### Added

- Serverweiter Katalog vermessener Geräteklassen unter `/device-profiles`
  (Vertrag `aether.device-quality-profile` v1, Schema als Kopie aus `aether/contract`):
  `GET`/`PUT /device-profiles/{client}/{ladder}/{deviceIdentifier}` und
  `GET /device-profiles` (Liste). Ein Client (Web oder tvOS) vermisst sich einmal
  selbst und legt das Ergebnis unter Client + Treppe + Geräteklasse ab; ein weiteres
  Gerät derselben Klasse beginnt sofort mit der richtigen Startstufe, und das Profil
  überlebt die Neuinstallation des Clients. Serverweit wie Sprachpaket und
  Reise-Tonspur, nicht je Nutzer wie die Presets. Der Server nimmt nur
  vollständige `release`-Läufe an (kein `interrupted`), prüft Pflichtfelder und
  Pfad-Identität und gibt den Körper byteidentisch zurück; letzte Schreibung gewinnt.
- EF-Migration `AddDeviceQualityProfiles`; OpenAPI und `contract.sha256` aktualisiert.

## [0.3.0.0] — 2026-09-08

- Jellyfin 12.0.0 compatibility: .NET 10, SDK 10.0.400 and host-provided EF Core
  10.0.11; Jellyfin 10.11.11 installations must stay on plugin 0.2.9.0.
- Client API, analysis format and plugin behavior remain unchanged.
- Updated lockfiles, CI, package metadata and SBOM; Docker smoke authentication
  retries temporary startup failures and reports unexpected HTTP errors immediately.
- Verified fresh installation, authenticated endpoints, database initialization and
  restart on Jellyfin 12.0.0. Target-system upgrade/restore acceptance remains open.

## [0.2.4.0] — Die lange Tonspur der „Reise" liegt auf dem Server

### Added

- Drei Endpunkte unter `/journey`: melden (ohne Laden), holen, ablegen, löschen.
  Die „Reise" spielt EINE durchgehende Aufnahme ab Filmminute 1; bisher lag sie
  nur in der IndexedDB des Browsers und musste auf der Quest erneut gewählt
  werden.
- **Eigener Endpunkt statt einer weiteren „Zeile".** Die Grenze von 8 MiB je
  Zeile ist für gesprochene Sätze richtig und bleibt es — sie anzuheben hätte
  jeder beliebigen Zeile erlaubt, den Vorrat zu sprengen.
- **Eigene Ablage als Datei neben der Datenbank**, nicht als Zeile darin. Der
  Sprachvorrat liegt in SQLite, weil die Datenbank klein genug bleiben soll, um
  sie mitzusichern. Eine durchgehende Aufnahme von zwanzig Minuten und mehr
  würde genau das kaputt machen.
- Der Körper wird **direkt in die Datei geschrieben**, nicht erst in den
  Arbeitsspeicher: bei 200 MiB kostet der Umweg das Doppelte davon an RAM, auf
  einem Server, der nebenbei transkodiert. Abgebrochen wird, SOBALD die Grenze
  fällt — nicht erst alles angenommen und dann abgelehnt.
- Geschrieben wird über eine Nebendatei mit anschließendem Umbenennen: bricht
  der Upload ab, bleibt die vorige Spur unversehrt stehen, statt gegen ein
  halbes Stück eingetauscht zu werden. Ein Test hält genau das fest.
- `GET /journey/track` beantwortet Bereichsanfragen. Ohne das lädt der Browser
  bei jedem Sprung im Film die ganze Datei neu.
- Grenze: 256 MiB. Groß genug für ein ganzes Stück, klein genug, dass ein
  versehentlich gewähltes Videoformat nicht die Serverplatte füllt.

## [0.2.3.0] — Das Sprachpaket liegt auf dem Server

### Added

- Die eingesprochenen Zeilen der „Sitzung" werden **serverweit** abgelegt statt
  nur in der IndexedDB eines Browsers. Der Grund ist die Quest: die Browser-Ablage
  ist je Gerät UND je Adresse getrennt, wer am Rechner einspricht, hatte im
  Headset nichts — und dort Dateien zuzuordnen ist zäh. Einmal eingesprochen,
  überall verfügbar.
- Vier Endpunkte unter `/voice`: auflisten (ohne Audio), holen, ablegen, löschen.
  Ablegen und Löschen brauchen Upload-Recht; Kennungen sind auf
  `^[a-z0-9-]{1,64}$` begrenzt, weil sie als Schlüssel in die Datenbank gehen.
- Grenzen: 8 MiB je Zeile, 64 MiB für den gesamten Vorrat. Beim Ersetzen wird die
  vorhandene Zeile nicht doppelt gezählt — sonst ließe sich dieselbe Aufnahme
  irgendwann nicht mehr überschreiben, obwohl sich am Gesamtumfang nichts ändert.

### Hinweis zur Migration

Die neue Tabelle wird **idempotent** angelegt (`CREATE TABLE IF NOT EXISTS`), wie
schon die Basis-Migration. Eine Datenbank, die per `EnsureCreated` aus dem
aktuellen Modell entstanden ist, enthält sie bereits; ein einfaches `CREATE TABLE`
scheiterte dort und ließ die Migration mitten im Lauf stehen. Ein bestehender Test
für genau diesen Übernahme-Pfad hat das sofort gemeldet.

## [0.2.2.5] — Der Scan wartet nicht mehr auf uns

### Fixed

Am 26.07.2026 sah es so aus, als hätte das Plugin den ganzen Jellyfin-Server
heruntergezogen, und ein Neustart half nicht. Der Log zeigt die Kette:

```
"Medien-Bibliothek scannen": Waiting on Task
AETHER analysis failed … ObjectDisposedException: 'IServiceProvider'
Error running post-scan task … ObjectDisposedException: 'SemaphoreSlim'
"Medien-Bibliothek scannen": Timed out waiting for task to stop
"Medien-Bibliothek scannen" Aborted after 67 minute(s) and 16 seconds
Disposing "CoreAppHost"
```

Drei Fehler, die zusammen genau diesen Eindruck erzeugen:

- **Der Post-Scan-Hook hielt den Bibliotheks-Scan auf, bis die GANZE Analyse
  fertig war** — bei einer großen Bibliothek Stunden. Jellyfin bricht den Scan
  irgendwann ab und fährt den Host herunter. Ein Scan darf nicht Stunden
  dauern, nur weil wir daran hängen: die Arbeit wird jetzt angestoßen und der
  Scan sofort freigegeben. Der Lauf ist gegen den geplanten Lauf ohnehin
  serialisiert.
- **Beim Herunterfahren lief die Schleife weiter.** Der allgemeine
  Fehlerzweig fing die `ObjectDisposedException` des abgeräumten
  Dienstanbieters als „ein Item fehlgeschlagen" ab und ging zum nächsten — bei
  hunderten Items also hunderte Fehlversuche mitten im Herunterfahren. Ein
  entsorgter Anbieter kommt nicht zurück; jetzt wird abgebrochen.
- **Das Freigeben der Lauf-Sperre warf nach dem Abräumen** und riss den
  Post-Scan-Task mit. Eine Sperre freizugeben, die niemand mehr braucht, ist
  kein Fehler.

Warum ein Neustart nicht half: Beim Hochfahren setzte derselbe Scan wieder an.

### Changed

- Die **Assembly-Version** wird wieder mit `build.yaml` mitgezogen. Sie stand
  über drei Veröffentlichungen auf 0.2.2.1, während der Ordner schon 0.2.2.4
  hieß — im Log stand dann `Loaded assembly … Version=0.2.2.1` aus dem
  Verzeichnis `AETHER Analysis_0.2.2.4`. Wer eine Ausrollung prüfen will, hält
  sie an dieser Stelle für fehlgeschlagen.

## [0.2.2.4] — Drei implementierte Endpunkte standen nicht im Vertrag

### Fixed

- Die OpenAPI kannte sieben Pfade, der Controller implementiert zehn. `POST …/analyze`
  und `GET …/analyze/status` **werden vom AETHER-Client aktiv genutzt**, `GET /activity`
  von der Einstellungsseite des Plugins. Der Vertrags-Hash war grün, weil die drei
  fehlten — nicht weil sie stimmten. Ein Vertrag, der schweigt, prüft nichts. Alle drei
  sind jetzt beschrieben, samt der 403/429-Antworten, die sie tatsächlich geben; der
  Hash ist neu gesetzt.
- `GET /activity` ist dabei ausdrücklich als **nicht** Teil des versionierten
  Client-Vertrags gekennzeichnet: rein diagnostisch, nur für Administratoren, im
  Speicher, beim Neustart weg. Kein Client darf sich auf seine Form verlassen.

## [0.2.2.3] — Die Begrenzung hat nicht begrenzt, sondern verschluckt

### Fixed

- Die in 0.2.2.2 eingeführte Warteschlangen-Begrenzung nutzte
  `BoundedChannelFullMode.DropWrite`. Das verwirft den Auftrag **still und meldet
  trotzdem Erfolg** — der Ablehnungspfad lief also nie an: Statt der gewollten
  429-Antwort bekam der Aufrufer „queued", das Item blieb dauerhaft in diesem
  Zustand stehen, und ein erneuter Versuch kam wegen der Dedupe-Regel nie mehr
  durch. Jetzt `Wait`, wo `TryWrite` bei vollem Kanal sofort fehlschlägt.
  **Gefunden vom allerersten Test, der je für diese Klasse geschrieben wurde.**

### Added

- **48 neue Tests** (20 → 68). Damit ist der P0-Blocker „Controller-level authorization, CORS, precondition and
  malformed-payload integration tests“ aus `docs/production-readiness.md`
  geschlossen. Der Schwerpunkt liegt dort, wo fremde Daten den
  Server betreten und bisher nichts geprüft wurde:
  - `AnalysisDocumentValidator`: jede Vertragsgrenze einzeln — Schema-Version,
    Dauer, Zeitstempel aus der Zukunft, Abtastgrenzen, Produzent, Fingerabdruck-
    Format, aufsteigende Zeitstempel, Messwerte außerhalb 0..1, Größenlimit und
    kaputtes JSON. Inklusive der Gegenprobe, dass ein vertragskonformer Upload
    auch durchkommt — ein Validator, der alles ablehnt, wäre ebenso kaputt wie
    einer, der alles durchlässt, nur unauffälliger.
  - Master-Dokument: unbekannte Felder werden verworfen, alle Vertragsfelder
    bleiben erhalten, und die Identität (Item, Fingerabdruck, Algorithmus) kommt
    vom SERVER — ein Upload kann sich nicht einem fremden Medium unterschieben.
  - Warteschlange: Annahme, Dedupe, Ablehnung bei vollem Kanal, und dass ein
    abgelehntes Item nicht als „queued" hängen bleibt.
  - **`AnalysisController`** (13 Endpunkte, vorher komplett ungetestet): beide
    Sicherheitszusagen des README stehen jetzt unter Test. „404 ohne
    Existenz-Leak" — ein Item, das der Nutzer nicht sehen darf, ergibt exakt
    dieselbe Antwort wie ein Item, das es nicht gibt; ein abweichender
    Statuscode verriete bereits dessen Existenz. „Schreibzugriffe nur für
    Berechtigte" — die Server-Analyse, der teuerste Endpunkt überhaupt, weist
    einen Nutzer ohne Upload-Recht ab, bevor irgendetwas geprüft oder gestartet
    wird. Dazu: ungültige Routen-Identität wird vor jedem Datenzugriff
    abgelehnt, und der einzige unauthentifizierte Pfad (CORS-Preflight) erteilt
    keiner fremden Herkunft eine Freigabe. Dazu die Preconditions: ein ETag
    gilt nur fuer die Detailstufe, fuer die es ausgestellt wurde, und eine
    gespeicherte Analyse wird nicht mehr ausgeliefert, wenn die Datei
    dahinter ersetzt wurde.

## [0.2.2.2] — Warteschlange begrenzt, ungeprüfte Felder nicht mehr gespeichert

### Fixed

- Die Analyse-Warteschlange war **unbegrenzt** (`Channel.CreateUnbounded`), und die
  Statustabelle wurde nie geleert. Wer Upload-Recht auf dem Server hat, konnte damit
  beliebig viele jeweils minuten- bis stundenlange ffmpeg-Läufe aufstauen und den Server
  über Stunden auslasten. Die Warteschlange fasst jetzt 64 Einträge; darüber hinaus
  antwortet `POST …/analyze` mit **429** und `Retry-After`, statt still anzunehmen und nie
  zu liefern. Abgeschlossene Statuseinträge werden nach einer Stunde verworfen.
- Unbekannte Top-Level-Felder eines Uploads wurden **ungeprüft** ins gespeicherte Dokument
  übernommen und später an jeden Leser des Items ausgeliefert — der Validator sieht sie
  nicht. Übernommen wird jetzt nur noch, was der Vertrag kennt. Abschnitt 11.3 des
  Konzepts deckt das ausdrücklich: Autoren dürfen sich nicht darauf verlassen, dass
  unbekannte Felder ein erneutes Speichern überleben. Der AETHER-Client sendet keine
  solchen Felder, für ihn ändert sich nichts.

### Offen (bewusst nicht geändert)

- Der Controller nutzt `[Authorize]` statt Jellyfins `DefaultAuthorization`-Policy. Deren
  Handler erzwingt zusätzlich die Nutzer-Policy (deaktiviertes Konto, Zugriffszeitplan,
  „Fernzugriff erlauben"). Der Policy-Name wird serverseitig aufgelöst und konnte hier
  nicht gegen 10.11.11 verifiziert werden — ein falscher Name ergibt zur Laufzeit 500er.
  Gehört gegen die laufende Instanz geprüft und dann gesetzt.

## [0.2.2.1] — Sichtbarer Fortschritt statt scheinbarem Stillstand

### Fixed

- Der Fortschritt zählte nur ABGESCHLOSSENE Items. Ein langes erstes Video ließ den
  Balken deshalb minutenlang auf 0 % stehen und der Lauf sah aus, als hinge er. Der
  Batch-Pfad reicht jetzt den Fortschritt INNERHALB des Items durch (er wurde bisher
  nur für den manuellen Knopf erfasst), und das laufende Item zählt anteilig in den
  Gesamtwert.
- Die Anzeige nannte gar keine Prozentzahl, nur „3/547" und einen Balken. Jetzt steht
  der Prozentwert ausgeschrieben, dazu der Fortschritt des laufenden Videos.

## [0.2.2.0] — Centre-weighted palette (algorithm `aether-visual/1.1.0`)

### Changed

- The vendored analysis worker now extracts dominant colours with the perception engine's
  `centreBias` (0.75), matching what the AETHER app already does. On real footage ~25% of a frame is
  near-black and that black sits at the **border** (37.7% of border pixels vs 1.0% of centre
  pixels), so the palette described the surroundings rather than the subject: the dominant colour
  measured as `rgb(7, 3, 6)` (luma 0.018) and now measures `rgb(74, 38, 38)` (luma 0.191). Server
  analyses stayed on the old, duller palette and disagreed with locally analysed ones; they now
  agree again.
- The analysis algorithm version is bumped to **`1.1.0`** (`AetherAlgorithm.Version`, the
  `capabilities` endpoint and the documented canonical key). The document schema is unchanged —
  only the stored values differ — but the version is part of the storage key, so old analyses are
  never served under the new key.

### Operational consequence — a full re-analysis

- **Every stored analysis is invalidated.** Nothing is served from the cache under
  `aether-visual/1.1.0` until an item has been re-analyzed, and the scheduled task / after-scan
  hook will walk the entire library again. On a weak server this is **hours** of background work
  and elevated CPU/IO for the whole run. The old `1.0.0` records are not deleted by this upgrade;
  they age out via the normal retention/storage bound, so peak storage is temporarily higher.
- Clients must request `aether-visual@1.1.0`; a client still pinned to `1.0.0` will get cache
  misses because `capabilities` no longer advertises `1.0.0`.

## [0.2.1.5] — Stop double-analyzing every item

### Fixed

- The scheduled task and the after-scan hook both call `AnalyzePendingAsync`, but only the
  per-source worker was serialized — not whole runs. When two runs overlapped (e.g. a library scan
  finishing during the scheduled task), each iterated the full library and analyzed **and stored
  every item twice**, doubling an already multi-hour run on a weak server. Whole runs are now
  serialized: one runs while at most one follow-up waits, and any further concurrent trigger is
  skipped (the waiting run re-scans everything, so nothing is missed). The waiting run re-selects
  items after the active one finishes, so already-current items cost only a metadata lookup.

## [0.2.1.4] — Pick libraries from a list

### Changed

- The "Libraries to analyze" setting is now a checkbox list of the server's actual libraries
  (loaded via `getVirtualFolders`) instead of a free-text field expecting collection-folder GUIDs.
  Previously a mistyped or name-based entry failed `Guid.TryParse`, was silently discarded, and the
  run fell back to **all** libraries — so a scope you thought you set was ignored. The stored value
  is unchanged (an array of collection-folder ids); stored ids with no matching library are shown as
  checked "(removed library …)" rows so a lookup blip never drops a selection.
- The background-analysis start log now names the libraries in scope
  (`… (libraries: Movies, Shows)` or `libraries: all`).

## [0.2.1.3] — Settings page actually runs its script

### Fixed

- The configuration page never showed saved values and could not persist changes, because its
  `<script>` was placed **after** the `.pluginConfigurationPage` element instead of inside it.
  Jellyfin's view loader injects only that element's content and executes the scripts within it,
  so the page's script was silently dropped — neither the load-on-show nor the save handler ever
  ran (which is why the two prior camelCase/`pageshow` fixes had no effect: they changed a script
  that never executed). The script now lives inside the page element, and the element declares
  `data-require` for its emby inputs like the official plugin template. This also lets the live
  activity panel added in 0.2.1.2 run.

## [0.2.1.2] — Visible background analysis progress

### Added

- A **live activity panel** on the plugin settings page. It polls a new administrator-only
  `GET /AetherAnalysis/v1/activity` endpoint (not part of the versioned client contract, like the
  existing `analyze` endpoints) and shows what server-side analysis is doing right now: current
  run source and progress bar, the item being analyzed, a running stored/skipped/failed tally, the
  last (or cancelled) run summary, and the ten most recently analyzed items. Backed by a new
  in-memory `ServerAnalysisActivity` singleton fed by the runner; purely diagnostic, reset on
  restart, never persisted.

### Changed

- The background analysis path (`AETHER: Analyze library` scheduled task and the after-scan hook)
  now logs its progress. Previously only the manual "Server-Analyse" button path logged a result,
  so a multi-hour background run was almost silent in the server log. It now logs a start line with
  the item count, one `AETHER [i/N] analyzing <name>` line per item that is actually analyzed plus
  its per-item outcome (stored / skipped / failed), and a final summary — also emitted when the run
  is cancelled — with elapsed time and stored/skipped/failed counts. No contract change.

## [0.2.1.1] — Settings page shows saved values

### Fixed

- The configuration page left all fields empty even though values were saved. Jellyfin's
  `GET /Plugins/{id}/Configuration` returns the config with camelCase keys while the page read
  PascalCase; it now reads case-insensitively and writes a single-cased payload on save.

## [0.2.1.0] — Upgrade browser analyses to server

### Changed

- The scheduled task and the after-scan hook now also **replace** stored analyses that were
  **not produced by the server** (a browser precompute is visual-only) with the richer server
  analysis (visual + audio). Staleness therefore triggers on the media fingerprint **or** a
  non-server producer. Once every stored analysis is server-produced this is a no-op. The manual
  "Server-Analyse" button already always replaced.

## [0.2.0.0] — In-plugin server-side analysis

### Added

- In-plugin server-side analysis: the plugin runs the shared AETHER perception-engine (visual +
  audio) via a bundled Node worker (`aether-analysis-worker.cjs`) using Jellyfin's own ffmpeg, and
  stores results directly through the repository (no HTTP/auth round-trip), under the canonical
  `aether-visual`/`1.0.0` key. Requires Node (18+) on the Jellyfin server.
- Three triggers over one serial runner: an `AETHER: Analyze library` scheduled task (daily default
  trigger, runnable from the dashboard), an after-scan hook for new/changed items, and
  `POST …/analyze` + `GET …/analyze/status` endpoints for the AETHER "Server-Analyse" button.
- Staleness replacement keyed on the algorithm version and the media fingerprint.
- Settings: enable server-side analysis, auto-analyze after scan, Node path, sampling fps and frame
  width, per-item worker timeout, and an optional library allow-list.
- Vendored worker bundle shipped in the install archive next to the DLL; `tools/vendor-worker.sh`
  refreshes it from the AETHER monorepo.

### Fixed

- Settings page now loads the current saved values on open (carried from 0.1.0.1).

## [Unreleased]

### Added

- Canonical schema version 2 analysis contract.
- Jellyfin 10.11.11 and EF Core 9.0.11 compatibility pin.
- Initial plugin, storage and API skeleton.
- Multi-resolution `compact`, `balanced` and `full` analysis delivery with representation ETags.
- Upgrade-safe EF migration baseline with development-database adoption.
- Scheduled, upload-time and administrator-triggered retention/LRU cleanup.
- Persisted maintenance status and damped last-access writes.
- Hard request-size and defensive malformed-payload validation.
- Deterministic install archive, checksum and Jellyfin 10.11.11 container load gate.
- Normative client workflow for checkbox selection and client-owned analysis jobs.
- Atomic bounded upload transactions and batched retention/LRU cleanup.
- Metadata-only batch status, HEAD and conditional 304 paths.
- Process-local corruption/touch-failure telemetry in administrator status.
- Patched native SQLite test runtime with an explicit Jellyfin-owned production runtime boundary.
- Contract synchronization hash, CycloneDX SBOM and backup/rollback operations guide.
- Authenticated, digest-pinned Jellyfin start/restart smoke harness.
- Reproducible Jellyfin repository manifest with ABI, release URL and package checksum validation.
- Jellyfin-safe deferred plugin data/configuration access during service registration.
