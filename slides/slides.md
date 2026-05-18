---
theme: default
title: Node.js & Effect – Stack Deep Dive
author: Anja Wodrich
lineNumbers: false
highlighter: shiki
drawings:
  persist: false
---

# Node.js & Effect

### Session 2: Unser Stack von innen

<!--
Letztes Mal ging es darum, was Effect überhaupt ist:
der Effect-Typ, Kombinatoren und Fehlerbehandlung.

Heute schauen wir uns an, wie das Ganze eigentlich im Stack landet.
Also: Was macht Node.js intern?
Wie passt Effect da hinein?
Und wie bekommen wir Typsicherheit an den Stellen,
wo Daten von außen kommen?
-->

---

```yaml
layout: "intro"
```

### Agenda

<ul class="scale-85">
Teil 1:
  <li>Das Problem: Blocking vs. Non-Blocking</li>
  <li>Wie löst Java das? Wie löst Node.js das?</li>
  <li>Node.js von innen: Event Loop & libuv</li>
  <li>Effect.ts im Node.js-Stack</li>
  <li>Das nächste Problem: Typen an der Grenze</li>
  <li>Wie löst TypeScript das? Und wo liegt das Problem?</li>
  <li>Lösung: Effect Schema</li>
  <li>Structural Typing, Nominal Typing & Union Types</li>
  <li>Alles zusammen: Effect.gen</li>

Teil 2:

  <li>Coding Challenge</li>
</ul>

<!--
Wir nehmen heute einen einfachen Request als roten Faden:
GET /users/42.

Daran schauen wir uns zwei große Themen an:

Erstens:
Wie Node.js mit Warten und I/O umgeht.

Und zweitens:
Wie wir mit unbekannten Daten umgehen,
also DB-Ergebnissen, JSON usw.

Am Ende verbinden wir beides mit Effect.gen.

Nach dem Theorie-Teil gibt’s dann eine kleine Coding Challenge.
-->

---

### Das Problem

Ein Client fragt einen User an:

```ts
GET / users / 42;
```

<div class="flex justify-between items-center gap-2 mt-8 text-sm font-mono">

  <div class="w-[400px] border border-purple-400 bg-purple-50 rounded p-3 text-center">
    <div class="font-bold text-purple-800">Client</div>
  </div>

  <div class="flex flex-col items-center text-gray-400 text-xs">
    <span>-></span>
    <span class="mt-1">Request</span>
  </div>

  <div class="w-[400px] border border-teal-400 bg-teal-50 rounded p-3 text-center">
    <div class="font-bold text-teal-800">Server</div>
  </div>

  <div>
    <div class="flex flex-col items-center text-gray-400 text-xs">
      <span>-></span>
      <span class="mt-1">SQL Query</span>
      <span class="my-2">...warten...</span>
    </div>
    <div class="flex flex-col items-center text-gray-400 text-xs">
      <span><-</span>
      <span class="mt-1">Ergebnis</span>
    </div>

  </div>

  <div class="w-[400px] border border-blue-400 bg-blue-50 rounded p-3 text-center">
    <div class="font-bold text-blue-800">Datenbank</div>
  </div>

</div>

<!--
Der Ablauf hier ist eigentlich total banal:

Ein Request kommt rein,
der Server fragt die Datenbank,
wartet auf die Antwort
und schickt dann den Response zurück.

Was passiert eigentlich während dieses Wartens?

Steht der Server einfach herum?
Oder kann er in der Zeit schon andere Requests bearbeiten?

Und genau da unterscheiden sich verschiedene Runtime-Modelle.
-->

---

### Blocking vs. Non-Blocking

