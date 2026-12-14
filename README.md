<div align="center">

# Chronoline

**A zoomable tube map of history, and of the universe.**

Every civilisation is a line. Zoom out for the era-defining moments, zoom in and the lines fan apart into the detail.

[Quick start](#quick-start) · [Video tour](docs/media/tour.mp4) · [Contributing](CONTRIBUTING.md) · [MIT licence](LICENSE)

![The history map on its log axis: scrolling to zoom splits region lines into countries, then dragging to pan](docs/media/hero.gif)

</div>

## What it is, and why

A list of dates tells you when something happened. It does not show what else was going on, or how far apart two things really were. Chronoline draws parallel lines along one shared axis, so you can read across them and zoom into them. The idea is inspired by David McCandless and Information is Beautiful, and drawn like the London Underground map.

It has two maps, switched from the title menu:

| Map | Axis | Lines | Entries |
| --- | --- | --- | --- |
| **History** | Time, from 400,000 BCE to 2024 | 10 regions, or 8 themes | 903 events |
| **Cosmos** (opens first) | Distance from Earth, logarithmic | 7 kinds of object | 1,146 objects |

It is a static React app drawn in SVG. There is no backend, account or API key.

## Contents

- [The history map](#the-history-map)
- [The cosmos map](#the-cosmos-map)
- [Quick start](#quick-start)
- [Controls](#controls)
- [How it works](#how-it-works)
- [The data](#the-data)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [Licence](#licence)

## The history map

Choose **History** from the title menu. Turn on **Log axis** for the overview shown above: it gives recent centuries more room and compresses deep antiquity.

### Zoom that changes what you see

Each event has an importance from 1 to 4. Only the biggest show when you are zoomed out, and more appear as you go in, so the overview stays readable. Zoom further in the Region view and each line splits into countries and sub-regions.

![The history map split into countries and sub-regions](docs/media/history-regions.png)

### Meanwhile

Switch on **Meanwhile** and drag the sweep line. The panel shows the latest event on every region line at or before that year.

![Dragging the Meanwhile line across the centuries while the side panel updates](docs/media/meanwhile.gif)

### Compare two moments

The code draws a link between two selected events, with the gap in years and, where it applies, a line or two putting that gap in scale. **Selecting stations by clicking does not currently work in Chrome**, so you cannot reach this yet: see [known limitations](#known-limitations).

### Search, and regions or themes

Type part of an event's title and press Enter to jump to it. **Domain** re-sorts the same events onto lines for power, war, religion, culture, science, exploration, economy and disaster.

![Searching for printing, then switching from Region to Domain and back](docs/media/search.gif)

Events marked as legendary or uncertain have a dashed ring and a `?`, so they are shown without being passed off as settled.

## The cosmos map

The same idea with distance in place of time, from the Moon to the cosmic microwave background. Zooming in splits the constellations line into one lane per constellation, showing that stars which look like neighbours can be very far apart in depth.

![Zooming the cosmos map until the constellations line fans out into separate lanes](docs/media/cosmos.gif)

**Distance shell**, under **Options**, is the cosmos version of Meanwhile: drag it to read the nearest object on each line.

![Opening Options, switching on the distance shell and dragging it from the solar system outwards](docs/media/distance-shell.gif)

The **Options** menu also shows or hides each line, and switches between the well-known constellations and all of those in the dataset.

![The cosmos map zoomed out, from light-seconds to billions of light-years](docs/media/cosmos-overview.png)

## Quick start

You need [Node.js](https://nodejs.org) 20.19 or newer in the 20 line, or 22.12 or newer.

```bash
git clone https://github.com/Sammii-HK/chronoline.git
cd chronoline
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173). If that port is busy, Vite picks another and prints it.

| Command | Does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check, then build static files into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | Lint with oxlint |

## Controls

| Action | History | Cosmos |
| --- | --- | --- |
| Zoom | Scroll, pinch, or the **+** and **–** buttons | Scroll, or the **+** and **–** buttons |
| Pan | Drag (also up and down once lines have split) | Drag sideways |
| Details | Hover over a station | Hover over a station |
| Sweep | **Meanwhile** | **Options**, then **Distance shell** |
| Start again | **Reset** | **Reset** |

## How it works

Each map turns a value into a horizontal position, then applies your zoom and pan.

- **Time axis.** Linear by default. The log mode measures time before the present, which spreads out recent centuries.
- **Distance axis.** `log10` of light-years, so planets and galaxies fit on one screen.
- **Level of detail.** The zoom factor decides which importance levels draw a station and which get a label.
- **Labels.** Placed above or below their line, most important first. A label that would collide is left out.
- **Splitting lines.** As you zoom past a threshold, stations slide from their parent line to a sub-line: countries in History, constellations in Cosmos.

The history map lives in [`src/Timeline.tsx`](src/Timeline.tsx). The cosmos map runs on [`src/StrataMap.tsx`](src/StrataMap.tsx), a reusable renderer driven by a [`StrataConfig`](src/engine/strata.ts): axis, lanes, items and compare text. A new distance-like map is mostly a config and a data array. It also needs adding to [`MapMenu.tsx`](src/MapMenu.tsx) and [`App.tsx`](src/App.tsx). Ideas for further maps are in [IDEAS.md](IDEAS.md).

**Built with** React 19, TypeScript and Vite. The scales and gestures are hand-written, with no charting library.

## The data

All entries are TypeScript arrays in [`src/data`](src/data), bundled with the app. Nothing is fetched at run time.

The entries do not carry individual citations, and they have not been independently fact-checked. Dates for early history and distances to far objects are often estimates. Treat Chronoline as a way to explore, and check a reliable source before you quote a figure. [Corrections with a source](CONTRIBUTING.md#adding-or-correcting-history-events) are very welcome.

## Project structure

```text
src/
  App.tsx           chooses the map and merges the history packs
  Timeline.tsx      the history map
  StrataMap.tsx     the reusable map renderer, used by Cosmos
  CosmosView.tsx    earlier cosmos view, no longer used
  MapMenu.tsx       the title menu
  types.ts          history event types
  engine/strata.ts  the StrataConfig contract
  maps/cosmos.ts    cosmos configuration
  data/
    events.ts, pack_history_*.ts   history events
    cosmos.ts, pack_cosmos*.ts     space objects
    cosmosAll.ts                   merges and de-duplicates them
    threads.ts                     region and theme lines
docs/media/         README images and video
```

## Known limitations

- Clicking a station does not select it (checked in Chrome and Chromium), so details-on-click and comparing two entries are unavailable. Hovering and search still work. The cause is that the canvas captures the pointer on press, so the click never reaches the station.
- On the linear time axis, the history map opens almost fully zoomed in, because one very early entry stretches the range. Use **Log axis** for the overview.
- The cosmos map does not support pinch to zoom; on touch screens use the buttons.
- A few history events appear twice under different packs.
- The constellations set has 87 of the 88: Lupus is missing.
- There is no automated test suite.

## Contributing

Data corrections, bug reports and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get set up.

## Licence

[MIT](LICENSE) © 2026 Sammii Kellow.

The licence covers this project's code and the text written for its data entries. It makes no claim over the underlying historical and astronomical facts, or over any third-party material. Dependencies keep their own licences. The template images in `public/` and `src/assets/` include third-party logos, among them Vite, React and social networks; those are trademarks of their owners and are not covered. Chronoline is not affiliated with Information is Beautiful or Transport for London.
