# برا السالفة — Bara Al-Salfa

A party spy game on one phone. Word lists are updated from your PC over Wi-Fi,
and the app keeps working offline from its saved copy.

**Current state: Stages 1–6 + offline words** — PC server, phone sync, game rules
with tests, all six game screens, the Arabic font with the animated word reveal,
an Android APK, and a starter word list inside it. A friend can play straight
after installing the APK, without your PC, and can update the words by importing
a shared `words.json`.

## Run it

```powershell
cd C:\work\bara_alsalfa
.\.venv\Scripts\python.exe server.py     # terminal 1: the PC server
.\.venv\Scripts\python.exe app.py        # terminal 2: the app
```

In VS Code, `F5` with **Run BOTH (server + app)** does the same thing.

The server prints the address to type in the app, e.g. `192.168.1.5:8000`.

## Word list

`words.json` holds 12 categories / 1,127 words (version 2): the categories from
your PDF word guide plus the original small lists. When you edit it, increase
`version` by 1 and press مزامنة in the app — a phone that synced before the edit
keeps its old copy until you do.

The APK carries a **starter copy** of this file, so a fresh install is playable
with no PC and no internet. Later word updates travel as the file itself: send
`words.json` to a friend, have them save it, then press
`استيراد ملف الكلمات` in الإعدادات and pick it. No APK rebuild is needed for
word changes. Bump `build_number` in `pyproject.toml` only when you send a new
APK with code changes.

## Build the Android APK

```powershell
$env:PYTHONIOENCODING='utf-8'
.\.venv\Scripts\flet.exe build apk --yes --no-rich-output
```

The file appears at `build\apk\bara-alsalfa.apk`. The first build downloads
Flutter and a JDK; later builds reuse them. Copy the APK to the phone, allow
installing unknown apps, and put the phone on the same Wi-Fi as the server.

## Play on the web (GitHub Pages)

`.github/workflows/deploy-web.yml` builds the app for the browser on every push
to `main` using `flet build web --yes` (settings in `pyproject.toml`), then
publishes it with GitHub Actions. Enable it once in the repo under
**Settings → Pages → Build and deployment → Source: GitHub Actions**. The site
then lives at `https://mohammed-mb-cs.github.io/Bara-Alsalfa/` and starts with
the bundled `words.json`, so it is playable without your PC. Browser state is
not saved between visits.

## Test the rules

```powershell
.\.venv\Scripts\python.exe test_game.py
```

## Files

| File | Role |
|---|---|
| `server.py` | PC: answers `/version` and `/data` |
| `words.json` | your categories and words (bump `version` when you edit) |
| `app.py` | phone: syncs, saves locally, and the six game screens |
| `game.py` | the rules: spy, word, pairs, scoring — no UI |
| `test_game.py` | 23 tests, one per rule |
| `pyproject.toml` | what `flet build apk` reads |
| `assets/fonts/` | Tajawal, the Arabic font the app draws with |
| `local_words.json` | created by the app — the copy kept on the phone |
| `pc_address.txt` | created by the app — the last PC address |
