### Description

Crowdin SDK Controls - UI widget for easy access to the main features of the Crowdin SDK. The component can be drag-and-dropped to any position of a device's screen, and it has two states: 

collapsed (simple icon)     |  expanded
:-------------------------:|:-------------------------:
<img src="https://github.com/crowdin/mobile-sdk-android/blob/4e64d8e8b47179d07bb98f78f4af4e5c406ed6c4/screenshots/crowdin_controls_collapsed.png" width="250" height="500" />  |  <img src="https://github.com/crowdin/mobile-sdk-android/blob/4e64d8e8b47179d07bb98f78f4af4e5c406ed6c4/screenshots/crowdin_controls_expanded.png" width="250" height="500" />

The expanded state provides the following action buttons:

- Log In/Out: launch authorization flow or clear user authorization data on logout.
- Real-time preview Enable/Disable: open/close connection that is required to work with Crowdin editor.
- Capture screenshots: capture a screenshot of the current screen with all tags and upload it to Crowdin.
- Reload Translations:
    - Real-Time-Preview ON: it will fetch the latest translations from Crowdin and apply changes to UI.
    
    - Real-Time-Preview OFF: it will fetch the content from distribution (it won't update UI instantly. Translations will be updated on the next application load or Activity change).


### Installation

Add it in your root build.gradle at the end of repositories:

```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

Add the dependency:

```gradle
dependencies {
    implementation 'com.github.crowdin.mobile-sdk-android:controls:1.4.3'
}
```

### Initialization

Add this line to your base Activity onCreate method:

   <details>
   <summary>Kotlin</summary>
 
   ```kotlin
   override fun onCreate(savedInstanceState: Bundle?) {
       super.onCreate(savedInstanceState)
       initCrowdinControl(this)
   }
   ```
   </details>
   
   <details>
   <summary>Java</summary>
 
   ```java
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       CrowdinControlUtil.initCrowdinControl(this);
   }
   ```
   </details>
   
Call `destroy` method to hide the control component. Also, you can do it by clicking on the close image button.

   <details>
   <summary>Kotlin</summary>
 
   ```kotlin
   override fun onDestroy() {
       super.onCreate(savedInstanceState)
       destroyCrowdinControl(this)
   }
   ```
   </details>

   <details>
   <summary>Java</summary>
 
   ```java
   @Override
   protected void onDestroy() {
       super.onDestroy();
       CrowdinControlUtil.destroyCrowdinControl(this);
   }
   ```
   </details>

Starting from Android M - `Display over other apps` permission is required. You will be redirected to settings automatically. To handle result properly, please add the next lines to your Activity class:
   
   <details>
   <summary>Kotlin</summary>
 
   ```kotlin
   override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        onActivityResult(this, requestCode)
   }
   ```
   </details>

   <details>
   <summary>Java</summary>

   ```java
   @Override
   protected void onActivityResult(int requestCode, int resultCode, Intent data) {
       super.onActivityResult(requestCode, resultCode, data);
       CrowdinControlUtil.onActivityResult(this, requestCode);
   }
   ```
   </details>

### Notes
1. Starting from Android M - Display over other apps permission is required. You will be redirected to settings automatically.

<img src="https://github.com/crowdin/mobile-sdk-android/blob/docs/screenshots/sdk_controls_display_over_other_apps.png?raw=true" width="250" height="500" />  |  <img src="https://github.com/crowdin/mobile-sdk-android/blob/docs/screenshots/sdk_controls_allow_display_over_apps.png?raw=true" width="250" height="500" />