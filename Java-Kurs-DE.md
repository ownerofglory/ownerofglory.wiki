# Programmierwerkzeuge
## Einführung und Kursplan
- Versionskontrollsysteme: Git
- Anbieter: GitHub, GitLab
- Grundlegende Befehle

## Fortgeschrittene Git-Verwaltung

## Einführung in OOP
- OOP-Prinzip: Kapselung
- OOP-Prinzip: Vererbung
- Vererbung in Java
- OOP-Prinzip: Polymorphismus
- Polymorphismus in Java

## Datentypen
- Datenspeicherung
- Primitive und Referenzdatentypen
- Zeichen in Java
- Strings in Java

## Ausnahmen
- Einführung in Ausnahmen
- Auslösen und Behandeln von Ausnahmen

## Intellij IDEA Entwicklungsumgebungsfunktionen
- Debugging eines Programms
- Funktionen zur Vereinfachung und/oder Beschleunigung der Entwicklung

## Ein-/Ausgabeströme
- Einführung in I/O
- Dateiverwaltung
- NIO-Paket
- Hauptkomponenten des NIO-Pakets

## Multithreading
- Multithreading in Java
- Standardmethoden zur Unterstützung von Multithreading
- Probleme mit der Standard-Java-Synchronisation und dem Paket java.util.concurrent
- Fortgeschrittene Synchronisationsmethoden

## Java-Kollektionen
- Hierarchie der Sammlungen in Java
- Basisimplementierungen von Listen
- Struktur des "Dictionary"
- Basisimplementierungen des Map-Interfaces
- Sets
- Warteschlangen

## Algorithmische Komplexität und O-Notation
- Komplexität eines Algorithmus
- Arbeiten mit typischen Algorithmen
- Arbeiten mit Bäumen
- Arbeiten mit Graphen

## Generics
- Einführung in Generics
- Vererbung und Organisation in Generics

## Stream API
- Einführung in das Stream API
- Grundoperationen des Stream API

## Funktionale Programmierung
- Funktionale Interfaces
- Lambda-Ausdrücke

## Datenbanken und SQL
- Einführung in SQL
- DDL-, DML-Operationen
- DQL-, TCL-Operationen
- Arbeiten mit Datenbanken in Java
- Einführung in JDBC
- Konvertierung von SQL-Daten in Java-Objekte

## Annotationen und Reflexion
- Reflexion
- Annotationen

## Design und Architektur von Anwendungen
- Hierarchie der Entwurfsmuster
- Implementierung eines Entwurfsmusters

## Programm-Compiler
- Maven als Projekt-Compiler
- Konfiguration und Zusammenstellung eines Projekts
- Gradle als Projekt-Compiler
- Konfiguration und Zusammenstellung eines Projekts

## Softwaretesten
- Überblick über Frameworks für Unit-Tests
- Implementierung von Testszenarien

## Netzwerkkommunikation
- Grundlagen der Netzwerkkommunikation
- Implementierung eines Protokolls für übertragene Daten
- Synchrone und asynchrone Operationen
- Kommunikation mit Netty

## Web-Projekte
- Einführung in Web-Projekte
- Einführung in HTTP
- Architektur von Web-Services
- Implementierung eines Web-Services
- Architektur von RESTful-Anwendungen
- Automatische Dokumentation von Programmen
- Web-Server: Tomcat, JBoss, WildFly

## Anwendungsprotokollierung
- Grundlagen der Protokollierung
- Konfiguration der Protokollierung

## Object-Relational Mapping Framework
- JPA und Hibernate
- Konfigurierung und Ausführung von Anfragen

## Spring Framework
- Einführung in das Spring Framework
- Spring Core
- Spring Data Access Framework
- Konvertierung von SQL-Daten in Java-Objekte
- Spring Web Framework
- RESTful-Anwendungen in Spring
- Einführung in Spring Boot
- Konfiguration von Spring Boot-Anwendungen
- Spring Data Framework
- Filterung und Paginierung
- Spring Security Framework
- Konfiguration der Sicherheit von Web-Anwendungen

# Detaillirte Ansicht

### 1. Versionskontrollsysteme: Git
- **Konzept des Repositories, Arten von Repositories**
- **Was ist Git?**
- **Remote-Repositories: GitHub, GitLab, BitBucket, etc.**
- **Wie funktioniert Git: Die Stadien, die der Code vom lokalen zum entfernten Repository durchläuft: Working Directory → Staging → Remote Repository**
- **Haupt-Git-Befehle und wie sie die Code-Stadien ändern**
- **Was sind SSH- und HTTPS-Zugänge?**
- **Was sind öffentliche und private Schlüssel, wie werden sie generiert und verwendet**
- **Arbeiten mit Git in Bezug auf Authentifizierung, Hinzufügen von Schlüsseln auf GitHub**
- **git config**
- **Was ist Git Bash? Arbeiten mit der Konsole.**
- **Initialisierung eines lokalen Git-Repositories, Befehl git init**
- **Klonen eines entfernten Git-Repositories, git clone**
- **git pull**
- **git add**
- **git commit**
- **git push**

