---
theme: default
title: Effect Grundlagen
author: Effect Workshop
lineNumbers: false
record: false
highlighter: shiki
drawings:
  persist: false
info: |
  ## Effect Grundlagen

  Eine kurze Einführung in Effects Kernkonzepte
---

<div class="text-5xl">Effect Grundlagen</div>

Eine kurze Einführung in Effects Kernkonzepte

<div class="uppercase text-sm tracking-widest">
Effect Workshop
</div>

---

```yaml
layout: intro
```

# Was ist Effect?

Effect ist eine TypeScript-Bibliothek, die funktionale Programmierung praktisch macht.

Es bietet:
- **Typsichere** Fehlerbehandlung
- **Komponierbaren** asynchronen Code
- **Eingebaute** Dependency Injection
- **Leistungsstarke** Concurrency-Primitiven

---

```yaml
layout: statement
```

# Der Effect-Typ

---

```ts
type Effect<Erfolg, Fehler = never, Anforderungen = never>
```

Ein `Effect` ist eine unveränderliche Beschreibung eines Programms, das:
- Einen **Erfolgs**-Wert produzieren kann
- Mit einem **Fehler** scheitern kann
- Einige **Anforderungen** (Abhängigkeiten) benötigen kann

Wenn es mit seinen Abhängigkeiten ausgeführt wird, schließt es sich mit Erfolg oder Fehler ab.

---

```yaml
layout: two-cols
```

# Effects erstellen

| Funktion      | Eingabe                | Ausgabe                   |
| ------------- | ---------------------- | ------------------------- |
| `succeed(a)`  | `a`                    | `Effect<A>`               |
| `fail(e)`     | `e`                    | `Effect<never, E>`        |
| `sync(fn)`    | `() => A`              | `Effect<A>`               |
| `try(fn)`     | `() => A`              | `Effect<A, Error>`        |
| `promise(fn)` | `() => Promise<A>`     | `Effect<A>`               |
| `tryPromise`  | `() => Promise<A>`     | `Effect<A, Error>`        |

::right::

```ts
const erfolg = Effect.succeed(42);
const fehler = Effect.fail("Etwas ist schiefgelaufen");
const ausPromise = Effect.promise(() => fetch("/api/data"));
```

---

```yaml
layout: fact
```

# Effects ausführen

Effects sind **träge** (lazy) — sie werden nicht ausgeführt, bis du sie ausführst.

| Funktion              | Eingabe                | Ausgabe               |
| --------------------- | ---------------------- | --------------------- |
| `runSync(effect)`     | `Effect<A, E>`         | `A` (wirft `E`)       |
| `runPromise(effect)`  | `Effect<A, E>`         | `Promise<A>`          |
| `runSyncExit(effect)` | `Effect<A, E>`         | `Exit<A, E>`          |

```ts
const ergebnis = Effect.runSync(Effect.succeed(42)); // 42
```

**Regel:** Führe Effects nur an den **Rändern** deines Programms aus.

---

# Effects komponieren

## Das Problem

```ts
// Führe keine Effects innerhalb anderer Effects aus!
const schlecht = Effect.sync(() => {
  const wert = Effect.runSync(innererEffect);
  return wert * 2;
});
```

## Die Lösung: Kombinatoren

```ts
pipe(
  Effect.succeed(5),
  Effect.map((x) => x * 2),
  Effect.flatMap((x) => Effect.succeed(x + 1))
);
```

---

```yaml
layout: two-cols
```

# Häufige Kombinatoren

| Kombinator     | Beschreibung                           |
| -------------- | -------------------------------------- |
| `map(fn)`      | Transformiere den Erfolgs-Wert         |
| `flatMap(fn)`  | Verbinde Effects miteinander           |
| `tap(fn)`      | Seiteneffekt ohne Wertänderung         |
| `all([...])`   | Führe mehrere Effects parallel aus     |

::right::

```ts
pipe(
  Effect.succeed(5),
  Effect.map((x) => x * 2),       // Effect.succeed(10)
  Effect.tap((x) => Console.log(x)) // gibt aus: 10
);
```

---

# Effect.gen (Generator-Syntax)

Eine lesbarere Möglichkeit, Effects zu komponieren, ähnlich wie async/await:

```ts
const programm = Effect.gen(function* () {
  const benutzer = yield* getUserEffect();
  const email = yield* getEmailEffect(benutzer.id);
  return { benutzer, email };
});
```

Einfach mappen:
- `Promise` → `Effect`
- `await` → `yield*`

---

```yaml
layout: statement
```

# Fehlerbehandlung

Effects **unterbrechen** bei Fehlern — die Ausführung stoppt und propagiert, bis sie behandelt wird.

---

