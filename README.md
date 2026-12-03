# Cenit API specifications

API v3 is Cenit's versioned HTTP API. The [v3 OpenAPI contract](spec/v3/openapi.yaml)
covers scoped OAuth Bearer authentication, generic records, and resource actions
such as ingestion, file transfer, task retry, managed tokens, and collection portability.

The [published API reference](https://cenit-io.github.io/api-specs) also hosts the
v2 reference for historical releases.

## Historical v2 specification structure

### 1) Generic API v2 contract

Document the shared route patterns and common headers/parameters for:

- `/api/v2/{namespace}/{model}`
- `/api/v2/{namespace}/{model}/{id}`
- `/api/v2/public/{model}`

This section describes the API contract in previous releases.

### 2) Key built-in DataType models

Provide explicit path coverage for selected built-in setup resources already represented in this repo:

- `Setup::JsonDataType`
- `Setup::Flow`
- `Setup::Connection`
- `Setup::ConnectionRole`
- `Setup::Algorithm`
- `Setup::RubyParser`
- `Setup::RubyConverter`
- `Setup::RubyTemplate`
- `Setup::PlainWebhook`
- `Setup::BasicAuthorization`

Add the remaining built-in `Setup::*` models explicitly called by UI API code:

- `Setup::Application`
- `Setup::Collection`
- `Setup::DataType`
- `Setup::Template`
- `Setup::Task`
- `Setup::ConverterTransformation`
- `Setup::ParserTransformation`
- `Setup::UpdaterTransformation`
- `Setup::CrossSharedCollection`
- `Setup::User`
- `Setup::Account`

These paths live under `/Users/sanchojaf/Documents/cenit-io/api-specs/spec/paths`, with progress tracked in the gap checklist.

### 3) Custom Data Type examples

Include practical examples showing how a tenant-defined Custom Data Type is consumed via the generic API routes:

- list records
- create record
- update record
- delete record

Examples should demonstrate payload shape, auth headers, and common query parameters.

## Current completeness status

- Route-by-route coverage tracking is maintained in:
  - `/Users/sanchojaf/Documents/cenit-io/api-specs/spec/V2_ROUTE_GAP_CHECKLIST.md`
- Current OpenAPI files represent a strong built-in setup-model baseline, with generic/custom API layers still being expanded.

## Working on specification
### Install

1. Install [Node JS](https://nodejs.org/)
2. Clone repo and run `npm install` in the repo root

### Usage

#### Start local docs preview:

```bash
npm start
```

#### Build `web_deploy` (static site + bundled OpenAPI YAML/JSON):

```bash
npm run build
```

#### Validate/lint OpenAPI:

```bash
npm test
```

#### Validate/lint OpenAPI v3:

```bash
npm run test:v3
```

### Notes

- This repo now uses **Redocly CLI** (`@redocly/cli`) for linting/bundling/preview.
- `spec/openapi.generated.yaml` is generated from split files:
  - `spec/openapi.yaml` (base metadata)
  - `spec/paths/*.yaml`
  - `spec/components/**.yaml`
- API v3 draft lives at:
  - `spec/v3/openapi.yaml`
  - checklist: `spec/V3_ROUTE_GAP_CHECKLIST.md`
- Local docs preview supports `?spec=v3`:
  - `http://localhost:8080/?spec=v3`
