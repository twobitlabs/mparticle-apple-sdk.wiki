## Manual Installation

Follow the steps below if you'd prefer to include the SDK manually, without a dependency manager: 

1. Add [this repository](https://github.com/mParticle/mparticle-apple-sdk) as a submodule of your project:
```
git submodule add https://github.com/mParticle/mparticle-apple-sdk
```

2. Drag `mParticle-Apple-SDK.xcodeproj` into your project in Xcode

3. In Xcode navigate to the `Embedded Binaries` section under the **General** configuration tab of your project and add the `mParticle_Apple_SDK.framework`

4. Add the following required dependencies to `Linked Frameworks and Libraries`:
    * `Accounts.framework`
    * `CoreGraphics.framework`
    * `CoreTelephony.framework`
    * `Foundation.framework`
    * `libc++`
    * `libsqlite3`
    * `libz`
    * `Security.framework`
    * `SystemConfiguration.framework`
    * `UIKit.framework`

5. The following libraries should be included in your project, but can be marked as *optional*:
    * `AdSupport.framework`
    * `iAd.framework`

6. The following library is *optional*:
    * `CoreLocation.framework` \- Include it if location tracking features are needed

### Adding kits

If you would like to additionally include any kits there are several additional steps:

#### 1. Add `MPARTICLE_MANUAL_INSTALL` preprocessor macro
1. In your Xcode project, navigate to your target->Build Settings
2. Search for "GCC_PREPROCESSOR_DEFINITIONS"
3. Click the + button and add `MPARTICLE_MANUAL_INSTALL` to the list

#### 2. Navigate to the kit repository and download the latest code
1. [See here for all kit repositories](https://github.com/mparticle-integrations)
2. Each repository contains a directory ie "MParticle-Localytics", which contains the code for the kit (typically MPKitFoo.h and .m).
3. Download the latest code from step 2 and drag it into your project

#### 3. Add the underlying SDK on which the kit depends

This will typically involve downloading their framework and including it in your project along with adding any additional dependencies that don't overlap with mParticle's dependencies.

### Submitting the App Store

You will receive an error if you attempt to submit to the App Store including `Simulator/mParticle_Apple_SDK.framework` - simply swap it out for `App Store/mParticle_Apple_SDK.framework` when you're ready to submit.