```ts
// Alle Fehler abfangen
effect.pipe(Effect.catchAll((fehler) => fallbackEffect));

// Bestimmte Fehlertypen abfangen
effect.pipe(Effect.catchTag("NotFoundError", (err) => handleNotFound(err)));

// Fehler transformieren
effect.pipe(Effect.mapError((err) => transformError(err)));

// Erfolg und Fehler behandeln
effect.pipe(Effect.match({
  onSuccess: (wert) => console.log(wert),
  onFailure: (fehler) => console.error(fehler)
}));

// Fehler in Erfolgskanal verschieben
effect.pipe(Effect.either); // Effect<Either<A, E>>
```

---

# Die Pipe-Funktion

```ts
import { pipe } from "effect";

// Ohne pipe (schwer zu lesen)
Effect.tap(
  Effect.flatMap(Effect.succeed(5), (x) => Effect.succeed(x * 2)),
  (ergebnis) => Console.log(ergebnis)
);

// Mit pipe (viel besser)
pipe(
  Effect.succeed(5),
  Effect.map((x) => x * 2),
  Effect.tap((ergebnis) => Console.log(ergebnis))
);
```

---

```yaml
layout: two-cols
```

# Services & Dependency Injection

Effect hat eingebaute Dependency Injection via **Services**:

::right::

```ts
// Service definieren
class Logger extends Context.Tag("Logger")<Logger, { log: (msg: string) => void }>() {}

// Service verwenden
const programm = Effect.gen(function* () {
  const logger = yield* Logger;
  logger.log("Hallo!");
});
```

---

```ts
// Implementierung bereitstellen
const mitLogger = Effect.provideService(
  programm,
  Logger,
  { log: (msg) => console.log(`[LOG] ${msg}`) }
);

Effect.runSync(mitLogger);
```

---

# Layers (Service-Abhängigkeiten)

Layers beschreiben, wie Services aufgebaut werden:

```ts
class Database extends Context.Tag("Database")<Database, { query: (sql: string) => any }>() {
  static Live = Layer.sync(() => ({
    query: (sql) => console.log("DB:", sql)
  }));
}

class UserService extends Context.Tag("UserService")<UserService, { findById: (id: number) => any }>() {
  static Live = Layer.effect(
    Effect.map(Database, (db) => ({
      findById: (id) => db.query(`SELECT * FROM users WHERE id = ${id}`)
    }))
  );
}

// Layers kombinieren
const AppLayer = Layer.provide(UserService.Live, Database.Live);
```

---

```yaml
layout: fact
```

# Scoped Resources

Für Ressourcen, die Bereinigung benötigen (Dateien, Verbindungen):

```ts
// Ein Datei-Effect, der einen Scope für Bereinigung benötigt
const datei: Effect<Datei, never, Scope> = openFile("data.txt");

const main = datei.pipe(
  Effect.flatMap((datei) => Effect.sync(() => console.log(datei.inhalt)))
);

// Mit korrekter Bereinigung ausführen
Effect.runSync(Effect.scoped(main)); // Schließt Datei automatisch
```

---

```yaml
layout: two-cols
```

# Option & Either

### `Option<T>` — Ein Wert, der existieren oder nicht existieren kann

```ts
const vielleichtWert: Option<string> = Option.some("hallo");
const nichts: Option<string> = Option.none();

pipe(
  Option.some(5),
  Option.map((x) => x * 2),
  Option.getOrElse(() => 0)
);
```

::right::

### `Either<A, E>` — Eine disjunkte Vereinigung zweier Typen

```ts
const rechts: Either<string, number> = Either.right("erfolg");
const links: Either<string, number> = Either.left(404);

pipe(
  Either.right(5),
  Either.map((x) => x * 2),
  Either.match({
    onLeft: (e) => console.error(e),
    onRight: (a) => console.log(a)
  })
);
```

---

```yaml
layout: statement
```

# Zusammenfassung

---

1. **Effects sind Beschreibungen** von Programmen — sie sind träge und unveränderlich
2. **Führe Effects an den Rändern** aus — führe sie nicht innerhalb anderer Effects aus
3. **Verwende Kombinatoren** (`map`, `flatMap`, `tap`) zum Komponieren von Effects
4. **Verwende `Effect.gen`** für lesbaren, sequentiellen Effect-Code
5. **Behandle Fehler explizit** mit `catchAll`, `catchTag`, `match`
6. **Verwende Services** für Dependency Injection
7. **Verwende `Scope`** für Ressourcen-Bereinigung

---

# Nächste Schritte

- Erkunde `Schema` für Daten-Validierung
- Schau dir `Stream` für Streaming-Daten an
- Lerne `Schedule` für Wiederholungen und Retries kennen
- Tauche ein in Concurrency mit `Fiber` und `STM`

Siehe das vollständige Cheatsheet für weitere fortgeschrittene Themen!

---

```yaml
layout: center
```

# Ressourcen

- [Effect Website](https://effect.website)
- [Effect GitHub](https://github.com/Effect-TS/effect)
- [Effect Discord](https://discord.gg/effect)
