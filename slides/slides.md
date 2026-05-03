---
layout: section
---

# 🧱 Block 1 – Kontext & Mindset

## Warum machen wir das überhaupt?

---

```yaml
layout: section
```

# Node.js für Java-Entwickler

---

# Thread-per-Request vs. Event Loop

<div class="grid grid-cols-2 gap-8">

<div>

## Java (Thread-per-Request)

```
Request 1 → Thread 1 (blockiert bei DB)
Request 2 → Thread 2 (blockiert bei HTTP)
Request 3 → Thread 3 (blockiert bei File I/O)
...
Request N → kein Thread mehr 😱
```

- Jeder Request bekommt einen eigenen Thread
- Thread **wartet** (blockiert) während I/O läuft
- Threads sind teuer: ~1MB Stack pro Thread
- Skalierung durch mehr Threads = mehr RAM

</div>

<div>

## Node.js (Event Loop)

```
Request 1 → I/O starten → weiter ✓
Request 2 → I/O starten → weiter ✓
Request 3 → I/O starten → weiter ✓
...
I/O fertig → Callback ausführen
```

- **Ein** Thread für alle Requests
- Wartet nie – gibt Kontrolle zurück
- Ideal für I/O-lastige Services
- Skalierung durch weniger Overhead

</div>

</div>

<!--
Java-Analogie: Stellt euch vor, ihr seid in einer Bäckerei.

Thread-per-Request: Jeder Kunde bekommt einen eigenen Bäcker, der neben ihm steht und wartet, bis der Kuchen fertig ist. Bei 1000 Kunden braucht ihr 1000 Bäcker.

Event Loop: Ein Bäcker schiebt alle Kuchen in den Ofen, macht dann andere Dinge, und holt sie raus, wenn der Timer klingelt. Ein Bäcker, 1000 Kuchen.

Node.js gewinnt also dann, wenn die meiste Zeit auf externe Systeme gewartet wird – Datenbank, HTTP-Calls, Dateien. Das ist bei APIs praktisch immer der Fall.
-->

---

# Warum Node.js für I/O-lastige Services?

```
Typische API: 95% Warten, 5% Rechnen
```

<v-clicks>

- **Datenbankabfrage**: 10–50ms Wartezeit
- **HTTP-Call zu externem Service**: 50–500ms Wartezeit
- **Datei lesen**: 1–10ms Wartezeit

</v-clicks>

<v-click>

```
Java Thread:  [----rechnen----][=====warten DB=====][rechnen][=====warten HTTP=====]
              Thread blockiert die ganze Zeit

Node.js:      [----rechnen----][  Event Loop macht andere Dinge  ][callback][callback]
              Thread ist frei für andere Requests
```

</v-click>

<v-click>

### Ergebnis: Node.js kann mit einem Bruchteil der Ressourcen deutlich mehr gleichzeitige Verbindungen verwalten

</v-click>

<!--
Das bedeutet nicht, dass Node besser ist als Java in allem.
Für CPU-intensive Aufgaben (komplexe Berechnungen, Bildverarbeitung, ML-Inferenz) ist Node im Nachteil,
weil ein blockierter Event Loop alle anderen Requests aufhält.
Für API-Server und Microservices, die hauptsächlich I/O machen, ist Node ideal.
-->

---

# Was macht der V8-Compiler?

<v-clicks>

```
TypeScript → tsc → JavaScript → V8 → Maschinencode
```

- **V8** ist die JavaScript-Engine von Chrome – eingebettet in Node.js
- Kein Interpreter: V8 **kompiliert** JavaScript zu nativem Maschinencode
- **JIT-Compilation** (Just-in-Time): Code wird zur Laufzeit optimiert

</v-clicks>

<v-click>

```js
// V8 beobachtet: Diese Funktion wird immer mit Numbers aufgerufen
function add(a, b) {
  return a + b;
}

// V8 optimiert: kompiliert zu schnellem nativen Integer-Code
// Wenn sich der Typ ändert → Deoptimierung → neu kompilieren
```

</v-click>

<v-click>

