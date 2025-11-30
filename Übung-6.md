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
