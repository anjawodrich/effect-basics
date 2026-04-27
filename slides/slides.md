---
theme: default
title: Effect Basics
author: Ethan Niser
lineNumbers: false
record: false
highlighter: shiki
drawings:
  persist: false
info: |
  ## Effect Basics

  Eine interaktive Einführung in [Effect](https://effect.website)
---

# Einführung in grundlegende Effect-Konzepte

---

# Effect macht unsere Programme leichter verständlich

<!--
Im Wesentlichen ist Effects größter Vorteil, dass es unsere Programme leichter verständlich macht.
Das Ergebnis davon sind all die großen Schlagwörter, die man auf der Startseite sieht:
"Maximum Type-safety", „more composable, reusable and testable".

Das sind alles großartige Dinge, aber der Kern davon ist ein Framework, das uns ermöglicht, auf eine Weise zu programmieren, die **leichter verständlich** ist.
-->

---

# Agenda

  <v-clicks>
  
  - Effect, Funktionen und wofür das alles?
  - Ausführen und Erstellen von Effekten
  - Kombinatoren
  - Fehlerbehandlung
  - Weitere Effect Konzepte
  - Q & A

  </v-clicks>

<br>

---

```yaml
layout: section
```

# Was ist ein 'Effect'?

<!-- Was ist eigentlich ein effekt??
Die formale Definition von einem Effekt lautet: -->

---

# Was ist ein 'Effect'?

<ul>
  <li>"Something brought about by a cause or agent"</li>
  <li v-click>Side effects</li>
  <li v-click>Der `Effect`-Typ</li>
</ul>

<!-- Something brought about by a cause or agent
also „Etwas, das durch eine Ursache oder einen Akteur hervorgebracht wird"

Wenn wir Programme schreiben, haben wir Effekte, die sich auf die Außenwelt auswirken.
Manche Programmiersprachen versuchen, diese Seiteneffekte zu strukturieren und einzufangen,
damit sie leichter kontrollierbar sind.

Beispiele für Seiteneffekte:
- Datenbankzugriffe
- HTTP-Anfragen
- Schreiben in eine Datei

Und dann haben wir den Effect-Typen, der den Kern von Effect ausmacht.
Geht man auf die Webseite von Effect, findet man folgende Definition:
-->

---

```yaml
layout: quote
```

> "An `Effect` is a description of a program that is lazy and immutable"

<!--
Drei Wörter stechen hier heraus:

- Was ist ein Programm?
    - Eine Reihe von Schritten – vielleicht ein kurzes JavaScript-Skript
    - Erst wenn wir das Skript mit Node ausführen, wird es tatsächlich ausgeführt
- Was bedeutet „lazy" (träge) sein?
    - Arbeit verzögern, bis sie gebraucht wird
    - Wir verzögern also die Ausführung des Skripts, bis wir es explizit starten
    - Und selbst wenn wir es ausführen, sind manche Aspekte lazy
    - Wir führen Zeile für Zeile aus und beenden bei einem nicht abgefangenen Fehler
- Was bedeutet „immutable" (unveränderlich) sein?
    - Nicht veränderbar sein
    - Unser Skript hier ist also unveränderlich, nachdem wir es an Node übergeben haben
-->

---

```yaml
layout: fact
```

# Funktionen!

<!-- Was gewinnen wir mit Effect im Vergleich zu gewöhnlichen Funktionen? -->

---

```ts
type Function<Args, T> = (...args: Args) => T;
```

<v-click>

```ts
type SaferFunction<Args, T, E> = (...args: Args) => T | E;
```

</v-click>

<br><br>

<v-click>

```ts
declare function Foo(): "baz" | "bar" | Error;
const result = Foo();
const error = result instanceof Error;

declare function Foo2(): "baz" | "bar";
const result2 = Foo2();
const error = result2 !== "baz";
```

</v-click>

<!-- Hier sehen wir einen gewöhnlichen Funktionstypen. Wir haben eine Funktion,
die Argumente als Parameter entgegennimmt und einen Wert zurückgibt.
Das Problem mit dieser Typisierung ist, dass Fehler hier nicht modelliert werden.
Zwar können wir Fehler mit try/catch abfangen, aber der Typ verrät uns nicht,
welche Art von Fehler auftreten kann.

Wir könnten einen sichereren Typen definieren, der eine Union zurückgibt –
also entweder einen Fehler oder einen Wert. Das ist aber auch nicht ideal,
wie wir gleich sehen werden. Das Problem bei einer Union ist, dass es schwer wird, Fehler zu unterscheiden.

Im ersten Beispiel verwenden wir `instanceof Error` um den Fehler zu erkennen,
im zweiten Beispiel verwenden wir strict equals.
Man könnte natürlich auch Tagged Errors verwenden.

Das grundlegende Problem bleibt aber: Sobald wir Funktionen kombinieren,
wird die Fehlerbehandlung schnell unhandlich. -->

---

```ts
declare function Inner(): "baz" | "bar" | Error;

function Outer(): number | Error {
  const result = Inner();
  if (result instanceof Error) {
    return result;
  }
  return result.length;
}
```

<br>

<h2 v-click>Gezwungen, Fehler an <b>jeder</b> einzelnen Stelle zu behandeln, auch wenn es uns egal ist</h2>

<!-- Anhand dieses Beispiels sehen wir das Problem zusammengesetzter Funktionen mit Unions.

Wir haben eine äußere Funktion `Outer`, die eine innere Funktion `Inner` aufruft –
beide können Fehler zurückgeben.

Wir wollen den Rückgabewert von `Inner` nur dann weiterverwenden, wenn kein Fehler aufgetreten ist.
Also müssen wir manuell prüfen, ob `result` ein `instanceof Error` ist, bevor wir weitermachen können.

Bei vielen verschachtelten Funktionen wird das schnell unübersichtlich. -->

---

## `Effect`s sind anders

<br><br>

```ts
type Effect<Value, Error = never> = /* unimportant */;
```

<br>

```ts
declare const foo: Effect<number, never>;
// also the same as Effect<number>
```

<br>

```ts
declare const bar: Effect<number, Error>;
```

<!-- Effect hat einen eigenen Error-Typ-Parameter.
Ein Effect gibt entweder einen Value oder einen Error zurück,
wobei Error standardmäßig `never` ist – d.h. dieser Effect kann nie einen Fehler werfen.


Hier haben wir unser erstes Effect mit den Parametern `number` und `never`,
was dasselbe ist wie `Effect<number>`. Es gibt also immer eine Zahl zurück und wirft nie einen Fehler.

Dieses Effect gibt entweder eine Zahl zurück oder einen Fehler vom Typ `Error`.

Der entscheidende Vorteil:
Wir können Fehlertypen explizit im Typsystem beschreiben.
Das löst das vorherige Problem mit zusammengesetzten Funktionen elegant –
dazu kommen wir aber noch. -->

---

```ts
import { db } from "./db";

function getUser(id: number): User {
  return db.users.getById(id);
}
```

<br>

<v-click>

```ts
function getUser(db: DataBase, id: number): User {
  return db.users.getById(id);
}
```

</v-click>

<!-- Das Nächste, was wir mit Effect gewinnen, ist eine saubere Handhabung von dependencies.
In diesem Beispiel wird die Datenbankabhängigkeit implizit importiert.

Das macht es schwierig, die Implementierung auszutauschen – zum Beispiel in Tests.
Eine bessere Lösung wäre, die Abhängigkeit als Funkationsparameter zu übergeben.

So können wir in Tests entweder eine echte Datenbank oder eine In-Memory-Datenbank übergeben –
Hauptsache, sie entspricht dem `DataBase`-Interface. -->

---

```ts
function updateEmail(
  db: DataBase,
  logger: Logger,
  emailService: EmailService,
  id: number,
  newEmail: string,
): User {
  const user = db.users.getById(id);
  db.users.updateEmail(id, newEmail);
  logger.info(`Updated email for user ${id}`);
  emailService.sendConfirmation(newEmail);
  return user;
}
```

<!-- Das Problem ist, dass der Code selten so einfach bleibt.
Bei vielen dependencies wird die Parameterliste schnell unübersichtlich. -->

---

```ts
type Effect<Value, Error = never, Requirement = never>
```

<v-clicks>

```ts
declare const getUser: Effect<User, NotFoundError, DataBase>;
```

```ts
declare const updateEmail: Effect<
  User,
  NotFoundError,
  DataBase | Logger | EmailService
>;
```

<!-- prettier-ignore -->
```ts
const runnable: Effect<User, NotFoundError, never> = 
  provideService(getUser, db);
const testable: Effect<User, NotFoundError, never> = 
  provideService(getUser, mockDb);
```

</v-clicks>

<!-- Das führt uns zum dritten Typ-Parameter des Effect-Typen: `Requirement`.
Er beschreibt, welche Services ein Effect benötigt, um ausgeführt zu werden.

Dieses Effect gibt einen `User` zurück, wirft im Fehlerfall einen `NotFoundError`,
und benötigt eine `DataBase` als Service.
Es beschreibt also nur, wie der Effect aussieht – noch ohne konkrete Implementierung.


Hier sehen wir ein Effect, das gleich drei verschiedene Services benötigt.

Sobald wir die benötigten Services bereitstellen, verschwindet `Requirement` aus dem Typ.
Der Effect wird zu `never` im Requirement-Parameter – er ist nun ausführbar.
Im Test können wir einfach eine Mock-Datenbank übergeben. -->

---

# Sync vs Async

<br>

```ts
// Diese Funktion ist async, weil sie eine async Funktion aufruft
declare async function getUser(id: number): Promise<User>;

// Diese Funktion MUSS nun auch async sein, nur weil sie getUser aufruft
async function renderUser(id: number): Promise {
  const user = await getUser(id);
  console.log(user);
}

// Und diese auch...
async function main(): Promise {
  await renderUser(1);
}
```

<br>

<!-- prettier-ignore -->
```ts
// Kein async/await – einfach ein Effect
const getUser = (id: number): Effect => ...

// Kein async nötig – einfache Komposition
const renderUser = (id: number): Effect =>
  pipe(getUser(id), Effect.map(user => console.log(user)))

// Erst hier, am Rand des Programms, führen wir aus
Effect.runPromise(renderUser(1))
```

<!-- Ein weiterer großer Vorteil von Effect ist die Abstraktion zwischen synchronem und asynchronem Code.

In normalem JavaScript können wir asynchrone Funktionen nur aus anderen asynchronen Funktionen aufrufen –
das fuehrt zu einem „Coloring Problem": async-Funktionen „färben" alles, was sie aufruft, ebenfalls async.

Mit Effect verschwindet dieses Problem – es gibt nur einen Typen, egal ob sync oder async:

-->

---

# Erstellen von `Effect`s

<br>

<v-click>

async, asyncEffect, asyncEither, asyncOption, die, dieMessage, dieSync, fail, failCause, failCauseSync, failSync, gen, never, none, promise, succeed, succeedNone, succeedSome, suspend, sync, unit, withClockScoped, withConsoleScoped, yieldNow

</v-click>

<v-click>

- `succeed` / `fail` für Werte
- `sync` / `try` für synchrone Funktionen
- `promise` / `tryPromise` für asynchrone Funktionen
- `async` für asynchrone Callbacks

</v-click>

<!-- Wir kommen nun zu dem Punkt, wo wir einen Effekt erstellen. Laut doku gibt es ueber 20 Funktionen, um einen Effect zu erstellen. Aber die werden wir uns heute nicht anschauen.

Wir schauen uns heute diese 7 an.

 -->

---

```ts
// succeed / fail: für einfache Werte
const success = Effect.succeed(42); // Effect<number, never, never>
const failure = Effect.fail(new Error("etwas ist schiefgelaufen")); // Effect<never, Error, never>

// sync / try: für synchrone Funktionen
const now = Effect.sync(() => Date.now()); // Effect<number, never, never>

// try: wenn die Funktion einen Fehler werfen könnte
const parsed = Effect.try(() => JSON.parse("{ ungültiges json }")); // Effect<any, UnknownException, never>
```

---

```ts
// promise / tryPromise: für asynchrone Funktionen
// promise: wenn die Promise nie rejected
const user = Effect.promise(() => fetch("/api/user").then((r) => r.json())); // Effect<any, never, never>

// tryPromise: wenn die Promise rejecten könnte
const data = Effect.tryPromise(() => fetch("/api/user").then((r) => r.json())); // Effect<any, UnknownException, never>

// async: für asynchrone Callbacks.
const fileContent = Effect.async<string, Error>((resume) => {
  fs.readFile("datei.txt", (err, data) => {
    if (err) resume(Effect.fail(err));
    else resume(Effect.succeed(data.toString()));
  });
});
```

<!--
Der Unterschied zwischen `sync` und `try` bzw. `promise` und `tryPromise`:
- async: fuer asynchrone Operationen. zwar kein promise, aber fs.readFile ist eine asynchrone operation.
- Ohne `try`: Wir versprechen dem Compiler, dass kein Fehler auftreten kann
- Mit `try`: Mögliche Fehler werden als `UnknownException` im Typsystem sichtbar
-->

---

# Ausführen von `Effect`s

### Nun haben wir einige Effects, aber sie tun nichts...

<br>

<v-click>

- `runSync` für synchrone Effects
- `runPromise` für asynchrone Effects
- `runSyncExit` / `runPromiseExit` um den Fehler als Wert zu erhalten, statt ihn zu werfen

</v-click>

<!-- Wie wir am Anfang schon in der Definition gesehen haben, zeichnet Effekte aus, dass sie lazy sind. Sie tun also nichts, sie beschreiben lediglich was sie in der theorie machen.

Wie koennen wir nun also Werte aus Effekten extrahieren. -->

---

# Ausführung

```ts
const foo = () => Date.now();
```

```ts
console.log(foo); // [Function: foo]
```

```ts
console.log(foo()); // 1707076796922
```

<br>

<v-click>

```ts
const effectFoo = Effect.sync(() => Date.now());
```

```ts
console.log(effectFoo);
// { _id: 'Effect', _op: 'Sync', i0: [Function: foo] }
```

```ts
console.log(Effect.runSync(effectFoo)); // 1707076796922
```

</v-click>

<!-- Funktionen sind in JavaScript Objekte – also Werte.
Loggen wir den Wert einer Funktion, erhalten wir die Funktion selbst.
Erst wenn wir sie aufrufen, tut sie etwas.

Effects funktionieren ähnlich: Sie sind zunächst nur eine Beschreibung – ein Wert.
Loggen wir einen Effect, sehen wir seine interne Struktur.
Erst wenn wir ihn explizit ausführen, passiert tatsächlich etwas. -->

---

```ts
const myEffect = Effect.succeed(42);

// runSync – für synchrone Effects
const value = Effect.runSync(myEffect);
console.log(value); // 42

// runPromise – für asynchrone Effects
const value2 = await Effect.runPromise(myEffect);
console.log(value2); // 42

// runSyncExit – Fehler wird nicht geworfen, sondern als Wert zurückgegeben
const exit = Effect.runSyncExit(Effect.fail("etwas ist schiefgelaufen"));
console.log(exit);
// { _tag: 'Failure', cause: { _tag: 'Fail', error: 'etwas ist schiefgelaufen' } }
```

<!--

Der Unterschied zwischen `runPromise` und `runSyncExit` / `runPromiseExit`:
- Ohne `Exit`: Ein Fehler wird als Exception geworfen – aber das ist in Ordnung,
  denn wir befinden uns bereits am Rand des Programms. Innerhalb des Effects
  haben wir alle Fehler bereits sauber mit Kombinatoren wie `catchAll` behandelt.
- Mit `Exit`: Der Fehler wird als Wert zurückgegeben – nützlich, wenn wir
  das Ergebnis noch weiterverarbeiten wollen, z.B. für Logging oder Tests.
-->

---

# Programme aufbauen

- Bisher sind unsere Programme ziemlich begrenzt

```ts
const getDate = () => Date.now();
const double = (x) => x * 2;

const doubleDate = () => {
  const date = getDate();
  return double(date);
};
```

 <!--
Bisher können wir nur einfache Effects erstellen und sie ausführen, um Werte zu erhalten.
Was uns noch fehlt, ist die Möglichkeit, Effects miteinander zu komponieren – also zu verknüpfen.

Mit gewöhnlichen Funktionen ist das einfach: Wir rufen eine Funktion auf,
nehmen ihren Rückgabewert und übergeben ihn an die nächste Funktion.

Wie machen wir das aber mit Effects?

-->

---

```ts
const getDate = Effect.sync(() => Date.now());
const double = (x) => x * 2;
```

```ts
const doubleDate = Effect.sync(() => {
  const date = Effect.runSync(getDate);
  return double(date);
});
```

<br>
<br>

<v-click>

## Führe `Effect`s an den **RÄNDERN** deines Programms aus

</v-click>

<!--
Das hier ist ein Anti-Pattern: Effects innerhalb von anderen Effects auszuführen.
Effects sollten nur an den äußersten Stellen des Programms ausgeführt werden –
also zum Beispiel im Einstiegspunkt der Anwendung.
Stattdessen verwenden wir Kombinatoren, um Effects zu komponieren. -->

---

# Kombinatoren!

- `map`: Transformiere den Wert eines Effects
- `flatMap`: Transformiere den Wert eines Effects in einen anderen Effect
- `tap`: Führe einen Seiteneffekt aus, ohne den Wert zu ändern
- `all`: Führe mehrere Effects zu einem einzigen Effect zusammen

<!--
Kombinatoren sind Funktionen, die Effects miteinander verknüpfen –
ohne sie auszuführen. So bauen wir unser Programm Schritt für Schritt auf.
-->

---

```ts
const two = Effect.succeed(2);

// map: Wert des Effects wird transformiert
const doubled = Effect.map(two, (n) => n * 2);
// Effect.Effect<number, never, never>

// map: ❌ doppelt verpackt!
const saved = Effect.map(doubled, (value) =>
  Effect.tryPromise(() => db.save(value)),
); // Effect<Effect<number>, never, never>

// flatMap:
const saved = Effect.flatMap(doubled, (value) =>
  Effect.tryPromise(() => db.save(value)),
); // Effect<void, UnknownException, never>
```

<!-- map nimmt also den Wert aus dem Effect, transformiert ihn, und verpackt das Ergebnis automatisch wieder in einen Effect.

Haben wir eine transformation, die selbst wiederum ein Effect erstellt, dann benoetigen wir flatMap.
map wuerde den Effect nur noch einmal in ein Effect verpacken:
-->

---

```ts
// tap: Loggen, ohne den Wert zu verändern – der Effect gibt weiterhin den User zurück
const withLogging = Effect.tap(saved, (value) =>
  Effect.sync(() => console.log("Gespeichert:", value)),
);

// all: Mehrere Effects gleichzeitig ausführen und die Ergebnisse zusammenführen
const getUser = Effect.succeed({ name: "Alice" });
const getConfig = Effect.succeed({ theme: "dark" });
const combined = Effect.all([getUser, getConfig]);
console.log(Effect.runSync(combined));
// Ergebnis: [{ name: "Alice" }, { theme: "dark" }]
```

---

# Fehlerbehandlung

- `catchAll`: Erhole dich von allen Fehlern
- `catchTag`: Erhole dich von einem spezifischen Fehler
- `mapError`: Transformiere den Fehler eines Effects
- `match`: Behandele beide Fälle
- `either`: Verschiebe den Fehler in den Erfolgskanal

<!--
Wir haben jetzt gesehen, wie wir Effects erstellen und komponieren können.
Aber was passiert, wenn etwas schiefläuft? Wie geht Effect nun so viel besser mit Fehlern um?
-->

---

```ts
class NotFoundError {
  readonly _tag = "NotFoundError";
}
class NetworkError {
  readonly _tag = "NetworkError";
}

const getUser = Effect.fail(new NotFoundError());
// Effect<never, NotFoundError, never>
```

<!--
Wir definieren zunächst zwei Fehlerklassen mit einem `_tag` Feld.
Dieses Tag ist wichtig – es ermöglicht uns später, gezielt auf einzelne Fehlertypen zu reagieren.

`getUser` ist ein Effect, der immer einen `NotFoundError` wirft.
Im Typsystem sehen wir das sofort: `Effect<never, NotFoundError, never>`

Wie koennen wir nun mit den Fehlern umgehen?
-->

---

```ts
// catchAll: Alle Fehler abfangen und einen Standardwert zurückgeben
const recovered = Effect.catchAll(getUser, (error) =>
  Effect.succeed({ name: "Gast" }),
);
// Effect<User, never, never> – kein Fehler mehr möglich

// catchTag: Nur einen bestimmten Fehler abfangen
const recovered2 = Effect.catchTag(getUser, "NotFoundError", (error) =>
  Effect.succeed({ name: "Gast" }),
);
// NetworkError würde hier weitergegeben werden
```

<!--
`catchAll` fängt jeden Fehler ab – der Fehlertyp im Effect verschwindet komplett zu `never`.
Das ist nützlich, wenn wir uns nicht für den genauen Fehlertyp interessieren.

`catchTag` ist präziser: Wir reagieren nur auf `NotFoundError`.
Hätte unser Effect auch einen `NetworkError`, würde dieser weitergegeben werden –
der Compiler erinnert uns daran, dass wir ihn noch behandeln müssen.

Manchmal wollen wir den Fehler aber nicht abfangen, sondern nur transformieren.
-->

---

```ts
// mapError: Den Fehler transformieren, z.B. für eine einheitliche Fehlerstruktur
const mapped = Effect.mapError(getUser, (error) => ({
  message: "Benutzer nicht gefunden",
  code: 404,
}));

// match: Beide Fälle behandeln – Erfolg und Fehler
const message = Effect.match(getUser, {
  onFailure: (error) => "Fehler: Benutzer nicht gefunden",
  onSuccess: (user) => `Hallo, ${user.name}!`,
});
// Effect<string, never, never> – immer ein string, nie ein Fehler
```

<!--
`mapError` transformiert den Fehler, ohne ihn abzufangen – nützlich, um Fehler in ein
einheitliches Format zu bringen, z.B. für eine API-Antwort.

`match` behandelt beide Fälle gleichzeitig – Erfolg und Fehler – und gibt immer denselben Typ zurück.
Der Fehlertyp verschwindet komplett, weil wir beide Fälle explizit behandelt haben.

-->

---

```ts
// either: Fehler in den Erfolgskanal verschieben
const result = Effect.either(getUser);
// Effect<Either<User, NotFoundError>, never, never>

// Either hat zwei Zustände: Left (Fehler) und Right (Erfolg)
const message = Effect.map(result, (either) => {
  if (either._tag === "Left") {
    // Fehlerfall
    return `Fehler: ${either.left._tag}`;
  } else {
    // Erfolgsfall
    return `Hallo, ${either.right.name}!`;
  }
});
// Effect<string, never, never>
```

<!--
`either` ist besonders: Es verschiebt den Fehler in den Erfolgskanal als `Either`-Typ.
So können wir den Fehler wie einen gewöhnlichen Wert weitergeben und später behandeln –
ohne dass der Compiler uns sofort zur Fehlerbehandlung zwingt.

// Wir können nun mit map auf das Either reagieren, ohne Fehlerbehandlung zu erzwingen

Der entscheidende Vorteil gegenüber try/catch:
Der Compiler zwingt uns, alle möglichen Fehlertypen zu behandeln.
Vergessen wir einen Fehlerfall, sehen wir das sofort im Typsystem – nicht erst zur Laufzeit.
-->

---

# Weitere wichtige Konzepte in Effect

# Konzepte, die ihr spaeter auch verwenden werdet

- Schema: Datenvalidierung und -transformation
- Context / Layer: Dependency Injection
- Config: Konfigurationswerte aus der Umgebung
- Gen: Effects mit Generator-Syntax schreiben

---

# Fortgeschrittene Konzepte

- Stream – Umgang mit mehreren Werten über Zeit
- Schedule – Wiederholen und Retry-Logik
- Ref – Zustandsverwaltung
- Queue / PubSub – Kommunikation zwischen Fibers
- Fiber – Nebenläufigkeit

- STM – Atomare Transaktionen
- Layer – Komplexe Dependency Graphs
- Scope – Ressourcenverwaltung
- FiberRef – Fiber-lokaler Zustand
- Metric / Tracer – Observability

<!--
Wir haben jetzt die wichtigsten Grundbausteine von Effect kennengelernt:
Effects erstellen, komponieren und Fehler behandeln.

Effect bietet aber noch viele weitere mächtige Konzepte.

Ich kann euch nur wirklich die Dokumentation ans Herz legen. Hier werden viele Beispiele aufgefuehrt und gut erklaert.

Fragen zu unserer heutigen Session werde ich gerne versuchen zu beantworten.
-->

---

# Q & A

- https://effect.website
- https://discord.com/
- Effect Vienna - Meetup #2 - 27.05.26
