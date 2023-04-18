To install Kryptokrona Kotlin SDK into your Maven/Gradle project we need to include the dependency:

**Maven**
```xml
<dependency>
    <groupId>org.kryptokrona.sdk</groupId>
    <artifactId>kryptokrona-core</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>

<dependency>
    <groupId>org.kryptokrona.sdk</groupId>
    <artifactId>kryptokrona-http</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>

<dependency>
    <groupId>org.kryptokrona.sdk</groupId>
    <artifactId>kryptokrona-crypto</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>

<dependency>
    <groupId>org.kryptokrona.sdk</groupId>
    <artifactId>kryptokrona-util</artifactId>
    <version>enter-version-here</version>
    <scope>implementation</scope>
</dependency>
```

**Gradle**
```gradle
dependencies {
    implementation 'org.kryptokrona.sdk:kryptokrona-core:<version>'
    implementation 'org.kryptokrona.sdk:kryptokrona-http:<version>'
    implementation 'org.kryptokrona.sdk:kryptokrona-crypto:<version>'
    implementation 'org.kryptokrona.sdk:kryptokrona-util:<version>'
}
```

**Gradle Kotlin DSL**
```kotlin
dependencies {
    implementation("org.kryptokrona.sdk:kryptokrona-core:<version>")
    implementation("org.kryptokrona.sdk:kryptokrona-http:<version>")
    implementation("org.kryptokrona.sdk:kryptokrona-crypto:<version>")
    implementation("org.kryptokrona.sdk:kryptokrona-util:<version>")
}
```
