## Overview

0build includes a suite of Light DOM Web Components (`<z-calendar>`, `<z-chart>`, `<z-icon>`, `<z-input-date>`, `<z-input-pin>`, `<z-input-range>`, `<z-input-tag>`, `<z-input-time>`, `<z-kv>`, `<z-lsh>`, `<z-rte>`, and `<z-select>`) that share consistent conventions for form submission, custom icons, localization, styling, and layout shift prevention.

## Form integration

### Capturing values

Form-associated Web Components (`<z-calendar>`, `<z-input-date>`, `<z-input-pin>`, `<z-input-range>`, `<z-input-tag>`, `<z-input-time>`, `<z-rte>`, and `<z-select>`) automatically generate and sync hidden `<input type="hidden">` field(s) when you provide a `name` attribute:

```html
<z-input-date name="date"></z-input-date>
```

For multi-value inputs—such as `<z-input-tag>`, `<z-select multiple>`, and `<z-input-range multiple>`—hidden inputs are generated with `[]` appended to the name (for example, `name="tags[]"`).

The `<z-kv>` component works directly in the Light DOM by binding each row's key (`data-key`) to that row's `<input>` or `<textarea>` `name` attribute rather than using a separate hidden input.

### Using components outside a form

The `<z-calendar>`, `<z-input-date>`, `<z-input-pin>`, `<z-input-range>`, `<z-input-tag>`, `<z-input-time>`, `<z-rte>`, and `<z-select>` components support the `form` attribute. Pass the `id` of an external `<form>` element to `form`, and the component forwards `form="<id>"` onto its rendered hidden `<input type="hidden">` element(s) so you can place the component anywhere on the page and still include its value on submission:

```html
<form id="my-form" method="POST" action="/submit">
  <button type="submit">Submit</button>
</form>

<z-input-date name="date" form="my-form"></z-input-date>
```

## Custom icons

Components with internal icon slots (`<z-calendar>`, `<z-input-date>`, `<z-kv>`, `<z-rte>`, and `<z-select>`) resolve SVG icons in the following priority order (highest to lowest):

1. **Component-level icons** via `<template data-fn="icons">` inside the component
2. **Global icons** via `<template id="z-icons">`
3. **Built-in defaults**

### Component-level icons

Place a `<template data-fn="icons">` element inside a component with `<svg data-key="...">` elements matching the icon keys listed on that component's documentation page:

```html
<z-input-date>
  <template data-fn="icons">
    <svg data-key="calendar" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" width="16" height="16">
      <path d="..." />
    </svg>
  </template>
</z-input-date>
```

### Global icons

Define a single `<template id="z-icons">` element once in your document (for example in `<head>` or before your components) to supply custom SVG icons globally across every icon-capable Web Component on the page:

```html
<template id="z-icons">
  <svg data-key="calendar" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" width="16" height="16">
    <path d="..." />
  </svg>
  <svg data-key="bold" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" width="16" height="16">
    <path d="..." />
  </svg>
  <svg data-key="plus" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" width="16" height="16">
    <path d="..." />
  </svg>
</template>
```

Any icon key not overridden locally via `<template data-fn="icons">` falls back to `<template id="z-icons">`, and then to the component's built-in default.

## Internationalization

Localizable Web Components resolve translations in the following priority order (highest to lowest):

1. **Component-level `i18n`** (via the `i18n` attribute or `<script type="application/json" data-fn="config">`)
2. **Global component-specific namespace** (via `<script id="z-i18n" type="application/json">`)
3. **Default values**

### Using the i18n attribute

Pass a JSON object directly to the `i18n` attribute:

```html
<z-calendar i18n='{"prev-month": "Previous Month", "next-month": "Next Month"}'></z-calendar>
```

### Using a configuration script

Provide `i18n` keys inside a `<script type="application/json" data-fn="config">` child element:

```html
<z-calendar>
  <script type="application/json" data-fn="config">
    {
      "i18n": {
        "prev-month": "Previous Month",
        "next-month": "Next Month"
      }
    }
  </script>
</z-calendar>
```

