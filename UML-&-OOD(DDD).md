# UML & OOD(DDD)

## 1. Eventstorming

### Erste Eventstorming Session mit grober Einteilung / Sortierung in Bounded Contexts:
<img width="703" height="629" alt="Eventstorming" src="https://github.com/user-attachments/assets/4f357ab0-2752-4fb7-8207-858bb3223c8a" />

Die wesentlichen Events:
* Bürger registriert: Ein neuer Bürger wird in das System aufgenommen.
* Abstimmung erstellt: Abstimmung wird aufgesetzt mit Fragen und einem Zeitraum.
* Bürger zur Abstimmung freigeschaltet: Bürger wird verifiziert.
* Bürgerstimme abgegeben: Bürger hat Auswahl getroffen.
* Abstimmungsergebnis berechnet: Abstimmungsergebnis wird berechnet zu einem Zeitpunkt X.
* Abstimmungsergebnis publiziert: Ergebnis wird nach Ablauf des Zeitraums veröffentlicht.

## 2. Domänenmodell erstellen

**Kern-Entitäten:**
* Bürger (id: String, name: String, adresse: String, teilgenommeneAbstimmungen: String, verifizierung: bool)
* Admin (id: String, name: String, verwaltungsbereich:String)
* Abstimmung (id: String, titel: String, fragen: String)
* Stimme (id: String, bürger: fk, abstimmung: fk, string gewählte option)
* Abstimmungsergebnis (pollId: String, ergebnisId: String, gesamtStimmen: number, gültigeStimmen: number, ungültigeStimmen: number ect.)

