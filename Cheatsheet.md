## Erstellen des JaCoCo Reports

Vorraussetzungen:
- Java installiert (JDK 25)
- Maven installiert
- optional python zum serven des htmls

```sh
# Maven projekt dokumentation generieren
mvn site
# JaCoCo Report generieren
mvn jacoco:report
# Reports local hosten
python -m http.server 8000 --directory target/site

#alternativ:
start target/site/jacoco/index.html

# localhost:8000 im Browser aufrufen
```

## Frontend starten

```sh
cd src/main/frontend/server  
npm install
npm start

# Aufruf in Browser unter http://localhost:3000/
# Strg+C zum Beenden
```

## Backend starten
```sh
mvn spring-boot:run
# Strg+C zum Beenden
```