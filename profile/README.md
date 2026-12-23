<p align="right"><strong>English</strong> | <a href="README_PL.md">Polski</a></p>

<div align="center">
  <img src="https://nucleify.io/logo-transparent.webp" width="96" alt="Nucleify" />
  <h1>Nucleify</h1>
  <p><strong>Keep the product. Migrate the framework.</strong></p>
  <p>A deterministic, formally verified compiler that moves existing apps between Vue, Nuxt, React, Next.js, Svelte, Solid and Astro - as-is, without a rewrite.</p>

  <p>
    <a href="https://nucleify.io/en/home">Website</a> •
    <a href="https://docs.nucleify.io">Docs</a> •
    <a href="https://cli.nucleify.io">CLI</a> •
    <a href="https://play.nucleify.io">Playground</a> •
    <a href="https://cli.nucleify.io/support">Support matrix</a> •
    <a href="https://nucleify.io/en/quote">Get a quote</a>
  </p>
</div>

---

<div align="center">
  <a href="https://nucleify.io/nucleify_explainer_en.mp4">
    <img src="img/explainer_en.webp" width="720" alt="Watch the Nucleify overview (01:00)" />
  </a>
  <p><a href="https://nucleify.io/nucleify_explainer_en.mp4"><strong>▶ Watch with sound (01:00)</strong></a></p>
</div>

---

## How it works

Every source dialect is parsed into one versioned **Core IR** (currently `0.1.0`) and emitted as idiomatic code for the target. There is no per-pair translator and no runtime layer:

```txt
your app (Vue / Nuxt / React / Next / Svelte / Solid / Astro)
      │  parse
      ▼
   Core IR 0.1.0  ──  formally specified in Coq
      │  emit
      ▼
idiomatic target code - no Nucleify runtime, no lock-in
```

- **Deterministic** - same input, same output. Diffs are reviewable and repeatable, unlike AI rewrites.
- **As-is** - no `*.nuc.tsx` rewrite, no `shared_modules` refactor, no Nucleify tokens before converting.
- **Moves the app, not just components** - templates, state, routes and project structure.
- **Zero runtime** - the output imports nothing from Nucleify and makes no calls to Nucleify servers.

---

## Supported frameworks and versions

| Framework | Versions | Range | Notes |
|---|---|---|---|
| **Vue** | 3 | `^3.3.0` | SFC, `<script setup>`, Composition API, directives |
| **Nuxt** | 3 | `^3.8.0` | auto-imports, file routes, middleware |
| **React** | 18, 19 | `^18.0.0`, `^19.0.0` | hooks, JSX |
| **Next.js** | 14, 15 | `^14.0.0`, `^15.0.0` | App Router |
| **Svelte** | 4, 5 | `^4.0.0`, `^5.0.0` | Svelte 4 dialect (`on:click`, `export let`) and Svelte 5 runes |
| **Solid** | 1 | `^1.8.0` | signals, `<Show>` / `<For>` / `<Switch>` |
| **Astro** | 4, 5 | `^4.0.0`, `^5.0.0` | islands (`client:load` / `visible` / `idle`) |

### Migration matrix

Rows are the source, columns the target. **GA** means generally available and runtime-verified. **Partial** means it converts with documented gaps.

| From \ To | Vue / Nuxt | React / Next | Svelte | Solid | Astro |
|---|:-:|:-:|:-:|:-:|:-:|
| **Vue / Nuxt** | - | GA | GA | GA | Partial |
| **React / Next** | GA | React 18 ↔ 19, Next 14 ↔ 15: GA | GA | GA | Partial |
| **Svelte** | GA | GA | 4 ↔ 5: GA | GA | Partial |
| **Solid** | GA | GA | GA | - | Partial |
| **Astro** | GA | GA | GA | GA | 4 ↔ 5: Partial |

Vue and Nuxt share one dialect, and so do React and Next.js, so the matrix treats each pair as one family. Major-version upgrades inside a family (React 18 → 19, Next 14 → 15, Svelte 4 → 5) are compiled like any other pair.

