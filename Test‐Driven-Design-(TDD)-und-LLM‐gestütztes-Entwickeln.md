# Advanced Java, Test-Driven Design (TDD) und LLM-gestütztes Entwickeln

## 1. Review der Implementierungsstrategie

### Angenommene LLM-Vorschläge

**1. Aggregate-Invarianten strikt in Aggregate-Roots kapseln**
- Poll.recordVote() und Voter.markVoted() sind die einzigen Methoden, um Zustand zu ändern
- Begründung: DDD-Kernprinzip; verhindert inkonsistente Zustände strukturell

**2. Application/Transactional Services mit Unit-of-Work Pattern**
- VoteService.castVote() lädt Aggregate, führt Änderungen durch, speichert atomar in einer Transaktion
- Begründung: Verhindert das Problem, dass addVote() ohne darauffolgendes Save aufgerufen wird

**3. Separater `Authentication` Bounded Context mit `AuthContext` Interface**
- Statt separate AuthAdapter pro BC (VoterAuthAdapter, AdminAuthAdapter) → ein zentrales `AuthContext`-Interface
- Alle BCs (Bürgerverwaltung, Adminverwaltung, Stimmvergabe) injizieren das gleiche `AuthContext`
- `KeycloakAuthAdapter` implementiert `AuthContext` einmalig; Rollen-Mapping (Voter/Admin) erfolgt zentral
- Begründung: Keine Code-Duplikation; konsistente Auth-Policy über alle BCs; leichte Migration (z.B. zu OAuth2, OIDC) möglich

### Abgelehnte LLM-Vorschläge

**1. Vote als Child-Entity von Poll**
- Abgelehnt: Vote bleibt eigenständiges Aggregat mit eigenem Repository
- Begründung: Bessere Skalierbarkeit, unabhängige Vote-Validierung/Verschlüsselung, bessere Nebenläufigkeitskontrolle

### Kritisch diskutiert: Wahlgeheimnis & Vote-Voter-Tracking

**Problem erkannt:** Das LLM schlug vor, `voteRepo.findByPollAndVoter()` zu implementieren, um Double-Voting zu verhindern. Dies widerspricht jedoch dem Wahlgeheimnis — Votes dürften nicht dauerhaft mit Voter-IDs verknüpft sein.

**MVP-Lösung (gewählt): Voter-Poll-Zuordnung statt Voter-Vote-Zuordnung**
- `Vote` enthält niemals `voterId` → vollständige Anonymität der Abstimmungen
- `Voter.markVoted(pollId)` registriert nur, dass dieser Voter an THIS Poll teilgenommen hat
- Double-Vote-Prävention: `VoteService.castVote()` prüft `voter.hasVoted(pollId)` vor Abgabe
- **Vorteil:** Keine Vote-Voter-Tracking möglich; Vote-Aggregate bleibt vollständig anonym

**Erweiterte Ansätze (Zukunft):**

**3. Zero-Knowledge Proofs (ZKP)** ⭐ *Von LLM empfohlen für Post-MVP*
- **Konzept:** Voter beweist "ich bin berechtigt & habe noch nicht abgestimmt" *ohne* Identität offenzulegen
  - Prover: "Ich kenne einen Private-Key der zu diesem Voter passt, UND dieser Voter hat nicht für Poll#42 abgestimmt"
  - Verifier: Bestätigt den Beweis, ohne Private-Key oder Voter-ID zu lernen
- **Vote-Struktur:** `Vote` enthält nur `zkProof`, `pollId`, `optionId` — keinerlei Voter-Referenz
- **Double-Vote-Schutz:** ZK-Credential als Single-Use-Token; Nach Verwendung in Nullifier-Liste (ohne PII)
- **Beispiel-Protokoll:** Bulletproofs, Schnorr-Protokoll mit Commitments
- **Vorteile:** Maximale Anonymität + kryptographische Verifikation
- **Nachteile:** Komplexe Kryptografie, Performance-Overhead, Entwicklungszeit

**Gewählte Implementierungsstrategie für MVP:**
- **Phase 1 (Aktuell):** Voter-Poll-Zuordnung (local state in Voter.votes[])
- **Phase 2 (Post-MVP):** ZKP-Protokoll mit Nullifier-Set

---

### Wichtigste Domain-Events

**VoterRegistered**
```
{ voterId, name, district, registeredAt }
```
→ Erzeugt nach erfolgreichem Voter-Commit; triggert Bestätigungsmail

**VoteCast**
```
{ voteId, pollId, voterId, optionId, timestamp, correlationId }
```
→ Erzeugt nach erfolgreichem Vote-Commit; idempotent via correlationId

---

### Angepasstes Bounded-Context-Modell

