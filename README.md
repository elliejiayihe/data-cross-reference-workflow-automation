# data-cross-reference-workflow-automation

Cross-references a material by brand, series number, and material type, then returns pricing, lead time, and a drafted email — in one click.
https://elliejiayihe.github.io/data-cross-reference-workflow-automation/

## What it does

- Pick a brand, then series, then material type — each dropdown narrows down the next, so you can't land on an invalid combination.
- Click once. Get back: price list by sheet size (plus price per sq ft), standard and rush lead time, and a drafted email with all of that filled in.
- If the material type you picked doesn't match what's on file for that series, it says so instead of quoting the wrong thing.

## Why

This is a rebuilt version of an internal tool I made for a quoting team. Checking a material's spec, price, and lead time used to mean looking in three or four different places, then writing the reply by hand. I'm sharing this version as a portfolio piece while job hunting for AI automation / product roles.

## Note on the data

Every brand, series number, price, and lead time in this repo is made up. No real company data, pricing, or business logic is included.

## Run it

Open `index.html` in any browser — single file, no build step, no server.

## Project structure

```
quote-assistant/
├── index.html
├── assets/workflow-diagram.svg
├── README.md
└── LICENSE
```

## Publishing

See [PUBLISH.md](PUBLISH.md) for steps to push this to GitHub and turn on a live demo link.

## License

MIT — see [LICENSE](LICENSE).
