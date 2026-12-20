# Kochbuch

Server für die Kochbuch-App. Spricht nur HTTPS auf Port 8090.

## Erster Start

1. Unter „Konfiguration“ `admin_user` und `admin_password` (mindestens 12 Zeichen) eintragen, speichern, starten.
2. Im Protokoll stehen „Admin aus den Optionen angelegt“ und „Kochbuch-Server gestartet (HTTPS)“ mit `fingerprint=…`.
3. Das Passwort in der Konfiguration wieder leeren und speichern.

## App koppeln

In der App oben rechts auf das Konto-Symbol, als Server `https://homeassistant.local:8090` (oder die IP von Home Assistant) eintragen und anmelden. Die App zeigt einmalig einen Fingerabdruck: Nur bestätigen, wenn er genau mit `fingerprint=…` im Protokoll übereinstimmt. Weitere Geräte vergleichen mit dem Fingerabdruck, den eine bereits gekoppelte App unter Konto zeigt.

## Rezepterkennung mit Claude (optional)

Für alte Handschrift liest Claude deutlich besser als die Erkennung auf dem Handy.
Einen API-Schlüssel unter console.anthropic.com anlegen und in der Option
`anthropic_api_key` eintragen, dann die Erweiterung neu starten.
In der App erscheint beim Bearbeiten eines gescannten Rezepts der Knopf „Mit Claude“.
Nur auf diesen Knopfdruck gehen die Fotos des Rezepts an die Claude-API;
die Kosten liegen bei wenigen Cent pro Seite.
Der Server zählt die Kosten mit und lehnt ab, sobald das Monatsbudget erreicht ist
(voreingestellt 50 USD; in der App unter Konto → Verwaltung änderbar, 0 schaltet Claude ab).
Zusätzlich kann im Workspace des Schlüssels in der Claude Console ein Ausgabenlimit gesetzt werden.

## Notfall

Passwort vergessen oder Admin gesperrt: `admin_user`, neues `admin_password` und `reset_password: true` eintragen, neu starten, danach `reset_password` ausschalten und das Passwort leeren.

## Daten und Sicherung

Datenbank, Bilder und der TLS-Schlüssel liegen im Datenordner der Erweiterung und sind in den Home-Assistant-Backups enthalten. Während eines Backups hält die Erweiterung kurz an. Entsteht ein neues Zertifikat (z. B. nach dem Löschen der Daten), warnt die App beim nächsten Kontakt; dann neu koppeln.

## Zugriff von unterwegs

Möglich über eine Portweiterleitung im Router (TCP 8090 auf die Adresse von Home Assistant) und einen
DynDNS-Namen. Der Server bremst Passwort-Raten (wachsende Sperre nach 5 Fehlversuchen) und begrenzt
gleichzeitige Anmeldungen und Erkennungen. Für jedes Konto ein eigenes, langes Passwort verwenden.
In der App dieselbe Adresse wie unterwegs eintragen; die Kopplung bleibt gültig, weil sie am Zertifikat hängt.
