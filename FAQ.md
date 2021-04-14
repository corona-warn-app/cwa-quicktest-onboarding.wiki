# Technische Fragen zur Integration 

## Welche Schnittstellen sind seitens der Software-Betreiber zu implementieren? 

Zwei Schnittstellen sollen implementiert werden:
* Erzeugung von QR-Codes in Ihrer App
* Aktualisierung der Testergebnisse

## Welche Daten müssen über die Schnittstellen übertragen werden? 

Mit dem in Ihrer App erzeugten QR-Code werden persönliche Daten, der Testzeitpunkt sowie die Test-ID an die CWA-App übertragen. Diese Daten gelangen in die CWA-App nicht übers Netzwerk, sondern durch Einscannen des QR-Codes.
Sobald ein Schnelltestergebnis vorliegt, kann dieser an den Test-Result-Server übertragen werden. Zur Identifizierung eines Testergebnisses wird ausschließlich ein Hashwert aus dem QR-Code und keine persönlichen Daten mitgespeichert.

## Wie ist die Backend API aufgebaut? 

Eine formelle Schnittstellenbeschreibung gemäß der Open API-Spezifikation können Sie der folgenden Adresse entnehmen:
[URL zu quicktest-openapi.json in Wiki]

## Wie erfolgt der Zugang zu der Backend API und wie kommen wir an die Zugangsdaten?

Eine Anleitung dazu finden Sie auf dieser Seite.
[URL zu Wiki]

## Wie ist der QR-Code aufgebaut und wird die CWA GUID erzeugt?

Eine Anleitung dazu finden Sie auf dieser Seite.
[URL zu Wiki]

## Gibt es eine Testumgebung, um die Backend-Schnittstelle zu testen? 

Bevor Ihr System an die produktive Umgebung der CWA-App angeschlossen wird, können Sie die Anbindung in einer Integrationsumgebung testen. Dazu bekommen Sie alle notwendigen Zugangsdaten nach Vertragsabschluss.

## Wie erfolgt ein Ende zu Ende Test mit der App vor dem 26.04.2021? 

[TODO]

## Gibt es für evtl. Rückfragen zur Schnittstelle einen technischen Ansprechpartner? 

Nutzen Sie dafür die E-Mail-Adresse [cwa-schnelltest-onboarding@t-systems.com](mailto: cwa-schnelltest-onboarding@t-systems.com)

## Wohin wende ich mich bei technischen Problemen während der Testphase? 

Nutzen Sie dafür die E-Mail-Adresse [cwa-schnelltest-onboarding@t-systems.com](mailto: cwa-schnelltest-onboarding@t-systems.com)

## Wohin wende ich mich bei technischen Problemen nach Go Live? 

[TODO]