<div class="flex flex-col gap-4 mt-6 text-sm font-mono">

  <!-- Blocking -->
  <div class="border border-red-400 bg-red-50 rounded p-4">
    <div class="font-bold text-red-800 mb-3">🔴 Blocking: Thread wartet, tut nichts anderes</div>
    <div class="flex items-center gap-2 text-red-700">
      <span class="border border-red-300 bg-red-100 rounded px-2 py-1 text-xs">Request</span>
      <span>-></span>
      <span class="border border-red-300 bg-red-100 rounded px-2 py-1 text-xs">DB-Abfrage starten</span>
      <span>-></span>
      <span class="border border-red-300 bg-red-200 rounded px-2 py-1 text-xs">⏳ warten...</span>
      <span>-></span>
      <span class="border border-red-300 bg-red-100 rounded px-2 py-1 text-xs">Antwort</span>
      <span>-></span>
      <span class="border border-red-300 bg-red-100 rounded px-2 py-1 text-xs">Response</span>
    </div>
    <div class="mt-3 text-xs text-red-600">
      Thread:
      <span class="inline-block bg-red-400 text-white rounded px-1 ml-1">████████████████████████</span>
      <span class="text-red-400 ml-1">(blockiert, kein anderer Request möglich)</span>
    </div>
  </div>

  <!-- Non-blocking -->
  <div class="border border-green-400 bg-green-50 rounded p-4">
    <div class="font-bold text-green-800 mb-3">🟢 Non-blocking: Thread macht sofort weiter</div>
    <div class="flex items-center gap-2 text-green-700">
      <span class="border border-green-300 bg-green-100 rounded px-2 py-1 text-xs">Request</span>
      <span>-></span>
      <span class="border border-green-300 bg-green-100 rounded px-2 py-1 text-xs">DB-Abfrage starten</span>
      <span>-></span>
      <span class="border border-green-300 bg-green-100 rounded px-2 py-1 text-xs">nächster Request</span>
      <span>-></span>
      <span class="text-green-500 text-xs">...</span>
    </div>
    <div class="flex items-start gap-2 mt-2 ml-40 text-green-600 text-xs">
      <div class="flex flex-col items-center">
        <span>│</span>
        <span>│ I/O an libuv übergeben</span>
        <span>│</span>
        <span>▼</span>
      </div>
    </div>
    <div class="flex items-center gap-2 mt-1 ml-40 text-green-700">
      <span class="border border-green-300 bg-green-100 rounded px-2 py-1 text-xs">Antwort kommt zurück</span>
      <span>─></span>
      <span class="border border-green-300 bg-green-100 rounded px-2 py-1 text-xs">Response</span>
    </div>
    <div class="mt-3 text-xs text-green-600">
      Thread:
      <span class="inline-block bg-green-300 text-green-900 rounded px-1 ml-1">░░░░░░░░░░░░░░░░░░░░░░░░</span>
      <span class="text-green-500 ml-1">(frei, nimmt weitere Requests an)</span>
    </div>
  </div>

</div>

<!--
Es gibt grundsätzlich zwei Arten,
mit Warten umzugehen.

Beim Blocking-Modell bleibt der Thread stehen,
bis die DB antwortet.
Der Request blockiert also aktiv Ressourcen.

Beim Non-Blocking-Modell wird die Anfrage gestartet
und der Thread macht sofort weiter.
Der Response wird später verarbeitet,
wenn er zurückkommt.

Beides funktioniert —
aber die Architektur dahinter ist komplett unterschiedlich.

Java und Node.js lösen das Problem deshalb auch sehr verschieden.
-->

---

### Java: Thread-per-Request

<div class="my-4">

```ts
GET /users/42 → Thread 1 → DB warten ⏳
GET /users/43 → Thread 2 → DB warten ⏳
GET /users/44 → Thread 3 → DB warten ⏳
...
GET /users/99 → Thread N → DB warten ⏳
```

</div>

<div class="mt-8">
  <p>Jeder Request bekommt einen eigenen Thread.</p>
  <p>N Requests = N Threads = N × ~1MB Stack</p>
</div>

<!--
Der klassische Java-Ansatz:
ein Request bekommt einen eigenen Thread.

