# Input Date

## Usage

The Input Date component is a web component built from scratch to allow users to easily select date and time. To get started, simply use the `<z-input-date>` markup in your HTML code.

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
  ></z-input-date>
</div>
```

## Capturing values

There are several ways to capture values from the `<z-input-date>` component. The simplest approach is to add a `name` attribute to the component. When you do this, a hidden input field with the specified name will be automatically generated, allowing you to easily capture the selected value on your server.

```html
<z-input-date name="date"></z-input-date>
```

To use `<z-input-date>` outside a `<form>` tag, pass the `form` attribute matching the target form's `id`. The component forwards `form` onto its rendered hidden `<input>` element.

```html
<form id="my-form" method="POST" action="/submit">
  <button type="submit">Submit</button>
</form>

<z-input-date name="date" form="my-form"></z-input-date>
```

## Prepopulating values

To prepopulate the Input Date component with an existing value, simply pass the `value` attribute with a `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM` format. To prepopulate with current date and time, just use the `today` attribute and it will automatically set the current date and time as the default value.

```html
<z-input-date today></z-input-date>
```

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
    value="2023-06-30T20:00"
    with-time
  ></z-input-date>
</div>

<div class="[h] mt" style="--h: calc(var(--z-global-font-size) * 2.5); --mt: 4">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
    today
    with-time
  ></z-input-date>
</div>
```

## Customize display format

To customize the display format, you can use the following parsing tokens and pass them to the `display-format` attribute.

| Input |     Example      |            Description            |
| :---: | :--------------: | :-------------------------------: |
|  YY   |        01        |          Two-digit year           |
| YYYY  |       2001       |          Four-digit year          |
|   M   |       1-12       |       Month, beginning at 1       |
|  MM   |      01-12       |          Month, 2-digits          |
|  MMM  |     Jan-Dec      |    The abbreviated month name     |
| MMMM  | January-December |        The full month name        |
|  ddd  |    Mon - Sun     |   The abbreviated weekday name    |
| DDDD  | Monday - Sunday  |       The full weekday name       |
|   D   |       1-31       |           Day of month            |
|  DD   |      01-31       |      Day of month, 2-digits       |
|   H   |       0-23       |               Hours               |
|  HH   |      00-23       |          Hours, 2-digits          |
|   h   |       1-12       |       Hours, 12-hour clock        |
|  hh   |      01-12       |  Hours, 12-hour clock, 2-digits   |
|   m   |       0-59       |              Minutes              |
|  mm   |      00-59       |         Minutes, 2-digits         |
|   A   |      AM PM       | Post or ante meridiem, upper-case |
|   a   |      am pm       | Post or ante meridiem, lower-case |
|  Do   |    1st - 31st    |     Day of Month with ordinal     |

```html
<z-input-date display-format="YYYY/MM/DD"></z-input-date>
```

## Size modifiers

There are several size modifiers available. Just add one of the following classes to the `cls` attribute to make the input smaller or larger.

| Class             | Description               |
| ----------------- | ------------------------- |
| `.z-form-xsmall` | Applies extra small size. |
| `.z-form-small`  | Applies small size.       |
| `.z-form-medium` | Applies medium size.      |
| `.z-form-large`  | Applies large size.       |

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2)">
  <z-input-date
    cls="z-input-fake z-form-xsmall justify-between"
    stl="dropdown: z-index\: 1020"
  ></z-input-date>
</div>

<div
  class="mt [h]"
  style="--mt: 4; --h: calc(var(--z-global-font-size) * 2.25)"
>
  <z-input-date
    cls="z-input-fake z-form-small justify-between"
    stl="dropdown: z-index\: 1020"
  ></z-input-date>
</div>

<div
  class="mt [h]"
  style="--mt: 4; --h: calc(var(--z-global-font-size) * 2.75)"
>
  <z-input-date
    cls="z-input-fake z-form-medium justify-between"
    stl="dropdown: z-index\: 1020"
  ></z-input-date>
</div>

