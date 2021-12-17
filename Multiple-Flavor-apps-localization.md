In case your application has multiple flavors you also can localize each flavor using Crowdin Android SDK.

To use the Crowdin Android SDK in a multi-flavor application do the following things:

- upload to Crowdin your localization files for each flavor. It could be separated using folders or branches (recommended).
- create a different distribution for each flavor by selecting only those files that are related to this flavor.
- Create buildConfigFields in the `build.gradle`:
  
  ```gradle
  productFlavors {
    flavor1 {
        buildConfigField "String", "DISTRIBUTION", "\"<flavor1_distribution_hash>\""
    }
    flavor2 {
        buildConfigField "String", "DISTRIBUTION", "\"<flavor2_distribution_hash>\""
    }
  }
  ```
- Use the new buildConfigField in the Crowdin SDK configuration (`App.kt`):

  ```kotlin
  Crowdin.init(
      applicationContext,
      CrowdinConfig.Builder()
          .withDistributionHash(BuildConfig.DISTRIBUTION)        
          .build()
  )
  ```