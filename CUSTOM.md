# This branch

Personal build of [Aerial](https://github.com/pengchujin/aerial-tv) for one household's TV.
Not meant for a pull request: it is our own line of changes, kept on top of `main` upstream.

| | |
|---|---|
| Branch | `custom/weather-title` (fork: `caolei-miracle/aerial-tv`) |
| Baseline | upstream `9117ec2` — Aerial 2.23, versionCode 176 (merged 2026-12-02; was 2.21 `fd7ff5e` / vc170) |
| Version name | `2.23-custom-movie` (versionCode 177) |
| Signing key | `local/aerial-custom.jks`, alias `aerial`, SHA-256 `3459af817ccbfed38b10eff9923662d5a3d9c889ac4f509d19c465a0763e0558` |

## Where it runs

| TV | Android | Installed | Build |
|---|---|---|---|
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-02 | `1.80-weather` 105 (installed over 103, settings kept) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | — | `1.96-weather` 138 (built 2026-11-17, not installed) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | — | `2.0-custom` 149 (built 2026-11-17, not yet installed) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-21 | `2.0-custom-posters` 152 (verified on TV) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-21 | `2.0-custom-movie` 153 (installed over 152, settings kept; movie wall selected and verified on TV) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-21 | `2.0-custom-movie` 154 (installed over 153; smaller info card, trailer row removed, verified on TV) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-21 | `2.15-custom-movie` 158 (installed over 154; upstream 2.15 + all customs, verified on TV) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | — | `2.16-custom-movie` 160 (code merged 2026-11-23, NOT built/installed; TV still on 158) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | 2026-11-29 | `2.21-custom-movie` 171 (installed over 158; upstream 2.21 + all customs, verified on TV) |
| MiTV4-ANSM0 (`192.168.1.10`) | 6.0.1 | — | `2.23-custom-movie` 177 (code merged 2026-12-02, NOT built/installed; TV still on 171) |

Home Guard is on (accessibility list), `keep_adb` on, notification listener on. The official 1.62
was uninstalled for the different signature, so this TV's settings were reset once; from here on
`install -r` is enough.

## What it adds

1. **More weather under the clock.** Greeting and lunar date, the weather, and the next three
   days in small type — all directly on the wallpaper, with no plate of their own.
2. **A day page.** Control Center → Weather: today, six more days, humidity, wind, apparent
   temperature and China's AQI (Open-Meteo, no key). Bilingual by system locale.
3. **The focused app's name on the glass plate.** The plate grows upward by a name band and the
   name sits at its top left, as tvOS 26 has it. The band is capped by where the weather line
   really ends, so the two never meet; under 28 dp of room the name is left off instead.
4. **Build for mainland China**: Aliyun/Tencent mirrors ahead of Google and Maven Central.
5. **Poster wall wallpaper (from 150).** A still wall of this week's popular films and shows:
   posters of different sizes in a staggered grid with one spanning 2×2 as the hero, and one large
   picture on the right. It is baked into one bitmap, so it costs the TV nothing while Home runs.
   Every rotation turn (default a day; pickable in settings) reshuffles the films with the turn as
   the seed — a completely new wall. No tilt, flip or drift. TMDB's weekly trending when a key was
   built in (`tmdb.key` in local.properties; DNS-pinned TLS + bundled roots for mainland China),
   otherwise 24 posters bundled in assets. Code: `wallpaper/PosterWall.kt`. Patched-in wire-up in
   `Wallpapers.kt` (a `Posters` kind and id), `WallpaperSheet.kt` (turn-frequency group), the two
   strings.xml and build.gradle.kts (`TMDB_KEY`). A pre-rebase backup of the earlier tilted/flip
   prototype lives in the workspace's `poster_wall_archive_20261113.patch`.
6. **Movie wall wallpaper (from 153).** A second, separate wallpaper option alongside the poster
   wall: one popular film's landscape still (`backdrop_path`) fills the screen, with a live card on
   the right showing title, year, genre, runtime, rating and synopsis (from TMDB). The still is baked
   to one bitmap like the poster wall; only the card is a Composable (`ui/home/MovieInfoCard.kt`),
   using the existing `liquidGlass` so it stays cheap on the TV. It changes to another film on the
   same rotation turn as the poster wall (default a day; pickable in settings). The card sits opposite
   the large clock so they never overlap, and fades with the weather page. `Poster` now carries the
   metadata and a `backdrop` path; the index format is backward-compatible (old A-only caches get
   one refresh on upgrade to fetch the stills). The old A poster wall is untouched and still offered.

## How upstream updates are taken

```sh
git fetch upstream
git rebase upstream/main          # conflicts, if any, in HomeScreen / HomeChrome / Weather
./gradlew assembleStandardRelease
adb install -r app/build/outputs/apk/standard/release/app-standard-release.apk
git tag -a v1.6x-weather.N -m "Aerial 1.6x + custom" && git push origin --tags
```

`main` here is a mirror of upstream and never carries our code — only a fast-forward from
GitHub's *Sync fork*. Keep `versionName`'s suffix in step with upstream's version on each rebase.

`local/` (keystore, `signing.properties`, `local.properties`) is gitignored and must be backed up
elsewhere: lose the key and every later build needs an uninstall, which wipes the TV's settings.
The certificate's SHA-256 is only a fingerprint to check a build against — it is printed by
`apksigner verify --print-certs` whenever it is needed, and is not a secret to keep.

**Bump `versionCode` for every build that goes on the TV** (`81`, `82`, …): Android refuses to
`install -r` a lower code over a higher one, and the failure reads as a signature error.
