Natürlich! Hier findest du die einfachen, passenden Value Objects und die Model-Klasse für deine Tests.
Die Klassen sind so gestaltet, dass sie exakt zu deinen Testfällen passen und die Validierung im Konstruktor vornehmen.

1. Name.java
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import java.util.Objects;

public class Name {
    private final String vorname;
    private final String nachname;

    public Name(String vorname, String nachname) {
        if (vorname == null || vorname.trim().isEmpty())
            throw new IllegalArgumentException("Vorname darf nicht null oder leer sein.");
        if (nachname == null || nachname.trim().isEmpty())
            throw new IllegalArgumentException("Nachname darf nicht null oder leer sein.");

        String regex = "^[A-ZÄÖÜ][a-zA-ZäöüßÄÖÜ\\-]*$";
        if (!vorname.matches(regex))
            throw new IllegalArgumentException("Ungültiger Vorname: " + vorname);
        if (!nachname.matches(regex))
            throw new IllegalArgumentException("Ungültiger Nachname: " + nachname);

        this.vorname = vorname;
        this.nachname = nachname;
    }

    public String getVorname() { return vorname; }
    public String getNachname() { return nachname; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Name)) return false;
        Name name = (Name) o;
        return vorname.equals(name.vorname) && nachname.equals(name.nachname);
    }

    @Override
    public int hashCode() {
        return Objects.hash(vorname, nachname);
    }

    @Override
    public String toString() {
        return vorname + " " + nachname;
    }
}
2. Adresse.java
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import java.util.Objects;

public class Adresse {
    private final String strasse;
    private final String hausnummer;
    private final String adresszusatz;
    private final String plz;
    private final String stadt;

    public Adresse(String strasse, String hausnummer, String adresszusatz, String plz, String stadt) {
        if (strasse == null || strasse.trim().isEmpty())
            throw new IllegalArgumentException("Straße darf nicht null oder leer sein.");
        if (hausnummer == null || hausnummer.trim().isEmpty())
            throw new IllegalArgumentException("Hausnummer darf nicht null oder leer sein.");
        if (plz == null || !plz.matches("^[0-9]{5}$"))
            throw new IllegalArgumentException("PLZ muss genau 5 Ziffern enthalten.");
        if (stadt == null || stadt.trim().isEmpty())
            throw new IllegalArgumentException("Stadt darf nicht null oder leer sein.");

        String strasseRegex = "^[A-Za-zÄÖÜäöüß0-9\\-\\. ]+$";
        String hausnummerRegex = "^[0-9]+[a-zA-Z]?$";
        String stadtRegex = "^[A-Za-zÄÖÜäöüß\\- ]+$";

        if (!strasse.matches(strasseRegex))
            throw new IllegalArgumentException("Ungültige Straße: " + strasse);
        if (!hausnummer.matches(hausnummerRegex))
            throw new IllegalArgumentException("Ungültige Hausnummer: " + hausnummer);
        if (!stadt.matches(stadtRegex))
            throw new IllegalArgumentException("Ungültige Stadt: " + stadt);

        this.strasse = strasse;
        this.hausnummer = hausnummer;
        this.adresszusatz = adresszusatz == null ? "" : adresszusatz;
        this.plz = plz;
        this.stadt = stadt;
    }

    public String getStrasse() { return strasse; }
    public String getHausnummer() { return hausnummer; }
    public String getAdresszusatz() { return adresszusatz; }
    public String getPlz() { return plz; }
    public String getStadt() { return stadt; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Adresse)) return false;
        Adresse adresse = (Adresse) o;
        return strasse.equals(adresse.strasse) &&
               hausnummer.equals(adresse.hausnummer) &&
               adresszusatz.equals(adresse.adresszusatz) &&
               plz.equals(adresse.plz) &&
               stadt.equals(adresse.stadt);
    }

    @Override
    public int hashCode() {
        return Objects.hash(strasse, hausnummer, adresszusatz, plz, stadt);
    }

    @Override
    public String toString() {
        return strasse + " " + hausnummer + (adresszusatz.isEmpty() ? "" : ", " + adresszusatz) + ", " + plz + " " + stadt;
    }
}
3. Buerger.java
package com.mse.eVote.buergerVerwaltung.domain.model;

