# v2.0.1 (July 24, 2022)

# Changelog

Our 2.0.1 release contains a bug fix for a crash observed on some devices.

## Bugfixes

- Guard against crash in session end detection when SDK is not initialized

# v2.0.0 (March 4, 2022)

# Changelog

Our 2.0.0 release contains several big updates including:

- Localization of paywalls for multi-language support
- Support for upgrades and downgrades of subscription purchases
- One time purchase support for both consumables and non-consumables
- Various other updates noted below

## Breaking Changes

- Minimum Android SDK changed from 21 to 26 (Android 8.0)
- Breaking changes if you use linked paywall:
  - `NamiPaywall.formattedSkus` has been replaced with `NamiPaywall.namiSkus`
  - `NamiPaywall.privacyPolicy` and `NamiPaywall.tosLink` has been removed, and move to one deeper object `NamiPaywall.legalCitations`. `privacyPolicy` is now `privacyText`
  - `NamiPaywall.getFooterText()` method has been renamed and moved to extension method of `LegalCitations`. It's now called `getLinkifiedLegalCitations`
  - Display options such as `signInControl, restoreControl and allowClosing,useBottomOverlay` has been moved from `NamiPaywall` to one deeper object `NamiPaywall.displayOptions`
- `NamiAnalyticsKeys.CAMPAIGN_TYPE` has been removed

## New Features

- Added support for one-time purchases
- Execute a SKU change for an upgrade or downgrade any time a new purchase is made where the granted entitlements are an exact match to an already active purchase
- Added customer journey state change callback, `registerCustomerJourneyChangedListener`
- New enum for supported language codes `NamiLanguageCode`
- `NamiConfiguration` now has a new member `namiLanguageCode` which is nullable and of type enum `NamiLanguageCode`. If set, fetches paywalls in the specified language
- `NamiPaywall` now has a new member `localeConfig` of type `LocaleConfig`, which contains data for localizing buttons on the paywall UI
- Added support for paywall styles for SKU sub display text.  Includes new style variables for linked paywalls `sku_sub_display_text_color`, `sku_sub_display_text_shadow_radius﻿`, `sku_sub_display_text_shadow_color﻿`

## Enhancements

- Acknowledge pending purchases on every app resume 
- Accessibility: Improved TalkBack capabilities for text to speech on Nami paywalls

## Bugfixes

- Fixed issue where there could be multiple connections to Play Billing, resulting in duplicated API calls to Nami servers.  There was no impact to customer apps from the extra calls.

## Maintenance

- Upgraded to Google Play Billing 4.0.0
- Upgraded various dependency versions

# v1.2.1 (June 2, 2021)

# Changelog

## Bugfixes

- In some situations, paywall smart text processing could cause a crash from a `DateParseException`
- success and failure objects in `preparePaywallForDisplay` were obfuscated

# v1.2.0 (May 20, 2021)

**Note this version has been removed from Maven, please use v1.2.1**

## Changelog

### Added

- Support for Paywall Smart Text in paywalls
- `NamiSKU` now has three new fields => `name`, `displayText` and `displaySubText`
- New methods with signature `NamiPaywallManager.processSmartText()`. **This methods injects proper values from `NamiSKU` or `NamiSKUs` in provided `smart text` and returns a final processed text.** For example, `${sku.price}` would be converted to `$1.99` while taking the price value from given `sku`.
- Proper error handling and logging for purchase flow related errors
- new version of `preparePaywallForDisplay` with single argument `result`callback
- added `PLAY_BILLING_NOT_AVAILABLE` error type to `PreparePaywallError` returned by `preparePaywallForDisplay` if the SDK is not connected to Google Play Billing (and would not be able to fetch SKU data or process a purchase)

### Deprecated

- `preparePaywallForDisplay` method that has a callback with arguments `success` and `error`

### Improvements

- Redesigned parts of API interface to be easier to use from Java

# v1.1.1 (March 11, 2021)

## Changelog

### Added

- New method `NamiPaywallManager.preparePaywallForDisplay()` has been added to prepare paywall before raising it. `NamiPaywallManager.raisePaywall()` should ideally be called only after confirming a success from callback via this new method. **This method helps you ensure that all data is available for the paywall before displaying it**
- New enum `PreparePaywallError` which gets return via callback with `NamiPaywallManager.preparePaywallForDisplay()`

### Changed

#### Non-breaking Changes

- `NamiPaywallManager.canRaisePaywall()` has been deprecated. Please replace its usage with `NamiPaywallManager.preparePaywallForDisplay()`
- `Kotlin` version updated to `1.4.31`

# v1.0.1 (February 23, 2021)

## Changelog

### Added

- `FormattedSku` now provided `skuId` which is reference id of the SKU

### Changed

#### Non-breaking Changes

- Dependencies updated. Important ones are listed below,
  - `Okhttp` version updated to `4.9.0`
  - `Kotlin` version updated to `1.4.30`

# v1.0.0 (February 9, 2021)

## Changelog

### Added

