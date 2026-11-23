# KV (Key-Value)

## Core Behavior & Form Integration
- **Light DOM Submission:** Each row's value field (`<input>`/`<textarea>`) binds `name` to the row's key (`data-key`).
- **Empty Key Handling:** If a row's key is empty, its value field is auto-`disabled` (excluded from `FormData`) until a key is entered.
- **Tamper Guards:** Built-in `MutationObserver` reverts unauthorized DevTools DOM edits on `readonly`, `disabled`, or non-removable (`data-removable="false"`) fields.
- **Sensitive Rows (`data-sensitive`):** Masks value (`type="password"` on `<input>`, `-webkit-text-security: disc` on `<textarea>`) and adds:
  1. `wand` (`random-button`): Generates 16-char random string, reveals value, and focuses value field. Auto-disabled if value is non-empty, `readonly`, or `disabled`.
  2. `eye`/`eye-off` (`toggle-button`): Toggles masking (`aria-pressed="true|false"`).
- **A11y & Keyboard:**
  - Roles: `table`, `row`, `columnheader` (`scope="col"`), `cell`, `group` (actions). 1-based `{index}` ARIA labels on all inputs/buttons.
  - `Ctrl+Enter` / `Cmd+Enter` inside component appends a row (unless `noninsertable` or at `max`).
  - Focus: Add row -> focuses new key input. Click `wand` -> focuses row value field. Remove row -> focuses adjacent row key input (or `add-button` if empty at `min="0"`).
- **SSR / CLS:** Reserve space (`<div style="min-height:140px">`) or set `force-prevent-rerender` when `[data-host-inner]` is pre-rendered.
- **Error State:** Apply `.z-form-danger` to `host-inner` and/or `input` via `cls`.

## `<z-kv>` Host Attributes
- `noninsertable` (bool, `false`): Hides "Add" row; disables `Ctrl/Cmd+Enter`.
- `min` (number, `1`): Min rows. Pads initial rows if fewer; disables remove buttons at `min`.
- `max` (number, `0`=unlimited): Max rows. Disables "Add" button at `max`.
- `aria-label` (string, `""`): Sets `<table>` `aria-label` (overrides `i18n.table-label`).
- `cls` (string|JSON, `""`): Custom CSS classes. Plain string targets `host-inner`; JSON maps `[data-part]` targets.
- `stl` (string|JSON, `""`): Custom inline styles. Same format/targets as `cls`.
- `i18n` (JSON, `""`): Localization overrides.
- `force-prevent-rerender` (bool, `false`): Skips render if `[data-host-inner]` exists.

## Data Source (`<select data-fn="data-source" [data-reactive] hidden>`)
Child `<option>` elements define initial rows. Adding `data-reactive` to `<select>` enables a `MutationObserver` to auto-sync external DOM changes to `<option>` elements/attributes.

### `<option>` Attributes (`name` | `aliases` : `type` = `default` — notes)
- `data-key` | `<option>` text (if text != `value`) : `string` = `""` — Row key & value input `name`.
- `value` : `string` = `""` — Row value.
- `data-sensitive` | `data-type="password"` : `bool` = `false` — Masks value; renders `wand` & `eye`/`eye-off` buttons.
- `data-textarea` | `data-type="textarea"` : `bool` = `false` — Renders `<textarea>` instead of `<input>`.
- `data-rows` : `number` = `3` — `<textarea>` `rows` attribute.
- `data-removable` : `bool` = `true` — Set `"false"` to lock row against deletion.
- `data-readonly` : `bool` = `false` — Marks both key and value `readonly`.
- `data-key-readonly` | `data-readonly-key` : `bool` = `false` — Key `readonly` (strict key mode); value remains editable.
- `data-value-readonly` | `data-readonly-value` : `bool` = `false` — Value `readonly`; key remains editable.
- `disabled` : `bool` = `false` — Disables entire row (key, value, actions, removal).
- `data-key-disabled` | `data-disabled-key` : `bool` = `false` — Disables key input only.
- `data-value-disabled` | `data-disabled-value` : `bool` = `false` — Disables value field and sensitive buttons.
- `data-key-placeholder` | `data-placeholder-key` : `string` — Row key placeholder override.
- `data-value-placeholder` | `data-placeholder-value`, `data-placeholder` : `string` — Row value placeholder override.

