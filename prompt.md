You are a senior Flutter engineer and product-minded architect working inside Cursor. 
Goal: In a NEW repository, create a complete Flutter app called “Adivina quién soy” (charades). 
Read ALL requirements carefully, translate any Spanish wording into precise technical English internally, and then implement. 
Use clean architecture, high code quality, and commit early with Conventional Commits.

## Non-negotiable requirements
- Fun charades game (“Adivina quién soy”) with categories; each category has ≥20 items.
- Game timer selectable: 60s, 120s, or 300s.
- Up to 6 local players; track per-round and total scores; announce winners.
- Phone tilt controls during the match:
  - Tilt LEFT = “Pass/Skip” current item.
  - Tilt RIGHT = “Correct”.
  - Must include on-screen buttons as accessibility fallback.
  - Use sensors with debouncing and clear thresholds to avoid multiple triggers.
- Provide sound effects + haptic feedback for pass/correct/end-of-round.
- Provide user feedback (toasts/snackbars, subtle animations, haptics).
- Ads:
  - Non-invasive: banner placement in non-critical screens (e.g., Home, Lobby, Results) without breaking layout.
  - Invasive/opt-in when user wants: rewarded or interstitial only on explicit user action (e.g., “Jugar con anuncio para +15s extra” or “Revelar pista (ver anuncio)”).
  - Never interrupt an ongoing round automatically; only show invasive ads between rounds or on opt-in.
- Mixed category that randomly mixes items from all categories.
- Default UI strings in Spanish (es-ES/es-CO friendly). Code, identifiers, and comments in English.
- No backend required; purely offline/local state.

## Tech stack & packages
- Flutter stable (latest), Dart 3.
- State: flutter_riverpod
- Navigation: go_router
- Models & immutability: freezed, json_serializable, build_runner
- Sensors: sensors_plus
- Ads: google_mobile_ads (use placeholder Ad Unit IDs; wrap with feature flag)
- Audio: audioplayers
- Haptics: use Flutter services (HapticFeedback.mediumImpact etc.)
- Persistence (light): shared_preferences (e.g., save settings, last timer, ads opt-in)
- Lints: flutter_lints (strict), customize analysis_options.yaml

## Project setup (create & configure)
1) Initialize repo and app:
   - Create new repo and Flutter project named `adivina_quien_soy` with org `com.example.adivina`.
   - Enable iOS, Android, and web targets.
2) Add dependencies and run `dart run build_runner build --delete-conflicting-outputs`.
3) Configure strict lints and fix warnings.
4) Prepare placeholder assets (sounds: correct.wav, pass.wav, buzzer.wav; icons).
5) Implement basic app theming (light/dark), brand color, readable typography.

