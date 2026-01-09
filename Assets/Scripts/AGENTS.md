# AGENTS.md — Assets/Scripts — C# Rules for WMA (Unity 6)

This file overrides / complements the root `AGENTS.md` for all code under `Assets/Scripts/`.

Goal: **predictable, allocation-free gameplay loops** that scale to horde counts.
Prototype-first: if you must break a rule for speed, keep it out of hot paths and add a TODO.

---

## 1) Non‑negotiable hot‑path rules (Update / FixedUpdate / LateUpdate)

### Avoid in hot paths
- LINQ (`.Select`, `.Where`, `.Any`, etc.)
- `foreach` over non-arrays in tight loops (enumerator alloc risk)
- `string` formatting / interpolation / `ToString()` / `Debug.Log` per-frame
- `new` allocations (including `new List<>`, `new Dictionary<>`, `new RaycastHit[]`)
- `GetComponent` / `TryGetComponent` inside per-enemy per-frame loops (cache references)
- `FindObjectOfType`, `GameObject.Find`, `SendMessage`, reflection, `Resources.Load`

### Allowed patterns
- Cached arrays + `NonAlloc` physics queries
- Preallocated lists with manual `.Clear()` reuse (capacity pre-sized)
- Struct-based events / messages (avoid boxing)
- Burst/Jobs ONLY if you can justify it with profiling; keep MVP simple.

### Acceptable in init/bootstrapping
- `GetComponent` / `TryGetComponent` in Awake/Start
- `FindObjectOfType` in one-time setup (not per-frame)
- Basic logging for short-lived debugging (remove or gate before milestone)

---

## 2) Architectural patterns you should use

### DI / Composition
Use DI (Zenject/VContainer) consistently.
- Prefer constructor/injection method for required deps.
- Avoid singletons; if absolutely required, keep them behind interfaces in `Core`.

### System boundaries
- A “System” owns its update loop and exposes narrow interfaces.
- Entities call into systems via interfaces; systems do not reach deep into entity internals.

### ScriptableObjects
- SOs hold configs; do not mutate them at runtime.
- Runtime state lives in plain C# (classes/structs) owned by systems.

### Events
- Use lightweight event interfaces or event channels.
- Avoid global event buses that allocate; keep it explicit and testable.

---

## 3) Frame-budget mindset (what matters)

Prefer **fewer expensive operations** over micro-optimizing cheap ones:
- Avoid per-enemy physics queries; batch them
- Avoid per-enemy Animator state checks; drive simple animation with parameters
- Prefer distance-squared checks
- Prefer grid / spatial hash for nearby queries if needed (measured)

---

## 4) Common Unity pitfalls (agent checklist)

- Do not allocate coroutines per enemy; use system-level timers or UniTask sparingly.
- Be careful with `InvokeRepeating` / `Invoke` (string-based) — avoid.
- Prefer `Time.deltaTime` accumulation over `WaitForSeconds` spam.
- `Instantiate/Destroy` in combat is a bug unless explicitly reviewed.

---

## 5) Code style & conventions

### Naming
- Public types/methods: PascalCase
- Private fields: `_camelCase`
- Interfaces: `IThing`
- ScriptableObject assets: `ThingConfig.asset`, class `ThingConfig`

### Serialization
- Use `[SerializeField] private` fields (avoid public fields in gameplay code).
- Use `FormerlySerializedAs` when renaming serialized fields in shipped content.

### Errors & logging
- Use `Debug.Log*` only for actionable warnings/errors and gate noisy logs:
  - `#if UNITY_EDITOR || DEVELOPMENT_BUILD`
  - rate-limit if in repeated loops

---

## 6) Testing expectations

When adding a new gameplay system:
- Add at least one PlayMode smoke test OR a minimal harness scene.
- Prefer deterministic tests (fixed seed, controlled spawn counts).

See also:
- `16_Cursor_Codex_Runbooks.md` (milestone prompts)
- `04_Architecture_Modular.md` (system patterns)
