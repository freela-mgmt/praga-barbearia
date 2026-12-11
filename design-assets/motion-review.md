# Motion review — reference engineering / Emil standards

| Before | After | Why |
|---|---|---|
| Gallery grid inherited tall portrait intrinsic size | Absolute first visual fills two bounded grid rows | Preserve Porem mosaic geometry; avoid stretched empty cells |
| Mobile services/team stacked vertically | Native80vw horizontal snap rails | Match measured responsive structure; keep finger tracking native |
| Generic700ms menu container scale |500ms overlay fade; immediate keyboard focus | Match observed overlay, remove unsupported scale |
| Hover transforms on any pointer | Fine-pointer media gate and reduced-motion opt-out | Avoid sticky touch-hover and respect access |
| Press actions had color only |160ms scale.97 feedback | Emil standard in the reference gap; action never delayed |
| Initial fourth poster showed shoes | Business-work frame at76seconds | Context is haircut work, not incidental intro |

## Verdict

Core movements reviewed in direct browser runs: header morph is reversible through CSS;78/84second rails pause explicitly and on touch/hover; reduced-motion removes both loops; section reveal occurs once; all media playback is visitor-initiated. FAQ state/focus remains usable without motion. Five distinct videos verified with native controls and no browser media error.

Source-owned exceptions: long max-width/header transitions animate layout, kept because the user requested this source experience. No global rAF scene or extra3D was added. Menu per-item stagger and footer column reveal are not claimed as exact replicas; keyboard immediacy/static reading are documented accessibility adaptations.

Build/export and these browser inspections are not automated suites. Tests, lint, coverage and Storybook remain disabled.