Wenn ein Request auf die DB wartet,
dann blockiert er zwar —
aber eben nur seinen eigenen Thread.

Andere Requests laufen parallel weiter.

Der Nachteil:
Threads sind relativ teuer.
Jeder braucht Speicher für seinen Stack
und das skaliert irgendwann nicht mehr gut.
-->

---

### Node.js: Ein Thread, kein Warten

<div class="my-4">

```ts
GET /users/42 → DB-Abfrage starten → ✓ weiter
GET /users/43 → DB-Abfrage starten → ✓ weiter
GET /users/44 → DB-Abfrage starten → ✓ weiter

(DB antwortet für /42) → Callback → Response
(DB antwortet für /43) → Callback → Response
```

<div class="mt-8">
  <p>Thread wartet nie.</p>
  <p>Gibt Kontrolle sofort zurück.</p>
</div>

</div>

<!--
Node.js geht genau in die andere Richtung.

JavaScript läuft im Grunde auf einem einzigen Thread.
Der startet die DB-Abfrage
und gibt die Kontrolle sofort wieder frei.

Wenn die Antwort später zurückkommt,
wird ein Callback ausgeführt.

Das bedeutet:
Man arbeitet nicht mit vielen Threads,
sondern registriert Arbeit,
die später fortgesetzt wird.

Die Frage ist jetzt natürlich:
Wer kümmert sich dann eigentlich ums Warten?
-->

---

### Node.js von innen: Event Loop

<div class="scale-90 origin-top-left mt-4">
<video 
  autoplay 
  loop 
  muted 
  playsinline
  src="/eventloop.mov"
  class="w-full rounded"
/>

</div>
a

<!--
Hier sieht man den Event Loop in Aktion.

Die wichtigen Punkte sind eigentlich:

Synchroner Code läuft immer zuerst.
Also alles, was direkt auf dem Stack landet.

setTimeout geht nicht direkt in den Stack,
sondern zuerst an libuv beziehungsweise die Runtime darunter.

Promises landen dagegen in der Microtask Queue.

Und das ist entscheidend:
Microtasks werden immer vor normalen Tasks aus der Macrotask queue ausgeführt.

Deshalb ist die Reihenfolge hier:
Start → Ende → Promise → Timer.

Nicht weil Promises „schneller“ wären,
sondern weil der Event Loop sie priorisiert.
-->

---

```yaml
layout: default
```

### Effect.ts & Node.js — Architektur

<div class="flex mt-4 text-xs font-mono">

  <!-- Schicht 1: immer sichtbar -->
  <div class="flex-1 border border-purple-400 bg-purple-50 rounded p-3">
    <div class="font-bold text-purple-800">1. Effect code</div>
    <div class="text-purple-700 mt-1 mb-4">Effect.map(…) · flatMap(…) · pipe(…)</div>
    <div class="text-purple-600 text-xs mt-1">Reine Beschreibung, noch keine Ausführung</div>
  </div>

  <!-- Pfeil + Label -->
  <v-click class="flex-1">
  <div class="text-center text-gray-400 text-xs mx-4">
    -> runPromise() / runSync()
  </div>

  <!-- Schicht 2: Runtime -->
  <div class="border border-teal-400 bg-teal-50 rounded p-3">
    <div class="font-bold text-teal-800">2. Effect runtime</div>
      <div class="border border-teal-300 bg-teal-100 rounded p-2 my-2">
        <div class="font-semibold text-teal-700 text-xs">2a. Root Fiber</div>
        <div class="text-teal-600 text-xs mt-1">Status · Local State · UID</div>
      </div>
      <div class="border border-teal-300 bg-teal-100 rounded p-2 my-2">
        <div class="font-semibold text-teal-700 text-xs">2b. runLoop()</div>
        <div class="text-teal-600 text-xs mt-1">Interpretiert map, flatMap …</div>
      </div>
      <div class="border border-teal-300 bg-teal-100 rounded p-2 my-2">
        <div class="font-semibold text-teal-700 text-xs">2c. Scheduler</div>
        <div class="text-teal-600 text-xs mt-1">shouldYield() nach 2048 ops</div>
        <div class="text-teal-500 text-xs">scheduleTask(fiber.run)</div>
      </div>
  </div>
  </v-click>

  <!-- Pfeil -->
  <div class="flex-1 relative">
  <div v-click class="flex">
   <div class="flex flex-col text-center text-gray-400 text-xs mx-4">
    <span>-></span>
    <span>fiber.run via setImmediate() / Promise.resolve()</span>
  </div>

  <!-- Schicht 3: Event Loop -->
  <div class="border border-blue-400 bg-blue-50 rounded p-3">
    <div class="font-bold text-blue-800">3. Node.js Event Loop</div>
    <div class="text-blue-600 text-xs mt-2">
      Phasen:
      <p>Timers → Poll → Check (setImmediate)</p>
      <p>Microtasks (Promise.then) laufen zwischen jeder Phase</p>
    </div>
  </div>
  </div>
   <div v-click class="absolute bottom-[50%] flex flex-col text-center text-gray-400 text-xs mx-4">
    <span class="absolute top-[-90%] left-[50%]"><-</span>
    <span>fiber.resume()</span>
  </div>
  </div>
  </div>

