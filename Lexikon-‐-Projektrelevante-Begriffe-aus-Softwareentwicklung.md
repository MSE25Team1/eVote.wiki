## A

- **Adapter**: Baustein, der zwei Teile verbindet, die nicht direkt zusammenpassen (z. B. Domain und Infrastruktur).
- **AAA-Pattern (Arrange, Act, Assert)**: Teststruktur mit drei Schritten: vorbereiten, ausführen, prüfen
- **Aggregate**: Zusammengehörige Domänenobjekte, die immer gemeinsam gültig sein müssen.
- **Aggregate Root**: Zentrales Objekt eines Aggregats; alle Zugriffe von außen laufen über dieses Objekt.
- **Anti-Corruption Layer (ACL)**: Schutzschicht zwischen Fachbereichen, damit deren Modelle sauber getrennt bleiben.
- **Application Layer**: Schicht, die Anwendungsfälle ausführt und mehrere Domänenobjekte zusammenführt.
- **Application Service**: Service in der Application-Schicht, der die Schritte eines Anwendungsfalls steuert.
- **Assembler**: Klasse, die Domain-Objekte in DTOs umwandelt (und umgekehrt).
- **Aspect**: Baustein für Querschnittsthemen, z. B. Logging.
- **Aspect-Oriented Programming (AOP)**: Technik, um Querschnittsthemen getrennt vom Fachcode zu halten.
 
## B
- **Backend**: Serverseitiger Teil einer Anwendung (API, Geschäftslogik, Datenzugriff).
- **Bounded Context**: Abgegrenzter Fachbereich mit eigener Sprache und eigenen Regeln.
- **Branch**: Abzweigung in Git, um parallel an Änderungen zu arbeiten.
- **Build Pipeline**: Automatische Abfolge von Build-, Test- und Veröffentlichungs-Schritten.
 
## C
- **Clean Code Development (CCD)**: Praxis, Code gut lesbar und klar zu halten.
- **CI/CD**: Automatisches Bauen und Testen bei Änderungen, plus automatisches Ausliefern.
- **Code Metriken**: Kennzahlen zur Codequalität (z. B. Coverage, Komplexität).
- **Commit**: Einzelner, gespeicherter Änderungsschritt in Git.
- **Composite Validator**: Kombination mehrerer Validatoren, die nacheinander prüfen.
- **Configuration**: Einstellungen der Anwendung, z. B. für Ports oder Logging.
- **Controller**: Klasse, die HTTP-Anfragen annimmt und an die Anwendung weiterleitet.
- **Coverage**: Anteil des Codes, der in Tests ausgeführt wird.
- **Cross-Cutting Concern**: Thema, das viele Teile betrifft, z. B. Logging oder Sicherheit.
- **Cyclomatische Komplexität**: Metrik für die Anzahl möglicher Pfade in einer Methode.
 
## D
- **DDD (Domain-Driven Design)**: Architekturstil, bei dem die Fachlogik und ihre Regeln im Mittelpunkt stehen.
- **Domain Event**: Ereignis, das eine fachliche Tatsache festhält.
- **Domain Layer**: Schicht mit fachlicher Logik und zentralen Domänenobjekten.
- **Domain Model**: Abbildung der Fachlichkeit als Code.
- **DTO (Data Transfer Object)**: Datenstruktur zum Austausch zwischen Schichten oder über APIs.
 
## E
- **Entity**: Domänenobjekt mit einer eindeutigen Identität.
- **Event-Driven**: Architektur, bei der Ereignisse Aktionen auslösen.
- **Exception Handler**: Zentrale Stelle für Fehlerbehandlung.
 
## F
- **Frontend**: Clientseitiger Teil einer Anwendung (UI, HTML/CSS/JS).
- **FRP (Functional Reactive Programming)**: Programmierstil mit Datenströmen und funktionaler Verarbeitung.
- **Functional Interface**: Interface mit genau einer Methode, oft für Lambdas.
 
