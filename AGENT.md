# AGENT: Electron Realtime Shader Art Generator

This document specifies requirements for an Electron-based realtime GLSL shader art generator with a half-transparent in-canvas code editor, syntax highlighting, GPT-5 powered chat assistant, and interactive step-by-step tutorials for shader algorithms.

Note: “GPT-5” below denotes an LLM provider endpoint. If GPT-5 is not available, abstract behind a provider interface so any compatible LLM can be used.

## 1) Goals & Non-Goals

- Goals:
  - Realtime shader editing and rendering using WebGL2 (GLSL).
  - In-canvas code editor overlay with code highlighting and 50% black translucency.
  - Low-latency hot-reload on edits with inline compile errors.
  - LLM chat panel (GPT-5) that explains, improves, and applies shader code changes.
  - Interactive tutorials: visualize algorithm operation step-by-step (Prev/Next).
  - Cross-platform desktop app (Windows/macOS/Linux) via Electron.
- Non-Goals:
  - Full 3D DCC features (model import/rigging). Keep scope to shader art.
  - Compute shaders (WebGL2 does not support them); focus on fragment/vertex.

## 2) High-Level Architecture

- Electron main process
  - Window lifecycle, app menus, file I/O, packaging.
  - Preload script exposes a secure IPC API to renderer.
- Renderer (Web)
  - WebGL2 rendering loop and shader compilation.
  - Overlay code editor (Monaco) and UI panels.
  - LLM chat panel and tutorial player.
  - Audio analysis (WebAudio) and UI uniform controls.
- Shared
  - Types, message schemas, tutorial content format.
- LLM Provider
  - Abstracted client with streaming support, tool/function-call support, and safety filters.

## 3) Core Features

- Realtime GLSL editing
  - Fragment shader primary workflow (Shadertoy-like). Optional vertex pass.
  - Hot reload on edit with debounce (e.g., 150–300 ms).
  - Compile and link; map `getShaderInfoLog` messages to code locations.
  - Inline error underlines + gutter markers + floating diagnostics panel.
- Code overlay UI
  - Editor is an overlay on top of the render canvas with a half-transparent black backdrop (rgba(0,0,0,0.5)).
  - Toggle editor visibility with `Tab`. Resize opacity via slider (0.3–0.8).
  - Syntax highlighting for GLSL (Monaco + custom tokens). Bracket matching, find, multi-cursor.
  - Theme: light/dark; larger font sizes; high-contrast option.
- Uniforms & inputs
  - Built-in: `u_time`, `u_resolution`, `u_mouse`, `u_frame`, `u_date`.
  - Audio reactive: microphone via WebAudio `AnalyserNode` (FFT/peaks/energy bands). Uniforms like `u_audioTex`, `u_bassMidHigh`.
  - User-controlled uniforms: floats/vec2/vec3/vec4/ints/bools with sliders/color pickers.
- Rendering
  - WebGL2 context, sRGB aware, support for float textures (extension checks).
  - Offscreen FBO passes for post-processing (ping-pong). Optional multi-pass graph.
  - FPS counter, frame time histogram, and pause/step frame.
- File I/O
  - Open/Save shader files (`.frag`, `.vert`, `.glsl`).
  - Export/import project (`.shaderproj.json`) including uniforms, passes, UI layout.
  - Screenshot (PNG), sequence export, and optional MP4 via ffmpeg (spawned by main process if configured).

## 4) LLM Chat (GPT-5) Integration

- Goals (KOR): GPT5는 user와 채팅하며 코드에 대한 설명, 개선사항, 구현 사항, 수정사항 등을 제안하고, 사용자가 승인하면 편집기에 반영해야 합니다.
- UI
  - Right-side resizable chat panel with message list, input box, and controls (Model, Temperature, System Prompt).
  - “Insert into Editor” and “Apply Patch” buttons on code suggestions.
  - Diff preview when applying model-suggested edits. User must confirm.
- UX Flow
  1) User asks conceptual or code question.
  2) Model responds with explanation + code blocks labeled with language `glsl`.
  3) User clicks Apply; app generates a minimal diff and updates the editor buffer.
  4) Editor compiles; errors are surfaced; user can ask the LLM to fix.
- Prompting
  - System prompt enforces: respond with GLSL code blocks, explain changes, mention uniforms used, keep code minimal and compilable, avoid external textures unless stubbed.
  - Provide app context: current shader code, known uniforms, WebGL2 constraints.
  - Tools: optionally expose “get_current_code”, “apply_patch”, “explain_error_log”.
- Safety & Privacy
  - Allow user to opt out of sending code; redact sensitive project notes.
  - Configurable API key storage (OS keychain if possible) and rate limiting.
- Provider Abstraction
  - Interface: `streamChat(messages, tools?) -> AsyncIterable<delta>`.
  - Supports function/tool calls for structured edits.

## 5) Tutorials: Step-by-Step Visual Learning

