# Summary

The jump from 2.x to 3.x is for the most part a change in internal structure to bring it more in line with other HMPPS Typescript libraries, it does however contain breaking changes to make the libraries usage clearer as well as bringing it more in line.

**Example migration**

https://github.com/ministryofjustice/hmpps-prisoner-profile/pull/1173

# What's changed

* We export as a module thats packaged via rollup
* Dependent libraries have been updated
* API Clients now use the [`@ministryofjustice/hmpps-rest-client`](https://www.npmjs.com/package/@ministryofjustice/hmpps-rest-client) library
  * As a result, middleware no longer requires certain environment variables to be defined but now requires valid API Configs to be passed in
  * Middleware setup now also requires authentication clients from the [`@ministryofjustice/hmpps-auth-clients`](https://www.npmjs.com/package/@ministryofjustice/hmpps-auth-clients) library to be passed in

# Migrating

## Pre-requisite requirement changes

### Additional dependencies

It is recommended that you add both of the following as dependencies as types/classes from each are required:
* [`@ministryofjustice/hmpps-auth-clients`](https://www.npmjs.com/package/@ministryofjustice/hmpps-auth-clients) 
  * ⚠️ If you have not implemented this library before, it is important to note that when API errors are now thrown from this package the error will have the status in the `error.responseStatus` as opposed to the `error.status`. This will require changes to your error handler if you do not already handle these correctly. An implemention of this change can be seen in the example migration above.
* [`@ministryofjustice/hmpps-rest-client`](https://www.npmjs.com/package/@ministryofjustice/hmpps-rest-client)


### API Configs

_It is likely you already have API configs defined as such following if you are following the typescript template and are only required to ensure you have the relevant ones defined._

Depending on what middleware you wish to use you are required to have the following [API Configs](https://github.com/ministryofjustice/hmpps-typescript-lib/blob/main/packages/rest-client/src/main/types/ApiConfig.ts) passed into the middleware.

* [Component API](https://github.com/ministryofjustice/hmpps-micro-frontend-components) - required for `getFrontendComponents`
* [Prison API](https://github.com/ministryofjustice/prison-api) - required for `retrieveCaseLoadData` 
* [Allocations API](https://github.com/ministryofjustice/keyworker-api) - Required for `retrieveAllocationJobResponsibilities`

## Middleware changes

Two major changes have happened to the middleware: 

* They are imported via the module directly now
* They now require more configuration to be explicitly passed in rather than defined elsewhere and implicitly used

### **`getFrontendComponents`**

2.x

```typescript
import dpsComponents from '@ministryofjustice/hmpps-connect-dps-components'

app.get(
  standardGetPaths,
  dpsComponents.getPageComponents({
    logger,
    includeSharedData: true,
    dpsUrl: config.serviceUrls.digitalPrison,
  }),
)
```

3.x

```typescript
import { getFrontendComponents } from '@ministryofjustice/hmpps-connect-dps-components'

app.get(
  standardGetPaths,
  getFrontendComponents({
    logger,
    authenticationClient: new AuthenticationClient(config.apis.hmppsAuth, logger, services.dataAccess.tokenStore),
    componentApiConfig: config.apis.componentApi,
    dpsUrl: config.serviceUrls.digitalPrison,
    requestOptions: { includeSharedData: true },
  }),
)
```

* The import has changed to specifically import the middleware
* It now requires an authentication client to be created and passed in
* API config is no longer inferred from environment variables and instead is passed in with the `componentApiConfig` property
* Request options are now in their own property

### **`retrieveCaseLoadData`**

2.x

```typescript
import dpsComponents from '@ministryofjustice/hmpps-connect-dps-components'

app.use(dpsComponents.retrieveCaseLoadData({ logger }))
```

3.x

```typescript
import { retrieveCaseLoadData } from '@ministryofjustice/hmpps-connect-dps-components'

app.use(
  retrieveCaseLoadData({
    logger,
    authenticationClient: new AuthenticationClient(config.apis.hmppsAuth, logger, services.dataAccess.tokenStore),
    prisonApiConfig: config.apis.prisonApi,
  }),
)
```

* The import has changed to specifically import the middleware
* It now requires an authentication client to be created and passed in
* API config is no longer inferred from environment variables and instead is passed in with the `prisonApiConfig` property


### **`retrieveAllocationJobResponsibilities`**

2.x

```typescript
import dpsComponents from '@ministryofjustice/hmpps-connect-dps-components'

app.use(dpsComponents.retrieveAllocationJobResponsibilities({ logger }))
```

3.x

```typescript
import { retrieveAllocationJobResponsibilities } from '@ministryofjustice/hmpps-connect-dps-components'

app.use(
  retrieveAllocationJobResponsibilities({
    logger,
    authenticationClient: new AuthenticationClient(config.apis.hmppsAuth, logger, services.dataAccess.tokenStore),
    allocationsApiConfig: config.apis.allocationsApi,
  }),
)
```

* The import has changed to specifically import the middleware
* It now requires an authentication client to be created and passed in
* API config is no longer inferred from environment variables and instead is passed in with the `allocationsApiConfig` property