<div class="mt [h]" style="--mt: 4; --h: calc(var(--z-global-font-size) * 3)">
  <z-input-date
    cls="z-input-fake z-form-large justify-between"
    stl="dropdown: z-index\: 1020"
  ></z-input-date>
</div>
```

## Disable input

To prevent user input, add the `disabled` attribute to the `<z-input-date>` element. This will disable the component, making it impossible for users to enter or modify its value.

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
    disabled
  ></z-input-date>
</div>
```

## Error state

To indicate an error state in the form, simply add the `.z-form-danger` class to the `cls` attribute. This will apply a "danger" state to the component, providing visual feedback to the user.

```html
<div class="space-y" style="--space-y: 2">
  <label
    class="z-form-label color display-block"
    style="--color: var(--z-danger-f)"
  >
    Date
  </label>
  <div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
    <z-input-date
      cls="z-input-fake z-form-danger justify-between"
      stl="dropdown: z-index\: 1020"
    ></z-input-date>
  </div>
  <p class="z-form-help color" style="--color: var(--z-danger-f)">
    This field is required.
  </p>
</div>
```

## Preventing layout shift

When loading Web Components, there may be a brief delay before the content is fully rendered. This can result in a flash of unstyled content or unprocessed templates. To mitigate this issue, consider setting a predefined height on the parent element to prevent layout shift and ensure a smooth user experience.

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date>...</z-input-date>
</div>
```

## Internationalization

The Input Date component supports internationalization through multiple methods with the following priority order (highest to lowest):

- **Component-level i18n** (via `i18n` attribute or script tag)
- **Global component-specific namespace** (via `<script id="z-i18n">`)
- **Default values**

Since this component uses Calendar and Input Time internally, you can provide i18n values for both components within a single configuration.

### Using the i18n attribute

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
    i18n="button-label: Pick a date; placeholder: Choose date; prev-month: Previous; next-month: Next"
  ></z-input-date>
</div>
```

### Using a configuration script

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
    lang="de-DE"
  >
    <script type="application/json" data-fn="config">
      {
        "i18n": {
          "button-label": "Datum auswählen",
          "dialog-label": "Datumsauswahl",
          "placeholder": "Datum wählen",
          "selected": "ausgewählt",
          "prev-month": "Vorheriger Monat",
          "next-month": "Nächster Monat"
        }
      }
    </script>
  </z-input-date>
</div>
```

### Using global i18n

Place this in your document `<head>` or before any input-date components:

```html
<script id="z-i18n" type="application/json">
  {
    "z-input-date": {
      "button-label": "Select date",
      "dialog-label": "Date picker",
      "placeholder": "Select a date",
      "placeholder-with-time": "Select a date and time",
      "selected": "selected",
      "prev-month": "Previous month",
      "next-month": "Next month",
      "prev-year": "Previous year",
      "next-year": "Next year",
      "select-month": "Select month",
      "select-year": "Select year"
    }
  }
</script>
```

### Available i18n options

**Input Date specific:**

| Key                     | Default                | Description                                      |
| ----------------------- | ---------------------- | ------------------------------------------------ |
| `button-label`          | Select date            | Aria-label for the date picker button            |
| `dialog-label`          | Date picker            | Aria-label for the dropdown dialog               |
| `selected`              | selected               | Text added to button label when date is selected |
| `placeholder`           | Select a date          | Placeholder text when no date is selected        |
| `placeholder-with-time` | Select a date and time | Placeholder text when with-time is enabled       |

**Calendar specific (inherited):**

| Key            | Default        | Description                                         |
| -------------- | -------------- | --------------------------------------------------- |
| `prev-month`   | Previous month | Aria-label for the previous month navigation button |
| `next-month`   | Next month     | Aria-label for the next month navigation button     |
| `prev-year`    | Previous year  | Aria-label for the previous year navigation button  |
| `next-year`    | Next year      | Aria-label for the next year navigation button      |
| `select-month` | Select month   | Aria-label for the month dropdown selector          |
| `select-year`  | Select year    | Aria-label for the year input field                 |

**Input Time specific (when `with-time` is enabled):**

| Key                  | Default | Description                        |
| -------------------- | ------- | ---------------------------------- |
| `am`                 | AM      | Text for AM period                 |
| `pm`                 | PM      | Text for PM period                 |
| `hour-label`         | Hour    | Aria-label for hour input          |
| `minute-label`       | Minute  | Aria-label for minute input        |
| `meridiem-label`     | AM/PM   | Aria-label for AM/PM toggle button |
| `time-label`         | Time    | Aria-label for time input group    |
| `hour-placeholder`   | HH      | Placeholder for hour input         |
| `minute-placeholder` | MM      | Placeholder for minute input       |

## Custom classes

The Input Date component supports custom CSS classes through the `cls` attribute. This allows you to style specific elements within the date picker without modifying the component's internal structure.

### Using simple string format

Apply a class to the default element (button):

```html
<z-input-date cls="my-custom-button"></z-input-date>
```

### Using JSON object format

Target specific elements within the input date:

```html
<z-input-date
  cls='{
    "container": "date-picker-wrapper",
    "button": "z-input z-form-large",
    "button-text": "date-display-text",
    "icon": "calendar-icon",
    "dropdown": "date-dropdown",
    "calendar": "calendar-component",
    "time-wrapper": "time-section",
    "time": "time-input"
  }'
