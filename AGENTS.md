# Guess the Num Game

HarmonyOS smart watch number guessing game built to demonstrate the UIAbility and window lifecycle. Each round shows two numbers and the player picks the hidden one; modes are Classic (3 lives, quick resume), Timed (30 s limit, 2 points per hit) and Streak (win at 5 in a row). Home, Game, Result, Stats, History, Logs and Settings screens sit on one `Navigation`. Lifecycle events are logged and shown in a banner, and a configurable background policy can cost a life (Classic) or pause/log a timed session. Profile, history, stats, settings and the running session are saved to a JSON file and included in backup and restore. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with route builders (`pages/RouteBuilders.ets`) and `AppNavigator` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Ability Kit (UIAbility lifecycle, window stage events), Core File Kit (`fileIo`, `BackupExtensionAbility`), Performance Analysis Kit (`hilog`), ArkUI |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| OHPM packages | `@ohos/hypium` (tests) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Lifecycle logging, window stage foreground/background events, background policy (penalize, pause, log only) |
| `entrybackupability/EntryBackupAbility.ets` | `onBackup` / `onRestore` of the repository state |
| `pages/Index.ets`, `pages/RouteBuilders.ets` | `Navigation` host, route map, initial `home` route |
| `pages/Home.ets`, `Game.ets`, `Result.ets`, `Stats.ets`, `History.ets`, `Logs.ets`, `Settings.ets` | Screens |
| `game/services/GameEngine.ets`, `game/models/` | Mode configs, rounds from a fixed `numberPool`, scoring, lives, streaks, results |
| `data/GameRepository.ets` (+ `Helpers`, `StateSupport`, `Storage`, `models/GameRepositoryTypes.ets`) | Single repository for profile, settings, stats, achievements, history, lifecycle snapshots; persisted to `<filesDir>/guess_the_num_repository_state.json` |
| `common/services/WearableHapticsService.ets`, `DailyReminderService.ets` | Haptics and daily reminder services with pluggable drivers |
| `common/services/adapters/` | `HarmonyHapticsAdapter`, `HarmonyReminderAdapter`: currently no-op drivers |
| `common/util/` | `AppNavigator`, `LifecycleLog` (max 20 entries), `PageRouteTracker`, `GlobalDataStorage` |
| `common/constants/` | `CommonConstants` (lives, timers, streak target), `PageRoutes` |
| `entry/src/test/` | Local unit tests: game engine, repository, device services, reminder adapter |

## How state and lifecycle work

- All persistent data goes through `gameRepository`; pages never write files directly. The backup ability serialises the same state.
- The haptics and reminder drivers are stubs, so the Haptics toggle and daily reminder in Settings change state only; real vibration or `reminderAgentManager` calls would go into the adapters.
- Rounds are deterministic: options come from `numberPool` and the answer is chosen by `turnIndex`, not at random.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (API 20); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests: run the `entry/src/test` suite from DevEco Studio (Run 'LocalUnit').

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Add new routes to `PageRoutes`, `RouteBuilders.ets` and the `pageMap` in `Index.ets`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