### Klassendiagramm nach DDD:
![eVote-Klassendiagramm-Page-2](https://github.com/user-attachments/assets/2c583649-10bd-45ff-b1c3-69df59f2e455)

## 3. Bounded-Kontexts:
    
Der Admin ist kein Teil der unten aufgeführten Bounded-Kontext. Der Admin bildet einen eigenen Kontext.

// Bounded-Kontext Diagramm einfügen
    
Bürgerverwaltung (Bürger) -- wird frei geschaltet -->
Pollmanagement (Abstimmung) -- erhält -->
Voting-Kontext (Stimme) -- führt zu -->
Wahlergebnis (Abstimmungsergebnis)

**Bounded Contexts identifizieren:**

Die Domäne des eVotes lässt sich in mehrere Bounded Contexts unterteilen:

* Bürgerverwaltung: Verwaltet Bürgerdaten (Registrierung, Aktualisierung, Löschung ect.)
Stellt sicher, dass jeder Bürger nur einmal registriert wird und erst nach erfolgreicher Verifikation freigeschaltet ist.
* Pollmanagement: Verwaltung von verschiedenen Abstimmungen (Polls).
Validiert Start- und Endzeitraum und erlaubt die Stimmenabgabe nur im aktiven Zeitraum.
* Voting-Kontext: Erfasst die Stimmen der verifizierten Bürger.
Sichert ab, dass jeder Bürger pro Abstimmung nur eine gültige Stimme abgiebt.
* Wahlergebnis: Berechnet die Gesamtergebnisse pro Abstimmung.
Berechnet und unterschiedet zwischen Gesamt- , gültigen und ungültigen Stimmen sowie Enthaltungen.

## 4. Entitäten und Aggregates

**Bürgerverwaltung:**
    Entität: Bürger
    Aggregate: Bürger (enthält Daten wie Name, Adresse, Geburtsdatum, teilgenommeneAbstimmungen, Verifizierungsstatus, ID-Nummer)

**Pollmanagement:**
    Entität: Poll
    Aggregate: Poll (Enthält Daten zur Abstimmung wie Art/Titel der Abstimmung, Abstimmungszeitraum, Abstimmunsgstaus,)

**Voting:**
    Entität: Stimme
    Aggregate: Stimme (Enthält alle Daten zur Stimme, wie die ausgewählte Option und die zugehörige Abstimmung)

**Wahlergebnis:**
    Entität: Wahlergebnis
    Aggregate: Wahlergebnis (Enthält die summierten Stimmenanzahl je Option und Anzahl der Enthaltungen zu einem Zeitpunkt X)

## 5. Domain Services und Repositories

**Domain Services:**

Bürger-Service: Registriert neue Bürger, verifiziert die Identität und prüft die Wahlberechtigung.

Poll-Service: Erstellt und verwaltet Abstimmungen, kontrolliert den Abstimmungsstatus und schaltet berechtigte Bürger zu Abstimmung frei.

Voting-Service: Nimmt Stimmen entgegen, prüft ihre Gültigkeit und speichert sie.

Ergebnis-Service: Zählt und aggregiert Stimmen, berechnet das Gesamtergebnis und veröffentlicht das Ergebnis.

**Repositories:**

Bürger Repository: Verwaltet die Persistenz der Bürgerdaten

```Bürger Repository
findeBürgerMitId(String id) 
findeAlle()
speicherBürger(Bürger bürger)
```

Poll Repository:

```Poll Repository
findeMitId(String id), findeAktiveAbstimmungen(), speicher(Abstimmung abstimmung)
```

Voting Repository:

```Voting Repository
findeMitAbstimmung(String abstimmungId), existiertBürgerUndAbstimmung(String bürgerId, String abstimmungId), speichern(Abstimmung abstimmung)
```

Ergebnis Repository: Verwaltet die Persistenz der (Ergebnis-) Daten

```Ergebnis Repository
findeErgebnisMitId(String id)
speicherErgebnis(Bürger bürger)
```

## 6. Implementierungsstrategie

### 1. Test-first-Ansatz (TDD): 
Zurerst werden Unit Tests für die zentralen Geschäftsregeln und Aggregatzuständen geschrieben. Das Ziel ist es sicherzustellen, dass jede Domänenlogik korrekt funktioniert, bevor Implementierungen erfolgen.

**Beispiel für Testfälle:**

* Bürger-Aggregat: Bürger darf nur mit gültiger Adresse erstellt werden `(adresse != null && adresse.length > 5)`
Bürger kann erst abstimmen, wenn er verifiziert/freigeschaltet ist.

* Poll-Aggregat: Poll darf nur erstellt werden, wenn das Startdatum kleiner als das Enddatum ist. Nur berichtigte Stimmen werden gewertet.

* Voting Service: Ein Bürger kann nur eine oder keine Stimme pro Abstimmung abgeben:
  - Ist Stimme gültig
  - Doppelte Stimmen führen zu einer Exception
  - Poll-Result Service
  - Stimmen werden gezählt und als gültig / ungültig klassifiziert 

**Beispiel (JUnit-Test)**

```JUnit-Test Beispiel
@Test
void  throwsExceptionOnInvalidAddress(){
    assertThrows(IllegalArgumentException.class, () -> 
    new Bürger ("1", "Max Mustermann, "" )
);
}
```

### 2. Entitäten und Aggregates umsetzen: 

Jede Entität (Bürger, Poll, Stimme, Wahlergebnis) wird als eigene Java-Klasse umgesetzt. Aggregate kapseln ihre interne Businesslogik. **Die Implementierung erfolgt schrittweise anhand der bestehenden Tests.**

### 3. Domain Services umsetzen
Nach stabilen Aggregaten werden dann die Services umgesetzt. 
Sie koordinieren vor allem die Logik über mehrere Aggregate hinweg und greifen auf Repositories zu um die Geschäftsregeln durchzusetzen.

### 4. Repositories umsetzen
Mittels JPA werden die Repositories mit einer Datenbank verbunden, um Aggregatzustände dauerhaft speichern und abrufen zu können.

### 5. Refactoring / Coding Standards: 
Ebenso wird der Code refaktoriert und gemäß DDD- und Clean-Code-Prinzip gestaltet. Mit einem Fokus auf Lesbarkeit, Wartbarkeit und klare Verantwortlichkeiten.