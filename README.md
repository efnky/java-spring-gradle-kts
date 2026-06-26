# java-spring-gradle-kts ✅

Spring Boot web app built with **Gradle Kotlin DSL** (`build.gradle.kts`).

## Expected on deploy
Sistem `build.gradle.kts`'i de Java build dosyası olarak tanımalı → `Language="Java"`. İçerikte `org.springframework.boot` → **Framework=Spring Boot**. Port → **8080**.

## Run
```bash
./gradlew bootJar
java -jar build/libs/java-spring-gradle-kts-1.0.0.jar   # serves on :8080
```

Pinned: Spring Boot 3.4.1, Gradle 9.6.0 (wrapper), Java 21.
