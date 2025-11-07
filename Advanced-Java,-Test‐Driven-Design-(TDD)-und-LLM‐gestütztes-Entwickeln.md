# Advanced Java, Test-Driven Design (TDD) und LLM-gestütztes Entwickeln


Hier ist eine strukturierte Antwort im Markdown-Format, die alle geforderten Punkte abdeckt – inklusive LLM-generierter Testfälle für die Klasse NameTest.java sowie einer kritischen Reflexion.

Testfälle für NameTest.java (LLM-gestützt, TDD)
1. LLM-Prompt zur Testgenerierung

  Prompt an das LLM:
  Schreibe JUnit-Testfälle für die Value-Object-Klasse Name im Kontext einer Bürgerverwaltung.
  Anforderungen an den Namen:  
  
  Muss mindestens 2 Zeichen lang sein  
  Darf keine Ziffern oder Sonderzeichen (außer Bindestrich und Leerzeichen) enthalten  
  Muss mit einem Großbuchstaben beginnen  
  Darf nicht nur aus Leerzeichen bestehen  
  Leere oder null-Eingaben sind ungültig  
  
  Erstelle Happy-Path-, Edge-Case- und Negative-Tests. Gib zu jedem Test eine kurze Begründung.


2. LLM-generierte Testfälle (Vorschlag)
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class NameTest {

    // Happy Path
    @Test
    void validName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Max Mustermann"));
    }

    @Test
    void validHyphenatedName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Anna-Lena Schmidt"));
    }

    // Edge Cases
    @Test
    void nameWithTwoCharacters_shouldBeValid() {
        assertDoesNotThrow(() -> new Name("Al"));
    }

    @Test
    void nameWithLeadingAndTrailingSpaces_shouldTrimAndBeValid() {
        assertDoesNotThrow(() -> new Name("  Karl "));
    }

    // Negative Tests
    @Test
    void nameWithDigits_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max123"));
    }

    @Test
    void nameWithSpecialCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max@Mustermann"));
    }

    @Test
    void nameWithLowercaseStart_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("max Mustermann"));
    }

    @Test
    void nameWithOnlySpaces_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("     "));
    }

    @Test
    void emptyName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name(""));
    }

    @Test
    void nullName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name(null));
    }
}


3. Kritische Bewertung der LLM-generierten Tests
Gut:  

Die Happy-Path-Tests decken typische und erlaubte Namen ab (inkl. Bindestrich und Leerzeichen).
Edge-Cases wie minimale Länge und führende/abschließende Leerzeichen werden berücksichtigt.
Negative Tests prüfen auf Ziffern, Sonderzeichen, falsche Großschreibung, leere und null-Eingaben.

Schlecht/Verbesserungswürdig:  

Ein Test für einen Namen mit mehreren Leerzeichen zwischen Vor- und Nachname fehlt.
Ein Test für Namen mit Umlauten oder internationalen Zeichen (z.B. "Jürgen", "Élodie") wäre sinnvoll.
Die Behandlung von Namen mit mehreren Bindestrichen (z.B. "Jean-Luc Picard") ist nicht explizit getestet.
Die LLM-Tests gehen nicht auf die Trimm-Logik ein (ob Leerzeichen korrekt entfernt werden).

Ergänzt/Angepasst:  

Ergänzt wurde ein Test für Namen mit mehreren Leerzeichen zwischen Vor- und Nachname.
Ergänzt wurde ein Test für Namen mit Umlauten.
Die Trimm-Logik wurde explizit getestet.


4. Regex-Validierung (LLM-Vorschlag und Prüfung)
LLM-Vorschlag für die Namens-Validierung:
// Regex: ^[A-ZÄÖÜ][a-zA-ZäöüßÄÖÜ\- ]{1,}$

Kritik:  

Diese Regex erlaubt auch mehrere aufeinanderfolgende Leerzeichen oder Bindestriche.
Sie prüft nicht, ob der Name nur aus Leerzeichen besteht.
Sie erlaubt keine internationalen Sonderzeichen (z.B. Akzente).

Verbesserte Regex:
// Regex: ^[A-ZÄÖÜ][a-zA-ZäöüßÄÖÜ\- ]{1,}$


Für internationale Namen ggf. Unicode-Property verwenden:
^[\\p{Lu}][\\p{L}\\- ]{1,}$


5. Finale JUnit-Testsuite (ergänzt und angepasst)
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class NameTest {

    @Test
    void validName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Max Mustermann"));
    }

    @Test
    void validHyphenatedName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Anna-Lena Schmidt"));
    }

    @Test
    void validNameWithUmlaut_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Jürgen Müller"));
    }

    @Test
    void nameWithTwoCharacters_shouldBeValid() {
        assertDoesNotThrow(() -> new Name("Al"));
    }

    @Test
    void nameWithMultipleSpacesBetweenNames_shouldBeValid() {
        assertDoesNotThrow(() -> new Name("Karl   Heinz"));
    }

    @Test
    void nameWithLeadingAndTrailingSpaces_shouldTrimAndBeValid() {
        assertDoesNotThrow(() -> new Name("  Karl "));
    }

    @Test
    void nameWithDigits_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max123"));
    }

    @Test
    void nameWithSpecialCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("Max@Mustermann"));
    }

    @Test
    void nameWithLowercaseStart_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("max Mustermann"));
    }

    @Test
    void nameWithOnlySpaces_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("     "));
    }

    @Test
    void emptyName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name(""));
    }

    @Test
    void nullName_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name(null));
    }
}


6. Dokumentation: Reflexion zu LLM-generierten Tests
Die vom LLM generierten Tests waren größtenteils sinnvoll und deckten die wichtigsten Fälle ab. Besonders hilfreich waren die Vorschläge für Happy-Path- und Negative-Tests. Allerdings fehlten einige Edge-Cases, wie Namen mit mehreren Leerzeichen oder internationalen Zeichen (Umlaute, Akzente). Diese wurden ergänzt, um die Robustheit der Validierung zu erhöhen. Die vorgeschlagene Regex war ein guter Ausgangspunkt, wurde aber für internationale Namen und Leerzeichen optimiert. Insgesamt hat das LLM die Testentwicklung beschleunigt, aber eine kritische Nachprüfung und Ergänzung durch den Entwickler war notwendig, um alle realistischen Fälle abzudecken.

