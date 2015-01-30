## Why Crosswalk Project Lite might matter to you
For smaller applications, an increased size of approx 20MB might share off some users. As these users often don't depend on advanced features such as WebRTC, Crosswalk Lite attempts to make some hard cuts, bringing you a smaller redistributable runtime, while still having most common features available.

In the end what Crosswalk version you choose, depends on your exact needs, and we are very welcome to listen to input on your exact requirements.

Some quick facts:
* Crosswalk Lite is approximately half the size of the regular Crosswalk
* Crosswalk Lite is Android only and doesn´t support shared mode ([info](https://crosswalk-project.org/documentation/getting_started/run_on_android.html))
* This leaves around 40MB for application data, due to Google Play stores 50M limit
* Supports x86, x86_64, ARM and ARM64
* Crosswalk Lite is an experiment; it doesn't have the level of support (incl QA) as the main project and we reserve the right to abandon it in the future

Long term, we would like to improve Chromium, Blink and Crosswalk to modularize its features, so that specific features (like WebRTC) can be turned on at the time the users build an APK.

## Join the project

Crosswalk Lite is a developed separately from Crosswalk, though we will consider backporting relevant patches to Crosswalk proper.

* Uses a separate branch and has separate binary releases
* Features which are cut off are evaluated closely by the team and users are encouraged to provide feedback here
* Code reviews and contribution model is the same as for Crosswalk
* Currently the project does not follow canary/beta/stable channels like the main project
* Release cycles are 12-week - or on-request.

## Getting started
<ol>
<li>
  <p>Basically, Crosswalk Lite will keep exact same usage as Crosswalk project.</p>
</li>

<li>
 <p>There is a UI change when first-time run app like this:</p>
 <p><img src='https://crosswalk-project.org/assets/crosswalk-lite-uncompress-dialog.png'></p>
</li>
</ol>

### Embedded mode
* Download URL: https://download.01.org/crosswalk/releases/crosswalk/android/lite/canary/VERSION/crosswalk-lite-VERSION.zip 
* Document: Same as https://crosswalk-project.org/documentation/getting_started.html

### Embedding API
* Download URL:
 * x86: https://download.01.org/crosswalk/releases/crosswalk/android/lite/canary/VERSION/x86/crosswalk-lite-webview-VERSION-x86.zip
 * arm: https://download.01.org/crosswalk/releases/crosswalk/android/lite/canary/VERSION/arm/crosswalk-lite-webview-VERSION-arm.zip
* Document: Mostly same with https://crosswalk-project.org/documentation/embedding_crosswalk.html except new interface `onXWalkReady()`
* New API `org.xwalk.core.XWalkActivity.onXWalkReady()`
  * This API is introduced by for the purpose of do XWalkView related things after Crosswalk environment is available to use. Crosswalk environment is not available under two scenarios:
    * Shared mode: Need download from app store like Google Play
    * Crosswalk Lite: The libxwalkcore.so is compressed with lzma, need to decompress it first.
  * Changes need to be adapt this new API:
    * `XWalkView` initialized code moved from `onCreate()` to `onXWalkReady()`.
    * Activity should inheriate from `org.xwalk.core.XWalkActivity` instead of `android.app.Activity`.
    * In `AndroidManifest.xml`, `android:name` should change to `org.xwalk.core.XWalkApplication`.
    * Example: [crosswalk-test-suite PR #1720](https://github.com/crosswalk-project/crosswalk-test-suite/pull/1720):
  * Note: This new API will be introduced to Crosswalk 12 as well, [Crosswalk PR 2780](https://github.com/crosswalk-project/crosswalk/pull/2780) is for that. This means the special changes is not needed anymore when Crosswalk Lite do next rebase.

### Cordova
* Download URL:
 * x86: https://download.01.org/crosswalk/releases/crosswalk/android/lite/canary/VERSION/x86/crosswalk-lite-cordova-VERSION-x86.zip
 * arm: https://download.01.org/crosswalk/releases/crosswalk/android/lite/canary/VERSION/arm/crosswalk-lite-cordova-VERSION-arm.zip
* Document:
 * Freash-new app based on Crosswalk Lite Lite: Same as https://crosswalk-project.org/documentation/cordova.html
 * Migrate app from Cordova-crosswalk mainline build(canary/beta/stable):
   * Apply the change to `AndroidManifest.xml` as embedding API, `android:name` should change to `org.xwalk.core.XWalkApplication`. Other part, same as https://crosswalk-project.org/documentation/cordova.html
 * Migrate app from upstream Cordova:
   * Besides https://crosswalk-project.org/documentation/cordova/migrate_an_application.html, the above changes for embedding API should be applied.

## How to contribute
Expect the branch, no other difference compard with Crosswalk mainline developing, please refer to https://crosswalk-project.org/contribute/
```
gclient config --name=src/xwalk \
  git://github.com/crosswalk-project/crosswalk.git@origin/crosswalk-lite
```