# Contributing to Chronoline

Thanks for helping. Corrections to the data, bug reports, fixes and small focused features are all welcome.

## Reporting a problem

[Open an issue](https://github.com/Sammii-HK/chronoline/issues). For a bug, say what you did, what you expected, what happened, and which browser and map you were using. For a data correction, name the entry and link a source.

## Set up

You need Node.js 20.19 or newer in the 20 line, or 22.12 or newer.

```bash
git clone https://github.com/Sammii-HK/chronoline.git
cd chronoline
npm install
npm run dev
```

For a pull request, fork the repository first and clone your fork.

## Before you open a pull request

```bash
npm run lint
npm run build
```

There is no automated test suite yet, so also check your change in the browser, on both maps if it touches shared code.

- Keep each pull request to one change, and say why it is needed.
- Write interface copy, data notes and documentation in UK English.
- If a change alters what the README media shows, update the files in `docs/media/`.

## Adding or correcting history events

Events live in `src/data/events.ts` and the `src/data/pack_history_*.ts` files. The shape is `HistEvent` in `src/types.ts`.

```ts
{
  id: 'battle-kadesh',        // unique
  title: 'Battle of Kadesh',
  year: -1274,                // negative for BCE
  thread: 'nearEast',         // region line
  sub: 'Levant',              // optional: sub-line shown when zoomed in
  domain: 'war',              // used by the Domain view
  importance: 3,              // 1 shows when zoomed out, 4 only when zoomed in
  note: 'One short sentence', // optional
}
```

- Set `fuzzy: true` when the date or the event itself is uncertain or legendary.
- Search the other packs first, so that the same event is not added twice.

## Adding or correcting space objects

Objects live in `src/data/cosmos.ts` and the `src/data/pack_cosmos*.ts` files. The shape is `CosmosObject` in `src/data/cosmos.ts`. Distances are in light-years from Earth. Set `sub` to the constellation name for anything on the constellations line.

`src/data/cosmosAll.ts` merges the files and drops repeats of a name within the same line.

## Sources and copying

Please write notes in your own words. Do not paste text from encyclopaedias, books or websites, and do not add imagery without a licence that allows it to be redistributed here. If you bring in a dataset, say where it came from and under which licence in the pull request.

## Licence

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE).
