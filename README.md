# hmpps-contacts-ui

[![Ministry of Justice Repository Compliance Badge](https://github-community.service.justice.gov.uk/repository-standards/api/hmpps-contacts-ui/badge?style=flat)](https://github-community.service.justice.gov.uk/repository-standards/hmpps-contacts-ui)
[![codecov](https://codecov.io/github/ministryofjustice/hmpps-contacts-ui/graph/badge.svg?token=SJ5M6R0CXZ)](https://codecov.io/github/ministryofjustice/hmpps-contacts-ui)
[![pipeline](https://github.com/ministryofjustice/hmpps-contacts-ui/actions/workflows/pipeline.yml/badge.svg)](https://github.com/ministryofjustice/hmpps-contacts-ui) [![JavaScript Style Guide](https://img.shields.io/badge/code%20style-standard-brightgreen.svg)](http://standardjs.com/)


Frontend UI to create and maintain contacts within DPS, including potential visitors and details of family and next of kin.

## Running the app
The easiest way to run the app is to use docker compose to create the service and all dependencies.

`docker compose pull`

`docker compose up`

### Dependencies
The app requires:
* hmpps-auth - for authentication
* redis - session store and token caching

### Running the app for development

To start the main services excluding the example typescript template app:

`docker compose up --scale=app=0`

Install dependencies using `npm install`, ensuring you are using `node v20`

Note: Using `nvm` (or [fnm](https://github.com/Schniz/fnm)), run `nvm install --latest-npm` within the repository folder to use the correct version of node, and the latest version of npm. This matches the `engines` config in `package.json` and the CircleCI build config.

And then, to build the assets and start the app with esbuild:

`npm run start:dev`

### Run linter

`npm run lint`

### Run tests

`npm run test`

### Running integration tests

For local running, start a test db and wiremock instance by:

`docker compose -f docker-compose-test.yml up`

Then run the server in test mode by:

`npm run start-feature` (or `npm run start-feature:dev` to run with auto-restart on changes)

And then either, run tests in headless mode with:

`npm run int-test`

Or run tests with the cypress UI:

`npm run int-test-ui`

## Feature flags

### Professional information tab

Set `FEATURE_PROFESSIONAL_INFORMATION_TAB_ENABLED=true` to enable the Professional information tab.

The flag defaults to `false`. It controls whether professional information, including a contact's employer
records and employment status, is shown in:

* the manage contact details page
* the direct contact view
* contact matching pages

Set the environment variable to `false`, or leave it unset, to hide the tab and its content. The value is matched
as lowercase `true`; other values disable the feature. The setting can also be changed in `feature.env` for local
integration-test runs.

### Other feature and service toggles

| Variable | Default / example | Purpose |
| --- | --- | --- |
| `FEATURE_CHANGE_CONTACT_NAME_ENABLE_DATE` | `2023-11-01` in `feature.env` | ISO date from which contact name-change history can be shown. The change-history cards remain available, and this value also controls the warning that changes before the date are not shown. |
| `AUDIT_ENABLED` | `false` | Enables audit event publishing. When enabled, audit queue settings must be supplied. |
| `REDIS_ENABLED` | `false` | Enables Redis-backed sessions and token caching. When disabled, the app uses local/in-memory behavior where configured. |
| `REDIS_TLS_ENABLED` | `false` | Enables TLS for the Redis connection. |
| `TOKEN_VERIFICATION_ENABLED` | `false` | Enables token verification for requests. |
| `COMMON_COMPONENTS_ENABLED` | `true` in deployed environments | Enables shared DPS/common component integration used by the UI. |

Boolean toggles such as `AUDIT_ENABLED`, `REDIS_ENABLED`, `REDIS_TLS_ENABLED`, and `TOKEN_VERIFICATION_ENABLED`
are enabled only when the environment variable is exactly lowercase `true`. Keep the values consistent across
`feature.env`, Helm environment settings, and the deployment environment for the target environment.

## Generating types
You can re-generate the hmpps-contacts-api types with

`/scripts/generate-hmpps-contacts-api-types.sh`

## Change log

A changelog for the service is available [here](./CHANGELOG.md)
