# Crowdin SDK in multi-module project. 
In case you have more than one module in project that uses string resources please follow instructions below. 

Before making changes in a project we need to organize files properly on `Crowdin platform`.
We suggest to keep your files in different folders for clear separation. File from main module should be in a root and other could use package name as a folder name.

![](https://i.ibb.co/Gv0gyRj/Screenshot-2020-10-13-at-14-44-48.png)
Crowdin SDK doesn't require additional steps for initialization when work in multi-module project. It should be done in main module.
When we launch application all three files from example above will be available **ONLY** from main module.
To make them accessible from different modules we need to use `context` that is wrapped by SDK. 

For that we need to add this block of code to base `Activity/Service` in other modules:

```kotlin
    override fun attachBaseContext(newBase: Context) {
        super.attachBaseContext(Crowdin.wrapContext(newBase))
    }
```
