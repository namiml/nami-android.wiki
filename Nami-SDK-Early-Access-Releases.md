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