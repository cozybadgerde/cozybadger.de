+++
title = "Peek"
description = "Peek führt Server aus deiner SSH-Konfiguration und einem YAML-Inventar in einer Terminalansicht zusammen."
excerpt = "Deine Server an einem Ort: Hostdetails nachschlagen und direkt aus dem Terminal verbinden."
+++

Peek ist ein Werkzeug für alle, die mehrere Server betreuen. Es führt
Verbindungsdaten aus deiner SSH-Konfiguration und ergänzende Angaben aus
einer YAML-Datei in einer gemeinsamen Übersicht zusammen.

## Ein Inventar für deine Server

In der SSH-Konfiguration steht, wie du einen Server erreichst. In deinem
Inventar kann stehen, wofür er da ist und wer ihn betreut. Beschreiben
beide Quellen denselben Server, zeigt Peek ihn nur einmal an. Du kannst
nachvollziehen, aus welcher Quelle eine Angabe stammt.

## Vom Inventar zur Verbindung

1. Starte `peek`. Ohne eigene Peek-Konfiguration liest es `~/.ssh/config`.
2. Wähle links einen Server aus. Rechts siehst du Details zur Verbindung.
3. Öffne die voreingestellte Verbindung mit der Eingabetaste.

Beim Einlesen und Zusammenführen verändert Peek seine Quelldateien nicht.

## Offen entwickelt

Peek ist Open Source unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen
und Downloads findest du auf GitHub.

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/peek)
- [Installation](https://github.com/cozybadgerde/peek/blob/trunk/docs/OPERATOR.md)
- [Anleitung](https://github.com/cozybadgerde/peek/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/peek/releases)
