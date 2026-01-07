## A
--
- **Adapter**: Baustein, der Schnittstellen anpasst (z. B. zwischen Domain und Infrastruktur).
- **Aggregate**: Zusammengehörige Domänenobjekte, die als konsistente Einheit behandelt werden.
- **Aggregate Root**: Zentrale Entität eines Aggregats; Außenwelt interagiert nur über diese Root.
- **Anti-Corruption Layer (ACL)**: Schutzschicht zwischen Bounded Contexts, um Domänenmodelle sauber zu halten.
- **API**: Programmierschnittstelle, häufig als REST-API über HTTP.
- **Application Layer**: Schicht für Use-Cases und Orchestrierung zwischen Domain-Objekten.
- **Application Service**: Service in der Application-Schicht, der Use-Cases koordiniert.
- **Assembler**: Klasse zur Umwandlung zwischen Domain-Objekten und DTOs.
- **Aspect**: AOP-Baustein für Querschnittsthemen (z. B. Logging).
- **Aspect-Oriented Programming (AOP)**: Technik zur Kapselung von Querschnittsthemen.
- **Authentication**: Prüfung der Identität eines Benutzers.
- **Authorization**: Prüfung von Berechtigungen eines Benutzers.
 
## B
- **Bounded Context**: Abgegrenzter Fachkontext mit eigener Sprache und eigenen Modellen.
- **Branch**: Abzweigung in der Versionsverwaltung für parallele Entwicklung.
- **Build Pipeline**: Automatisierte Abfolge von Build-, Test- und Publish-Schritten.
 
## C
- **CI/CD**: Kontinuierliche Integration und Auslieferung (automatisierte Builds, Tests, Deployments).
- **Clock Injection**: Übergabe einer Uhr, um zeitabhängige Logik testbar zu machen.
- **Composite Validator**: Kombination mehrerer Validatoren zu einer Validierungskette.
- **Configuration**: Zentrale Konfiguration von Anwendung und Infrastruktur.
- **Controller**: REST-Adapter für HTTP-Endpunkte.
- **Coverage**: Messung des durch Tests ausgeführten Codes.
- **Cross-Cutting Concern**: Querschnittsthema wie Logging oder Sicherheit.
 
## D
- **DDD (Domain-Driven Design)**: Architekturstil, der Fachlogik in den Mittelpunkt stellt.
- **Domain Event**: Ereignis, das eine fachliche Tatsache beschreibt.
- **Domain Layer**: Schicht mit fachlicher Logik, Aggregaten und Value Objects.
- **Domain Model**: Abbildung der Fachlichkeit als Code-Struktur.
- **DTO (Data Transfer Object)**: Datenstruktur zur Übertragung zwischen Schichten oder über APIs.
 
## E
- **Entity**: Domänenobjekt mit stabiler Identität.
- **Event-Driven**: Architekturstil, bei dem Ereignisse zentrale Auslöser sind.
- **Exception Handler**: Zentraler Mechanismus für Fehlerbehandlung.
 
## F
- **FRP (Functional Reactive Programming)**: Programmierstil mit reaktiven Streams und funktionaler Transformation.
- **Functional Interface**: Interface mit genau einer abstrakten Methode.
 
## G
- **Git**: Versionsverwaltungssystem für Quellcode.
- **GitHub Actions**: CI/CD-Plattform für automatisierte Workflows.
 
## I
- **Idempotenz**: Mehrfachausführung liefert das gleiche Ergebnis.
- **Immutability**: Unveränderlichkeit von Datenstrukturen.
- **Infrastructure Layer**: Technische Schicht für Persistenz, REST, externe Systeme.
- **InMemory Repository**: Repository-Implementierung, die Objekte nur im RAM speichert.
- **Invariant**: Regel, die in der Domäne immer gelten muss.
 
## J
- **JaCoCo**: Tool zur Messung der Testabdeckung in Java.
- **JUnit**: Framework für Unit-Tests in Java.
 
## L
- **Layered Architecture**: Schichtenmodell (Domain/Application/Infrastructure).
- **Logging Aspect**: AOP-Aspekt für Protokollierung (Requests, Errors, Service-Aufrufe).
- **Logger**: Komponente zur Ausgabe von Log-Einträgen.
 
## M
- **Mapper**: Komponente zur Abbildung zwischen Datenstrukturen (z. B. Domain ↔ DTO).
- **Mock**: Test-Dummy zur Simulation von Abhängigkeiten.
- **Model**: Fachliche Repräsentation von Daten und Regeln im Code.
 
## O
- **OID (Object Identifier)**: Technische oder fachliche Kennung eines Objekts.
- **OOD (Object-Oriented Design)**: Gestaltung von Software nach objektorientierten Prinzipien.
 
## P
- **Pipeline**: Abfolge automatisierter Schritte in CI/CD.
- **Poll**: Domänenobjekt für eine Abstimmung (Zeitfenster, Optionen, Regeln).
- **Persistence**: Dauerhafte Speicherung von Daten.
- **Pointcut**: AOP-Ausdruck zur Definition, wo ein Aspect angewendet wird.
- **Pull Request (PR)**: Vorschlag zur Zusammenführung von Änderungen in einen Branch.
 
## R
- **Record (Java)**: Datentyp für unveränderliche Datenstrukturen mit wenig Boilerplate.
- **Repository**: Schnittstelle zum Zugriff auf Aggregate/Entities.
- **REST**: Architekturstil für Web-APIs über HTTP.
 
## S
- **Seeder**: Startlogik, die Demo-Daten erzeugt.
- **Service (Application Service)**: Koordiniert Use-Cases und ruft Domain-Logik auf.
- **Singleton Source of Truth**: Prinzip, dass eine Instanz die verlässliche Datenquelle ist.
- **Spring Boot**: Framework für Java-Webanwendungen und Dependency Injection.
- **Stub**: Vereinfachter Test-Dummy mit festen Rückgaben.
 
## T
- **TDD (Test-Driven Development)**: Tests beschreiben zuerst die Anforderungen.
- **Test Coverage**: Anteil des Codes, der von Tests ausgeführt wird.
- **Transaction**: Einheit aus mehreren Operationen mit konsistentem Ergebnis.
 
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