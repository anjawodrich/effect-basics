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
Letztes Mal haben wir uns angeschaut was Effect ist, wie der Effect-Typ aussieht,
was Kombinatoren sind und wie man Fehler behandelt.

Heute machen wir etwas anderes: Wir nehmen ein einziges konkretes Beispiel –
einen GET /users/42 Request – und ziehen es als roten Faden
durch die gesamte Session.

Am Ende haben wir lauffähigen Code, der alle Konzepte zusammenbringt.
Fangen wir mit dem Problem an.
-->

---

```yaml
layout: "intro"
```

### Agenda

<ul class="mt-2">
  <li>Das Problem: Blocking vs. Non-Blocking</li>
  <li>Wie löst Java das? Wie löst Node.js das?</li>
  <li>Node.js von innen: Event Loop & libuv</li>
  <li>Effect.ts im Node.js-Stack</li>
  <li>Das nächste Problem: Typen an der Grenze</li>
  <li>Wie löst TypeScript das? Und wo liegt das Problem?</li>
  <li>Lösung: Effect Schema</li>
  <li>Structural Typing, Nominal Typing & Union Types</li>
  <li>Alles zusammen: Effect.gen</li>
</ul>

<!--
Hier ist der Plan für heute – neun Stationen, alle am selben Beispiel.

Die ersten vier Stationen klären: Wie geht Node.js mit Warten um?
Die nächsten drei klären: Wie gehen wir mit unbekannten Daten um?
Dann verbinden wir beide Antworten mit Effect.gen.

Ungefähr 35 Minuten Theorie, dann bauen wir den Code live zusammen.
Los geht's.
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
Ein einfaches Szenario, das jeder kennt.

Der Server bekommt einen Request, fragt die Datenbank,
wartet auf eine Antwort und schickt dann die Response zurück.

Die entscheidende Frage: Was passiert während der Server wartet?
Können in dieser Zeit andere Requests bearbeitet werden?

Die Antwort hängt davon ab,
wie der Server intern mit Warten umgeht.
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
Es gibt zwei grundlegende Modelle wie Code mit Warten umgeht.

Blocking: Der Thread, der den Request bearbeitet, steht still.
Er belegt Speicher, verbraucht einen Slot – und tut nichts.
Die CPU könnte in dieser Zeit andere Requests bearbeiten.

Non-blocking ist das Gegenteil: Die DB-Abfrage wird gestartet, der Thread kehrt sofort zurück.
Wenn die Antwort kommt, wird sie verarbeitet.

Beide Modelle lösen das Problem – aber mit sehr unterschiedlichen Mitteln.
Wie das konkret aussieht, zeigen Java und Node.js auf ganz verschiedene Arten.
Fangen wir mit Java an.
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
Die klassische Java-Antwort: Thread-per-Request.

Jeder eingehende Request bekommt einen eigenen Thread.
Dieser Thread wartet auf die DB – blockiert – aber blockiert nur sich selbst.
Andere Requests laufen in ihren eigenen Threads weiter.

Der Preis: Speicher.
Jeder Thread hat seinen eigenen Call Stack, standardmäßig ~1MB in der JVM.
Bei 200 gleichzeitigen Requests: 200MB allein für Stacks.

Node.js wählt von Grund auf einen anderen Ansatz.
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
Node.js wählt einen anderen Weg: nie blockieren.

Ein einziger Thread für JavaScript-Code.
Ein Prozess wird gestartet – und der Thread kehrt sofort zurück.
Wenn die Antwort kommt, wird ein Callback ausgeführt.

Der entscheidende Unterschied zu Java:
In Java schreibst du Thread-Code und verwaltest Locks.
In Node.js registrierst du Callbacks – keine Race Conditions, kein synchronized.

Aber wie funktioniert das technisch? Wer kümmert sich ums Warten,
wenn der JavaScript-Thread es nicht tut?
Das beantwortet der nächste Slide.


nur zur info:
Stell dir vor, zwei Threads wollen gleichzeitig dieselbe Variable ändern.
Race Condition ist das Problem: beide lesen den alten Wert, beide schreiben ihren neuen Wert – einer überschreibt den anderen. Das Ergebnis hängt davon ab, wer zufällig schneller ist. Schwer zu reproduzieren, schwer zu debuggen.
Lock ist die Lösung: bevor ein Thread die Variable anfasst, sperrt er sie. Der andere Thread muss warten bis der Lock freigegeben wird. Nur einer darf gleichzeitig rein.
-->

---

### Node.js von innen

<EventLoop />
<!--
Jetzt sehen wir live, wie der Event Loop denkt – am konkreten Beispiel.

