# bimetrics

Finde in Claude heraus, welche Belege dir noch fehlen und was du vor dem DATEV-Export prüfen solltest. Das Plugin nutzt deine Daten aus [bimetrics](https://bimetrics.de/mcp). Für beide Abläufe genügt Lesezugriff.

## Fehlende Belege finden

> Welche Belege fehlen mir für September 2026? Schau auch im Belegpostfach nach.

> Welche gebuchten Bankumsätze im September 2026 sind noch ohne Zuordnung? Zeig mir, wo mehrere Belege infrage kommen.

Claude vergleicht gebuchte Bankumsätze ohne Zuordnung mit vorhandenen Belegen und Postfacheingängen. Du siehst, welche Treffer plausibel sind, wo mehrere Belege infrage kommen und wofür noch ein Nachweis fehlt. Eine Teilzahlung bleibt als solche erkennbar.

## Den Monat vor dem DATEV-Export prüfen

> Was muss ich für September 2026 vor dem DATEV-Export noch klären?

Claude prüft Buchungsfehler, offene Zuordnungen und fehlende Angaben. Die Übersicht trennt den gewählten Monat von allgemeinen Aufgaben und zeigt, wo Informationen fehlen. Sie ersetzt keine steuerliche Prüfung.

## Verbinden

Du brauchst einen bimetrics-Zugang mit MCP-Berechtigung. Verbinde bimetrics in Claude und wähle deine Firma. Für diese beiden Aufgaben kannst du den Änderungszugriff ausgeschaltet lassen. Mit einer weitergehenden Freigabe bietet der Connector weitere Funktionen. Die beiden Abläufe selbst importieren keine Anhänge, ändern keine Buchungen und starten keinen Export.

## Daten und Hilfe

Claude erhält über den freigegebenen Connector die für deine Frage abgerufenen Informationen. Dazu können Namen, Bankumsätze, Belegdaten und Angaben zu E-Mails gehören. Die Skills haben keinen eigenen Speicher und senden keine Daten an weitere Dienste. bimetrics protokolliert Abrufe mit Zeit, Funktion, Ergebnis und internen Kennungen. Diese Abrufprotokolle werden in der Anwendungsdatenbank nach 30 Tagen gelöscht. Für die Freigabe und weitere Protokolle gelten die Fristen in den [Datenschutzhinweisen, Abschnitt 4a](https://bimetrics.de/datenschutz#mcp).

Fehlt deine Firma, prüfe die Verbindung in Claude und die Freigabe in den MCP-Einstellungen von bimetrics. Fehlen einzelne Ergebnisse, prüfe den Zeitraum und deine Leserechte für die betreffende Firma.

[Hilfe](https://bimetrics.de/hilfe) · [MCP-Dokumentation](https://developer.bimetrics.de/mcp) · [Support und Sicherheitsmeldungen](mailto:support@bimetrics.de)
