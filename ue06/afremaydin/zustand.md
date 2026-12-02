
# Aufgabe 4 – Zustandsdiagramm eines Zeitfensters

```mermaid
stateDiagram-v2
    [*] --> Frei : Zeitfenster anlegen

    state "frei" as Frei
    state "gebucht" as Gebucht
    state "gesperrt" as Gesperrt
    state "abgesagt" as Abgesagt
    state "wahrgenommen" as Wahrgenommen
    state "verfallen" as Verfallen

    Frei --> Gebucht : buchen
    Gebucht --> Frei : stornieren [mind. 2 Stunden vor Beginn]

    Frei --> Gesperrt : sperren
    Gesperrt --> Frei : freigeben

    Frei --> Abgesagt : Sprechstunde absagen
    Gebucht --> Abgesagt : Sprechstunde absagen
    Gesperrt --> Abgesagt : Sprechstunde absagen

    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht
```