Wir haben vier Zeilen Code: zwei synchrone console.log Aufrufe,
ein setTimeout mit 0ms Delay, und ein Promise.

Klicken wir uns durch.

Schritt 1-2: console.log('Start') landet direkt auf dem Call Stack und läuft sofort.
Synchroner Code blockiert alles andere – er läuft immer zuerst durch.

Schritt 3-4: setTimeout übergibt den Callback an libuv.
Nicht an den Stack, nicht an eine Queue – erst mal an die Web APIs.
Der Timer läuft im Hintergrund, der Haupt-Thread macht sofort weiter.

Schritt 5: Promise.resolve() ist sofort fertig.
Der then-Callback landet in der Microtask Queue – nicht in der Macrotask Queue.
Das ist der entscheidende Unterschied.

Schritt 6: console.log('Ende') läuft. Stack ist jetzt leer.
Timer ist abgelaufen – Callback wandert in die Macrotask Queue.

Schritt 7: Event Loop sieht: Stack leer. Was jetzt?
Microtask Queue zuerst – immer. Promise-Callback kommt dran.

Schritt 8: Microtask Queue ist leer. Jetzt erst die Macrotask Queue.
Timer-Callback läuft.

Die Reihenfolge: Start → Ende → Promise → Timer.
Nicht weil Promise schneller ist – sondern weil Microtasks
strukturell vor Macrotasks kommen. Das ist der Event Loop von innen.

Und genau hier setzt Effect.ts auf – dazu kommen wir gleich.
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
Effect.ts sitzt obendrauf – es ersetzt den Event Loop nicht, es nutzt ihn.

Effect-Code ist zunächst eine reine Beschreibung: nichts läuft.
Erst Effect.runPromise oder runSync startet die Ausführung.

Dann erstellt die Effect-Runtime einen Root Fiber –
einen leichtgewichtigen logischen Thread.
runLoop() interpretiert die Effect-Kombinatoren: map, flatMap, und so weiter.

Entscheidend ist der Scheduler: Nach 2048 Operationen yieldet ein Fiber –
er gibt Kontrolle zurück an den Event Loop via setImmediate.
So können andere Fibers und andere I/O-Callbacks dran kommen.

Aber wenn die DB-Antwort zurückkommt – was ist das eigentlich für ein Wert?
Das ist das nächste Problem.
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
Wir haben das Warten-Problem gelöst.

Aber jetzt taucht das nächste Problem auf:
Was kommt eigentlich aus der DB zurück?

Der Typ ist `any`. TypeScript weiß nichts über die Form der Daten.
Das bedeutet: kein Autocomplete, keine Fehlermeldungen bei Tippfehlern,
und keine Garantie dass die Daten zur Laufzeit die erwartete Form haben.

Das ist das Typen-Problem an der Grenze zwischen unserem Code und der Außenwelt.
HTTP-Requests, DB-Ergebnisse, Environment-Variablen – alles kommt als `any` rein.

Wie geht Java damit um? Und was macht TypeScript anders?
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

<div v-click class="mt-12 mx-4 text-sm w-[550px]">
<ol>
<li>Java-Bytecode enthält Typinformationen.</li>
<li>Die JVM bewacht Typen zur Laufzeit.</li>
<li>Jackson + Bean Validation übernehmen </li>
<li class="list-none">Deserialisierung und Prüfung.</li>
</ol>

</div>

<!--
Java-Bytecode enthält noch Typinformationen – die JVM kennt den Typ zur Laufzeit.

Jackson liest JSON und deserialisiert es in ein typisiertes Objekt.
Wenn das JSON nicht passt, gibt es eine Exception.

Das ist ein Runtime-Guard: die JVM und Jackson prüfen aktiv
ob die Daten die erwartete Form haben.

TypeScript macht das anders – und das führt direkt zu einem Problem.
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

<v-click>

```
TypeScript → tsc → JavaScript → V8
                 ↑
         Typen verschwinden hier
```

</v-click>
</div>

<!--
Hier liegt das Problem.

tsc macht zwei Dinge in einem Schritt:
Erstens prüft er alle Typen und gibt Fehler aus wenn etwas nicht stimmt.
Zweitens entfernt er alle Typ-Annotationen – reines JavaScript bleibt übrig.

V8 führt JavaScript aus – es kennt keine TypeScript-Typen.
JSON.parse gibt `any` zurück – TypeScript beschwert sich nicht
wenn wir das einem User-Typ zuweisen, weil JSON.parse bereits `any` ist.

Zur Laufzeit: kein Crash, aber user.name könnte undefined sein.
Stille Bugs – die schlimmste Art.

