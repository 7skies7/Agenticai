# Entity UI Codegen — Working Spec

> **How to use this file.** Drop it in as project instructions, a `CLAUDE.md` at repo
> root, or paste it at the top of a long-running chat. It tells an assistant what
> we're building, what the rules are, and — importantly — what *not* to do.
> Fill in the `[BRACKETED]` sections before first use.

---

## 1. Context

We have a dynamic entity builder backend. It emits JSON describing entities:
fields, types, cardinality, constraints, relationships, permissions.

Today, developers read that JSON, open Figma, and hand-write React screens.
That's the manual step we're removing.

**Goal:** entity JSON → generated, reviewable, committed React source.

**Stack:** [FILL: React version, TS, styling approach, build tooling, test runner]

**Design source of truth:** [FILL: Figma file URL / library name]

**Component library status:** [FILL: none yet / partial / internal library name]

---

## 2. Non-negotiables

These are architectural commitments. Do not propose alternatives to them
unless explicitly asked to revisit one.

1. **Build-time codegen, not runtime rendering.** We emit `.tsx` files that go
   through code review. No JSON-to-React interpretation at runtime. This is a
   regulated environment; screens must be diffable and auditable.

2. **No LLM in the runtime path.** Ever. Model assistance is confined to
   build-time authoring aids (see §7). A screen must render identically on
   every run, forever.

3. **Generated files are read-only.** Enforced by naming (`*.generated.tsx`),
   a header comment, and a CI check. Customization happens by composition, not
   by editing output.

4. **No protected-region markers.** No `// <custom>` … `// </custom>` blocks in
   generated files. They corrupt on merge and they always, eventually, corrupt.

5. **Accessibility is not a later phase.** Every component ships keyboard
   navigable, screen-reader labelled, focus-visible, and contrast-checked.

---

## 3. Layer 1 — Design tokens

One JSON file is the source of truth. Everything downstream derives from it.

```
tokens.json
   ├──► CSS custom properties  (runtime theming)
   ├──► TS const export        (type-safe access in components)
   └──► Figma Variables        (via REST API, keeps design in sync)
```

Token groups: `color`, `space`, `size`, `radius`, `typography`, `shadow`,
`motion`, `zIndex`, `border`.

**Rules:**
- No raw hex, px, or ms values anywhere in component or generated code.
  If a value is needed and no token exists, add a token — don't inline.
- Semantic naming over literal: `color.action.primary.background`,
  not `color.blue.600`. Literals are the private palette layer; components
  consume only semantic names.
- Spacing is a scale, not arbitrary. Every margin and padding resolves to a
  scale step.

---

## 4. Layer 2 — Component library

### Build on headless primitives

Use Radix UI or React Aria as the behavioural base. Do not hand-roll
comboboxes, dialogs, popovers, date pickers, or menus. Focus trapping,
typeahead matching, ARIA relationships, and portal/collision handling are
subtle enough that hand-rolled versions fail audit reliably.

We style the primitives with our tokens. We don't reimplement their behaviour.

### Prop API conventions

Consistency across the library matters more than any individual API being
optimal — the emitter has to generate all of these, and irregularity becomes
special-casing in the generator.

- Every form control accepts: `name`, `label`, `value`, `onChange`, `error`,
  `required`, `disabled`, `readOnly`, `describedBy`.
- Variants are string enums, never booleans. `variant="danger"`, not `isDanger`.
- Sizing is a closed set: `size="sm" | "md" | "lg"`.
- No `style` prop. No `className` escape hatch on form controls. Layout
  components may accept spacing props drawn from the token scale.
- Every component exports its prop types.

### Definition of done, per component

- Prop types exported
- All variants and states rendered in stories/fixtures
- Keyboard interaction verified
- Automated a11y check passing
- Visual check against the Figma frame
- Registered in the component manifest (§5)

---

## 5. Layer 3 — The uischema

Entity JSON is a **data** contract. It carries no presentation intent: no field
order, no grouping, no column spans, no list-vs-detail split. That information
currently lives in Figma and in developers' heads.

The uischema is where it goes instead. One per entity per archetype, authored
once, committed as source, reviewed like code.

```jsonc
{
  "entity": "Counterparty",
  "archetype": "edit-form",        // list | detail | edit-form | filter-panel
  "layout": {
    "type": "sections",
    "sections": [
      {
        "id": "identity",
        "title": "Identity",
        "columns": 2,
        "fields": [
          { "field": "legalName", "span": 2 },
          { "field": "lei" },
          { "field": "jurisdiction" }
        ]
      },
      {
        "id": "risk",
        "title": "Risk",
        "collapsed": true,
        "columns": 1,
        "fields": [
          { "field": "rating", "widget": "RatingBadgeInput" },  // override
          { "field": "notes", "span": 1 }
        ]
      }
    ]
  },
  "slots": {
    "afterSection:risk": "CustomExposureChart"   // injection point
  }
}
```

**Three escape hatches, present from day one:**

| Hatch | Mechanism | When |
|---|---|---|
| Field override | `"widget": "X"` on a field entry | Resolver picked wrong |
| Slot injection | `slots` map, keyed by position | Bespoke component needed |
| Eject | Remove entity from generation manifest | Screen has outgrown us |

