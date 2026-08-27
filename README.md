# Southern Machinery — PCBA Cleaning Machine Web Suite

Aqueous cleaning systems site for EMS factories: **7 self-contained pages** covering the full Southern Machinery cleaning family — PCBA in-line & batch washers, stencil/screen cleaners, nozzle cleaners, pallet & fixture cabinets, reflow-cooler washers, bare-PCB de-dusting, ultrasonics and DI water plants.

Built by adapting the site-architecture principles of leading cleaning-equipment vendors (kolb-ct, AqueousTech, PBT, AAT, PCBAcleaningmachine.com): **task-first navigation, model spec tables with datasheet sources, comparison/selection guides, video proof, downloadable catalogs and persistent RFQ CTAs.**

## Pages

| File | Focus |
|---|---|
| `index.html` | Home — cleaning-task selector, family lineup, ROI metrics, animated chamber, videos, catalogs |
| `pcba-cleaning.html` | SME-6300 in-line, SME5600D/SCM5600D, AC510 batch, S-168 brush lane |
| `stencil-cleaning.html` | S-1688 pneumatic, SME800 / BC320 electric, SME-750II + pneumatic-vs-electric comparison |
| `nozzle-cleaning.html` | S-6200, SCM24/SME24, S-1681 |
| `fixture-pallet-cleaning.html` | SME5200, SME5300, SME5500/BC230 reflow-cooler, conformal/squeegee variants (Schneider-validated) |
| `pcb-surface-cleaning.html` | SQC460, SQC-250/S-MT250, SME210 misprint, SMM-1100 modular ultrasonic, S1000 plasma |
| `ultrasonic-di-water.html` | S-100A/S-40A ultrasonics, DI-250/DI200/DI-1000 water plants, consumables |

Every product page includes the four standard blocks: **equipment selection guide (`#options`), ROI (`#roi`), installation guide (`#install`), how-it-works animation (`#how`)**, plus verified YouTube videos (`#videos`, click-to-load) and official datasheet/manual PDFs (`#catalogs`).

## Facts & sources

All numeric specs are quoted from official Southern Machinery datasheets/manuals hosted on `file.autoinsertion.com` (links on each page). Items pending re-verification are marked in-page as "ask for the confirmed sheet" — nothing is invented.

## Brand & conversion elements

- Southern Machinery logo top-left (asset in `assets/`, sourced from the official logo file)
- Chatwoot "Southern Machinery Global Support" widget fixed bottom-right on every page (`chat.smthelp.com`)
- WhatsApp + email FAB, RFQ CTAs, footer with LinkedIn (company + profile), Twitter, Facebook, YouTube, `file.autoinsertion.com` catalog and `ph.smthelp.com` photo archive, `info@smthelp.com`, `wa.me/8613602562576`
- Design system: teal `#009fa5` / lime `#82bf32`, responsive, `prefers-reduced-motion` safe, print styles, no frameworks — plain HTML/CSS/JS

## Product photos

Real installation/product photos from the Southern Machinery archive (originally published on ph.smthelp.com) are bundled under `assets/images/` so the site renders even where the image host is unreachable.

## Local preview

```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

Or double-click any HTML file (works offline except Chatwoot/YouTube/PDF links).

## GitHub Pages

Settings → Pages → Deploy from branch → `main` / root.

---
© Southern Machinery Sales & Service Co., Ltd. — smthelp.com · info@smthelp.com · +86 136 0256 2576
