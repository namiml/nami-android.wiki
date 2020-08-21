## v0.3.1
*August 20, 2020*

### Changelog
- Fix obfuscation issues related to `NamiCustomerManager` and `CustomerJourneyState`

## v0.3.0
*August 19, 2020*

### Changelog
- Allow ability to know when user closes a `blocking` paywall.
  - `NamiPaywallManager.didUserCloseBlockingNamiPaywall()`
  - `NamiPaywallManager.REQUEST_CODE_NAMI_PAYWALL`
  - `NamiPaywallManager.RESULT_CODE_NAMI_PAYWALL`
- Provide `currentCustomerJourneyState` via new `NamiCustomerManager` class
  - `NamiCustomerManager.currentCustomerJourneyState()`
- Provide `restore purchase` functionality via `Nami Paywall` where user would be deep linked to `Google Play` app's subscription page

## v0.2.0
*August 11, 2020*

### Changelog
- Updated `AppCompat` dependency to version `1.2.0`
- Updated `Material Design` dependency to version `1.2.0`
- Updated `Google Play Billing` dependency to version `3.0.0`
- SDK now supports `Android 11 (API level 30)`
- Renamed some properties of `NamiConfiguration` and methods of `NamiConfiguration.Builder` **(Breaking)**
- Changed `groupId` and `artifactId` of maven artifactory artifact
- Renamed `NamiSKU.product` to `NamiSKU.skuId`  **(Breaking)**
- Made all resources from SDK `private` so calling app don't accidentally use them
