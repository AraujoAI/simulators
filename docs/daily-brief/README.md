# AI Daily Brief — header color fix

## Symptom
Starting with the **Tuesday, June 2, 2026** edition, the header banner lost
its weekday color and rendered "transparent" — the white title text sits on
no background, so it's effectively invisible.

## Root cause
This is **not** a Gmail rendering problem (the same inbox renders the older
editions fine). The generated **HTML source changed**.

Comparing a working edition (Mon June 1) with a broken one (Tue June 2):

| Surface | Working (≤ Jun 1) | Broken (≥ Jun 2) |
|---|---|---|
| Page wrapper | `background:#f6f6f6` | *(none)* |
| White card | `background:#ffffff` | *(none)* |
| **Header cell** | **`background:<weekday>`** + `color:#ffffff` | **`color:#ffffff` only** |
| Accent rule / divider | `background:<weekday>` | *(none)* |

The new template still **picks the right weekday color** and applies it to
text and the left borders — but it dropped every `background` *fill*. The
header cell keeps `color:#ffffff` (white text) with nothing painted behind
it, which is the "transparent" banner.

## The fix
Repaint every filled surface and make it survive email-client sanitizers by
using **both**:

1. the legacy `bgcolor="..."` HTML attribute (honored by virtually all mail
   clients, never stripped), and
2. an inline **`background-color:...`** declaration — *not* the `background`
   shorthand, which sanitizers strip first.

```html
<!-- header banner -->
<td bgcolor="#1ec8a4" style="background-color:#1ec8a4;padding:28px 32px;color:#ffffff"> ... </td>
```

See [`brief-template.html`](./brief-template.html) for the full corrected
scaffold with `{{PLACEHOLDERS}}`.

## Weekday color map
Recovered from past editions:

| Day | Color | Hex |
|---|---|---|
| Monday | coral | `#fa5a41` |
| Tuesday | sky blue | `#1eb0dc` |
| Wednesday | lime green | `#88ce36` |
| Thursday | purple | `#806ed2` |
| Friday | amber | `#ffaf1a` |
| Saturday | teal | `#1ec8a4` |
| Sunday | navy | `#074e92` |

## To make the fix stick
Update the **scheduled task's instructions** so it builds the email from this
template (keep the `bgcolor` attributes). The regression happened because the
template the task generates from quietly changed; pinning it to this file
keeps the header colored from now on.
