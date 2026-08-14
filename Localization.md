# Localization

## Policy

The interface is Portuguese-first (`pt-BR`). English (`en`) is the planned second locale and should be complete by v1.0 when the catalog remains reasonably small. Code and project documentation remain English.

## Implementation rules

- All user-visible text uses stable semantic translation keys from the first vertical slice.
- Do not assemble sentences from translated fragments.
- Use locale-aware date, time, number, byte-size, and plural formatting.
- CUPS raw reasons map to application reason codes, then to localized copy.
- Unknown CUPS text is sanitized and presented as diagnostic detail, not used as a translation key.
- Templates receive translated/presentation-ready values through a shared translator/view layer.
- `pt-BR` is the fallback while a key is missing during development; CI reports missing or orphaned keys.

## Terminology

Maintain a short glossary for queue, printer, print job, pending, processing, completed, canceled, failed, copies, page range, paper size, media type, source/tray, quality, color, duplex, fit, and borderless. Prefer terms familiar to non-technical users over literal CUPS terminology.

## Accessibility and layout

Test longer English labels and messages without relying on fixed widths. Language selection, if shown in v1.0, must be keyboard-accessible and persist without requiring an account.

