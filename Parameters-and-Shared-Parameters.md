# Parameters and Shared Parameters

Parameters fill the `{token}` placeholders in a Snip's command template. They can live
on the Snip, or be **shared** across a whole CLI or globally.

## Parameter types

- **Text** — a free-form text box. Optionally pre-filled with a **default**.
- **Choice** — a dropdown constrained to a list of **options**. Optionally defaulted to
  one of them.

Every parameter has a **name** (which must match its token, case-sensitively) and an
optional default.

## The fill flyout

When you Copy or Run a Snip, the fill flyout opens:

![Parameter fill flyout with live preview](images/parameter-fill-preview.png)

- The Snip's **description** (if any) is rendered at the top.
- One input per parameter: a text box for **Text**, a dropdown for **Choice**.
- A live **preview** shows the resolved command as you type.
- The action button (**Copy** or **Run**) enables only once **every token is
  resolved**. A Snip with no parameters (and no description) skips the flyout entirely
  on Copy.

See [[Copying Commands]] and [[Running Commands]] for each path.

## Shared parameters

Defining the same parameter on many Snips is tedious. Instead, define it once and let
Snips inherit it:

- **CLI-scoped** — inherited by every Snip under that CLI whose template uses a matching
  token. Open from a CLI view via **Shared parameters**.
- **Global** — inherited by every Snip across all CLIs. Open from the left pane footer's
  **Shared parameters** entry.

Each screen lists its parameters with **Add**, **Edit** and **Delete**. Changes are
saved immediately.

## Resolution precedence

When a Snip's `{token}` is filled, Snipdeck resolves the parameter definition in this
order:

```mermaid
graph LR
    Token["{token} in a Snip"] --> Local{"Defined on the Snip?"}
    Local -- yes --> UseLocal["Use the Snip's local parameter"]
    Local -- no --> Cli{"Defined on the CLI?"}
    Cli -- yes --> UseCli["Use the CLI shared parameter"]
    Cli -- no --> Global{"Defined globally?"}
    Global -- yes --> UseGlobal["Use the global shared parameter"]
    Global -- no --> Unmapped["Left as plain text in the template"]
```

1. **Local** (defined on the Snip) — highest priority; overrides everything.
2. **CLI-scoped** shared parameter — used when the Snip has no local parameter of that
   name.
3. **Global** shared parameter — used when neither the Snip nor its CLI defines it.
4. If nothing defines the token, it's left verbatim in the command (and the preview
   stays unresolved, so Copy/Run won't enable until it's filled).

This lets you set a sensible default once (say a global `env` Choice of `dev`/`staging`/
`prod`) and override it only where a specific Snip or CLI needs something different.
