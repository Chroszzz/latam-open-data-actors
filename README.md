# LatAm open-data lookups for Apify

Two ready-to-run [Apify](https://apify.com) actors that turn official open data into
one clean, normalized JSON schema. No API keys needed — the actors read public government
datasets and return structured records via the Apify dataset API.

| Actor | What it does | Start a run |
|---|---|---|
| [sanitary-registry-latam](https://apify.com/chroszzz/sanitary-registry-latam) | Sanitary registrations (registros sanitarios) from **INVIMA (Colombia)** and **ANVISA (Brazil)**: medicines, foods, drinks and dietary supplements, in one schema. | [Open](https://apify.com/chroszzz/sanitary-registry-latam) |
| [sanctions-screening](https://apify.com/chroszzz/sanctions-screening) | Screen people/companies against **OFAC SDN**, **EU FSD** and **UN SC** consolidated sanctions lists with accent- and legal-suffix-aware fuzzy matching. | [Open](https://apify.com/chroszzz/sanctions-screening) |
| [pubmed-search](https://apify.com/chroszzz/pubmed-search) | Search **PubMed** through the official NCBI E-utilities API: title, authors, journal, dates, DOI, abstract, MeSH terms and publication types in clean JSON. | [Open](https://apify.com/chroszzz/pubmed-search) |

## Example tasks (public, one click)

**Sanitary Registry LatAm**
- [INVIMA — acetaminofén activo (Colombia)](https://apify.com/chroszzz/sanitary-registry-latam/invima-acetaminofen-activo)
- [ANVISA — dipirona activa (Brasil)](https://apify.com/chroszzz/sanitary-registry-latam/anvisa-dipirona-activo)
- [ANVISA — alimentos e suplementos ativos (Brasil)](https://apify.com/chroszzz/sanitary-registry-latam/anvisa-alimentos-suplemento)
- [INVIMA — consulta por número de registro](https://apify.com/chroszzz/sanitary-registry-latam/invima-por-registro)

**Sanctions Screening**
- [Cribado de 25 nombres (OFAC + EU + UN)](https://apify.com/chroszzz/sanctions-screening/screen-25-nombres-ofac-eu-un)
- [Verificar un nombre](https://apify.com/chroszzz/sanctions-screening/verificar-un-nombre)
- [Cribar 10 empresas de LatAm](https://apify.com/chroszzz/sanctions-screening/cribar-empresas-latam)

**PubMed Search**
- [GLP-1 & obesity — PubMed articles](https://apify.com/chroszzz/pubmed-search/glp-1-obesity-articles)
- [CAR-T trials — newest articles](https://apify.com/chroszzz/pubmed-search/car-t-trials-latest)
- [Semaglutida y pérdida de peso](https://apify.com/chroszzz/pubmed-search/semaglutide-weight-loss)
- [Alzheimer — biomarcadores en sangre](https://apify.com/chroszzz/pubmed-search/alzheimer-blood-biomarkers)

**OpenAlex Search**
- [LLM & education — OpenAlex works](https://apify.com/chroszzz/openalex-search/llm-education-works)
- [GLP-1 obesity — most cited works](https://apify.com/chroszzz/openalex-search/glp1-obesity-most-cited)

**openFDA Search**
- [FDA — drug recalls Class I](https://apify.com/chroszzz/openfda-search/drug-recalls-class-i)
- [FDA — food recalls 2024](https://apify.com/chroszzz/openfda-search/food-recalls-recent)

## Input examples

`sanitary-input.json`

```json
{
  "query": "suplemento alimentar",
  "countries": ["BR"],
  "productType": "alimento",
  "status": "active",
  "maxResults": 20
}
```

`sanctions-input.json`

```json
{
  "names": ["Banco Nacional de Cuba", "Acme S.A.S.", "Viktor Petrov"],
  "threshold": 0.85,
  "maxMatchesPerName": 2
}
```

`pubmed-input.json`

```json
{
  "query": "GLP-1 obesity",
  "maxResults": 25,
  "dateFrom": "2020",
  "dateTo": "2026",
  "sort": "relevance",
  "includeAbstracts": true
}
```

`openfda-input.json`

```json
{
  "endpoint": "drug_enforcement",
  "search": "classification:\"Class I\"",
  "maxResults": 25
}
```

## Run from the API (or any Apify client)

```bash
curl -X POST "https://api.apify.com/v2/acts/chroszzz~sanitary-registry-latam/runs?token=$APIFY_TOKEN&waitForFinish=120" \
  -H 'Content-Type: application/json' \
  -d '{"query":"acetaminofen","countries":["CO"],"status":"active","maxResults":25}'
```

The results appear in the run's default dataset:
`https://api.apify.com/v2/datasets/<defaultDatasetId>/items?token=$APIFY_TOKEN&clean=true`

## Pricing

Pay-per-event (see each actor's page for current tier prices):
- **result** — one normalized record / one screened name result
- **apify-actor-start** — one charge per run start

No subscription is needed to call the actors; you only pay for the events used.

## Data sources (official open data)

- **INVIMA (Colombia)** — datos.gov.co Socrata dataset `ui32-p9f2` (*Información sobre RS y NSO
  vigentes y vencidas*).
- **ANVISA (Brazil)** — `DADOS_ABERTOS_MEDICAMENTOS.csv` and `DADOS_ABERTOS_ALIMENTO.csv` from
  [dados.anvisa.gov.br](https://dados.anvisa.gov.br/dados/).
- **OFAC SDN** — `sdn.csv` + `alt.csv` from the US Treasury.
- **EU FSD** — European Union consolidated financial sanctions list (XML).
- **UN SC** — United Nations Security Council consolidated list (XML).
- **PubMed / MEDLINE** — NCBI E-utilities (`esearch.fcgi` + `efetch.fcgi`).
- **OpenAlex** — free open scholarly index (api.openalex.org).
- **openFDA** — official U.S. FDA open API (recalls, NDC, labels, 510(k), classifications).

Every record includes a `source_url` pointing at the official dataset.

## Disclaimer

These actors are information tools built on public open data. They do not replace the
authority's own consultation, do not constitute legal advice, and are provided as-is;
always confirm critical decisions against the official source.

## License

MIT
