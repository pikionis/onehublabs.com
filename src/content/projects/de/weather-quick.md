---
summary: "Ein Live-Wetter-Dashboard für Kos mit Zweitmeinung: die eigene, korrigierte Prognose neben jener der Quelle, mit einem Backtest geprüft, sowie die besten Tage zum Laufen."
tags: ["Web-App", "Wetterdaten", "Prognose"]
---

## Eine Seite, vier Antworten

Weather Quick zeigt das Wetter auf Kos im Moment, in den vergangenen 28 Tagen und in den nächsten 7 Tagen, mit Daten von Open-Meteo. Eine Seite beantwortet vier Fragen: wie das Wetter jetzt ist, wie die letzten Wochen verliefen, was bevorsteht und wie verlässlich die Prognose ist.

## Eine Zweitmeinung

Neben der Prognose der Quelle steht eine eigene: dieselbe Prognose, bereinigt um ihren jüngsten Fehler. Ein Backtest spielt die letzten 90 Tage so durch, als wären sie live, und bewertet beide Prognosen anhand der tatsächlich gemessenen Werte. Die eigene Prognose wird nur dort gezeigt, wo sie die Quelle über mindestens 10 Tage um mindestens 0,1 °C übertroffen hat; überall sonst zeigt die Seite die Quelle und weist darauf hin. Jeder Wert wird mit der Differenz zwischen beiden und einem 80-%-Bereich ausgewiesen.

## Die besten Tage zum Laufen

Jeder der kommenden Tage erhält für einen Lauf eine Bewertung von 0 bis 100, berechnet aus Regen, Wind, Wärme und Luftfeuchtigkeit seiner zwei besten Stunden, wahlweise am Morgen, am Mittag, am Abend oder zu beliebiger Zeit. Die Seite nennt die besten Tage und begründet die Wahl.

## Live über Kos

Das Hauptfeld zeigt die Insel selbst: Windpartikel bewegen sich in Richtung und Geschwindigkeit des Windes der jeweiligen Stunde, der Regen fällt entsprechend seiner Millimeter, und das Land nimmt die Farbe der Temperatur an. Eine Zeitachse reicht von vier Wochen zurück bis sieben Tage voraus. Die gesamte Seite liegt auf einer Wasserfläche, die ohne Bibliothek in WebGL gezeichnet wird und dem Regen und Wind des Moments folgt.

## Bewusst klein gehalten

Es handelt sich um eine statische Website ohne Backend und ohne API-Schlüssel: Der Browser fragt Open-Meteo direkt ab. Die Logik besteht aus einfachem, getestetem Code, die Entscheide sind im Repository dokumentiert, und die Seite funktioniert vom Smartphone bis zum Laptop und berücksichtigt die Einstellung für reduzierte Bewegung.
