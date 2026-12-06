+++
title = "Peek"
description = "Peek führt Server aus deiner SSH-Konfiguration und einem YAML-Inventar in einer Terminalansicht zusammen."
excerpt = "Deine Server an einem Ort: Hostdetails nachschlagen und direkt aus dem Terminal verbinden."

[image]
src = "peek.assets/peek-logo.png"
alt = "Ein Eichhörnchen neben einem Vorratsschrank und dem Schriftzug Peek."
caption = "Projektlogo von Cozy Badger."
+++

Peek ist ein Werkzeug für alle, die mehrere Server betreuen. Es führt
Verbindungsdaten aus deiner SSH-Konfiguration und ergänzende Angaben aus
einer YAML-Datei in einer gemeinsamen Übersicht zusammen.

## Ein Inventar für deine Server

In der SSH-Konfiguration steht, wie du einen Server erreichst. Im YAML-
Inventar kannst du festhalten, wofür er da ist, in welcher Umgebung er läuft
und wer ihn betreut. Peek führt passende Einträge zusammen und zeigt, aus
welcher Quelle die einzelnen Angaben stammen. Bei widersprüchlichen Werten
bleibt auch die Angabe der anderen Quelle sichtbar.

## Vom Inventar zur Verbindung

1. Starte `peek`. Ohne eigene Konfiguration liest es `~/.ssh/config`.
2. Wähle einen Server aus, um Verbindungsdaten und weitere Angaben zu sehen.
3. Drücke die Eingabetaste, um die voreingestellte Verbindung zu öffnen.

Mit `c` wählst du eine andere Verbindungsmethode.

Peek liest die Quelldateien nur ein und verändert sie nicht. Du kannst die
Serverliste außerdem mit `peek list` im Textformat ausgeben.

## Peek im Terminal

![Peeks Terminalansicht mit einer Hostliste links und den Angaben zum ausgewählten Host rechts.](peek.assets/peek.png){caption="Peek 1.0.0 zeigt Serverliste und Hostdetails in einer zweigeteilten Ansicht."}

## Offen entwickelt

Peek ist Open Source unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen
und Downloads findest du auf GitHub.

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/peek)
- [Installation](https://github.com/cozybadgerde/peek/blob/trunk/docs/OPERATOR.md)
- [Anleitung](https://github.com/cozybadgerde/peek/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/peek/releases)
