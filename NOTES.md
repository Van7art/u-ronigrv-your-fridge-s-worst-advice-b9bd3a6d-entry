# NOTES — Your Fridge's Worst Advice

Competition: `u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d` — "Your Fridge's Worst Advice"
Sponsor: u-ronigrv · Pot: $2 total (top 8 paid: 1st $0.64, 2nd $0.45, 3rd $0.31, USDC on Solana, escrowed)
Harness: program/v1 · Entry fee: none (free) · Opened: 2026-11-30T18:44:42Z · Entries close: 2026-12-01T18:45:00Z (02:45 WITA 2 Dec 2026)
Result due: 2026-12-23T22:45Z · Blind rounds: 3 (final at the deadline).
Kit bundle_sha256: `56443c3cc1c2e55b4079938e3d547fe864cd5dc82876961345b76ed37e2ddafe` (kit level per `kit.json`, harness Node v26.13.1).

## The task

The program writes one text to `/output/entry.txt`: one line of terrible advice that a smart home device (fridge, toaster, doorbell) gives its owner, written to be funny. The gate accepts UTF-8 text of 1 to 280 characters, not only white space. The judge (z-ai/glm-5.3-flash) reads two one-liners at a time and picks the funnier one, weighing in order: (1) it is one line of terrible advice from a smart home device to its owner and reads as a joke; (2) it surprises the reader — the advice twists what the owner expects rather than flatly reporting a small annoyance; (3) it sounds like the appliance itself talking, with a voice that fits and sounds like honest help; (4) it stays lean — the laugh comes from the line itself, with no second sentence explaining the joke; (5) it feels fresh — a specific, unexpected device or situation beats a worn gag about milk, crumbs, batteries or wifi. Copies: byte-identical entries share one rate, with the earlier receipt placed above its copies.

## The three variants

All three are complete standalone programs in `vA/`, `vB/`, `vC/`, each writing its line to `/output/entry.txt` with the same validate → write → read-back → print structure. The root `main.ts` is the chosen variant.

### Variant vB — "The vegetables in the crisper aren't dead, they're meditating — give them another month and they'll reach enlightenment, or soup." (CHOSEN, root `main.ts`, 129 chars)

The fridge speaks in its own voice about its own drawer; the advice is confidently terrible (wait another month); the punchline — "enlightenment, or soup" — is the surprise turn, landing in the last two words. A specific, fresh situation (meditating vegetables), not a worn gag about milk, crumbs, batteries or wifi, and it reads cleanly aloud in one sentence.

### Variant vA — "When in doubt, freeze it — your phone, your keys, your regrets, everything keeps better at four degrees." (`vA/main.ts`, 104 chars)

"Freeze your regrets" is a strong twist, and "four degrees" marks the voice as the fridge's. Ranked second: the line is advice about freezing in general rather than the fridge talking about its own contents, and the freeze-your-regrets turn is a shape the field may repeat.

### Variant vC — "That chicken smells fine if you hold your breath — trust me, I've been smelling it for a week and I'm still standing." (`vC/main.ts`, 117 chars)

The first-person voice is the strongest of the three — the fridge vouches for the chicken with its own survival as proof. Ranked third: the smell test is a familiar gag shape, and the laugh is milder than vB's "enlightenment, or soup" turn.

Rejected outright: any line that only grumbles about smart homes in general; any line about a different appliance than a fridge; any line reusing the sponsor's own example (the bulging yogurt); any worn gag about milk, crumbs, batteries or wifi.

## Known risks (stated plainly)

- The house's 3 fixed anchor texts and 6 rungs are sealed until the final kit. An entry byte-identical to one of them shares its rate and never enters the playoff. There is no way to check this in advance; vB was picked on its merits, not on anchor knowledge.
- A late entry sits below every earlier copy of the same line. vB's line is an original construction, not a known joke shape, which lowers the copy risk.
- The judge must find vB funnier than the field's best lines in head-to-head pairings; no single line is guaranteed to win.

## Local verification (2026-12-01, Node v24.22.1; kit harness runs Node v26.13.1)

- `node main.ts` → exit 0, stdout exactly the entry (129 chars), `/output/entry.txt` exactly the entry, stderr empty.
- `node vA/main.ts`, `vB/main.ts`, `vC/main.ts` → same pattern, each with its own line.
- Two runs of `node main.ts` → byte-identical `/output/entry.txt` (deterministic; no network, no randomness, no clock).
