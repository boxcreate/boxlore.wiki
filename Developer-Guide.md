# Developer Guide & Engineering Standards

This guide provides technical onboarding instructions, build tool specifications, testing strategies, and quality gates for engineers contributing to **boxlore**.

---

## 1. Environment Prerequisites

* **Java Development Kit (JDK):**  
  **JDK 17** is mandatory (the build is configured strictly for Java 17; JDK 21+ is not supported by the current Gradle toolchain).
* **Android SDK:**  
  * Android SDK API 36 (`platforms;android-36`).
  * Android SDK Build-Tools `36.0.0`.
  * Platform-Tools and Command-line Tools.
* **Environment Variables:**  
  Ensure `JAVA_HOME` points to your JDK 17 installation and `ANDROID_HOME` (or `ANDROID_SDK_ROOT`) points to your Android SDK root.

---

## 2. Workspace Configuration

### Local Properties Configuration

Create or update `local.properties` in the project root:

```properties
sdk.dir=/Users/<username>/Library/Android/sdk
BOXLORE_API_BASE_URL=https://api.boxlore.example
BOXLORE_PUBLIC_KEY=demo-placeholder-key
```

> [!IMPORTANT]
> The app requires a syntactically valid `BOXLORE_API_BASE_URL` (with `http://` or `https://` scheme) to construct the Retrofit client at startup. An empty or missing URL will cause an `IllegalArgumentException` during application launch.

### Firebase Services Stub

If you are building locally without private Firebase credentials, ensure a stub `app/google-services.json` is present. CI scripts generate this automatically via `scripts/ci/write-cloud-agent-local-config.sh`.

---

## 3. Build & Verification Commands

All project workflows use the standard Gradle wrapper (`./gradlew`):

```bash
# 1. Compile Kotlin sources across all modules
./gradlew compileDebugKotlin

# 2. Build Debug APK
./gradlew assembleDebug

# 3. Execute JVM Unit Tests across all modules
./gradlew testDebugUnitTest --continue

# 4. Run Konsist Architecture-as-Code Guards
./gradlew :core:testing:testDebugUnitTest

# 5. Execute Static Analysis and Code Formatting
./gradlew ktlintCheck detekt lintDebug

# 6. Automatically apply Kotlin code style formatting
./gradlew spotlessApply

# 7. Validate Kover Merged Code Coverage Floor (>= 45%)
./gradlew :koverVerifyMerged

# 8. Validate Dependency Guard Lockfiles
./gradlew :app:dependencyGuard :core:catalog:dependencyGuard :core:playback:dependencyGuard

# 9. Scan for Leaked Credentials or Secrets
gitleaks protect --staged
```

### Local Physical Device Deployment

```bash
# Install Debug APK to connected device
./gradlew installDebug

# Recommended: AOT speed compile on slow CPU/emulators to prevent startup ANRs
adb shell cmd package compile -m speed -f cx.aswin.boxlore
```

---

## 4. Engineering Standards & Conventions

1. **Product Name Formatting:**  
   The application name is strictly **boxlore** (all lowercase, no camelCase, no title case). This convention applies to user-facing strings, code comments, documentation, and commit messages.
2. **Solid Material 3 Surfaces:**  
   UI surfaces must strictly adhere to solid Material 3 cards, sheets, and panels. Glassmorphism, translucent backdrops, and blur effects behind content are strictly prohibited to maintain readability, contrast, and rendering performance.
3. **Source File Size Limit:**  
   Every Kotlin source file under `*/src/main/**` must remain strictly under **1,000 lines**. If a file approaches this threshold, factor UI components into sub-composables or extract domain logic into dedicated helper classes within the same package.
4. **Single Composition Root:**  
   Never introduce dependency injection frameworks (Hilt, Koin, Dagger). All dependencies are wired explicitly via `AppContainer` in `:app`.
5. **No Direct Feature-to-Feature Coupling:**  
   Features must never depend on or import other features. Shared functionality must be hoisted to `:core:*`.
6. **Analytics Encapsulation:**  
   Feature modules must never import PostHog or third-party analytics SDKs directly. All telemetry calls must route through the `:core:analytics` facade.

---

## 5. Testing Strategy & Quality Gates

**boxlore** prioritizes fast, deterministic, hermetic JVM unit testing over slow, brittle emulator-based UI tests:

```
┌────────────────────────────────────────────────────────┐
│                   CI Quality Gates                     │
│                                                        │
│  [Konsist Architecture Guards]                         │
│   ├── No Feature→Feature imports                       │
│   ├── :core:catalog ↛ :core:playback                   │
│   ├── :core:catalog ↛ :core:designsystem               │
│   └── Prohibit MockK / Hilt / Koin                     │
│                                                        │
│  [Hermetic JVM Unit Test Suite]                        │
│   ├── Logic, StateFlows, and Domain Ports              │
│   ├── Bug Fixes Require Regression Tests               │
│   └── Turbines for Coroutine Flow verification         │
│                                                        │
│  [Code Coverage Gate (Kover)]                          │
│   └── Merged line coverage floor: >= 45%               │
│                                                        │
│  [CodeRabbit & SonarCloud Automation]                  │
│   ├── coderabbit-threads-resolved (100% resolved)      │
│   └── SonarCloud (0 open issues, Security Rating A)    │
└────────────────────────────────────────────────────────┘
```

* **Bug Fix Policy (Regression Test Mandate):**  
  Every bug fix PR must include an accompanying unit test reproducing the exact failure mode to prevent future regressions.
* **Hermetic Tests via Ports:**  
  ViewModels and services are tested using domain ports (`:core:domain`) and shared fakes (`:core:testing`), completely avoiding MockK or database initialization.
* **No Compose AndroidTest / Emulator CI:**  
  CI does not execute instrumented Android tests. All behavior and state management logic are verified in JVM unit tests.

---

## 6. Pull Request & Release Workflow

1. **Branch Isolation:**  
   Create feature branches from clean `master`: `git checkout -b feat/<name>` or `git checkout -b fix/<name>`.
2. **Conventional Commits:**  
   Use standardized commit titles: `feat(...)`, `fix(...)`, `docs(...)`, `refactor(...)`, `perf(...)`.
3. **User-Impact Labels:**  
   Every pull request must have exactly one user-impact label applied:
   * `user-impact-critical` (Requires manual release copy in PR description)
   * `user-impact-high`
   * `user-impact-medium`
   * `user-impact-low`
   * `no-user-impact`
4. **Mandatory CI Status Checks for Merge:**
   * `testDebugUnitTest` (Architecture + Unit + Detekt + Kover + Lint + Dependency Guard)
   * `coderabbit-threads-resolved` (All review comments addressed and resolved)
   * `gitleaks.yml` (Zero leaked secrets)
   * SonarCloud Quality Gate (Zero bugs, zero vulnerabilities, zero code smells, Security Rating A)
