<img src="https://cdn.modrinth.com/data/cached_images/f7b06beba44c5d08763305f5a0c3480611610230.png" width=50%>

<br>

## Welcome to the PMWeatherAPI wiki!

> ⚠️ This API is currently experimental due to PMWeather still being in alpha. **Bugs should be expected**.
> The API will aim to stay updated with PMWeather as closely as possible.

This wiki is here to help you develop your PMWeather addon.

**This API is NOT officially endorsed by ProtoManly or any developer for PMWeather**

Make sure you only use the API version that matches your PMWeather version (e.g., `0.16.4.X` works with `PMWeather 0.16.4` but may not work with other versions).

## Adding to your project
In your `build.gradle`, add the following, where `<version>` is the version you want to target:

**PMWeather**
```groovy
repositories {
  maven {
      name = "Modrinth"
      url = "https://api.modrinth.com/maven"
  }
}

dependencies {
  implementation "maven.modrinth:protomanlys-weather:<version>-alpha"
}
```

**PMWeatherAPI**
```groovy
repositories {
  maven {
    name = "DU Maven"
    url = "https://maven.digitalunderworlds.com/snapshots/"
  }
}

dependencies {
  implementation "net.nullved:pmweatherapi:<version>"
}
```

## Next Steps
First, consider looking at the [[Addon System|The-AddonHelper-System]] (from PMWeather).

Then, look at the sidebar to see all of the features PMWeatherAPI offers.