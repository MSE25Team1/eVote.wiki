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
Beispiele, die Logging benötigen würden:
* jeder API-Call (z. B. POST /api/voter in createVoter )
* jede Stimmabgabe
* jeder Fehler in Command-Handlern
* Starten des Servers (server.js loggt aktuell schlicht "http://localhost:3000")

### b) Validierung & Security Checks
Beispiele:

Voter-Eingaben im Backend (Name, Adresse, E-Mail aus buerger-create.js → createVoter im Backend)

Identitätsprüfung beim Stimmen (voterId aus voting001.html)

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
* Diese Checks sind übergreifend, aber gehören nicht zur Fachlogik einer Abstimmung oder Bürgerregistrierung → klassisches AOP.


### c) Exception Handling

Überall im Code finden sich Muster wie:

try { … } catch(e) { renderError("…") }


(z. B. in buerger-create.js )

Auf dem Server (Spring) wäre es perfekt:

zentraler @ControllerAdvice

AOP-Aspekt, der Exceptions abfängt, loggt und als API-Fehler mappt



### d) Performance-Monitoring

Für ein Voting-System wichtig:

Antwortzeiten der Services (Bürger erstellen, Vote casten)

Verzögerungen bei Repositories (InMemoryRepo → später DB)

Ein AOP-Aspect könnte messen:

Wie lange benötigt registerVote()?
Wie lange createVoter()?
Wie lange dauert Einlesen des Polls?


### e) Auditing

Ein Wahlsystem braucht Audit Trails:

wer hat wann einen Bürger registriert

wann wurde eine Stimme abgegeben (ohne Option offenzulegen)

wann wurde ein Poll geschlossen

Auditing zieht sich quer durch alle Domain-Events:

VoterRegisteredEvent

VoteCastEvent

PollEndedEvent

→ ideal für AOP, da überall gleicher Mechanismus.




## 2. Wiederholende Funktionalitäten im Projekt
Frontend Wiederholungen (sichtbar in euren JS-Modulen)
### a) Fehleranzeigen / Erfolgsmeldungen

In dom.js habt ihr:

renderSuccess()

renderError()

Das ist bereits eine „Mini-Form von Aspekt-Auslagerung“ – ein zentrales Cross-cutting Pattern.

b) Fetch-Calls

Beispiel: createVoter in voterApi.js:

POST

JSON-Header

Fehlerhandling
→ kommt in fast jeder API-Funktion vor.

### c) Navigations-Events

Beispiel profilBtn in login.js fragt Navigation aus vielen Stellen ab.

Backend Wiederholungen (Java/Spring)

Basierend auf euren JavaKLassen wie:

VoterService

VoterRepository

PollRepository

PollEndedEvent

VoterAssembler

Wiederholungen:

Validierungslogik

Error-Handling

Logging

Berechtigungsprüfungen (z. B. darf voten?)

Repository-Operationen tracken

→ absolut typische AOP-Kandidaten

## 3. Potenzielle AOP-Anwendungsfälle in eurem eVote-System
### 1) Logging-Aspekt (empfohlen umzusetzen)

Z. B. Spring AOP:

@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* evote..*(..))")
    public void logBefore(JoinPoint jp){
        System.out.println("CALL: " + jp.getSignature());
    }

    @AfterThrowing(value="execution(* evote..*(..))", throwing="ex")
    public void logError(JoinPoint jp, Exception ex){
        System.err.println("ERROR in " + jp.getSignature() + ": " + ex.getMessage());
    }
}


🔍 Warum perfekt?

reduziert massiv Wiederholungen

verschmutzt die Fachlogik nicht

liefert genau, was Lehrprojekt verlangt

2) Validierungs-Aspekt

Statt überall:

if(email invalid) throw new IllegalArgumentException


kann man einen Validator-Aspekt nutzen, der z. B. alle DTOs prüft.

Bsp.: createVoter(d) ➝ DTO Validation.

### 3) Security-Aspekt

Prüft:

ob Session existiert

ob voterId korrekt

ob voter bereits abgestimmt hat

→ vor jedem Vote-Service-Call.

4) Performance-Aspekt

Misst Dauer und loggt sie:

@Around("execution(* evote..*(..))")
public Object measure(ProceedingJoinPoint pjp) throws Throwable {
    long t1 = System.currentTimeMillis();
    Object result = pjp.proceed();
    long t2 = System.currentTimeMillis();
    System.out.println(pjp.getSignature() + " took " + (t2-t1) + "ms");
    return result;
}

### 5) Event-Auditing-Aspekt

Für Domain-Events wie VoteCastEvent oder VoterRegisteredEvent.

Statt in jedem Service:

auditService.write(event)


→ AOP fängt alle ApplicationEventPublisher.publishEvent()-Calls ab.