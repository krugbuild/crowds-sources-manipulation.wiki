# Methoden
## Bordmittel
Neben dem eigentlichen Artikel bietet die Wikipedia zu jedem Lemma eine separate Diskussionsseite und eine Versionsgeschichte. Mit diesen Mitteln ist es möglich, die Diskussion um die Ausformulierung eines Lemmas sowie jede Version des Textes im Detail zu untersuchen. (Auch die Diskussionsseite ist versioniert.) Für jede Version ist der Benutzer, das Datum, die Dateigröße, die Größenänderung und ein Kommentar gespeichert. Neben der Ansicht einzelner Versionen können auch Vergleiche zwischen Versionen angezeigt werden, wobei die von der Änderung betroffenen Passagen hervorgehoben werden
## Erweiterte Auswertungen
Durch die Aufbereitung der Daten als HTML-Dokumente sind Analysen abseits des Vergleichs einzelner Versionen miteinander leider kaum möglich. Durch eine Aufbereitung der Daten wäre es möglich z.B. die Änderungshäufigkeit von Lemmata auf einer Zeitachse graphisch darzustellen (und mit anderen Analyse abzugleichen: Korpusanalyse, DiaCollo), die Zusammensetzung der beteiligten Benutzer zu untersuchen, Phänomene wie Edit-Wars genauer zu analysieren. Durch die Aufbereitung aller Versionen eines Lemmas wären sogar lexikalische Analysen möglich.
# Werkzeuge
Hier findet sich eine lose Sammlung an potentiell hilfreichen Werkzeugen für die Aufbereitung von Versionsgeschichten.
## [OpenRefine](http://openrefine.org/)
OpenRefine ist ein Programm zur teilautomatisierten Bereinigung von Datensätzen. Es ist open source, frei und für Linux, Windows und Mac verfügbar. Unter (http://openrefine.org/) finden sich neben dem Programm auch hilfreiche Anleitungen für den Einstieg.
## wget
Ohne Direktzugriff auf die Wikipediaserver müssen wir viele Informationen zur Weiterverarbeitung aus den Webseiten extrahieren. Um das Anlegen von HTML-Kopien zu Vereinfachen und ggf. später in Skripten nutzen zu können, kann das Kommandozeilenprogramm wget benutzt werden.

[GNU Projektseite](https://www.gnu.org/software/wget/)
[Downloadlinks für Linux, Windows, Mac etc.](https://www.gnu.org/software/wget/faq.html#download)
[Artikel auf ubuntuusers](https://wiki.ubuntuusers.de/wget/)
## IP Lokalisation
Nicht angemeldete Bearbeiter werden in der Versiongeschichte mit ihrer IP protokolliert. Die Zuordnung von IP-Adressen zu Personen ist alles andere als trivial, jedoch kann zumindest die geografische Herkunft einer IP-Adresse leicht festgestellt werden. Dienste wie die [DNSWatch IP-Ortsbestimmung](https://www.dnswatch.info/dns/ip-location) sind kostenfrei und denkbar simpel in der Anwendung. Mit Kommandozeilenprogrammen wie [geoiplookup](https://wiki.ubuntuusers.de/geoiplookup/) kann diese Auflösung teilautomatisiert werden.
**NB:** Die Ortsbestimmung bezieht sich jedoch stets nur auf den Provider des eigentlichen Benutzers. Je nach Fall können somit mehrere hundert Kilometer zwischen ermitteltem und tatsächlichem Ort liegen. (Eine Auflösung feiner als Landesebene ist also fragwürdig.)

## [Wikipedia:Checkuser](https://de.wikipedia.org/wiki/Wikipedia:Checkuser)
Während bei Änderungen durch nicht angemeldete User deren IP in der Versionsgeschichte gespeichert wird, ist uns bei angemeldeten Benutzern idR. nur deren Benutzername und ggf. deren Selbstdarstellung bekannt. Weitere Auswertungen (z.B. die Bestimmung der Herkunftsregion via IP-Lookup) werden somit verhindert. Auch besteht die Gefahr, dass Benutzer mit mehreren Accounts Änderungen durchführen ("Sockenpuppen", siehe auch [[Edit-War]]).
Eine Möglichkeit, um mehr Informationen über Accounts zu erhalten ist die [Wikipedia:Checkuser-Funktion](https://de.wikipedia.org/wiki/Wikipedia:Checkuser). Da dieser Proezess jedoch nur für den Fall des Missbrauchs der Wikipedia vorgesehen ist und möglicherweise datenschutzsrechtliche Probleme birgt, dürfte er für historische Analysen derzeit bedeutungslos sein.

# Visualisierung
## [knight lab TimeLine](https://timeline.knightlab.com/)
Zur darstellung der einzelnen Versionen eignet sich mgwl. das Webtool Timeline. Basis bildet dabei ein strukturiertes Google spreadsheet, in das die Daten übertragen werden müssen. Auf Basis dieses Dokuments wird dann automatisch eine Timeline erzeugt.
Zu prüfen ist, in wiefern die Darstellung anpassbar ist, da unsere Daten, im Gegensatz zu den Beispieldaten, eher Zeitpunkte als -räume umfassen. Auch ist zu prüfen, ob die Mediawiki-Dif-Darstellung direkt in die Voransicht der Timeline übernommen werden kann.
> Kaum geeignet da für wenige Datensätze mit viel Visualisierung gedacht (sk)

## [R Studio](https://www.rstudio.com)
Umfangreiche Datenanalyse und Statistiksoftware. Siehe auch [R > Wiki > ubuntuusers](https://wiki.ubuntuusers.de/R/). Eine mögliche Zeitleisten-Implementation findet sich in diesem [Blogpost](http://benalexkeen.com/creating-a-timeline-graphic-using-r-and-ggplot2/).

## [Observable](https://observablehq.com/)
Plattform mit js Containern zur direkten Datenmanipulation und -visualisierung. 

## [pandoc](https://pandoc.org/)
Tool zur Konvertierung von Markdown in andere Formate. 
Kann direkt aus den Ubuntu-Repositorien installiert werden `sudo apt-get install pandoc`.
Zur Erzeugung von .pdf muss das Paket texlive installiert werden `sudo apt-get install texlive`.

# Präsentation
## [hackmd.io](https://hackmd.io/)
Online Markdown-Editor mit vielen Funktionen.