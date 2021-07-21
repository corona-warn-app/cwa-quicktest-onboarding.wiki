- [**Einführung**](#einführung)
- [**Self-Service Portal**](#self-service-portal)
  * [Registrierung](#registrierung)
  * [Importieren von Teststellen](#importieren-von-teststellen)
    * [Vorbereiten der Daten](#vorbereiten-der-daten)
    * [Importieren der Daten](#importieren-der-daten)
  
# Einführung

# Self-Service Portal
Das Self-Service Portal ermöglicht es Testanbietern, ihre Teststationen zu in der CWA-Schnellteststellensuche
zu veröffentlichen und deren Daten zu pflegen. 

Für eventuell aufkommente Fragen, schauen sie bitte im [FAQ](FAQ) nach.

## Registrierung
Die Pflege der Daten erfolgt durch die Partner selbst.
Bitte registrieren Sie sich per E-Mail mit dem Betreff "_MAP REQUEST &lt;Ihr Text&gt;_" am Postfach: [cwa-schnelltest-onboarding@t-systems.com](mailto:cwa-schnelltest-onboarding@t-systems.com)

## Importieren von Teststellen
### Vorbereiten der Daten
Um Teststellen in das System zu importieren, müssen diese als CSV Datei vorliegen.
Eine Microsoft Excel Vorlage kann im Self-Service Portal heruntergeladen werden.

Hinweise zum Ausfüllen der Vorlage:
- `Partner ID`: Diese Spalte wird aktuell nicht verwendet und kann daher leer gelassen werden (die Spalte darf jedoch nicht gelöscht werden).
- `Nr.` Diese Spalte wird verwendet, um beim Import bereits existierende Teststellen zu aktualisieren.
  Ist kein Wert eingetragen, wird die Teststelle beim Import jedes mal neu angelegt, 
  es muss also der Haken gesetzt werden, dass die Teststellen vor dem Import gelöscht werden sollen.
- `Eintrittsdatum` und `Austrittsdatum`: Diese Felder können Sie setzen, wenn die Teststelle nur nach dem Eintrittsdatum und/oder vor dem Austrittsdatum gefunden werden soll.
- `Ladungsfähige Anschrift`: Dies ist die Anschrift der Teststelle, nicht des Betreibers.
- `Öffnungszeiten`: Geben Sie die Öffnungszeiten idealerweise in folgenden Formen an
  * Mo-Fr: 07:00-18:00
  * Mo-Fr: 07:00-12:00 & 13:00 - 18:00
  * Sa,So: 08:00-12:00
  * Mo,Di,Do: 08:00-14:00
  
  Einzelne Punkte trennen Sie bitte durch `|`, also z.B. `Mo-Fr: 08:00-16:00|Sa: 08:00-12:00`
- `E-Mail`: Geben Sie hier eine E-Mail Adresse an, an die Meldungen geschickt werden sollen, wenn ein Nutzer Fehler in den Daten meldet.
- `Terminbuchung`: Tragen Sie hier nur EINEN der vorgegebenen Werte (**erforderlich**, **möglich** oder **nicht notwendig**) an.

Nach dem Ausfüllen der Vorlage, muss diese lediglich als CSV Datei gespeichert werden. Gehen Sie dazu wie folgt vor (Microsoft Excel für Windows):
1. Klicken Sie auf `Datei` gefolgt von `Speichern unter`
1. Wählen Sie als Dateityp `CSV UTF-8 (durch Trennzeichen getrennt) (*.csv)` aus
1. Vergeben Sie einen Dateinamen und wählen einen Speicherort aus
1. Kicken Sie auf `Speichern`

### Importieren der Daten
Um die CSV Datei in das System zu importieren, gehen Sie auf https://map-admin.schnelltestportal.de/ und melden sich mit 
Ihren persönlichen Zugangsdaten an.

Unter dem Menüpunkt `Import` können Sie unter `Schitt 1` Ihre eben erstellte CSV Datei auswählen.
Sollten Sie die Datei ändern, nachdem diese hier ausgewählt wurde, ist es erforderlich, sie erneut auszuwählen.

Nachdem die zu importierende Datei ausgewählt wurde, können Sie unter `Schitt 2` auf `Upload` klicken.
In diesem Schritt werden die Daten lediglich einer ersten Prüfung unterzogen und auf mögliche Fehler überprüft.
Die Teststellen werden noch nicht in das System importiert. Ebenso werden bereits im System existierende Teststellen nicht geändert.

Als Ergebnis erhalten Sie eine Übersicht der erkannten Teststellen, sowie mögliche Fehler in den Daten.
Fehler werden in zwei Kategorien unterteilt:
* Fehler, welchen den Import verhindern
* Fehler, welche den Import nicht verhindern, aber zu unerwarteten Ergebnissen führen können

**Importverhinderne Fehler** müssen vor dem Ausführen des nächsten Schrittes korrigiert werden, andernfalls werden
die betroffenen Teststellen nicht in das System importiert. 
Den konkreten Fehler finden Sie am rechten Rand der Liste mit den Fehlerhaften Teststellen.

**Nicht importverhinderne Fehler** resultieren daraus, dass das System bestimmte Daten nicht interpretieren konnte.
In diesem Fall belegt das System die entsprechenden Werte mit Standardwerten, welche eventuell nicht dem gewünschten Resultat entsprechen.
Beispiele dafür können sein:
* Eintritts- oder Austrittsdatum im falschem Format (Das Format muss in der Form _23.07.2021_ sein)
* Unbekannte Terminbuchungsmöglichkeit (Zulässig sind nur _Erforderlich_, _Nicht erforderlich_, und _Möglich_)
* Unbekannte Testarten (Zulässig sind nur _Antigen_, _PCR_ und _Impfung_)

Auch diese Fehler werden Ihnen am rechten Rand der Entsprechenden Teststellen angezeigt.

Wurden alle Fehler korrigiert, können die Daten durch Klick auf `Import` unter `Schritt 3` in das System importiert werden.
Je nach Anzahl der importierten Teststellen, sind diese nach wenigen Minuten in der Schnellteststellensuche verfügbar.
