# Implementation Patterns

Copy-ready patterns from the LiaTemplates ecosystem. Pick the one closest to the library you wrap.

User text always goes in as `"@'input"` / `"@'1"`. A plain `` `@input` `` stops with `missing ) after argument list` as soon as the learner types a backtick.

### Pattern 1 — Synchronous interpreter (AlaSQL, BiwaScheme, Skulpt)
```markdown
@MyLang.eval
<script>
try {
  MyInterpreter.run("@'input")
  "LIA: stop"
} catch(e) {
  let err = new LiaError(e.message, 1);
  // e.line: wherever your library reports the line, counted from 1
  err.add_detail(0, e.name + ": " + e.message, "error", (e.line || 1) - 1, 0);
  throw err;  // annotates editor with error location
}
</script>
@end
```

### Pattern 2 — Async rendering with unique ID (mermaid, Vega, Chat)
```markdown
@mermaid: @mermaid_(@uid,```@0```)    ← public shortcut injects a uid; no space before the backticks

@mermaid_
<script run-once modify="false" style="display:block; background: white">
async function draw() {
    const { svg } = await mermaid.render('graphDiv_@0', "@'1");
    return svg
}
draw()
  .then(svg => send.lia("HTML: " + svg))
  .catch(e => send.lia(e.message, false))     // standalone script: (text, ok)
  .finally(() => send.lia("LIA: stop"))
"LIA: wait"
</script>
@end
```
Without the `catch` the learner never sees the error and the script never gets its `"LIA: stop"`.

### Pattern 3 — Web components (ABCjs, gcode-preview)
The `dist/index.js` below is produced by an npm build — see `npm-project.md`.
```markdown
script: dist/index.js     ← bundles custom HTML element definitions

@MyLib.render: @MyLib.renderWith( ,```@0```)

@MyLib.renderWith
<script run-once modify="false" style="display: block">
const code = "@'1".replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
`HTML: <my-element @'0 code="${code}"></my-element>`
</script>
@end

@MyLib.eval: @MyLib.evalWith( )

@MyLib.evalWith
<script>
const code = "@'input".replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
console.html(`<my-element @'0 code="${code}"></my-element>`)
"LIA: stop"
</script>
@end
```
- **Pass the code as an attribute** (`this.getAttribute('code')`), then every character arrives as typed. Written between the tags, `<my-element>@1</my-element>`, it is parsed as HTML: `a <b && c> d` arrives as `a  d`.
- **Create the element from a script**, then it starts after all scripts and every `@onload`, also those of the importing course. An element written directly into the macro body starts as soon as your bundle is loaded, and user code that needs a global of the course fails with a `ReferenceError`.
- **Keep the semicolon** before a line that starts with a backtick. Without it JavaScript reads the template literal as a call: `Cannot access 'code' before initialization`.

### Pattern 4 — Heavy runtime with global state (Pyodide, SQLite)
```markdown
@onload
window.myRuntime = loadRuntime()       // keep the promise, not the result
window.myRuntime_running = false
@end

@Lang.eval: @Lang.eval_(@uid)          ← public, passes uid

@Lang.eval_
<script>
if (window.myRuntime_running) {
    setTimeout(() => console.warn("Another process running..."), 500)
    "LIA: stop"
} else {
    window.myRuntime_running = true
    async function run() {
        const code = "@'input"   // backslash-escaped — safe in template literals
        try {
            const runtime = await window.myRuntime   // a run started too early waits here
            const result = await runtime.exec(code)
            send.lia(String(result))
        } catch(e) {
            console.error(e.message)
        }
        send.lia("LIA: stop")
        window.myRuntime_running = false
    }
    setTimeout(run, 500)
    "LIA: wait"
}
</script>
<div id="target_@0"></div>
@end
```

### Pattern 5 — Shortcut chaining
```markdown
@Lang.eval:        @Lang.eval_(@uid)        ← public, injects uid
@Lang.eval.turtle: @Lang.eval_(skulpt_canvas) ← variant with fixed container
@highlight_green:  @highlight(green, @0)    ← default-param shortcut
@load.java:        @load(java, @0)          ← language-specific shortcut
```

### Pattern 6 — Dynamic content via fetch
```markdown
@load
<script style="display:block" modify="false" run-once>
fetch("@1")
  .then(r => r.ok ? r.text() : Promise.reject("404: @1"))
  .then(t => send.lia("LIASCRIPT:\n```@0\n" + t + "\n```"))
  .catch(e => send.lia("HTML: <span style='color:red'>" + e + "</span>"))
