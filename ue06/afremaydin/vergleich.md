# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- **Gemeinsamkeiten:** Der Agent hat dieselben vier Akteure und die wesentlichen Anwendungsfälle wie in meiner Handzeichnung erkannt. Auch die Beziehungen für die Warteliste und die Benachrichtigungen wurden berücksichtigt.
- **Zusätzliche Anwendungsfälle:** Der Agent hat „In 15-Minuten-Zeitfenster aufteilen“ als eigenständigen Use-Case ergänzt. Diese Funktion steht zwar in der Beschreibung, ist meiner Einschätzung nach aber eher ein interner Verarbeitungsschritt.
- **Anmeldung:** Der Agent hat die Anmeldung über `«include»` mit den geschützten Anwendungsfällen verbunden. In meiner Handzeichnung habe ich stattdessen die beteiligten Akteure direkt mit dem Anwendungsfall „Mit Hochschulkonto anmelden“ verbunden.
- **Beziehungen:** Die `«include»`- und `«extend»`-Beziehungen für Benachrichtigungen und Warteliste sind grundsätzlich korrekt. Allerdings fehlte im ursprünglichen Agentendiagramm die ausdrückliche Angabe des Erweiterungspunkts.
- **Anmeldedienst:** Der Agent hat den Anmeldedienst des Rechenzentrums korrekt als externen Akteur dargestellt. Das Diagramm ist durch die vielen sich kreuzenden Verbindungslinien jedoch unübersichtlicher als meine Handzeichnung.

**Meine Korrektur in `usecase.puml`:** Ich habe beim Anwendungsfall „Freies Zeitfenster buchen“ den Erweiterungspunkt „Verfügbarkeit geprüft“ ergänzt. Dieser fehlte im ursprünglichen Diagramm des Agenten und ist wichtig, damit die bedingte Erweiterung durch die Warteliste eindeutig nachvollziehbar ist.

## Aufgabe 2 — Aktivitätsdiagramm

- Der Agent hat den Buchungsablauf aus Beschreibung 2 weitgehend korrekt umgesetzt. Im Gegensatz zu meiner Handzeichnung hat er „Zeitfenster auswählen“ und „Anliegen eintragen“ als zwei getrennte Aktionen dargestellt. Die Wiederholung bei einem inzwischen vergebenen Zeitfenster und die drei parallelen Aktionen mit anschließender Synchronisation sind korrekt modelliert. Einen wesentlichen fachlichen Fehler habe ich nicht festgestellt. Ich habe die Beschriftung der Verfügbarkeitsprüfung selbst präzisiert, damit deutlicher wird, dass die Verfügbarkeit unmittelbar vor dem Eintragen der Buchung erneut geprüft werden muss.

**Die Änderung um die Warteliste:** Der Agent hat nach der Anzeige der freien Zeitfenster eine zusätzliche Prüfung eingefügt, ob die Sprechstunde vollständig ausgebucht ist. Ist dies der Fall, kann die Studentin entscheiden, ob sie sich auf die Warteliste setzen lassen möchte. Bei Zustimmung wird sie eingetragen, bei Ablehnung endet der Vorgang ohne Buchung. Die neue Verzweigung ist korrekt positioniert und wird auch bei einer erneuten Auswahl durchlaufen. Der bestehende Buchungsablauf einschließlich der drei parallelen Aktionen blieb unverändert. Damit hat der Agent die gewünschte Erweiterung umgesetzt, ohne unnötige Änderungen vorzunehmen.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Durch meine Modellierungsregeln hat der Agent die Multiplizität zwischen Sekretariat und Lehrperson von `1..*` auf `2..*` angepasst. Außerdem hat der Agent den Datentyp String durch Text ersetzt. Beide Bezeichnungen sind für textuelle Attribute geeignet, weshalb ich dies nicht als Behebung eines Modellierungsfehlers werte. Die bereits korrekten Beziehungen und die Komposition zwischen Sprechstunde und Zeitfenster blieben erhalten. Die zusätzliche Klasse `Hochschulkonto` wurde weiterhin verwendet. Da das Hochschulkonto ausdrücklich in der Fallbeschreibung erwähnt wird, werte ich diese Modellierung nicht als erfunden. Insgesamt haben die Regeln die einzige von mir gezählte Abweichung behoben, ohne neue Fehler einzuführen.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich Klassen, Attribute und Beziehungen, die sich aus der Fallbeschreibung ableiten lassen.
- Füge keine künstlichen Schlüssel wie ID oder UUID hinzu.
- Verwende fachlich passende Datentypen wie Datum, Uhrzeit und Zeitpunkt statt technischer Implementierungstypen.
- Übernimm die Multiplizitäten entsprechend der Fallbeschreibung. Interpretiere „mehrere“ als mindestens zwei (`2..*`).
- Verwende eine Komposition, wenn ein Teilobjekt zusammen mit dem übergeordneten Objekt gelöscht wird.
- Erfinde keine zusätzlichen Attribute, Operationen oder Beziehungen.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
