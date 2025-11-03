# Migration Checklist: Feature-Based Clean Architecture with Typed Errors

This checklist corresponds to the detailed plan in [MigrationPlan.md](./MigrationPlan.md)

**Total estimated duration**: 17 weeks (20 weeks with 20% buffer)

---

## Phase 1: Foundation (Weeks 1-3)

**Reference**: [MigrationPlan.md - Phase 1](./MigrationPlan.md#phase-1-foundation-2-3-weeks)

### 1.1 Kotlin Setup
- [ ] Update `build.gradle` files to support Kotlin
- [ ] Configure Kotlin compiler options
- [ ] Establish Kotlin coding standards for team
- [ ] Verify project compiles with Kotlin support

### 1.2 Dependencies
- [ ] Add Kotlin stdlib (`org.jetbrains.kotlin:kotlin-stdlib:1.9.22`)
- [ ] Add Arrow Core (`io.arrow-kt:arrow-core:1.2.1`)
- [ ] Add Arrow FX Coroutines (`io.arrow-kt:arrow-fx-coroutines:1.2.1`)
- [ ] Add Coroutines Core (`org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.3`)
- [ ] Add Coroutines Android (`org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3`)
- [ ] Verify all dependencies resolve correctly

### 1.3 Testing Dependencies
- [ ] Add Coroutines Test (`org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3`)
- [ ] Add Kotest (`io.kotest:kotest-assertions-core:5.8.0`)
- [ ] Add Kotest Arrow (`io.kotest:kotest-assertions-arrow:5.8.0`)
- [ ] Add MockK (`io.mockk:mockk:1.13.8`)
- [ ] Create testing utilities for Either assertions

### 1.4 Error Hierarchy Creation
- [ ] Create `:core:core-api` module
- [ ] Create `DomainError` sealed interface
- [ ] Create `NetworkError` sealed interface
- [ ] Create `CacheError` sealed interface
- [ ] Create `ValidationError` sealed interface
- [ ] Create `ErrorMapper` utilities in `:core-impl`
- [ ] Create `safeNetworkCall()` extension function
- [ ] Create `safeCacheCall()` extension function

### 1.5 Developer Training
- [ ] Workshop: Kotlin fundamentals (2 days)
- [ ] Workshop: Coroutines deep dive (1 day)
- [ ] Workshop: Arrow Either and raise DSL (1 day)
- [ ] Create code review guidelines
- [ ] Establish testing conventions

### 1.6 Phase 1 Verification
- [ ] All builds pass
- [ ] Existing tests still pass
- [ ] No regressions in app functionality
- [ ] Team comfortable with Kotlin and Arrow basics

---

## Phase 2: Core Module Restructuring (Weeks 4-5)

**Reference**: [MigrationPlan.md - Phase 2](./MigrationPlan.md#phase-2-core-module-restructuring-2-weeks)

### 2.1 Core-Impl Module Creation
- [ ] Create `:core:core-impl` module
- [ ] Configure module dependencies
- [ ] Extract network setup (OkHttp, Retrofit) to `:core-impl`
- [ ] Extract SharedPreferences utilities to `:core-impl`

### 2.2 Database Migration (Schematic → Room)
- [ ] Add Room dependencies
- [ ] Define Room entities for `PlayedSong`
- [ ] Define Room entities for `InfoSong`
- [ ] Create DAOs for each entity
- [ ] Create `AppDatabase` class
- [ ] Write migration scripts from ContentProvider
- [ ] Test migration on test devices
- [ ] Verify no data loss

### 2.3 Network Module Migration
- [ ] Convert `NetworkModule` to Kotlin
- [ ] Update interceptors to Kotlin
- [ ] Maintain Retrofit configuration
- [ ] Add Coroutines support to Retrofit

### 2.4 Hilt Migration
- [ ] Add Hilt dependencies
- [ ] Create `@HiltAndroidApp` in Application class
- [ ] Convert `ApplicationComponent` to Hilt modules
- [ ] Migrate `ApplicationModule` to Hilt
- [ ] Migrate `NetworkModule` to Hilt
- [ ] Migrate `ActivityBindingModule` to Hilt
- [ ] Migrate `FragmentBindingModule` to Hilt
- [ ] Migrate `ServiceBindingModule` to Hilt
- [ ] Verify injection works correctly

### 2.5 Base Classes Creation
- [ ] Create `UseCase<Params, Result>` base interface
- [ ] Create base Repository interfaces
- [ ] Create base ViewModel with StateFlow support
- [ ] Document usage patterns

### 2.6 Phase 2 Verification
- [ ] App functions correctly
- [ ] Database migration successful (no data loss)
- [ ] Hilt injection working
- [ ] Core modules compile independently
- [ ] Tests passing

---

## Phase 3: First Feature Migration - Configuration (Weeks 6-7)

**Reference**: [MigrationPlan.md - Phase 3](./MigrationPlan.md#phase-3-first-feature-migration---configuration-2-weeks)

### 3.1 Feature Modules Creation
- [ ] Create `features/feature-config/` directory
- [ ] Create `:features:feature-config:config-api` module
- [ ] Create `:features:feature-config:config-impl` module
- [ ] Configure `build.gradle.kts` for both modules

### 3.2 Config API Module
- [ ] Create `UserConfiguration` data class
- [ ] Create `ConfigRepository` interface
- [ ] Create `GetConfigUseCase` interface
- [ ] Create `SaveConfigUseCase` interface
- [ ] Create `ConfigError` sealed interface
- [ ] Document public API

### 3.3 Config Implementation Module
- [ ] Create `ConfigRepositoryImpl` with Either
- [ ] Implement `GetConfigUseCaseImpl`
- [ ] Implement `SaveConfigUseCaseImpl`
- [ ] Create `ConfigModule` for Hilt DI
- [ ] Integrate with `PreferencesManager`

### 3.4 UI Layer Update
- [ ] Convert `ConfigViewModel` to Kotlin
- [ ] Use `@HiltViewModel` annotation
- [ ] Migrate to `StateFlow` for view state
- [ ] Define `ConfigViewState` sealed interface
- [ ] Update `ConfigFragment` to use StateFlow
- [ ] Use `viewLifecycleOwner.repeatOnLifecycle` for collection

### 3.5 Testing
- [ ] Unit tests for `GetConfigUseCaseImpl`
- [ ] Unit tests for `SaveConfigUseCaseImpl`
- [ ] Tests for `ConfigRepositoryImpl`
- [ ] Tests for `ConfigViewModel`
- [ ] Verify test coverage

### 3.6 Migration Template Creation
- [ ] Document migration process
- [ ] Create reusable module templates
- [ ] Establish code review checklist
- [ ] Create common patterns guide

### 3.7 Phase 3 Verification
- [ ] Configuration feature works identically
- [ ] All tests passing
- [ ] No regressions
- [ ] Migration template documented
- [ ] Team understands pattern

---

## Phase 4: Remaining Features (Weeks 8-16)

**Reference**: [MigrationPlan.md - Phase 4](./MigrationPlan.md#phase-4-remaining-features-6-8-weeks-2-weeks-per-feature)

### 4.1 Feature: Authentication (Weeks 8-9)

#### 4.1.1 Module Setup
- [ ] Create `:features:feature-auth:auth-api`
- [ ] Create `:features:feature-auth:auth-impl`

#### 4.1.2 API Module
- [ ] Create `Credentials` data class
- [ ] Create `Session` data class
- [ ] Create `UserProfile` data class
- [ ] Create `AuthRepository` interface
- [ ] Create `LoginUseCase` interface
- [ ] Create `LogoutUseCase` interface
- [ ] Create `GetSessionUseCase` interface
- [ ] Create `AuthError` sealed interface

#### 4.1.3 Implementation Module
- [ ] Implement `AuthRepositoryImpl`
- [ ] Implement `LoginUseCaseImpl` with raise DSL
- [ ] Implement `LogoutUseCaseImpl`
- [ ] Implement `GetSessionUseCaseImpl`
- [ ] Create `AuthApi` interface (Retrofit)
- [ ] Create `AuthApiImpl`
- [ ] Create `SessionCache` with Room
- [ ] Create `SessionDao`
- [ ] Create `AuthModule` for DI

#### 4.1.4 UI & Testing
- [ ] Update authentication ViewModels
- [ ] Update login UI
- [ ] Unit tests for use cases
- [ ] Tests for repository
- [ ] Tests for ViewModel
- [ ] Verify complete authentication flow

---

### 4.2 Feature: Song Detection (Weeks 10-11)

#### 4.2.1 Module Setup
- [ ] Create `:features:feature-detection:detection-api`
- [ ] Create `:features:feature-detection:detection-impl`

#### 4.2.2 API Module
- [ ] Create `SongMetadata` data class
- [ ] Create `SongDetectionService` interface
- [ ] Create `DetectionError` sealed interface

#### 4.2.3 Implementation Module - RxRelay to Flow Migration
- [ ] Convert `SpotifyReceiver` to Kotlin
- [ ] Migrate `PublishRelay` to `MutableSharedFlow`
- [ ] Implement `DetectionServiceImpl`
- [ ] Implement debouncing with Flow (10 seconds)
- [ ] Use `shareIn()` for hot stream
- [ ] Create `DetectionModule` for DI

#### 4.2.4 Service Integration
- [ ] Update `ScrobblerService` to use Flow
- [ ] Migrate subscription logic from RxJava to Coroutines
- [ ] Verify broadcast receiver registration

#### 4.2.5 Testing
- [ ] Unit tests for song detection
- [ ] Tests for debouncing
- [ ] Tests for broadcast receiver
- [ ] Verify detection with Spotify app

---

### 4.3 Feature: Songs (Weeks 12-13)

#### 4.3.1 Module Setup
- [ ] Create `:features:feature-songs:songs-api`
- [ ] Create `:features:feature-songs:songs-impl`

#### 4.3.2 API Module
- [ ] Create `Song` data class
- [ ] Create `SongDetails` data class
- [ ] Create `SongInfo` data class
- [ ] Create `SongsRepository` interface
- [ ] Create `GetPlayedSongsUseCase` interface
- [ ] Create `GetScrobbledSongsUseCase` interface
- [ ] Create `GetSongDetailsUseCase` interface
- [ ] Create `DeleteSongUseCase` interface
- [ ] Create `SongsError` sealed interface

#### 4.3.3 Implementation Module
- [ ] Implement `SongsRepositoryImpl`
- [ ] Implement all use cases with Either
- [ ] Create DAOs for Room
- [ ] Create entities for Room
- [ ] Create API interfaces for Last.fm
- [ ] Create mappers (Entity ↔ Domain)
- [ ] Create `SongsModule` for DI

#### 4.3.4 UI Updates
- [ ] Migrate `PlayedSongsViewModel` to Kotlin + StateFlow
- [ ] Migrate `ScrobbledSongsViewModel` to Kotlin + StateFlow
- [ ] Migrate `SongDetailsViewModel` to Kotlin + StateFlow
- [ ] Update Fragments to use StateFlow
- [ ] Use `repeatOnLifecycle` pattern

#### 4.3.5 Testing
- [ ] Unit tests for all use cases
- [ ] Tests for repository
- [ ] Tests for ViewModels
- [ ] Integration tests
- [ ] Verify complete viewing flow

---

### 4.4 Feature: Scrobble (Weeks 14-16) - MOST COMPLEX

#### 4.4.1 Module Setup
- [ ] Create `:features:feature-scrobble:scrobble-api`
- [ ] Create `:features:feature-scrobble:scrobble-impl`

#### 4.4.2 API Module
- [ ] Create `PlayedSong` data class
- [ ] Create `ScrobbledSong` data class
- [ ] Create `ScrobbleQueue` data class
- [ ] Create `ScrobbleRepository` interface
- [ ] Create `SongQueueRepository` interface
- [ ] Create `ScrobbleSongsUseCase` interface
- [ ] Create `SavePlayedSongUseCase` interface
- [ ] Create `SendNowPlayingUseCase` interface
- [ ] Create `GetQueuedSongsUseCase` interface
- [ ] Create `ScrobbleError` sealed interface (include rate limiting)

#### 4.4.3 Implementation Module - Repository
- [ ] Implement `ScrobbleRepositoryImpl` with Either
- [ ] Implement `SongQueueRepositoryImpl`
- [ ] Create `LastFmScrobbleApi` interface
- [ ] Create `SongQueueDao` for Room
- [ ] Create `SongEntity` for Room
- [ ] Create complex mappers
- [ ] Handle Last.fm rate limiting

#### 4.4.4 Use Cases Implementation
- [ ] Implement `ScrobbleSongsUseCaseImpl` with Either composition
- [ ] Implement `SavePlayedSongUseCaseImpl`
- [ ] Implement `SendNowPlayingUseCaseImpl`
- [ ] Implement `GetQueuedSongsUseCaseImpl`
- [ ] Validations and business rules (50% playback)

#### 4.4.5 Background Work Migration (Firebase JobDispatcher → WorkManager)
- [ ] Add WorkManager dependencies
- [ ] Create `ScrobbleWorker` with `@HiltWorker`
- [ ] Implement `doWork()` with Either handling
- [ ] Configure retry policies for network errors
- [ ] Configure constraints (network required)
- [ ] Create `ScrobbleScheduler` for scheduling
- [ ] Remove `ScrobblePlayedSongsService` (JobService)
- [ ] Remove `SendNowPlayingService` (JobService)
- [ ] Remove Firebase JobDispatcher dependencies

#### 4.4.6 Service Integration
- [ ] Update `ScrobblerService` to use WorkManager
- [ ] Migrate foreground service logic
- [ ] Integrate with song detection Flow
- [ ] Handle queue management

#### 4.4.7 Testing - Extensive
- [ ] Unit tests for all use cases
- [ ] Tests for ScrobbleRepository (complex cases)
- [ ] Tests for WorkManager worker
- [ ] Tests for retry logic
- [ ] Tests for rate limiting
- [ ] Tests for queue management
- [ ] End-to-end integration tests
- [ ] Tests with Last.fm API mocks

#### 4.4.8 Verification
- [ ] Scrobbling works correctly
- [ ] Queue management functions
- [ ] Background processing is robust
- [ ] Retry logic works with network errors
- [ ] Rate limiting respected

---

### 4.5 Phase 4 Overall Verification
- [ ] All 4 migrated features work correctly
- [ ] Zero critical bugs
- [ ] Test coverage maintained or improved
- [ ] Performance same or better than before
- [ ] Code review approved for all features

---

## Phase 5: Cleanup and Optimization (Week 17)

**Reference**: [MigrationPlan.md - Phase 5](./MigrationPlan.md#phase-5-cleanup-and-optimization-1-week)

### 5.1 Remove Old Modules
- [ ] Delete `:domain` module
- [ ] Delete `:data` module
- [ ] Delete `:remote` module
- [ ] Delete `:cache` module
- [ ] Update `settings.gradle.kts`

### 5.2 Remove Old Dependencies
- [ ] Remove RxJava2 (`io.reactivex.rxjava2:rxjava`)
- [ ] Remove RxAndroid (`io.reactivex.rxjava2:rxandroid`)
- [ ] Remove RxBinding (`com.jakewharton.rxbinding2:rxbinding`)
- [ ] Remove RxRelay (`com.jakewharton.rxrelay2:rxrelay`)
- [ ] Remove Schematic (`net.simonvt.schematic:schematic`)
- [ ] Remove Firebase JobDispatcher
- [ ] Remove old Dagger modules (keep Hilt)
- [ ] Clean up `build.gradle` files

### 5.3 Code Cleanup
- [ ] Verify no Java files remain
- [ ] Remove unused imports
- [ ] Format all Kotlin files
- [ ] Apply lint and fix warnings
- [ ] Verify no old commented code remains

### 5.4 Performance Optimization
- [ ] Profile app startup time
- [ ] Optimize database queries if needed
- [ ] Optimize network calls
- [ ] Analyze and reduce APK size
- [ ] Memory leak detection with LeakCanary
- [ ] Battery usage testing

### 5.5 Documentation Update
- [ ] Update `docs/Architecture.md`
- [ ] Update `README.md`
- [ ] Update `CLAUDE.md` with new architecture
- [ ] Create migration retrospective document
- [ ] Document new patterns and conventions
- [ ] Document APIs for each feature module

### 5.6 Final Testing
- [ ] Full manual regression testing
- [ ] Automated test suite execution
- [ ] Performance benchmarks comparison
- [ ] Memory leak testing
- [ ] Battery usage testing
- [ ] Testing on multiple devices and Android versions

### 5.7 Phase 5 Verification
- [ ] 100% Kotlin codebase
- [ ] No RxJava dependencies
- [ ] All features working
- [ ] Performance metrics acceptable
- [ ] Complete and updated documentation
- [ ] Team trained and confident

---

## Final Success Criteria

### Technical Criteria
- [ ] ✅ 100% Kotlin codebase (no Java files)
- [ ] ✅ Feature-based module architecture implemented
- [ ] ✅ API/Implementation separation in all features
- [ ] ✅ Typed error handling with Either throughout app
- [ ] ✅ Coroutines and Flow for async operations
- [ ] ✅ Test coverage maintained or improved
- [ ] ✅ Performance equal or better (startup, memory, battery)
- [ ] ✅ Zero critical bugs

### Process Criteria
- [ ] ✅ Team trained in Kotlin, Coroutines, Arrow
- [ ] ✅ Documentation updated
- [ ] ✅ Code review process established
- [ ] ✅ Clean codebase (no warnings or errors)

### Business Criteria
- [ ] ✅ No user-facing regressions
- [ ] ✅ No data loss
- [ ] ✅ Improved maintainability
- [ ] ✅ Timeline met (20 weeks with buffer)

---

## Progress Tracking

### Weekly Milestones
- [ ] Week 3: Foundation complete, team trained
- [ ] Week 5: Core modules migrated
- [ ] Week 7: First feature (config) complete
- [ ] Week 9: Authentication complete
- [ ] Week 11: Song detection complete
- [ ] Week 13: Songs feature complete
- [ ] Week 16: Scrobble feature complete
- [ ] Week 17: Old code removed, migration complete

### Metrics to Track
- **% of codebase in Kotlin**: ____%
- **% of features migrated**: ____%
- **Test coverage**: ____%
- **Number of critical bugs**: ____
- **App startup time**: ____ms (baseline) → ____ms (actual)
- **Memory usage**: ____MB (baseline) → ____MB (actual)

---

**Document Version**: 1.0
**Created**: 2025-11-03
**Last Updated**: 2025-11-03
**Status**: Ready for execution
**Related Document**: [MigrationPlan.md](./MigrationPlan.md)
