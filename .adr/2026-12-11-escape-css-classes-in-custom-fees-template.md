# Escape CSS classes in the custom fees template

- Date: 2026-12-11
- Status: Accepted

## Context
The template `view/frontend/templates/checkout/sidebar/totals/custom_fees.phtml` printed the result of `$css(...)` inside `class` attributes with `/* @noEscape */`. The CSS scope passed to `$css()` includes the custom fee code, which comes from admin configuration of `JosephLeedy_CustomFees`; that code is only validated in the browser, not on the server. Output safety therefore relied entirely on the internal sanitizing of `Loki\CssUtils\Util\CssClass`.

## Decision
Wrap every `$css(...)` call in the template with `$escaper->escapeHtml(...)`, matching the core Loki Checkout totals template and the Loki template conventions. This adds defense in depth without changing the rendered markup for valid class names. The template version was raised from `1.0.0` to `1.0.1`.

## Consequences
- Backward compatibility: none broken; rendered class names are identical for valid fee codes.
- Templates and layout: `view/frontend/templates/checkout/sidebar/totals/custom_fees.phtml` changed (`@version 1.0.1`).
- Behavior: no visible change.

## Upgrade notes
Themes overriding `LokiCheckout_JosephLeedyCustomFees::checkout/sidebar/totals/custom_fees.phtml` should apply the same escaping to `$css(...)` output.
