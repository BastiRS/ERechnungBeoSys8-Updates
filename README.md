# E-Rechnung für BeoSys8 – Updates

Hier werden die offiziellen Arbeitsplatzinstaller und signierten Update-Informationen für **E-Rechnung für BeoSys8** veröffentlicht.

[Aktuelle Version herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/latest)

Ab Version 0.5.1 prüft das Programm im Hintergrund auf Updates. Eine manuelle Prüfung finden Sie unter **Hilfe → Nach Updates suchen**. Download und Installation erfolgen nach Bestätigung. Einstellungen, Lizenz und Rechnungsdaten bleiben im Benutzerprofil.

Die Update-Informationen sind digital signiert. Das Programm prüft zusätzlich Dateigröße und SHA-256 der Installationsdatei, bevor es nach Bestätigung den Installer startet. Das ist von einer Windows-Codesignatur zu unterscheiden.

Der Quellcode bleibt privat und ist hier nicht enthalten. Die Nutzung der Software erfordert eine gültige Lizenz; die Veröffentlichung der Installer ist keine Open-Source-Freigabe.

Dieses Repository enthält keine betrieblichen Einstellungen, Zugangsdaten, persönlichen Lizenzen oder Rechnungen.

## Aktuelle Version 1.1.10

[Installer 1.1.10 herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/download/v1.1.10/ERechnungBeoSys8-1.1.10-20261216-win-x64-Setup.exe)

Bei Eingangsrechnungen erkennt das Programm den Einheitencode EA als Stück. Die Rechnungsmenge bleibt unverändert. Ist die Bezeichnung länger als 50 Zeichen, geben Sie in der Position einen BeoSys-Kurztext ein.

Enthält der Beleg nur eine Bestellposition ohne Bestellnummer, prüfen Sie den Wareneingang. Wenn keiner passt, können Sie „Ohne Wareneingang“ wählen. Bei einer Bestellnummer bleibt die Zuordnung erforderlich.

Für vollständig bezahlte Rechnungen öffnet sich die Buchungsvorschau. Prüfen Sie unter „Buchungsdetails“ den gezahlten Betrag und den Restbetrag von 0,00 €. Bestätigen Sie „Als bezahlt übernehmen“ nur, wenn die Zahlung tatsächlich erfolgt ist. Der Zahlungsausgang bleibt gesperrt. Teilzahlungen und unklare Beträge klären Sie direkt in BeoSys.

Öffnen Sie den Installer mit dem Windows-Konto der bisherigen Installation und klicken Sie auf **Aktualisieren**. Einstellungen und Lizenz bleiben erhalten.

## Anleitungen

- [Benutzerhandbuch](docs/Benutzerhandbuch.pdf) · Eingangsimport ab Seite 15, Stückzahl und Zahlung am Beispiel auf Seite 22
- [Installationsanleitung](docs/Installationsanleitung.pdf) · Bestehende Installation aktualisieren auf Seite 16
