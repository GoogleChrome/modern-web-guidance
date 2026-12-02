project_path: /docs/modern-web-guidance/_project.yaml
book_path: /docs/modern-web-guidance/_book.yaml
description: "Build an accessible switch with the native HTML switch attribute, falling back to a styled checkbox when not supported."
author: Chrome DevRel
refresh_date: 2026-11-13

<link rel="stylesheet" href="/docs/modern-web-guidance/landing.css">

{% import "/_macros.html" as macros %}

# Build Accessible Switch Controls

<div class="guidance-chips">
  <span class="guidance-chips-label">Web features:</span>
  <a class="guidance-chip" href="https://webstatus.dev/features/switch-control">&lt;input type=&quot;checkbox&quot; switch&gt;</a>
  <a class="guidance-chip" href="https://webstatus.dev/features/accent-color">accent-color</a>
</div>

{% include "/docs/modern-web-guidance/_guide-promo.html" %}

Use the HTML `switch` attribute on `<input type="checkbox" switch>` with an associated `<label>` to build a binary on/off toggle that preserves native form submission, keyboard navigation, and screen reader semantics (see [Styling Checkboxes](/docs/modern-web-guidance/guides/ui-components/checkbox) and [Forms](/docs/modern-web-guidance/guides/forms/forms)).

## Markup

Add the boolean `switch` attribute to a standard checkbox input:

```html
<label>
  Enable notifications
  <input id="notifications" type="checkbox" switch>
</label>
```

- The label can wrap the input or be associated with `for`/`id`. All styling targets the input, so it doesn't depend on the label structure.
- When checked, the input submits its standard checkbox value. In JavaScript, listen for `change` (or `input`) events and read `.checked` rather than `.value`.

## Styling

Customize the control's highlight color using `accent-color` (see [Brand-Consistent Forms](/docs/modern-web-guidance/guides/forms/brand-consistent-forms)) and ensure visible focus styling with a contrast ratio of at least 3:1 against adjacent colors (WCAG 1.4.11 Non-text Contrast):

```css
input[type="checkbox"][switch] {
  accent-color: var(--accent-color, #1769e0);
  margin: 0;
  cursor: pointer;
}

input[type="checkbox"][switch]:focus-visible {
  outline: 3px solid var(--focus-color, #d35400);
  outline-offset: 4px;
}
```

## Fallback strategies

### Fallbacks & browser support for switch-control

{{ macros.BaselineStatus('switch-control') }}

If your Baseline target does not support `<input type="checkbox" switch>`, load `input-switch-polyfill` only when `'switch' in HTMLInputElement.prototype` is `false`. Do not load the polyfill unconditionally. The polyfill enhances checkboxes with the `switch` attribute by setting `role="switch"`, applying switch styling (`appearance: none`), syncing computed `accent-color`, and providing pointer drag support.

Use the package-loading approach appropriate to your project. The example below assumes your setup can resolve module specifiers:

```javascript
if (!('switch' in HTMLInputElement.prototype)) {
  import('input-switch-polyfill');
}
```

### Fallbacks & browser support for accent-color

{{ macros.BaselineStatus('accent-color') }}

The `accent-color` property is progressive enhancement.
Browsers that do not support this property will ignore it and use their default UI colors.

<footer class="guidance-source nocontent" data-nosnippet>
  Source: <a href="https://github.com/GoogleChrome/modern-web-guidance-src/blob/main/guides/forms/switch/guide.md">switch guide on GitHub</a>
</footer>