### 2. Fortgeschrittene Git-Verwaltung
**Konzept der Branches und Arbeit mit Branches**
- **Was ist ein Branch und wie arbeitet man mit Branches?**
- **Was ist der main/master Branch?**
- **Konzept des Forks und Unterschied zu einem Branch**
- **Erstellen neuer Branches**
- **git checkout**

**Pull Requests und Zusammenführung (Merge)**
- **Erstellung von Pull Requests (PR)**
- **Konzept des Merges**
- **Was ist ein Merge-Konflikt?**
- **Lösung von Merge-Konflikten**

**Code-Überprüfung und Zusammenarbeit**
- **Was ist eine Code-Überprüfung (Code Review)?**

**Verwaltung von Commits**
- **Was ist das Git Log?**
- **Arbeiten mit Commits, Löschen und Beheben von gebrochenen Commits**
- **git fetch**
- **git cherry-pick**
- **git reset**
- **git revert**

**Weitere Git-Befehle**
- **gitignore und seine Konfiguration**
- **Git Hooks und ihre Verwendung**



### 3. Einführung in die OOP
#### Was ist die Grundidee der OOP?

- **Kapselung (Encapsulation)**
- **Vererbung (Inheritance)**
- **Polymorphismus (Polymorphism)**
- **Abstraktion (Abstraction)**


#### OOP-Prinzip: Kapselung
**Zugriffsmodifikatoren:**
- package-private
- public
- protected
- private

**Analyse der Kapselung**

#### OOP-Prinzip: Vererbung
**Konzept der Vererbung**

**Arten der Vererbung:**
- Diamantförmige Vererbung (Diamond inheritance)


#### Vererbung in Java
**Object-Klasse und ihre Methoden**

**Schlüsselwort extends**

**Methoden überschreiben**

**Schlüsselwörter this, super**


### 4. OOP-Prinzip: Polymorphismus
**Konzept der Interfaces**

- **Unterschiede zwischen Interfaces und Klassen**
- **Möglichkeit zur Implementierung mehrerer Interfaces**
- **Methoden in Interfaces: normal und statisch**
- **Implementierung von Interface-Methoden**
- **Konstanten in Interfaces**


#### Polymorphismus in Java
**Beispiele für die Verwendung von Interfaces**

**Erweiterung von Interfaces durch andere Interfaces mittels extends**

**Was sind abstrakte Klassen und wie werden sie angewendet?**

- **Vertrag und Abstraktion**
- **Unterschied zwischen abstrakten Klassen und Interfaces**

### 5. Datenspeicherung
**Warum Daten speichern?**

- **Wo werden Daten während der Programmausführung gespeichert?**
- **Aufbau des Speichers in der JVM oder Java Memory Model**
- **Was sind Datentypen und warum sind sie notwendig?**
- **Wie werden Daten im Speicher gespeichert?**


#### Primitive und Referenzdatentypen
- **Statische und starke Typisierung**
- **Unterschied zwischen primitiven und Referenzdatentypen**
- **Arten von primitiven Typen**
- **Beispiele für Referenztypen**

#### Zeichen in Java
**Was sind Zeichen?**
- **Zeichen als numerischer Datentyp**
- **Codierung: ASCII vs. UTF-8, UTF-16**


#### Strings in Java
**String-Klasse und ihre Hauptmethoden**
- **String-Konkatenation und der '+' Operator**
- **String-Vergleich**
- **String Pool**
- **Konzept der Immutable & mutable Strings in Java**
- **StringBuffer/StringBuilder-Klasse und ihre Methoden**

**Nützliche Links:**

### 6. Einführung in Ausnahmen
**Was ist eine Ausnahme? Welches Problem lösen sie?**

- **Ausnahmehierarchie in Java**
- **Unterschied zwischen Error und Exception**
- **Unterschied zwischen geprüften (Checked) und ungeprüften (Unchecked) Ausnahmen**
- **Arten von Ausnahmen**
- **Ausnahmebehandler in der JVM**


#### Auslösen und Behandeln von Ausnahmen
- **Auslösen von Ausnahmen mit `throw`**
- **Das Schlüsselwort `throws` in Methodensignaturen**
- **Unterschied zwischen `throw` und `throws`**
- **Ausnahmebehandlung: `try-catch-finally`**
- **Mehrfaches Fangen mit `catch`**
- **Konzept von stacktrace und dessen Verwendung**
- **Drei Säulen der Ausnahmen oder Kontext der Ausnahmen: Name, Nachricht, Warnung**