```
     ┌──────────────────────────────────────────────────────────────────┐
     │              Authentication (BC)                                 │
     │  ┌────────────────────────────────────────────────────────────┐  │
     │  │   AuthContext (Interface - Domain Service)                 │  │
     │  │   ├─ authenticate(token): void                             │  │
     │  │   ├─ authenticatedId(): String                             │  │
     │  │   ├─ hasRole(role: String): boolean                        │  │
     │  │   └─ getRoles(): Set<String>                               │  │
     │  └────────────────────────────────────────────────────────────┘  │
     │  ┌────────────────────────────────────────────────────────────┐  │
     │  │   KeycloakAuthAdapter implements AuthContext (ACL)         │  │
     │  │   ├─ Validiert Token via Keycloak                          │  │
     │  │   ├─ Mappt Keycloak-Rollen zu Domain-Rollen (Voter/Admin)  │  │
     │  │   └─ Entkopplung: leichte Migration zu OAuth2/OIDC möglich │  │
     │  └────────────────────────────────────────────────────────────┘  │
     └──────────────────────────────────────────────────────────────────┘
                    ▲                                        ▲
             uses   │                                        │  uses
                    │                                        │
┌────────────────────────────────────────┐   ┌────────────────────────────────────────┐
│       Bürgerverwaltung (BC)            │   │    Adminverwaltung (BC) [Optional]     │
│  ┌──────────────────────────────────┐  │   │  ┌──────────────────────────────────┐  │
│  │  Voter (Aggregate-Root)          │  │   │  │  Admin (Aggregate-Root)          │  │
│  │  - voterId, name, district, ...  │  │   │  │  - adminId, name, permissions... │  │
│  │  + register() / verify() / ...   │  │   │  │  + createPoll() / verifyVoter()  │  │
│  └──────────────────────────────────┘  │   │  └──────────────────────────────────┘  │
│  VoterRepository (Interface)           │   │  AdminRepository (Interface)           │
│  JpaVoterRepository                    │   │  JpaAdminRepository                    │
└────────────────────────────────────────┘   └────────────────────────────────────────┘
                 │                                              │
                 │ publishes VoterRegistered                    │ publishes PollCreated
                 │                                              │
                 └──────────────────────┬───────────────────────┘
                                        ▼
            ┌─────────────────────────────────────────────────────────┐
            │   Abstimmungsverwaltung (BC)                            │
            │  ┌──────────────────────────────────────────────────┐   │
            │  │  Poll (Aggregate-Root)                           │   │
            │  │  - pollId, title, options[], startDate, endDate  │   │
            │  │  + recordVote(optionId) / isOpen() / close()     │   │
            │  │  + getEligibleVoterCount() / getTotalOptions()   │   │
            │  └──────────────────────────────────────────────────┘   │
            │  PollRepository (Interface)                             │
            │  JpaPollRepository                                      │
            └─────────────────────────────────────────────────────────┘
                        │ publishes VoteCast                     │ publishes PollEnded
                        ▼                                        │ 
              ┌────────────────────────────────────────┐         │    
              │   Stimmvergabe (BC)                    │         │    
              │  ┌──────────────────────────────────┐  │         │   
              │  │  Vote (Aggregate-Root) - ANONYM  │  │         │    
              │  │  - voteId, pollId, optionId,...  │  │         │    
              │  │  + cast() / validate()           │  │         │    
              │  └──────────────────────────────────┘  │         │    
              │  VoteService (Application Service)     │         │    
              │  ├─ castVote(pollId, optionId)         │         │    
              │  VoteRepository (Interface)            │         │    
              │  JpaVoteRepository                     │         │    
              └────────────────────────────────────────┘         │
                                                                 ▼   
┌─────────────────────────────────────────────────────────────────────────┐
│   Auszählung (BC)                                                       │
│   (Event-getrieben: subscribes PollEnded + konsumiert VoteCast-Daten)   │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  Result (Aggregate-Root)                                         │   │
│  │  - resultId, pollId, optionDistribution[], abstentions, invalid  │   │
│  │  + calculate() / publish()                                       │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│  ResultCalculationService (Application Service)                         │
│  ├─ calculateResults(pollId)                                            │
│  │  └─ @EventListener: subscribes PollEnded-Event                       │
│  │  └─ queries: Poll (für eligible Voter) + Votes (findByPollId)        │
│  │  └─ compute: gültig / ungültig / Enthaltungen                        │
│  │  └─ publishes: ResultCalculated-Event                                │
│  ResultRepository (Interface)                                           │
│  JpaResultRepository                                                    │
└─────────────────────────────────────────────────────────────────────────┘
```

### BC-Beziehungen und Datenfluss (Event-getrieben)

| Beziehung | Grund | Datenfluss |
|-----------|-------|-----------|
| **Bürgerverwaltung → Abstimmung** | Admin/Voter-Events triggern Poll-Lifecycle | `VoterRegistered` → Poll.validateEligibility() |
| **Abstimmung → Stimmvergabe** | Votes gehören zu einer Poll; müssen auf Zulässigkeit geprüft werden | `pollId` referenziert Poll; VoteService validiert Poll.isOpen() |
| **Abstimmung → Auszählung (Event-getrieben)** | Poll publiziert `PollEnded` am Zeitpunkt endDate | `PollEnded(pollId, endDate)` → ResultCalculationService.calculateResults(pollId) |
| **Stimmvergabe → Auszählung (Query)** | Result braucht die abgegebenen Votes zur Berechnung | ResultCalculationService queriert voteRepository.findAllByPollId(pollId) |
| **Keine Vote-ID in Result** | Votes bleiben anonym; Result zählt nur Aggregationen | Result enthält: `{ pollId, optionDistribution[option→count], abstentions, invalidVotes }` |

