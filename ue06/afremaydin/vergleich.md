# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- **Gemeinsamkeiten:** Der Agent hat dieselben vier Akteure und die wesentlichen Anwendungsfälle wie in meiner Handzeichnung dargestellt.
- **Unterschiede:** Der Agent hat die Aufteilung in 15-Minuten-Zeitfenster als eigenen Anwendungsfall ergänzt. Außerdem hat er die Anmeldung über `«include»` modelliert und zusätzliche `«extend»`-Beziehungen verwendet.
- **Bewertung:** Die Modellierung ist weitgehend korrekt. Allerdings fehlte ein Erweiterungspunkt, und die vielen Verbindungslinien machen das Diagramm unübersichtlich.

**Meine Korrektur in `usecase.puml`:** Ich habe beim Anwendungsfall „Freies Zeitfenster buchen“ den Erweiterungspunkt „Verfügbarkeit geprüft“ ergänzt, damit die Wartelistenfunktion eindeutig zugeordnet werden kann.

## Aufgabe 2 — Aktivitätsdiagramm

Der Agent hat den Buchungsablauf weitgehend korrekt dargestellt. Anders als in meiner Handzeichnung hat er die Auswahl des Zeitfensters und die Eingabe des Anliegens getrennt. Auch die erneute Auswahl bei einem vergebenen Zeitfenster und die drei parallelen Aktionen wurden berücksichtigt. Ich habe lediglich die Verfügbarkeitsprüfung genauer beschriftet.

**Erweiterung um die Warteliste:** Der Agent hat eine Prüfung ergänzt, ob die Sprechstunde ausgebucht ist. In diesem Fall kann sich die Studentin auf die Warteliste setzen lassen oder den Vorgang beenden. Der ursprüngliche Buchungsablauf blieb erhalten.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Der Agent hat die Multiplizität zwischen Sekretariat und Lehrperson von `1..*` auf `2..*` geändert. Dabei interpretiere ich „mehrere“ als mindestens zwei. Außerdem wurde `String` durch `Text` ersetzt, was ich nicht als Fehlerkorrektur werte. Die zusätzliche Klasse `Hochschulkonto` ist durch die Fallbeschreibung begründet. Insgesamt wurde die von mir festgestellte Abweichung behoben.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich Klassen, Attribute und Beziehungen, die sich aus der Fallbeschreibung ableiten lassen.
- Füge keine künstlichen Schlüssel wie ID oder UUID hinzu.
- Verwende fachlich passende Datentypen wie Datum, Uhrzeit und Zeitpunkt statt technischer Implementierungstypen.
- Übernimm die Multiplizitäten entsprechend der Fallbeschreibung. Interpretiere „mehrere“ als mindestens zwei (`2..*`).
- Verwende eine Komposition, wenn ein Teilobjekt zusammen mit dem übergeordneten Objekt gelöscht wird.
- Erfinde keine zusätzlichen Attribute, Operationen oder Beziehungen.

## Aufgabe 4 — Zustandsdiagramm

Der Agent hat mein Zustandsdiagramm mit Beschreibung 4 verglichen und keine Abweichungen festgestellt.

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Keine Abweichungen | Keine Bewertung erforderlich | Alle Zustände, Übergänge und Bedingungen sind korrekt dargestellt. |

Die Zustände `abgesagt`, `wahrgenommen` und `verfallen` haben keine ausgehenden Übergänge und sind damit abschließend.

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur | Buchung durchführen | `Student` | — |
| Sprechstunde | Anlegen und absagen | Sprechstunde auswählen | `Sprechstunde` | Absage |
| Zeitfenster | Zeitfenster buchen | Auswählen und buchen | `Zeitfenster` | `frei`, `gebucht` usw. |
| Buchung | Buchen und stornieren | Buchung eintragen | `Buchung` | Buchen und stornieren |

### Wo passt es nicht zusammen?

- **Bezeichnungen:** Im Use-Case-Diagramm heißt es „Studierende“, im Klassendiagramm `Student`. Gemeint ist dieselbe Rolle.
- **Warteliste:** Sie kommt im Use-Case- und Aktivitätsdiagramm vor, fehlt aber im Klassendiagramm, da Beschreibung 3 keine entsprechenden Daten vorgibt.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** `usecase.puml`, `aktivitaet.puml`, `klassen.md` und `zustand.md`.

Ein freies Zeitfenster wird durch eine Buchung zu einem vereinbarten Termin. Im Aktivitätsdiagramm wird die Buchung eingetragen, im Klassendiagramm mit dem Zeitfenster verknüpft und im Zustandsdiagramm durch den Wechsel von `frei` zu `gebucht` dargestellt. Der Begriff „Termin“ wird dabei nicht als eigene Klasse oder eigener Zustand verwendet.