import com.mse.eVote.buergerVerwaltung.domain.valueobjects.Adresse;
import com.mse.eVote.buergerVerwaltung.domain.valueobjects.Name;

import java.time.LocalDate;
import java.util.Objects;

public class Buerger {
    private final Name name;
    private final Adresse adresse;
    private final String email;
    private final LocalDate geburtsdatum;
    private final boolean isValidated;
    private final boolean teilgenommeneAbstimmung;

    public Buerger(Name name, Adresse adresse, String email, LocalDate geburtsdatum, boolean isValidated, boolean teilgenommeneAbstimmung) {
        if (name == null)
            throw new IllegalArgumentException("Name darf nicht null sein.");
        if (adresse == null)
            throw new IllegalArgumentException("Adresse darf nicht null sein.");
        if (email == null || !email.matches("^[\\w\\.-]+@[\\w\\.-]+\\.[a-zA-Z]{2,}$"))
            throw new IllegalArgumentException("Ungültige E-Mail-Adresse: " + email);
        if (geburtsdatum == null)
            throw new IllegalArgumentException("Geburtsdatum darf nicht null sein.");

        this.name = name;
        this.adresse = adresse;
        this.email = email;
        this.geburtsdatum = geburtsdatum;
        this.isValidated = isValidated;
        this.teilgenommeneAbstimmung = teilgenommeneAbstimmung;
    }

    public Name getName() { return name; }
    public Adresse getAdresse() { return adresse; }
    public String getEmail() { return email; }
    public LocalDate getGeburtsdatum() { return geburtsdatum; }
    public boolean isValidated() { return isValidated; }
    public boolean hasTeilgenommeneAbstimmung() { return teilgenommeneAbstimmung; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Buerger)) return false;
        Buerger buerger = (Buerger) o;
        return isValidated == buerger.isValidated &&
               teilgenommeneAbstimmung == buerger.teilgenommeneAbstimmung &&
               name.equals(buerger.name) &&
               adresse.equals(buerger.adresse) &&
               email.equals(buerger.email) &&
               geburtsdatum.equals(buerger.geburtsdatum);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, adresse, email, geburtsdatum, isValidated, teilgenommeneAbstimmung);
    }
}
Erklärung:

Validierung findet immer im Konstruktor statt. Bei ungültigen Werten wird eine IllegalArgumentException geworfen.
Regex werden nur für Felder verwendet, wo sie sinnvoll sind (Name, Adresse, E-Mail, PLZ).
Getter ermöglichen Zugriff auf die Felder, Setter gibt es nicht (Immutability).
Die Klassen sind so einfach wie möglich gehalten und passen exakt zu deinen Testfällen.



_____________________________________________________________________________________________________________
Sehr gerne!
Hier findest du vollständige Testklassen für NameTest und AdresseTest mit direkter Anwendung der Regex-Validierung in den zugehörigen Value-Objects.
Die Tests prüfen die Validierung durch die Konstruktoren von Name und Adresse.
Die Value-Objects sind so gestaltet, dass sie die Regex direkt im Konstruktor verwenden.

1. Name.java (Value Object)
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import java.util.Objects;

public class Name {
    private final String vorname;
    private final String nachname;

    public Name(String vorname, String nachname) {
        if (vorname == null || nachname == null)
            throw new IllegalArgumentException("Vorname und Nachname dürfen nicht null sein.");
        if (vorname.trim().isEmpty() || nachname.trim().isEmpty())
            throw new IllegalArgumentException("Vorname und Nachname dürfen nicht leer sein.");

        String regex = "^[A-ZÄÖÜ][a-zA-ZäöüßÄÖÜ\\- ]*$";
        if (!vorname.matches(regex))
            throw new IllegalArgumentException("Ungültiger Vorname: " + vorname);
        if (!nachname.matches(regex))
            throw new IllegalArgumentException("Ungültiger Nachname: " + nachname);

        this.vorname = vorname.trim();
        this.nachname = nachname.trim();
    }