"loading: @1"
</script>
@end

@[load(java)](relative/path/App.java)   ← link syntax auto-resolves relative URLs
```

### Pattern 7 — Multiple code block inputs
```markdown
@SQL.run2(db-name)     ← receives two code blocks:
                           @input(0) = first block
                           @input(1) = second block

```SQL -hidden-setup
CREATE TABLE ...       ← minus = listing starts collapsed (learners can open it)
```
```SQL +visible-query
SELECT * FROM ...      ← plus = listing starts open
```
@SQL.run2(mydb)
```
For a macro that takes any number of listings: a missing one is not empty, `"@'input(2)"` gives the text of the first listing followed by `(2)`. Drop those:
```js
const files = ["@'input(0)", "@'input(1)", "@'input(2)"]
  .filter((f, i, all) => i === 0 || f !== all[0] + '(' + i + ')')
```

### Pattern 8 — `LiaError` for editor annotation
```js
let e = new LiaError("Error summary", 1);  // 1 = number of source files
e.add_detail(
    0,            // file index (0-based)
    "message",    // detail shown in console/gutter
    "error",      // or "warning"
    row - 1,      // 0-indexed row (subtract 1 from reported line)
    column        // 0-indexed column
);
throw e;
```

### Pattern 9 — `<script>` tag attributes
| Attribute | Effect |
|---|---|
| `run-once` / `run-once="true"` | Execute only on first render, not on slide revisit |
| `modify="false"` | Disable double-click-to-edit |
| `modify="// marker\n"` | Custom delimiter for the editable code region |
| `style="display: block"` | Show script output as a block element |
| `aria-label="…"` / `aria-labelledby="id"` | Name of an `input=…` widget for screen readers; give every input except `button`/`submit` one, or pass it in as a macro parameter. Groups (`radio`/`checkbox` with `options`) take it too |

### Pattern 10 — Versioned import (for stability in courses)
```markdown
<!-- pinned (stable) -->
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.3.5/README.md

<!-- latest (may break) -->
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
```
Always offer both options to users.

### Pattern 12 — Special built-in macros
| Macro | Where valid | Effect |
|---|---|---|
| `@uid` | Anywhere except header | Unique DOM id, different on each call: `<slide>_<n>` for the n-th `@uid` on the slide, so it is the same in every browser (usable in classroom layer names) |
| `@input` | Inside `<script>` tags | Current code block / quiz / user input |
| `@input(N)` | Inside `<script>` tags | Nth code block in a multi-file project |
| `@'input` | Inside `<script>` tags | Backslash-escaped input (for JS strings) |
| `@output` | Title of the last listing | That listing is not shown as a file but as the initial terminal output |

### Pattern 13 — Widgets connected by events
`send.register` in one macro, `send.dispatch` in another: the display keeps its state and only updates its own result, nothing is executed again. The parameter becomes part of the event name, so several pairs can live in one course.
```markdown
@meter.display
<script style="display: block">
send.register("meter-@0", value => send.html(`<b>${value}</b> / 10`))
"LIA: wait"
</script>
@end

@meter.input
<script input="range" aria-label="@0" value="0" min="0" max="10" input-always-active>
send.dispatch("meter-@0", @input)
""
</script>
@end
```
Use in a course: `@meter.display(score)` above `@meter.input(score)`. The display must come first, an event without a listener is dropped (see The event bus in detail below). `"LIA: wait"` keeps the listening script alive.