<!--
Effect ersetzt den Event Loop nicht —
es baut darauf auf.

Der Effect-Code selbst beschreibt erstmal nur,
was passieren soll.
Ausgeführt wird noch nichts.

Erst runPromise startet die Runtime.
Dann wird ein Fiber erzeugt,
also ein leichtgewichtiger logischer Thread.

Die Runtime interpretiert dann Schritt für Schritt
die Effect-Kombinatoren.

Und wichtig:
Fibers yielden regelmäßig zurück an den Event Loop,
damit andere Arbeit dazwischen laufen kann.

Dadurch bleibt alles non-blocking,
obwohl der Code sequentiell aussieht.
-->

---

### Das nächste Problem: Typen an der Grenze

<div class="mt-4">

```ts
GET /users/42
         ↓
    Server empfängt Request
         ↓
    DB-Abfrage: SELECT * FROM users WHERE id = 42
         ↓
    Antwort kommt zurück. Aber was kommt da eigentlich an?
```

```ts
const user = await db.query("SELECT * FROM users WHERE id = $1", [42]);
// user hat den Typ: any
```

</div>

<!--
Damit haben wir das Warten-Problem gelöst.

Jetzt kommt aber das nächste:
Was ist eigentlich der Typ der Daten,
die aus der DB zurückkommen?

TypeScript weiß darüber erstmal nichts.

Das betrifft immer die Grenze zur Außenwelt:
HTTP, Datenbanken, Files, Environment-Variablen usw.

Von außen kommt erstmal nur „irgendwas“ rein.
Und genau da brauchen wir Laufzeit-Validierung.
-->

---

```yaml
layout: two-cols
```

### Wie löst Java das?

<div class="mt-4 scale-80 origin-top-left w-[800px]">

```java
// Java: Typ ist zur Laufzeit bekannt
public class User {
  private Long id;
  private String name;
  private String email;
}

// Jackson deserialisiert + prüft
User user = objectMapper
  .readValue(json, User.class);

// JVM wirft Exception wenn Typ falsch
// → Runtime-Guard eingebaut
```

</div>

::right::

<div class="mt-12 mx-4 text-sm w-[550px]">
<ol>
<li>Java-Bytecode enthält Typinformationen.</li>
<li>Die JVM bewacht Typen zur Laufzeit.</li>
<li>Jackson + Bean Validation übernehmen </li>
<li class="list-none">Deserialisierung und Prüfung.</li>
</ol>

</div>

<!--
Java behält Typinformationen auch zur Laufzeit.