**Feature coverage per source:** Vue / Nuxt 65, React / Next 59, Svelte 54, Solid 51, Astro 50 features. They come from a catalog of 111 features: directives, forms, state, composition, host, styles and more. In every supported pair, every covered feature is proven at the highest tier, `FORMAL+PARSE`. Check any pair, down to single features, in the [support matrix](https://cli.nucleify.io/support).

**Known gaps (every target):**

- `<KeepAlive>` and `<Teleport>` / portals are unwrapped, and their children are emitted inline.
- Scoped styles are emitted as a sidecar CSS/SCSS file, not as framework-native scoped attributes.

**Astro as a target is Partial:** product convert hosts components as islands without DOM events. Portable `.astro` emit keeps events and state so the app can be migrated again later.

---

## Formal verification in Coq

The compiler core has a shadow formalization in **Coq (Gallina)**. Core IR, the denotational semantics and emit for every dialect family are modelled there. TypeScript emit is checked against the Gallina reference through conformance fixtures.

**What is proven.** For a feature `F` and target dialect `T`:

```coq
(* SemPreserve: emitting a Core tree does not change its meaning *)
forall n env, denote_T (emit_T n) env = denote_node n env

(* + parse: on the feature's fragment, parsing the emitted code returns the same tree *)
forall n, Frag_F n -> parse_T (emit_T n) = Some n
```

**Proof tiers** shown in the support matrix:

| Tier | Meaning |
|---|---|
| `FORMAL+PARSE` | SemPreserve plus `parse ∘ emit = id` over an inductive fragment, backed by property tests and production syntax fixtures |
| `FORMAL` | SemPreserve in Gallina plus conformance fixtures |
| `UNIT` | adapter and unit tests only |
| `ALGEBRA` | matrix tables agree with generated snapshots - no semantic claim |

**How it is kept honest:**

- About 200 Gallina source files, split into a framework-agnostic kernel, shared traits, per-family emit (Vue, Svelte, Solid, Astro, JSX) and an orchestration engine.
- A negative "counter" suite of about 5k lines proves what **must fail**, such as an invalid parse or an unsupported shape.
- CI rebuilds the proofs and fails if the formal catalog drifts from the published support matrix.
- An audit gate demotes a feature from `FORMAL+PARSE` to `FORMAL` as soon as any required lemma, fragment or fixture is missing.

**What is explicitly not claimed:** your business logic, framework runtimes (schedulers, VDOM, hydration), browser behaviour, XSS safety of raw HTML (`v-html`, `dangerouslySetInnerHTML`, `{@html}`, `set:html`), whitespace-exact output, bodies of custom actions and directives, store library semantics (Pinia, Zustand, Redux) and full filesystem routing or RSC.

---

## Ecosystem

| | |
|---|---|
| [**Nucleify CLI**](https://cli.nucleify.io) | `nuc emit` - interactive shell: pick source, target, path or git URL, output. Licensed per team. |
| [**Playground**](https://play.nucleify.io) | Write a portable component in the browser and see it emitted to Vue, React, Svelte, Solid and Astro side by side. |
| [**Docs**](https://docs.nucleify.io) | Compiler, CLI, migrate FAQ, monorepo (EN / PL). |
| [**Nucleify**](https://github.com/Nucleify/Nucleify) | Public monorepo: Nuxt web + admin, Astro docs, `shared_modules`, Supabase. |
| [**nucleify-ui**](https://github.com/Nucleify/nucleify-ui) | Tree-shakeable Lit 3 Web Components with typed design tokens. |

```bash
npm install -g @nucleify/cli
nuc emit                     # interactive: source → target → path → output
```

---

## Working with us

| | |
|---|---|
| **Product teams** | Done-for-you pilot: we convert, you sign off. Indicative ranges (USD, excl. tax): **S** $5–8k · **M** $8–14k · **L** $14–20k · **XL** $20k+ - [pricing](https://nucleify.io/en/pricing) |
| **Agencies** | License Nucleify to run migrations yourself, or partner: you lead the client, we run the technical migration - [agencies](https://nucleify.io/en/agencies) |
| **Acceptance** | The app builds in the target framework, the agreed routes run, and your tests are run and reported |
| **Security** | NDA first, read-only time-limited access, no secrets, EU infrastructure, copies deleted within 30 days, on-premise on request - [security](https://nucleify.io/en/security) |

Start with a [4-question quote](https://nucleify.io/en/quote). No code is needed, and we reply within one business day.

<div align="center">
  <br />
  <sub>Nucleify · ul. Gospodarcza 24/25, 20-213 Lublin, Poland · KRS 0001147827 · <a href="mailto:business@nucleify.io">business@nucleify.io</a></sub>
</div>
