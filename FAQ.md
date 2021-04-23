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

[quicktest-openapi.json](https://github.com/corona-warn-app/cwa-quicktest-onboarding/blob/master/api/quicktest-openapi.json)

## Wie erfolgt der Zugang zu der Backend API und wie kommen wir an die Zugangsdaten?

Eine Anleitung dazu finden Sie auf dieser Seite:

[Beantragung Zugang](Anbindung-der-Partnersysteme#beantragung-zugang)

## Wie ist der QR-Code aufgebaut und wird die CWA GUID erzeugt?

Eine Anleitung dazu finden Sie auf dieser Seite:

[Erstellung von QR-Codes für Corona-Warn-App](Anbindung-der-Partnersysteme#erstellung-von-qr-codes-für-corona-warn-app)

## Gibt es eine Testumgebung, um die Backend-Schnittstelle zu testen? 

Bevor Ihr System an die produktive Umgebung der CWA-App angeschlossen wird, können Sie die Anbindung in einer Integrationsumgebung testen. Dazu bekommen Sie alle notwendigen Zugangsdaten nach Vertragsabschluss.

## Gibt es für evtl. Rückfragen zur Schnittstelle einen technischen Ansprechpartner? 

Nutzen Sie dafür die E-Mail-Adresse cwa-schnelltest-onboarding@t-systems.com

## Wohin wende ich mich bei technischen Problemen während der Testphase? 

Nutzen Sie dafür die E-Mail-Adresse cwa-schnelltest-onboarding@t-systems.com