### Pattern 14 — Collaborative widget with a classroom layer
Each participant writes into an own layer, `on` redraws from all visible layers. Works alone and in a classroom; the full vote example with escaping is in `classroom.md`.
```markdown
@dots: @dots_(@uid)

@dots_
<canvas id="dots_@0" width="400" height="200" role="img" aria-label="Shared dots"></canvas>
<script>
const layer = LIA.classroom.layer('dots:@0')
const canvas = document.getElementById('dots_@0'), ctx = canvas.getContext('2d')
canvas.onclick = e => layer.push([e.offsetX, e.offsetY])

// the script runs again on every visit of the slide: remove the callback of the last visit
window.DotsOff = window.DotsOff || {}
if (DotsOff['@0']) DotsOff['@0']()
DotsOff['@0'] = layer.on(layers => {
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  for (const l of layers) for (const [x, y] of l.values) {
    ctx.fillStyle = l.color
    ctx.beginPath(); ctx.arc(x, y, 6, 0, 2 * Math.PI); ctx.fill()
  }
})
""
</script>
@end
```
No `run-once`: the canvas is new on every visit and has to be connected and drawn again. The layer keeps the dots.

### Pattern 15 — Embedded editor or app in an iframe (draw.io)
For tools that offer an embed mode with a `postMessage` protocol. Read their documentation for the messages; `init` and `load` below are draw.io's.
```markdown
@Editor: @Editor_(@uid,```@0```)

@Editor_
<iframe id="editor_@0" title="Diagram editor" style="width: 100%; height: 60vh; border: 0"></iframe>
<script modify="false">
const ORIGIN = 'https://embed.example.com'
const frame = document.getElementById('editor_@0')

// the script runs again on every visit of the slide: remove the old listener
window.MyEditor = window.MyEditor || {}
if (window.MyEditor['@0']) window.MyEditor['@0'].abort()
const ctl = window.MyEditor['@0'] = new AbortController()

window.addEventListener('message', e => {
  if (e.source !== frame.contentWindow || e.origin !== ORIGIN) return
  const msg = JSON.parse(e.data)
  if (msg.event === 'init')
    frame.contentWindow.postMessage(JSON.stringify({ action: 'load', xml: "@'1" }), ORIGIN)
}, { signal: ctl.signal })

frame.src = ORIGIN + '/?embed=1'    // after the listener, otherwise "init" is missed
""
</script>
@end
```
- **No `run-once`**: the iframe is rebuilt when the slide is visited again and needs its data again. Whatever the learner changed must be kept outside the iframe, e.g. in a classroom layer (`classroom.md`).
- **Check `e.source` and `e.origin`**: several editors and other templates send messages to the same window.
- **Set `frame.src` to change the page.** For a page of another origin `contentWindow.location.reload()` throws `Blocked a frame with origin …` and `contentDocument` is `null`. A `src=""` in the macro is such a case too, it loads the folder of the course.
- The page must allow being embedded (no `X-Frame-Options`, no restrictive `frame-ancestors`) and it needs a connection: say so in the template's README.
- **A library that wants a whole page for itself** (A-Frame, anything that styles `body`) fits into an iframe without any server: build the page and pass it as `srcdoc`. Every scene loads the library again, so keep it to a few per slide.
  ```markdown
  @Scene: @Scene_(```@0```)

  @Scene_
  <script run-once modify="false" style="display: block">
  const attr = s => s.replace(/&/g, '&amp;').replace(/"/g, '&quot;')
  const page = '<script src="https://aframe.io/releases/1.8.0/aframe.min.js"></' + 'script>' + "@'0";
  `HTML: <iframe title="3D scene" allow="fullscreen" style="width: 100%; height: 60vh; border: 0" srcdoc="${attr(page)}"></iframe>`
  </script>
  @end
  ```

