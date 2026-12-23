+++
title = "Peek"
description = "Peek führt Server aus deiner SSH-Konfiguration und einem YAML-Inventar in einer Terminalansicht zusammen."
excerpt = "Deine Server an einem Ort: Hostdetails nachschlagen und direkt aus dem Terminal verbinden."
published_at = "2026-08-01"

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

## Erste Schritte

Installiere Peek in `~/.local/bin` und starte es:

```sh
curl -sSfL https://raw.githubusercontent.com/cozybadgerde/peek/trunk/scripts/install.sh \
  | sh -s -- -b "$HOME/.local/bin"
peek
```

Ohne eigene Konfiguration liest Peek `~/.ssh/config`.

1. Wähle einen Server aus, um Verbindungsdaten und weitere Angaben zu sehen.
2. Drücke die Eingabetaste, um die voreingestellte Verbindung zu öffnen.

Mit `c` wählst du eine andere Verbindungsmethode.

Peek liest die Quelldateien nur ein und verändert sie nicht. Du kannst die
Serverliste außerdem mit `peek list` im Textformat ausgeben.

## Peek im Terminal

![Peeks Terminalansicht mit einer Hostliste links und den Angaben zum ausgewählten Host rechts.](peek.assets/peek.png){caption="Peek 1.0.0 zeigt Serverliste und Hostdetails in einer zweigeteilten Ansicht."}

## Offen entwickelt

Peek steht unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen und
Downloads findest du auf GitHub. Mehr über meine Arbeitsweise steht in der
[Open-Source-Erklärung](../open-source.md).

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/peek)
- [Installation](https://github.com/cozybadgerde/peek/blob/trunk/docs/OPERATOR.md)
- [Anleitung](https://github.com/cozybadgerde/peek/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/peek/releases)
