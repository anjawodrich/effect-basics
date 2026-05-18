<script setup>
import { ref, computed } from "vue";

const steps = [
  {
    status:
      "<strong>console.log('Start')</strong> wird auf den Call Stack gelegt und sofort ausgeführt.",
    code: 0,
    callStack: [{ label: "console.log('Start')", color: "purple" }],
    webApis: [],
    micro: [],
    macro: [],
    phase: "exec",
  },
  {
    status:
      "<strong>console.log('Start')</strong> ist fertig – wird vom Stack entfernt. Nächste Zeile: setTimeout.",
    code: 1,
    callStack: [],
    webApis: [],
    micro: [],
    macro: [],
    phase: "exec",
  },
  {
    status:
      "<strong>setTimeout(cb, 0)</strong> wird aufgerufen. Der Callback geht an libuv / Web APIs – nicht an den Stack!",
    code: 1,
    callStack: [{ label: "setTimeout(cb, 0)", color: "amber" }],
    webApis: [{ label: "Timer: cb (0ms)", color: "gray" }],
    micro: [],
    macro: [],
    phase: "exec",
  },
  {
    status:
      "<strong>setTimeout</strong> kehrt zurück. Stack leer. Timer läuft im Hintergrund. Nächste Zeile: Promise.",
    code: 2,
    callStack: [],
    webApis: [{ label: "Timer: cb (0ms)", color: "gray" }],
    micro: [],
    macro: [],
    phase: "exec",
  },
  {
    status:
      "<strong>Promise.resolve().then(cb)</strong>: Promise ist sofort fertig – Callback landet in der Microtask Queue.",
    code: 2,
    callStack: [{ label: "Promise.resolve().then()", color: "teal" }],
    webApis: [{ label: "Timer: cb (0ms)", color: "gray" }],
    micro: [{ label: "Promise-cb: log('Promise')", color: "teal" }],
    macro: [],
    phase: "exec",
  },
  {
    status:
      "<strong>console.log('Ende')</strong> wird ausgeführt. Stack danach leer. Timer abgelaufen → Callback in Macrotask Queue.",
    code: 3,
    callStack: [{ label: "console.log('Ende')", color: "purple" }],
    webApis: [],
    micro: [{ label: "Promise-cb: log('Promise')", color: "teal" }],
    macro: [{ label: "Timer-cb: log('Timer')", color: "amber" }],
    phase: "exec",
  },
  {
    status:
      "Call Stack leer! Event Loop prüft: <strong>Microtask Queue zuerst</strong>. Promise-Callback kommt an den Stack.",
    code: 3,
    callStack: [{ label: "Promise-cb: log('Promise')", color: "teal" }],
    webApis: [],
    micro: [],
    macro: [{ label: "Timer-cb: log('Timer')", color: "amber" }],
    phase: "micro",
  },
  {
    status:
      "Microtask Queue leer. Event Loop prüft <strong>Macrotask Queue</strong>: Timer-Callback ist dran.",
    code: 3,
    callStack: [{ label: "Timer-cb: log('Timer')", color: "amber" }],
    webApis: [],
    micro: [],
    macro: [],
    phase: "macro",
  },
  {
    status:
      "Fertig! Reihenfolge: <strong>Start → Ende → Promise → Timer</strong>. Microtasks laufen immer vor Macrotasks.",
    code: -1,
    callStack: [],
    webApis: [],
    micro: [],
    macro: [],
    phase: null,
  },
];

const colors = {
  purple: "background:#EEEDFE;color:#3C3489;border:0.5px solid #AFA9EC;",
  teal: "background:#E1F5EE;color:#0F6E56;border:0.5px solid #5DCAA5;",
  amber: "background:#FAEEDA;color:#854F0B;border:0.5px solid #EF9F27;",
  gray: "background:#F1EFE8;color:#444441;border:0.5px solid #B4B2A9;",
};

const legend = [
  { label: "Call Stack", color: "#AFA9EC" },
  { label: "Microtask Queue (Promises)", color: "#5DCAA5" },
  { label: "Macrotask Queue (setTimeout)", color: "#EF9F27" },
  { label: "Web APIs / libuv", color: "#B4B2A9" },
];

const zones = [
  { id: "callStack", title: "📦 Call Stack" },
  { id: "webApis", title: "⚙️ Web APIs / libuv" },
  { id: "micro", title: "⚡ Microtask Queue" },
  { id: "macro", title: "🕐 Macrotask Queue" },
];

const phases = [
  { id: "exec", label: "Ausführen" },
  { id: "micro", label: "Microtasks" },
  { id: "macro", label: "Macrotasks" },
];

const stepIndex = ref(-1);

const empty = {
  status: "Drücke <strong>Nächster Schritt</strong> um zu starten.",
  code: -1,
  callStack: [],
  webApis: [],
  micro: [],
  macro: [],
  phase: null,
};

const current = computed(() =>
  stepIndex.value < 0 ? empty : steps[stepIndex.value],
);

function nextStep() {
  if (stepIndex.value < steps.length - 1) stepIndex.value++;
}

function reset() {
  stepIndex.value = -1;
}

