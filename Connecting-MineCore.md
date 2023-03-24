To connect MineCore to the plugin via Maven, you need to write the following in your build system:

### Maven

```xml
<repositories>
  <repository>
    <id>minecore</id>
    <url>https://repo.kiinse.me/releases</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>kiinse.me.plugins.minecore</groupId>
    <artifactId>minecore-core</artifactId>
    <version>ENTER_VERSION_HERE</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

### Gradle

```groovy
 repositories {
    maven {
        url "https://repo.kiinse.me/releases"
    }
}

dependencies {
    compileOnly 'kiinse.me.plugins.minecore:minecore-core:ENTER_VERSION_HERE'
}
```