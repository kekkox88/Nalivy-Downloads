# Nalivy Material · Modular Edition 1.1.0 · Build 110 — release (staging)

**Non ancora pubblicata.** Codice sorgente pronto nel branch `test/s20fe-routing-apk` di Nalivy-Private. Manca l'APK firmato ARM64 della Build 110: la pagina di release e l'OTA si aggiornano solo dopo la sua pubblicazione e verifica.

## Novità / What's new

- ✨ **Splash Nalivy**: zoom-in lento e più intenso (0.72 → 1.24), emblema su luce ciano, visibile circa 2,9 s; rispetto di Riduci animazioni e Risparmio energetico; temi Light, Dark e AMOLED.
- 🎨 **Player immersivo**: copertina a tutto schermo dietro i controlli, con Ken Burns lento durante la riproduzione e velo sfumato per la leggibilità in Light, Dark e AMOLED.
- ⏯️ **Tasto Play Neptune Bloom**: più grande (72 dp, glifo 36 dp, spinner 42 dp), con la forma a fiore/liquido e la molla alla pressione già di Echo Neptune.
- 🔖 **Versione**: `versionName 1.1.0`, `versionCode 110`, package `com.kekkox88.nalivy.expressive`.

**Pure music. Simply.**

## Checklist bloccante

- [ ] Compilazione Kotlin e collaudo visivo su dispositivo (splash, copertine nel player, tasto play).
- [ ] Assemblare l'APK firmato ARM64 1.1.0 (Build 110) dal branch `test/s20fe-routing-apk` e verificarne firma, ABI e versione.
- [ ] Pubblicare la release `v1.1.0-modular-edition` (non prerelease) con titolo `Nalivy Material - Modular Edition 1.1.0`, APK, `SHA256SUMS.txt`, sorgente corrispondente e note qui sopra (con SHA-256 e dimensione reali).
- [ ] Dopo la pubblicazione e la verifica dei byte, aggiornare `docs/updates/stable.json` con: `schema 1`, `channel stable`, `status published`, `versionName 1.1.0`, `versionCode 110`, `packageName com.kekkox88.nalivy.expressive`, `publishedAt` reale, `releasePage` della release, `apks` con URL, SHA-256 e `sizeBytes` reali, e `changelog` uguale alle note.
- [ ] Verificare da un'installazione 1.0.1 (Build 109) che l'app proponga 1.1.0 (Build 110) e che dal dispositivo 1.1.0 non proponga nulla.

Non inserire in `stable.json` valori d'esempio: l'updater accetta solo APK pubblicati con byte verificati e `versionCode` maggiore di quello installato.
