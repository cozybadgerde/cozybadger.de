+++
title = "Cress"
description = "Cress erstellt statische Websites aus Markdown und TOML und unterstützt lokal installierte Themes."
excerpt = "Kleine Websites aus Markdown, mit offiziellen Themes und eigenen Schriftarten und Styles."
published_at = "2026-12-22"

[image]
src = "cress.assets/cress-logo.webp"
alt = "Cress-Logo mit einer Maus unter einem grünen Blatt."
caption = "Unveränderte Projektgrafik von Daniel Schier unter [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)."
+++

Ich entwickle Cress für kleine Websites. Es erstellt aus Markdown-Seiten,
einer TOML-Konfigurationsdatei und einem Theme fertige Website-Dateien. Auch
diese Website entsteht mit Cress. Der Build erzeugt statische HTML- und
CSS-Dateien, die du mit deinem Hosting-Anbieter veröffentlichen kannst.

## Für kleine Websites

Eine Unternehmensvorstellung, deine Leistungen, Kontaktinformationen und
gelegentlich ein Artikel: Dafür brauchst du nicht unbedingt ein laufendes
Content-Management-System. Mit Cress bleiben die Inhalte in einfachen
Textdateien. Auf dem Webserver liegen die fertigen Seiten. Dort muss weder
Cress laufen noch eine Datenbank eingerichtet sein.

## Eigene Schriftarten und Styles

Seit Cress 1.1.0 kannst du lokale Schriftarten, Stylesheets und HTML-Snippets
einbinden. So passt du Schrift und Gestaltung an oder ergänzt eigene
Integrationen. Cress lädt Schriftarten von deiner Website und aktualisiert
die Vorschau nach Änderungen.

## Erste Schritte

Installiere Cress nach der
[Installationsanleitung](https://github.com/cozybadgerde/cress/blob/trunk/docs/INSTALL.md).
Erstelle eine Website und starte die Vorschau:

```sh
cress site init my-site
cress site preview my-site
```

Öffne die angezeigte Adresse im Browser. Bearbeite `my-site/content/` und
`my-site/cress.toml`, dann aktualisiere die Seite. Erstelle die fertigen
Dateien mit `cress site build my-site` und lade sie bei deinem Hoster hoch.

Cress erstellt die Website offline. Hosting und Veröffentlichung bei deinem
Anbieter bleiben bei dir.

## Cress-Themes

Cress erstellt die Website, das Theme bestimmt ihre Gestaltung. Cress enthält
drei Themes. In der separaten
[cress-themes-Sammlung](https://github.com/cozybadgerde/cress-themes) findest
du weitere Designs, darunter Woodruff, das Theme dieser Website.

Die folgenden Beispiele zeigen dieselbe Cress-Vorlage mit englischem
Beispieltext und Platzhalterbildern in zwei Themes:

![Woodruff mit schwebender Navigation und einer Titelkarte vor einem Platzhalterbild.](cress.assets/woodruff.webp){caption="Woodruff: Beispiel einer Startseite mit Platzhalterbild."}

![Bluebell mit abgerundeten Flächen, farbigem Hintergrund und einem Platzhalterbild.](cress.assets/bluebell.webp){caption="Bluebell: dieselbe Vorlage mit einem anderen Layout."}

Mit Cress 1.1.0 kannst du Themes aus der Sammlung als lokale Pakete
verwenden. Lade ein Theme-Archiv herunter und entpacke es in den Ordner
`themes/` deiner Website. Den Themennamen trägst du in `cress.toml` ein.
Git brauchst du nicht. Die aktuelle Sammlung setzt Cress 1.1.0 oder neuer
innerhalb der Version 1 voraus.

[Alle Themes mit Beispielen ansehen](https://github.com/cozybadgerde/cress-themes/blob/trunk/docs/THEMES.md)

## Offen entwickelt

Cress steht unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen und
Downloads findest du auf GitHub. Mehr über meine Arbeitsweise steht in der
[Open-Source-Erklärung](../open-source.md).

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/cress)
- [Installation](https://github.com/cozybadgerde/cress/blob/trunk/docs/INSTALL.md)
- [Anleitung](https://github.com/cozybadgerde/cress/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/cress/releases)

Wenn du deine Website lieber gemeinsam angehen möchtest, unterstütze ich
dich mit meinen [Dienstleistungen](../services.md).
