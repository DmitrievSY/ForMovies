# ForMovies

Учебное iOS-приложение (2021): список популярных фильмов из [TMDB](https://www.themoviedb.org) и экран с подробностями о фильме, с офлайн-кэшем.

## Что внутри

- **UIKit**, экраны на `UITableViewController`, вёрстка в storyboard.
- **MVVM + Coordinator:** модули «Фильмы» и «Подробности», навигацию ведут координаторы, зависимости собирает `Assembly`.
- **Сеть:** `URLSession` + `Codable` (`MovieAPIService`), загрузка постеров с кэшем на диске (`ImageService`, `Proxy`).
- **Хранилище:** Realm через репозиторий (`RealmRepository`) — список и подробности работают без сети после первой загрузки.
- **Тесты:** юнит-тесты навигации координатора и репозитория Realm, UI-тест; SwiftLint и SwiftFormat.

## Запуск

1. Получить API-ключ на [themoviedb.org](https://www.themoviedb.org/settings/api).
2. В Xcode: Product → Scheme → Edit Scheme → Run → Arguments → Environment Variables — добавить `TMDB_API_KEY` со своим ключом.
3. Открыть `Movies/Movies.xcodeproj`, Realm подтянется через Swift Package Manager.
