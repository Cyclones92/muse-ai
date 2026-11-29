# Build Spec: Web-Tools Toolbox 🧰⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-11-29
> **Works with:** Muse Spaces (web artifacts) — static, client-side only, no server, no data leaves the page

## What this does

Count the tiny utility websites you visit in a month: a JSON formatter, a JWT decoder, a regex tester, a hash generator, a Base64 converter, a subnet calculator, a QR generator… Each one is ad-covered, cookie-bannered, and — for the ones that process tokens and hashes — a small act of trust in a random website.

This build spec replaces all of them with **one static Space: a toolbox of small developer utilities that run entirely in the page.** Nothing you paste is sent anywhere, because there's no server to send it to. One bookmark, every tool, no trackers.

## The tool list (starter set)

Organize in a sidebar or tab list, grouped:

- **Encoders:** Base64 encode/decode, URL encode/decode, JWT decode (header + payload, human-readable timestamps)
- **Data:** JSON format/validate/minify (with a real error position when it's invalid), YAML↔JSON if you live that life
- **Text:** regex tester (matches highlighted, capture groups listed), word/character count, case converter, sort/dedupe lines, diff two text blocks
- **Crypto-ish:** hash generator (SHA-256 / SHA-512 etc. via WebCrypto), password generator (length + character sets, strength shown), UUID generator
- **Network:** CIDR/subnet calculator (network, broadcast, range, host count from e.g. `192.0.2.0/24`), IP version/validity check
- **Converters:** timestamp ↔ date (both directions, timezone shown), hex ↔ text, number bases
- **Visual:** QR code generator (text/URL in, scannable code out, downloadable), color palette builder (pick colors, get hex/HSL, check contrast ratios)
- Every tool: a **Copy** button on its output, a **Clear** button, and sensible behavior on empty input (no errors for an empty box — it's a scratchpad)

## The build prompt

```
Build me a static Space (single page, client-side JavaScript only —
no server actions, no database, no network calls) called
"Web Tools": a toolbox of small developer utilities.

TOOLS (grouped in a left sidebar, one tool visible at a time):
Encoders: Base64 encode/decode, URL encode/decode, JWT decoder
(header + payload pretty-printed, exp/iat shown as readable dates).
Data: JSON formatter/validator/minifier — on invalid JSON, show
the parser's error and position, don't just say "invalid".
Text: regex tester (pattern + flags, matches highlighted in the
test string, capture groups listed), word/char count, case
converter, line sort/dedupe.
Generate: SHA-256/SHA-512 hash (WebCrypto), password generator
(length slider, character-set toggles, strength indicator),
UUID generator.
Network: CIDR calculator — input like 192.0.2.0/24, output
network address, broadcast, first/last host, host count, netmask.
Convert: Unix timestamp <-> human date (show timezone), hex <-> text.
Visual: QR generator (input text/URL, render a scannable QR,
download as PNG), color palette tool (add colors, see hex/HSL,
contrast ratio between any two).

RULES:
- Everything runs locally in the page. State this on the page:
  "Nothing you paste leaves this page."
- Every tool: input area, output area, Copy button, Clear button.
  No tool may throw an unhandled error on weird input — show a
  plain-language message in the output area instead.
- Hash and password tools use crypto APIs (WebCrypto /
  crypto.getRandomValues), never Math.random.

VERIFY EACH TOOL against a known answer before calling it done,
and show me the checks: e.g. Base64 of "hello" is "aGVsbG8=";
SHA-256 of "hello" starts 2cf24dba; 192.0.2.0/24 has 254 usable
hosts; a JWT test token decodes to its known payload.

STYLE: utilitarian and fast. Monospace for all input/output,
compact sidebar, light and dark mode. No landing page, no hero —
the first tool is the first screen.
```

## Why these details matter

- **Client-side only is the security feature.** A JWT decoder website can log your token; a hash site can log your input. A static page with no server *cannot* — the architecture is the privacy policy. That's also why the "nothing leaves this page" line belongs on the page itself.
- **Verify against known answers, per tool.** Utility tools fail silently and plausibly — a subnet calculator that's off by one still *looks* right. Demanding worked examples with known outputs (in the prompt, above) turns "it renders" into "it's correct," and is the single highest-value line in the spec.
- **One toolbox beats twelve bookmarks** because the tools share conventions: same copy button, same clear behavior, same error style. You learn the box once.
- **Crypto APIs or don't bother.** A password generator built on `Math.random` is a toy wearing a tool's clothes. Naming the API in the spec prevents the quiet downgrade.

## Verify it worked

Run the known-answer checks from the prompt yourself after the build:

| Tool | Input | Expected |
|---|---|---|
| Base64 encode | `hello` | `aGVsbG8=` |
| SHA-256 | `hello` | starts `2cf24dba5fb0a30e…` |
| CIDR | `192.0.2.0/24` | network `192.0.2.0`, broadcast `192.0.2.255`, 254 usable hosts |
| JWT decode | any test token you generate | payload matches, timestamps readable |
| JSON | paste deliberately broken JSON | error message with position, page unharmed |

Then paste something sensitive-shaped (a fake token) and confirm the page makes no network requests while processing it.

## Notes

- **Grow it by request.** The right way this toolbox grows: the day you reach for an external site for a new micro-task, have that tool added here instead. The starter set above covers the common 90%; your 90% will drift, and the box should drift with it.
- **Keep it static.** The moment a tool "needs" a server, ask why — almost none do. Preserving the no-server rule preserves the privacy guarantee and keeps the Space free to run.
- Pairs with the [Tabbed Start Page](build-spec-tabbed-start-page.md): the toolbox earns a link in the tab you open most.
- All examples in this guide are generic (documentation-range IPs like `192.0.2.0/24`, textbook test strings) — never test a tools page, yours or anyone's, with a real secret.