function highlightStyle(idx) {
  return current.value.code === idx
    ? "background:rgba(0,0,0,0.06);border-radius:3px;"
    : "";
}

function frameStyle(color) {
  return `border-radius:4px;padding:5px 8px;font-size:11px;font-family:monospace;${colors[color]}`;
}

function phaseStyle(id) {
  const active = current.value.phase === id;
  return active
    ? "font-size:11px;font-weight:500;padding:2px 8px;border-radius:20px;border:0.5px solid #5DCAA5;color:#0F6E56;background:#E1F5EE;"
    : "font-size:11px;font-weight:500;padding:2px 8px;border-radius:20px;border:0.5px solid #d3d1c7;color:#888;";
}
</script>

<template>
  <div style="font-size: 13px; padding: 0.5rem 0">
    <div
      style="
        background: #f5f5f0;
        border: 0.5px solid #d3d1c7;
        border-radius: 8px;
        padding: 10px 14px;
        font-family: monospace;
        font-size: 11.5px;
        line-height: 1.7;
        margin-bottom: 8px;
        color: #444;
      "
    >
      <div style="color: #888; font-size: 11px; margin-bottom: 4px">
        // Beispiel läuft Schritt für Schritt
      </div>
      <div :style="highlightStyle(0)">
        console.log(<span style="color: #854f0b">'Start'</span>);
      </div>
      <div :style="highlightStyle(1)">
        setTimeout(() =&gt; console.log(<span style="color: #854f0b"
          >'Timer'</span
        >), 0);
      </div>
      <div :style="highlightStyle(2)">
        Promise.resolve().then(() =&gt; console.log(<span style="color: #854f0b"
          >'Promise'</span
        >));
      </div>
      <div :style="highlightStyle(3)">
        console.log(<span style="color: #854f0b">'Ende'</span>);
      </div>
      <div style="margin-top: 6px; color: #888; font-size: 11px">
        // Ausgabe: Start → Ende → Promise → Timer
      </div>
    </div>

    <div style="display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 8px">
      <div
        v-for="l in legend"
        :key="l.label"
        style="
          display: flex;
          align-items: center;
          gap: 5px;
          font-size: 11px;
          color: #888;
        "
      >
        <div
          :style="{
            width: '10px',
            height: '10px',
            borderRadius: '2px',
            background: l.color,
          }"
        ></div>
        {{ l.label }}
      </div>
    </div>

    <div
      style="
        display: grid;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        gap: 8px;
        margin-bottom: 8px;
      "
    >
      <div
        v-for="zone in zones"
        :key="zone.id"
        style="
          border: 0.5px solid #d3d1c7;
          border-radius: 8px;
          overflow: hidden;
        "
      >
        <div
          style="
            font-size: 11px;
            font-weight: 500;
            color: #888;
            padding: 5px 10px;
            border-bottom: 0.5px solid #e0ded8;
          "
        >
          {{ zone.title }}
        </div>
        <div
          style="min-height: 120px; padding: 6px; display: flex; gap: 4px"
          :style="
            zone.id === 'callStack'
              ? 'flex-direction:column-reverse'
              : 'flex-direction:column'
          "
        >
          <span
            v-if="!current[zone.id].length"
            style="color: #bbb; font-size: 11px; font-style: italic"
            >leer</span
          >
          <div
            v-for="(frame, i) in current[zone.id]"
            :key="i"
            :style="frameStyle(frame.color)"
          >
            {{ frame.label }}
          </div>
        </div>
      </div>
    </div>

    <div
      style="
        border: 0.5px solid #d3d1c7;
        border-radius: 8px;
        padding: 8px 12px;
        display: flex;
        align-items: center;
        gap: 12px;
        margin-bottom: 8px;
      "
    >
      <div
        style="
          width: 26px;
          height: 26px;
          border-radius: 50%;
          border: 2px solid #d3d1c7;
          display: flex;
          align-items: center;
          justify-content: center;
          font-size: 15px;
          flex-shrink: 0;
        "
      >
        ↻
      </div>
      <div
        style="font-size: 12px; color: #666; flex: 1; line-height: 1.5"
        v-html="current.status"
      ></div>
      <div style="display: flex; gap: 5px">
        <span v-for="p in phases" :key="p.id" :style="phaseStyle(p.id)">{{
          p.label
        }}</span>
      </div>
    </div>

    <div style="display: flex; gap: 8px; align-items: center">
      <button
        :disabled="stepIndex >= steps.length - 1"
        @click="nextStep"
        style="
          padding: 5px 14px;
          font-size: 12px;
          border: 0.5px solid #1d9e75;
          border-radius: 8px;
          background: transparent;
          color: #0f6e56;
          cursor: pointer;
        "
      >
        Nächster Schritt →
      </button>
      <button
        @click="reset"
        style="
          padding: 5px 14px;
          font-size: 12px;
          border: 0.5px solid #d3d1c7;
          border-radius: 8px;
          background: transparent;
          color: #444;
          cursor: pointer;
        "
      >
        Zurücksetzen
      </button>
      <span style="font-size: 11px; color: #aaa"
        >Schritt {{ stepIndex < 0 ? 0 : stepIndex + 1 }} /
        {{ steps.length }}</span
      >
    </div>
  </div>
</template>
