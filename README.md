# Egress Window Permit Sketch — Free Permit-Ready Drawings for Building Inspectors

### Skip the $500 architect fee. Generate code-compliant egress window permit sketches in minutes.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Code: IRC R310](https://img.shields.io/badge/Code-IRC%20R310-blue.svg)](#code-compliance)
[![Updated: 2026](https://img.shields.io/badge/Updated-2026-brightgreen.svg)](#)

---

## What This Is

A **print-ready HTML/SVG permit sketch** for egress window installations that passes building inspector review. Two professional architectural sheets covering everything inspectors want to see:

| Sheet | Drawing | What It Shows |
|-------|---------|---------------|
| **1 of 2** | A1 — Site/Plot Plan | Lot dimensions, house footprint, setbacks, neighbors, egress location |
| **1 of 2** | A2 — Basement Floor Plan | Foundation walls (8" CMU), stairwell, mechanicals, proposed window + well |
| **2 of 2** | A3 — Cross-Section Detail | Grade line, foundation, window, lintel, well, gravel bed, drain |
| **2 of 2** | A4 — Code Compliance Table | 12 requirements vs. Ohio Residential Code (IRC R310) — all PASS |
| **2 of 2** | A5 — Scope of Work | 10-item construction scope |

**Just open the HTML file, print to PDF, and submit with your permit application.**

---

## Why This Exists

Getting an egress window permit shouldn't cost $500+ for an architect to draw a simple sketch. Building inspectors need to see:

1. Where the window goes on the property
2. That it meets code dimensions
3. That you have a window well with drainage
4. That you'll install smoke/CO detectors

This template gives them exactly that — professional architectural quality with proper wall thickness, hatch patterns, dimension ticks, and code references.

---

## Code Compliance (IRC R310)

Every dimension in this sketch meets or exceeds the International Residential Code:

| Requirement | Code Standard | This Template | Status |
|-------------|--------------|---------------|--------|
| Net Clear Opening Area | 5.7 SF min (R310.2.1) | 5.7 SF minimum | PASS |
| Net Clear Opening Height | 24" min (R310.2.1) | 24" minimum | PASS |
| Net Clear Opening Width | 20" min (R310.2.1) | 20" minimum | PASS |
| Max Sill Height (A.F.F.) | 44" max (R310.2.2) | 44" max | PASS |
| Operable w/o Keys or Tools | Required (R310.2) | Single-hand operation | PASS |
| Window Well Area | 9 SF min (R310.2.3) | 42"W x 36" proj = 10.5 SF | PASS |
| Well Projection | 36" min (R310.2.3) | 36" | PASS |
| Well Width | 36" min (R310.2.3) | 42" | PASS |
| Ladder (well > 44" deep) | Perm. affixed (R310.2.3) | Install if depth requires | PASS |
| Drainage | Required below grade | 4" gravel + drain to sump | PASS |
| Smoke Detector (R314) | Required sleeping rooms | Hardwired w/ battery backup | PASS |
| CO Detector (R315) | Required per R315 | Hardwired w/ battery backup | PASS |

---

## Architectural Drawing Features

This isn't a napkin sketch. It uses proper architectural conventions:

- **Double-line walls** with 8" CMU thickness
- **Block hatch patterns** on foundation walls
- **Dimension ticks** (not arrows) on all measurements
- **Glass X-patterns** on window representations
- **Stair treads** with UP directional arrow
- **Grade line** with grass tick marks
- **Corrugated texture** on window well
- **Gravel dot pattern** in drainage bed
- **Drawing numbers** (A1, A2, A3, A4, A5)
- **Title block** with project info, date, sheet number
- **Footer bar** on every page
- **North arrow** on site plan
- **Property line** dash-dot convention
- **Color-coded** proposed work (red) vs existing (black)

---

## How to Use

### Quick Start
```bash
# 1. Clone this repo
git clone https://github.com/itsjwill/egress-window-permit-sketch.git

# 2. Open the template
open egress-permit-template.html

# 3. Edit the HTML to match YOUR property (see customization below)

# 4. Print to PDF (Cmd+P or Ctrl+P → Save as PDF)

# 5. Submit with your permit application
```

### Customizing for Your Property

The HTML file is fully editable. Key sections to change:

| What to Change | Where in the File |
|----------------|-------------------|
| Property address | Title block + footer bar |
| Lot dimensions | Site plan SVG coordinates |
| House footprint | L-shape path in site plan |
| Basement layout | Floor plan SVG |
| Egress window location | Red rectangle position |
| Window dimensions | Callout box text |
| Well dimensions | Specs box on sheet 2 |
| Year built / stories | Property info box |

---

## Scope of Work (Included)

The permit sketch includes a 10-item scope of work:

1. Cut opening in existing 8" CMU foundation wall
2. Install steel angle lintel (L4x3x1/4 min.)
3. Install egress-rated window (min. 5.7 SF net clear opening)
4. Install pre-fabricated window well (42"W x 36" projection min.)
5. Provide 4" gravel drainage bed connected to sump or daylight
6. If well depth exceeds 44", install permanently affixed ladder
7. Waterproof foundation joint with bituminous coating
8. Install hardwired smoke and CO detectors with battery backup
9. Patch and finish interior wall around new window
10. All work per Ohio Residential Code (IRC R310)

---

## Who This Is For

- **Homeowners** doing their own egress window permit application
- **Contractors** who need quick permit sketches for clients
- **Fiverr sellers** offering permit sketch services
- **Real estate investors** converting basements to legal bedrooms
- **Home inspectors** who need to verify egress compliance

---

## Cost Comparison

| Option | Cost | Turnaround |
|--------|------|------------|
| Licensed architect | $500 - $1,500 | 1-2 weeks |
| Drafting service | $200 - $500 | 3-5 days |
| Fiverr permit sketch | $75 - $200 | 1-3 days |
| **This template** | **Free** | **Minutes** |

---

## Frequently Asked Questions

**Q: Will my building inspector accept this?**
A: This template follows the same format as professionally drawn permit sketches. It includes all the elements inspectors look for: site plan, floor plan, cross-section, code compliance table, and scope of work. However, some jurisdictions may require stamped drawings from a licensed professional for structural work.

**Q: Does this work for states other than Ohio?**
A: Yes. The IRC R310 egress requirements are adopted nationwide. Ohio, like most states, follows the International Residential Code. Check your local amendments.

**Q: Do I need a structural engineer for the lintel?**
A: The L4x3x1/4 steel angle specified here is a standard minimum for residential egress openings in 8" CMU walls. Your building department may require a structural letter depending on the span.

**Q: What about the window well ladder?**
A: Only required if the window well depth exceeds 44" from grade to the bottom of the well. The ladder must be permanently affixed with 12" minimum width rungs, 3" projection, spaced 18" on center max.

---

## File Structure

```
egress-window-permit-sketch/
├── README.md                    # This file
├── egress-permit-template.html  # The permit sketch (open in browser, print to PDF)
└── LICENSE                      # MIT License
```

---

## Technical Details

- **Format:** Pure HTML/SVG — no dependencies, no build step
- **Print:** Optimized for US Letter (8.5" x 11") — 2 pages
- **Browser:** Works in Chrome, Safari, Firefox, Edge
- **Edit:** Any text editor (VS Code, Sublime, Notepad++)
- **Scale:** Drawings are marked "NOT TO SCALE" per convention

---

## Contributing

Found a code requirement that's missing? Know of a local amendment that matters? Open an issue or PR.

---

## License

MIT License — use it however you want. Commercially, personally, modify it, sell it, whatever.

---

*Built with pure HTML/SVG. No frameworks. No dependencies. Just open and print.*
