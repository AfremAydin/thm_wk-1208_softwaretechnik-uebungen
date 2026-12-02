# Klassendiagramm nach meinen Regeln für Datenmodelle

```mermaid
classDiagram
    class Person

    class Hochschulkonto {
        Kennung kennung
        Text name
    }

    class Lehrperson {
        Text titel
    }

    class Student {
        Text studiengang
    }

    class Sprechstunde {
        Datum datum
        Uhrzeit beginn
        Uhrzeit ende
        Text ort
    }

    class Zeitfenster

    class Buchung {
        Zeitpunkt buchungszeitpunkt
        Text anliegen
    }

    class Sekretariat {
        Text bezeichnung
        Text raum
    }

    Person <|-- Lehrperson
    Person <|-- Student
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "2..*" Lehrperson : betreut
```
