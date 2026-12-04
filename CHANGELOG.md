# Changelog

## Unreleased

- [PHX-681](https://jira.skatelescope.org/browse/PHX-681)
  - [Changed] Updated Docker base images to version 1.1.6.
  - [Changed] Updated Javascript dependencies to the latest compatible versions.
  - [Removed] Unused JavaScript dependencies.
  - [Removed] Deprecated Babel 6 class properties plugin, which had a critical vulnerability.
  - [Fixed] Pinned glob and minimatch to patched versions to resolve audit findings.
  - [Fixed] Cypress e2e tests now use `expose` instead of the `Cypress.env()` API removed in Cypress 16.
  - [Removed] Unused `REACT_APP_USE_LOCAL_DATA` override from the Cypress config, as the e2e tests stub the API with `cy.intercept`.

## 0.21.0

- [PHX-636]

- [Changed] Upgraded `ska-login-page` to v2; the header now uses `AppWrapper` with login and user menu buttons.
- [Changed] Renamed the `REACT_APP_MSENTRA_*` runtime variables to `REACT_APP_AUTH_CLIENT_ID`, `REACT_APP_AUTH_AUTHORITY`, and `REACT_APP_AUTH_REDIRECT_URI`.
- [Changed] Updated API requests to obtain access tokens through the login page's `useGetToken`.
- [Removed] Unused `authConfig.js` MSAL configuration.
- [Changed] Upgraded MUI to v7, MUI X to v8, and MSAL to v5; removed unused `@mui/lab` and `@mui/x-data-grid-generator`.
- [Changed] Replaced the deprecated `ska-gui-local-storage` with a local settings context aligned with the QA display; the saved theme is kept.
- [Changed] Upgraded `ska-gui-components` to v3 with `createSKATheme`; removed the unused `MetaDataComponent` (`DataTree` no longer exists).
- [Added] `REACT_APP_I18N_DEBUG` environment variable to control i18next debug logging (off by default).
- [Changed] Upgraded the MUI GridLegacy component to the new MUI Grid component.
- [Changed] Replaced the legacy ESLint setup with ESLint 9 flat config.

- [PHX-502]

- [Removed] Data product annotation capability from the dashboard.
- [Removed] Deprecated SKA Permission API from the DPD chart.
- [Changed] Renamed the authentication environment variables to align to a generic auth provider (REACT_APP_AUTH_CLIENT_ID and REACT_APP_AUTH_TENANT_ID)

## 0.20.1

- [PHX-657]

  - [Fixed] Updated docker file and Make file to use ska-build-node:1.1.4 and ska-webserver:1.1.4 base images.

## 0.20.0

- [PHX-640]

  - [Fixed] Search now runs as the user types instead of requiring a separate add action.
  - [Fixed] Removing one of two identical search chips no longer removes both.
  - [Changed] Search components are fully typed and no longer use placeholder default values.
  - [Fixed] The search form now sits in normal page flow between the search bar and the table, so opening it pushes the table down instead of covering it.

- [PHX-624](https://jira.skatelescope.org/browse/PHX-624)

  - [Changed] Updated docs to make use of Ubuntu26.04 and Python 3.14.
  - [Changed] Updated docker file to use ska-build-node:1.1.1 and ska-webserver:1.1.1 base images.

- [PHX-620]

  - [Fixed] `MetadataCard` no longer crashes with `ReferenceError: formatLabel is not defined` when a metadata section contains both primitive and nested-object fields.

## 0.19.0

- [PHX-520](https://jira.skatelescope.org/browse/PHX-520)

  - [Changed] Fixed description bug.

- [PHX-351](https://jira.skatelescope.org/browse/PHX-351)

  - [Changed] Migrated build toolchain from Webpack to Vite; replaced CRA dev server with `vite` and `vite preview`.
  - [Changed] Replaced Jest/CRA unit test setup with Vitest using `happy-dom` and `@vitest/coverage-istanbul`; unit tests now live under `tests/vitest/`.
  - [Changed] GitLab CI pipeline updated: added dedicated `unit_tests` job (Vitest + JUnit + Cobertura), updated `test_and_coverage` to Cypress e2e only with `CYPRESS_COVERAGE=true`, and wired `artifacts.reports.coverage_report` for both jobs.

## v0.18.0

- [PHX-455](https://jira.skatelescope.org/browse/PHX-455)

  - [Changed] Helm chart PostgreSQL table names now default to empty, enabling automatic per-volume derivation in the API. Added `api.postgresql.dpdVolumeIdFile` value.
  - [Added] Status icon tooltip now shows indexing coordination state: which pod last indexed, start/completion timestamps, and files indexed count, sourced from the new `indexing.coordination_state` API field.
  - [Changed] Status icon and indexing detection updated to use the consolidated `indexing.in_progress` field from the restructured `/status` response.

- [PHX-452](https://jira.skatelescope.org/browse/PHX-452)

  - [Changed] Search is no longer in the side panel, but above the table.
  - [Changed] Updated docs images according to new layout.
  - [Changed] Updated annotations card to behave as the Metadata card on no selection.

## v0.17.0

- [PHX-453](https://jira.skatelescope.org/browse/PHX-453)

  - [Added] Operator `Select` dropdown in the search panel, populated from the selected column's `filterOperators`; available operators automatically reflect the column type (string, number, date).
  - [Added] Value input in the search panel is now type-aware: a `DateEntry` date-picker renders for `type: "date"` columns; the value field is hidden entirely for no-value operators (`isEmpty`, `isNotEmpty`).
  - [Removed] Dedicated Start Date / End Date `DateEntry` pickers removed from the search panel. Date range filters are now represented as two standard field / operator / value rows using the `date_created` field.
  - [Added] Metadata panel now shows a dedicated **SDP Flows** accordion section when the selected data product has flow data.

- [PHX-441](https://jira.skatelescope.org/browse/PHX-441)

  - [Changed] Column header tooltips: the `description` property is now injected into each `GridColDef` from the new `description` sub-object in the `/en/humanreadable` response. MUI renders built-in tooltips on hover for any column that carries a description — no custom `renderHeader` is needed.

- [PHX-424](https://jira.skatelescope.org/browse/PHX-424)

  - [Added] `MuiColumnConfig` and `MuiFilterOperator` TypeScript interfaces exported from `GetMuiDataGridConfig`, matching the enriched `/muidatagridconfig` response (`type`, `filterable`, `filterOperators` per column).
  - [Fixed] Date and dateTime columns returned by the API now have a `valueGetter` injected that coerces ISO-8601 strings to `Date` objects, resolving the MUI DataGrid runtime error _"date column type only accepts Date objects as values"_.
  - [Fixed] Fixing issues with inconsistent pagination.

- [PHX-421](https://jira.skatelescope.org/browse/PHX-421)

  - [Changed] Re-organised metadata panel with collapsible sections, configurable ordering, and always visible display

- [PHX-403](https://jira.skatelescope.org/browse/PHX-403)

  - [Added] Use selected columns default. The default is loaded from the API. Once updated locally, the updated defaults are used.

- [PHX-369](https://jira.skatelescope.org/browse/PHX-369)
  - [Added] Autocomplete for keys in search field.

## v0.16.0

- [PHX-354](https://jira.skatelescope.org/browse/PHX-354)

  - [Added] Allow for URL parameters to populate the search form on startup

## v0.15.1

- [PHX-320](https://jira.skatelescope.org/browse/PHX-320)

  - [Added] Added feedback button

- [PHX-353](https://jira.skatelescope.org/browse/PHX-353)

  - [Changed] Adjusted default indexing time out and pageSizeOptions

## v0.15.0

- [PHX-325](https://jira.skatelescope.org/browse/PHX-325)

  - [Changed] Refactored Helm chart to remove direct HashiCorp Vault dependencies from main application charts
  - [Added] Created vault-secret-sync subchart for optional Vault integration via Vault Secrets Operator
  - [Changed] Updated API and Dashboard to always use standard Kubernetes secrets instead of VaultStaticSecret CRDs
  - [Added] Simplified secret management to two options: Vault-synced secrets (via vault-secret-sync subchart) or user-managed Kubernetes secrets

- [PHX-123](https://jira.skatelescope.org/browse/PHX-123)
  - [Added] Implemented progressive data loading to display data products as they are indexed, even during long indexing operations
  - [Added] Implemented server-side sorting for MUI DataGrid.
  - [Added] IndexingStatus component with StatusIcon and IndexingStatus tooltip with API configuration details (version, metadata store, search store, SDP config status)

## v0.14.0

- [PHX-68](https://jira.skatelescope.org/browse/PHX-68)

  - [Changed] Updated API and Dashboard version to 0.14.0.
  - [Changed] Updated API template to pass an SPD Configuration DB host to the component.
  - [Changed] Updated documentation.

- [PHX-35](https://jira.skatelescope.org/browse/PHX-35)

  - [Changed] Migrated Vault config to use new method of fetching secrets.

- [PHX-18](https://jira.skatelescope.org/browse/PHX-18)
  - [Changed] Updated the documentation.

## v0.13.0

- [NAL-1341](https://jira.skatelescope.org/browse/NAL-1341)

  - [Changed] Updated AAA components to make use of the latest SKA AAA Gui components from the SKA-Login-Page.
  - [Changed] Removed the SKA Permissions API from the Helm chart. The SKA Permissions API is now installed independently and only added as a URL to the service for use by the DPD API.

- [NAL-1363](https://jira.skatelescope.org/browse/NAL-1363)
  - [Removed] Removed old references to Elasticsearch.
  - [Changed] Updated environment variables in API chart to match all variables in the API.

## v0.12.0

- [NAL-1348](https://jira.skatelescope.org/browse/NAL-1348)

  - [Changed] Updated key value search field to match structure used by MUI Data Grid and DPD API.

- [NAL-1319](https://jira.skatelescope.org/browse/NAL-1319)

  - [Added] View Data Annotations to dashboard

- [NAL-1309](https://jira.skatelescope.org/browse/NAL-1309)

  - [Changed] Made the Elasticsearch query body size configurable from environment variable SKA_DATAPRODUCT_API_ELASTIC_QUERY_BODY_SIZE via the Helm chart.
  - [Changed] Updated documentation.
  - [Changed] Updated deployment values name for the shared PVC.

- [NAL-1275](https://jira.skatelescope.org/browse/NAL-1275)

  - [Changed] Disable download button when data product has not file reference in the metadata.
  - [Changed] Moved the download button to be inline with the data product in the data grid.

- [NAL-1279](https://jira.skatelescope.org/browse/NAL-1279)
  - [Fixed] Resolved issue where the MUI DataGrid row selection did not change the selected rows color.
  - [Changed] Updated changelog to match guidelines in developer portal.
  - [Changed] Updated GUI Components library to ska-gui-components: "^2.0.21".
  - [Changed] Changed the k8s-pre-install-chart make function to only attempt to delete old deployments pvc/shared-mnl when running on the dp cluster.

## v0.11.0

- [NAL-1254](https://jira.skatelescope.org/browse/NAL-1254)
  - [Changed] Changed the unique ID of data products from the execution_block_id to a UUID. This allows sub products of an execution_block to be loaded as a separate data product on the DPD.
  - [Changed] Changed the /dataproductmetadata endpoint to expect a data products UUID instead of a execution_block_id, which is not unique in the case where there are sub products inside a data product.
  - [Changed] Updated the /download endpoint to accept either the execution_block_id or a UUID. The UUID is used to differentiate between sub products inside a data product when downloading from the dashboard. If there are more than one match for data products of an execution_block_id, they will all be downloaded when calling the endpoint with an execution_block_id.

## v0.10.0

- [NAL-1228](https://jira.skatelescope.org/browse/NAL-1228)

  - [Changed] Updated K8S_CHART_PARAMS for Gitlab pipeline deployments.
  - [Fixed] Updated env_config script to load environment variables from an .env when available.

- [NAL-1227](https://jira.skatelescope.org/browse/NAL-1227)
  - **BREAKING** [Changed] The project have now been renamed and moved out of the SDP Gitlab folder. This was done because the Data Product Dashboard is not limited to data products of SDP and it might cause confusion if the name is not more general.
  - [Changed] Update the env_config.sh script to load variables from a .env file that can be used during development.
  - [Fixed] Update the boolean data types of env variables in the project.

## v0.9.0

- [NAL-1157](https://jira.skatelescope.org/browse/NAL-1157)

  - [Changed] Updated reload behaviour to reload data products on the dashboard as they are added in the database by the API.

- [NAL-1146](https://jira.skatelescope.org/browse/NAL-1146)

  - **BREAKING** [Changed] Added the users access token to the request for data product metadata form the filterdataproducts endpoint of the DPD API.
  - [Changed] Updated the environment variable names for Elasticsearch in the API Chart.
  - [Added] Changed the default deployment of the SKA Permission API to true.

- [NAL-1145](https://jira.skatelescope.org/browse/NAL-1145)

  - **BREAKING** [Changed] Updated charts and pipeline to include env variables required for integration with PostgreSQL and ElasticSearch instances in the cluster.

- [NAL-1132](https://jira.skatelescope.org/browse/NAL-1132)

  - **BREAKING** [Changed] The DPD API have been updated to find data products based on their execution_blocks. The dashboard has been updated to request data related to execution_blocks in requests.

- [NAL-1110](https://jira.skatelescope.org/browse/NAL-1110)

  - [Added] Added SDP_DATAPRODUCT_API_ELASTIC_INDICES to environment variables to enable specification of Elasticsearch instances in deployments.

- [NAL-1115](https://jira.skatelescope.org/browse/NAL-1115)

  - [Changed] Updated Data Product API Helm chart and the values file to reflect updated environment variables required for PostgreSQL and ElasticSearch.

- [NAL-1093](https://jira.skatelescope.org/browse/NAL-1093)

  - **BREAKING** [Changed] This update refactors the data structure used by the DPD API to serve data to the MUI DataGrid component. It now aligns with the structure expected by the MUI DataGrid itself. This brings several improvements:
  - Column Filters and Pagination: You can now leverage built-in MUI DataGrid features like column filters and pagination.
  - Full API Configurability: The table can be fully configured from the API, allowing for more granular control over its behaviors.

- [NAL-1119](https://jira.skatelescope.org/browse/NAL-1119)

  - [Fixed] Removed the .env file from the Git repository and Docker file. To do this we moved all the
    environment variable declarations out of the .env file into a new file named
    'expected_env_names'. This is done to prevent confusion when deploying the docker image
    where environment variables is set by other means, as well as preventing accidental
    commits of secrets to the Git repository.

- [NAL-1105](https://jira.skatelescope.org/browse/NAL-1105)
  - [Changed] Updated documentation to include details for the configuration and use of the required shared persistent volume.

## v0.8.2

- [Fixed] [NAL-1167](https://jira.skatelescope.org/browse/NAL-1167)
  - Removed unneeded nginx default.config mount from chart, resolving issue with IPV6 when deployed with Helm.

## v0.8.1

- [Fixed] [NAL-1153](https://jira.skatelescope.org/browse/NAL-1153)
  - Added default nginx config to Docker file to resolve issue with IPV6.

## v0.8.0

- [NAL-1045](https://jira.skatelescope.org/browse/NAL-1045)

  - [Added] Addition of SKA Login with MS Entra.

- [NAL-1012](https://jira.skatelescope.org/browse/NAL-1012)

  - [Added] Addition of link to the Data Product Dashboard documentation.

- [NAL-1012](https://jira.skatelescope.org/browse/NAL-1012)

  - [Changed] Updated documentation structure.
  - [Changed] Updated the SKAO GUI components and updated all instances where it is used so that they comply with TS.
  - [Changed] Updated node image in dockerfile and gitlab pipeline.
  - [Removed] Removed OAuth2 Proxy authentication.
  - [Changed] Package dependency updates
  - [Changed] Updated components to adjust to available page size.
  - [Changed] Updated data product table to allow adjustment of column widths.

- [NAL-1012](https://jira.skatelescope.org/browse/NAL-1012)

  - [Fixed] Fixed spelling mistake in PERSISTENT_STORAGE_PATH.

- [NAL-1018](https://jira.skatelescope.org/browse/NAL-1018)
  - [Fixed] Fixed failure to load ivoa translations where the metadata contained capital letters.

## v0.7.0

- [NAL-416](https://jira.skatelescope.org/browse/NAL-416)

  - [Added] Add ability to search with multiple key/value pairs without using an Elasticsearch backend.

- [NAL-897](https://jira.skatelescope.org/browse/NAL-897)

  - [Changed] Updates all the dependencies to the latest possible.

- [NAL-936](https://jira.skatelescope.org/browse/NAL-936)

  - [Changed] Updated documentation with Elasticsearch deployment info.

- [NAL-897](https://jira.skatelescope.org/browse/NAL-897)

  - [Fixed] Added missing REACT_APP_SKA_LOGIN_APP_URL env variable on the Helm chart of the DPD.

- [NAL-934](https://jira.skatelescope.org/browse/NAL-934)
  - [Fixed] The DPD has an optional SKA-Login-Page component that is declaratively enabled/disabled from the values files. This enable condition was omitted in error in the chart, so it had no effect. This MR adds it to the template, and has some updates to the packages and webpack config.

## v0.6.2

- [Change] Add indexing status to status endpoint.

- [NAL-858](https://jira.skatelescope.org/browse/NAL-858)
  - [Fixed] Fix for load of new data products failures without a refresh.
