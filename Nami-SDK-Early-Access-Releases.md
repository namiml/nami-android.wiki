# v3.0.0-alpha.02 (July 12, 2022)

# Changelog

This is the second alpha in the 3.0.0 early access release series. Changes include includes:

- Support for next-generation campaigns supporting paywall a/b testing
- Simple, yet more powerful mechanism to present paywalls
- SDK usability improvements including easier to understand interfaces
- Updated internal API calls to latest spec for improved performance and robustness

## New Features

- N/A

## Breaking Changes

- Remove `NamiPaywallManager.registerApplicationAutoRaisePaywallBlocker`

## Enhancements

- Paywall impressions, session, and transaction events upgraded to V3 spec; will now show up in Control Center > Developer
- Updated Basic sample app to include `Refresh Entitlements` button
- Improved log message when a campaign with linked paywall is launched, but `NamiPaywallManager.renderCustomUiHandler` is not implemented

## Bugfixes

- Fix pro guard issue on CampaignRuleType
- Put class name in logging in the event json parsing fails
- Add correct value to source field when sending transaction event to Nami backend
- Handle case where a past purchased product, not configured in current Nami Control Center instance, prints a helpful log rather than 400 
improve linked paywall api by @namidan in https://github.com/namiml/sdk-android/pull/634

## Maintenance

- Rename `NamiPaywallRaiseListener` to `NamiPaywallDataProvider` to align with V3 spec
- Update Nami configure function parameter names to align with V3 spec
- Removed dead code related to V2 api spec



# v3.0.0-alpha.01 (July 6, 2022)

# Changelog

This is the first alpha in the 3.0.0 release series. Changes include includes:

- Support for next-generation campaigns supporting paywall a/b testing
- Simple, yet more powerful mechanism to present paywalls
- SDK usability improvements including easier to understand interfaces
- Updated internal API calls to latest spec for improved performance and robustness

## New Features

- Improved NamiCampaignManager and NamiPaywallManager for new style campaigns and paywalls
- Add `NamiEntitlementManager.refresh` to get latest entitlement state from Nami servers

## Breaking Changes

- Paywalls are now raised using NamiCampaignManager
  - `NamiPaywall.raisePaywall` replaced by `NamiCampaignManager.launch`

- Simplified linking device to an external account via external ID
  - `Nami.setExternalIdentifier` replaced by `NamiCustomerManager.login`
  - `Nami.clearExternalIdentifier` replaced by `NamiCustomerManager.logout`
  - `Nami.getExternalIdentifier` replaced by `NamiCustomerManager.loggedInId`
  - Added `NamiCustomerManager.isLoggedIn`
  - Removed `NamiExternalIdentifierType`
 

- Updated several interfaces for clarity
  - Renamed `NamiEntitlementManager.registerEntitlementChangeListener` to `NamiEntitlementManager.registerChangeHandler`
  - Renamed `NamiPaywallManager.registerSignInListener` to `NamiPaywallManager.registerSignInHandler`
  - Renamed `NamiPaywallManager.registerPaywallRaiseListener` to NamiPaywallManager.renderCustomUiHandler`
  
- Ability to set untrusted entitlements moving to backend API
  - Removed `NamiEntitlmentManager.setEntitlements`
  - Removed `NamiEntitlmentManager.getEntitlements`
  - Removed `NamiEntitlmentManager.clearEntitlements`
  - Removed `NamiPlatformType`

## Enhancements

- N/A

## Bugfixes

- Gracefully handle unknown (to the SDK) paywall types

## Maintenance

- Update sample apps to use new interfaces
- Migrate core API requests to Nami V3 API spec
- Update maven publish location to https://packages.namiml.com/NamiSDK/Android/
- Dependency update for building on M1 Macs