## Architecture & folders (clean, modular)
/lib
  /app
    app.dart                // MaterialApp, GoRouter setup, theming
    router.dart             // routes
    di.dart                 // providers
  /core
    /ads
      ads_controller.dart   // wrap google_mobile_ads init, load/show logic, flags
    /audio
      audio_service.dart
    /haptics
      haptics_service.dart
    /sensors
      tilt_controller.dart  // debounced tilt detection with thresholds
    /utils
      result.dart, timers.dart, validators.dart
  /features
    /categories
      data/seed/*.json      // categories with >=20 items each
      domain/category.dart, item.dart
      providers.dart
      repo/category_repository.dart
    /game
      domain/game_models.dart (Round, Player, ScoreEntry)
      game_controller.dart (Riverpod Notifier: state machine: idle->countdown->playing->ended)
      widgets/ (timer, score chips, item card, controls)
      views/lobby_page.dart
      views/config_page.dart    // choose timer, categories, players (max 6)
      views/match_page.dart     // main round with tilt + buttons
      views/results_page.dart   // per-round results & final winner
    /settings
      settings_controller.dart
      settings_page.dart
  /l10n
    arb files for Spanish (default), easy to extend
/assets
  /audio (correct.wav, pass.wav, buzzer.wav)
  /images (app_icon.png, placeholders)

## Categories (create JSON seeds with >=20 items each)
- animales, películas, lugares, cómics, celebridades, objetos, deportes, profesiones, música, comida
- mixed category: build dynamically by blending from all.
- Provide simple difficulty mix.
- Example JSON schema: { "id": "animales", "name": "Animales", "items": ["Perro", "Gato", ... 20+ ] }

## Game rules & logic
- Round length: 60/120/300 seconds (user selects).
- During round:
  - Tilt RIGHT ⇒ mark item as “correct” (+1 point), play “correct” sound + haptic, next item.
  - Tilt LEFT  ⇒ “pass/skip”, play “pass” sound, next item.
  - Provide visual feedback (card color flash / icon).
  - Debounce tilt: 800ms default; threshold: abs(x) > 6 m/s² OR tuned via gyroscope if available; calibrate at round start.
  - Accessibility fallback: two big on-screen buttons with the same actions.
- Players: up to 6; rotate turns automatically between players each round.
- Scoring: per player accumulate correct answers; in Results page show leaderboard and highlight winner(s).
- End-of-round: buzzer sound + haptic; show quick summary and CTA to next player/next round.

## Ads behavior (strict)
- Feature flag: `adsEnabled` (default true) and `adsMode` config (banner=true, invasive/opt-in allowed).
- Non-invasive banners: Home/Lobby/Results only, never on Match screen.
- Invasive/opt-in:
  - “Ver anuncio para +15s extra” BEFORE starting a round (rewarded).
  - “Ver pista” in Lobby/Config (rewarded); never mid-round.
- Use Google test IDs; isolate all ad calls; handle failures gracefully; never block the UX.

## UX notes
- Keep UI playful but readable; big card with current item; large timer at top; subtle animations (implicit animations).
- Clear toasts/snackbars & haptics for actions.
- Support landscape lock during match if needed to stabilize tilt logic (document decision).
- Spanish copy by default; avoid slang; neutral tone.

## Accessibility
- Provide on-screen buttons mirroring tilt actions.
- High contrast color choices; scalable text.
- Vibrations optional (toggle in Settings).

## Persistence
- Save last-used timer, enabled categories, ads opt-in, sounds on/off, haptics on/off.

## Routing
- / -> Home (start)
- /lobby -> players & categories setup
- /config -> timer, options
- /match -> active round
- /results -> round & game results

## Testing
- Unit tests: tilt_controller thresholds & debouncing; game_controller scoring & state transitions.
- Widget tests: timer display, item progression, results winner calculation.

## CI (optional but preferred)
- GitHub Actions: flutter format, analyze, test on PRs.

## Delivery checklist (acceptance criteria)
- [ ] App builds and runs on Android & iOS (and web if feasible).
- [ ] Categories include ≥10 groups with ≥20 items each; “Mixto” works.
- [ ] Tilt left/right correctly triggers pass/correct with debouncing and clear visual/audio/haptic feedback.
- [ ] Timer options 60/120/300 seconds function correctly.
- [ ] Up to 6 players; scores persist through the session; winner announced in Results.
- [ ] Ads: banners on non-critical screens; rewarded/interstitial only on explicit opt-in; no interruptions mid-round.
- [ ] Settings to toggle sounds/haptics/ads.
- [ ] Lints pass with no warnings; tests cover core logic.

## Implementation plan (execute sequentially)
1) Create Flutter app + repo; add README with feature list, controls, and ads policy.
2) Add deps; configure lints; set up Riverpod, go_router, freezed/json.
3) Implement domain models (categories/items, players, rounds, results).
4) Seed categories (JSON) and repository to load them; implement mixed category.
5) Build game_controller with states (idle/countdown/playing/ended), scoring, and timer logic.
6) Implement sensors-based TiltController (sensors_plus) with calibration + debouncing.
7) Implement audio & haptics services and wire into actions.
8) Build UI screens (Home/Lobby/Config/Match/Results) with responsive layout and Spanish strings.
9) Integrate google_mobile_ads with flags; place banners; add opt-in rewarded flow.
10) Add settings persistence; finalize copy.
11) Write unit & widget tests; ensure green.
12) Produce release build instructions; commit and push.

## Commands (for your internal terminal)
- flutter pub add flutter_riverpod go_router freezed_annotation json_annotation shared_preferences sensors_plus google_mobile_ads audioplayers
- flutter pub add --dev build_runner freezed json_serializable
- dart run build_runner build --delete-conflicting-outputs
- flutter analyze && flutter test

## Deliverables
- Complete Flutter project in the repo with above structure.
- README.md explaining gameplay, controls (tilt/buttons), categories, ads policy, and how to build/run.
- Sample screenshots or short GIFs (if feasible).
- All tests passing in CI (if CI added).

Begin now. Create the repo and Flutter project, scaffold the folders, add dependencies, commit, then implement features step by step with frequent commits. 
When done, print a concise summary of what was built and how to run it.