- `NamiPaywall` has a two new attributes (members),
  - `formattedSkus` - List of `FormattedSku` objects which provides Skus and associated properties like `featured`. **Note** that order of the skus in list matches the order set in the Nami Control Center
  - `useBottomOverlay` - A boolean flag to denote whether paywall has enabled or disabled use of bottom overlay on paywall UI via Nami Control Center
- `NamiPaywallManager.raisePaywall(String, Activity)` - New method to raise paywall via a particular Developer Paywall ID

### Changed

#### Breaking Changes

- `NamiMLManager.coreAction(List<String>)` method has been removed. Same method that takes single action `String` is still available

#### Improvements / Behavioural Changes

- Nami's Paywall design has been revamped for better usability, performance and better usage of screen space
- Nami's Paywall has been restricted to portrait mode only
- Update Google Play Billing library to version `3.0.2`

### Demo apps

- `BasicLinked` demo app has been updated with new paywall design just to showcase another idea of paywall UI building
# v0.5.0 (November 19, 2020)

## Changelog

### Added

- `NamiPaywall` has a new paramater `styleData` which provides `PaywallStyleData` object that contains styling data for particular paywall as configured on `Nami Control Center`
- Version of `NamiMLManager.enterCoreContent`, `NamiMLManager.exitCoreContent` and `NamiMLManager.coreAction` methods which takes a single `String` instead of `List`
- New helper method `generateButtonLabelForPaywall` added in `NamiSKU` to generate paywall button label. You may use this to display text on SKU buttons on a linked paywall
- Support for custom paywall styling based on how it's defined on `Nami Control Center`. Note that this only applies to `Nami` type paywall.

### Changed

#### Breaking Changes

- Renamed callback registration methods and lambda inputs to follow a standard across the SDK
  - `registerAnalyticsHandler` --> `registerAnalyticsListener`
  - `registerApplicationSignInProvider` --> `registerSignInListener`
  - `registerApplicationPaywallProvider` --> `registerPaywallRaiseListener`
  - `registerPurchasesChangedHandler` --> `registerPurchasesChangedListener`
  - Related typealias renamed,
    - `NamiSignInProvider` --> `NamiSignInListener`
    - `NamiAnalyticsCallback` --> `NamiAnalyticsListener`
    - `NamiPurchaseResponseCallback` --> `NamiPurchaseResponseListener`
- `NamiSKU` object has been overhauled, and it now contains reference of [SkuDetails](https://developer.android.com/reference/com/android/billingclient/api/SkuDetails) from Play Billing associated with given `NamiSKU`
- `NamiSKU` is no longer a `Parcelable` object
- `NamiPurchaseManager.getSkuDetails()` static method has been removed as now each `NamiSKU` contains related `SkuDetails` object
- `NamiPurchaseSource` enum has been moved to `com.namiml.paywall` package and refactored to simply it.
- `NamiEntitlement` has been refactored to make its properties immutable
- `SKUType` enum renamed to `NamiSKUType`
- `SubscriptionPeriod` enum has been made private

#### Improvements / Behavioural Changes

- `Entitlement` state is now maintained properly so app can request and get active entitlements even in offline mode
- `registerPaywallRaiseListener` now provides sorted list of `NamiSKU` according to their priority defined on `Nami Control Center` so if you've a linked paywall then you no longer need to sort the SKU before displaying them
- `NamiPurchaseResponseListener` only gets invoked while user is in purchase flow

# v0.4.0 (August 25, 2020)

## Changelog

- **Improvement**: `NamiEntitlementChangeListener` now only gets triggered when there is in fact a change of entitlement takes place.
- **Improvement**: `NamiPurchaseResponseCallback` now only gets triggered while user is in the Google billing purchase flow.
- **Improvement**: Documentation to clearly mention that `NamiEntitlementChangeListener` would return only `active` entitlements

# v0.3.1 (August 20, 2020)

## Changelog

- Fix obfuscation issues related to `NamiCustomerManager` and `CustomerJourneyState`

# v0.3.0 (August 19, 2020)

## Changelog

- Allow ability to know when user closes a `blocking` paywall.
  - `NamiPaywallManager.didUserCloseBlockingNamiPaywall()`
  - `NamiPaywallManager.REQUEST_CODE_NAMI_PAYWALL`
  - `NamiPaywallManager.RESULT_CODE_NAMI_PAYWALL`
- Provide `currentCustomerJourneyState` via new `NamiCustomerManager` class
  - `NamiCustomerManager.currentCustomerJourneyState()`
- Provide `restore purchase` functionality via `Nami Paywall` where user would be deep linked to `Google Play` app's subscription page

# v0.2.0 (August 11, 2020)

## Changelog

- Updated `AppCompat` dependency to version `1.2.0`
- Updated `Material Design` dependency to version `1.2.0`
- Updated `Google Play Billing` dependency to version `3.0.0`
- SDK now supports `Android 11 (API level 30)`
- Renamed some properties of `NamiConfiguration` and methods of `NamiConfiguration.Builder` **(Breaking)**
- Changed `groupId` and `artifactId` of maven artifactory artifact
- Renamed `NamiSKU.product` to `NamiSKU.skuId`  **(Breaking)**
- Made all resources from SDK `private` so calling app don't accidentally use them
