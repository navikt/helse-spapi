# Spaπ

Spaπ deler utbetalte sykepengeperioder med ordninger for avtalefestet pensjon (AFP) utenfor Nav.

## Hva appen gjør

Konsumenten sender et fødselsnummer og et tidsrom, og får tilbake periodene med utbetalte sykepenger i tidsrommet. Appen slår opp alle fødselsnumrene personen har hatt, og henter periodene for alle. Periodene kommer både fra Spleis og fra Infotrygd. Hver utlevering blir loggført i sporingsloggen før konsumenten får svar.

Appen har to API-er, hvert med sitt Maskinporten-scope:

- **Fellesordningen for AFP** (privat AFP).
- **Avtalefestet pensjon** for offentlige tjenestepensjonsordninger. Noen ordninger bruker en integrator, som får delegert tilgang gjennom Altinn.

Hvem som har tilgang til hvilket API, står i `.nais/spapi.<miljø>.yaml` og `src/main/resources/<miljø>-nais.json`.

## Integrasjoner

- **Svarer** på REST-kall fra pensjonsordningene, autentisert med Maskinporten.
- **Henter** alle fødselsnumrene personen har hatt fra PDL.
- **Henter** utbetalte perioder fra Spøkelse, som har dem fra Spleis og Infotrygd.
- **Sender** en kopi av det som blir utlevert til sporingsloggen, på topicen `pensjonsamhandling.public-sporingslogg-loggmeldingmottatt`.

```mermaid
flowchart LR
    Pensjonsordning -->|Maskinporten| Spaπ
    Spaπ -->|identer| PDL
    Spaπ -->|utbetalte perioder| Spøkelse
    Spøkelse --> Spleis[(Spleis-data)]
    Spøkelse --> Infotrygd[(Infotrygd)]
    Spaπ -->|utlevering| Sporingslogg
```

## API-definisjon

[Swagger test](https://spapi.ekstern.dev.nav.no/swagger)

[Swagger produksjon](https://spapi.nav.no/swagger)

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For Nav-ansatte

Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