### Java-Analogie: Ähnlich wie die JVM – JIT-Kompilierung von Bytecode zu Maschinencode

> V8 und die JVM haben denselben Kerngedanken: Plattformunabhängiger Code, der zur Laufzeit optimiert wird.

</v-click>

<!--
Der entscheidende Unterschied zu Java:
- Java kompiliert zu Bytecode (.class), den die JVM ausführt
- TypeScript kompiliert zu JavaScript (.js), das V8 ausführt

Beide nutzen JIT für Performance. V8 ist inzwischen extrem schnell – oft schneller als man erwarten würde für eine "Skriptsprache".
-->

---

```yaml
layout: section
```

# TypeScript & der Compiler

---

# Was macht `tsc` wirklich?

<v-clicks>

```
TypeScript (.ts) ──tsc──▶ JavaScript (.js)
```

- `tsc` ist ein **Type-Checker + Transpiler**
- Prüft Typen zur Compile-Zeit → wirft Fehler
- Entfernt dann **alle** Typ-Annotationen
- Das Ergebnis: reines JavaScript – keine Typen mehr

</v-clicks>

<v-click>

```ts
// TypeScript
const greet = (name: string): string => `Hello, ${name}!`;
```

```js
// JavaScript (nach tsc)
const greet = (name) => `Hello, ${name}!`;
```

</v-click>

<v-click>

### ⚠️ Types existieren nur zur Compile-Zeit – zur Laufzeit sind sie weg

</v-click>

<!--
Das ist ein wichtiger Unterschied zu Java!

In Java sind Typen zur Laufzeit verfügbar (Reflection, instanceof mit generics über Type Erasure hinaus...).
In TypeScript gibt es zur Laufzeit kein string, number, User – nur JavaScript-Werte.

Das bedeutet: Ihr könnt TypeScript-Typen nicht für Laufzeit-Validierung verwenden.
Genau dafür brauchen wir später Effect Schema.
-->

---

# Structural Typing vs. Nominal Typing

<div class="grid grid-cols-2 gap-8">

<div>

## Java: Nominal Typing

```java
class Dog {
  String name;
  void bark() {}
}

class Cat {
  String name;
  void bark() {} // gleiche Methode!
}

void makeNoise(Dog d) { d.bark(); }

Cat c = new Cat();
makeNoise(c); // ❌ Compile-Fehler!
             // Cat ist kein Dog
```

> Was zählt: **der Name** des Typs

</div>

<div>

## TypeScript: Structural Typing

```ts
type Dog = {
  name: string;
  bark(): void;
};

type Cat = {
  name: string;
  bark(): void; // gleiche Struktur!
};

function makeNoise(d: Dog) {
  d.bark();
}

const c: Cat = { name: "Mimi", bark: () => {} };
makeNoise(c); // ✅ kein Fehler!
// Cat hat dieselbe Struktur wie Dog
```

> Was zählt: **die Form** des Typs

</div>

</div>

<!--
Das ist einer der größten Gedankenwechsel für Java-Entwickler.

In Java muss eine Klasse explizit implements SomeInterface sagen.
In TypeScript ist ein Objekt kompatibel, wenn es die richtige Form hat – egal wie es heißt.

Das macht TypeScript sehr flexibel, kann aber auch überraschen:
Zwei völlig verschiedene Typen können kompatibel sein, wenn sie dieselbe Struktur haben.
-->

---

# Warum Types zur Compile-Zeit verschwinden

```ts
// TypeScript: Validierung zur Compile-Zeit
function processUser(user: User) {
  console.log(user.name); // ✅ TypeScript weiß: name existiert
}
```

<v-click>

```js
// JavaScript zur Laufzeit: Alle Types weg
function processUser(user) {
  console.log(user.name); // Was ist user wirklich? Keine Ahnung!
}

// Jemand ruft auf:
processUser({ name: "Alice" }); // ✅
processUser({ vorname: "Alice" }); // ❌ aber kein Fehler – runtime!
processUser(null); // 💥 TypeError
```

</v-click>

<v-click>

