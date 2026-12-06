# City Poster Studio

This application turns a city into a street-map poster you can hang on the
wall. It draws with real street, water, park and railway data: streets graded
into lines, water and parks coloured in, the city's name, country and
coordinates written on the paper. Sixteen style templates give the same
streets sixteen temperaments — from Nordic minimal to blue-and-white
porcelain, from ink wash to neon night. Browsing, previewing and adjusting
are all free; exporting requires a monthly subscription, cancellable
anytime. Posters render on your own machine.

## Quick start

1. **Search a city**: type a name (e.g. Shanghai, Paris) and pick a candidate.
   The offline gazetteer holds about 34,000 cities and accepts Chinese names
   and aliases.
2. **Choose a style**: porcelain, vintage, watercolor, sakura, winter, new
   year and more — one click switches templates, and poster mode previews the
   result at any time.
3. **Frame the map**: in map mode, drag or zoom to choose the few streets you
   want; fine-tune the ground span with the range slider.
4. **Export**: PNG / PDF / SVG, all print-grade. Without a subscription the
   PNG carries a watermark; subscribing unlocks full-resolution images and
   vector files without it.

## Map mode and poster mode

Map mode is for finding the place and framing the range: pan and zoom as on
any map until the streets you want sit in the middle. Poster mode shows the
finished article — paper ratio, palette and text all update live. Changes in
either mode land on the poster immediately, and switching back and forth
keeps your state.

The arrows on the left of the title bar work like a browser's back and
forward: **Alt+←** and **Alt+→**, or the mouse side buttons. Returning to a
page restores the state you left it in rather than reopening it.

## Style templates

Sixteen templates, each with its own palette, layer toggles and frame:
Nordic minimal, noir gold, midnight blue (free); blueprint, vintage,
watercolor, keepsake blush, ink wash, new-year red, porcelain, neon night,
Morandi, winter snow, spring sakura, cinnabar gold, Bauhaus (unlocked by
subscription).

A template sets the line weights and colours, the water and greenery tints,
and the frame. Per-layer recolouring in the layers panel overrides the
template's defaults. Switching templates never loses your place or range.

## Paper sizes

| Paper | mm | Paper | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

Custom sizes from 50 to 2000 mm are also available. Paper sets the poster's
aspect ratio and the PDF's physical size; PNG exports are 1500 or 3000 px
wide. Small paper with a large ground range makes denser lines — check the
poster preview before settling on a size.

## Scale and ground range

Scale = paper width ÷ ground width. An A2 covering 21 km prints at about
1:50000; at 1:500 the same A2 covers just 210 m, and streets look much
bolder. The smallest in-app range is 1 km.

Scale is not a number you type in — it follows from the range you frame and
the paper you pick. Widen the range for a whole city, narrow it for the
texture of a few streets. Tiles are drawn from z12–z14 data; zooming in
further cannot invent detail that is not in the map.

## Layers and colours

Background, water, greenery, buildings, railways and every road class can be
recoloured and shown or hidden independently; line-weight scaling adjusts
road thickness together. Common moves: hide buildings for a cleaner sheet,
keep only the main roads for a stronger rhythm, or push the water colour
further from the paper tone.

## Titles and text

Title, subtitle, coordinates and date text are all editable. City and
country names come from the search result by default; coordinates come from
the centre of your framed area. Custom text changes the typography only,
never the map itself.

## Subscription and watermark

Until you subscribe, the poster preview carries a tiled watermark and file
export (PNG at 1500/3000 px and vector PDF) stays locked; subscribing removes
the watermark and unlocks export. Searching cities, viewing the map, framing
the range, switching templates and adjusting layers and colours stay free —
the subscription affects the preview watermark and export only. Subscriptions
are managed through the Microsoft Store; the application stores no account or
password of its own.

## FAQ

**City not found?** The gazetteer is GeoNames — try the English or romanized
name. Very small towns may not be among the ~34,000 entries.

**The PDF doesn't match the paper?** The PDF uses the chosen paper's physical
size. Print at "Actual size / 100%", not "Fit to page".

**A colour change didn't apply?** Switch styles once to resync — switching
templates redraws the whole poster with your current layer settings.

## Data sources and credits

Streets, water and greenery come from **OpenStreetMap** contributors via the
**OpenFreeMap** tile service; city names and coordinates come from an offline
**GeoNames** gazetteer (CC BY 4.0). Using the app downloads a small number of
public tiles on demand and caches them locally, with a size cap; nothing is
uploaded. The application itself collects no data, has no accounts and no
telemetry.

Need help? Email **gaqo@outlook.com**.