></z-input-date>
```

### Using configuration script

```html
<z-input-date>
  <script type="application/json" data-fn="config">
    {
      "cls": {
        "button": "z-input z-form-medium",
        "dropdown": "z-datepicker-dropdown",
        "calendar": "custom-calendar"
      }
    }
  </script>
</z-input-date>
```

### Available cls targets

| Target         | Description                                              |
| -------------- | -------------------------------------------------------- |
| `container`    | The main wrapper container for the entire component      |
| `button`       | The clickable button that opens the date picker          |
| `button-text`  | The text span inside the button showing selected date    |
| `icon`         | The icon element inside the button                       |
| `dropdown`     | The dropdown container holding calendar and time inputs  |
| `calendar`     | The calendar component within the dropdown               |
| `time-wrapper` | The wrapper for time input (when `with-time` is enabled) |
| `time`         | The time input component (when `with-time` is enabled)   |

## Custom inline styles

The Input Date component supports custom inline styles through the `stl` attribute. This allows you to apply specific CSS styles to individual elements within the date picker.

### Using simple string format

Apply styles to the default element (button):

```html
<z-input-date stl="width\: 300px; padding\: 12px;"></z-input-date>
```

### Using JSON object format

```html
<z-input-date
  stl='{
    "container": "position: relative;",
    "button": "background: #f8f9fa; border: 1px solid #dee2e6; padding: 0.5rem 1rem;",
    "button-text": "color: #495057; font-weight: 500;",
    "icon": "margin-left: auto;",
    "dropdown": "min-width: 320px; padding: 1rem;"
  }'
></z-input-date>
```

Target specific elements with custom styles:

### Using configuration script

```html
<z-input-date>
  <script type="application/json" data-fn="config">
    {
      "stl": {
        "button": "min-width: 250px;",
        "dropdown": "box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
      }
    }
  </script>
</z-input-date>
```

### Available stl targets

The `stl` attribute supports the same targets as the `cls` attribute. See the [Available cls targets](#available-cls-targets) table above for a complete list of targetable elements.

## Custom icons

The Input Date component allows you to customize icons locally via `<template data-fn="icons">` or globally via `<template id="z-icons">` (priority: local `<template data-fn="icons">` -> global `<template id="z-icons">` -> built-in defaults):

```html
<div class="[h]" style="--h: calc(var(--z-global-font-size) * 2.5)">
  <z-input-date
    cls="z-input-fake justify-between"
    stl="dropdown: z-index\: 1020"
  >
    <template data-fn="icons">
      <svg
        data-key="calendar"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 16 16"
        fill="currentColor"
        width="16"
        height="16"
      >
        <path
          fill-rule="evenodd"
          d="M4 1.75a.75.75 0 0 1 1.5 0V3h5V1.75a.75.75 0 0 1 1.5 0V3a2 2 0 0 1 2 2v7a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2V1.75ZM4.5 6a1 1 0 0 0-1 1v4.5a1 1 0 0 0 1 1h7a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1h-7Z"
          clip-rule="evenodd"
        />
      </svg>
    </template>
  </z-input-date>
