### Getting SDK
You can get a distribution of our SDK through Gradle dependency that you will pull from jCenter maven repository. Just add this snippet to your `build.gradle`:
```
dependencies {
    ...
    implementation ('com.infobip:infobip-rtc:+@aar') {
            transitive = true
    }
}
```