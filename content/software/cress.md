+++
title = "Cress"
description = "Cress erstellt statische Websites aus Markdown und TOML und unterstützt lokal installierte Themes."
excerpt = "Kleine Websites aus Markdown, mit offiziellen Themes und eigenen Schriftarten und Styles."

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

Cress enthält drei Themes für unterschiedliche Arten von Websites. Mit
Cress 1.1.0 kannst du auch lokale Theme-Pakete aus der offiziellen
[cress-themes-Sammlung](https://github.com/cozybadgerde/cress-themes)
verwenden. Lade ein Theme-Archiv herunter und entpacke es in den Ordner
`themes/` deiner Website. Den Themennamen trägst du in `cress.toml` ein.
Git brauchst du nicht. Die aktuelle Sammlung setzt Cress 1.1.0 oder neuer
innerhalb der Version 1 voraus.

Woodruff, das Theme dieser Website, findest du ebenfalls in der Sammlung.

## Eigene Schriftarten und Styles

Seit Cress 1.1.0 kannst du lokale Schriftarten, Stylesheets und HTML-Snippets
einbinden. So passt du Schrift und Gestaltung an oder ergänzt eigene
Integrationen. Cress lädt Schriftarten von deiner Website und aktualisiert
die Vorschau nach Änderungen.

## Vom Text zur Website

1. Schreibe deine Inhalte in Markdown und wähle ein Theme.
2. Prüfe die Seiten in der lokalen Vorschau.
3. Erstelle die fertigen Dateien und lade sie bei deinem Hoster hoch.

Cress erstellt die Website offline. Hosting und Veröffentlichung bei deinem
Anbieter bleiben bei dir.

## Offen entwickelt

Cress ist Open Source unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen
und Downloads findest du auf GitHub.

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/cress)
- [Installation](https://github.com/cozybadgerde/cress/blob/trunk/docs/INSTALL.md)
- [Anleitung](https://github.com/cozybadgerde/cress/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/cress/releases)

Wenn du deine Website lieber gemeinsam angehen möchtest, unterstütze ich
dich mit meinen [Dienstleistungen](../services.md).