Die Lösung ist, Typen und Laufzeit-Validierung zusammenzubringen.
Genau das macht Effect Schema.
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
Effect Schema löst das Problem mit einem einzigen Konzept:
ein Objekt, das gleichzeitig Laufzeit-Validierung und TypeScript-Typ bereitstellt.

Der Schema-Typ hat drei Parameter.
Type: der TypeScript-Typ nach dem Dekodieren – das was wir in unserem Code nutzen.

Encoded: der Typ der Eingabe – meist unknown, string oder ein raw DB-Objekt.

Requirements: optionale Abhängigkeiten, meistens leer.

Decode und Encode sind die zwei Richtungen:
Decode: von außen nach innen – unbekannte Daten werden validiert und getypt.
Encode: von innen nach außen – typisierte Daten werden serialisiert.

Für uns ist decode der wichtigste Schritt – schauen wir uns das konkret an.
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
So sieht das konkret aus.

Schema.Struct ist ein Wert zur Laufzeit – kein Typ der wegkompiliert wird.
Er kann JSON prüfen, einen Fehler werfen wenn etwas nicht stimmt,
und gibt uns gleichzeitig den TypeScript-Typ über typeof UserSchema.Type.

Wie nutzen wir das in der Praxis? Das sehen wir jetzt.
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
Schema.decodeUnknown nimmt einen unbekannten Wert –
also das Rohergebnis der DB-Abfrage –
und validiert ihn gegen das Schema.

Zwei Dinge passieren gleichzeitig:
Erstens Laufzeit-Validierung – wir wissen zur Laufzeit ob die Daten stimmen.
Zweitens TypeScript-Typ – der Compiler weiß danach was user enthält.

Wenn die Daten nicht passen, gibt decodeUnknown einen typisierten Fehler zurück.
Und das ist der Schlüssel: decodeUnknown gibt einen Effect zurück –
Fehler sind also im Typ sichtbar, nicht nur zur Laufzeit.

Bevor wir das alles zusammensetzen, müssen wir noch ein Konzept klären,
das direkt mit diesen typisierten Fehlern zusammenhängt: Structural Typing.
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
In Java zählt der Name des Typs – das nennt sich Nominal Typing.

Cat ist nicht Dog – auch wenn beide dieselben Methoden haben.
Der Compiler prüft die Typnamen, nicht die Struktur.
Explizite Vererbungshierarchie ist erforderlich.

Das hat Vorteile: Man weiß immer, was ein Wert ist.
Cat und Dog sind niemals versehentlich austauschbar.

TypeScript entscheidet sich für einen anderen Ansatz.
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
TypeScript nutzt Structural Typing – die Form zählt, nicht der Name.

Das wird auch Duck Typing genannt: wenn etwas wie eine Ente aussieht
und quakt – ist es eine Ente.
Kein explizites `implements` nötig.

Das ist sehr flexibel und reduziert Boilerplate.
Aber es hat einen Nachteil: zwei Typen mit derselben Form sind austauschbar –
auch wenn das semantisch nicht gewollt ist.

Genau dieses Problem taucht bei Fehlertypen auf:
Wenn zwei Fehlerklassen dieselben Felder haben, kann TypeScript sie nicht unterscheiden.
Die Lösung sind Discriminated Unions – und die führen direkt zu catchTag, das ihr kennt.
-->

---

### Union Types & Discriminated Unions

<div class="mt-4 scale-70 origin-top-left w-[1200px]">

