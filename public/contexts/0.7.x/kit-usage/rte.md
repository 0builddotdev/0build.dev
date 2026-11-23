# RTE (Rich Text Editor Web Component)

TipTap-powered headless rich text editor with customizable toolbar, live word counter, WAI-ARIA support, and native `<form>` integration.
**Security Note:** Always sanitize and validate submitted HTML on the server.

## Core Behavior & Form Integration
- **Headless Typography:** `.ProseMirror` (`editor` part) has no built-in typography styles; apply prose classes via `cls` (e.g., `cls="custom-editor"`).
- **Initial Content:** Must be passed via child `<template data-fn="value">...HTML...</template>`. Setting a `value` attribute on `<z-rte>` is unsupported.
- **Form Submission:** Setting `name` renders and syncs a hidden `<input type="hidden" name="...">` with the serialized HTML string. Pass `form="<id>"` to associate the hidden input with an external `<form>` by `id`, allowing placement outside `<form>`.
- **Live Word Counter:** Rendered in `footer` (`aria-live="polite" aria-atomic="true"`). Uses `word-counter-singular` when count is `1`, and `word-counter-plural` when `0` or `> 1`.
- **A11y & Keyboard:**
  - Toolbar (`role="toolbar"` with `role="group"` children) uses roving `tabindex` (`ArrowLeft`, `ArrowRight`, `Home`, `End`) so a single `Tab` moves focus into the editor. Active formatting buttons toggle `aria-pressed="true|false"`.
  - Editable area uses `role="textbox"`, `aria-multiline="true"`, `aria-required`, and `aria-disabled`.
- **Error State & CLS:** Apply `.z-form-danger` via `cls` for error state. Prevent layout shift by setting `min-height` on a parent wrapper (`<div style="min-height:250px">`).

## `<z-rte>` Host Attributes & Events
- `name` (string, `""`): Field name for synced `<input type="hidden">`.
- `form` (string, `""`): Associates the synced `<input type="hidden">` with an external `<form>` by `id`, allowing placement outside `<form>`.
- `placeholder` (string, `""`): Placeholder text when empty.
- `disabled` (bool, `false`): Disables editor (`aria-disabled="true"`) and toolbar buttons.
- `required` (bool, `false`): Marks editor required (`aria-required="true"`).
- `toolbar` (string, `""`): Customizes or hides toolbar groups (see Toolbar Configuration).
- `cls` (string|JSON, `""`): Custom CSS classes. **Plain string targets `editor`**; JSON maps `[data-part]` targets.
- `stl` (string|JSON, `""`): Custom inline styles. **Plain string targets `editor`**; JSON maps `[data-part]` targets.
- `i18n` (JSON, `""`): Localization overrides.
- `force-prevent-rerender` (bool, `false`): Prevents rerendering after initial mount.
- **Event `z-rte:input`:** Fired on content change; `event.detail` contains `{ value: string }`.

## Toolbar Configuration & Icons
Default toolbar renders 5 groups: `[[bold, italic, underline, strikethrough], [list, list-ordered], [h1, h2, h3, h4], [align-left, align-right, align-center, align-justify], [blockquote]]`.
- **Bracket format:** `toolbar="[[bold, italic], [list, list-ordered], [blockquote]]"`
- **Pipe / Semicolon format:** `toolbar="bold, italic | h1, h2 | list, list-ordered"`
- **Config script JSON:** `<script type="application/json" data-fn="config">{"toolbar": [["bold", "italic"], ["h1", "h2"]]}</script>`
- **Hide toolbar:** Set `toolbar` to `"none"`, `"false"`, or `"[]"`.

### Toolbar Items (`item` | `aliases` -> `icon-key` : `default-tooltip`)
Customize icons locally via `<template data-fn="icons">` or globally via `<template id="z-icons">` (priority: local `<template data-fn="icons">` -> global `<template id="z-icons">` -> built-in defaults) with `<svg data-key="<icon-key>">...</svg>`:
- `bold` | — -> `bold` : `'Bold'`
- `italic` | — -> `italic` : `'Italic'`
- `underline` | — -> `underline` : `'Underline'`
- `strikethrough` | `strike` -> `strikethrough` : `'Strikethrough'`
- `list` | `bullet-list`, `bulletList` -> `list` : `'List'`
- `list-ordered` | `ordered-list`, `orderedList` -> `list-ordered` : `'Ordered List'`
- `h1` | `heading-1` -> `heading-1` : `'Heading 1'`
- `h2` | `heading-2` -> `heading-2` : `'Heading 2'`
- `h3` | `heading-3` -> `heading-3` : `'Heading 3'`
- `h4` | `heading-4` -> `heading-4` : `'Heading 4'`
- `align-left` | — -> `align-left` : `'Align Left'`
- `align-center` | — -> `align-center` : `'Align Center'`
- `align-right` | — -> `align-right` : `'Align Right'`
- `align-justify` | — -> `align-justify` : `'Align Justify'`
- `blockquote` | `quote`, `text-quote` -> `text-quote` : `'Blockquote'`

