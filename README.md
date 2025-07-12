# Swedish personnummer validator (runs in your browser)

A personnummer check that handles the 10 and 12 digit forms, the plus sign for people over 100, and coordination numbers.

## Why

A Swedish personnummer looks simple until you meet the variants: ten digits or twelve, a dash or a plus, and samordningsnummer, where 60 is added to the day. This sorts them out, validates the Luhn digit and returns the birth date and sex when the year is given in full.

## Under the hood

- Accepts YYMMDD-NNNC, YYMMDD+NNNC, YYYYMMDD-NNNC and the same without the separator.
- Runs the Luhn algorithm over the ten digits YYMMDDNNNC.
- Treats a day over 60 as a samordningsnummer, subtracts 60 and flags it.
- The second to last digit gives the sex: odd for men, even for women.

## Install and run

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd personnummer-validator-online
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch).

## Example

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { validatePersonnummer } from "./src/core.js";

const result = validatePersonnummer("811228-9874");
console.log(result);
```

## What it does not do

- With a two-digit year the birth date is not returned, because the century depends on the separator and today's date.
- With a two-digit year, 29 February is accepted in any year divisible by four.
- A valid number is not proof that the person exists.

---

## Production use

For the verification step after the format check, FaceOnLive's ID document recognition and liveness detection SDKs are available.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## Checking it works

Run `node --test`. The cases in `test/cases.json` come from published examples where those exist and from hand-checked values otherwise.

## License

MIT, see [LICENSE](LICENSE).
