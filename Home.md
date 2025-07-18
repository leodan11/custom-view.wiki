This chapter covers the basic setup for using this library.

## Add dependency

As a first step, add a dependency to this library to your project. How to do that is described in the [usage](https://github.com/leodan11/CustomView#gradle) section of this repository. Gradle is the recommended way of using this library as a dependency.

- Step 1. Add the JitPack repository to your build file.

Add it in your root build.gradle at the end of repositories:

 ```kotlin
repositories {
  maven(url = "https://jitpack.io")
}
```

- Step 2. Add the dependency

```kotlin
dependencies {
  val custom_version = "x.x.x"

  implementation("com.github.leodan11.custom-view:core:$custom_version")  // Mandatory
  // Optional
  implementation("com.github.leodan11.custom-view:module:$custom_version")
}
```

## Use

Once you've completed the setup, you're ready to use the components. [Let's get started!](https://github.com/leodan11/custom-view/wiki/Getting-Started)