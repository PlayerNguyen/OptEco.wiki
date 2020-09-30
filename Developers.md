# Working with OptEco API
OptEco is using Gradle (Java Build Tools) to build itself and the patch is hosting by JitPack.io. Obviously, it'll work with Gradle & Maven.

# Import OptEco into your project
- Add the dependency into your server

**Maven**
````xml
<repositories>
    <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependency>
    <groupId>com.github.PlayerNguyen</groupId>
    <artifactId>OptEco</artifactId>
    <version>v1.6b</version>
</dependency>
````
**Gradle**
````gradle
repositories {
  maven { url 'https://jitpack.io' }
}
dependencies {
  implementation 'com.github.PlayerNguyen:OptEco:v1.6b'
}
````
# API Guide

