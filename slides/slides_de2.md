---
theme: default
title: Effect Beginner/Intermediate Workshop
author: Ethan Niser
lineNumbers: false
record: false
highlighter: shiki
drawings:
  persist: false
info: |
  ## Effect Beginner/Intermediate Workshop

  Eine interaktive Einführung in [Effect](https://effect.website)
---

# Effect macht unsere Programme leichter verständlich

---

# Kontext-Verwaltung

- "Services" sind Funktionalitäten, deren Typ-Signatur getrennt von der Implementierung ist
- `Context.Tag` erstellt einen Platzhalter für einen Service, der in einem Effect verwendet werden kann, als wäre er das echte Ding
- `provideService(Tag, implementation)` stellt den Service dem Effect zur Verfügung
- `Layer`s sind Programme, die Services erstellen und vor Effects ausgeführt werden, die sie benötigen
- `provide(Tag, layer)` stellt die Layer dem Effect zur Verfügung

---

# Ressourcen-Management

- Ein `Scope` enthält 'Finalizer', die ausgeführt werden, wenn der Scope geschlossen wird
- Wenn ein Effect einen `Scope`-Service benötigt, bedeutet das: "Ich habe einige Ressourcen, die irgendwann bereinigt werden müssen"
- Das Bereitstellen des `Scope` gibt an, wo der Scope geschlossen werden soll
- `acquireRelease`: ein Helfer zum Erstellen von scoped Ressourcen

---

# Effect-Datentypen

- `Option<T>`: Ein Wert, der existieren kann oder auch nicht
- `Either<A, E>`: Eine disjunkte Vereinigung von zwei Typen
- `Exit<A, E>`: Im Wesentlichen ein `Either<A, Cause<E>>`
- `Cause<E>`: Das Ergebnis einer Berechnung
- `Duration`: Ein Zeitintervall
- `Chunk<T>`: Ein immutable, funktionaler Array
- `HashSet<T> / HashMap<K, V>`: Immutable, funktionale Sammlungen, die benutzerdefiniertes Hashing und Gleichheit mit `Equal` und `Hash` unterstützen
- `Data`: Ein Modul zum automatischen Implementieren von `Equal` und `Hash` für Daten

---

# Zeit für eine Pause

- Ich weiß, das war viel
- Nach der Pause werden wir uns einige praktische Anwendungen ansehen

---

```yaml
layout: section
```

# Teil 2: Umschreiben einer CLI-App

---

# Match

- Pattern Matching ermöglicht die Behandlung mehrerer Fälle in einem einzigen Ausdruck
- Kann auf Werte oder Prädikate匹配en
- Typ-Level-Garantie, dass alle Fälle behandelt werden

---

# Schema

### Ein `Schema<A, I, R>` kann:

- Validieren, dass `unknown`-Daten vom Typ `A` sind
- Validieren, dass `unknown`-Daten vom Typ `I` sind
- `A` nach `I` kodieren
- `I` nach `R` dekodieren

<br>

### `Schema` ist unglaublich mächtig

- Kann im Wesentlichen jede Datenstruktur modellieren
- Filter
- Transformationen (können effectful sein)
- Fehler schön formatieren

---

# `@effect/platform`

- Plattform-_agnostische_ Schnittstellen für häufige Operationen, mit plattformspezifischen Implementierungen
- Umfasst: Http (Client und Server), Workers, Dateisystem, Prozess-Erstellung, Key-Value-Speicher, Dateipfade, Zwischenablage und mehr

---

# `@effect/cli`

- Vollwertiges CLI-App-Framework für Effect
- Kompositionierbare und typsichere Args + Options
- Vorbereitete Prompts (Listen, Auswahl, Toggle, Bestätigung, etc.)
- Generierung von Hilfe, Wizards und Completions

---

# Schedule

- Ein `Schedule` ist eine Beschreibung einer Reihe von Verzögerungen
- Kann für Wiederholungen bei Fehlern oder Wiederholungen bei Erfolg verwendet werden
- Hat Eingaben (die Ausgabe eines Effects oder eines anderen Schedules) und Ausgaben (hängt vom Schedule ab)
- Sehr kompositionierbar (wie alles in Effect!)

---

# Config

- Liest Config-Werte von einem String-Schlüssel zu einem validierten Typ
- Kann gemappt, gefiltert, etc. werden
- Jeder `Config` kann wie ein Effect verwendet werden, um den Wert oder einen `ConfigError` zu erhalten
- Austauschbares Backend mit `ConfigProvider`

---

```yaml
layout: section
```

# Teil 3: Umschreiben eines Web-Servers

---

# Ref

- Eine **mutable** Referenz auf einen **immutable** Wert
- Alle Aktionen sind effectful
- Nützlich für das Teilen von State (es gibt andere Optionen, wenn du das nicht möchtest)

---

# Stream

- Ein `Stream` ist ein Effect, der keine, einen oder viele Werte produzieren kann
- "Pull"-basiert (wie ein Iterator)
- Hat alle dieselben Eigenschaften wie ein `Effect`, die meisten derselben Kombinatoren
- Muss ausgeführt werden, um Werte zu produzieren
- `Sink`-Typ für fortgeschrittenes und wiederverwendbares Konsumieren von Streams

---

```yaml
layout: section
```

# Teil 4: Blick in 'fortgeschrittenes' Effect

---

 <div class="flex items-center justify-center flex-col">
 <h1>Erinnere dich...</h1>
  <img src="/usage_vs_complexity.png" class="h-80"/>
 </div>

---

# Concurrency und Fibers

<v-click>

```ts
const normalJS = () => {
  let i = 0;
  setInterval(() => console.log("i", i), 250);
  while (true) {
    i++;
  }
};
```

Warum funktioniert das nicht?
</v-click>

---

```ts
const effect = Effect.gen(function* () {
  let i = 0;
  yield* pipe(
    Effect.suspend(() => Console.log("i", i)),
    Effect.repeat(Schedule.spaced(250)),
    Effect.fork,
  );

  while (true) {
    yield* Effect.sync(() => i++);
  }
});
```

---

<div class="w-full h-full grid grid-cols-2 space-x-5">
  <div>
    <h1>Cooperatives Multitasking</h1>
    <ul>
      <li v-click="1">Wie Javascript's Event Loop funktioniert</li>
      <li v-click="2">
        Der Main Thread muss zuerst Kontrolle abgeben, bevor andere Tasks laufen können
      </li>
      <li v-click="3">Egal ob der Stack leer ist oder auf einen Promise gewartet wird</li>
      <li v-click="4">Tasks sind buchstäblich nur ein Callback in einer Warteschlange</li>
    </ul>
  </div>
  <div>
    <h1>Preemptives Multitasking</h1>
    <ul>
      <li v-click="5">So funktionieren Betriebssysteme</li>
      <li v-click="6">Tasks laufen, als wären sie das Einzige, was läuft</li>
      <li v-click="7">
        Ein Scheduler entscheidet, wann ein Task pausiert und ein anderer läuft
      </li>
      <li v-click="8">Tasks können jederzeit pausiert und fortgesetzt werden</li>
      <li v-click="9">Tasks sind thread-ähnliche Dinge mit eigenem Stack</li>
    </ul>
  </div>
</div>

---

# Effect's Fiber-Modell

<v-clicks>

- Fibers (oder Green Threads) sind leichte Threads im Speicher
- Fibers können in Tausenden ohne Probleme erstellt werden
- Wenn ein Effect eine Beschreibung eines Programms ist, ist ein Fiber eine laufende Instanz dieses Programms
- Fibers können pausiert, neu gestartet, 'awaited' um ihr Ergebnis zu erhalten, oder unterbrochen werden, um sie zu canceln
- Abstrahiert Sync vs Async weg (für das Fiber ist alles sync!)

</v-clicks>

<!-- compare to os syscalls -->

---

# Wie ist das möglich?

<v-clicks>

- Dein OS kann technisch gesehen nicht einmal deine CPU stoppen, es muss auf einen Syscall oder eine Unterbrechung warten
- Gleiches gilt für Javascript, es gibt buchstäblich keine Möglichkeit, den Main Thread von dem, was er tut, zu stoppen
- Aber was, wenn wir unser Programm in kleine, lazy Schritte aufteilen
- Dann könnten wir die Ausführung 'pausieren', indem wir einfach den nächsten Schritt nicht ausführen

</v-clicks>

---

```yaml
layout: center
```

# BLOCKIERE DEN EXECUTOR NICHT!

(wenn du es nicht musst)

---

```ts
const program = Effect.gen(function* () {
  let i = 0;
  yield* pipe(
    Effect.suspend(() => Console.log("i", i)),
    Effect.repeat(Schedule.spaced(250)),
    Effect.fork,
  );

  i = 100;
});

Effect.runPromise(program);
```

---

# Strukturierte Concurrency

### Fibers haben eine Eltern-Kind-Beziehung, und wenn ein Eltern-Fiber abgeschlossen wird oder unterbrochen wird, unterbricht es alle seine Kinder, und deren Kinder, und so weiter

<img src="/fork_join.png" />

---

```yaml
layout: center
```

<img src="/calltree.gif" />

---

# Betrachte die Alternative (Callbacks oder globale Coroutinen)

<v-clicks>

- Funktionen sind keine 'Black Boxes' mehr, da sie Tasks 'auslaufen' lassen können
- Wenn ein Task einen Fehler wirft, wer ist für diesen Fehler verantwortlich?
- Wenn ein Task Ressourcen hat, wer stellt sicher, dass diese bereinigt werden?
- Wie stoppst du einen Task von außen (kannst du nicht)

</v-clicks>

---

# Viele Parallelen zum Speichermanagement

<img src="/rust_popularity.png" />

<!--
This situation actually draws a lot of parallels to manually memory management in c or c++.
You *should* be able to avoid any problems by just not messing up.
But eventually you, or a dependency you use, will forget to free some memory,
or free early leading to undefined behavior.

I think the general consensus has settled that Rust's structured memory management solution
is something to pay attention to.

Giving memory an 'owner' who represents when it will be freed is a powerful concept.
What if we could apply this to concurrency tasks?
-->

---

# Escape-Hatches, falls du sie brauchst

- `forkDaemon` erstellt ein Fiber im obersten, globalen Scope
- `forkScoped` erstellt ein Fiber und erfordert, dass ein `Scope` bereitgestellt wird
- `forkIn` ermöglicht es dir, einen benutzerdefinierten Scope anzugeben, in dem ein Fiber mit einem `Scope` erstellt wird

---

# Fiber-zu-Fiber-Kommunikation

- Diskutierbare Vorteile gegenüber gemeinsam genutztem State
- `Deferred` für 'One-Shot'-Kanal, der Fehler werfen kann
- `Queue` standard 'Kanal', anpassbares Backpressure-Verhalten
- `PubSub` für das 'Veröffentlichen' an mehrere 'Abonnenten'

---

# Wann laufen Fibers?

- Nachdem das aktuelle Fiber yieldet

---

# High-Level-Abstraktionen

- Direkt mit Fibers zu arbeiten ist oft nicht notwendig
- Alle Kombinatoren, die auf mehreren Effects operieren, haben spezielle 'Concurrency'-Optionen
- Alle Vorteile von Fibers + strukturierter Concurrency in einer einzigen Zeile

---

# Benutzerdefinierte Scheduler

<v-clicks>

- Genau wie alles andere ist der Scheduler, der steuert, wann Fibers laufen, anpassbar
- Web-App: Render-Fiber hat Priorität, oder Scheduler gebunden an React Render-Warteschlange oder `requestIdleCallback`
- Kein gutes Standardverhalten für jeden Fall, zu viel yielden und das Programm wird unnötig langsam, zu wenig yielden und das Programm wird nicht reagierend und nicht kooperativ

</v-clicks>

<!--
explain while true vs forever example
 -->

---

# STM

- `STM` ist eine eigene kleine `Effect`-ähnliche Welt, hat die meisten derselben Kombinatoren wie Effects
- Innerhalb eines `STM` sollten **keine Seiteneffekte** sein, nur Logik und Operationen auf STM-Datenstrukturen
- Benutzerdefinierte `T_`-Versionen der häufigsten Datenstrukturen
- Das `commit`en einer STM-Transaktion führt sie in einer einzigen undurchsichtigen Operation aus
- Entweder gehen alle Operationen erfolgreich durch, oder die Daten bleiben in ihrem ursprünglichen Zustand
- Erfordert, dass die Daten innerhalb von `T_`-Datenstrukturen **immutable** sind

---

# Runtime und FiberRefs

- Ein `Runtime<R>` ist etwas, das einen `Effect` zu einem `Exit` ausführen kann
- Hat einen `Context` von Services, die mit einigen initialen Services geseedet werden können (das `R`)
- `FiberRef` ist ein mutabler Wert, der lokal für ein Fiber ist (Runtimes starten mit einigen eingebauten, aber du kannst eigene erstellen)
- Definierte 'fork' und 'merge' Semantik
- `RuntimeFlags` ultra-low-level Bitflags zur Steuerung des Runtime-Verhaltens

---

# Telemetrie und Beobachtbarkeit

- Effect hat First-Class-Unterstützung für OpenTelemetry
- Spans, Traces und Metrics sind genauso kompositionierbar wie der Rest von Effect
- Wenn du weißt, dass du das brauchst, sollte das ziemlich aufregend sein
- Und wenn nicht, wirst du dankbar sein, wie einfach es ist, es später hinzuzufügen

---

# RPC

- Netzwerkanrufe so einfach wie das Aufrufen einer Funktion
- Vollständige Client-Server-Typsicherheit
- Anpassbare Serialisierung und Deserialisierung mit `Schema`
- Integrierter HTTP-Adapter, kann aber gegen alles andere ausgetauscht werden

---

# Batching und Caching

- Definiere `Request`s und `RequestResolver`s für diese `Request`s
- Führe Request mit `Effect.request` aus
- Wenn ein Request Batching unterstützen kann, kann ein spezieller Resolver verwendet werden
- Wenn Batching aktiviert ist, warten Effects ab, ob andere Effects auch auf denselben Request warten und batchen zusammen
- Requests können leicht mit einer benutzerdefinierten Kapazität und TTL gecached werden

---

# Performance

<v-clicks>

- Offensichtlich hat Effect etwas Overhead
- Effect ist für **Anwendungs**-Code gemacht, wo die Begrenzung ohnehin fast immer IO ist
- Effect wird die Performance dieser Teile deines Codes wahrscheinlich **verbessern** wegen seiner mächtigen Concurrency-Primitiven (strukturelle Concurrency, Unterbrechung, Worker-Pool-Abstraktionen)
- Wenn du CPU-bound Code schreibst, könntest du Effect nicht verwenden und einen Effect-Wrapper bereitstellen, oder vielleicht solltest du JavaScript überhaupt nicht verwenden

</v-clicks>

---

# Danke, dass ihr gekommen seid!

- Slides und Code werden auf meinem GitHub verfügbar sein - bitte probiert die 'nach dem Workshop' zusätzlichen Übungen aus
- Feedback / Kommentare / Fragen? Es gibt ein Feedback-Formular auf dem Weg hinaus. (oder DM mich einfach auf Twitter, wenn du etwas direkter sein möchtest)
- Sag mir morgen auf der Konferenz Hallo