Deshalb kann Jackson prüfen,
ob das JSON wirklich zur Klasse passt.

Wenn die Struktur falsch ist,
gibt’s sofort eine Exception.

Die Runtime selbst hilft also aktiv mit,
Typfehler zu erkennen.
-->

---

### Wie löst TypeScript das? (Problem)

<div class="mt-4">

```ts
// TypeScript prüft zur Compile-Zeit:
const user: User = JSON.parse(response);
// compile error? Nein.

// tsc entfernt alle Typen → JavaScript:
const user = JSON.parse(response);
// kein Guard, kein Fehler
```

```
TypeScript → tsc → JavaScript → V8
                 ↑
         Typen verschwinden hier
```

</div>

<!--
Bei TypeScript ist das anders.

Der Compiler prüft Typen —
und entfernt sie danach komplett.

Zur Laufzeit existieren sie nicht mehr.

JSON.parse liefert deshalb einfach irgendein Objekt zurück.
Und wenn die Struktur falsch ist,
merkt man das oft erst sehr spät.

Das Problem ist also:
TypeScript-Typen existieren nur beim Compilieren,
nicht zur Laufzeit.
-->

---

### Effect Schema: Typ und Validierung in einem

<div class="mt-4">
```ts
  ┌─── Type of the decoded value
         │        ┌─── Encoded type (input/output)
         │        │      ┌─── Requirements (context)
         ▼        ▼      ▼
Schema<Type, Encoded, Requirements>
```
</div>

<!--
Effect Schema verbindet genau diese beiden Welten.

Ein Schema ist gleichzeitig:
ein Runtime-Validator
und eine TypeScript-Typdefinition.

Das heißt:
Wir definieren die Struktur einmal
und bekommen daraus sowohl Validierung
als auch den statischen Typ.
-->

---

### Effect Schema an unserem Beispiel

<div class="mt-4 scale-70 origin-top-left w-[1200px]">

```ts
const User = Schema.Struct({
  id: Schema.Number,
  name: Schema.String,
  email: Schema.String,
});
// Schema.Struct<{
//  id: typeof Schema.Number;
//  name: typeof Schema.String;
//  email: typeof Schema.String;
// }>

type User = typeof User.Type; // === type User = Schema.Schema.Type<typeof User>
// type User = {
//   readonly id: number;
//   readonly name: string;
//   readonly email: string;
// }
```

</div>

<!--
Das Wichtige hier:
Das Schema ist ein echter Runtime-Wert.

Es kann also tatsächlich Daten prüfen.

Und gleichzeitig kann TypeScript daraus automatisch
den passenden Typ ableiten.

Wir schreiben die Struktur also nur einmal.
-->

---

### Schema in der Praxis

<div class="scale-70 origin-top-left mt-4 w-[1200px]">

```ts
const decodeUser = Schema.decodeUnknown(User);
// const decodeUser: (u: unknown, overrideOptions?: ParseOptions) => Effect.Effect<{
//   readonly id: number;
//   readonly name: string;
//   readonly email: string;
// }, ParseError, never>

// aus der DB:
const getUser = (id: number) => Effect.gen(function* () {
  const raw = yield* db.queryOne(...);
  const user = yield* decodeUser(raw);
  return user;
}); // Effect.Effect<User, ParseError, never>

```

</div>

<!--
decodeUnknown nimmt unbekannte Daten entgegen
und prüft sie gegen das Schema.

Wenn die Struktur passt,
bekommen wir einen sauber typisierten Wert zurück.

Wenn nicht,
bekommen wir einen typisierten Fehler.

Und genau deshalb gibt decodeUnknown selbst wieder einen Effect zurück:
Validierung kann fehlschlagen.
-->

---

### Structural vs. Nominal Typing

<div class="mt-4 text-sm">

**Java – Nominal:**