- Purpose (KOR): 각종 Shader art algorithms의 작동 방식을 시각화하고 Prev/Next로 학습할 수 있는 튜토리얼 기능을 제공합니다.
 - Content Structure
  - Tutorial = sequence of Steps.
  - Step fields: `id`, `title`, `explanation (md, typewriter)`, `shaderSource`, `overlays[]`, `callouts[]`, `highlightRanges[]`, `uniformPresets`, `debugMode`, `narrationOptions`.
  - Typewriter narration (요구사항): 설명 텍스트는 타자기 효과로 출력. 속도/일시정지/건너뛰기 제어를 지원합니다.
  - `narrationOptions` 예: `typewriter: { enabled: true, cps: 24, pauseOnPunctuation: true, cursorBlink: true }`.
  - `callouts[]` (요구사항): 중요한 오브젝트/영역을 화살표로 가리키고 말풍선으로 설명.
    - Schema: `{ id, anchor: { space: 'screen'|'uv'|'world', x, y, z? }, arrow: { color, width, headSize }, bubble: { textMd, side: 'n'|'s'|'e'|'w', maxWidth }, visibleFrom?: number, visibleTo?: number }`
  - JSON or TS modules under `renderer/tutorials/` for bundling.
- Player UI
  - Prev/Next buttons, step index, progress bar, and “Auto-play” with configurable dwell.
  - “Show Diff” to compare current step code to previous step.
  - “Show Internals” toggles debug visualizations (normals, SDF distance, AO, ray steps).
  - Typewriter controls (요구사항): 재생/일시정지, 속도(0.5x/1x/2x), 끝까지 건너뛰기. `Space`로 토글.
  - Callout/Arrow controls (요구사항): `A`로 표시 토글, 말풍선 클릭 시 해당 영역 하이라이트/줌(옵션).
- Covered Algorithms (minimum set)
  - Coordinates and color ramps (UV, polar, rotation, tiling).
  - Noise: Value, Perlin, Simplex, FBM; domain warping.
  - Cellular/Worley noise; ridge/iq variations.
  - SDF primitives and operations: sphere/box/torus, union/subtract/intersect, smooth ops, repetition.
  - Ray marching with soft shadows, ambient occlusion, normal estimation.
  - Post-processing: blur, bloom, sharpen, edge detection (Sobel), color grading.
  - Reaction-diffusion (GPGPU via ping-pong passes) as advanced module.
- Visualization Techniques
  - Overlay labeled vectors and step counts.
  - Heatmaps for distances and gradients.
  - Line-by-line highlights in the editor synced to the explanation.
  - Arrows & Speech-bubble callouts (요구사항):
    - 화살표 오버레이는 `anchor.space`에 고정(screen/uv/world)되며 리사이즈/줌에 대응.
    - 말풍선(`bubble.textMd`)은 Markdown 지원, 리더 라인으로 대상과 연결, 자동 겹침 회피.
    - 번호 배지(1,2,3...)로 중요도/순서 표시, Hover 시 글로우 효과.
    - 테마 대응(라이트/다크) 및 접근성 대비(AA 이상) 보장.
    - 등장/퇴장 페이드 및 최초 노출 시 펄스 애니메이션 옵션.

## 6) UI & Interaction Design

- Layout
  - Fullscreen canvas.
  - Editor overlay: half-transparent black backdrop; draggable size (snap to left/right/full overlay).
  - Resizable chat panel on the right. Collapsible panels for Uniforms and Passes.
  - Status bar: FPS, compile status, current tutorial step.
- Keyboard Shortcuts
  - `Tab`: toggle editor overlay.
  - `Ctrl/Cmd+Enter`: force recompile.
  - `Ctrl/Cmd+K`: clear console diagnostics.
  - `Ctrl/Cmd+S`: save shader/project.
  - `Ctrl/Cmd+Shift+[` and `]`: tutorial prev/next.
- Accessibility
  - Adjustable font sizes and themes.
  - High-contrast mode for overlays and diagnostics.

## 7) Shader Compilation & Error Mapping

- WebGL2 program lifecycle with error capture via `getShaderInfoLog` and `getProgramInfoLog`.
- Parse error logs to `(line, column, message)`; align to Monaco lines (1-based vs 0-based).
- Debounce recompiles; show transient status: Compiling… / Success / Errors (count).
- Preserve last good program while editing; fallback to gray-checker background if none compiled yet.

## 8) Performance & Stability

- Rendering loop via `requestAnimationFrame`; adaptive framerate if tab is busy.
- Uniform updates on each frame; avoid allocations in hot paths.
- Compile on background microtask to keep UI responsive; cap error update rate.
- Audio analysis in its own worker if necessary (transfer FFT data via SharedArrayBuffer if enabled).
- Telemetry (optional, opt-in): average FPS, compile times, error counts (local only unless user consents to share).

## 9) Security & Packaging

- Electron security
  - `contextIsolation: true`, `nodeIntegration: false` in renderer.
  - Restrictive `Content-Security-Policy`; no remote code execution.
  - Preload exposes whitelisted IPC methods only.
