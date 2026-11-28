# Repo-spezifische Beispiele: Quarkus REST, CDI und REST-assured

Diese Beispiele beziehen sich auf den aktuellen Code in `info.unterrainer.htl`. Sie sind zur Vorbereitung vor dem Test gedacht. Du hast gesagt, dass KI während des Tests nicht verwendet werden darf; verwende KI-generierte Unterlagen dort nur, falls die Lehrkraft das ausdrücklich erlaubt.

## Aufbau und Architektur

```text
src/main/java/info/unterrainer/htl/
  StudentResource.java             # REST-/HTTP-Schicht
  Student.java                     # JSON-Modell mit Lombok
  service/DatabaseService.java     # CDI-Service mit In-Memory-Map

src/test/java/info/unterrainer/htl/
  StudentResourceTest.java                  # REST-assured-Erfolgstests
  StudentResourceMockServiceTest.java       # Resource-Tests mit Mock-Service
  StudentResourceErrorExamplesTest.java     # zusätzliche 404-Fälle
```

`DatabaseService` ist mit `@ApplicationScoped` markiert und hält eine `Map<Long, Student>` im Arbeitsspeicher. Trotz des Klassennamens verwendet das Projekt **keine echte Datenbank**. `reset()` leert die Map, setzt den Zähler zurück und fügt zwei Beispiel-Studierende mit IDs 1 und 2 ein. Die normalen REST-Tests rufen `reset()` in `@BeforeEach` auf. In der Anwendung wird dieser Seed-Zustand nicht automatisch beim Start angelegt.

Die Resource injiziert den Service derzeit mit Field Injection (`@Inject`). Die Übung „First REST Service 2“ zeigt ebenfalls die Service-Injection. Für Initialisierung im Konstruktor wäre Constructor Injection nötig, weil Field Injection erst nach dem Konstruktor ausgeführt wird; alternativ kann Initialisierung nach Field Injection mit `@PostConstruct` erfolgen.

## Tatsächliche Endpunkte und Antworten

| Request | Verhalten im aktuellen Projekt |
|---|---|
| `GET /students` | Liste, `200 OK` |
| `GET /students/{id}` | Student mit `200 OK` oder `404 Not Found` |
| `POST /students` | Student anlegen, `201 Created`, JSON-Body und `Location` |
| `PUT /students/{id}` | vorhandenen Student ändern, `200 OK`, oder bei unbekannter ID `404` |
| `DELETE /students/{id}` | löschen, `204 No Content`, oder bei unbekannter ID `404` |

Bei `404` liefert die Resource aktuell JSON wie `{"error":"Student not found"}`. Das Projekt hat keine Bean-Validation-Erweiterung und die `Student`-Felder tragen keine Validierungs-Constraints. Deshalb ist `400 Bad Request` für leere Namen, ungültige E-Mails oder ähnliche Eingaben **kein** belegtes Verhalten dieser API.

## Beispiel: GET mit REST-assured prüfen

```java
@QuarkusTest
class StudentResourceTest {
    @Inject
    DatabaseService databaseService;

    @BeforeEach
    void reset() {
        databaseService.reset();
    }

    @Test
    void getByIdReturnsFirstSeededStudent() {
        given()
          .when()
            .get("/students/1")
          .then()
            .statusCode(200)
            .contentType("application/json")
            .body("id", is(1))
            .body("fullName", is("Gerald Unterrainer"))
            .body("email", is("gerald@unterrainer.info"));
    }
}
```

`given()` bereitet den Request vor, `when()` sendet den Request und `then()` prüft die Response. Der Reset macht den erwarteten Datensatz reproduzierbar und verhindert Abhängigkeit von der Testreihenfolge.

## Beispiel: POST, `201` und `Location`

Nach `reset()` sind die IDs 1 und 2 belegt. Die aktuelle `StudentResource` vergibt beim POST ohne ID die nächste ID, indem sie die vorhandene Liste durchsucht. Daher ist sie in diesem Test 3. Die ID-Vergabe befindet sich momentan noch in der Resource; sie in den Service zu verschieben wäre ein mögliches Refactoring, nicht der Ist-Stand.

