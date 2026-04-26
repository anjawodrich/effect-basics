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

# Effect macht unsere Programme leichter verständlich

<!--
Im Wesentlichen ist Effects größter Vorteil, dass es unsere Programme leichter verständlich macht.
Das Ergebnis davon sind all die großen Schlagwörter, die man auf der Startseite sieht:
„sicherer", „besser komponierbar", „besser beobachtbar".

Das sind alles großartige Dinge, aber der Kern davon ist ein Framework, das uns ermöglicht, auf eine Weise zu programmieren, die **leichter verständlich** ist.
-->

---

# Agenda

  <v-clicks>
  
  - Einführung in grundlegende Effect-Konzepte
  - Beispiele aus der Praxis
  - Q & A

  </v-clicks>

<br>

---

```yaml
layout: section
```

# Was ist ein 'Effect'?

<!-- Was ist eigentlich ein effekt??
Die formale Definition von einem Effekt lautet:  Something brought about by a cause or agent
also „Etwas, das durch eine Ursache oder einen Akteur hervorgebracht wird" -->

---

# Was ist ein 'Effect'?

<ul>
  <li>"Something brought about by a cause or agent"</li>
  <li v-click>Nebeneffekte?</li>
  <li v-click>Der `Effect`-Typ</li>
</ul>

<!-- Wenn wir Programme schreiben, haben wir Effekte, die sich auf die Außenwelt auswirken.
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

Das grundlegende Problem bleibt aber: Sobald wir Funktionen komponieren,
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

Dieses Effect gibt entweder eine Zahl zurück oder einen Fehler vom Typ `Error`.

Hier haben wir unser erstes Effect mit den Parametern `number` und `never`,
was dasselbe ist wie `Effect<number>`. Es gibt also immer eine Zahl zurück und wirft nie einen Fehler.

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

<!-- Das Nächste, was wir mit Effect gewinnen, ist eine saubere Handhabung von Abhängigkeiten.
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
  telemetry: Telemetry,
  id: number,
  newEmail: string,
): User {
  const user = db.users.getById(id);
  db.users.updateEmail(id, newEmail);
  logger.info(`Updated email for user ${id}`);
  telemetry.record("email-updated", { id });
  return user;
}
```

<!-- Das Problem ist, dass der Code selten so einfach bleibt.
Bei vielen Abhängigkeiten wird die Parameterliste schnell unübersichtlich. -->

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
  DataBase | Logger | Telemetry
>;
```

<!-- prettier-ignore -->
```ts
const runnable: Effect<User, NotFoundError, never> = 
  provideDependencies(getUser, db);
const testable: Effect<User, NotFoundError, never> = 
  provideDependencies(getUser, mockDb);
```

</v-clicks>

<!-- Das führt uns zum dritten Typ-Parameter des Effect-Typen: `Requirement`.
Er beschreibt, welche Services ein Effect benötigt, um ausgeführt zu werden.

Dieses Effect gibt einen `User` zurück, wirft im Fehlerfall einen `NotFoundError`,
und benötigt eine `DataBase` als Service.
Es beschreibt also nur, wie der Effect aussieht – noch ohne konkrete Implementierung. Hier sehen wir ein Effect, das gleich drei verschiedene Services benötigt.

Sobald wir die benötigten Services bereitstellen, verschwindet `Requirement` aus dem Typ.
Der Effect wird zu `never` im Requirement-Parameter – er ist nun ausführbar.
Im Test können wir einfach eine Mock-Datenbank übergeben. -->

---

# Sync vs Async

<br>

```ts
declare async function getUser(id: number): Promise<User>;
```

<br>
<br>

<!-- prettier-ignore -->
```ts
declare function getUser(id: number): 
  Effect<User, NotFoundError, UserRepo>;
```

<!-- Ein weiterer großer Vorteil von Effect ist die Abstraktion zwischen synchronem und asynchronem Code.

In normalem JavaScript können wir asynchrone Funktionen nur aus anderen asynchronen Funktionen aufrufen –
das sogenannte „Coloring Problem": async-Funktionen „färben" alles, was sie aufruft, ebenfalls async.

Effect löst dieses Problem, indem es gar nicht zwischen sync und async unterscheidet.
Es gibt nur einen Effect-Typen – egal ob die zugrundeliegende Operation synchron oder asynchron ist.
-->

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

<!-- Wir koemmen nun zu dem Punkt, wo wir einen Effekt erstellen.
Wir gehen ueber 7 funktionen, die einen effekt erstellen. Laut doku gibt es ueber 20 funktionen. Das werden wir aber heute nicht abdecken. -->

---

# Ausführen von `Effect`s

### Nun haben wir einige Effects, aber sie tun nichts...

<br>

<v-click>

- `runSync` für synchrone Effects
- `runPromise` für asynchrone Effects
- `runSyncExit` / `runPromiseExit` um den Fehler als Wert zu erhalten, statt ihn zu werfen

</v-click>

<!-- how do we pull or 'extract' the value out? -->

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

 <!-- can only create simple effects, can only run them to get values
  with functions we can compose them like this
 how do we do this in effect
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

<!-- Das hier ist ein Anti-Pattern: Effects innerhalb von anderen Effects auszuführen.
Effects sollten nur an den äußersten Stellen des Programms ausgeführt werden –
also zum Beispiel im Einstiegspunkt der Anwendung.
Stattdessen verwenden wir Kombinatoren, um Effects zu komponieren. -->

---

# Kombinatoren!

- `map`: Transformiere den Wert eines Effects
- `flatMap`: Transformiere den Wert eines Effects in einen anderen Effect
- `tap`: Führe einen Seiteneffekt aus, ohne den Wert zu ändern
- `all`: Führe mehrere Effects zu einem einzigen Effect zusammen

---

# Fehlerbehandlung

- `catchAll`: Erhole dich von allen Fehlern
- `catchTag`: Erhole dich von einem spezifischen Fehler
- `mapError`: Transformiere den Fehler eines Effects
- `match`: Behandele beide Fälle
- `either`: Verschiebe den Fehler in den Erfolgskanal

---

# Q & A