**Ejecting is a success case.** The last generated file becomes ordinary source
and the team owns it. A generator that can't be walked away from will be
resented and then abandoned. Say so in the docs.

---

## 6. Layer 4 — Field resolution

Deterministic mapping from schema signal to widget. This table is the heart of
the system and it should stay boring.

| Signal | Widget |
|---|---|
| `string`, maxLen ≤ 80 | `TextInput` |
| `string`, maxLen 81–255 | `TextInput` full-width |
| `string`, maxLen > 255 | `TextArea` |
| `string`, format: email/url/tel | `TextInput` with matching `type` + validation |
| `enum`, ≤ 5 options | `RadioGroup` |
| `enum`, 6–50 options | `Select` |
| `enum`, > 50 or remote-sourced | `Combobox` (async) |
| `boolean` | `Switch` |
| `boolean`, nullable | `Select` (Yes/No/Unset) — never a tri-state checkbox |
| `integer` / `decimal` | `NumberInput` |
| `decimal` + currency semantic | `CurrencyInput`, right-aligned, code suffix |
| `date` | `DatePicker` |
| `datetime` | `DateTimePicker`, timezone shown explicitly |
| `date` pair (from/to) | `DateRangePicker` |
| FK, 1:1 or N:1 | `EntityPicker` |
| FK, 1:N or N:M | `MultiEntityPicker` |
| `file` / `attachment` | `FileUpload` |
| `json` / unstructured | `CodeEditor`, read-only unless flagged |

**Additional rules:**
- `required` → visible marker + `aria-required`, never colour alone.
- `readOnly` → render the read view, not a disabled input.
- Field lacks permission → omit entirely, don't render disabled.
- Unknown type → **fail the build with a clear error.** Never guess, never
  silently fall back to a text input. Silent fallbacks are how wrong UI ships.

---

## 7. Layer 5 — The emitter

Use **ts-morph**. Build a TypeScript AST and let the library print it.

String-template codegen is faster to start and becomes unmaintainable around
the third level of nesting — you end up hand-managing indentation, import
deduplication, and quote escaping. AST emission also lets us *read* previously
generated files, which is what enables diff-preview before regeneration.

**Emitter responsibilities:**
- Import statements, deduplicated and sorted
- Component tree with correct props and nesting
- Extracted constants (option arrays, validation schemas)
- TypeScript interface for the form/entity shape
- Header comment: source entity, uischema hash, generator version, timestamp
- Format the result with the repo's Prettier config

**Regeneration protocol:**
1. Generate to a temp location
2. Diff against the committed file
3. Print a human-readable summary of what changed
4. Write only on explicit confirmation or `--force` in CI

**Where model assistance is legitimate — all build-time, all producing
reviewable artifacts a human commits:**
- Drafting a first-pass uischema from entity JSON plus layout conventions
- Generating labels, help text, empty states, and error copy from field names
- One-time conversion of existing hand-built screens into uischema form

Model output is always a *draft into review*, never a build step.

---

## 8. Scope

Four archetypes. Anything else ejects.

1. **List/table** — columns, sort, pagination, row actions
2. **Detail** — read-only presentation, related-entity sections
3. **Create/edit form** — the highest-value one; build it first
4. **Filter panel** — derived from the list's queryable fields

Dashboards, wizards, bulk editors, and anything with bespoke interaction are
explicitly out. Don't extend the generator to reach them.

---

## 9. Sequencing

Do **not** build the whole component library before starting the generator.
Build a vertical slice: one real entity, only the components its edit-form
needs (8–10), the emitter for that single archetype, shipped to production.

One shipped generated screen teaches more than three months of component work
in isolation, and it's the only thing that earns the project further runway.

---

## 10. Anti-patterns

Flag these if they appear in a proposal, including one of mine:

- **Figma-frame-to-code.** Figma structure is visual, not semantic. You cannot
  reliably recover "this is a counterparty risk section" from a frame. Figma
  syncs tokens downward; it does not generate components.
- **Runtime schema interpretation.** Rejected in §2. Don't reintroduce it as
  "just for the preview mode."
- **Generating everything.** The pressure to cover the last 15% of screens is
  what turns a useful tool into an unmaintainable framework.
- **Protected regions.** See §2.
- **A config option for every disagreement.** Every knob is permanent surface
  area. Prefer a strong default plus the eject hatch.
- **Deferring accessibility.** Retrofitting keyboard and ARIA behaviour across
  25 components costs several times what building it in does.

---

## 11. How to work with me on this

- If the entity JSON schema is ambiguous, ask. Don't infer a field's semantics
  from its name and proceed.
- When proposing a component API, show the generated call site alongside it.
  If the emitted JSX looks awkward, the API is wrong.
- Prefer boring, explicit code in the emitter. It will be read by people
  debugging generated output at speed.
- When you're uncertain whether something belongs in the resolver (automatic)
  or the uischema (authored), default to the uischema. Author-time decisions
  are cheap to change; resolver rules are load-bearing across every entity.