### Pattern 16 — Stop what keeps running when the slide is left (p5js, Pannellum)
Leaving a slide removes its elements, with `persistent: true` it only hides them. An animation loop, a timer, a sound or a WebGL viewer goes on in both cases, and a plain `requestAnimationFrame` loop in a macro starts once more with every visit. A small custom element notices both:
```markdown
@onload
if (!customElements.get('my-anim')) customElements.define('my-anim', class extends HTMLElement {
  connectedCallback() {
    this.style.display = 'block'
    this.canvas = this.appendChild(document.createElement('canvas'))
    // shown, hidden or scrolled out of view
    this.seen = new IntersectionObserver(e => e.at(-1).isIntersecting ? this.start() : this.stop())
    this.seen.observe(this)
  }
  disconnectedCallback() {                    // removed from the page
    this.seen.disconnect()
    this.stop()
    this.replaceChildren()
  }
  start() {
    this.stop()
    const loop = () => { /* draw on this.canvas */ this.frame = requestAnimationFrame(loop) }
    loop()
  }
  stop() { cancelAnimationFrame(this.frame) }
})
@end

@anim: <script run-once modify="false" style="display: block">"HTML: <my-anim></my-anim>"</script>
```
- `run-once` is fine here: LiaScript shows the stored result again and the element starts anew. Keep what the learner did in an object on `window` or in a classroom layer, and read it in `connectedCallback`.
- **Sound** should not stop when the learner scrolls. Use a `ResizeObserver` instead, a hidden element has no width: `new ResizeObserver(() => { if (!this.offsetWidth) this.audio.pause() })`.
- **WebGL viewers** have to be destroyed in `disconnectedCallback` (`viewer.destroy()`), browsers allow only a limited number of WebGL contexts per page.

### Pattern 17 — Dark mode (mermaid, Vega)
In dark mode `<html>` has the class `lia-variant-dark`; the terminal below a code block (`.lia-code-terminal`) is black in both modes. CSS follows by itself, a library that draws with fixed colors has to draw again:
```markdown
@onload
// not @style: that is not shared with importing courses
document.head.insertAdjacentHTML('beforeend', `<style>
:root.lia-variant-dark .my-chart { color: white }
</style>`)

const isDark = () => document.documentElement.classList.contains('lia-variant-dark')
let dark = isDark()
new MutationObserver(() => {
  if (dark === isDark()) return               // the class list also changes for other settings
  dark = isDark()
  window.myCharts.redraw(dark)
}).observe(document.documentElement, { attributes: true, attributeFilter: ['class'] })
@end
```
If the library cannot change its colors, invert the drawing: `filter: invert(1) hue-rotate(180deg)` on the SVG.

## The event bus in detail

**Events between code blocks and `<script>` tags** — standalone `<script>` tags have `send.register`/`send.dispatch` too, with the same global event names as code blocks (not in `worker` scripts). A listening script can replace its own result from the handler (`send.lia`, `send.html`, `send.liascript`) without being executed again, so it keeps its state. That makes it easy for a template to chain widgets: one macro renders a listener, another dispatches to it. One listener per name, a later `register` replaces the earlier one, so build the name from `@uid` or a parameter when a macro can appear several times.

**How the event bus behaves** (`LiaEvents` in `Script.ts`):
- **One global table, one listener per name.** `register` overwrites an earlier listener of the same name, on any slide (and in any message of LiaScript/Chat). There is no way to unregister through `send`.
- **No buffering.** `dispatch` to a name nobody has registered yet does nothing. Put the listener before the dispatcher on the slide (scripts start in document order), or let the listener read shared state (`window.…`) when it registers.
- **Independent of the script's run.** `send.register`/`send.dispatch` use one global handler, so a script that has already returned can still dispatch later, e.g. from an `onclick` handler it set up.
- **Synchronous.** `dispatch` calls the listener directly and returns `undefined`; an exception in the listener is thrown in the dispatching script. Wrap risky listener code in `try`/`catch`.
- **Output goes to the registering block.** `console.log`/`send.lia` in a listener write to the terminal or result of the script that registered it, not to the dispatcher. See Pattern 13 for a template built on this.

**Scripts start on a timer, not after rendering.** The element next to a script is normally there, but there is no guarantee: DigiSim got `document.getElementById(...) is null` in slower browsers. If a macro draws exactly once into an element, retry for a moment instead of failing:
```js
(function draw(tries) {
  const div = document.getElementById('sim_@0')
  if (div) render(div)
  else if (tries < 100) setTimeout(() => draw(tries + 1), 50)
})(0)
```

**Script bodies** — only `</script>` ends a `<script>` in a macro. `</` in a regex or comment, quotes in a regex, nested template strings and unclosed string literals do not cut the script.
