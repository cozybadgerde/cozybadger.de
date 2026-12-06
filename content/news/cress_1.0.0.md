+++
title = "Cress 1.0.0 veröffentlicht"
description = "Cress 1.0.0 ist das erste Release des Generators für statische Websites aus Markdown und Themes."
excerpt = "Cress erstellt aus lokalen Markdown-Seiten, einer TOML-Datei und einem Theme eine fertige Website."
published_at = "2026-12-01"

[image]
src = "cress_1.0.0.assets/cress-logo.webp"
alt = "Cress-Logo mit einer Maus unter einem grünen Blatt."
caption = "Unveränderte Projektgrafik von Daniel Schier unter [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)."
+++

## Warum Cress?

Für eine kleine Unternehmenswebsite mit Leistungen, Öffnungszeiten,
Kontaktdaten und gelegentlichen Artikeln ist eine umfangreiche Build-Pipeline
oft nicht nötig. Eine Website sollte sich pflegen lassen, ohne zuerst
zusätzliche Werkzeuge und Arbeitsabläufe einzurichten.

Ich wollte Inhalte in Markdown schreiben, ein Theme auswählen und daraus eine
fertige Website erstellen. Daraus entstand Cress.

## Was Cress 1.0.0 kann

Cress kombiniert Markdown-Seiten, eine TOML-Konfigurationsdatei und ein Theme.
Die Vorschau läuft lokal und aktualisiert sich nach Änderungen. Cress erstellt
daraus statische HTML- und CSS-Dateien. Der Build benötigt keine
Internetverbindung. Die fertigen Dateien kannst du mit deinem Hosting-Anbieter
veröffentlichen. Cress selbst übernimmt kein Hosting.

Zum ersten Release gehören gewöhnliche Seiten, Landingpages und Listen wie
ein News-Bereich. Entwürfe bleiben beim Veröffentlichen außen vor. Cress kann
außerdem Feeds, eine Sitemap und Metadaten für Suchmaschinen und Linkvorschauen
erstellen. Poppy, Clover und Anemone sind enthalten. Weitere Themes gibt es in der
[Theme-Sammlung](https://github.com/cozybadgerde/cress-themes).

Nach dem Build braucht die Website weder eine Datenbank noch einen laufenden
Cress-Prozess.

## Open Source

Cress steht unter der [BSD-3-Clause-Lizenz](https://github.com/cozybadgerde/cress/blob/trunk/LICENSE).
Quellcode und Anleitungen findest du im
[Repository](https://github.com/cozybadgerde/cress), Downloads unter
[Releases](https://github.com/cozybadgerde/cress/releases).
Mehr über meine Open-Source-Arbeit findest du in der
[Open-Source-Erklärung](../open-source.md).

## Rückmeldungen

Mit Version 1.0.0 ist Cress erstmals als fertiges Werkzeug verfügbar. Fehler
und Vorschläge kannst du im
[Issue-Tracker](https://github.com/cozybadgerde/cress/issues) melden.