#### Debugging (Fehlerbehebung)
**Was ist Debugging?**
- **Was sind Breakpoints?**
- **Debugging in IntelliJ IDEA**
- **Programm im Debug-Modus starten**
- **Debugger-Fenster und Arbeit mit Zwischenergebnissen**
- **Durchlaufen des Codes: Eintreten in Methoden und Überspringen**
- **Sequenzielles Durchlaufen des Codes**
- **Remote-Debugging**


#### Funktionen, die die Entwicklung vereinfachen und/oder beschleunigen
- **Live-Vorlagen (Live templates)**
- **Code-Refactoring**
- **Datei-Refactoring**
- **Suche nach Anwendungen vorhandenen Codes**
- **Navigation in der Klassenhierarchie**
- **Navigation nach Klasse: Methoden und Eigenschaften**
- **Generierung von Diagrammen**

### 7. Einführung in I/O
**Was ist ein Ein-/Ausgabestrom?**

- **Was ist das Java IO API?**
- **Klassen InputStream und OutputStream**
- **Byte als Dateneinheit**
- **Arbeiten mit einem Byte-Array**
- **Mit I/O-Strömen verbundene Ausnahmen**

#### Arbeiten mit Dateien
- **Arbeiten mit Dateien und das Konzept des Pfades**
- **Arbeiten mit Dateiströmen**
- **Klassen Reader und Writer**


### 8. Paket NIO
**Was ist Java NIO?**

- **Unterschiede zwischen IO und NIO**
- **Notwendigkeit der Pufferung**


#### Hauptkomponenten des NIO-Pakets
**Komponenten von NIO:**
- **Kanäle**
- **Puffer**
- **Selektoren**
- **Arten von Kanälen**
- **Arten von Puffern**
- **Arten von Selektoren**


### 9. Multithreading in Java
**Was ist Multithreading?**

- **Welche Probleme löst Multithreading?**
- **Was ist ein Prozess?**
- **Was ist ein Thread?**
- **Was ist Prozessorzeit und wie verwenden mehrere Threads sie?**
- **Thread-Zustände**
- **Thread-Prioritäten**
- **Klassen und Schnittstellen, die in Java Threads bereitstellen**
- **Methoden zur Erstellung von Threads**
- **Der Hauptthread `main`**
- **Beenden und Unterbrechen von Threads**
- **Ausnahmen in Multithreading**


#### Standardmethoden zur Unterstützung von Multithreading
- **Was sind Daemon-Threads?**
- **Der Garbage Collector als Beispiel eines Daemon-Threads**
- **Multithreading-Probleme: Deadlock und Race Condition**
- **Happens-before-Prinzip**
- **Atomarität und Konsistenz**
- **Synchronisation von Threads und das Konzept des „Monitor“**
- **Methoden zur Steuerung und Kommunikation zwischen Threads: wait, notify, notifyAll**
- **Das Schlüsselwort `volatile`**
- **Das Schlüsselwort `synchronized`**


### 10. Probleme der Standard-Synchronisation in Java und das Paket java.util.concurrent
**Überblick über das Paket java.util.concurrent**

- **Das Schlüsselwort `synchronized` oder "lineares Multithreading"**
- **Interfaces Lock und ReadWriteLock**


#### Fortgeschrittene Synchronisationsmethoden
- **Klassen: Semaphore, CountDownLatch, CyclicBarrier**
- **Überblick über thread-sichere Kollektionen**

### Collections. Hierarchie der Collections in Java
**Was sind Datenstrukturen und Sammlungen?**

- **Welche Sammlungen gibt es im Java Collections Framework?**
- **Sammlungsinterfaces und ihre Implementierungen in Klassen**
- **Hierarchie der Sammlungen in Java**
- **Collections- und Iterable-Klassen**
- **Datenstruktur – Liste**
- **List-Interface**


#### Grundlegende Implementierungen von Listen
**Implementierung des List-Interfaces:**
- **ArrayList**
- **LinkedList**
- **Wann und wie Listen verwendet werden**
- **Hinzufügen und Entfernen von Elementen in Listen; Methoden zur Arbeit mit Listen**


### 11. Datenstruktur "Map"
**Ziel der Datenstruktur 'Map'**

- **Map-Interface**
- **Konzept des Schlüssel-Wert-Paares**
- **Zugriffsmethoden**


#### Grundlegende Implementierungen des Map-Interfaces
**Überblick: HashMap, TreeMap, LinkedHashMap**
- **Was ist Hash?**
- **Implementierung von HashMap**


