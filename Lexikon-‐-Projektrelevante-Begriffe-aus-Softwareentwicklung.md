## A
- **Aggregate**: Zusammengehörige Domänenobjekte, die als konsistente Einheit behandelt werden.
- **Aggregate Root**: Zentrale Entität eines Aggregats; Außenwelt interagiert nur über diese Root.
- **Anti-Corruption Layer (ACL)**: Schutzschicht zwischen Bounded Contexts, um Domänenmodelle sauber zu halten.
- **Application Layer**: Schicht für Use-Cases und Orchestrierung zwischen Domain-Objekten.
- **Aspect-Oriented Programming (AOP)**: Technik zur Kapselung von Querschnittsthemen (z. B. Logging).
 
## B
- **Bounded Context**: Abgegrenzter Fachkontext mit eigener Sprache und eigenen Modellen.
- **Build Pipeline**: Automatisierte Abfolge von Build-, Test- und Publish-Schritten.
 
## C
- **CI/CD**: Kontinuierliche Integration und Auslieferung (automatisierte Builds, Tests, Deployments).
- **Clock Injection**: Übergabe einer Uhr, um zeitabhängige Logik testbar zu machen.
- **Composite Validator**: Kombination mehrerer Validatoren zu einer Validierungskette.
- **Cross-Cutting Concern**: Querschnittsthema wie Logging oder Sicherheit, das viele Schichten betrifft.
 
## D
- **DDD (Domain-Driven Design)**: Architekturstil, der Fachlogik und Domänenmodell in den Mittelpunkt stellt.
- **Domain Event**: Ereignis, das eine fachliche Tatsache beschreibt (z. B. „Stimme abgegeben“).
- **Domain Layer**: Schicht mit fachlicher Logik, Aggregaten und Value Objects.
- **DTO (Data Transfer Object)**: Datenstruktur zur Übertragung zwischen Schichten oder über APIs.
 
## E
- **Entity**: Domänenobjekt mit stabiler Identität.
- **Event-Driven**: Architekturstil, bei dem Ereignisse zentrale Auslöser für Aktionen sind.
 
## F
- **FRP (Functional Reactive Programming)**: Programmierstil mit reaktiven Streams und funktionaler Transformation.
- **Functional Interface**: Interface mit genau einer abstrakten Methode (geeignet für Lambdas).
 
## I
- **Immutability**: Unveränderlichkeit von Datenstrukturen, z. B. Records.
- **Infrastructure Layer**: Technische Schicht für Persistenz, REST, externe Systeme.
- **InMemory Repository**: Repository-Implementierung, die Objekte nur im RAM speichert.
 
## L
- **Layered Architecture**: Schichtenmodell (Domain/Application/Infrastructure) zur Trennung von Verantwortungen.
- **Logging Aspect**: AOP-Aspekt für Protokollierung (Requests, Errors, Service-Aufrufe).
 
## M
- **Mock**: Test-Dummy zur Simulation von Abhängigkeiten.
- **Model**: Fachliche Repräsentation von Daten und Regeln im Code.
 
## O
- **OID (Object Identifier)**: Technische oder fachliche Kennung eines Objekts.
- **OOD (Object-Oriented Design)**: Gestaltung von Software nach objektorientierten Prinzipien.
 
## P
- **Poll**: Domänenobjekt für eine Abstimmung (Zeitfenster, Optionen, Regeln).
- **Persistence**: Dauerhafte Speicherung von Daten (hier bewusst nicht persistent).
- **Pipeline**: Abfolge automatisierter Schritte in CI/CD.
 
## R
- **Record (Java)**: Datentyp für unveränderliche Datenstrukturen mit wenig Boilerplate.
- **Repository**: Schnittstelle zum Zugriff auf Aggregate/Entities.
- **REST**: Architekturstil für Web-APIs über HTTP.
 
## S
- **Seeder**: Startlogik, die Demo-Daten erzeugt.
- **Service (Application Service)**: Koordiniert Use-Cases und ruft Domain-Logik auf.
- **Singleton Source of Truth**: Prinzip, dass eine Instanz die verlässliche Datenquelle ist.
 
## T
- **TDD (Test-Driven Development)**: Tests beschreiben zuerst die Anforderungen, dann folgt Implementierung.
- **Test Coverage**: Anteil des Codes, der von Tests ausgeführt wird.
 
## U
- **UML (Unified Modeling Language)**: Standard zur Modellierung von Softwarestrukturen.
- **Use-Case**: Fachlicher Anwendungsfall, der durch Services umgesetzt wird.
 
## V
- **Validator**: Komponente zur Durchsetzung von Regeln oder Invarianten.
- **Value Object**: Domänenobjekt ohne Identität, definiert durch seine Werte.
- **Voter**: Domänenobjekt für einen Wahlberechtigten.
- **Vote**: Domänenobjekt für eine Stimmabgabe.
 