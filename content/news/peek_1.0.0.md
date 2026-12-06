+++
title = "Peek 1.0.0 veröffentlicht"
description = "Peek 1.0.0 führt Serverdaten aus SSH-Konfiguration und YAML-Inventar in einer Terminalansicht zusammen."
excerpt = "Peek zeigt deine Server samt Verbindungsdaten und Herkunft der Angaben in einer Übersicht."
published_at = "2026-08-01"

[image]
src = "peek_1.0.0.assets/peek-logo.png"
alt = "Ein Eichhörnchen neben einem Vorratsschrank und dem Schriftzug Peek."
caption = "Projektlogo von Cozy Badger."
+++

## Warum Peek?

Ich hatte Serverdaten an mehreren Stellen gepflegt. In der SSH-Konfiguration
standen die Verbindungsdaten. Ein YAML-Inventar enthielt Angaben wie
Zuständigkeit, Umgebung und Aufgabe eines Hosts. Die Informationen
überschnitten sich, und Änderungen musste ich an mehreren Stellen nachziehen.

Für diese Aufgabe wollte ich eine gemeinsame Übersicht, die meine Dateien nur
liest und mich von dort aus mit einem Host verbinden lässt. Deshalb habe ich
Peek entwickelt.

## Was Peek 1.0.0 kann

Peek liest SSH-Konfiguration und YAML-Inventar gleichzeitig ein. Angaben zum
selben Host führt es zu einem Eintrag zusammen. Wenn Quellen unterschiedliche
Werte enthalten, zeigt Peek den verwendeten Wert und macht auch die anderen
Angaben samt ihrer Herkunft sichtbar.

Die Terminalansicht teilt sich in eine Hostliste und die Details des
ausgewählten Hosts. Du kannst die Liste filtern und mit der Eingabetaste die
voreingestellte Verbindung öffnen. Mit `c` wählst du eine andere
Verbindungsmethode. Ohne eigene Konfiguration liest Peek direkt
`~/.ssh/config`.

Peek verändert weder die SSH-Konfiguration noch das YAML-Inventar. Neben der
Terminalansicht gibt es Befehle, um die zusammengeführte Liste auszugeben und
Konfiguration oder Inventar zu prüfen.

## Open Source

Peek steht unter der [BSD-3-Clause-Lizenz](https://github.com/cozybadgerde/peek/blob/trunk/LICENSE).
Quellcode und Anleitung findest du im
[Repository](https://github.com/cozybadgerde/peek), Downloads unter
[Releases](https://github.com/cozybadgerde/peek/releases).
Mehr über meine Open-Source-Arbeit findest du in der
[Open-Source-Erklärung](../open-source.md).

## Rückmeldungen

Fehler und Vorschläge kannst du im
[Issue-Tracker](https://github.com/cozybadgerde/peek/issues) melden.
