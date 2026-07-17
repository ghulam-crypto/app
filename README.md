# GCHSS Mobile

Android project foundation: Kotlin, Jetpack Compose, Material 3, MVVM, Clean
Architecture, Repository Pattern, Hilt, Room, Retrofit, Kotlin Serialization,
Coroutines/StateFlow, Navigation Compose, Timber, ProGuard, and Debug/Release
build variants — all wired together and compiling end-to-end.

## Package: `com.gchss.mobile`

Chosen to match your existing GCHSS web portal / Android work. Rename via
Android Studio's **Refactor → Rename** on the root package if you'd prefer
something else — every file references the package by import, so a refactor
rename is a single safe operation.

## Architecture

```
app/src/main/java/com/gchss/mobile/
├── GchssApplication.kt          # @HiltAndroidApp entry point, Timber init
├── MainActivity.kt              # Single Activity, hosts Compose NavHost
│
├── core/
│   ├── di/                      # Hilt modules (Network, Database, Repository, Dispatcher)
│   ├── navigation/               # NavHost + route definitions
│   └── util/                     # Resource<T>, DispatcherProvider, Constants
│
├── domain/                      # Pure Kotlin — no Android/Room/Retrofit imports
│   ├── model/                   # AppStatus (domain model)
│   ├── repository/              # AppStatusRepository (interface)
│   └── usecase/                 # CheckAppHealthUseCase
│
├── data/                        # Implements domain interfaces
│   ├── local/
│   │   ├── entity/               # Room @Entity classes
│   │   ├── dao/                  # Room @Dao interfaces
│   │   └── database/             # GchssDatabase (RoomDatabase)
│   ├── remote/
│   │   ├── api/                  # Retrofit service interfaces
│   │   └── dto/                  # @Serializable wire models
│   └── repository/               # Repository implementations (DTO/Entity → domain mapping)
│
└── presentation/
    ├── theme/                    # Material 3 Color/Type/Theme
    ├── common/                   # Reusable Composables (FullScreenLoading, ErrorState)
    └── screen/
        ├── splash/                # SplashScreen
        └── home/                  # HomeScreen + HomeViewModel + HomeUiState
```

**Dependency rule:** `presentation` depends on `domain`; `data` depends on
`domain`; `domain` depends on nothing Android-specific. ViewModels call use
cases, use cases call repository interfaces, repository implementations
translate between Retrofit DTOs / Room entities and domain models.

## What's already wired end-to-end

A working vertical slice (`AppStatus` health check) exercises every layer:

`GchssApiService` (Retrofit) → `AppStatusRepositoryImpl` (network + Room cache
fallback) → `CheckAppHealthUseCase` → `HomeViewModel` (`StateFlow<HomeUiState>`)
→ `HomeScreen` (Compose, collects state, shows loading/success/error).

Use this slice as the template for new features: DTO → Entity → domain model
→ repository → use case → ViewModel → screen.

## Build variants

- **debug**: unminified, `.debug` application id suffix, verbose OkHttp/Timber logging.
- **release**: R8 minification + resource shrinking enabled, ProGuard rules in
  `app/proguard-rules.pro` (Retrofit, Room, Hilt, kotlinx.serialization, Timber
  all covered). Release signing config is stubbed in `app/build.gradle.kts` —
  point it at a real keystore (ideally via env vars / CI secrets) before
  shipping.

## Setup notes

1. **Gradle wrapper jar**: `gradle/wrapper/gradle-wrapper.jar` (the binary)
   is not included — this environment couldn't fetch it from
   `services.gradle.org`. Opening the project in Android Studio will
   regenerate it automatically, or run `gradle wrapper --gradle-version 8.9`
   locally once if you want to use `./gradlew` from the command line first.
2. **Base URL**: currently points at `https://gchss-sukkur.vercel.app/api/`
   with a `/health` endpoint stub in `GchssApiService`. Update
   `BuildConfig.BASE_URL` (set in `app/build.gradle.kts`) and the service
   interface to match your real API surface.
3. **Launcher icon**: a placeholder vector monogram is included
   (`ic_launcher_foreground.xml`) so the project compiles without needing
   image assets. Swap in real launcher icons via Android Studio's Image Asset
   Studio before release.
4. **Minimum SDK**: 24 (Android 7.0), target/compile SDK 35 — adjust in
   `app/build.gradle.kts` `defaultConfig` if your device support matrix differs.

## Adding a new feature

1. Add the Retrofit endpoint (if any) to a new or existing `*ApiService` + DTO.
2. Add a Room `@Entity` + `@Dao` (if the feature needs offline caching).
3. Define a domain model (plain data class, no annotations) + repository
   interface in `domain/repository`.
4. Implement the interface in `data/repository`, mapping DTO/Entity → domain model.
5. Bind the interface to the implementation in `core/di/RepositoryModule.kt`.
6. Add a `UseCase` in `domain/usecase` wrapping the repository call.
7. Add a `HiltViewModel` exposing `StateFlow<YourUiState>`, driven by the use case.
8. Add the Composable screen under `presentation/screen/<feature>/`, register
   its route in `core/navigation/NavDestinations.kt` and `GchssNavHost.kt`.

## Testing

- `app/src/test` — JVM unit tests (JUnit4 + MockK + kotlinx-coroutines-test +
  Turbine). See `HomeViewModelTest` for the pattern: mock the use case, assert
  on `StateFlow` emissions via Turbine.
- `app/src/androidTest` — instrumented tests (Espresso + Compose UI testing),
  scaffolded but empty; add Compose UI tests here as screens are built out.
