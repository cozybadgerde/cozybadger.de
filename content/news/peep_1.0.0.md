+++
title = "Peep 1.0.0 veröffentlicht"
description = "Peep 1.0.0 zeigt ausgewählte Systeminformationen in einer konfigurierbaren Terminalzeile."
excerpt = "Peep fasst Systemwerte und eigene Hinweise in einer Zeile für Terminal und Login zusammen."
published_at = "2026-08-01"

[image]
src = "peep_1.0.0.assets/peep-logo.png"
alt = "Ein Kaninchen auf einer Wiese neben dem Schriftzug Peep."
caption = "Projektlogo von Cozy Badger."
+++

## Warum Peep?

Viele Systemanzeigen zeigen mehr, als ich für einen schnellen Blick brauche.
Andere lassen wichtige Werte wie Laufzeit oder Speichernutzung weg. Ich wollte
eine Zeile, die sich auf die eigenen Bedürfnisse beschränken lässt und auch
beim täglichen Login nicht stört.

## Was Peep 1.0.0 kann

Peep kann Betriebssystem, Rechnernamen, Laufzeit, Systemlast, Arbeitsspeicher
und Datenträger anzeigen. Je nach Konfiguration kommen IP-Adresse und Shell
dazu. Eigene Angaben wie Standort, Aufgabe oder Zuständigkeit lassen sich
neben den ausgelesenen Systemwerten ausgeben.

In einer TOML-Datei legst du fest, welche Felder erscheinen und wie sie
angeordnet und formatiert werden. Farben und Symbole kannst du anpassen oder
mit einer der mitgelieferten Voreinstellungen starten. Peep liest die
Systemwerte bei jedem Aufruf neu ein und kann direkt im Terminal oder als
Begrüßungszeile beim Login laufen.

## Open Source

Peep steht unter der [BSD-3-Clause-Lizenz](https://github.com/cozybadgerde/peep/blob/trunk/LICENSE).
Quellcode und Anleitung findest du im
[Repository](https://github.com/cozybadgerde/peep), Downloads unter
[Releases](https://github.com/cozybadgerde/peep/releases).
Mehr über meine Open-Source-Arbeit findest du in der
[Open-Source-Erklärung](../open-source.md).

## Rückmeldungen

Fehler und Vorschläge kannst du im
[Issue-Tracker](https://github.com/cozybadgerde/peep/issues) melden.
