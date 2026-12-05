<div align="center">

# VikTempest Seanime UI

**Eine neue Oberfläche für [Seanime](https://seanime.app): Netflix-Look, Staffeln wie eine Serie, Manga-Seite, Verlauf und mehr.**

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
- [VikTempest Seanime UI (Season Switcher, Ratings, Extras)](#viktempest-seanime-ui-season-switcher-ratings-extras)
- [AniWorld-Provider](#aniworld-provider)
- [Voraussetzungen und Datenschutz](#voraussetzungen-und-datenschutz)
- [Für Entwickler](#für-entwickler)

## Überblick

Version 2.0.0 bündelt alle Erweiterungen in einem Repo. Alle laufen nebeneinander, du installierst nur, was du brauchst.

| Erweiterung | Typ | Version | Was sie macht |
|---|---|---|---|
| **VikTempest Anime UI** | Plugin | 2.0.0 | Startseite im Netflix-Stil, Kalender „Diese Woche“, Top 10 der Season, „Weil du X geschaut hast“, Trailer, Verlauf für Anime und Manga |
| **VikTempest Seanime UI** | Plugin | 2.0.0 | Season Switcher, AniList Custom Ratings, Theme, Extras (Bildschirmschoner, Schlaftimer, Schnellsuche), Manga-Seite |
| **Manga Auto-Pause** | Plugin | 2.0.0 | Setzt Manga automatisch auf „Pausiert“, wenn du sie lange nicht gelesen hast |
| **Comick (ohne AniList)** | Custom Source | 2.0.0 | Manga, die es auf AniList nicht gibt, über Comick und MangaUpdates |
| **AniWorld DE** | Online-Stream-Provider | – | Deutscher Dub und Sub von aniworld.to mit richtiger Staffelzuordnung |
| **Custom CSS** | CSS | 2.0.0 | Netflix-Look für Seanime selbst, Farben aus deinem Seanime-Theme |

## Schnellstart

In Seanime **Extensions → Add extensions → Install from URL** öffnen und den Link der gewünschten Erweiterung einfügen:

| Erweiterung | Link zum Installieren |
|---|---|
| VikTempest Anime UI | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/viktempest-anime-ui.json` |
| VikTempest Seanime UI | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/viktempest-ui.json` |
| Manga Auto-Pause | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/viktempest-autopause.json` |
| Comick (ohne AniList) | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/extensions/comick-source.json` |
| AniWorld DE | `https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/providers/aniworld/manifest.json` |

Danach die Erweiterung aktivieren und die angefragten Berechtigungen bestätigen. **Updates kommen automatisch:** Jede Erweiterung zeigt auf ihre Datei in diesem Repo, Seanime meldet neue Versionen unter **Extensions**.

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

> Nutzt du das Theme der VikTempest Seanime UI, brauchst du dieses CSS nicht. Beides gleichzeitig kann sich überschneiden.

## VikTempest Seanime UI (Season Switcher, Ratings, Extras)

![Discover-Suche](docs/images/discover-suche.png)

- **Season Switcher:** Staffeln wie eine Serie: eine Karte pro Serie mit deinem Stand, Staffel-Dropdown über der Folgenliste, Folgenliste entweder alle Staffeln in einer Liste (ohne Dropdown) oder pro Staffel (mit Dropdown), nächste Staffel unter „Continue watching“
- **AniList Custom Ratings:** Bewertungskategorien und Custom Lists
- **Theme:** schwarzer Netflix-Look in Rot, Lila, Blau oder deinen eigenen Farben
- **Extras:** Bildschirmschoner, Schlaftimer, Schnellsuche (Strg+K), Hinweis auf neue Staffeln, Filler abdunkeln, Rechtsklick auf Folgen, Bewerten nach der letzten Folge, danach direkt zur nächsten Staffel, Weiterschauen mit einem Klick, nochmal geschaute Anime in „Weiterschauen“
- **Seitenleiste:** einfahren lassen und Einträge ausblenden
- **Manga-Seite:** Reihen wie auf der Startseite (Weiterlesen, neue, beliebte Manga, Genres), selbst anpassbar

Sprachen: Deutsch, English, Español, Português, 日本語

### Installation

In Seanime unter **Extensions** auf „Add extensions“ klicken und unter „Install from URL“ diesen Link einfügen:

```
https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/viktempest-ui.json
```

Danach die Erweiterung aktivieren und die Berechtigungen bestätigen (AniList, AniList-Token, Datenbank, Wiedergabe, Einstellungen, Speicher). „Wiedergabe“ braucht der Schlaftimer zum Pausieren und der Bildschirmschoner, damit er nie über einem laufenden Video erscheint..

Beim ersten Start passieren zwei Dinge:

1. Ein kurzer Hinweis zeigt, wo du das **Farbschema** wählst: auf der Seite „VikTempest Seanime UI“, ganz oben unter „Theme“. Ein Klick ändert die Farben sofort. (Früher kam dafür ein Fenster, das Seanime direkt nach der Installation einfrieren konnte.)
2. Seanime fragt einmal, ob die Erweiterung die „Default episode source“ auf ihren Folgen-Tab setzen darf. Erlaubst du das, öffnet jede Anime-Seite direkt mit der Folgenliste.

**Umstieg von den einzelnen Plugins:** Deinstalliere unter **Extensions** vorher **Season Switcher** und **AniList Custom Ratings**, sonst läuft alles doppelt. Den einzelnen Season Switcher (`season-switcher.json`) gibt es nicht mehr. Hast du das Netflix-Theme unter Einstellungen → User Interface → CSS eingefügt, leere dort die Felder. Deine Bewertungen und Listen liegen auf AniList und bleiben erhalten.

![Manga-Seite](docs/images/manga-seite.png)

### Einstellungen

Alle Einstellungen stehen auf einer eigenen Seite. So kommst du hin:

- oben in der Leiste auf das Symbol der Erweiterung klicken und dann auf **„Einstellungen öffnen“**, oder
- in der linken Seitenleiste von Seanime auf **„VikTempest Seanime UI“** klicken. Direkt nach der Installation erscheint dieser Eintrag erst, wenn du die Seite einmal neu lädst (Strg+R).

- **Theme:** Aus, Rot, Lila, Blau oder Eigene (Akzent- und Hintergrundfarbe frei wählbar). Wirkt sofort, ohne Speichern.
- **Allgemein:** Sprache und jeden Teil einzeln an/aus
- **Season Switcher:** Titel-Sprache, wo das Dropdown steht, Folgenliste entweder pro Staffel mit Dropdown (Standard) oder alle Staffeln in einer Liste ohne Dropdown, nie beides, Serie öffnet deine Staffel, nächste Staffel unter „Continue watching“, Filme/OVAs im Dropdown, Fortschritt im Dropdown, Staffeln zusammenfassen, welche Karte pro Serie (Standard: die Staffel, die du gerade schaust), Abzeichen „X Staffeln“, Folgenliste statt Sofort-Stream, Folge anklicken startet Stream, Staffel und Folge im Player wählen
- **Seitenleiste:** einfahren (nur ein schmaler Rand bleibt, mit der Maus fährt sie heraus) und einzelne Einträge ausblenden, z. B. Manga, Torrent-Liste oder die Suche (die gibt es auch oben und mit Strg+K). Wirkt sofort.
- **Manga-Seite:** ob Seanimes eigene Manga-Listen unter den Reihen bleiben (ohne „Continue reading“, alle oder keine). Welche Reihen oben stehen, stellst du auf der Manga-Seite selbst mit „Anpassen“ ein.
- **AniList Custom Ratings:** Schrittweite der Pfeiltasten
- **Extras:** Bildschirmschoner an/aus und nach wie vielen Minuten, Hinweis auf neue Staffeln, Filler-Folgen (normal, abdunkeln, ausblenden), Bewerten nach der letzten Folge, danach zur nächsten Staffel, Weiterschauen, nochmal geschaute Anime in „Weiterschauen“, Rechtsklick-Menü, Schnellsuche, Suche in Discover (Alpha, standardmäßig aus, nach Neustart: Suchfeld oben auf der Discover-Seite, sucht ab dem ersten Buchstaben, Knopf „Filter“ für Sortierung, Genre, Format, Saison, Jahr, Status)

Die meisten Einstellungen gelten sofort nach dem Speichern, spätestens beim nächsten Seitenwechsel. Nur die mit „nach Neustart“ markierten (Sprache, Teile an/aus, Folgenliste) brauchen einen Neustart von Seanime, weil sich ein Plugin nicht selbst neu laden kann. „Auf Standard zurücksetzen“ stellt alles auf den Anfang.

**Sichern und laden:** „Exportieren“ schreibt alle Einstellungen als Text in das Feld darunter (und in die Zwischenablage). Heb den Text auf, bevor du die Erweiterung deinstallierst, denn Seanime löscht dabei alle ihre Einstellungen. Nach dem Neuinstallieren den Text einfügen und „Importieren“ drücken.

Unter **Status** siehst du, ob die Erweiterung die Teile von Seanime findet, mit denen sie arbeitet. Steht dort nach einem Seanime-Update „noch nicht gesehen“, obwohl du die passende Seite geöffnet hast, hat das Update etwas verändert.

### Season Switcher

**Startseite:** Jede Serie erscheint nur noch einmal. Liegen z. B. Staffel 1 und Staffel 2 im selben Bereich (etwa „Currently watching“ oder „Completed“), bleibt nur eine Karte stehen. Bei „Continue watching“ bleibt die früheste Staffel, also die, bei der du gerade bist. Stehen die Staffeln in verschiedenen Bereichen (Staffel 1 bei „Completed“, Staffel 2 bei „Watching“), bleiben beide sichtbar.

Das gilt auch für die anderen Zeilen der Startseite, z. B. Genre-Zeilen wie „Romance“, und für „My lists“. Die Karte zeigt die Staffel, die du gerade schaust (Titel, Jahr, Bild), oder die nächste nach der letzten fertigen; unter „Welche Karte pro Serie“ geht auch erste oder neueste Staffel. Ein Klick öffnet die Staffel, bei der du gerade bist: die, die du schaust, oder die nächste nach der letzten fertigen. Hat eine Serie mehrere Staffeln, steht oben links auf der Karte ein kleines Abzeichen mit deinem Stand, z. B. „3 Staffeln · S2 5/12“ oder „3 Staffeln ✓“, wenn du alle fertig hast.

**Nächste Staffel unter „Continue watching“:** Hast du eine Staffel in den letzten 60 Tagen fertig geschaut und die nächste ist schon draußen, aber noch nicht angefangen, steht ihre erste Folge unter „Continue watching“. Sobald du sie schaust, trägt Seanime sie wie gewohnt als „Watching“ ein.

**Anime-Seite:** Unter den Knöpfen, direkt über der Folgenliste, steht ein Dropdown **„Staffel“** (bei der Einstellung „Pro Staffel, mit Staffel-Dropdown“, dem Standard) mit allen Staffeln der Reihe (in den Einstellungen auch wieder unter dem Titel möglich). Wählst du eine aus, springt Seanime auf ihre Seite. Im Dropdown siehst du deinen Stand: „✓“ vor fertigen Staffeln, „5/12“ hinter angefangenen und „nicht auf deiner Liste“ bei Staffeln, die du noch nicht eingetragen hast.

**Folgenliste:** Klickst du auf eine Serie, öffnet sich die Seite mit Infos und allen Folgen, statt sofort einen Stream zu laden. Über der Liste steht unter „Weiterschauen“ die Folge, bei der du aufgehört hast. Erst ein Klick auf eine Folge startet den Online-Stream genau dieser Folge. Dafür lädt die Seite einmal kurz neu, weil Seanime die Ansicht nur beim Öffnen einer Seite wählt. Über den Knopf „Folgenübersicht“ beim Stream kommst du zurück zur Folgenliste.

**Im Player:** Über der Folgenliste neben dem Stream stehen ein Staffel-Dropdown und ein Suchfeld. Wählst du eine andere Staffel, erscheinen ihre Folgen; tippst du eine Nummer oder einen Teil des Titels, filtert die Suche (Enter spielt den ersten Treffer). Ein Klick auf eine Folge wechselt zu ihrer Staffel und spielt genau diese Folge. Abschaltbar unter „Staffel und Folge im Player wählen“.

Die nächste Folge trägt „▶ Weiterschauen“, gesehene Folgen „✓ Gesehen“ und die zuletzt angefangene einen Fortschrittsbalken.

**Alle Staffeln in einer Folgenliste** (Einstellung „Folgenliste“ auf „Alle Staffeln in einer Liste“): Es gibt dann kein Staffel-Dropdown auf der Seite. Die Folgenliste zeigt alle Staffeln der Serie untereinander, also „Staffel 1 · Episode 1“ bis „Staffel 3 · Episode 12“, egal auf welcher Staffel-Seite du bist. Ein Klick startet die Folge der richtigen Staffel, und AniList zählt sie auch dort. „✓ Gesehen“ kommt für jede Staffel aus deiner Liste, „▶ Weiterschauen“ steht nur in der Staffel, bei der du gerade bist. Ist die Liste lang, blättert Seanime sie in Seiten; die Folge zum Weiterschauen steht dann trotzdem oben unter „Weiterschauen“. Filme und OVAs kommen nur dazu, wenn du sie im Dropdown anzeigen lässt.

Die Erweiterung ist auf **Online-Streaming** ausgelegt. Willst du Seanime so, wie es ohne diese Optimierung ist (z. B. für Debrid oder Torrent), stell „Anime-Seiten mit Folgenliste öffnen“ und „Folge anklicken startet Online-Stream“ auf „Nein“.

Deine Listen bleiben unverändert: Jede Staffel bleibt auf AniList ein eigener Eintrag.

#### Wie die Staffeln gefunden werden

Die Erweiterung folgt auf AniList den Verknüpfungen „Prequel“ und „Sequel“ und sortiert alles nach Startdatum. Als Staffel zählen TV-Serien, Kurzserien und ONAs. Filme, OVAs und Specials werden mit durchlaufen (damit ein Film zwischen zwei Staffeln die Kette nicht unterbricht), aber nur angezeigt, wenn du das einschaltest. Gibt es nur eine Staffel, erscheint kein Dropdown.

#### AniList-Limit

AniList erlaubt nur 30 Anfragen pro Minute, und Seanime braucht die meisten davon selbst (vor allem direkt nach dem Öffnen einer Seite). Die Erweiterung hält sich deshalb stark zurück:

- Alle Teile teilen sich einen Speicher, der Neustarts übersteht: fertige Anime einen Monat, laufende drei Tage. Ältere Kopien werden weiter benutzt und nur erneuert, wenn AniList Luft hat.
- Höchstens 6 eigene Anfragen pro Minute, mit mindestens 5 Sekunden Abstand, und keine Hintergrund-Anfragen in den ersten 8 Sekunden nach dem Öffnen einer Seite.
- Musste eine Anfrage auf AniList warten oder kam „too many requests“, macht die ganze Erweiterung eine Pause (1 Minute, bei Wiederholung länger, bis 10 Minuten).
- Das Staffel-Dropdown lädt dann von selbst nach, sobald wieder Platz ist.

### Extras

**Bildschirmschoner:** Machst du eine Weile nichts (Standard 5 Minuten), zeigt Seanime die Anime aus dem großen Banner der Startseite (gerade beliebt auf AniList) bildschirmfüllend mit Titel, Beschreibung und Uhr. Mit „Ansehen“ öffnest du den gezeigten Anime, mit dem Knopf unten in der Mitte (oder Esc) kommst du zurück. Während ein Video läuft, kommt er nie. Ist AniList nicht erreichbar, zeigt er Anime von deiner Liste.

**Symbol oben:** Neben „Einstellungen öffnen“ und den Custom-Ratings-Infos stehen dort der **Schlaftimer** (15, 30, 60 Minuten oder „Nach dieser Folge“, danach pausiert der Player), **Weiterschauen** (deine drei zuletzt geschauten Anime, ein Klick startet die nächste Folge), die Schnellsuche und die neuen Staffeln.

**Nochmal schauen in „Weiterschauen“:** Schaust du einen Anime nochmal, der auf deiner Liste schon „Completed“ ist, steht er auf der Startseite trotzdem unter „Weiterschauen“, z. B. *Food Wars* Staffel 3 bei Folge 12. Hast du die Folge zu Ende geschaut, steht dort die nächste, sonst dieselbe mit Fortschrittsbalken. Pro Serie gibt es nur eine Karte: Schaust du mehrere Staffeln nochmal, steht dort die zuletzt geschaute. Steht eine andere Staffel der Serie schon als „Watching“ in der Reihe, bleibt es bei dieser. Die Erweiterung nimmt dafür Seanimes eigenen Wiedergabe-Verlauf, der Status auf AniList bleibt „Completed“ (kein „Rewatching“, kein Fortschritt). Ein Klick öffnet die Folgenliste, oben unter „Weiterschauen“ steht genau diese Folge. Der Anime verschwindet wieder, wenn du die letzte Folge gesehen hast, ihn auf „Watching“ oder „Rewatching“ setzt oder 30 Tage nichts mehr davon geschaut hast. Er steht auch im Symbol oben und in der Schnellsuche. Willst du ihn nicht mehr sehen: Rechtsklick auf die Karte → „Aus ‚Weiterschauen‘ entfernen“. Das geht nur bei nochmal geschauten Anime, was du auf „Watching“ hast, bleibt drin. Schaust du später wieder weiter, kommt er zurück.

**Rewatches auf AniList:** Hast du einen fertigen Anime nochmal bis zur letzten Folge geschaut, zählt die Erweiterung auf AniList „Rewatches“ um eins hoch und meldet das kurz. Der Status bleibt „Completed“, der Anime landet also nicht unter „Watching“. Gezählt wird nur, wenn du vorher schon eine frühere Folge nochmal geschaut hast, nicht beim ersten Durchgang. Abschalten unter Extras → „Nochmal geschaut auf AniList zählen“.

Voraussetzung für beides: In Seanimes Einstellungen ist „Watch continuity“ an (damit merkt sich Seanime, wo du in einer Folge warst).

**Neue Staffeln:** Einmal am Tag schaut die Erweiterung, ob es von Anime, die du gesehen hast oder gerade schaust, eine Fortsetzung gibt, die noch nicht auf deiner Liste ist. Neue Funde meldet sie einmal kurz, die ganze Liste steht im Symbol oben.

**Filler:** Folgen, die Seanime als Filler kennt, können abgedunkelt oder ausgeblendet werden.

**Rechtsklick auf Folgen** (im Folgen-Tab): „Bis hier als gesehen markieren“ und „Online-Stream starten“.

**Bewerten nach der letzten Folge:** Hast du die letzte Folge einer Staffel gesehen, öffnet sich nach dem Player einmal das Bewertungsfenster von AniList Custom Ratings.

**Nächste Staffel:** Nach der letzten Folge einer Staffel öffnet sich direkt die Folgenliste der Fortsetzung. Ist sie noch nicht erschienen, sagt dir ein Hinweis, wann sie startet.

**Opening/Ending überspringen** kann Seanime schon selbst: im Player unter Einstellungen „Auto Skip OP/ED“ (nutzt AniSkip). Deshalb hat die Erweiterung dafür nichts Eigenes.

**Schnellsuche:** Strg+K (am Mac Cmd+K) sucht in deiner Liste, zeigt oben „Weiterschauen“ und bietet Aktionen wie Schlaftimer oder Einstellungen. Im Browser kann Strg+K schon belegt sein, dann geht es über das Symbol oben.

### Manga-Seite

Die Manga-Seite sieht jetzt aus wie die Startseite. Oben steht ein großes **Banner** mit gerade beliebten Manga (wechselt alle 8 Sekunden, mit Beschreibung, „Öffnen“/„Kapitel X lesen“ und „Merken“). In den Einstellungen unter „Manga-Seite“ kannst du stattdessen zeigen, was du gerade liest, Seanimes eigenes Banner nehmen oder es ausschalten.

Darunter gibt es eine **Suche nur für Manga** mit dem Knopf **„Filter“** wie in Discover: Sortierung, Genre, Format (Manga, Light Novel, One-Shot), Status, Land (Japan, Korea, China, Taiwan) und Jahr. Sobald du tippst oder einen Filter setzt, stehen die Ergebnisse statt der Reihen da.

Danach kommen die Reihen zum Durchscrollen (mit Pfeilen oder Wischen):

- **Weiterlesen:** was du gerade liest oder nochmal liest, zuletzt gelesenes zuerst, mit „Weiter mit Kapitel X“ und Fortschrittsbalken
- **Neue Manga** (im letzten Jahr gestartet), **Gerade beliebt**, **Weil du gerne … liest** (dein häufigstes Genre, ohne Manga, die schon auf deiner Liste sind), **Geplant**, **Beliebteste Manga**, **Bestbewertet**
- zum Einschalten: **Manhwa (Korea)**, **Pausiert**, **Fertig gelesen** und eigene **Genre-Reihen** (z. B. Romance, Action)

Oben rechts auf **„Anpassen“** klicken: Reihen per Haken ein- und ausschalten, mit den Pfeilen die Reihenfolge ändern, Genre-Reihen hinzufügen oder entfernen, „Standard“ stellt alles zurück. Karten, die schon auf deiner Liste sind, tragen oben links deinen Status.

**Rechtsklick** (am Handy lange drücken) auf eine Karte: „Öffnen“, bei „Weiterlesen“ **„Aus ‚Weiterlesen‘ ausblenden“** (nur in Seanime, deine AniList-Liste bleibt gleich; liest du weiter, ist der Manga wieder da, „Anpassen“ holt alle ausgeblendeten zurück) und bei Manga, die nicht auf deiner Liste sind, „Zu ‚Geplant‘ hinzufügen“.

Seanimes eigene Listen (Geplant, Fertig usw.) stehen weiter darunter, nur das doppelte „Continue reading“ ist weg. Das lässt sich in den Einstellungen unter „Manga-Seite“ ändern. Deine eigenen Reihen kommen aus Seanimes Speicher, für die anderen Reihen fragt die Seite AniList einmal und merkt sich das Ergebnis 6 Stunden.

### Auf dem Handy

Die Erweiterung läuft auf dem Seanime-Server und funktioniert deshalb auch im Handy-Browser, ohne extra Einstellung. Das Staffel-Dropdown nutzt dort die ganze Breite und ist groß genug zum Tippen.

Seanime schickt Seitenwechsel von Plugins an alle offenen Geräte. Springt eine Seite unerwartet, während Seanime gleichzeitig auf PC und Handy offen ist, schließ Seanime auf dem Gerät, das du gerade nicht nutzt.

## AniWorld-Provider

„AniWorld DE“ ist ein eigener, neu geschriebener Provider für aniworld.to (deutscher Dub und Sub, Stream über VidMoly).

- **Richtige Staffel:** AniList und AniWorld teilen Serien oft verschieden auf. Black Clover ist auf AniList ein Anime mit 170 Folgen, auf AniWorld Staffel 1 bis 4. Darum zählt der Provider über AniList die Folgen aller Staffeln davor und nimmt ab der passenden Folge die Episoden auf AniWorld, egal in welcher Staffel sie dort liegen. Geht das nicht, entscheidet die Staffelnummer aus dem Titel („Season 2“, „2nd Season“, „II“, „Staffel 2“) oder aus AniList.
- **Zweite Hälfte einer Staffel** (z. B. Food Wars „San no Sara – Tootsuki Ressha-hen“) bekommt die Folgen hinter der ersten Hälfte.
- **Stream:** VidMoly mit dem nötigen Referer, sonst lädt der Player endlos. Fehlt VidMoly, sagt die Fehlermeldung, welche Hoster und Sprachen AniWorld für die Folge hat.

Installieren: unter **Extensions** → „Add extensions“ → „Install from URL“:

```
https://raw.githubusercontent.com/vikTempest/vikTempest-Seanime-UI/main/providers/aniworld/manifest.json
```

Vorher alle anderen AniWorld-Einträge unter **Extensions** deinstallieren. Danach beim Stream „AniWorld DE“ wählen. Passt eine Staffel trotzdem nicht, hilft „Manual match“ beim Stream.

## Voraussetzungen und Datenschutz

- Seanime mit Plugin-Unterstützung (getestet mit Seanime Denshi 3.10).
- Ein verbundenes AniList-Konto.
- Alle Erweiterungen laufen lokal auf deinem Seanime-Server. Daten gehen nur an AniList, Comick, MangaUpdates, aniworld.to und, falls du den Verlauf-Sync einschaltest, an dein eigenes privates GitHub Gist.
- AniList erlaubt 30 Anfragen pro Minute. Die Erweiterungen halten sich zurück und machen bei „too many requests“ eine Pause.

## Für Entwickler

- `viktempest-ui.json`: die installierbare Erweiterung
- `suite/settings.js`: Einstellungsseite, Farbschemas, Hinweis beim ersten Start, Laden der Teile
- `src/plugin.js`: Season Switcher
- `src/extras.js`: Extras (Bildschirmschoner, Schlaftimer, neue Staffeln, Filler, Rechtsklick, Bewerten, Schnellsuche)
- `src/manga.js`: Manga-Seite mit Reihen wie auf der Startseite
- `extensions/`: VikTempest Anime UI, Manga Auto-Pause und Comick-Source als fertige JSON-Dateien
- `css/viktempest-anime-ui.css`: Custom CSS zur Anime UI
- `docs/images/`: Bilder für diese README
- `suite/ratings/plugin.js`: AniList Custom Ratings (Kopie aus dem Repo custom-ratings-.5-options)
- `suite/theme/`: Netflix-Theme (Desktop und Handy). Die Dateien bleiben direkt als Custom CSS nutzbar. Beim Bauen werden die festen Farben durch die Farben des gewählten Schemas ersetzt.
- `test/smoke.js`: startet die Erweiterung mit nachgebauten Seanime-Schnittstellen und prüft die wichtigsten Abläufe

Wichtig: Seanime führt `init()` (Hooks) und die Funktion in `$ui.register()` in getrennten Umgebungen aus, jeweils nur aus ihrem eigenen Quelltext. `suite/build.py` packt deshalb alles für die Oberfläche (Einstellungsseite und die Oberfläche beider Teile) in eine einzige `$ui.register()`-Funktion. Der Test macht das genauso nach.

Nach jeder Änderung: `VERSION` in `suite/build.py` erhöhen, `python3 suite/build.py .` und `node test/smoke.js` ausführen. GitHub prüft bei jedem Push, ob die JSON zum Code passt und der Test durchläuft.