## `cls` & `stl` Targets (`data-part="<target>"` : `"default-class"` — description)
- `container` : `"z-rte"` — Outer wrapper
- `header` : `"z-rte-header"` — Header wrapping toolbar
- `toolbar` : `"z-rte-toolbar"` — Scrollable toolbar container
- `toolbar-group` : `"z-rte-toolbar-group"` — Button group wrapper
- `button` : `""` — Individual toolbar action buttons
- `body` : `"z-rte-body"` — Editor mount container
- `editor` : `""` — **Default string target.** Editable `.ProseMirror` content element
- `footer` : `"z-rte-footer"` — Footer container showing word count

## Internationalization (`i18n`)
Priority: 1. Component `i18n` attr or `<script type="application/json" data-fn="config">`, 2. Global `<script id="z-i18n" type="application/json">` under `"z-rte"`, 3. Defaults:
- **Counters & ARIA:** `word-counter-singular`: `'word'`, `word-counter-plural`: `'words'`, `aria-toolbar`: `'Formatting options'`, `aria-editor`: `'Rich text editor'`
- **Button Tooltips / `aria-label`:** `tooltip-bold`, `tooltip-italic`, `tooltip-underline`, `tooltip-strikethrough`, `tooltip-list`, `tooltip-list-ordered`, `tooltip-h1`, `tooltip-h2`, `tooltip-h3`, `tooltip-h4`, `tooltip-align-left`, `tooltip-align-center`, `tooltip-align-right`, `tooltip-align-justify`, `tooltip-blockquote` (defaults match `default-tooltip` in Toolbar Items above).

## RTE Prose Styling Reference (Headless ProseMirror)

Headless RTE requires explicit prose styling. Wrapper: `.z-rte`, Content/Editor: `.ProseMirror`. Selectors customizable via `cls` target.

```css
.z-rte-body .ProseMirror strong {
  font-weight: 700;
}

.z-rte-body .ProseMirror u {
  --z-u-font-weight: 500;
  --z-u-underline-offset: 4px;
  font-weight: var(--z-u-font-weight);
  text-decoration-line: underline;
  text-underline-offset: var(--z-u-underline-offset);
}

.z-rte-body .ProseMirror ol {
  list-style-type: decimal;
}

.z-rte-body .ProseMirror ul {
  list-style-type: disc;
}

.z-rte-body .ProseMirror ol,
.z-rte-body .ProseMirror ul {
  --z-list-indent: 32px;
  padding-inline-start: var(--z-list-indent);
}

.z-rte .ProseMirror h1 {
  font-size: calc(var(--z-global-font-size) * 3.052);
  font-weight: 800;
  letter-spacing: -0.025em;
  line-height: 1.1;
}

.z-rte .ProseMirror h2 {
  font-size: calc(var(--z-global-font-size) * 2.441);
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.15;
}

.z-rte .ProseMirror h3 {
  font-size: calc(var(--z-global-font-size) * 1.953);
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.2;
}

.z-rte .ProseMirror h4 {
  font-size: calc(var(--z-global-font-size) * 1.563);
  font-weight: 600;
  letter-spacing: -0.025em;
  line-height: 1.25;
}

.z-rte .ProseMirror h5 {
  font-size: calc(var(--z-global-font-size) * 1.25);
  font-weight: 600;
  letter-spacing: -0.025em;
  line-height: 1.3;
}

.z-rte .ProseMirror h6 {
  font-size: var(--z-global-font-size);
  font-weight: 600;
  letter-spacing: -0.025em;
  line-height: 1.4;
}
```

## Reference Markup
```html
<template id="z-icons"><svg data-key="bold"></svg></template>

<z-rte name="article" form="my-form" placeholder="Write..." toolbar="bold, italic | h1, h2 | blockquote" required>
  <template data-fn="value">
    <h2>Title</h2><p>Initial <strong>HTML</strong> content.</p>
  </template>
  <template data-fn="icons">
    <svg data-key="bold"></svg><svg data-key="text-quote"></svg>
  </template>
  <script type="application/json" data-fn="config">
    {
      "cls": {"editor": "custom-editor", "button": "z-btn z-btn-sm"},
      "stl": {"editor": "min-height: 220px;"},
      "i18n": {"word-counter-singular": "word", "word-counter-plural": "words"}
    }
  </script>
</z-rte>