```java
class Dog { void bark() {} }
class Cat { void bark() {} }

void makeNoise(Dog dog) { dog.bark(); }

// Compile Error: Cat ist kein Dog
makeNoise(new Cat());
```

Name zählt, nicht die Form.

</div>

<!--
Java verwendet Nominal Typing.

Dort zählt der konkrete Typname.
Auch wenn zwei Klassen dieselbe Struktur haben,
sind sie nicht kompatibel.


-->

---

<div class="mt-4 text-sm">

**TypeScript – Structural:**

```ts
type Dog = { bark: () => void };
type Cat = { bark: () => void };

function makeNoise(animal: Dog) {
  animal.bark();
}

const cat: Cat = { bark: () => console.log("Miau?") };

// erlaubt: gleiche Struktur = kompatibel
makeNoise(cat);
```

Form zählt, nicht der Name.

</div>

<!--
TypeScript macht das anders:
Hier zählt die Form eines Objekts.

Wenn etwas dieselben Felder hat,
gilt es als kompatibel. (Duck typing)

Das ist flexibel — man braucht weniger boilerplate code.
es führt aber manchmal dazu,
dass Typen austauschbar sind,
obwohl man das gar nicht möchte.
-->

---

### Discriminated Unions

<div class="mt-4 scale-70 origin-top-left w-[1200px]">

```ts
// Discriminated Union: _tag macht Varianten unterscheidbar
type AppError =
  | { _tag: "NotFoundError"; id: number }
  | { _tag: "NetworkError"; status: number };

// TypeScript narrowt den Typ im Branch automatisch:
switch (error._tag) {
  case "NotFoundError":
    // TypeScript weiß: id existiert
    console.log(error.id);
    break;
  case "NetworkError":
    // TypeScript weiß: status existiert
    console.log(error.status);
    break;
}
```

</div>

<!--
Deshalb arbeitet man oft mit einem _tag-Feld.

Das macht die einzelnen Varianten eindeutig unterscheidbar.

TypeScript kann dann automatisch erkennen,
in welchem Branch wir gerade sind
und welche Felder dort existieren.

Und genau dieses Prinzip nutzt später auch catchTag.
-->

---

### Generator-Funktionen

<div class="scale-90 origin-top-left mt-4 w-[935px]">

```ts
function* counter() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = counter();

gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: true }
```

</div>
Eine normale Funktion läuft durch bis sie fertig ist.
Eine Generator-Funktion <strong>pausiert</strong> bei jedem `yield`, macht erst weiter wenn jemand `.next()` aufruft.

<!--
Bevor wir Effect.gen anschauen, müssen wir kurz verstehen was dahinter steckt.

Generatoren sind Funktionen,
die pausieren und später fortgesetzt werden können.

yield stoppt die Funktion an einer bestimmten Stelle.

Und erst wenn wieder .next() aufgerufen wird,
läuft sie weiter.

Wichtig ist:
Der komplette Zustand bleibt erhalten.
-->

---

### `yield` vs. `yield*`

<div class="mt-4 scale-75 origin-top-left w-[1120px]">

```ts
function* inner() {
  yield "a";
  yield "b";
}

function* outer() {
  yield 1;
  yield* inner(); // delegiert an inner()
  yield 2;
}

[...outer()]; // [1, "a", "b", 2]
```

|          | Was passiert                                                           |
| -------- | ---------------------------------------------------------------------- |
| `yield`  | gibt **einen Wert** nach außen und pausiert                            |
| `yield*` | **delegiert** an einen anderen Generator, gibt alle seine Werte weiter |

</div>

<!--
yield gibt einen einzelnen Wert nach außen.

yield* delegiert dagegen an einen anderen Generator.

Und genau das macht Effect.gen intern:
yield* übergibt die Kontrolle an einen Effect,
wartet auf dessen Ergebnis
und setzt danach die Funktion fort.

Dadurch wirkt der Code synchron,
ohne tatsächlich zu blockieren.
-->

