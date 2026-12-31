# Exercise 7: Tests with several tools

Project: *Leaving the nest: at what age do young Europeans leave home?*
Author: Pritha Halder
Data: Eurostat, yth_demo_030 (CC BY 4.0)

Tools tested: **Datawrapper** (free) for charts 1, 2 and 3, and **Google Sheets** for chart 4.

File names in "Result" refer to the folders `charts/`, `accessibility/` and `sketches/` of this repository.

---

## Before uploading: Datawrapper privacy

Before uploading: I read the Datawrapper privacy policy (datawrapper.de/privacy, 23 Dec 2026). Datawrapper stores user data on Amazon AWS servers in Frankfurt (EU), but published charts are stored in USA-Virginia, so a published chart leaves the EU. My data are public Eurostat aggregates, with no personal data, so this is not a problem for my project.

---

## Paper sketch

| Date | Tool | What I tried | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 31 Dec 2026 | Pencil and paper | Sketch of my four charts (sorted bars, map, grouped bars, line chart). I did not sketch before using the tools; I made this sketch afterwards to check the layout of my four charts. | sketches/paper-sketch.jpeg | Kept as a record |

---

## Chart 1: sorted bars, Q1 (Datawrapper)

| Date | Tool | What I tried | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 23 Dec 2026 | Datawrapper | Test 1: Bar chart of Q1, chart1-data.csv | charts/chart1-data.csv | Kept: a sorted bar chart shows all 27 countries and the EU average clearly |
| 23 Dec 2026 | Datawrapper | Test 1a: the custom number format "1000.0" | no image kept | Dropped: it showed leading zeros |
| 23 Dec 2026 | Datawrapper | Test 1a: the preset format 0.0, values with one decimal (0.0) | charts/chart1-bars-q1.png | Kept 0.0 |
| 23 Dec 2026 | Datawrapper | Test 1b: Bar chart, sorted, EU average in dark grey (#595f63) | accessibility/chart1-bars-q1-before.png, accessibility/chart1-achromatopsia-first.jpg | Dropped: in the achromatopsia preview, the EU average bar (#595f63) looked the same grey as the blue country bars (#0072B2) |
| 23 Dec 2026 | Datawrapper | Test 1b: deuteranopia, protanopia and tritanopia previews of the first version (bars #18a1cd, EU #595f63) | accessibility/chart1-deuteranopia.jpg, accessibility/chart1-protanopia.png, accessibility/chart1-tritanopia.jpg | Kept: in all three previews the EU bar looks different from the other bars and the white numbers are readable |
| 23 Dec 2026 | Datawrapper | Test 1d: bar colour #18a1cd | accessibility/chart1-bars-q1-before.png | Dropped: white value labels had low contrast on the light blue |
| 23 Dec 2026 | Datawrapper | Test 1d: bar colour #0072B2 | charts/chart1-bars-q1.png | Kept |
| 23 Dec 2026 | Datawrapper | Test 1g: EU bar #333333 | accessibility/chart1-achromatopsia-after.png (screenshot taken 28 Dec 2026) | Kept |
| 23 Dec 2026 | Datawrapper | Test 1e: added licence (CC BY 4.0) and a note (survey estimates); shortened the EU label to "EU average (27 countries)" | charts/chart1-bars-q1.png | Kept: so the bars have more space |
| 23 Dec 2026 | Datawrapper | Test 1f: final version exported | charts/chart1-bars-q1.png (before: accessibility/chart1-bars-q1-before.png) | Kept |

## Chart 2: map, Q1 (Datawrapper)

| Date | Tool | What I tried | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 23 Dec 2026 | Datawrapper | Test 2: Map matching (by name): 26 of 27 countries matched automatically. "Czechia" did not match; I matched it by hand to the Datawrapper region "Czech Rep.". The EU average has no region on the map, so I left it unmatched. 18 regions on the map have no value (countries outside the EU). | no image kept | Kept |
| 23 Dec 2026 | Datawrapper map | Test 2a: default palette (light green to dark blue) | accessibility/map-q1-before.png | Dropped: made Finland almost white, close to the background and the grey non-EU countries |
| 23 Dec 2026 | Datawrapper map | Test 2a: plasma palette (yellow to dark blue), whose lightest colour is still clearly visible | accessibility/map-q1-achromatopsia-before.png | Dropped (Test 2b): in the achromatopsia preview, the plasma palette made the lightest EU countries look like the grey non-EU countries |
| 23 Dec 2026 | Datawrapper map | Test 2b: custom ColorBrewer Blues palette (#c6dbef to #08306b, 7 colour stops), lightest stop #c6dbef | no image kept | Dropped (lightest stop only): in the achromatopsia preview the lightest EU class looked like the grey non-EU countries |
| 23 Dec 2026 | Datawrapper map | Accessibility check: made the lightest colour stop darker (#c6dbef to #9ecae1) | accessibility/map-q1-achromatopsia-after.png | Kept: now the lightest EU countries (e.g. Finland) look darker than the non-EU countries (e.g. Norway) |
| 23 Dec 2026 | Datawrapper map | Test 2c: second stop #9ecae1, the same as the first | accessibility/chart2-map-q1-before.png | Dropped: after darkening the first colour stop, the first two legend classes looked the same |
| 23 Dec 2026 | Datawrapper map | Test 2c: second stop #84bcdb, between the first and third | charts/chart2-map-q1.png | Kept |
| 27 Dec 2026 | Datawrapper (free) | Test 2 (revised): old title "Young people leave the parental home earlier in northern Europe than in southern Europe" | accessibility/chart2-map-q1-before.png | Dropped: Slovakia (central Europe) is also among the latest, so the old north/south title was too simple |
| 27 Dec 2026 | Datawrapper (free) | Test 2 (revised): Map title changed after checking the map against my data. New title "Young people leave the parental home earliest in northern Europe and latest in the south and Slovakia" and a note on Slovakia | charts/chart2-map-q1.png | Kept |

## Chart 3: grouped bars, Q2 (Datawrapper)

| Date | Tool | What I tried | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 25 Dec 2026 | Datawrapper | Test 3a: grouped bars, default colours were two blues | no image kept | Dropped: light blue with white labels had low contrast |
| 25 Dec 2026 | Datawrapper | Test 3a: Females #C04F00 and Males #08306b | charts/chart3-bars-q2.png, accessibility/chart3-achromatopsia.png | Kept |
| 25 Dec 2026 | Datawrapper | Test 3b: grouped bars sorted by the gap (new CSV chart3-data-sorted, later renamed chart3-data.csv, from tab chart_q2_sorted), title, description, note, source with CC BY 4.0, screen-reader text | charts/chart3-data.csv, charts/chart3-bars-q2.png | Kept |

## Chart 4: line chart, Q3 (Google Sheets)

| Date | Tool | What I tried | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 26 Dec 2026 | Google Sheets line chart | Test 4a: default colours red (EU) and green (Croatia) | accessibility/chart4-sheets-default.png | Dropped: hard to tell apart for red-green colour-blind readers |
| 26 Dec 2026 | Google Sheets line chart | Test 4a: EU #333333 dashed, Croatia #882255, Italy #009E73, Finland #6A3D9A (not orange and blue, which mean women and men in chart 3) | accessibility/chart4-achromatopsia-before.png | Kept, except Finland (next row) |
| 26 Dec 2026 | Google Sheets line chart | Test 4b: Finland #6A3D9A | accessibility/chart4-achromatopsia-before.png | Dropped: in the Chrome DevTools achromatopsia emulation, Finland (#6A3D9A) and Croatia (#882255) looked almost the same grey |
| 26 Dec 2026 | Google Sheets line chart | Test 4b: Finland #8E6BBF | charts/chart4-line-q3.png, charts/chart4-data.csv, accessibility/chart4-achromatopsia-after.png | Kept. Finland and Italy still look similar in grey, but their lines are far apart and never cross. |