</div>
```

### Using global icons

Define `<template id="z-icons">` once in your document to share the icon across all `<z-input-date>` instances:

```html
<template id="z-icons">
  <svg data-key="calendar" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" width="16" height="16">
    <path d="..." />
  </svg>
</template>
```

### Available icon keys

| Key             | Description                                 |
| --------------- | ------------------------------------------- |
| `calendar`      | Calendar icon displayed in the button       |
| `chevron-left`  | Left navigation arrow icon in the calendar  |
| `chevron-right` | Right navigation arrow icon in the calendar |

## Attributes

The following attributes are available for this component:

| Name                     | Type    | Default                                               | Description                                                                                                           |
| ------------------------ | ------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `today`                  | Boolean | false                                                 | Automatically sets today as the initial selected date.                                                                |
| `jumpable`               | Boolean | false                                                 | Enables month dropdown and year input for quick date navigation in the calendar.                                      |
| `starts-with`            | Number  | 0 (Sunday)                                            | Sets the starting day of the week. 0 for Sunday, 1 for Monday.                                                        |
| `disabled-dates`         | String  |                                                       | Comma-separated list of dates to disable. Dates must be in format YYYY-MM-DD.                                         |
| `marked-dates`           | String  |                                                       | Comma-separated list of dates to mark with indicator. Dates must be in format YYYY-MM-DD.                             |
| `view-date`              | String  | Current date                                          | Sets the initial view date of the calendar. Must be in format YYYY-MM-DD.                                             |
| `min`                    | String  |                                                       | Sets the minimum selectable date (inclusive). Must be in format YYYY-MM-DD.                                           |
| `max`                    | String  |                                                       | Sets the maximum selectable date (exclusive). Must be in format YYYY-MM-DD.                                           |
| `weekday-format`         | String  | short                                                 | Format for weekday labels: `long`, `short`, or `narrow`.                                                              |
| `lang`                   | String  | en-us                                                 | Locale string for date formatting (e.g., "en-US", "fr-FR", "de-DE").                                                  |
| `display-format`         | String  | MMMM DD, YYYY                                         | Display format for the selected date. See [Customize display format](#customize-display-format) for available tokens. |
| `with-time`              | Boolean | false                                                 | Enables time selection alongside date selection.                                                                      |
| `clock`                  | String  | 12h                                                   | Clock format for time input: `12h` or `24h`. Only used when `with-time` is enabled.                                   |
| `require-time`           | Boolean | false                                                 | Makes time input required when `with-time` is enabled.                                                                |
| `name`                   | String  |                                                       | Name attribute for the hidden input field, enabling form submission.                                                  |
| `form`                   | String  |                                                       | Associates the hidden input field with an external `<form>` by its `id`, allowing the component to be used outside a `<form>` tag. |
| `disabled`               | Boolean | false                                                 | Disables the entire component, preventing user interaction.                                                           |
| `required`               | Boolean | false                                                 | Marks the input as required for form validation.                                                                      |
| `placeholder`            | String  |                                                       | Custom placeholder text. Overrides default i18n placeholder.                                                          |
| `value`                  | String  |                                                       | Pre-populated value in YYYY-MM-DD or YYYY-MM-DDTHH:MM format.                                                         |
| `cls`                    | String  |                                                       | Custom CSS classes. Can be a simple string or JSON object for targeting specific elements.                            |
| `stl`                    | String  |                                                       | Custom inline styles. Can be a simple string or JSON object for targeting specific elements.                          |
| `i18n`                   | String  |                                                       | Internationalization strings as JSON object or via configuration script.                                              |
| `force-prevent-rerender` | Boolean | false                                                 | Prevents component rerendering (useful for HTMX or SPA scenarios).                                                    |

## Events

The Input Date component triggers the following event:

| Name                   | Description                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `z-input-date:change` | Fired when the date or time value changes. Event detail contains `{value: string}`. |