```java
Student payload = Student.builder()
        .fullName("Alex Example")
        .email("alex@example.com")
        .build();

String location = given()
        .contentType("application/json")
        .body(payload)
    .when()
        .post("/students")
    .then()
        .statusCode(201)
        .header("Location", notNullValue())
        .body("id", is(3))
        .extract()
        .header("Location");

given()
  .when()
    .get(location)
  .then()
    .statusCode(200)
    .body("email", is("alex@example.com"));
```

`201 Created` signalisiert die Erstellung. Der `Location`-Header nennt die neue Ressource. Den Folgerequest kann der Test direkt mit diesem Header aufbauen, statt eine URL erneut zusammenzusetzen.

## Beispiel: unbekannte ID ergibt `404`

```java
given()
  .when()
    .get("/students/999")
  .then()
    .statusCode(404)
    .body("error", is("Student not found"));
```

Die zusätzlichen Tests prüfen dieselbe Fehlerantwort bei unbekannter ID für GET, DELETE und PUT. Sie setzen den echten In-Memory-Service jeweils vorher zurück.

## Resource isoliert mit `@InjectMock` testen

`@InjectMock` ersetzt die echte CDI-Bean im `@QuarkusTest`. Der Test prüft damit den HTTP-Vertrag der Resource, während Mockito festlegt, was der Service zurückgibt. Weil dieser Repo-Service `getStudent(long)` mit einem primitiven `long` entgegennimmt, ist `anyLong()` der passende Matcher.

```java
@QuarkusTest
class StudentResourceMockServiceTest {
    @InjectMock
    DatabaseService databaseService;

    @BeforeEach
    void stubList() {
        Mockito.when(databaseService.getStudents())
                .thenReturn(getDefaultList());
    }

    @Test
    void getByIdReturnsStubbedStudent() {
        Student student = Student.builder()
                .id(1L)
                .fullName("Gerald Unterrainer")
                .email("gerald@unterrainer.info")
                .build();
        Mockito.when(databaseService.getStudent(anyLong())).thenReturn(student);

        given()
          .when()
            .get("/students/1")
          .then()
            .statusCode(200)
            .body("id", is(1))
            .body("fullName", is("Gerald Unterrainer"))
            .body("email", is("gerald@unterrainer.info"));
    }
}
```

Ein **Mock** ist eine Ersatz-Bean, deren Verhalten der Test vorgibt. Ein **Spy** beobachtet dagegen eine echte Bean und kann Aufrufe verifizieren. In der Übung wird beim Spy-Beispiel `getStudents()` einmal aufgerufen; die korrekte Aufrufzahl ist daher `times(1)`. Für reine Response-Beispiele ist der Mock einfacher, weil er keinen echten Servicezustand verwendet.

## Hinweise zum aktuellen Stand

- `StudentResourceMockServiceTest` war zuvor mit `@InjectSpy` annotiert, obwohl die Beispiele einen vollständig ersetzten Service benötigen. Außerdem verwendete es `any(Long.class)` für eine primitive `long`-Signatur und hatte die JSON-Feldschreibweise `fullname` sowie eine abweichende E-Mail-Adresse. Die Datei ist jetzt als konsistenter Mock-Test formuliert.
- Die echte REST-API implementiert derzeit keine Bean Validation. Übernimm deshalb keine `400`-Erwartung aus den allgemeinen Book-Beispielen der Präsentationen auf diese Student-API.
- Der Name `DatabaseService` kommt aus der Übung. Die Klasse enthält hier nur eine Map; es wird keine Datenbank eingerichtet oder verwendet.

## Relevante Dateien

- [StudentResource](../src/main/java/info/unterrainer/htl/StudentResource.java)
- [DatabaseService](../src/main/java/info/unterrainer/htl/service/DatabaseService.java)
- [Student](../src/main/java/info/unterrainer/htl/Student.java)
- [REST-Erfolgstests](../src/test/java/info/unterrainer/htl/StudentResourceTest.java)
- [Mock-Service-Test](../src/test/java/info/unterrainer/htl/StudentResourceMockServiceTest.java)
- [404-Fehlerfall-Tests](../src/test/java/info/unterrainer/htl/StudentResourceErrorExamplesTest.java)
