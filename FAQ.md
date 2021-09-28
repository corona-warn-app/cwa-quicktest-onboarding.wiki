# FAQ Integration Schnelltests unter Aufsicht in die Corona-Warn-App

- [Allgemeine Fragen zur Integration](#allgemeine-fragen-zur-integration)
    * [Welche Test sind laut TestV erstattungsfähig?](#welche-test-sind-laut-testv-erstattungsfähig)
    * [Was ist die Common RAT List der EU?](#was-ist-die-common-rat-list-der-eu)
    * [Welche Voraussetzungen sind zu erfüllen, um an die Corona-Warn-App angebunden zu werden?](#welche-voraussetzungen-sind-zu-erfüllen-um-an-die-corona-warn-app-angebunden-zu-werden)
    * [Ab wann können Ergebnisse aus den Schnelltestzentren in die Corona-Warn-App übertragen werden?](#ab-wann-können-ergebnisse-aus-den-schnelltestzentren-in-die-corona-warn-app-übertragen-werden)
    * [Welche Schnelltestergebnisse werden die Corona-Warn-App übertragen?](#welche-schnelltestergebnisse-werden-die-corona-warn-app-übertragen)
    * [Wo finde ich Kommunikationsmaterialien wie z.B. Logos, die ich verwenden kann?](#wo-finde-ich-kommunikationsmaterialien-wie-zb-logos-die-ich-verwenden-kann)
    * [Fallen für die Betreiber Kosten für die Anbindung an die Corona-Warn-App an?](#fallen-für-die-betreiber-kosten-für-die-anbindung-an-die-corona-warn-app-an)
    * [Können auch Labore für PCR-Tests angebunden werden?](#können-auch-labore-für-pcr-tests-angebunden-werden)
- [CWA Schnelltestportal](#cwa-schnelltestportal)
    * [Welche IT-Ausstattung ist vor Ort zur Anbindung an die Corona-Warn-App erforderlich?](#welche-it-ausstattung-ist-vor-ort-zur-anbindung-an-die-corona-warn-app-erforderlich)
    * [CWA Schnelltestportal: Was passiert mit Probanden, die keine Corona-Warn-App nutzen?](#cwa-schnelltestportal-was-passiert-mit-probanden-die-keine-corona-warn-app-nutzen)
    * [Wie wird im Corona-Schnelltestzentrum die Identität des Getesteten nachgewiesen?](#wie-wird-im-corona-schnelltestzentrum-die-identität-des-getesteten-nachgewiesen)
    * [Welche Datenschutzhinweise müssen dem Getesteten bei der Nutzung des CWA Schnelltestportals ausgehändigt werden?](#welche-datenschutzhinweise-müssen-dem-getesteten-bei-der-nutzung-des-cwa-schnelltestportals-ausgehändigt-werden)
    * [Was kann ich tun, wenn ich das Passwort neu gesetzt, aber keine E-Mail erhalten habe?](#was-kann-ich-tun-wenn-ich-das-passwort-neu-gesetzt-aber-keine-e-mail-erhalten-habe)
- [CWA Teststellensuche](#cwa-teststellensuche)
    * [Wie kann ich meine Teststellen in der Teststellensuche listen lassen?](#wie-kann-ich-meine-teststellen-in-der-teststellensuche-listen-lassen)
    * [Sonderzeichen werden nicht korrekt dargestellt](#sonderzeichen-werden-nicht-korrekt-dargestellt)
    * [Ich bekomme den Fehler, dass meine URL nicht korrekt ist](#ich-bekomme-den-fehler-dass-meine-url-nicht-korrekt-ist)
    * [Mein Eintritts- oder Austrittsdatum wird nicht erkennt](#mein-eintritts--oder-austrittsdatum-wird-nicht-erkennt)
    * [Können einzelne Teststellen direkt im Self-Service Portal bearbeitet werden?](#knnen-einzelne-teststellen-direkt-im-self-service-portal-bearbeitet-werden)
    * [Gibt es eine API?](#gibt-es-eine-api)
- [Technische Fragen](#technische-fragen)
  - [Allgemein](#allgemein)
    * [Welche Schnittstellen sind seitens der Software-Betreiber zu implementieren?](#welche-schnittstellen-sind-seitens-der-software-betreiber-zu-implementieren)
    * [Welche Daten müssen über die Schnittstellen übertragen werden?](#welche-daten-müssen-über-die-schnittstellen-übertragen-werden)
    * [Wie ist die Backend API aufgebaut?](#wie-ist-die-backend-api-aufgebaut)
    * [Wie erfolgt der Zugang zu der Backend API und wie kommen wir an die Zugangsdaten?](#wie-erfolgt-der-zugang-zu-der-backend-api-und-wie-kommen-wir-an-die-zugangsdaten)
    * [Gibt es eine Testumgebung, um die Backend-Schnittstelle zu testen?](#gibt-es-eine-testumgebung-um-die-backend-schnittstelle-zu-testen)
    * [Gibt es für evtl. Rückfragen zur Schnittstelle einen technischen Ansprechpartner?](#gibt-es-für-evtl-rückfragen-zur-schnittstelle-einen-technischen-ansprechpartner)
    * [Wie lauten die korrekten Base-URLs des Test-Result-Servers und des DCC-Servers?](#wie-lauten-die-korrekten-base-urls-des-test-result-servers-und-des-dcc-servers)
  - [Digital COVID Certificates](#digital-covid-certificates)
    * [Welche Authentifizierung erfordert der DCC-Server?](#welche-authentifizierung-erfordert-der-dcc-server)
    * [Wie kann ich ausgestellte Zertifikate verifizieren?](#wie-kann-ich-ausgestellte-zertifikate-verifizieren)
  - [Während der Testphase](#während-der-testphase)
    * [Warum führt ein App-Link nicht zur CWA, sondern zum Browser / App-Store / Google Play](#warum-führt-ein-app-link-nicht-zur-cwa-sondern-zum-browser--app-store--google-play)
    * [Wohin wende ich mich bei weiteren technischen Problemen während der Testphase?](#wohin-wende-ich-mich-bei-weiteren-technischen-problemen-während-der-testphase)

## Allgemeine Fragen zur Integration 

### Welche Test sind laut TestV erstattungsfähig?

Antigen-Schnelltests die in der [Martkübersicht des BfArM](https://antigentest.bfarm.de/ords/f?p=110:100:12561716695722:::::&tz=2:00) verzeichnet sind, die über die TestV abrechenbar. Nicht alle diese Tests sind in der Common RAT List der EU enthalten. Es muss also im Detail geprüft werden, welche Antigen Schnelltest laut TestV abrechenbar sind und zudem auf der Common RAT List enthalten sind. Nur diese können sowohl abgerechnet, als auch für das EU weit gültige DCC verwendet werden.

### Was ist die Common RAT List der EU?

Die [Common RAT List](https://ec.europa.eu/health/sites/default/files/preparedness_response/docs/covid-19_rat_common-list_en.pdf)der EU ist die Grundlage für das EU DCC und unterscheidet sich von der Marktübersicht des BfArM. Nicht alle auf der Common RAT List gelisteten Tests sind somit erstattungsfähig. Sie können die aktuelle Version der RAT Liste programmatisch abrufen. [Weitere Informationen.](https://github.com/corona-warn-app/cwa-quicktest-onboarding/wiki/Nutzung-des-RAT-List-Distribution-Services)

### Welche Voraussetzungen sind zu erfüllen, um an die Corona-Warn-App angebunden zu werden? 

Um an die Corona-Warn-App angebunden zu werden, muss Ihr Schnelltestzentrum folgende Voraussetzungen erfüllen 

* Registrierung des Testzentrums beim zuständigen Gesundheitsamt und Erfüllung der dort geltenden Voraussetzungen für den Betrieb eines Testzentrums 

* Durchführung von Schnelltests unter Aufsicht:  Der Abstrich und die Auswertung müssen gemäß den Regeln des zuständigen Gesundheitsamts geschulten Mitarbeiter des Testzentrums durchgeführt werden. Selbsttests unter Aufsicht können noch aktuellem Stand nicht in die Corona-Warn-App übernommen werden.  

* Unterzeichnung des Anbindungs-Vertrags mit der T-Systems. Der Vertrag wird dem Betreiber des Testzentrum im Vorfeld zur Prüfung und Unterschrift zugesendet. 

* Für die Anbindung von Software-Anbietern, die keine eigenen Testzentren betreiben, gilt, dass sie sicherstellen müssen, dass die von Ihnen angebunden Testzentren, die vorher beschriebenen Voraussetzungen erfüllen. 

### Ab wann können Ergebnisse aus den Schnelltestzentren in die Corona-Warn-App übertragen werden? 

Die Ergebnisse können von den angeschlossenen Testzentren voraussichtlich ab Ende April übertragen werden. Dann wird das entsprechende Update der Corona-Warn-App in den App-Stores von Android und Apple zur Verfügung stehen.  

### Welche Schnelltestergebnisse werden die Corona-Warn-App übertragen?	 
In die Corona-Warn-App sollen sowohl positive als auch negative Ergebnisse von Schnelltests übertragen werden. Positive Ergebnisse sollen eine noch schnellere Warnung und Unterbrechung von Kontaktketten ermöglichen. Negative Testergebnisse sollen auf Wunsch auch personalisiert (Name, Vorname, Geburtsdatum) und Testdatum in der App zur Verfügung gestellt werden.  
Auch ungültige Testergebnisse werden an die Corona-Warn-App übertragen. 

### Wo finde ich Kommunikationsmaterialien wie z.B. Logos, die ich verwenden kann?  

Finden Sie im [Baukasten der Unterstützer (Logos, Kampagnenkoffer, Infografiken)](https://styleguide.bundesregierung.de/sg-de/basiselemente/programmmarken/corona-warn-app-baukasten/corona-warn-app-der-baukasten-fuer-unterstuetzerinnen-und-unterstuetzer-1756534) 

### Fallen für die Betreiber Kosten für die Anbindung an die Corona-Warn-App an?

Für die Anbindung an die Corona-Warn-App über das CWA Schnelltestportal oder Schnittstelle für Partner entstehen keine Kosten. Die Beschaffung der erforderlichen IT-Ausstattung (Endgeräte, Drucker etc.) liegt in der Verantwortung der Teststellen-Betreiber und dafür entstehende Kosten werden nicht  übernommen. 

### Können auch Labore für PCR-Tests angebunden werden?

Labore, die an Laborinformationssystem (LIS) bereits angebunden sind, können ihre PCR-Tests als DCCs an CWA übertragen. Bitte melden Sie sich dafür bei unserem Partner _BS software development GmbH_  unter cwa-update-rollout@bs-sd.de


## CWA Schnelltestportal 

### Welche IT-Ausstattung ist vor Ort zur Anbindung an die Corona-Warn-App erforderlich? 

Für die Nutzung des Schnelltestportals sind je nach Testaufkommen eine oder mehrere PC, Notebook, Tablets oder Smartphones mit Internetzugang vor Ort erforderlich. 

### CWA Schnelltestportal: Was passiert mit Probanden, die keine Corona-Warn-App nutzen? 

Auch Schnelltests mit Probanden, die die Corona-Warn-App nicht nutzen, können über das CWA Schnelltestportal abgewickelt werden. In diesem Fall kann ein Testnachweis ausgedruckt und dem Probanden ausgehändigt werden. In einer späteren Version ist auch der Versand des Testnachweises per E-Mail vorgesehen. 

### Wie wird im Corona-Schnelltestzentrum die Identität des Getesteten nachgewiesen?

Grundsätzlich sollte der Personalausweis des Probanden zum Nachweis der Identität herangezogen werden. Vorübergehend kann auch der Führerschein als Identitätsnachweis verwendet werden. Sollte es in Zukunft eine Erweiterung der Funktionalität geben, die es erlaubt ein _Digital Green Certificate_ (DGC) in der Corona-Warn-App anzuzeigen, dann ist nur noch ein Personalausweis als eindeutiger Identifikationsnachweis erlaubt.

### Welche Datenschutzhinweise müssen dem Getesteten bei der Nutzung des CWA Schnelltestportals ausgehändigt werden?

Grundsätzlich gibt es zwei Datenschutzhinweise für die Testzentren, die sich mit dem CWA Schnelltestportal an die Corona-Warn-App anbinden: 
1. Datenschutzhinweis zur Verarbeitung der dort erfassten Daten in der Teststelle (muss immer ausgehändigt werden)
2. Datenschutzhinweis zur Übermittlung der Daten an die Corona-Warn-App (wird nur ausgehändigt, wenn der Getestete der Übermittlung seines Testergebnisses an die Corona-Warn-App zustimmt)

Die Datenschutzhinweise werden dem Testzentrum mit den Vertragsunterlagen zur Verfügung gestellt. Diese sind dann im Testzentrum vor Ort dem Probanden in ausgedruckter Form auszuhändigen.

### Was kann ich tun, wenn ich das Passwort neu gesetzt, aber keine E-Mail erhalten habe?

Sie geben Ihre E-Mail-Adresse ein, klicken auf "Passwort neu setzen" und es kommt keine E-Mail im Postfach an.
Dies kann verschiedene Ursachen haben:

1. Wenn Sie bei der initialen Registrierung mehrere E-Mail-Adressen angegeben haben, ist es beim Anlegen eines Administrator-Accounts nur möglich ausschließlich eine E-Mail-Adresse zu nutzen. Bitte verifizieren Sie diese mit der Hotline +49 (620) 22 74 37 30. Nicht registrierte E-Mail-Adressen werden nicht berücksichtigt.
 
2. Wenn Sie nach der Verifizierung der richtigen E-Mail-Adresse keine E-Mail zum Zurücksetzen Ihres Passworts erhalten haben, schauen Sie bitte auch in Ihrem Spam- und Junk-Mail-Ordner nach.

Die E-Mail-Adresse wird von den folgenden Absendern versendet:
  
noreply@iam-cff4f7147260.schnelltestportal.de

noreply@iam.schnelltestportal.de

Sollte diese E-Mail tatsächlich in Ihrem Spam- oder Junk-Mail-Ordner gelandet sein, markieren Sie diese E-Mail bitte mit der rechten Maustaste als __vertraulich / kein Spam__.   

Sollte Ihre IT von einem zentralen Dienstleister administriert werden, bitten wir Sie Spamfilter, Firewalls und ggfs. Blacklisting zu überprüfen und sicherzustellen, dass E-Mails von den genannten Absendern nicht geblockt werden. Dies gilt auch, wenn es keinen MX-Eintrag für die Dömane gibt und die E-Mail einen längeren (Hyper-)Link enthält. 

Sofern auch ein Whitelisting nicht zur Problemlösung führt, bitten wir Sie ein Ticket über die Hotline zu eröffnen.

### Weitere Fragen beantworten wir im Dokument „Häufig gestellte Fragen – FAQs“
[Hier](https://github.com/corona-warn-app/cwa-quicktest-onboarding/raw/master/docs/FAQs_CWA_Schnelltestportal.pdf) haben wir für Sie alle Fragen beantwortet, welche in den letzten Wochen innerhalb der Informationsveranstaltungen und über die Hotline an uns herangetragen wurden.

## CWA Teststellensuche
### Wie kann ich meine Teststellen in der Teststellensuche listen lassen?
Die Pflege der Daten erfolgt durch die Partner selbst. 
Bitte registrieren Sie sich per E-Mail mit dem Betreff "_MAP REQUEST &lt;Ihr Text&gt;_" am Postfach: [cwa-schnelltest-onboarding@t-systems.com](mailto:cwa-schnelltest-onboarding@t-systems.com)


### Sonderzeichen werden nicht korrekt dargestellt.
Stellen Sie sicher, dass Sie die CSV als UTF-8 CSV Datei gespeichert haben. 
Die Bezeichnung in Excel für Windows ist `CSV UTF-8 (durch Trennzeichen getrennt) (*.csv)`.

### Ich bekomme den Fehler, dass meine URL nicht korrekt ist.
Stellen Sie sicher, dass die URL mit **http://** oder **https://** beginnt.

### Mein Eintritts- oder Austrittsdatum wird nicht erkannt.
Stellen Sie sicher, dass das Datum im Format `19.07.2021` vorliegt.

### Können einzelne Teststellen direkt im Self-Service Portal bearbeitet werden?
Das ist aktuell nicht möglich, wird jedoch in Kürze möglich sein.

### Gibt es eine API?
Eine API, um die Schnelltestsuche in bestehende Systeme zu integrieren, wird in Kürze veröffentlicht.


## Technische Fragen

## Allgemein

### Welche Schnittstellen sind seitens der Software-Betreiber zu implementieren? 

Zwei Schnittstellen sollen implementiert werden:
* Erzeugung von QR-Codes in Ihrer App
* Aktualisierung der Testergebnisse

### Welche Daten müssen über die Schnittstellen übertragen werden? 

Mit dem in Ihrer App erzeugten QR-Code werden persönliche Daten, der Testzeitpunkt sowie die Test-ID an die CWA-App übertragen. Diese Daten gelangen in die CWA-App nicht übers Netzwerk, sondern durch Einscannen des QR-Codes.
Sobald ein Schnelltestergebnis vorliegt, kann dieser an den Test-Result-Server übertragen werden. Zur Identifizierung eines Testergebnisses wird ausschließlich ein Hashwert aus dem QR-Code und keine persönlichen Daten mitgespeichert.

### Wie ist die Backend API aufgebaut? 

Eine formelle Schnittstellenbeschreibung gemäß der Open API-Spezifikation können Sie der folgenden Adresse entnehmen:

[quicktest-openapi.json](https://github.com/corona-warn-app/cwa-quicktest-onboarding/blob/master/api/quicktest-openapi.json)

### Wie erfolgt der Zugang zu der Backend API und wie kommen wir an die Zugangsdaten?

Eine Anleitung dazu finden Sie auf dieser Seite:

[Beantragung Zugang](Anbindung-der-Partnersysteme#beantragung-zugang)

### Gibt es eine Testumgebung, um die Backend-Schnittstelle zu testen? 

Bevor Ihr System an die produktive Umgebung der CWA-App angeschlossen wird, können Sie die Anbindung in einer Integrationsumgebung testen. Dazu bekommen Sie alle notwendigen Zugangsdaten nach Vertragsabschluss.

### Gibt es für evtl. Rückfragen zur Schnittstelle einen technischen Ansprechpartner? 

Nutzen Sie dafür die E-Mail-Adresse cwa-schnelltest-onboarding@t-systems.com

### Wie lauten die korrekten Base-URLs des Test-Result-Servers und des DCC-Servers? 

[Base-URL des Test-Result-Servers]

Die WRU (Wirk-Referenz-Umgebung) Variante für den Test-Result-Server lautet https://quicktest-result-cff4f7147260.coronawarn.app 

Nach Qualifizierung ihrer Anbindung und Freigabe steht Ihnen dann https://quicktest-result.coronawarn.app für den Produktivbetrieb zur Verfügung. 

[Base-URL des DCC-Servers]

Die WRU-Variante für den DCC-Service lautet: https://dcc-proxy-cff4f7147260.coronawarn.app

Nach Qualifizierung ihrer Anbindung und Freigabe steht Ihnen dann https://dcc-proxy.coronawarn.app für den Produktivbetrieb zur Verfügung.

Bitte nutzen Sie für den Verbindungsaufbau jeweils das Zertifikat, das für die jeweilige Umgebung (WRU oder Produktion) vorgesehen ist.  
Die Nutzung eines Zertifikats für die falsche Umgebung kann u.U. zu einer Sperrung des Zertifikats führen.

Erst nach Abnahme der einfachen Anbindung ohne DCC, kann ein Antrag auf Freischaltung für die Anbindung mit DCC und damit für den Zugriff auf die DCC-Proxy-Server erfolgen. 

## Digital COVID Certificates

### Welche Authentifizierung erfordert der DCC-Server? 

Für den Zugriff auf DCC-Server benutzen Sie das gleiche Clientzertifikat, mit dem Sie auf den Testergebnis-Server zugreifen. Nachdem Ihre Vertragsunterlagen für die Nutzung von Digital COVID Certificates bearbeitet wurden, wird Ihr Zugang zum DCC-Server freigeschaltet.

### Wie kann ich ausgestellte Zertifikate verifizieren?

Hinweise zu den verfügbaren Verifizierungs-Apps für Android und iOS finden sie [hier](https://github.com/corona-warn-app/cwa-quicktest-onboarding/wiki/Anbindung-an-CWA-mit-Verwendung-von-DCCs#verifizierung-der-ausgestellten-zertifikate).  

## Während der Testphase

### Warum kann ich einen QR-Code nicht mehrmals scannen?

Nachdem ein QR-Code in der CWA registriert wurde, kann dieser Code nicht noch ein mal eingescannt werden, wenn der Schnelltest z.B. aus Versehen gelöscht wurde.
Wir planen die CWA so zu erweitern, dass ein QR-code in der gleichen Instanz der CWA mehrmals eingescannt werden kann.

### Warum führt ein App-Link nicht zur CWA, sondern zum Browser / App-Store / Google Play

Wenn Sie neben der Übertragung per QR-Code auch ein App-Link nutzen, kann es vorkommen, dass der Proband beim Klick auf einen App-Link nicht zur CWA kommt, sondern auf die Seite https://s.coronawarn.app oder zum App-Store bzw. Google Play.
Der Grund für diese Weiterleitung ist eine Sicherheits-relevante Einstellung bei einigen mobilen Webbrowser.
Die Einstellung heißt in Firefox _Links in Apps öffnen_ oder im Samsung-Webbrowser _Links in anderen Apps öffnen_.

![](https://raw.githubusercontent.com/corona-warn-app/cwa-quicktest-onboarding/master/docs/images/faq_browser_setting.png)

In Firefox ist die Einstellung Standard-mäßig deaktiviert, was dazu führt, dass ein CWA-Link im Browser statt in der CWA geöffnet wird.
Es gibt mehrere möglich Lösungen für das Problem, die Sie den Probanden empfehlen können: 

- Benutzen Sie Google Chrome
- Aktivieren Sie die Einstellung _Links in Apps öffnen_
- Benutzen Sie langen Druck auf CWA-Link und wählen Sie in dem danach erscheinenden Pop-Up-Menü _Corona-Warn-App_ oder _Link in externer App öffnen_

![](https://raw.githubusercontent.com/corona-warn-app/cwa-quicktest-onboarding/master/docs/images/faq_open_link.png)

### Wohin wende ich mich bei weiteren technischen Problemen während der Testphase? 

Nutzen Sie dafür die E-Mail-Adresse cwa-schnelltest-onboarding@t-systems.com
