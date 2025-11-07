# Test-Driven Design (TDD) und LLM-gestütztes Entwickeln

### 2. Testfälle mit LLM generieren und validieren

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






