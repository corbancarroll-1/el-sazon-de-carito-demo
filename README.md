# El Sazón de Carito: demo website

Concept site for **El Sazón de Carito**, 6020 FM 1660, Hutto, TX 78634, (512) 921-3967.
Live: https://corbancarroll-1.github.io/el-sazon-de-carito-demo/

## The pitch
Google's website button goes to a Facebook page, so people who don't use Facebook see no menu, prices or hours. Reviews mention a line most mornings. This bilingual site leads with "kitchen opens 6 AM", the favorites reviewers name, and a three-step call-ahead to skip the line.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.6★ / 156 reviews, Facebook-only | Google Maps (lead research, Dec 2026) |
| Hours Mon–Sat 6–4, Sun 7–2 | Restaurantji: **confirm** |
| Favorites (breakfast tacos/burritos, migas, campechano, mole, orange salsa) | Yelp, Restaurantji, Wheree review text |
| Since 2017, seating | **Confirm** |
| Prices | **Not found** |
| Art | **Illustration**: photos pending (Chrome was offline) |

Look: Caprasimo + Nunito Sans, cobalt / marigold / chile, sunrise theme.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data is validated before use and rendered with `textContent` only. Demo forms validate on the client, have a honeypot, and send nothing.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled fields with inline errors, count-ups announce the final number only, pausable ticker, all motion off under `prefers-reduced-motion`. axe-core (WCAG 2.1 A/AA): 0 violations, desktop and 390px mobile, no horizontal scroll.
- Live open/closed status in Central Time from `data/hours.json` (where present): the owner edits one file.

## Before going live
- Confirm everything marked Confirm / Demo / Prices to add on the page.
- Swap Google Maps customer photos (or illustrations) for the business's own.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.

## Photos
Real photos pulled from the Google Maps listing (customer/owner uploads) on 2026-12-18. Swap for the owner's own shots once they send them.