---

### Alles zusammen: Effect.gen

<div class="mt-4">

```ts
const User = Schema.Struct({
  id: Schema.Number,
  name: Schema.String,
  email: Schema.String,
});

type User = typeof User.Type;

const decodeUser = Schema.decodeUnknown(User);
```

</div>

<!--
Jetzt setzen wir alles zusammen.

Wir definieren zuerst das Schema —
also die Grenze zwischen Außenwelt und Anwendung.

Damit wissen wir später:
Welche Datenform erwarten wir eigentlich?
-->

---

<div class="scale-80 origin-top-left w-[1050px]">

```ts
class NotFoundError {
  readonly _tag = "NotFoundError";
  constructor(readonly id: number) {}
}

const getUser = (id: number) =>
  Effect.gen(function* () {
    const raw = yield* db.queryDB(...);

    if (!raw) {
      return yield* Effect.fail(new NotFoundError(id));
    }

    const user = yield* decodeUser(raw);
    return user;
  });
  // Effect<User, NotFoundError | ParseError, db>
```

</div>

<!--
Hier passiert jetzt die eigentliche Arbeit.

Die DB-Abfrage liefert Rohdaten.

Falls nichts gefunden wird,
geben wir einen typisierten Fehler zurück.

Und wenn Daten vorhanden sind,
werden sie gegen das Schema validiert.

Der interessante Teil:
Der Fehlertyp entsteht automatisch als Union.
-->

---

<div class="scale-80 origin-top-left w-[1050px]">

```ts
const program = pipe(
  getUser(42),
  Effect.catchTag("NotFoundError", (e) =>
    Effect.succeed({ id: e.id, name: "Unknown", email: "" }),
  ),
  Effect.map((user) => ({
    status: 200,
    body: user,
  })),
);

Effect.runPromise(program).then(console.log);
// { status: 200, body: { id: 42, name: "Alice", email: "alice@example.com" } }
```

</div>

<!--
Jetzt behandeln wir den Fehler über catchTag.

Danach transformieren wir das Ergebnis
in einen HTTP-Response.

Und erst runPromise startet wirklich die Ausführung.

Ab hier übernimmt wieder die Runtime
zusammen mit dem Event Loop.
-->

---

### Zusammenfassung

<div class="scale-85 origin-top-left w-[1000px]">

|                               |                                                |
| ----------------------------- | ---------------------------------------------- |
| **Blocking**                  | Thread wartet                                  |
| **Thread-per-Request**        | Javas Antwort                                  |
| **Event Loop**                | Node.js Antwort                                |
| **tsc**                       | Typen verschwinden zur Laufzeit.               |
| **Effect Schema**             | Laufzeit-Validierung + TypeScript-Typ in einem |
| **Structural/Nominal Typing** | Form/Name zählt                                |
| **Discriminated Unions**      | `_tag` macht Varianten unterscheidbar          |
| **Effect.gen**                | Non-blocking + typisiert + lesbar              |

</div>

<!--
Heute ging es im Grunde um zwei Kernprobleme:

Wie verarbeitet Node.js viele Requests gleichzeitig,
ohne ständig Threads zu blockieren?

Und wie bekommen wir sichere Typen,
obwohl Daten von außen erstmal unbekannt sind?

Node.js löst das erste Problem mit Event Loop und libuv.
Effect Schema löst das zweite Problem durch Runtime-Validierung.
Und Effect.gen verbindet beides in einer lesbaren Syntax.
-->

---

Quellen:

Node:

- Node.js: https://nodejs.org/
- libuv: https://docs.libuv.org/
- V8: https://v8.dev/
- Event Loop: https://nodeloops.com/

Effect:

- API Docs: https://effect-ts.github.io/effect/
- Effect Docs: https://effect.website/
- Effect Source: https://github.com/Effect-TS/effect
- Effect Discord: https://discord.gg/effect-ts

```

```
