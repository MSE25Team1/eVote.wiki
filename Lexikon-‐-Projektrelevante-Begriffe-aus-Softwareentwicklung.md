## A

- **Adapter**: Baustein, der Schnittstellen anpasst (z. B. zwischen Domain und Infrastruktur).
- **AAA-Pattern (Arrange, Act, Assert)**: Teststruktur mit klaren Schritten; einzeiliges Beispiel: `var result = service.doThing(input); assertEquals(expected, result);` (Arrange/Act/Assert).
- **Aggregate**: Zusammengehörige Domänenobjekte, die als konsistente Einheit behandelt werden.
- **Aggregate Root**: Zentrale Entität eines Aggregats; Außenwelt interagiert nur über diese Root.
- **Anti-Corruption Layer (ACL)**: Schutzschicht zwischen Bounded Contexts, um Domänenmodelle sauber zu halten.
- **Application Layer**: Schicht für Use-Cases und Orchestrierung zwischen Domain-Objekten.
- **Application Service**: Service in der Application-Schicht, der Use-Cases koordiniert.
- **Assembler**: Klasse zur Umwandlung zwischen Domain-Objekten und DTOs.
- **Aspect**: AOP-Baustein für Querschnittsthemen (z. B. Logging).
- **Aspect-Oriented Programming (AOP)**: Technik zur Kapselung von Querschnittsthemen.
 
## B
- **Backend**: Serverseitiger Teil einer Anwendung (z. B. REST-API und Domain-Logik).
- **Bounded Context**: Abgegrenzter Fachkontext mit eigener Sprache und eigenen Modellen.
- **Branch**: Abzweigung in der Versionsverwaltung für parallele Entwicklung.
- **Build Pipeline**: Automatisierte Abfolge von Build-, Test- und Publish-Schritten.
 
## C
- **Clean Code Development (CCD)**: Praxis, Code lesbar, klein und klar strukturiert zu halten; Beispiel im Projekt: Validation-Logik in Value Objects/Validatoren statt in Controllern.
- **CI/CD**: Kontinuierliche Integration und Auslieferung (automatisierte Builds, Tests, Deployments).
- **Code Metriken**: Kennzahlen zur Codequalität (z. B. Coverage, Komplexität, Duplizierung).
- **Commit**: Einzelner, versionierter Änderungsschritt in Git.
- **Composite Validator**: Kombination mehrerer Validatoren zu einer Validierungskette.
- **Configuration**: Zentrale Konfiguration von Anwendung und Infrastruktur.
- **Controller**: REST-Adapter für HTTP-Endpunkte.
- **Coverage**: Messung des durch Tests ausgeführten Codes.
- **Cross-Cutting Concern**: Querschnittsthema wie Logging oder Sicherheit.
- **Cyclomatische Komplexität**: Metrik für Anzahl möglicher Pfade in einer Methode.
 
## D
- **DDD (Domain-Driven Design)**: Architekturstil, der Fachlogik und Domänenmodell in den Mittelpunkt stellt.
- **Domain Event**: Ereignis, das eine fachliche Tatsache beschreibt.
- **Domain Layer**: Schicht mit fachlicher Logik, Aggregaten und Value Objects.
- **Domain Model**: Abbildung der Fachlichkeit als Code-Struktur.
- **DTO (Data Transfer Object)**: Datenstruktur zur Übertragung zwischen Schichten oder über APIs.
 
## E
- **Entity**: Domänenobjekt mit stabiler Identität.
- **Event-Driven**: Architekturstil, bei dem Ereignisse zentrale Auslöser sind.
- **Exception Handler**: Zentraler Mechanismus für Fehlerbehandlung.
 
## F
- **Frontend**: Clientseitiger Teil einer Anwendung (UI, HTML/CSS/JS).
- **FRP (Functional Reactive Programming)**: Programmierstil mit reaktiven Streams und funktionaler Transformation.
- **Functional Interface**: Interface mit genau einer abstrakten Methode.
 
## G
- **Git**: Versionsverwaltungssystem für Quellcode.
- **Git-Grundlagen**: Basisbegriffe wie Repository, Branch, Commit und Merge.
- **GitHub Actions**: CI/CD-Plattform für automatisierte Workflows.
 
## I
- **Immutability**: Unveränderlichkeit von Datenstrukturen.
- **Infrastructure Layer**: Technische Schicht für Persistenz, REST, externe Systeme.
- **InMemory Repository**: Repository-Implementierung, die Objekte nur im RAM speichert.
- **Invariant**: Regel, die in der Domäne immer gelten muss.
 
## J
- **JaCoCo**: Tool zur Messung der Testabdeckung in Java.
- **JUnit**: Framework für Unit-Tests in Java.
 
## L
- **Lambda-Funktion**: Anonyme Funktion, die als Wert übergeben wird (z. B. `x -> x + 1` in Java-Lambdas).
- **Layered Architecture**: Schichtenmodell (Domain/Application/Infrastructure).
- **LLM-gestütztes Entwickeln**: Nutzung von Sprachmodellen zur Unterstützung bei Analyse, Tests und Code-Entwurf.
- **Logging Aspect**: AOP-Aspekt für Protokollierung (Requests, Errors, Service-Aufrufe).
- **Logger**: Komponente zur Ausgabe von Log-Einträgen.
 
## M
- **MET (Metriken & Engineering Tools)**: Sammelbegriff für Messung/Analyse (z. B. Coverage, Komplexität) und unterstützende Tools.
- **Merge**: Zusammenführen von Änderungen aus unterschiedlichen Branches.
- **Mock**: Test-Dummy zur Simulation von Abhängigkeiten.
- **Model**: Fachliche Repräsentation von Daten und Regeln im Code.
 
## O
- **OOD (Object-Oriented Design)**: Gestaltung von Software nach objektorientierten Prinzipien.
 
## P
- **Pipeline**: Abfolge automatisierter Schritte in CI/CD.
- **Poll**: Domänenobjekt für eine Abstimmung (Zeitfenster, Optionen, Regeln).
- **Persistence**: Dauerhafte Speicherung von Daten.
- **Pointcut**: AOP-Ausdruck zur Definition, wo ein Aspect angewendet wird.
- **Pull Request (PR)**: Vorschlag zur Zusammenführung von Änderungen in einen Branch.
 
## R
- **Record (Java)**: Datentyp für unveränderliche Datenstrukturen mit wenig Boilerplate.
- **Regex-Pattern**: Reguläre Ausdrücke zur Validierung/Formatprüfung (im Projekt z. B. für Hausnummern).
- **Repository**: Schnittstelle zum Zugriff auf Aggregate/Entities.
- **REST**: Architekturstil für Web-APIs über HTTP.
 
## S
- **Seeder**: Startlogik, die Demo-Daten erzeugt.
- **Service (Application Service)**: Koordiniert Use-Cases und ruft Domain-Logik auf.
- **Singleton Source of Truth**: Prinzip, dass eine Instanz die verlässliche Datenquelle ist.
- **Spring Boot**: Framework für Java-Webanwendungen und Dependency Injection.
 
## T
- **TDD (Test-Driven Development)**: Tests beschreiben zuerst die Anforderungen.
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