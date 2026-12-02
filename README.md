# Global Warming API

[![License: Apache 2.0](https://img.shields.io/badge/code-Apache%202.0-blue.svg)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Website](https://img.shields.io/badge/website-global--warming.org-1E5A46.svg)](https://global-warming.org)

Free, open APIs and a website with up-to-date information on global warming,
greenhouse gases, sea ice, ocean warming and deforestation.

**[global-warming.org](https://global-warming.org)** is run by
**Climate Accountability API gUG**, a non-profit organisation based in Berlin,
Germany. Our mission is to make climate data and companies' ESG data free, open
and practical for everyday use.

Our APIs are used by around 80,000 software applications and serve more than
350,000 requests a month.

## Public climate APIs

All endpoints are free, need no API key and return JSON.

| Endpoint | Data | Original source | Coverage |
|---|---|---|---|
| [`/api/temperature-api`](https://global-warming.org/api/temperature-api) | Global monthly mean surface temperature anomaly | NASA GISS (GISTEMP v4) | 1880 to present |
| [`/api/co2-api`](https://global-warming.org/api/co2-api) | Atmospheric CO2 (ppm) | NOAA Global Monitoring Laboratory | Daily trend, last 10 years |
| [`/api/methane-api`](https://global-warming.org/api/methane-api) | Atmospheric methane (ppb) | NOAA Global Monitoring Laboratory | Monthly, 1983 to present |
| [`/api/nitrous-oxide-api`](https://global-warming.org/api/nitrous-oxide-api) | Atmospheric nitrous oxide (ppb) | NOAA Global Monitoring Laboratory | Monthly, 2001 to present |
| [`/api/arctic-api`](https://global-warming.org/api/arctic-api) | Sea ice extent | NOAA NCEI | 1979 onward |
| [`/api/ocean-warming-api`](https://global-warming.org/api/ocean-warming-api) | Ocean surface temperature anomaly | NOAA NCEI | 1850 onward |
| [`/api/summary`](https://global-warming.org/api/summary) | Latest values of all indicators in one response | All of the above | Latest |

### Example

```bash
curl https://global-warming.org/api/temperature-api
```

### Good to know

- **CORS is open**, so you can call the APIs directly from a browser.
- **Responses are cached for about 12 hours.** Upstream sources update daily or
  monthly, so please cache on your side too and avoid polling.
- **If an upstream source is down**, the API serves the last good copy it has.
- **Please credit the original source** (NASA or NOAA) when you publish the data,
  and link to global-warming.org if our API helped you.

## What else is on the website

- **ESG:** open ESG data on about 149,000 companies (pilot).
- **Deforestation:** forest-loss map and news.
- **News:** climate news feed.
- **Traffic:** a public dashboard showing how our APIs are used.
- **Transparency:** our annual accounts, articles of association and
  transparency register filing.

The site is available in English and German.

## Tech stack

Next.js (React), Material UI, Chart.js, Upstash Redis, hosted on Vercel, with
GitHub Actions for scheduled jobs.

## Run it locally

You need Node.js 18 or later.

```bash
git clone https://github.com/rene-mdd/global-warming.git
cd global-warming
npm install
npm run dev
```

Then open http://localhost:3000.

The climate APIs work without any configuration. Some features need
environment variables in a `.env.local` file, for example the news feed,
the Google map, and the traffic dashboard (Redis and Vercel log drains).
Without them those sections stay empty, but the rest of the site runs.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the production version |
| `npm start` | Runs the production build |
| `npm run lint` | Checks the code with ESLint |
| `npm test` | Runs the tests (run `npm run build` first) |

### Project structure

```
pages/         Website pages
pages/api/     Climate API endpoints and traffic dashboard endpoints
components/    React components
lib/           Shared logic (caching, logging, translations, privacy)
services/      Data fetching for the pages
locales/       English and German translations
public/data/   Static copies of historical climate data
tests/         Automated tests
```

## Contributing

Contributions are welcome. You can:

- Report a bug or suggest a feature by opening an
  [issue](https://github.com/rene-mdd/global-warming/issues).
- Fix something and open a pull request.
- Suggest a new open data source we should serve.

By submitting a pull request you agree to license your contribution under the
same terms as this project. Please sign off your commits (`git commit -s`)
under the [Developer Certificate of Origin](https://developercertificate.org/).

## Support us

We are a donation-funded non-profit. If our APIs are useful to you, please
consider [donating](https://global-warming.org/donate).

## License

Global Warming API is open source, developed by Climate Accountability API gUG,
a non-profit organisation based in Berlin.

- **Code:** licensed under the [Apache License 2.0](LICENSE).
- **Our own data and documentation:** licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit
  "Climate Accountability API (global-warming.org)".

### Third-party data and content

The following are not covered by the licenses above and remain under their
original terms:

- **Climate data** served by our APIs and stored in `public/data/` comes from
  NASA GISS (GISTEMP v4), NOAA Global Monitoring Laboratory (CO2, methane,
  nitrous oxide) and NOAA NCEI (sea ice extent, ocean temperature). Please cite
  the original sources when you use these data.
- **Forest loss data:** Hansen/UMD/Google/USGS/NASA, Global Forest Change,
  licensed under CC BY 4.0.
- **News** articles and images belong to their publishers.
- **Logos and trademarks** of companies and partners belong to their owners.
- **Team photos** in `public/images/` may not be reused.
- **Fonts** in `fonts/` are under their own licenses (see `fonts/Play/OFL.txt`).
- **Legal documents** in `public/documents/` are published for transparency
  only.

## Contact

Climate Accountability API gUG (haftungsbeschränkt), Kollwitzstraße 76,
10435 Berlin, Germany

- Email: help@global-warming.org
- Website: [global-warming.org](https://global-warming.org)
- LinkedIn: [Climate Accountability API](https://www.linkedin.com/company/climate-accountability-api)