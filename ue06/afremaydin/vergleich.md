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

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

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
