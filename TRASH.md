# Advanced Java, Test-Driven Design (TDD) und LLM-gestütztes Entwickeln
Sehr gerne! Hier findest du vollständige Testklassen für die Value-Objects Adresse und Name sowie für die Entität Buerger.
Jede Testklasse enthält Happy-Path-, Edge-Case- und Negative-Tests.
Die Imports sind vollständig, sodass du die Klassen direkt in dein Projekt übernehmen kannst.

1. AdresseTest.java
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class AdresseTest {

    // Happy-Path
    @Test
    void validAdresse_shouldCreateAdresseObject() {
        assertDoesNotThrow(() -> new Adresse("Musterstraße", "12a", "EG rechts", "12345", "Musterstadt"));
    }

    // Edge-Cases
    @Test
    void minimalValidFields_shouldCreateAdresseObject() {
        assertDoesNotThrow(() -> new Adresse("A", "1", "", "00001", "B"));
    }

    @Test
    void addressWithLongFields_shouldCreateAdresseObject() {
        assertDoesNotThrow(() -> new Adresse("SehrLangeStraßenbezeichnungMitSonderzeichen", "999", "Penthouse, 3. OG", "99999", "Großstadt"));
    }

    // Negative Tests
    @Test
    void nullStreet_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse(null, "1", "", "12345", "Stadt"));
    }

    @Test
    void emptyHouseNumber_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "", "", "12345", "Stadt"));
    }

    @Test
    void invalidPLZ_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "1", "", "12", "Stadt"));
    }

    @Test
    void nullCity_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "1", "", "12345", null));
    }

    @Test
    void emptyFields_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("", "", "", "", ""));
    }
}
2. NameTest.java
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class NameTest {

    // Happy-Path
    @Test
    void validName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Max", "Mustermann"));
    }

    // Edge-Cases
    @Test
    void minimalLengthNames_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("A", "B"));
    }

    @Test
    void nameWithUmlauts_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Jürgen", "Müller"));
    }

    // Negative Tests
    @Test
    void nullFirstName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name(null, "Mustermann"));
    }

    @Test
    void emptyLastName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max", ""));
    }

    @Test
    void nameWithDigits_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max1", "Mustermann"));
    }

    @Test
    void nameWithSpecialCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max", "Muster@mann"));
    }
}
3. BuergerTest.java
package com.mse.eVote.buergerVerwaltung.domain.model;

import com.mse.eVote.buergerVerwaltung.domain.valueobjects.Adresse;
import com.mse.eVote.buergerVerwaltung.domain.valueobjects.Name;
import org.junit.jupiter.api.Test;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

class BuergerTest {

    // Happy-Path
    @Test
    void validBuerger_shouldCreateBuergerObject() {
        Name name = new Name("Max", "Mustermann");
        Adresse adresse = new Adresse("Musterstraße", "12a", "", "12345", "Musterstadt");
        assertDoesNotThrow(() -> new Buerger(name, adresse, "max@mustermann.de", LocalDate.of(1990, 1, 1), true, true));
    }

    // Edge-Cases
    @Test
    void minimalValidBuerger_shouldCreateBuergerObject() {
        Name name = new Name("A", "B");
        Adresse adresse = new Adresse("A", "1", "", "00001", "B");
        assertDoesNotThrow(() -> new Buerger(name, adresse, "a@b.de", LocalDate.of(1900, 1, 1), false, false));
    }

    // Negative Tests
    @Test
    void nullName_shouldThrowException() {
        Adresse adresse = new Adresse("Straße", "1", "", "12345", "Stadt");
        assertThrows(IllegalArgumentException.class, () -> new Buerger(null, adresse, "test@test.de", LocalDate.now(), false, false));
    }

    @Test
    void nullAdresse_shouldThrowException() {
        Name name = new Name("Max", "Mustermann");
        assertThrows(IllegalArgumentException.class, () -> new Buerger(name, null, "test@test.de", LocalDate.now(), false, false));
    }

    @Test
    void invalidEmail_shouldThrowException() {
        Name name = new Name("Max", "Mustermann");
        Adresse adresse = new Adresse("Straße", "1", "", "12345", "Stadt");
        assertThrows(IllegalArgumentException.class, () -> new Buerger(name, adresse, "invalid-email", LocalDate.now(), false, false));
    }

    @Test
    void nullGeburtsdatum_shouldThrowException() {
        Name name = new Name("Max", "Mustermann");
        Adresse adresse = new Adresse("Straße", "1", "", "12345", "Stadt");
        assertThrows(IllegalArgumentException.class, () -> new Buerger(name, adresse, "test@test.de", null, false, false));
    }
}
Hinweis:

Die Value-Objects und die Entität sollten im Konstruktor jeweils die Validierung durchführen und bei ungültigen Werten eine IllegalArgumentException werfen.
Die Tests sind so gestaltet, dass sie die wichtigsten Anwendungsfälle und Fehlerfälle abdecken.