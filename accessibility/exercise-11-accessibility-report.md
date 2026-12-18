# Exercise 11 · Accessibility report

**Tool for contrast:** WebAIM Contrast Checker (https://webaim.org/resources/contrastchecker/).
**References (WCAG 2.2):** 4.5:1 for text; 3:1 for large text and for the parts of the chart you need to understand it. Ratios are not rounded up.

Copy this block once for each chart.

## Chart [n] · [title]

### 1. The chart
Before the check: `charts/[...]-before.png`. After the fix: `charts/[...]-after.png`.

### 2. Contrast
List every pair: text, lines, bars and points, each against the colour next to it (not only against white).

| Pair | Colours | Ratio | Reference | Result |
|---|---|---|---|---|
| Title and labels on white | [#...] on #FFFFFF | [__]:1 | 4.5:1 | [passes / does not pass] |
| [e.g. women bars on white] | [#...] on #FFFFFF | [__]:1 | 3:1 | [...] |
| [e.g. men bars on white] | [#...] on #FFFFFF | [__]:1 | 3:1 | [...] |
| [e.g. value labels on the bars] | [...] | [__]:1 | 4.5:1 | [...] |
| [e.g. gridlines on white] | [...] | [__]:1 | not needed if decorative | [...] |

### 3. Colour-blind safety
- **Colour is not the only way:** [labels, shapes, direct names]
- **No red against green:** [the colours used]
- **Simulation:** Datawrapper colour-blindness check, [result for deuteranopia, protanopia, tritanopia]

### 4. Alternative text
- **Short:** [type of chart, subject, year; "details below"]
- **Long:** [the essential values, written from your data]

The long description is printed under the chart in my PDF.

### 5. What I changed after the check
- [What you fixed, or why you did not change it]