## G
- **Git**: Versionsverwaltungssystem für Quellcode.
- **Git-Grundlagen**: Basisbegriffe wie Repository, Branch, Commit und Merge.
- **GitHub Actions**: CI/CD-Plattform für automatisierte Workflows.
 
## I
- **Immutability**: Unveränderlichkeit von Datenstrukturen.
- **Infrastructure Layer**: Technische Schicht für Persistenz, REST und externe Systeme.
- **InMemory Repository**: Repository, das Objekte nur im Arbeitsspeicher hält.
- **Invariant**: Regel, die in der Domäne immer gelten muss.
 
## J
- **JaCoCo**: Tool zur Messung der Testabdeckung in Java.
- **JUnit**: Framework für Unit-Tests in Java.
 
## L
- **Lambda-Funktion**: Kurze, anonyme Funktion, die z. B. an eine Methode übergeben wird (`x -> x + 1`).
- **Layered Architecture**: Schichtenmodell (Domain/Application/Infrastructure).
- **LLM-gestütztes Entwickeln**: Nutzung von Sprachmodellen zur Unterstützung bei Analyse, Tests und Code-Entwurf.
- **Logging Aspect**: AOP-Aspekt für Protokollierung von Requests, Errors oder Service-Aufrufen.
- **Logger**: Komponente zur Ausgabe von Log-Einträgen.
 
## M
- **MET (Metriken & Engineering Tools)**: Sammelbegriff für Messung/Analyse und unterstützende Tools.
- **Merge**: Zusammenführen von Änderungen aus unterschiedlichen Branches.
- **Mock**: Test-Dummy zur Simulation von Abhängigkeiten.
- **Model**: Fachliche Repräsentation von Daten und Regeln im Code.
 
## O
- **OOD (Object-Oriented Design)**: Gestaltung von Software nach objektorientierten Prinzipien.
 
## P
- **Pipeline**: Abfolge automatisierter Schritte in CI/CD.
- **Poll**: Domänenobjekt für eine Abstimmung (Zeitfenster, Optionen, Regeln).
- **Persistence**: Dauerhafte Speicherung von Daten.
- **Pointcut**: AOP-Ausdruck, der festlegt, wo ein Aspect greift.
- **Pull Request (PR)**: Vorschlag, Änderungen in einen Branch zusammenzuführen.
 
## R
- **Record (Java)**: Datentyp für unveränderliche Datenstrukturen mit wenig Code-Aufwand.
- **Regex-Pattern**: Reguläre Ausdrücke zur Validierung/Formatprüfung (im Projekt z. B. für Hausnummern).
- **Repository**: Schnittstelle zum Zugriff auf Aggregate oder Entities.
- **REST**: Architekturstil für Web-APIs über HTTP.
 
## S
- **Seeder**: Startlogik, die Demo-Daten erzeugt.
- **Service (Application Service)**: Steuert die Schritte eines Anwendungsfalls und ruft Domain-Logik auf.
- **Singleton Source of Truth**: Prinzip, dass eine Instanz die verlässliche Datenquelle ist.
- **Spring Boot**: Framework für Java-Webanwendungen und Dependency Injection.
 
## T
- **TDD (Test-Driven Development)**: Tests beschreiben zuerst die Anforderungen, dann folgt die Implementierung.
- **Test Coverage**: Anteil des Codes, der von Tests ausgeführt wird.
 
## U
- **UML (Unified Modeling Language)**: Standard zur Modellierung von Softwarestrukturen.
- **Unit Test**: Test eines isolierten Moduls oder einer Methode.
- **Use-Case**: Fachlicher Anwendungsfall, der durch Services umgesetzt wird.
 
## V
- **Validator**: Komponente zur Durchsetzung von Regeln oder Invarianten.
- **Value Object**: Domänenobjekt ohne Identität, definiert durch seine Werte.
- **Voter**: Domänenobjekt für einen Wahlberechtigten.
- **Vote**: Domänenobjekt für eine Stimmabgabe.
 
## W
- **Workflow**: Automatisierte Abfolge von CI/CD-Schritten.