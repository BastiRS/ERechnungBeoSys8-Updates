# E-Rechnung für BeoSys8 – Updates

Hier werden die offiziellen Arbeitsplatzinstaller und signierten Update-Informationen für **E-Rechnung für BeoSys8** veröffentlicht.

[Aktuelle Version herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/latest)

Ab Version 0.5.1 prüft das Programm im Hintergrund auf Updates. Eine manuelle Prüfung finden Sie unter **Hilfe → Nach Updates suchen**. Download und Installation erfolgen nach Bestätigung. Einstellungen, Lizenz und Rechnungsdaten bleiben im Benutzerprofil.

Die Update-Informationen sind digital signiert. Das Programm prüft zusätzlich Dateigröße und SHA-256 der Installationsdatei, bevor es nach Bestätigung den Installer startet. Das ist von einer Windows-Codesignatur zu unterscheiden.

Der Quellcode bleibt privat und ist hier nicht enthalten. Die Nutzung der Software erfordert eine gültige Lizenz; die Veröffentlichung der Installer ist keine Open-Source-Freigabe.

Dieses Repository enthält keine betrieblichen Einstellungen, Zugangsdaten, persönlichen Lizenzen oder Rechnungen.

## Aktuelle Version 1.1.9

[Installer 1.1.9 herunterladen](https://github.com/BastiRS/ERechnungBeoSys8-Updates/releases/download/v1.1.9/ERechnungBeoSys8-1.1.9-20261214-win-x64-Setup.exe)

Das Programm, der Einrichtungsassistent und die Arbeitsplatzdiagnose verwenden jetzt die systemweit installierte .NET 10 Desktop Runtime (x64). Damit lässt sich das Programm auch dann starten, wenn im Benutzerkonto ein anderer .NET-Pfad hinterlegt ist.

Falls das Programm beim Start nach .NET fragt, laden Sie den Installer direkt herunter. Starten Sie ihn mit dem Windows-Konto der bisherigen Installation und klicken Sie auf „Aktualisieren“. Einstellungen und Lizenz bleiben erhalten. Nur wenn die Laufzeit fehlt, kann Windows für deren Installation eine Administratorfreigabe anfordern.

## Anleitungen

- [Benutzerhandbuch](docs/Benutzerhandbuch.pdf) · Starthilfe bei einer .NET-Meldung auf Seite 36
- [Installationsanleitung](docs/Installationsanleitung.pdf) · Fehlerhilfe auf Seite 15 und Aktualisierung auf Seite 16