---

### Aktualisierte Implementierungsstrategie (TDD-fokussiert)

Nach Originalstrategie aus Übung 3, aber mit Verbesserungen:

**Phase 1: TDD - Aggregate-Tests schreiben (vor Code)**
```java
@Test
void voterCanOnlyVoteIfVerified() {
    Voter voter = new Voter("id1", "Max", "district1");
    assertThrows(IllegalStateException.class, () -> voter.markVoted(poll1Id));
    voter.verify();
    voter.markVoted(poll1Id); // OK
}

@Test
void voterCanVoteOnlyOncePerPoll() {
    Voter voter = new Voter(...);
    voter.verify();
    voter.markVoted(poll1Id);
    assertThrows(IllegalStateException.class, () -> voter.markVoted(poll1Id));
}

@Test
void pollCanRecordVoteOnlyWhenOpen() {
    Poll poll = new Poll(..., now, tomorrow);
    poll.recordVote("voter1", "option1"); // OK
    poll.close();
    assertThrows(IllegalStateException.class, () -> poll.recordVote(...));
}
```

**Phase 2: Aggregate implementieren (in-memory)**
- Voter, Poll, Vote, Result als POJOs mit Geschäftslogik
- Alle Tests grün → strikte Invarianten enforced

**Phase 3: Repository-Interfaces + InMemory-Implementierung**
- VoterRepository, PollRepository, VoteRepository als Interfaces
- InMemoryVoterRepository für Tests

**Phase 4: Application Services (Unit-of-Work) testen**
```java
@Test
void castVoteAtomic() {
    VoteService service = new VoteService(voterRepo, pollRepo, voteRepo);
    
    String voteId = service.castVote("voter1", "poll1", "option1");
    
    Vote cast = voteRepo.findByVoteId(voteId).orElseThrow();
    assertTrue(voterRepo.findById("voter1").hasVoted("poll1"));
    assertEquals("poll1", cast.getPollId());
    assertEquals("option1", cast.getOptionId());
    assertNotNull(cast.getCastAt());
}

@Test
void voterCannotVoteTwiceOnSamePoll() {
    VoteService service = new VoteService(voterRepo, pollRepo, voteRepo);
    service.castVote("voter1", "poll1", "option1");
    
    // Zweiter Versuch sollte fehlschlagen, da voter1 bereits für poll1 markiert
    assertThrows(IllegalStateException.class, () -> 
        service.castVote("voter1", "poll1", "option2")
    );
}
```

**Phase 5: JPA-Adapter + Persistenz**
- JpaVoterRepository, JpaPollRepository, JpaVoteRepository

**Phase 6: Refactoring & Standards**
- Clean Code, DDD-Prinzipien, Dokumentation

---

### Neu recherchierte Fachbegriffe

| Begriff | Definition | Relevanz für eVote |
|---------|-----------|-------------------|
| **Unit-of-Work Pattern** | Architektur-Pattern, der alle Änderungen an Objekten innerhalb einer Geschäfts-Operation in einer einzigen Transaktion sammelt | Verhindert verlorene Updates; atomare Persistierung kritisch für Wahlsystem |
| **Anti-Corruption Layer (ACL)** | Design-Pattern, das die Domäne durch einen Adapter vor externer Komplexität schützt | Entkopplung von Keycloak; erlaubt spätere Migration ohne Domain-Änderungen |
| **Aggregate-Root (AR)** | Oberste Entity eines Aggregates; Einstiegspunkt für alle Zugriffe | Nur über AR können Invarianten verwaltet werden; nur ARs erhalten Repositories |
| **Idempotenz** | Eigenschaft einer Operation: mehrfache Ausführung mit gleicher Eingabe hat denselben Effekt wie einmalige | castVote mit gleicher correlationId sollte nie zu Duplikat-Votes führen |
| **Transactional Application Service** | Service-Klasse, die Geschäftslogik orchestriert, Unit-of-Work startet/committet und Domain-Events publiziert | Unterschied zu Domain Service (nur Logik) oder Repository (nur Persistenz) |


## 2. Testfälle mit LLM generieren und validieren

Alle relevanten Tests sind abgedeckt, allerdings gibt es einige redundante Tests, bzw. Tests die zusammen gefasst werden könnten (bspw. auf leere Strings zusammenfassen, anstatt jedes mal einen neuen Test zu schreiben). 
Ebenso wurden zu wenige Edge-Cases abgebildet (bspw. längere oder mehrere Vornamen bzw. Nachnamen)

Beispiele:
```
@Test
void emptyHouseNumber_shouldThrowException() {
    assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "", "", "12345", "Stadt"));
}

@Test
void emptyFields_shouldThrowException() {
    assertThrows(IllegalArgumentException.class, () -> new Adresse("", "", "", "", ""));
}

```

### 3. Implementierung der Domänenlogik






