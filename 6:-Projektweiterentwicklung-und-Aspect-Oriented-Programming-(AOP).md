# 1. Backend
- [x] Neuer POST /api/vote Endpunkt erlaubt nun das abgeben einer Stimme per API-Request. Siehe [branch feature/stimmvergabe-frontend](https://github.com/MSE25Team1/eVote/tree/feature/stimmvergabe-frontend)
- [ ] VoterSeeder, der beim Start der SpringBootApplikation einen Testnutzer anlegt und speichert. (Pascal)
- [ ] PollSeeder, der beim Start der SpringBootApplikation eine Testabstimmung anlegt, bei der der Testnutzer dann über das Frontend eine Stimme abgeben kann. (Pascal)
- [ ] Neuer PUT /api/voter Endpnkt der das aktualisieren der Profildaten wie Email eines existiereden Bürgers erlaubt. (Felix)
- [ ] Neuer Get /api/voter Endpunkt, der das Abrufen von Bürger Daten erlaubt (Felix)

# 2. Frontend
- [x] UI-Redesign und Nutzerfreundlichkeit siehe [PR#28](https://github.com/MSE25Team1/eVote/pull/28)
  * Die Hauptseiten (index.html, buerger.html) wurden mit Bootstrap 5 und Icons (über CDN) komplett überarbeitet – inklusive neuer Navigationsleiste, Footer und barrierearmerer Struktur.
  * Die Profilseite (buerger.html) erlaubt nun nur noch die Bearbeitung der E-Mail-Adresse (restliche Felder sind schreibgeschützt) und enthält ein Feedback-Formular. 
  * Die Startseite (index.html) zeigt ein übersichtliches Dashboard mit klaren Abschnitten für Profil, aktive/abgeschlossene Abstimmungen und Projektinformationen.
- [ ] Nutzerprofil aktualisieren
  Aktuell wird hier noch der alte Backend-Endpunkt zum registrieren von neuen Bürgern aufgerufen. stattdessen müssen hier die aktuellen Bürgerinfos abgerufen werden und im Formular dargestellt werden, dann zur Aktualiserung der Email, fehlt im Backend auch noch entsprechende Endpunkte die das Update des Voters erlauben. (Sandra)
- [ ] Stimme abgegebn
  Der Enpunkt POST /api/vote ist im Backend angelegt. Das Frontend muss nun noch diesen Aufrufen wenn auf der Abstimmungsseite eine Option submitted wird. (Nakato)
- Damit obige Frontend-Funktionalitäten funktionieren, muss das Frontend auch noch den aktuellen eingeloggten User kennen. Das heißt irgendein Prototypischer Prozess (Siehe Backend-ToDo) muss beim Starten der Evote-Anwendung einen Beispiel-User erstellen und speichern, sodass das Frontend dann die Profil-Aktulisierungs und Stimmabgeben Features aus der Perspektive diesen Nutzers durchführen kann.

# 3. Aspect Oriented Programming (AOP): Setzen Sie sich mit den Grundlagen von AOP auseinander
## (a) Erarbeiten Sie hierbei die Kernkonzepte:
### Cross-cutting Concerns
Cross-cutting Concerns (Querschnittsbelange) sind Funktionalitäten, die an vielen unterschiedlichen Stellen im Code auftreten, aber nicht zur fachlichen Kernlogik gehören.
Diese Belange schneiden („cross-cut“) quer durch mehrere Klassen und Module.
Dadurch besteht die Gefahr, dass sich viel wiederholender Code einschleicht (Code Smell: Scattering und Tangling). Das ist ein Problem, weil man Logging oder Security in jede Methode manuell einbauen müsste, wodurch die Lesbarkeit reduziert wird und der Code fehleranfälliger sowie schwerer wartbar wird. Die Fachlogik wird durch diese Themen „verschmutzt“.

### Join Points und Pointcuts
Ein Join Point ist ein ganz konkreter Punkt im Programmablauf, an dem ein Aspekt eingreifen kann. Typische Beispiele sind Methodenaufrufe – etwa wenn registerVote() ausgeführt wird, ist genau dieser Aufruf ein Join Point. Ein Pointcut wiederum definiert, welche dieser Join Points tatsächlich vom Aspekt betroffen sind. Er wirkt also wie ein Filter oder Muster, das festlegt, an welchen Stellen der Aspekt eingebunden wird. Das AOP-System durchsucht daraufhin den Code und wendet den Aspekt automatisch an den passenden Stellen an.
### Advice-Typen (Before, After, Around)
Advice ist der zusätzliche Code, den ein Aspekt an einer bestimmten Stelle im Programmablauf einfügt. Die Advice-Typen definieren, wann ein Aspekt im Verhältnis zur Zielmethode ausgeführt wird. Before-Advice läuft vor der Methode, After-Advice nach deren Ausführung (wahlweise bei Erfolg oder Fehler), und Around-Advice umschließt die Methode vollständig und kann deren Aufruf sogar steuern oder ersetzen. Damit bestimmen die Advice-Typen die genaue Position und Wirkung des zusätzlich eingewebten Codes im Programmablauf.

### Weaving-Prozess
Der Weaving-Prozess beschreibt das „Einweben“ von Aspekten in den eigentlichen Programmcode. Dabei kombiniert der AOP-Compiler (z. B. AspectJ) die Klassen und die definierten Aspekte anhand der Pointcut-Regeln und fügt den entsprechenden Advice-Code automatisch an den vorgesehenen Stellen ein. So entstehen „verwobene“ Klassen, die zusätzliche Funktionalität besitzen, ohne dass der ursprüngliche Quellcode direkt verändert werden musste. 

## (b) Nun analysieren Sie Ihr Projekt spezifisch auf:
### a) Logging
#### System Logs
Beispiele, die Logging benötigen würden:
* jeder API-Call (z. B. POST /api/voter in createVoter )
* jede Stimmabgabe
* jeder Fehler in Command-Handlern

#### Audit Logs

Ein Wahlsystem braucht Audit:

* wer hat wann einen Bürger registriert
* wann wurde eine Stimme abgegeben (ohne Option offenzulegen)
* wann wurde ein Poll geschlossen
Auditing zieht sich quer durch alle Domain-Events:

* VoterRegisteredEvent
* VoteCastEvent
* PollEndedEvent


### b) Validierung & Security Checks
Beispiele:
* Voter-Eingaben im Backend (E-Mail auch im Backend)
*** Identitätsprüfung beim Stimmen (voterId aus voting001.html) Z.105 105 im Vote Service**

Warum Cross-cutting?
Validierung wiederholt sich überall:
* Bürger anlegen
* Bürger anzeigen
* Vote abgeben
* Vote zurückziehen
* Security-Belange wie:
* Token-Prüfung
* Berechtigungen
* Prüfung „User darf nur 1x abstimmen“
Diese Checks sind übergreifend, aber gehören nicht zur Fachlogik einer Abstimmung oder Bürgerregistrierung → klassisches AOP (104-108 in Vote Service).


### c) Exception Handling

Überall im Code finden sich Muster wie:
* try { … } catch(e) { renderError("…") } (z. B. in buerger-create.js )
Auf dem Server (Spring) wäre es perfekt: zentraler @ControllerAdvice

* **AOP-Aspekt, der Exceptions abfängt, loggt und als API-Fehler mappt****

### d) Performance-Monitoring

Für ein Voting-System wichtig:
* Antwortzeiten der Services (Bürger erstellen, Vote casten)
* Verzögerungen bei Repositories (InMemoryRepo → später DB)

Ein AOP-Aspect könnte messen:
* Wie lange benötigt registerVote()?
* Wie lange createVoter()?
* Wie lange dauert Einlesen des Polls?

## 4. Umsetzung: Logging-AOP (Siehe [PR#30](https://github.com/MSE25Team1/eVote/pull/30))

### Überblick

Zwei Aspects implementieren **Cross-Cutting Concerns** für strukturiertes Logging:

#### LoggingAspect - Exception-Logging

```java
@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* evote.*.application.*Service.*(..))")
    public void logBeforeServiceMethod(JoinPoint joinPoint) { ... }

    @AfterThrowing(pointcut = "execution(* evote.*.application.*Service.*(..))", 
                   throwing = "error")
    public void logServiceErrors(JoinPoint joinPoint, Throwable error) { ... }
}
```

#### RequestLoggingAspect - HTTP-Request-Logging

```java
@Aspect
@Component
public class RequestLoggingAspect {
    @Before("execution(* evote.*.infrastructure.web.*Controller.*(..))")
    public void logBeforeControllerMethod(JoinPoint joinPoint) { ... }

    @After("execution(* evote.*.infrastructure.web.*Controller.*(..))")
    public void logAfterControllerMethod(JoinPoint joinPoint) { ... }
}
```

#### Loging-Output Beispiel:

```log
# requests.log
2025-12-02 00:24:47 - [REQUEST START] POST /api/voter - Method: create - Args: [VoterCreateRequest[name=NameRequest[vorname=Max, nachname=Mustermann], email=max.mustermann@example.org2, adresse=AdresseRequest[strasse=Musterstraße 12, plz=12345, ort=Musterstadt], wahlkreis=101]]
2025-12-02 00:24:47 - [REQUEST END] POST /api/voter - Method: create - Duration: 3ms

# Konsole
2025-12-02 00:24:47 [http-nio-8080-exec-2] INFO  evote.requests - [REQUEST END] POST /api/voter - Method: create - Duration: 3ms

# error.log
2025-12-02 00:24:47 [http-nio-8080-exec-2] ERROR evote.errors - Fehler in VoterService.create: Ungültige E-Mail-Adresse: max.mustermann@example.org2
java.lang.IllegalArgumentException: Ungültige E-Mail-Adresse: max.mustermann@example.org2
	at evote.buergerverwaltung.domain.valueobjects.Email.<init>(Email.java:7)
        ...
```

### AOP-Konzepte

| Konzept | Umsetzung |
|---------|-----------|
| **Cross-Cutting Concern** | Logging durchschneidet Services & Controller |
| **Pointcut** | `execution(* evote.*.application.*Service.*(..))` & `execution(* evote.*.infrastructure.web.*Controller.*(..))` |
| **Advice-Typen** | `@Before`, `@After`, `@AfterThrowing` |
| **Weaving** | Compile-time via AspectJ (konfiguriert in `pom.xml`) |
| **Join Point** | Methoden-Aufrufe in Service & Controller |

**Ergebnis:** Automatisches Logging ohne Code-Änderungen in Services/Controllern.

## 5. LLM-Einsatz für AOP: AOP-Integration für Transaktionsmanagement

### Kontext

Der LLM identifizierte **Transaktionalität** als Cross-cutting Concern und empfahl ein Staging-Pattern mit ThreadLocal für InMemory-Repositories, kombiniert mit `@Transactional`-Annotation.

### LLM-Empfehlung

- `@Transactional` auf `VoteService.create()` zur zentralen Transaktionsverwaltung
- Komplexe `TransactionalInMemoryRepositories` mit separaten `committed` und `staged` Maps
- `TransactionSynchronization` Callbacks für Commit/Rollback-Szenarien
- Umfangreiche Test-Suite (~400 Zeilen)

**Bewertung:** Technisch korrekt, aber praktisch ineffizient.

### Kritische Reflexion

Die Implementierung offenbarte fundamentale Probleme:

1. **Redundante Komplexität:** InMemory-Repositories duplizieren Hibernate-Funktionalität
2. **Begrenzte Lebensdauer:** Nur für Entwicklungsphase relevant
3. **Migration-Overhead:** Code wird bei JPA/Hibernate-Wechsel obsolet

### Pragmatische Entscheidung

**TransactionalInMemoryRepositories werden NICHT implementiert.**

**@Transactional wird für JPA/Hibernate-Phase reserviert.**

#### Begründung

- **YAGNI-Prinzip:** 400 Zeilen Code für 3 Monate Entwicklung nicht wirtschaftlich
- **Migration-First:** JPA + PostgreSQL werden ohnehin kommen
- **Progressive Enhancement:** Einfach mit InMemory starten, später optimieren

### Learnings

1. Technische Korrektheit ≠ praktische Notwendigkeit
2. Feature-Lebensdauer in Architektur-Entscheidungen berücksichtigen
3. AOP strategisch für langfristige Concerns nutzen

### Ausblick

Bei eier eventuellen Migration zu **JPA 3.0 + Hibernate + PostgreSQL**: (oder ander DB, vermutlich nicht im Rahmen)
- `@Transactional` wird unmittelbar aktiviert
- Hibernate übernimmt Transaktionsverwaltung automatisch
- **Zero-Code-Change** dank AOP

**Fazit:** LLM-Analyse war wertvoll für Ideenfindung, kritische Eigenanalyse führte aber zu besserer, pragmatischerer Lösung.