### Lösung: Laufzeit-Validierung mit **Effect Schema**

```ts
import { Schema } from "@effect/schema";

const User = Schema.Struct({ name: Schema.String });
// Validiert zur Laufzeit UND gibt TypeScript-Typen zurück
```

</v-click>

<!--
Das ist der Grund, warum wir Effect Schema brauchen.
TypeScript schützt uns nur, wenn wir selbst Code schreiben.
An Systemgrenzen – HTTP-Requests, Datenbankresultate, externe APIs – kommen Daten von außen rein,
wo TypeScript nichts versprechen kann.

Schema ist die Brücke zwischen der unsicheren Außenwelt und unserem typsicheren Effect-Code.
-->

---

```yaml
layout: section
```

# Effect.ts Philosophie

---

# Warum `try/catch` nicht skaliert

```ts
async function getUser(id: string) {
  const user = await db.findUser(id); // kann werfen
  const profile = await api.getProfile(user.email); // kann werfen
  const settings = await cache.get(user.id); // kann werfen
  return { user, profile, settings };
}
```

<v-clicks>

```ts
// Was kann hier alles schiefgehen?
try {
  const result = await getUser("123");
} catch (e) {
  // Was ist e? Error? string? UserNotFoundError? NetworkError?
  // Wir wissen es nicht – der Typ ist `unknown`
  console.error(e); // 🤷
}
```

```ts
// Java-Entwickler kennen das: Checked Exceptions
// public User getUser(String id) throws UserNotFoundException, NetworkException
// TypeScript hat das nicht – bis Effect.
```

</v-clicks>

<!--
Das Problem mit try/catch:
1. Der Typ des Fehlers ist unknown – kein Compile-Zeit-Schutz
2. Man vergisst leicht, Fehler zu behandeln
3. Bei vielen verschachtelten Calls wird es unübersichtlich

Java-Devs kennen Checked Exceptions – die zwingen zur Fehlerbehandlung.
Effect bringt das nach TypeScript, aber eleganter.
-->

---

# Railway-Oriented Programming

```
Normale Programmierung:
─────────────────────────────────────────▶ Erfolg
         💥 Exception wirft alles aus der Bahn

Railway-Oriented Programming:
──────────────────────────────────────────▶ Erfolg (Happy Path)
──────────────────────────────────────────▶ Fehler (Error Track)
```

<v-click>

```ts
// Statt: Fehler können überall unkontrolliert explodieren
// Mit Effect: Fehler sind Werte auf einem eigenen "Gleis"

const getUser = (id: string): Effect<User, UserNotFoundError, never> => ...
const getProfile = (email: string): Effect<Profile, NetworkError, never> => ...

// Beide Gleise (Erfolg + Fehler) werden sauber durch die Pipeline geführt
const result = pipe(
  getUser("123"),
  Effect.flatMap(user => getProfile(user.email))
  // Fehlertyp: UserNotFoundError | NetworkError – automatisch kombiniert!
);
```

</v-click>

