#4.10.1
* Removed the unused Kotlin Gradle Plugin from the Java-only Android wrapper to resolve Flutter's built-in Kotlin compatibility warning.
* Updated the Adivery Android SDK to 4.10.1. Ad requests recover after temporary connectivity failures, and network stream lookups are safe during concurrent list updates.

#4.10.0
* Updated the Adivery Android SDK to 4.10.0, the stable release of the 4.10.0 line. Apps on `adivery: ^4.9.0` now pick it up.
* Includes everything from 4.10.0-alpha.1 to 4.10.0-alpha.3: the OfferWall format, `AdiveryPlugin.setUserId()`, native ads that wait for their icon and image, host fallbacks during SDK initialization, and crash fixes.
* No API changes since 4.10.0-alpha.3. The SDK's initialization fallback hosts are now jamssp.yektanet.ir and jamssp.yektanet.com.

#4.10.0-alpha.3
* Updated the Adivery Android SDK to 4.10.0-alpha.3 (pre-release: apps on `adivery: ^4.9.0` must opt in explicitly).
* Native ads now finish downloading their icon and image before `onAdLoaded` is called, so they no longer load without them. If a download fails or takes more than 10 seconds, the ad is still delivered, without that image.
* SDK initialization now falls back through several Adivery hosts when the first one can't be reached.
* Fixes for several SDK crashes reported in production.

#4.10.0-alpha.2
* Added `AdiveryPlugin.setUserId(userId)`, which passes your app's user ID to the Adivery SDK.
* Still uses the Adivery Android SDK 4.10.0-alpha.1 (no new SDK release; this version only adds `setUserId`).

#4.10.0-alpha.1
* Updated the Adivery Android SDK to 4.10.0-alpha.1 (pre-release: apps on `adivery: ^4.9.0` must opt in explicitly).
* Added the OfferWall ad format: `AdiveryPlugin.prepareOfferWallAd(placementId)`, shown with the existing `AdiveryPlugin.isLoaded()` / `AdiveryPlugin.show()`.
* Added the `onOfferWallLoaded`, `onOfferWallShown`, `onOfferWallClicked`, `onOfferWallClosed` and `onOfferWallMissionRewarded(placement, currency, rewardAmount)` listener parameters to `AdiveryPlugin.addListener()`.
* An OfferWall is not prefetched again after it closes: call `prepareOfferWallAd()` again before showing it next time.
* Fixed native ad load/show failures never reaching the `NativeAd` `onError` callback.
* Fixed `NativeAd.destroy()` throwing an error.

#4.9.0
* Added support for showing two sequential rewarded ads.

#4.8.8
* fixed issue with opening Bazaar app on the AppOpen ads

#4.8.7
* Fixed bug in starting intents .
* Improved build configuration by adding new ProGuard settings.
* Fixed some bugs related to publishers.
* Added SDK version to ad-analytics to analyze data by SDK version.

#4.8.6
* add App Open ads

#4.8.5
* fixed issue with opening Bazaar modal on the app page
* fixed issue with SDK version not being sent to the server
* removed support for Optimize

#4.8.4
* add mintegral mediation
* fix some bugs and do improvements

#4.2.10
* fix native ad method channels

#4.2.9
* fix native ad issues
* update to lates sdk version

#4.2.0
* update to latest adivery sdk
* improve video ads
* fix bugs

#4.1.4
* update to latest sdk version
* support for 2 more ad networks
* fix network request rate

#4.1.0
* update to latest Adivery SDK
* add support to 3 more ad networks
* fix sdk request rate
* update video ads layout

# 4.0.5
* fix crash on native loadAd.

# 4.0.4
* fix crash on apps that have background service.

# 4.0.3
* fix crash on projects without androidX.

# 4.0.2
* fix admob banner

# 4.0.1
* migrate to null safety

## 4.0.0
* Auto reload ads
* Simple implementation and callbacks
* Bug fix
* Update to Adivery SDK version 4.0.0

## 3.4.0
* Update to version 3.4.1 of adivery
* Fix requesting ads multiple times

## 3.3.0
* Updated to version 3.3.2 of adivery
* Fix versioning that matches adivery sdk versioning.

## 1.0.3

* Updated to latest Adivery SDK
* Removed record impression methon from native ad

## 1.0.2

* Fix plugin's record impression on native ad

## 1.0.1

* Fix plugin's context passing issue

## 1.0.0

* Adivery in flutter projects
* BannerAd
* InterstitialAd
* RewardedAd
* NativeAd
