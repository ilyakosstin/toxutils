# toxutils

Общая Java-библиотека для [distributedAuthTest](https://github.com/ilyakosstin/distributedAuthTest). Она даёт Spring-сервисам общие DTO, HTTP-клиенты Auth и FS и преобразование текущего пользователя в `ToxUser`.

![Контроллеры Spring получают ToxUser и используют общие контракты для запросов к Auth и FS](assets/readme/architecture.svg)

## Подключение

Требуется Java 21. Координаты публикации в GitHub Packages — `ru.coffeetox:toxutils:1.3`. Укажите имя пользователя GitHub и токен с правом чтения пакета в переменных окружения.

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/ilyakosstin/toxutils")
        credentials {
            username = System.getenv("GITHUB_USERNAME")
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("ru.coffeetox:toxutils:1.3")
}
```

Основной репозиторий использует версию `1.2`, а отдельный [tox-auth-service](https://github.com/ilyakosstin/tox-auth-service) запрашивает `1.3`.

## Архитектура

| Пакет | Назначение |
| --- | --- |
| [`auth`](src/main/java/ru/coffeetox/toxutils/auth) | `ResourceServerTokenToxUserHandler` извлекает UUID из `userid` у `OAuth2User` или из `sub` у JWT и передаёт `ToxUser` в контроллер |
| [`dto.auth`](src/main/java/ru/coffeetox/toxutils/dto/auth) | `AccountPublicDto` описывает публичный профиль |
| [`dto.fs`](src/main/java/ru/coffeetox/toxutils/dto/fs) | Контракты метаданных файлов и двух представлений каталога, с количеством файлов или с их метаданными |
| [`service`](src/main/java/ru/coffeetox/toxutils/service) | Пакетные запросы профилей и каталогов, создание каталогов и загрузка файлов через multipart |

Приложение регистрирует resolver в `WebMvcConfigurer`, подключает нужные классы библиотеки как Spring-бины и передаёт им `RestClient` с именами `authRestClient` и `fsRestClient`. Базовые URL и передачу access token настраивает вызывающий сервис. Пример — [конфигурация Post](https://github.com/ilyakosstin/distributedAuthTest/blob/main/post/server/src/main/java/ru/coffeetox/post/configuration/RestClientConfiguration.java).

Пакетные методы пока помещают параметры в атрибуты `RestClient`. Бэкенды ожидают параметры в query string, поэтому при интеграции проверьте формирование URL и маршрут FS `/populate`. `deleteDirectory` пока только пишет сообщение в лог.

## Сборка

```bash
bash gradlew build
```

[Workflow публикации](.github/workflows/publish-gradle.yaml) запускает `./gradlew publish` в GitHub Actions. Maven-координаты заданы в [`build.gradle.kts`](build.gradle.kts).
