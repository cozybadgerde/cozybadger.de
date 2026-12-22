+++
title = "Cress und Themes 1.2.0 veröffentlicht"
description = "Cress 1.2.0 erleichtert den Einstieg und die Fehlersuche. Die Theme-Sammlung erhält Calendula für Rezepte und Food-Journals."
excerpt = "Cress 1.2.0 bringt eine geführte Einrichtung und übersichtlichere Meldungen. Neu in der Theme-Sammlung ist Calendula."
published_at = "2026-12-22"

[image]
src = "cress_1.2.0.assets/calendula.webp"
alt = "Beispielseite des Calendula-Themes mit einem Platzhalterbild und englischem Text."
caption = "Calendula mit Beispielinhalt. Screenshot: Cozy Badger, [BSD-3-Clause](https://github.com/cozybadgerde/cress-themes/blob/v1.2.0/LICENSE)."
focus = "top"
+++

## Eine neue Website einrichten

Wenn du eine neue Website anlegst, kann Cress dich jetzt durch die Einrichtung
führen. Mit `cress site init --interactive meine-website` wählst du unter
anderem Titel, Sprache und Theme aus. Vor dem Anlegen zeigt Cress eine
Zusammenfassung, die du bestätigen oder abbrechen kannst.

Für neue Websites legt Cress außerdem Dateien bereit, mit denen du die fertige
Website in einem Container ausliefern kannst. Cress erstellt weiterhin
statische Dateien; das Hosting übernimmst du selbst.

## Klarere Rückmeldungen

Wenn mehrere Inhaltsdateien Fehler enthalten, zeigt Cress sie beim Erstellen
der Website gemeinsam an. Die Meldungen geben häufiger Hinweise, wie sich ein
Problem beheben lässt. In der Vorschau erscheinen nach dem ersten Aufbau nur
noch neue Warnungen. Das macht Änderungen leichter nachzuvollziehen.

Mit `cress theme list` kannst du die eingebauten und lokal installierten
Themes anzeigen lassen. Das ausgewählte Theme wird dabei gekennzeichnet.

## Neu in der Theme-Sammlung: Calendula

Calendula ist ein neues Theme für Rezepte, Food-Journals und kleine
Lebensmittelbetriebe. Es kombiniert warme Papierfarben mit Bildern, die wie
eingeklebte Fotos wirken. Für Rezepte kannst du die üblichen
Markdown-Überschriften, Listen und Tabellen verwenden.

![Calendula mit einem Platzhalterbild und englischem Beispieltext.](cress_1.2.0.assets/calendula.webp){caption="Calendula mit Beispielinhalt. Screenshot: Cozy Badger, BSD-3-Clause."}

Auch Woodruff wurde angepasst: Menü und Titelkarte auf der Startseite sind
stärker durchsichtig.

![Woodruff mit schwebendem Menü und einer Titelkarte vor einem Platzhalterbild.](cress_1.2.0.assets/woodruff.webp){caption="Woodruff mit Beispielinhalt. Screenshot: Cozy Badger, BSD-3-Clause."}

Die Themes der Sammlung unterstützen weiterhin Cress ab Version 1.1.0 innerhalb
der Version 1.

## Downloads und Anleitungen

[Cress 1.2.0 herunterladen](https://github.com/cozybadgerde/cress/releases/tag/v1.2.0)

[Themes 1.2.0 ansehen und herunterladen](https://github.com/cozybadgerde/cress-themes/releases/tag/v1.2.0)

Die [Cress-Anleitung](https://github.com/cozybadgerde/cress/blob/v1.2.0/docs/USER.md)
beschreibt die Einrichtung. In der
[Theme-Übersicht](https://github.com/cozybadgerde/cress-themes/blob/v1.2.0/docs/THEMES.md)
findest du Beispiele und weitere Informationen zu Calendula und den anderen
Themes.
