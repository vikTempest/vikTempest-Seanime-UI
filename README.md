<div align="center">

# VikTempest Anime UI

**Eine neue Oberfläche für [Seanime](https://seanime.app): Netflix-Look, Kalender, Empfehlungen, Verlauf für Anime und Manga.**

![Version](https://img.shields.io/badge/version-2.0.0-e50914)
![Seanime](https://img.shields.io/badge/Seanime-Plugin-1f1f1f)
![Sprache](https://img.shields.io/badge/Sprache-Deutsch-444)
[![Check](https://github.com/vikTempest/vikTempest-Seanime-UI/actions/workflows/check.yml/badge.svg)](https://github.com/vikTempest/vikTempest-Seanime-UI/actions/workflows/check.yml)

![VikTempest Anime UI](docs/images/banner.png)

</div>

## Inhalt

- [Überblick](#überblick)
- [Schnellstart](#schnellstart)
- [VikTempest Anime UI](#viktempest-anime-ui)
- [Manga Auto-Pause](#manga-auto-pause)
- [Comick (ohne AniList)](#comick-ohne-anilist)
- [Custom CSS](#custom-css)
- [AniWorld-Provider](#aniworld-provider)
- [Voraussetzungen und Datenschutz](#voraussetzungen-und-datenschutz)
- [Für Entwickler](#für-entwickler)

## Überblick

Version 2.0.0 bündelt alle Erweiterungen in einem Repo. Du installierst nur, was du brauchst.

| Erweiterung | Typ | Version | Was sie macht |
|---|---|---|---|
| **VikTempest Anime UI (Stable)** | Plugin | 2.0.1 | Startseite im Netflix-Stil, Kalender „Diese Woche“, Top 10 der Season, „Weil du X geschaut hast“, Trailer, Verlauf für Anime und Manga |
| **Manga Auto-Pause** | Plugin | 2.0.0 | Setzt Manga automatisch auf „Pausiert“, wenn du sie lange nicht gelesen hast |
| **Comick (ohne AniList)** | Custom Source | 2.0.0 | Manga, die es auf AniList nicht gibt, über Comick und MangaUpdates |
| **AniWorld** | Online-Stream-Provider | – | Deutscher Dub und Sub von aniworld.to mit richtiger Staffelzuordnung |
| **Custom CSS** | CSS | 2.0.0 | Netflix-Look für Seanime selbst, Farben aus deinem Seanime-Theme |

## Schnellstart

In Seanime **Extensions → Add extensions → Install from URL** öffnen und den Link der gewünschten Erweiterung einfügen:

| Erweiterung | Link zum Installieren |
|---|---|
| VikTempest Anime UI (Stable) | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/viktempest-anime-ui.json` |
| Manga Auto-Pause | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/viktempest-autopause.json` |
| Comick (ohne AniList) | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/comick-source.json` |
| AniWorld | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/providers/aniworld/manifest.json` |

Danach die Erweiterung aktivieren und die angefragten Berechtigungen bestätigen. **Updates kommen automatisch:** Jede Erweiterung zeigt auf ihre Datei in diesem Repo, Seanime meldet neue Versionen unter **Extensions**.

> **Umstieg von der alten VikTempest Seanime UI (1.x):** Sie wird durch die Anime UI ersetzt und nicht mehr aktualisiert. Deinstalliere sie unter **Extensions** und installiere die Anime UI über den Link oben. Season Switcher, Custom Ratings, Bildschirmschoner, Schlaftimer und Schnellsuche gibt es in 2.0.0 nicht mehr.
>
> **Hattest du die Testversion installiert?** „VikTempest Anime UI (Test)“ ist dieselbe Erweiterung mit derselben ID. Installiere sie einmal über den Link oben, ohne sie vorher zu deinstallieren. Danach bekommt sie Updates von hier.

## VikTempest Anime UI

Die neue Oberfläche für Serien, Staffeln und den Player.

| | |
|---|---|
| ![Heute neu](docs/images/heute-neu.png) | ![Weil du geschaut hast](docs/images/weil-du-banner.png) |
| ![Trailer](docs/images/trailer-knopf.png) | ![Verlauf](docs/images/verlauf-seite.png) |

- **Diese Woche:** Kalender von heute bis in sechs Tagen mit genauer Uhrzeit jeder Folge. Neue Folgen, die du noch nicht gesehen hast, stehen unter „Heute“ mit „Neu“. Erwartete Manga-Kapitel von Comick erscheinen gestrichelt.
- **Top 10 dieser Season** mit großen Rängen und **„Weil du X geschaut hast“** mit Empfehlungen zu deinen zuletzt beendeten Anime, inklusive Jahr und Bewertung.
- **Trailer** direkt aus dem Banner.
- **Nächste Folge:** Bist du bei einem laufenden Anime aktuell, steht auf seiner Seite, wann die nächste Folge kommt.
- **Verlauf** für Anime und Manga, auf Wunsch über ein privates GitHub Gist zwischen mehreren Geräten synchronisiert.
- **Discover-Suche** findet Anime und Manga in einer Anfrage.
- **Manga-Seite:** pausierte Manga mit neuen Kapiteln werden hervorgehoben, Kapitelnamen von Quellen wie Atsumaru werden vereinheitlicht.
- **Eigene Einstellungen** in der Erweiterung, siehe Bild unten.

![Einstellungen](docs/images/einstellungen.png)

**Berechtigungen:** AniList, AniList-Token, Datenbank, Wiedergabe, Einstellungen, Speicher sowie Netzwerkzugriff auf `api.comick.dev` (Kapitel-Infos) und `api.github.com` / `gist.githubusercontent.com` (nur für den optionalen Verlauf-Sync).

## Manga Auto-Pause

Setzt Manga auf **Pausiert**, wenn du sie eine einstellbare Zeit nicht angefasst hast und neue Kapitel erschienen sind. Bist du auf dem neuesten Kapitel, bleiben sie auf **Lesen**. Die Einstellung findest du oben im Pause-Symbol.

Comick wird höchstens einmal am Tag pro Manga gefragt.

## Comick (ohne AniList)

Eine Custom Source für Manga, die es auf AniList nicht gibt (zum Beispiel *The Beginning After the End*). Gesucht wird über Comick, die Infos kommen von MangaUpdates. Seanime trackt diese Manga lokal, gelesen wird über eine normale Manga-Quelle wie Atsumaru.

## Custom CSS

Netflix-Look für Seanime selbst. Den Inhalt von [`css/viktempest-anime-ui.css`](css/viktempest-anime-ui.css) unter **Einstellungen → User Interface → CSS → Custom CSS** einfügen und speichern.

Die Farben kommen aus deinem Seanime-Theme. Empfohlen:

- **Theme:** eigene Farben an, Akzent- und Hintergrundfarbe frei wählbar
- **User Interface → Sorting → Continue watching sorting:** „Most recent watch“ mit eingeschalteter Watch continuity

## AniWorld-Provider

„AniWorld“ ist ein eigener, neu geschriebener Provider für aniworld.to (deutscher Dub und Sub, Stream über VidMoly oder VOE).

- **Richtige Staffel:** AniList und AniWorld teilen Serien oft verschieden auf. Black Clover ist auf AniList ein Anime mit 170 Folgen, auf AniWorld Staffel 1 bis 4. Darum zählt der Provider über AniList die Folgen aller Staffeln davor und nimmt ab der passenden Folge die Episoden auf AniWorld, egal in welcher Staffel sie dort liegen. Geht das nicht, entscheidet die Staffelnummer aus dem Titel („Season 2“, „2nd Season“, „II“, „Staffel 2“) oder aus AniList.
- **Zweite Hälfte einer Staffel** (z. B. Food Wars „San no Sara – Tootsuki Ressha-hen“) bekommt die Folgen hinter der ersten Hälfte.
- **Stream:** VidMoly mit dem nötigen Referer, sonst lädt der Player endlos. Neue Folgen haben oft erst später einen VidMoly-Link, dafür gibt es VOE als zweiten Server. Filemoon und Doodstream gehen nicht, beide stecken hinter einer Bot-Sperre. Noch nicht erschienene Folgen werden nicht angezeigt.

Installieren: unter **Extensions** → „Add extensions“ → „Install from URL“:

```
https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/providers/aniworld/manifest.json
```

Vorher alle anderen AniWorld-Einträge unter **Extensions** deinstallieren. Danach beim Stream „AniWorld“ wählen. Passt eine Staffel trotzdem nicht, hilft „Manual match“ beim Stream.

## Voraussetzungen und Datenschutz

- Seanime mit Plugin-Unterstützung (getestet mit Seanime Denshi 3.10).
- Ein verbundenes AniList-Konto.
- Alle Erweiterungen laufen lokal auf deinem Seanime-Server. Daten gehen nur an AniList, Comick, MangaUpdates, aniworld.to und, falls du den Verlauf-Sync einschaltest, an dein eigenes privates GitHub Gist.
- AniList erlaubt 30 Anfragen pro Minute. Die Erweiterungen halten sich zurück und machen bei „too many requests“ eine Pause.

## Für Entwickler

| Pfad | Inhalt |
|---|---|
| `extensions/` | VikTempest Anime UI, Manga Auto-Pause und Comick-Source als installierbare JSON-Dateien |
| `css/viktempest-anime-ui.css` | Custom CSS zur Anime UI |
| `providers/aniworld/` | AniWorld-DE-Provider (`manifest.json` und `provider.js`) |
| `test/aniworld.js` | Test des AniWorld-Providers mit nachgebauten Seiten, `node test/aniworld.js` |
| `test/aniworld-live.js` | Gleicher Ablauf gegen das echte aniworld.to |
| `docs/images/` | Bilder für diese README |

Bei jeder Änderung `version` in der JSON-Datei erhöhen, sonst bekommt Seanime das Update nicht. GitHub prüft bei jedem Push, ob alle JSON-Dateien gültig sind und der AniWorld-Test durchläuft.
