# ELECTRA prototype

A lightweight, bilingual web prototype.

## Run locally
Open `index.html` in a modern browser.

## Included in this first prototype
- Main menu with the four ELECTRA sections
- Settings: English/Spanish and dark/light theme
- Eight calculation tools: Ohm’s Law, power, voltage drop, ampacity factors, conduit fill, box fill, single-phase power, and three-phase power
- One illustrative training question with a validated answer key (B = 12 A)
- Local progress counters
- JSON progress export/import

## Not implemented yet
- Full 500-question bank
- Full NEC reference index
- NEC table lookups and automated code-compliant conductor/raceway/box sizing
- Journeyman/Master exam blueprints and timed simulations
- Offline service worker and production deployment

This is a functional starter prototype, not a completed electrical reference or exam-preparation product.


## Calculator limitations
The calculators are arithmetic aids, not code-compliance determinations. Ampacity factors, conductor cross-sectional areas, box-fill conductor equivalents, and other NEC-derived inputs must be obtained from the applicable adopted edition and installation conditions. Voltage-drop K constants use copper 12.9 and aluminum 21.2 at 75 °C, with a simplified resistive model. Conduit fill uses the standard 53% / 31% / 40% limits for one / two / three-or-more conductors; exceptions and local adoption must be checked.
