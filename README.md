# Echipa Fantastică (V1 · 2026-12-29)

Simulator de pariuri pe fotbal cu **bani virtuali**: meciuri din ligile de top, cote 1X2 și Over/Under, limită zilnică de pariuri, strategii editabile și portofoliu cu profit/pierdere, ROI, rată de câștig și cea mai mare scădere.

## Cum îl pornești
Deschide `index.html` în browser, sau activează GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Reguli
- Implicit: balanță de start $1000, miză $100, 1 pariu pe zi (modificabile în Setări).
- Pariul se poate pune și anula doar înainte de start.
- 1X2 și Over/Under se decontează pe 90 de minute. Meci amânat sau anulat = miză returnată.
- O strategie primește verdict abia după 30 de pariuri decontate.

## Date
Meciuri, scoruri și cote din fluxul public ESPN (cote DraftKings), fără cheie API. Este un flux nedocumentat și se poate schimba. Unde nu există cotă, se poate introduce manual.

Datele tale stau doar în browser (localStorage). Folosește Export/Import din Setări pentru backup.