### 12. Datenstruktur - Mengen
**Interface Set**
- **Implementierungen des Set-Interfaces:**
    - **HashSet**
    - **TreeSet**
    - **LinkedHashSet**
- **Wann und wie Mengen verwendet werden**
- **Hinzufügen und Entfernen von Elementen zu/von einer Menge**

### Warteschlangen
**Interface Queue**
- **Konzepte LIFO und FIFO**
- **Hinzufügen und Entfernen von Elementen in einer Warteschlange**
- **Doppelseitige Warteschlange Dequeue**
- **Implementierungen des Queue-Interfaces: LinkedList**
- **Wann und wie Warteschlangen verwendet werden**


### Komplexität von Algorithmen
**Was ist die Komplexität von Algorithmen?**
- **Was ist Zeitkomplexität?**
- **Was ist Speicherkomplexität?**
- **Was ist Big O?**
- **Arten von Komplexitäten nach Big O**
- **Bestimmung der Zeitkomplexität eines Algorithmus**
- **Bestimmung der Speicherkomplexität eines Algorithmus**
- **Bestimmung der Komplexität eines implementierten Algorithmus**

### Arbeit mit typischen Algorithmen
- **Such-, Hinzufüge- und Löschalgorithmen**
- **Verwendete Suchalgorithmen in Java-Sammlungen**
- **Implementierung eines einfachen Suchalgorithmus in Java**
- **Sortieralgorithmen**
- **Verwendete Sortieralgorithmen in Java**
- **Bestimmung der Komplexität eines implementierten Algorithmus**
- **Optimierung eines Sortieralgorithmus**


### 14. Arbeit mit Bäumen
**Einführung in Bäume**
- **Hinzufügen, Entfernen und Suchen von Elementen in baumartigen Datenstrukturen**


### Arbeit mit Graphen
**Einführung in Graphen**
- **Komplexität der Wegsuche**
- **Suche nach dem optimalen Pfad**


### 15. Einführung in Generics (Verallgemeinerungen)
**Was sind Generics?**
- **Was ist ein parametrisierter Typ?**
- **Wann sollten Generics angewendet werden?**
- **Generics in Klassen und Interfaces**
- **Generics in Methoden**
- **Diamant-Syntax**


#### Vererbung und Organisation in Generics
- **Vererbung eines parametrisierten Typs**
- **Beschränkungen**
- **Wildcard**


### Einführung in das Stream API
**Was ist das Stream API?**
- **Verschiedene Arten von Streams: aus Strings, aus Primitiven, aus Dateien usw.**
- **Methoden zur Erstellung von Streams für verschiedene Datenstrukturen**
- **Erstellung leerer Streams über `empty()`**
- **Stream-Operatoren: Zwischen- (intermediate) und End- (terminal)**
- **Konzept der Operator-Kette**


#### Hauptoperationen des Stream API
**Wichtige Zwischenoperatoren:**
- `filter()`
- `map()`

**Wichtige Endoperatoren:**
- `forEach()`
- `count()`
- `collect()`
- `reduce()`
- `findFirst()`
- `allMatch() / anyMatch() / noneMatch`

- **Klasse `Collectors` und ihre Verwendung in Streams**
- **Parallele Streams**

### Funktionale Interfaces
**Was sind funktionale Interfaces?**
- **Wie funktionale Interfaces in Lambda-Ausdrücken verwendet werden**
- **Aufgeschobene Ausführung (deferred execution)**


### Lambda-Ausdrücke
**Was sind Lambda-Funktionen (Pfeilfunktionen)?**
- **Syntax der Lambda-Ausdrücke**
- **Eingabeparameter und die Möglichkeit, diese wegzulassen (linker Teil des Ausdrucks)**
- **Ableitung des Parametertyps aus dem Kontext (ohne explizite Typangabe der Variablen)**
- **Körper des Lambda-Ausdrucks (rechter Teil des Ausdrucks)**
- **Einzeilige Lambda-Ausdrücke und Codeblöcke**
- **Verwendung des Schlüsselworts `return` und die Möglichkeit, es wegzulassen**
- **Ausdruck ohne Klammern**

**Unterschied zwischen Lambda-Ausdrücken und anonymen Klassen**

### 16. Einführung in SQL
**Was sind Datenbanken und wie werden sie in der Softwareentwicklung verwendet?**

- **Arten von Datenbanken:**
    - **Relationale**
    - **Nicht-relationale (NoSQL)**
    - **Andere Arten**
- **Vor- und Nachteile jeder Art**
- **Relationale Datenbanken als die am häufigsten verwendeten in Java**

**Was ist SQL (Structured Query Language)?**
- **Was ist ein DBMS (Datenbankmanagementsystem)?**
- **Welche sind die Haupt-DBMS heute?**
- **Hauptunterschiede zwischen MySQL, PostgreSQL usw.**
- **Unterschied zwischen SQL und MySQL (zur Vertiefung)**

