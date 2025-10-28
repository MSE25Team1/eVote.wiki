# UML & OOD(DDD)

## 1. Eventstorming

// Bild einfügen Event Storming

Die wesentlichen Events:
* Bürger registriert: Ein neuer Bürger wird in das System aufgenommen.
* Abstimmung erstellt: Abstimmung wird aufgesetzt mit Fragen / Zeitraum.
* Bürger zur Abstimmung freigeschaltet: Bürger wurde verifiziert.
* Benutzerstimme abgegeben: Benutzer hat Auswahl getroffen.
* Abstimmungsergebnis berechnet: Abstimmungsergebnis wird berechnet zu Zeitpunkt X.
* Abstimmungsergebnis publiziert: Ergebnis wird nach Ablauf des Zeitraums veröffentlicht.

## 2. Domänenmodell erstellen (Abb. 1: Klassendiagramm nach DDD) NOCH HINZUFÜGEN

**Kern-Entitäten:**
* Bürger (id: String, name: String, adresse: String, teilgenommeneAbstimmungen: String, verifizierung: bool)
* Admin (id: String, name: String, verwaltungsbereich:String)
* Abstimmung (id: String, titel: String, fragen: String)
* Stimme (id: String, bürger: fk, abstimmung: fk, string gewählte option)
* Abstimmungsergebnis (pollId: String, ergebnisId: String, gesamtStimmen: number, gültigeStimmen: number, ungültigeStimmen: number ect.)

// Domänenmodell einfügen

## 3. Bounded-Kontexts:
    
Admin ist nicht im Bounded-Kontext erwähnt. Dieser hat seinen eigenen Kontext.

// Bounded-Kontext Diagramm einfügen
    
Bürgerverwaltung (Bürger) -- wird frei geschaltet -->
Pollmanagement (Abstimmung) -- erhält -->
Voting-Kontext (Stimme) -- führt zu -->
Wahlergebnis (Abstimmungsergebnis)

**Bounded Contexts identifizieren:**

Die Domäne des eVotes lässt sich in verschiedene Bounded Contexts unterteilen:

* Bürgerverwaltung: Verwaltung von Bürgerdaten (Registrierung, Erfassung /Aktualisierung der Daten, Löschen von Daten ect.).
Stellt sicher, dass ein Bürger nur einmal registriert und nur nach Verifikation freigeschaltet wird-
* Pollmanagement: Verwaltung von verschiedenen Abstimmungen.
Validiert Start und Endzeitraum und erlaubt Stimmen nur im aktiven Zustand
* Voting-Kontext: Erfassung der Stimmen der Bürger.
Garantiert Ein Bürger darf pro Abstimmung nur eine gültige Abstimmung abgeben.
* Wahlergebnis: Berechnen der Gesamtstimmen.
Berechnet: Gesamt- , gültige und ungültige Stimmen

## 4. Entitäten und Aggregates

**Bürgerverwaltung:**
    Entität: Bürger
    Aggregate: Bürger (Enthält Daten wie Name, Adresse, Geburtsdatum, teilgenommeneAbstimmungen, Verifizierungsstatus, Id-Nummer)

**Pollmanagement:**
    Entität: Poll
    Aggregate: Poll (Enthält Daten zur Abstimmung wie Art/Titel der Abstimmung, Abstimmungszeitraum, Abstimmunsgstaus,)

**Voting:**
    Entität: Stimme
    Aggregate: Stimme (Enthält alle Daten zu Stimme, wie die ausgewählte Option und die zugehörige Abstimmung)

**Wahlergebnis:**
    Entität: Wahlergebnis
    Aggregate: Wahlergebnis (Enthält die summierten Stimmenanzahl je Option und Anzahl der Enthaltungen zu einem Zeitpunkt X)

## 5. Domain Services und Repositories

**Domain Services:**

BürgerService: Registriert neue Bürger, verifiziert Identität, prüft Wahlberechtigung.
Poll (-Management) Service: Erstellt und verwaltet Abstimmungen, kontrolliert Abstimmungsstatus, schaltet Bürger zu Abstimmung frei (Berechtigung)

Voting Service: Nimmt Stimmen entgegen, prüft Gültigkeit, speichert Stimmen (hasVoted())

Ergebnis Service: zählt Stimmen, rechnet zusammen und veröffentlicht das Ergebnis

**Repositories:**

Bürger Repository: Verwaltet die Persistenz der Bürgerdaten

```Bürger Repository
findCitizenById(String id) 
findAll()
saveCitizen(Patient patient)
```

Poll Repository:

```Poll Repository
findById(String id), findAktiveAbstimmungen(), save(Abstimmung abstimmung)
```

Voting Repository:

```Voting Repository
findByAbstimmung(String abstimmungId), existsByBürgerAndAbstimmung(String bürgerId, String abstimmungId), save(Stimme stimme)
```

Ergebnis Repository: Verwaltet die Persistenz der (Ergebnis-) Daten

```Ergebnis Repository
findResultById(String id)
saveResult(Patient patient)
```

## 6. Implementierungsstrategie

### 1. Test-first-Ansatz (TDD): 
Zurerst schreiben wir Unit Tests für die zentralen Geschäftregeln und ihren Aggregatzuständen. Ziel ist es sicherzustellen, dass jede Domänenlogik korrekt funktioniert, bevor Implementierungen entstehen.

**Beispiel für Testfälle:**
* Bürger-Aggregat: Bürger darf nur mit gültiger Adresse erstellt werden `(adresse != null && adresse.length > 5)`
Bürger kann erst abstimmen, wenn er freigeschaltet ist.

* Poll-Aggregat: Poll darf nur erstellt werden, wenn Startdatum kleiner als Endatum ist. Nur berichtigte Stimmen werten.

* Voting Service: Bürger kann nur eine oder keine Stimme pro Abstimmung:
  - Ist Stimme gültig
  - Doppelte Stimmen führen zu einer Exception
  - Poll-Result Service
  - Stimmen werden gezählt 
  - gültig / ungültig unterschieden 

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

Jede Entität (Bürger, Poll, Voting, Poll-Result) als eigene Java-Klasse implementieren. Aggregate kapseln interne Businesslogik

* Auf Basis der Tests werden die Entitäten nach der Reihe erstellt und gegen die Tests validiert

### 3. Domain Services umsetzen
Nach stabilen Aggregaten werden dann die Services erstellt, die vor allem die Logik über mehrere Aggregate hinweg abbilden: 
    
* Jeder Service ruft die entsprechenden Repositories auf und erzwingt die zuvor getesteten Regeln.

### 4. Repositories umsetzen
Mittels JPA wird eine Anbindung an eine Datenbank umgesetzt, um Aggregatszustände persistent speicherbar und abrufbar zu machen.

### 5. Refactoring / Coding Standards: SAUBERER WARTBARER CODE nach DDD-Regeln uvm :P Clean Code philosophie leben <3<3