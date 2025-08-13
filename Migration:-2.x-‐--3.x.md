# Summary

The jump from 2.x to 3.x is for the most part a change in internal structure to bring it more in line with other HMPPS Typescript libraries, it does however contain breaking changes to make the libraries usage clearer as well as bringing it more in line.

## What's changed

* We export as a module thats packaged via rollup
* Dependent libraries have been updated
* API Clients now use the [`@ministryofjustice/hmpps-rest-client`](https://www.npmjs.com/package/@ministryofjustice/hmpps-rest-client) library
  * As a result, middleware no longer requires certain environment variables to be defined but now requires valid API Configs to be passed in
  * Middleware setup now also requires authentication clients from the [`@ministryofjustice/hmpps-auth-clients`](https://www.npmjs.com/package/@ministryofjustice/hmpps-auth-clients) library to be passed in

## Migrating

