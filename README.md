# Fra plikt til flyt

Arbeidsnotat om hvordan mønsteret fra SMART on FHIR i helse kan brukes for rapportering rett fra regnskapet, som et bidrag til regjeringens målbilde «Fra plikt til flyt» i Strategi for forenklinger for næringslivet 2026–2029.

Nettsiden: https://finnuro.github.io/plikt-til-flyt/

Dette er et utkast og et diskusjonsgrunnlag, ikke en offisiell posisjon fra Digdir eller noen annen virksomhet.

## Nettstedet

Nettstedet ligger i `site/` og er ferdig statisk HTML, CSS og JS uten byggesteg. Det bruker [designsystemet.no](https://designsystemet.no/), vendret inn i `site/assets/css/vendor/`, og selv-hostede fonter. Se `site/THIRD_PARTY_NOTICES.md`.

- `site/index.html` – forsiden
- `site/analyse/index.html` – analysen, lag for lag

## Publisering

- Push til `main` som endrer `site/` publiseres til greinen `gh-pages` av `.github/workflows/pages-deploy.yml`. GitHub Pages serverer fra `gh-pages`.
- Hver pull request som endrer `site/` får en forhåndsvisning under `pr-preview/pr-<nummer>/`, med lenke i en kommentar på PR-en.

Knappen «Gi tilbakemelding» på sidene åpner et nytt issue her med etiketten `tilbakemelding`.