### Using global i18n

Place a `<script id="z-i18n" type="application/json">` tag in your document `<head>` or before your components, keyed by component tag name (such as `"z-calendar"` or `"z-rte"`):

```html
<script id="z-i18n" type="application/json">
  {
    "z-calendar": {
      "prev-month": "Previous Month",
      "next-month": "Next Month"
    }
  }
</script>
```

## Custom classes

Every styled Web Component exposes internal parts through the `cls` attribute or a `<script type="application/json" data-fn="config">` block, and adds matching `data-part="<target>"` attributes in the DOM. Check each component's documentation page for its default target and full list of `cls` targets.

### Simple string format

Pass a plain class string to target the component's default element (such as `host-inner`, `button`, `container`, `editor`, or `svg`):

```html
<z-calendar cls="my-calendar-wrapper"></z-calendar>
```

### JSON object format

Pass a JSON object mapping part names to class strings to style multiple internal elements:

```html
<z-calendar
  cls='{
    "host-inner": "my-calendar",
    "header": "calendar-header",
    "day-button": "day-button"
  }'
></z-calendar>
```

### Configuration script

Set `cls` inside a `<script type="application/json" data-fn="config">` child element:

```html
<z-calendar>
  <script type="application/json" data-fn="config">
    {
      "cls": {
        "host-inner": "custom-calendar",
        "header": "custom-header",
        "day-button": "custom-day"
      }
    }
  </script>
</z-calendar>
```

## Custom inline styles

The `stl` attribute supports the exact same part targets as `cls` and follows the same configuration formats.

### Simple string format

Escape semicolons or colons as needed in string attributes—colons inside CSS declarations are escaped with a backslash (`\:`):

```html
<z-calendar stl="padding\: 1rem;"></z-calendar>
```

### JSON object format

Target multiple parts with standard CSS declaration strings:

```html
<z-calendar
  stl='{
    "host-inner": "padding: 1rem; background: #ffffff;",
    "header": "margin-bottom: 1rem;"
  }'
></z-calendar>
```

### Configuration script

```html
<z-calendar>
  <script type="application/json" data-fn="config">
    {
      "stl": {
        "host-inner": "background: #fafafa;",
        "header": "padding: 1rem;"
      }
    }
  </script>
</z-calendar>
```

## Preventing layout shift

When loading Web Components, a brief delay before the custom element upgrades can cause a flash of unstyled content or layout shift. Reserve space on a wrapper element using `[h]` or `[min-h]` utilities:

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date></z-input-date>
</div>
```

For elements whose height grows with content (such as `<z-input-tag>`, `<z-kv>`, or `<z-rte>`), use `[min-h]` instead of a fixed height:

```html
<div class="[min-h]" style="--min-h: 7.5rem">
  <z-rte name="content"></z-rte>
</div>
```

If you pre-render the component's internal `[data-host-inner]` markup on the server (or inject HTML with HTMX/SPA hydration), add `force-prevent-rerender` so the component preserves the rendered DOM instead of regenerating it on connect.

## Common attributes

| Attribute                | Type    | Default | Description                                                                                  |
| ------------------------ | ------- | ------- | -------------------------------------------------------------------------------------------- |
| `name`                   | String  | `""`    | Name attribute forwarded to generated hidden `<input type="hidden">` field(s).               |
| `form`                   | String  | `""`    | Associates generated hidden input(s) with an external `<form>` by `id`.                      |
| `cls`                    | String  | `""`    | Custom CSS classes as a simple string (targeting the default part) or JSON object.           |
| `stl`                    | String  | `""`    | Custom inline styles as a simple string (targeting the default part) or JSON object.         |
| `i18n`                   | String  | `""`    | Internationalization strings as a JSON object or via `<script data-fn="config">`.            |
| `force-prevent-rerender` | Boolean | `false` | Prevents component rerendering after initial render (useful for SSR, HTMX, or SPA hydration). |