**Was ist ein "Datenbank-Engine"? (z. B. InnoDB)**
- **Installation und Start einer Datenbank am Beispiel von MySQL oder PostgreSQL**
- **Konzept des Servers und Tools zur Arbeit mit DBs (Windows/Unix)**
- **Erstellen einer lokalen Datenbank und Einrichten des Zugriffs darauf**
- **Konzept von Host und Port für die Datenbankverbindung**

**Hauptentitäten relationaler Datenbanken:**
- **Datenbank (auch Schema)**
- **Tabelle**
- **Spalten und Zeilen**
- **Beziehungen zwischen Tabellen**
- **SQL Datentypen und ihre Java-Analoga**


### DDL- und DML-Operationen
**Hauptgruppen von Abfragen (CRUD):**
- **Create: CREATE, INSERT**
- **Read: SELECT**
- **Update: UPDATE, ALTER**
- **Delete: DELETE, DROP, TRUNCATE**
- **Zusätzliche Befehle wie USE usw.**

**Beispiele für das Erstellen und Befüllen einer DB**
- **Erstellen von Tabellen in einer DB**
- **Beispiele für das Auswählen von Daten aus einer erstellten DB**
- **Beispiele für das Ändern von Daten in einer DB**
- **Entfernen von Daten aus Tabellen und Löschen von Tabellen**

**Was sind Constraints (Einschränkungen) in SQL-Datenbanken?**
- **Konzepte von PRIMARY KEY und FOREIGN KEY**
- **Was ist ein Index und Indizierung?**


### 17. DQL-Operationen
**Verwendung von WHERE in Abfragen**
- **Verschiedene Auswahlmöglichkeiten: aller Daten, spezifischer Spalten, Bereichsauswahl**
- **Limitierung von Abfragen**
- **Warum `select *` in großen Produktionsdatenbanken vermieden werden sollte**
- **Gruppierung von Daten**
- **Sortierung von Daten, ASC und DESC**
- **Aliase**
- **Aggregationsfunktionen: `count()`, `avg()`, `max()`, `min()`, `sum()` usw.**
- **Was ist UNION, Beispiele**
- **JOIN und seine Variationen**
- **Beispiele für verschiedene Joins**
- **Kommentare und zusätzlicher SQL-Syntax**
- **Konzepte von Benutzer/Passwort und Zugriffsrechten auf die DB**
- **Konzept des Datenbank-Dumps**
- **Arbeiten mit relationalen Datenbanken in Java und IntelliJ IDEA**
- **Einrichtung der Datenbankverbindung**


### TCL-Operationen
**Was ist eine Transaktion?**
- **ACID-Prinzip**
- **Arten von Transaktionen**
- **Festlegen und Rückgängigmachen von Daten**


### 18. Einführung in JDBC
**JDBC - Was ist das und wofür wird es verwendet?**
- **Hauptwerkzeuge von JDBC: Treiber, Verbindung, Anweisung, Ergebnismenge, Abfrage usw.**
- **Fehlerbehandlung bei der Arbeit mit Datenbanken**
- **Beispielprogramm für die Verbindung zu einer Datenbank und die Implementierung einfacher Abfragen**


### Konvertierung von SQL-Daten in Java-Objekte
**Was ist ORM (Object-Relational Mapping)?**
- **Konvertierung von SQL-Daten in Java-Datentypen**
- **Arten von Beziehungen (one-to-many, many-to-many usw.)**


### 19. Reflexion
**Was ist Reflexion?**
- **Was ermöglicht Java-Reflexion?**
- **Klasse `Class` und ihre Methoden**
- **Klasse `Field` und ihre Methoden**
- **Beispiel: Zugriff auf ein privates Feld ändern mittels Reflexion**
- **Erstellen neuer Instanzen einer Klasse mittels Reflexion**
- **Verwendung von Reflexion zur Laufzeit**


### Annotationen
**Was sind Annotationen und wofür werden sie verwendet?**
- **Grundlegende Anweisungen der Standard-Java-Bibliothek (z. B. `@Override`)**
- **Konzepte von Retention und Target**
- **RetentionPolicy (Speicherungstyp der Annotation) und seine Haupttypen:**
    - **CLASS**
    - **SOURCE**
    - **RUNTIME**
- **Typen von Objekten, auf die Anweisungen angewendet werden**
- **Analyse der Annotation `@Override` hinsichtlich Retention und Target**
- **Erstellen einer benutzerdefinierten Anweisung**
- **Anwendung der erstellten Anweisung in einer Anwendung**