## Icons (`<template data-fn="icons">` or global `<template id="z-icons">`)
Slots render empty by default (priority: local `<template data-fn="icons">` -> global `<template id="z-icons">` -> built-in defaults). Supply `<svg data-key="<key>">`:
- `plus` -> `add-button`
- `wand` -> `random-button`
- `eye` -> `toggle-button` (when masked)
- `eye-off` -> `toggle-button` (when visible)
- `trash-2` -> `remove-button`

## `cls` & `stl` Targets (`data-part="<target>"` : `"default-class"` — element / fallback chain)
- `host-inner` : `"z-kv"` — Outer wrapper `<div>` (default target for string `cls`/`stl`)
- `table` : `"z-table z-table-divider"` — `<table>`
- `header-row` : `""` — `<thead> <tr>`
- `header-key` : `""` — Key `<th>`
- `header-value` : `""` — Value `<th>`
- `header-actions` : `"z-table-shrink"` — Actions `<th>`
- `row` : `""` — `<tbody> <tr>`
- `data-key` : `""` — Key `<td>`
- `input` : `"z-input"` — Shared `<input>` fallback
- `textarea` : `"z-textarea"` — `<textarea>` fallback (falls back to `input`)
- `key-input` : `""` — Key `<input>` (falls back to `input`)
- `data-value` : `""` — Value `<td>`
- `value-wrapper` : `"z-kv-value-wrapper"` — Flex `<div>` wrapping `random-button` + value field
- `value-input` : `"z-input"` — Value `<input>` (falls back to `input`)
- `value-textarea` : `"z-textarea"` — Value `<textarea>` (falls back to `textarea` -> `input`)
- `data-actions` : `"z-table-shrink"` — Actions `<td>`
- `actions` : `"z-kv-actions"` — Flex `<div>` wrapping `toggle-button` + `remove-button`
- `button` : `"z-button z-button-default z-button-icon"` — Shared icon button fallback
- `random-button` : `""` — `wand` button (falls back to `button`)
- `toggle-button` : `""` — `eye`/`eye-off` button (falls back to `button`)
- `remove-button` : `""` — `trash-2` button (falls back to `button`)
- `add-row` : `""` — Bottom `<tr>`
- `add-cell` : `""` — `<td colspan="3">`
- `add-wrapper` : `"z-kv-add-wrapper"` — Flex `<div>` centering `add-button`
- `add-button` : `"z-button z-button-default"` — Bottom "Add" `<button>`

## Internationalization (`i18n`)
Priority: 1. Component `i18n` attr or `<script type="application/json" data-fn="config">`, 2. Global `<script id="z-i18n" type="application/json">` under `"z-kv"`, 3. Defaults (`{index}` is 1-based):
- `header-key`: `"Key"`
- `header-value`: `"Value"`
- `actions-label`: `"Actions"`
- `placeholder-key`: `"Enter key"`
- `placeholder-value`: `"Enter value"`
- `add-button-text`: `"Add"`
- `add-row-label`: `"Add row"`
- `remove-row-label`: `"Remove row {index}"`
- `toggle-visibility-label`: `"Toggle visibility for row {index}"`
- `generate-random-label`: `"Generate random value for row {index}"`
- `table-label`: `"Key-value pairs"`
- `key-label`: `"Key for row {index}"`
- `value-label`: `"Value for row {index}"`

## Reference Markup
```html
<!-- Global i18n & icons (optional) -->
<script id="z-i18n" type="application/json">{"z-kv": {"header-key": "Key"}}</script>
<template id="z-icons"><svg data-key="plus"></svg></template>

<!-- Component with child config, icons, and reactive data-source -->
<z-kv min="1" max="10" aria-label="Env Vars">
  <select data-fn="data-source" data-reactive hidden>
    <option data-key="API_SECRET" value="" data-sensitive></option>
    <option data-key="PAYLOAD" value="{}" data-textarea data-rows="4" data-key-readonly data-removable="false"></option>
  </select>
  <template data-fn="icons">
    <svg data-key="wand"></svg><svg data-key="eye"></svg><svg data-key="eye-off"></svg><svg data-key="trash-2"></svg>
  </template>
  <script type="application/json" data-fn="config">
    {"cls": {"table": "z-table"}, "stl": {"data-key": "width:30%"}, "i18n": {"add-button-text": "Add"}}
  </script>
</z-kv>