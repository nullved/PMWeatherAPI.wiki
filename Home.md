<img src="https://cdn.modrinth.com/data/cached_images/f7b06beba44c5d08763305f5a0c3480611610230.png" width=50%>

<br>

## Welcome to the PMWeatherAPI wiki!

This wiki is here to help you develop your PMWeather addon.

**This API is NOT officially endorsed by ProtoManly or any developer for PMWeather**


## Adding to your project
In your `build.gradle`, add the following:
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