### Hierarchie der Entwurfsmuster
**Was ist ein Entwurfsmuster?**
- **Vor- und Nachteile der Verwendung von Mustern**
- **Überblick über die Hauptgruppen von Mustern und Beschreibung ihrer Arbeitsprinzipien:**

#### Erzeugungsmuster (Creational)
- **Abstract Factory**
- **Builder**
- **Factory Method**
- **Lazy Initialization**
- **Prototype**
- **Singleton**

#### Strukturmuster (Structural)
- **Adapter/Wrapper**
- **Bridge**
- **Composite**
- **Decorator**
- **Facade**
- **Proxy**

#### Verhaltensmuster (Behavioral)
- **Chain of Responsibility**
- **Command**
- **Interpreter**
- **Iterator**
- **Observer**
- **Strategy**

**Nützliche Links:**
- [Creational Patterns](https://refactoring.guru/uk/design-patterns/creational-patterns)
- [Structural Patterns](https://refactoring.guru/uk/design-patterns/structural-patterns)
- [Behavioral Patterns](https://refactoring.guru/uk/design-patterns/behavioral-patterns)

### Implementierung von Entwurfsmustern
**Praktische Implementierung der wichtigsten Muster in Java:**
- **Singleton**
- **Factory**
- **Builder**
- **Prototype**
- **Adapter**
- **Facade**
- **(andere aus der Liste)**

**Anwendung von Entwurfsmustern in anderen Programmiersprachen**

**Nützliche Links:**
- [Singleton](https://refactoring.guru/uk/design-patterns/singleton

### 20. Maven als Projekt-Builder
**Was ist Projekt-Building?**
- **Welche Phasen gibt es im Projekt-Building?**
- **Welche Operationen finden in jeder Phase statt?**
- **Was ist ein Maven-Repository?**
- **Was sind lokale und entfernte Repositories?**
- **Welche Phasen durchläuft ein Projekt, bevor es in das zentrale Repository gelangt?**
- **Wie gelangen Programme und Frameworks vom zentralen Repository in das lokale Repository und in das Projekt?**
- **Wo wird das lokale Repository im Dateisystem gespeichert?**
- **Was ist eine Abhängigkeit?**
- **Wie fügt man eine Abhängigkeit hinzu und was passiert danach?**

### Konfiguration und Building eines Projekts
**Übersicht über ein Maven-basiertes Projekt**
- **Erstellen eines Maven-basierten Projekts**
- **Wie unterscheidet es sich von einem einfachen Java-Projekt?**
- **Die `pom.xml` Datei**
- **Wie sehen Abhängigkeiten für Maven-Projekte aus und wie fügt man sie zur `pom.xml` hinzu?**
- **Wie findet man eine benötigte Abhängigkeit im MVN-Repository?**
- **Beispiel für das Hinzufügen und Verwenden eines Frameworks oder einer Bibliothek (z.B. JUnit)**
- **Maven-Befehle: test, build usw.**


### 21. Gradle als Projekt-Builder
**Überblick über Gradle**
- **Unterschiede zwischen Gradle und Maven**
- **Erstellung eines Gradle-basierten Projekts**
- **Die `build.gradle` Datei**
- **Abhängigkeiten für Gradle im MVN-Repository**


### Konfiguration und Building eines Projekts
**Was ist Groovy?**
- **Beispiel für das Hinzufügen und Verwenden desselben Frameworks oder derselben Bibliothek in einem Gradle-Projekt**
- **Vor- und Nachteile der Verwendung von Maven und Gradle**


### 22. Überblick über Frameworks für das Unit-Testing
**Was ist Testen und warum ist es notwendig?**
- **Welche Arten von Tests gibt es und wer ist für jeden verantwortlich?**
- **Warum sollten Programmierer ihren Code testen?**
- **Was ist ein Unit-Test?**
- **Was ist TDD (Test Driven Development)?**
- **Welche Testframeworks werden für das Testen in Java verwendet?**
- **Überblick über ein Framework am Beispiel von JUnit oder TestNG**
- **Wie ändert sich die Struktur eines Projekts, das Unit-Tests verwendet?**
- **Wie greift eine Testklasse auf die zu testende Klasse zu?**
- **Wie werden Testframeworks in Testklassen verbunden und verwendet?**
- **Struktur einer Testklasse**
- **Hauptanweisungen der Testframeworks:**
  - `@Test`
  - `@Before`
  - `@After`


### Implementierung von Test-Szenarien
**Beispiel für die Erstellung einer zu testenden Klasse und einer Testklasse dafür**
- **Wie werden Unit-Tests in Projektbuildern verwendet?**
- **Analyse der Testergebnisse: Was zeigen sie?**
- **Was tun, wenn Tests fehlschlagen?**
- **Bedeutet 'alle Tests bestanden', dass es keine Bugs gibt?**
- **Wie erkennt man Tests, die nichts wirklich testen, aber zeigen, dass 'alles in Ordnung' ist?**
- **Was ist Testabdeckung? Worin wird sie gemessen?**
- **Hinzufügen von Tests und Erweiterung der Testabdeckung**
- **In welchen Phasen des Projekt-Lebenszyklus werden Unit-Tests verwendet?**
- **Was ist CI/CD und wie werden dabei Tests verwendet?**


### 23. Grundlagen der Netzwerkkommunikation
**Wie ist ein Netzwerk aufgebaut?**
- **Konzept des Protokolls**
- **Arten von Protokollen**
- **OSI-Modell vs. TCP**
- **Socket und ServerSocket**
- **Was ist Serialisierung und welche Probleme löst sie?**
- **Was kann serialisiert werden?**
- **Das `Serializable` Interface**
- **`ObjectInputStream` und `ObjectOutputStream`**
- **Zusätzlich: `ObjectMapper`**


### Implementierung eines Übertragungsprotokolls
**Erstellen einer einfachen 1-zu-1-Kommunikationsanwendung über das Echo-Protokoll**


### 24. Synchrone und asynchrone Operationen
**Unterschiede zwischen synchronen und asynchronen Operationen**
- **Netty**

### Kommunikation mit Netty
**Erstellung einer einfachen 1-zu-1-Kommunikationsanwendung mit Netty**

### 26. Einführung in Web-Projekte
**Was sind Web-Projekte?**
- **Was ist eine Client-Server-Architektur?**
- **Wie funktioniert die Kommunikation zwischen Client und Server?**
- **Konzept von Anfrage und Antwort (request & response)**
- **Was ist eine URL?**
- **Was ist IP und das Konzept von DNS?**
- **Kurzer Überblick über das OSI-Modell**
- **Was ist ein Übertragungsprotokoll und welche gibt es?**


### Einführung in HTTP
**Was ist das HTTP-Protokoll?**
- **HTTP-Methoden: GET, POST, PUT, DELETE usw.**
- **Überblick über GET-Anfragen**
- **Was sind Header und warum sind sie notwendig?**
- **Wie werden Informationen in GET-Anfragen übertragen?**
- **Überblick über POST-Anfragen**
- **Wie werden Informationen in POST-Anfragen übertragen?**
- **HTTP-Antwortstatuscodes:**
  - **100x**
  - **200x**
  - **300x**
  - **400x**
  - **500x**
- **Was sind HTML und CSS?**
- **Was ist XML?**
- **Was ist JSON?**


### 27. Web-Server: Simple Web Server, JBoss, WildFly, Container Tomcat
**Was ist eine Web-Anwendung?**
- **Was ist ein Web-Server?**
- **Beliebte Web-Server für Java-Programme:**
  - **Java 17: Simple Web Server**
- **Analyse eines spezifischen Web-Servers am Beispiel von Apache Tomcat**
  - **Welche Komponenten sind in Tomcat enthalten?**
  - **Installation und Konfiguration von Tomcat**
  - **Starten von Tomcat**
  - **Wo werden die Anwendungsdateien und Logs gespeichert?**

### Java-Servlets
**Was sind Java-Servlets?**
- **Was ist das Servlet API?**
- **Erstellung einer einfachen Web-App mit mehreren Endpunkten: GET, POST**
  - **(Besser auf reinen Servlets durchführen, da Spring später behandelt wird)**
- **Analyse der erstellten Anwendung: Was ist ein Controller?**
- **Hinzufügen einer „Service“-Schicht**
- **Hinzufügen einer „DAO“-Schicht und Verbindung zu einer Datenbank**
- **Schreiben und Lesen aus der DB über entsprechende Endpunkte**


### 28. Architektur von Web-Services
**Was ist ein Web-Service?**
- **Beispiel für die Erstellung eines einfachen Java-Web-Services**
- **Konzept von Endpunkt und API**
- **Wie man auf einen Web-Service zugreift?**
- **Was ist localhost?**
- **Was ist ein Port?**
- **Beispiel für die Verwendung erstellter Endpunkte mithilfe der Konsole**
- **Beispiel für die Verwendung erstellter Endpunkte mithilfe von Postman**
- **Erstellung von Tests für das implementierte API**

### Implementierung eines Web-Services
**Java Web Service**
- **SOAP-Protokoll**


### 29. Architektur von RESTful-Anwendungen
**Was ist ein Web-Service?**
- **Was ist REST und warum ist es ein architektonischer Ansatz?**
- **Was ist eine API und was sind Endpunkte?**
- **Wie vergleicht sich REST API mit CRUD?**
- **Welche Daten dürfen über REST ausgetauscht werden?**
- **Transportebene: REST und HTTP**
- **Was sind MIME-Typen?**
- **Was ist SOAP und warum kann es nicht mit REST verglichen werden?**
- **Analyse der sechs Prinzipien von REST**


### Automatische Dokumentation von Programmen
**Aus welchen Komponenten/Schichten besteht eine RESTful-Anwendung?**
- **Sicherheit im Kontext von Web-Services, Authentifizierung**
- **Dokumentation. Überblick über OpenAPI**
- **Können RESTful-Services Anfragen von einer großen Anzahl von Nutzern bearbeiten?**
- **Wie testet man Web-Services und REST APIs?**


### 30. Grundlagen des Loggings
**Was ist Logging und warum ist es notwendig?**
- **Verfügbare Logging-Implementierungen für Java:**
  - **log4j**
  - **JUL (Java Util Logging)**
  - **JCL (Jakarta Commons Logging)**
  - **Logback**
  - **SLF4J (Simple Logging Facade for Java)**
- **Was sind Logging-Level?**
- **System.err**
- **Was sollte geloggt werden?**
- **Fehler beim Logging**
- **Was ist ein Stack-Trace?**
- **Analyse eines Stack-Traces**
- **Wo sollten Logs gespeichert werden?**


### Konfiguration des Loggings
**Erstellung einer Logging-Konfiguration. Logging in die Konsole. Logging in eine Datei. MDC-Kontext**


### 31. JPA und Hibernate
**Was ist JPA?**
- **Unterschied zwischen JPA und Hibernate**
- **Persistence-Kontext**


### 32. Konfiguration und Ausführung von Anfragen
**Datenbankverbindungskonfiguration**
- **Konfiguration von Beziehungen**
- **Manuelles Management von Anfragen**


### 33. Einführung in das Spring Framework
**Was ist Spring?**
- **Welche Frameworks stehen unter diesem Schirm?**
  - **Spring Boot**
  - **Spring Data**
  - **Spring MVC**
  - **Spring Security**
  - **Spring Environment**
  - **...und etwa 18 weitere Frameworks**

### Spring Core
**Was ist eine Abhängigkeit?**
- **Was ist Inversion of Control (IoC) / Spring IoC?**
- **Was ist Dependency Injection?**
- **Was ist ApplicationContext?**
- **Überblick über die Konfigurationsmethoden von Spring:**
  - **XML-Konfiguration**
  - **Annotationen**
  - **Java-Konfiguration**
- **Wie wird ein ApplicationContext erstellt?**
  - **Annotation @Configuration**
- **Was ist ein Spring Bean und die Annotation @Bean?**
- **Was ist Bean Scope?**
- **Annotationen @Component und @Autowired?**
- **Was ist Field Injection?**
- **Was ist Setter Injection?**


### 34. Framework Spring Data Access
**Spring JDBC Template**
- **Konfiguration**


### Konvertierung von SQL-Daten in Java-Objekte
**O/R Mapping**
- **Transaktionen**

**Nützliche Links:**

### 35. Framework Spring Web
**Entwurfsmuster MVC**
- **Erstellung von `DispatcherServlet`**
- **Erstellung eines Controllers**
- **Wie die Controller-Suche von der URL funktioniert**
- **Annotationen `@Controller`, `@PathVariable`, `@RequestMapping`, `@RequestBody`, `@ResponseBody`,**
  - **`@GetMapping`, `@PostMapping` und ähnliche.**


### 36. RESTful-Anwendungen in Spring
**Einsatz von REST-Annotationen: `@RestController`**
- **Globale Ausnahmebehandlung**


### 37. Einführung in Spring Boot
**Was ist Spring Boot?**
- **Vorteile von Spring Boot**
- **Eingebaute Webserver/Servlet-Container wie Tomcat und Jetty**
- **Starter-Abhängigkeiten**


### Konfiguration von Spring Boot-Anwendungen
**Projektkonfiguration in Spring Boot**
- **Annotation `@SpringBootApplication` und der Startpunkt der Anwendung**
- **Annotation `@ComponentScan`**


### 38. Framework Spring Data
**Mehr über Spring Data:**
- **Was ist ein Repository?**
- **Was ist `CrudRepository`?**
- **Welche Methoden gibt es in `CrudRepository`?**


### Filterung und Paginierung
**Umschalten zwischen einer großen Menge von Daten**
- **Datenfilterung**



### 39. Framework Spring Security
**Grundkonzept**
- **Welche Komponenten sind enthalten?**
- **Überblick über die Komponenten**


### 40. Konfiguration der Sicherheit für Web-Anwendungen
**Sicherheitskonfiguration für Web-Services**
- **Sicherheitskonfiguration für Web-Anwendungen**



### 41. Cloud deployment