```ts
// Union: ein Wert, mehrere mögliche Typen
type Result = User | NotFoundError | NetworkError;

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
Union Types sind einer der größten Vorteile von TypeScript gegenüber Java.

User | NotFoundError | NetworkError bedeutet: einer von diesen drei.
Das ist der E-Parameter in Effect<A, E, R> – ihr kennt das von catchTag.

Das _tag-Feld löst das Structural-Typing-Problem:
Zwei Fehler mit denselben Feldern sind jetzt sicher unterscheidbar.
TypeScript weiß im switch-Branch genau welche Felder verfügbar sind.

In Java bräuchte man dafür eine Vererbungshierarchie, Enums, oder seit Java 17 sealed classes.
TypeScript macht das mit einem | Zeichen – kein Boilerplate.

Und catchTag aus Session 1 macht intern genau diesen switch auf _tag.
Der E-Parameter akkumuliert Fehler als Union automatisch.

Jetzt haben wir alle Konzepte beisammen.
Zeit, alles zusammenzusetzen.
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

<v-click>
Eine normale Funktion läuft durch bis sie fertig ist.
Eine Generator-Funktion <strong>pausiert</strong> bei jedem `yield`, macht erst weiter wenn jemand `.next()` aufruft.
</v-click>

<!--
Bevor wir Effect.gen anschauen, müssen wir kurz verstehen was dahinter steckt.

Eine normale Funktion läuft von oben nach unten durch – kein Pausieren, kein Zurückspringen.

Eine Generator-Funktion ist anders. Das Sternchen nach function macht sie zu einem Generator.
yield ist der Pausepunkt: die Funktion gibt einen Wert zurück und friert ein.
Erst wenn von außen .next() aufgerufen wird, läuft sie weiter – bis zum nächsten yield.

Das Wichtige: die Funktion merkt sich wo sie war. Lokale Variablen bleiben erhalten.

Aber was ist dann der Unterschied zwischen yield und yield*?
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
yield gibt einen einzelnen Wert nach außen und pausiert.

yield* ist anders: es delegiert die Kontrolle komplett an einen anderen Generator.
Alle Werte die der innere Generator produziert, werden direkt weitergegeben –
als wären sie Teil des äußeren Generators.

Und genau das nutzt Effect.gen.
yield* db.queryOne() bedeutet: delegiere an diesen Effect,
warte auf sein Ergebnis, und mach dann hier weiter.

Effect.gen ist im Grunde ein Generator, der von außen .next() aufruft –
und dabei den Event Loop nicht blockiert.
Das sehen wir jetzt an unserem beispiel.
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
Unser Beispiel, jetzt vollständig:

<!--
Jetzt bauen wir den Code zusammen, den wir die ganze Session
im Kopf hatten: GET /users/42, vollständig typisiert, mit Fehlerbehandlung.

Schritt 1: Schema definieren – das kennen wir bereits.

Das Schema ist die Brücke zwischen der Außenwelt und unserem Code.
Es gibt uns sowohl den Laufzeit-Guard als auch den TypeScript-Typ.

Schritt 2 kommt auf dem nächsten Slide: die eigentliche Logik.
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
    const raw = yield* db.queryOne(...);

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
Schritt 2: getUser implementieren.

yield* db.queryOne: startet die DB-Abfrage, non-blocking – dank Event Loop.
Wenn kein Ergebnis: Effect.fail mit einem typisierten NotFoundError.
yield* decodeUser: validiert die Rohdaten gegen das Schema – dank Effect Schema.

Der Rückgabetyp ist automatisch:
Effect<User, NotFoundError | ParseError, never>

TypeScript zählt alle möglichen Fehler automatisch mit –
als Discriminated Union, die wir gleich behandeln können.

Schritt 3: Fehlerbehandlung und Ausführung.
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
Schritt 3: Fehlerbehandlung und Ausführung.

catchTag behandelt NotFoundError anhand des _tag-Felds – exakt der Discriminated Union,
die wir gerade besprochen haben.
map transformiert das Ergebnis in eine HTTP-Response-Form.
Effect.runPromise führt das Programm aus – das ist der einzige Punkt,
wo wir den Effect-Kontext verlassen und den Event Loop tatsächlich anstoßen.

Was wir jetzt haben – und das ist der rote Faden der ganzen Session:
Non-blocking I/O durch den Node.js Event Loop.
Laufzeit-Validierung durch Effect Schema.
Typisierte Fehler durch Discriminated Unions und catchTag.
Lesbare sequentielle Syntax durch Effect.gen.

Das ist unser Stack – von innen.
Fragen bevor wir anfangen?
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
Einmal durch die Tabelle – ein Satz pro Zeile.

Den Bogen schließen:

Wir haben heute dasselbe Beispiel – GET /users/42 –
durch den ganzen Stack gezogen.

Node.js löst das Warten-Problem mit dem Event Loop und libuv.
Effect Fibers bauen darauf auf und geben uns faire Scheduling-Semantik.
TypeScript verliert Typen zur Laufzeit – das ist das Typen-Problem.
Effect Schema löst es: Laufzeit-Validierung und TypeScript-Typ in einem.
Discriminated Unions geben uns typisierte Fehler ohne Boilerplate.
Effect.gen fasst alles zusammen – lesbarer Code, volle Typsicherheit.

Jetzt bauen wir das zusammen. Habt ihr noch Fragen?
-->

---

Quellen:

Node:

- Node.js: https://nodejs.org/
- libuv: https://docs.libuv.org/
- V8: https://v8.dev/

Effect:

- API Docs: https://effect-ts.github.io/effect/
- Effect Docs: https://effect.website/
- Effect Source: https://github.com/Effect-TS/effect
- Effect Discord: https://discord.gg/effect-ts

```

```