<!--
Railway-Oriented Programming ist ein Begriff von Scott Wlaschin (F#-Community).
Die Idee: Ein Programm ist wie eine Eisenbahn. Es gibt zwei Gleise – Erfolg und Fehler.
Jede Funktion kann eine Weiche sein: Sie nimmt Input vom Erfolgsgleis, und gibt entweder Erfolg oder Fehler zurück.

Effect implementiert genau das. Der Vorteil: Ihr seht im Typ immer, was schiefgehen kann.
-->

---

# Der Effect-Typ als "beschriebenes Programm"

```ts
type Effect<Value, Error = never, Requirement = never>
```

<v-clicks>

```ts
//                   ┌─ Was kommt raus?
//                   │        ┌─ Was kann schiefgehen?
//                   │        │              ┌─ Was wird gebraucht?
//                   ▼        ▼              ▼
const getUser: Effect<User, NotFoundError, Database>;
```

```ts
// Java-Entwickler: Das kennt ihr – aufgeteilt auf 3 verschiedene Konzepte:
// Generics:             List<User>
// Checked Exceptions:   throws UserNotFoundException
// Dependency Injection: @Autowired Database db

// Effect kombiniert alle drei in EINEM Typ:
const getUser: Effect<User, NotFoundError, Database>;
//             ^^^^^^  ^^^^  ^^^^^^^^^^^^  ^^^^^^^^
//             Effect  <A,       E,            R>
```

</v-clicks>

<!--
Das ist die "Aha-Moment"-Folie für Java-Entwickler.

Effect<A, E, R> ist nicht kompliziert – es ist nur eine Zusammenfassung von Dingen, die Java-Devs schon kennen, nur in einem einzigen Typen ausgedrückt.

A = Generics (was kommt raus)
E = Checked Exceptions (was kann schiefgehen)
R = Dependency Injection (was wird benötigt)
-->

---

# Effect ist "lazy" – eine Beschreibung, kein Aufruf

```ts
// Normale Funktion: Wird sofort ausgeführt
const now = Date.now(); // ← läuft JETZT

// Effect: Wird beschrieben, aber noch nicht ausgeführt
const effectNow = Effect.sync(() => Date.now()); // ← läuft noch NICHT
```

<v-click>

```ts
// Erst hier passiert etwas – am Rand des Programms:
Effect.runSync(effectNow); // ← JETZT läuft es
```

</v-click>

<v-click>

```ts
// Java-Analogie: Callable vs. direkte Ausführung
Callable<Long> now = () -> System.currentTimeMillis(); // beschrieben
now.call();  // ausgeführt

// Oder: CompletableFuture.supplyAsync(() -> ...) ist auch lazy
```

</v-click>

<!--
Diese Eigenschaft – lazy evaluation – ist fundamental für Effect.
Sie ermöglicht es, Programme wie Lego-Bausteine zusammenzusetzen, ohne sie sofort auszuführen.
Ihr baut erst die komplette Beschreibung, und führt sie dann einmal am Ende aus.

Das ist auch der Grund, warum Testing so einfach ist: Ihr könnt den Effekt inspizieren und transformieren, bevor er je ausgeführt wird.
-->

---

# Block 1 – Zusammenfassung

<v-clicks>

- **Node.js**: Event Loop statt Threads → weniger Ressourcen, mehr Verbindungen
- **V8**: JIT-Compiler, ähnlich der JVM – plattformunabhängig, schnell
- **TypeScript**: Typen nur zur Compile-Zeit → Laufzeit-Validierung separat nötig
- **Structural Typing**: Form zählt, nicht der Name (anders als Java)
- **Effect**: `Effect<A, E, R>` = Generics + Checked Exceptions + DI in einem Typen
- **Railway**: Fehler als Werte auf eigenem "Gleis" – kein unkontrolliertes `throw`

</v-clicks>

<v-click>

### Nächster Schritt: Unsere ersten Effects schreiben 💻

</v-click>

<!--
Kurze Pause hier, Fragen sammeln.
Dann geht's los mit echtem Code.
-->

---

## layout: section

# TypeScript & Effect vs. Java

## Warum wir uns das Leben leichter machen

---

# Dependency Management

<div class="grid grid-cols-2 gap-8">

<div>

## Java + Spring

```java
// Überall Annotationen, überall Magie
@Service
public class UserService {

  @Autowired
  private UserRepository userRepo;

  @Autowired
  private EmailService emailService;

  @Autowired
  private Logger logger;

  public User getUser(String id) {
    return userRepo.findById(id);
  }
}

// Im Test: Spring Context hochfahren,
// oder Mocks per Reflection injizieren
@MockBean
private UserRepository userRepo;
```

> Dependencies sind **implizit** – nur durch Annotationen erkennbar

</div>

<div>

## Effect (R-Parameter)

```ts
// Dependencies stehen im Typ – keine Magie
const getUser = (
  id: string,
): Effect<
  User,
  NotFoundError,
  UserRepository | Logger // ← sichtbar im Typ!
> =>
  Effect.gen(function* () {
    const repo = yield* UserRepository;
    const log = yield* Logger;
    yield* log.info(`getUser: ${id}`);
    return yield* repo.findById(id);
  });

// Im Test: einfach einen anderen Layer geben
const testLayer = Layer.mergeAll(MockUserRepository.layer, TestLogger.layer);
Effect.runPromise(getUser("123").pipe(Effect.provide(testLayer)));
```

> Dependencies sind **explizit** – der Compiler zwingt dich, alle bereitzustellen

</div>

</div>

<!--
Der fundamentale Unterschied:

In Spring weißt du nicht, welche Dependencies eine Klasse wirklich braucht,
ohne den Source Code zu lesen. Der Compiler hilft dir nicht.

In Effect stehen alle Abhängigkeiten im Typ. Der Compiler beschwert sich,
wenn du versuchst, einen Effect auszuführen, ohne alle Requirements bereitzustellen.
Kein Spring-Context, kein @MockBean, kein Reflection.
-->

---

# Dependency Management – der Compile-Zeit-Vorteil

```ts
const getUser: Effect<User, NotFoundError, UserRepository | Logger>;
```

<v-clicks>

```ts
// Vergessen, den Logger bereitzustellen:
Effect.runPromise(getUser("123").pipe(Effect.provide(UserRepository.live)));
// ❌ TypeScript Error:
// Argument of type 'Effect<User, NotFoundError, Logger>'
// is not assignable to parameter of type 'Effect<User, NotFoundError, never>'
//                                                                    ^^^^^
//                                  Logger fehlt noch!
```

```ts
// Erst wenn ALLE Requirements erfüllt sind, lässt der Compiler runPromise zu:
Effect.runPromise(
  getUser("123").pipe(
    Effect.provide(UserRepository.live),
    Effect.provide(Logger.live),
  ),
); // ✅ Requirement = never → kann ausgeführt werden
```

</v-clicks>

<!--
Das ist der Killer-Feature von Effects R-Parameter für Java-Entwickler:

Ihr habt das Äquivalent von "checked dependencies" – genauso wie Java Checked Exceptions
euch zwingt, Fehler zu behandeln, zwingt Effect euch, alle Dependencies bereitzustellen.

Und das alles ohne Reflection, ohne Annotationen, ohne Framework-Magie.
-->

---

# Pattern Matching

<div class="grid grid-cols-2 gap-8">

<div>

## Java (bis Java 21)

```java
// Klassisch: instanceof + Cast
Object result = getResult();

if (result instanceof UserNotFoundError) {
  UserNotFoundError e = (UserNotFoundError) result;
  return "User " + e.getId() + " not found";
} else if (result instanceof NetworkError) {
  NetworkError e = (NetworkError) result;
  return "Network: " + e.getStatusCode();
} else if (result instanceof User) {
  User u = (User) result;
  return "Hello, " + u.getName();
} else {
  throw new IllegalStateException("Unknown");
  // Compiler prüft nicht, ob alle Fälle abgedeckt!
}
```

</div>

<div>

## TypeScript + Effect

```ts
// Discriminated Union + exhaustive matching
type Result =
  | { _tag: "UserNotFoundError"; id: string }
  | { _tag: "NetworkError"; statusCode: number }
  | { _tag: "User"; name: string };

const message = (result: Result): string => {
  switch (result._tag) {
    case "UserNotFoundError":
      return `User ${result.id} not found`;
    case "NetworkError":
      return `Network: ${result.statusCode}`;
    case "User":
      return `Hello, ${result.name}!`;
    // ❌ Compiler-Fehler, wenn ein Fall fehlt!
  }
};
```

</div>

</div>

<!--
Java 21 hat Pattern Matching für switch eingeführt – aber das ist noch neu und hat Einschränkungen.

TypeScript hat das von Anfang an, und der Compiler prüft Vollständigkeit (Exhaustiveness Checking).
Das heißt: Wenn ihr später einen neuen Fehlertyp hinzufügt, zeigt euch der Compiler
SOFORT alle Stellen, die ihr noch behandeln müsst. Kein Suchen per grep.
-->

---

# Pattern Matching – Exhaustiveness Checking

```ts
type Status =
  | { _tag: "Active" }
  | { _tag: "Inactive" }
  | { _tag: "Suspended"; reason: string };

function describe(s: Status): string {
  switch (s._tag) {
    case "Active":
      return "Nutzer ist aktiv";
    case "Inactive":
      return "Nutzer ist inaktiv";
    // "Suspended" vergessen!
  }
}
```

<v-click>

```ts
// ❌ TypeScript Error:
// Function lacks ending return statement and return type does not include 'undefined'.
// → Compiler weiß: "Suspended" wurde nicht behandelt

// Wenn ihr später einen neuen Status hinzufügt:
type Status = ... | { _tag: "Banned"; until: Date };
// → Compiler zeigt ALLE Stellen, die aktualisiert werden müssen
```

</v-click>

<v-click>

### In Java: Der Compiler schweigt – erst zur Laufzeit crasht es

</v-click>

<!--
Das ist einer der größten Produktivitätsgewinne in TypeScript vs. Java.

In Java habt ihr bei sealed classes + switch expressions mittlerweile auch Exhaustiveness Checking (Java 17+).
Aber es funktioniert nicht bei normalen Klassen, nicht bei instanceof-Chains, und nicht überall consistent.

In TypeScript ist das der Standard-Weg – und er funktioniert immer, ohne spezielle Syntax.
-->

---

# Pattern Matching mit Effect: `catchTag`

```ts
class UserNotFoundError extends Data.TaggedError("UserNotFoundError")<{
  readonly id: string;
}> {}

class NetworkError extends Data.TaggedError("NetworkError")<{
  readonly statusCode: number;
}> {}

const getUser = (id: string): Effect<User, UserNotFoundError | NetworkError, never> =>
  // ...
```

<v-click>

```ts
// Gezielt auf einzelne Fehler reagieren – typsicher
const result = getUser("123").pipe(
  Effect.catchTag("UserNotFoundError", (e) =>
    Effect.succeed({ name: "Gast", id: e.id }),
  ),
  // Typ jetzt: Effect<User, NetworkError, never>
  // → UserNotFoundError behandelt, NetworkError noch offen
  Effect.catchTag("NetworkError", (e) =>
    Effect.fail(new ServiceUnavailableError()),
  ),
  // Typ jetzt: Effect<User, ServiceUnavailableError, never>
);
```

</v-click>

<!--
catchTag ist im Grunde Pattern Matching für den Fehlerkanal.
Und der Compiler trackt für euch, welche Fehler noch offen sind.

Das ist das Äquivalent zu Java Checked Exceptions – aber ohne das Boilerplate.
In Java müsst ihr jeden catch-Block selbst schreiben und könnt Fehler leicht vergessen.
In Effect zwingt euch der Compiler dazu, alle Fehler zu behandeln.
-->

---

# Union Types & Literal Types

<div class="grid grid-cols-2 gap-8">

<div>

## Java

```java
// Enums für begrenzte Werte
public enum Status {
  ACTIVE, INACTIVE, SUSPENDED
}

// Viel Boilerplate
public enum Direction {
  NORTH, SOUTH, EAST, WEST;

  public Direction opposite() {
    return switch (this) {
      case NORTH -> SOUTH;
      case SOUTH -> NORTH;
      case EAST  -> WEST;
      case WEST  -> EAST;
    };
  }
}

// String-Parameter: Compiler hilft nicht
void setTheme(String theme) { ... }
setTheme("drak"); // Tippfehler – kein Fehler!
```

</div>

<div>

## TypeScript

```ts
// Literal Types: direkt aus Strings/Numbers
type Status = "active" | "inactive" | "suspended";

// Unions aus beliebigen Typen
type Direction = "north" | "south" | "east" | "west";

const opposite = (d: Direction): Direction => {
  switch (d) {
    case "north": return "south";
    case "south": return "north";
    case "east":  return "west";
    case "west":  return "east";
  }
};

// Literal Types als Parameter
function setTheme(theme: "light" | "dark") { ... }
setTheme("drak");
// ❌ Error: Argument of type '"drak"' is not
// assignable to parameter of type '"light" | "dark"'
```

</div>

</div>

<!--
Literal Types sind einer der elegantesten Features von TypeScript.
Statt einer ganzen Enum-Klasse zu schreiben, könnt ihr einfach die erlaubten Werte direkt hinschreiben.

Der Compiler versteht das vollständig: Tippfehler werden sofort angezeigt, Exhaustiveness wird geprüft, Autocomplete funktioniert.

In Java braucht ihr für sowas immer eine eigene Enum-Klasse mit all dem Boilerplate.
-->

---

# Union Types – komplexe Typen ohne Vererbung

```ts
// Verschiedene Event-Typen – keine gemeinsame Basisklasse nötig
type UserEvent =
  | { type: "UserCreated"; userId: string; email: string }
  | { type: "UserDeleted"; userId: string; deletedAt: Date }
  | {
      type: "EmailChanged";
      userId: string;
      oldEmail: string;
      newEmail: string;
    };
```

<v-click>

```ts
// Java: Basisklasse + 3 Subklassen + Vererbungshierarchie
// TypeScript: Eine Zeile pro Variant – fertig

function handleEvent(event: UserEvent): string {
  switch (event.type) {
    case "UserCreated":
      return `Willkommen, ${event.email}!`; // ✅ email existiert hier
    case "UserDeleted":
      return `Gelöscht am ${event.deletedAt}`; // ✅ deletedAt existiert hier
    case "EmailChanged":
      return `${event.oldEmail} → ${event.newEmail}`; // ✅ beide existieren hier
    // Compiler prüft: alle Fälle abgedeckt?
  }
}
```

</v-click>

<!--
Das nennt sich Discriminated Union oder Tagged Union.

In Java würdet ihr dafür eine abstrakte Basisklasse Event brauchen,
dann UserCreated extends Event, UserDeleted extends Event, EmailChanged extends Event,
vielleicht noch ein Visitor-Pattern für das Matching...

In TypeScript: Einfach hinschreiben. Der Compiler versteht, dass in case "UserCreated"
nur die Felder von UserCreated verfügbar sind. Kein Cast, kein instanceof, keine Magie.
-->

---

# Effect Schema – Laufzeit-Validierung mit Typen

<div class="grid grid-cols-2 gap-8">

<div>

## Java

```java
// Jackson + Bean Validation: zwei separate Systeme
public class User {

  @NotNull
  @Size(min = 1, max = 100)
  private String name;

  @NotNull
  @Email
  private String email;

  @Min(0) @Max(150)
  private int age;

  // Getters, Setters, Builder...
  // Validierung: separater Validator aufrufen
  // Fehler: ConstraintViolationException
}

// Typ + Validierung sind getrennt → Synchronisierung nötig
```

</div>

<div>

## Effect Schema

```ts
import { Schema } from "@effect/schema";

// Ein Schema = Typ + Validierung + Transformation
const User = Schema.Struct({
  name: Schema.String.pipe(Schema.minLength(1), Schema.maxLength(100)),
  email: Schema.String.pipe(Schema.pattern(/.+@.+/)),
  age: Schema.Number.pipe(Schema.between(0, 150)),
});

// TypeScript-Typ wird automatisch abgeleitet:
type User = Schema.Schema.Type<typeof User>;
// { name: string; email: string; age: number }
```

</div>

</div>

<!--
In Java habt ihr typischerweise zwei Systeme:
1. Klassen/Records für die Typen
2. Bean Validation Annotationen für die Regeln

Die können auseinanderdriften. Und der Typ sagt euch nicht, ob ein String valide ist oder nicht.

Mit Effect Schema ist es ein System: Das Schema ist gleichzeitig der Typ und die Validierungsregel.
Es ist unmöglich, einen User-Typ zu haben, ohne auch die Validierungsregeln zu haben.
-->

---

# Effect Schema – Decode & Encode

```ts
const User = Schema.Struct({
  name: Schema.String,
  age: Schema.NumberFromString, // "42" → 42 automatisch!
  role: Schema.Literal("admin", "user", "guest"),
});

type User = Schema.Schema.Type<typeof User>;
// { name: string; age: number; role: "admin" | "user" | "guest" }
```

<v-click>

```ts
// Decode: unbekannte Daten → validierter Typ (mit Fehlerbehandlung)
const decoded = Schema.decodeUnknown(User)({
  name: "Alice",
  age: "42", // String wird automatisch zu Number konvertiert
  role: "admin",
});
// Effect<User, ParseError, never>

// Fehlerfall: detaillierte Fehlermeldung
Schema.decodeUnknown(User)({ name: "", age: "abc", role: "superuser" });
// ParseError: {
//   age: "abc" is not a valid number,
//   role: "superuser" is not one of "admin" | "user" | "guest"
// }
```

</v-click>

<!--
Das Killer-Feature ist die Kombination von Literal Types und Schema:

Ihr definiert role: Schema.Literal("admin", "user", "guest")
und bekommt damit AUTOMATISCH:
1. Den TypeScript-Typ "admin" | "user" | "guest"
2. Laufzeit-Validierung, die prüft ob der Wert einer der drei ist
3. Detaillierte Fehlermeldungen, was falsch war

Das alles ohne Jackson, ohne Bean Validation, ohne zwei verschiedene Systeme pflegen zu müssen.
-->

---

# Schema + Union Types: Typsichere APIs

```ts
// Verschiedene Request-Typen als Union
const CreateUserRequest = Schema.Struct({
  _tag: Schema.Literal("CreateUser"),
  name: Schema.String,
  email: Schema.String,
});

const DeleteUserRequest = Schema.Struct({
  _tag: Schema.Literal("DeleteUser"),
  userId: Schema.String,
});

const UserRequest = Schema.Union(CreateUserRequest, DeleteUserRequest);
type UserRequest = Schema.Schema.Type<typeof UserRequest>;
```

<v-click>

```ts
// Handler: vollständig typsicher, Compiler prüft alle Fälle
function handleRequest(req: UserRequest): Effect<void, never, never> {
  switch (req._tag) {
    case "CreateUser":
      return createUser(req.name, req.email); // ✅ name & email verfügbar
    case "DeleteUser":
      return deleteUser(req.userId); // ✅ userId verfügbar
  }
}
```

</v-click>

<!--
Das ist die Kombination, die wirklich mächtig wird:

Schema validiert, dass eingehende Daten die richtige Form haben.
Union Types + Discriminated Union sorgen dafür, dass der Handler vollständig ist.
Der Compiler hilft euch an beiden Stellen.

In Java: Jackson für JSON, Bean Validation für Constraints, Vererbungshierarchie für Varianten,
Visitor-Pattern für das Dispatching... Das sind 4 verschiedene Systeme.

In TypeScript + Effect: Ein Schema, ein Switch, fertig.
-->

---

# Zusammenfassung: Effect vs. Java

|                           | Java + Spring                                 | TypeScript + Effect                       |
| ------------------------- | --------------------------------------------- | ----------------------------------------- |
| **Dependency Management** | `@Autowired`, Reflection, Spring Context      | `Effect<A, E, R>`, Compile-Zeit-Prüfung   |
| **Fehlerbehandlung**      | `try/catch`, Checked Exceptions               | Tagged Errors, `catchTag`, Typ-getrackt   |
| **Pattern Matching**      | `instanceof` + Cast (oder Java 21 switch)     | Discriminated Union, Exhaustiveness-Check |
| **Begrenzte Werte**       | `enum` mit Boilerplate                        | `"a" \| "b" \| "c"` – fertig              |
| **Validierung**           | Jackson + Bean Validation (2 Systeme)         | Effect Schema (1 System)                  |
| **Async**                 | `CompletableFuture`, Reactor, Virtual Threads | `Effect` – alles einheitlich              |

<v-click>

### Effect bringt euch das Beste aus beiden Welten:

### Die Typsicherheit von Java – ohne das Boilerplate

</v-click>

<!--
Kurze Pause für Fragen, dann geht's ins Live Coding.
-->
