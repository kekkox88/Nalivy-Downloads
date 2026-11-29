# Nalivy Simply Free 5.2.1 · B107 — Ragnarök (staging)
 
**Non pubblicata.** Questa preparazione non autorizza la release, non contiene checksum inventati e non modifica il feed attivo B106. Non pubblicare APK parziali. Tag proposto: `v5.2.1-b107-rc1`; titolo: **Nalivy 5.2.1 — Ragnarök · RC**.

## Note di rilascio / Release notes

🌑 **NALIVY SIMPLY FREE 5.2.1 — RAGNARÖK · Build 107**

Dal sibilo dell’Eclissi, un nuovo mondo. Tutto più Simply.

Cinque guardiani. Un’unica armonia.

☁️ Nuvola — Odino · 🐯 Tigro — Thor · 🐳 Whale — Loki · 🐦 Colibrì — Hermóðr · 🦆 Gastone — Heimdall

- Aura Eclipse & Nuvola — coordinamento adattivo e priorità alla copertura di riproduzione.
- YTV — YouTube Video come percorso aggiuntivo di recupero e ascolto.
- Gastone — code progressive e continuità di riproduzione.
- Simply Smart — intelligenza adattiva opzionale; Smart Sources, Memory, Discovery e Load.
- Smart Storage, Rendering, Artwork e Display — gestione adattiva delle risorse e coerenza visiva.
- Smart Download — preferenze di qualità indipendenti tra streaming e download.
- Simply Companion — Onboarding, Induction, Guide, Tips & Tricks e novità contestuali.
- Simply Podcasts, Vault e Comfort — navigazione e configurazione più intuitive.

A voi scoprire il nuovo mondo! Grazie alla community Neptune e ai tester.

**English** — From the Eclipse, a new world. Five guardians. One harmony.

- Aura Eclipse & Nuvola — adaptive source coordination and playback coverage first.
- YTV — YouTube Video as an additional listening and recovery path.
- Gastone — progressive queues and playback continuity.
- Simply Smart — optional adaptive intelligence; Smart Sources, Memory, Discovery and Load.
- Smart Storage, Rendering, Artwork and Display — adaptive resource management and visual consistency.
- Smart Download — independent streaming and download quality preferences.
- Simply Companion — Onboarding, Induction, Guide, Tips & Tricks and contextual release news.
- Simply Podcasts, Vault and Comfort — more intuitive navigation and configuration.

Welcome to the new world. Pure music. Simply.

Le novità sono obiettivi della RC in attesa del collaudo; disponibilità e prestazioni non garantite.

## Gate di pubblicazione

- [ ] Preflight ARM64, ARMv7a e TV, lint, JVM, R8 e build RC firmate dallo stesso commit approvato (non congelare un HEAD prima del termine delle correzioni).
- [ ] Firma identica alla B106; package `com.kekkox88.nalivy.expressive`; versionName 5.2.1 e versionCode 107; ABI corretta e TV universal.
- [ ] Aggiornamento in-place da B106, riproduzione, podcast, Android Auto e TV; documentare limitazioni reali.
- [ ] Audit licenze e Corresponding Source della revisione esatta, senza credenziali o dati privati.
- [ ] Preparare una GitHub Release in draft, marcarla prerelease e caricare:
  - `Nalivy-Simply-Free-5.2.1-B107-RC-ARM64.apk`
  - `Nalivy-Simply-Free-5.2.1-B107-RC-ARMv7a.apk`
  - `Nalivy-Simply-Free-5.2.1-B107-RC-TV.apk`
  - `SHA256SUMS.txt`
  - archivio `Corresponding-Source*.zip`
- [ ] Approvazione esplicita. Integrare il guard del sito prima della pubblicazione; preservare `docs/updates/stable.json` B106 fino alla verifica finale.
- [ ] Pubblicare la release completa; generare il candidato con `python3 tools/prepare_b107_ota.py --apk-dir /path/to/verified-apks --output b107-candidate.json`. Il generatore richiede prerelease pubblicata, confronto dei byte locali/remoti, SHA-256, dimensioni e asset di verifica. Non firma APK e non verifica il certificato: il gate binario rimane obbligatorio.
- [ ] Solo dopo verifica manuale, sostituire il feed attivo con il candidato, in commit separato. Verificare sito, B106 → B107, scelta ABI, B107 → B107 (nessuna proposta).
- [ ] Conservare i binari B106 e il commit del feed precedente. In caso di errore ripristinare il feed B106 e ritirare la release B107 dalla visibilità pubblica se necessario. Un dispositivo già aggiornato non può essere riportato a B106 tramite un normale OTA.

Nessun claim di disponibilità universale delle fonti o risparmio misurato; la release resta RC.
