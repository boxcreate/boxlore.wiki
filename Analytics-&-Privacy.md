# Analytics & Privacy 📊

BoxCast places a massive emphasis on user privacy. We track critical usage metrics to ensure the app is stable and useful, but we strictly adhere to a **Privacy-First framework**.

## 1. Explicit Consent Model
No telemetry or analytics events are fired until the user explicitly agrees during the Onboarding flow. We use an `AnalyticsHelper` class that listens to an Android `DataStore` key managed by our `ConsentManager`. 

If `isUsageConsented == false`, the `logEvent` pipeline drops all events.

## 2. Event Spec
We track 15 distinct, non-PII metrics to monitor our core KPIs:

### Activation KPI 
*   **`first_episode_played`**: Triggered the absolute first time a user presses play. Includes a dynamic calculation of how long it took them to find an episode (`time_to_first_play_bucket`).
*   **`onboarding_step`**: Funnel event tracking which steps of the onboarding user completes (the only event that fires pre-consent to track funnel dropoffs anonymously).

### Engagement KPI
*   **`feature_used`**: Tracks when advanced features are toggled (Sleep Timer, Playback Speed adjustments).
*   **`episode_started`**: Basic track of a play press. Includes whether the episode was local (downloaded) or streaming.
*   **`episode_progress`**: Scrub-safe milestones tracking if a user reached 25%, 50%, 75%, or 100% of an episode.
*   **`listening_session_summary`**: Calculates the total foreground/background listening time of a single contiguous session.

### Discovery & Ad-Hoc Hooks
*   **`explore_vibe_selected`**: Tracks which semantic vectors (Vibes) are most popular.
*   **`hero_card_tapped`**: Measures the effectiveness of our dynamic, context-aware Hero recommendations.

## 3. Crashlytics
We use Firebase Crashlytics to catch non-fatal Exceptions (like Turso `java.net.SocketTimeoutException` or Media3 Decoder issues) solely for App Vitals. This is also gated by the same `ConsentManager` preference.
