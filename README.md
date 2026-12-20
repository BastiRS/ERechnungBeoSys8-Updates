# E-Rechnung für BeoSys8 – Updates

Hier werden die offiziellen Arbeitsplatzinstaller und signierten Update-Informationen für **E-Rechnung für BeoSys8** veröffentlicht.

[Aktuelle Version herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/latest)

Ab Version 0.5.1 prüft das Programm im Hintergrund auf Updates. Eine manuelle Prüfung finden Sie unter **Hilfe → Nach Updates suchen**. Download und Installation erfolgen nach Bestätigung. Einstellungen, Lizenz und Rechnungsdaten bleiben im Benutzerprofil.

Die Update-Informationen sind digital signiert. Das Programm prüft zusätzlich Dateigröße und SHA-256 der Installationsdatei, bevor es nach Bestätigung den Installer startet. Das ist von einer Windows-Codesignatur zu unterscheiden.

Der Quellcode bleibt privat und ist hier nicht enthalten. Die Nutzung der Software erfordert eine gültige Lizenz; die Veröffentlichung der Installer ist keine Open-Source-Freigabe.

Dieses Repository enthält keine betrieblichen Einstellungen, Zugangsdaten, persönlichen Lizenzen oder Rechnungen.

## Aktuelle Version 1.1.12

[Installer 1.1.12 herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/download/v1.1.12/ERechnungBeoSys8-1.1.12-20261220-win-x64-Setup.exe)

Beim Eingangsimport können Sie eine abweichende Schreibweise des Empfängers für die einzelne Rechnung bestätigen, wenn die Empfänger-USt-IdNr. fehlt. Vergleichen Sie dabei Name, Anschrift und Mandant. Eine abweichende Empfänger-USt-IdNr. sperrt die Buchung weiterhin.

Bei der Zuordnung zum Wareneingang zeigt die Anwendung abweichende Bestell- und Lieferangaben an. „Ohne Wareneingang“ ist nach Prüfung auch mit Bestellnummer möglich. Die offene Liefermenge bleibt dabei unverändert.

Unter „Kontierung“ können Sie lange Artikelnummern freier Positionen kürzen und unbekannten Einheitencodes eine gleichwertige BeoSys-Einheit zuordnen. Mengen werden nicht umgerechnet. Prüfen Sie unklare Skontoangaben unter „Zahlung und Buchungsdaten“.

Die Buchungsvorschau zeigt die bestätigten Abweichungen. Originalrechnung und Stammdaten bleiben unverändert.

Öffnen Sie den Installer mit dem Windows-Konto der bisherigen Installation und klicken Sie auf **Aktualisieren**. Einstellungen und Lizenz bleiben erhalten.

## Anleitungen

- [Benutzerhandbuch](docs/Benutzerhandbuch.pdf) · Eingangsimport ab Seite 15, Abweichungen ab Seite 19, E-Mail-Vorlagen ab Seite 37
- [Installationsanleitung](docs/Installationsanleitung.pdf) · Bestehende Installation aktualisieren auf Seite 16