    public String getVorname() { return vorname; }
    public String getNachname() { return nachname; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Name)) return false;
        Name name = (Name) o;
        return vorname.equals(name.vorname) && nachname.equals(name.nachname);
    }

    @Override
    public int hashCode() {
        return Objects.hash(vorname, nachname);
    }

    @Override
    public String toString() {
        return vorname + " " + nachname;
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

    @Test
    void validNameWithUmlaut_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Jürgen", "Müller"));
    }

    @Test
    void validHyphenatedName_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("Anna-Lena", "Schmidt"));
    }

    // Edge-Cases
    @Test
    void minimalLengthNames_shouldCreateNameObject() {
        assertDoesNotThrow(() -> new Name("A", "B"));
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

    @Test
    void nameWithLowercaseStart_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Name("max", "Mustermann"));
    }
}
3. Adresse.java (Value Object)
package com.mse.eVote.buergerVerwaltung.domain.valueobjects;

import java.util.Objects;

public class Adresse {
    private final String strasse;
    private final String hausnummer;
    private final String adresszusatz;
    private final String plz;
    private final String stadt;

    public Adresse(String strasse, String hausnummer, String adresszusatz, String plz, String stadt) {
        if (strasse == null || strasse.trim().isEmpty())
            throw new IllegalArgumentException("Straße darf nicht leer sein.");
        if (hausnummer == null || hausnummer.trim().isEmpty())
            throw new IllegalArgumentException("Hausnummer darf nicht leer sein.");
        if (plz == null || !plz.matches("^[0-9]{5}$"))
            throw new IllegalArgumentException("PLZ muss genau 5 Ziffern enthalten.");
        if (stadt == null || stadt.trim().isEmpty())
            throw new IllegalArgumentException("Stadt darf nicht leer sein.");

        String strasseRegex = "^[A-Za-zÄÖÜäöüß0-9\\-\\. ]+$";
        String hausnummerRegex = "^[0-9]+[a-zA-Z]?$";
        String stadtRegex = "^[A-Za-zÄÖÜäöüß\\- ]+$";

        if (!strasse.matches(strasseRegex))
            throw new IllegalArgumentException("Ungültige Straße: " + strasse);
        if (!hausnummer.matches(hausnummerRegex))
            throw new IllegalArgumentException("Ungültige Hausnummer: " + hausnummer);
        if (!stadt.matches(stadtRegex))
            throw new IllegalArgumentException("Ungültige Stadt: " + stadt);

        this.strasse = strasse.trim();
        this.hausnummer = hausnummer.trim();
        this.adresszusatz = (adresszusatz == null) ? "" : adresszusatz.trim();
        this.plz = plz;
        this.stadt = stadt.trim();
    }

    public String getStrasse() { return strasse; }
    public String getHausnummer() { return hausnummer; }
    public String getAdresszusatz() { return adresszusatz; }
    public String getPlz() { return plz; }
    public String getStadt() { return stadt; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Adresse)) return false;
        Adresse adresse = (Adresse) o;
        return strasse.equals(adresse.strasse) &&
               hausnummer.equals(adresse.hausnummer) &&
               adresszusatz.equals(adresse.adresszusatz) &&
               plz.equals(adresse.plz) &&
               stadt.equals(adresse.stadt);
    }

    @Override
    public int hashCode() {
        return Objects.hash(strasse, hausnummer, adresszusatz, plz, stadt);
    }

    @Override
    public String toString() {
        return strasse + " " + hausnummer + (adresszusatz.isEmpty() ? "" : ", " + adresszusatz) + ", " + plz + " " + stadt;
    }
}
4. AdresseTest.java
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

    @Test
    void invalidStreetCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße!", "1", "", "12345", "Stadt"));
    }

    @Test
    void invalidHouseNumberCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "1/2", "", "12345", "Stadt"));
    }

    @Test
    void invalidCityCharacters_shouldThrowException() {
        assertThrows(IllegalArgumentException.class, () -> new Adresse("Straße", "1", "", "12345", "Stadt!"));
    }
}
Hinweis:

Die Regex wird direkt im Konstruktor der Value-Objects angewendet.
Die Tests prüfen sowohl gültige als auch ungültige Eingaben.






_______________________________________________________________________________________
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