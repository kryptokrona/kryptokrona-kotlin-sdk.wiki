To install Kryptokrona Kotlin SDK into your Maven/Gradle project we need to include the dependency:

**Maven**
```xml
<dependency>
    <groupId>org.kryptokrona</groupId>
    <artifactId>kryptokrona-core</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>

<dependency>
    <groupId>org.kryptokrona</groupId>
    <artifactId>kryptokrona-http</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>
```

**Gradle**
```gradle
dependencies {
    implementation 'org.kryptokrona:kryptokrona-core:<version>'
    implementation 'org.kryptokrona:kryptokrona-http:<version>'
}
```

**Gradle Kotlin DSL**
```kotlin
dependencies {
    implementation("org.kryptokrona:kryptokrona-core:<version>")
    implementation("org.kryptokrona:kryptokrona-http:<version>")
}
```
