+++
title = "Peep"
description = "Peep zeigt aktuelle Systeminformationen in einer einzigen Terminalzeile an."
excerpt = "Rechnername, Laufzeit und Speichernutzung auf einen Blick. Für dein Terminal oder als Begrüßung beim Login."

[image]
src = "peep.assets/peep-logo.png"
alt = "Ein Kaninchen auf einer Wiese neben dem Schriftzug Peep."
caption = "Projektlogo von Cozy Badger."
+++

Peep fasst die wichtigsten Informationen über den Rechner, auf dem es
läuft, in einer Zeile zusammen. So siehst du nach dem Login auf einem
Server, wo du bist und wie das System gerade ausgelastet ist.

## Systeminformationen auf einen Blick

Je nach Konfiguration zeigt Peep Betriebssystem, Rechnername, Laufzeit,
Systemlast, Arbeitsspeicher und Datenträger an. IP-Adresse und Shell kannst
du ebenfalls einblenden. Eigene Angaben wie Standort, Aufgabe oder
Zuständigkeit lassen sich ergänzen. Peep liest die Systemwerte bei jedem
Aufruf neu aus.

## Eine Zeile nach deinen Wünschen

In der TOML-Konfiguration bestimmst du, welche Felder erscheinen, in welcher
Reihenfolge sie stehen und wie sie formatiert werden. Farben und Symbole
lassen sich anpassen. Voreinstellungen bieten einen schnellen Start, auch
ohne zusätzliche Schriftarten.

Rufe `peep` direkt im Terminal auf oder ergänze den Befehl in der
Startdatei deiner Shell, um die Zeile beim Login zu sehen.

## Peep im Terminal

![Peep zeigt Systemwerte in einer farbigen Terminalzeile.](peep.assets/peep-frappe.png){caption="Systemübersicht mit der Catppuccin-Frappé-Farbpalette."}

## Offen entwickelt

Peep ist Open Source unter der BSD-3-Clause-Lizenz. Quellcode, Anleitungen
und Downloads findest du auf GitHub.

- [Quellcode und Projektübersicht](https://github.com/cozybadgerde/peep)
- [Installation](https://github.com/cozybadgerde/peep/blob/trunk/docs/OPERATOR.md)
- [Anleitung](https://github.com/cozybadgerde/peep/blob/trunk/docs/USER.md)
- [Downloads](https://github.com/cozybadgerde/peep/releases)