- Secrets
  - Store LLM API keys via OS keychain if possible; otherwise encrypted at rest.
- Packaging
  - Electron Builder targets: `win`, `mac`, `linux`.
  - Code signing configurations documented but optional for dev.

## 10) Project Structure

```
root
├─ electron/
│  ├─ main.ts                # createWindow, IPC bridge, file dialogs
│  ├─ preload.ts             # secure API surface (editor, LLM, files)
│  └─ menu.ts                # app/menu shortcuts
├─ renderer/
│  ├─ app.tsx                # Shell/layout, panels
│  ├─ canvas/GLView.tsx      # WebGL2 setup, draw loop, passes
│  ├─ editor/ShaderEditor.tsx# Monaco setup, diagnostics, overlay UI
│  ├─ chat/ChatPanel.tsx     # LLM UI, streaming, apply patch
│  ├─ tutorials/             # step modules and assets
│  ├─ uniforms/Controls.tsx  # sliders, color pickers, bindings
│  └─ styles/*.css
├─ shared/
│  ├─ types.ts               # DTOs, tutorial schema, IPC message types
│  └─ llm.ts                 # provider interfaces
├─ assets/
│  └─ shaders/               # starter examples
├─ package.json
└─ tsconfig.json
```

## 11) Key Implementation Details

- Editor Overlay (CSS)
  ```css
  .EditorOverlay {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0, 0, 0, 0.5); /* half-transparent black */
    display: grid;
    grid-template-rows: auto 1fr auto; /* header, editor, status */
    pointer-events: auto; /* captures input when visible */
  }
  .EditorOverlay.hidden { display: none; }
  .MonacoRoot { height: 100%; }
  ```
- Monaco GLSL highlighting
  - Use Monaco with a GLSL Monarch tokenizer or `monaco-textmate` + a GLSL grammar.
  - Add diagnostics via Monaco “markers” to underline errors and show gutter icons.
- Error mapping
  ```ts
  const parseLog = (log: string) => /* return {line, column, message}[] */
  monaco.editor.setModelMarkers(model, 'glsl', diagnostics)
  ```
- LLM message schema
  ```ts
  type ChatMessage = { role: 'system'|'user'|'assistant'|'tool', content: string };
  interface LLMProvider { streamChat(messages: ChatMessage[], tools?: any): AsyncIterable<{text?: string, toolCall?: any}> }
  ```
- Apply patch flow
  - Model returns a full new shader or a minimal patch.
  - Compute diff, preview in modal, apply on confirm, then recompile.

## 12) Configuration & Commands

- Scripts
  - `npm run dev`: Vite/webpack dev server + Electron.
  - `npm run build`: bundle renderer + package Electron app.
  - `npm run lint`: ESLint/TypeScript checks.
- Env
  - `LLM_PROVIDER` (e.g., `gpt5`), `LLM_API_KEY`, `LLM_MODEL`.

## 13) Testing & Validation

- Unit tests for shader parser, error mapping, diff application.
- Snapshot tests for tutorial step rendering (golden images optional).
- E2E (Playwright) for editor overlay toggling, chat apply, and tutorial prev/next.
- Acceptance Criteria
  - Editor overlay appears with 50% black and syntax highlighting.
  - Live recompile on edits; errors show inline with accurate line mapping.
  - Chat suggests GLSL in fenced code blocks; user can apply and see effect.
  - Tutorials step through listed algorithms with visible changes per step.
  - App runs on Windows/macOS/Linux from packaged installers.

## 14) Example Starter Shader (Fragment)

```glsl
// uniforms: u_time (seconds), u_resolution (xy)
precision highp float;
out vec4 fragColor;
uniform float u_time;
uniform vec2  u_resolution;

void main() {
  vec2 uv = (gl_FragCoord.xy / u_resolution) - 0.5;
  uv.x *= u_resolution.x / u_resolution.y;
  float t = u_time;
  float v = 0.5 + 0.5 * sin(10.0*uv.x + 8.0*uv.y + t*2.0);
  fragColor = vec4(vec3(v), 1.0);
}
```

## 15) Open Questions

- Should we support a multi-pass node graph UI in v1, or defer?
- Do we need built-in examples parity with Shadertoy (inputs, textures), or keep minimal?
- Where to store tutorial analytics/progress (local only?)
- ffmpeg bundling vs. external dependency for video export on each OS?

## 16) Korean Summary (핵심 요구사항)

- Electron + WebGL2 기반 실시간 GLSL 셰이더 에디터/뷰어.
- 렌더링 화면 위에 반투명(50%) 검은 코드 편집 오버레이 + 하이라이팅.
- GPT5 채팅 패널: 설명/개선/구현/수정 제안 및 사용자 승인 후 코드 반영.
- 튜토리얼: Prev/Next 버튼으로 알고리즘 단계별 학습 및 시각화.
- 오디오 리액티브 유니폼, 사용자 슬라이더 등 인터랙션 제공.
- 크로스플랫폼 패키징, 보안 설정(contextIsolation), 로컬 파일 입출력.
