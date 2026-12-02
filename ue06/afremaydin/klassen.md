```mermaid
classDiagram
    class Person

    class Hochschulkonto {
        Kennung kennung
        String name
    }

    class Lehrperson {
        String titel
    }

    class Student {
        String studiengang
    }

    class Sprechstunde {
        Datum datum
        Uhrzeit beginn
        Uhrzeit ende
        String ort
    }

    class Zeitfenster

    class Buchung {
        Zeitpunkt buchungszeitpunkt
        String anliegen
    }

    class Sekretariat {
        String bezeichnung
        String raum
    }

    Person <|-- Lehrperson
    Person <|-- Student
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
