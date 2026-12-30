# Material Glass: guide for agents

Liquid glass components for Material 3 Expressive in Jetpack Compose, plus a
sample app. The renderer lives in the `:glass` Android library module, the
Material glass components live in the `:components` Android library module,
and the demo app (scenes + playground) lives in `:app`. Both libraries publish
Maven artifacts (`com.materialglass:glass` and `com.materialglass:components`,
see their `build.gradle.kts`).

## Layout

| Module / package | What's there | Depends on |
|---|---|---|
| `:glass` (`com.materialglass.glass`) | The rendering engine: `GlassEffect`, `Modifier.glass`, `GlassConfig`, and the AGSL shader | Compose only |
| `:components` (`com.materialglass.components`) | The glass components (`Glass*.kt`) and the shared press geometry (`PressShape`, `PressSpring`) | `:glass` (api), Material 3, icons |
| `:app` · `ui/theme/` | `MaterialGlassTheme`, the shared `ThemeSettings` + `SharedTheme`, seeds, type | Material Kolor |
| `:app` · `playground/` | One tuning page per component (`*Playground.kt`), built on `ComponentPlayground` and the controls in `Controls.kt` | everything above |
| `:app` · `scenes/` | The landing screen, the four prototypes (`*Scene.kt`), the all-components lineup, and the registry in `Scenes.kt` | everything above |

Keep that direction: `:glass` and `:components` never import from the app's
`playground/`, `scenes/` or `ui/theme/` (the module boundary enforces it).
The libraries must not reference app resources (`R.*`); icons are drawn with
Material vectors.

### The engine in brief

- `GlassEffect { … }` draws its content as the backdrop, then every glass
  element in it on top, refracting that backdrop. Glass is lifted into an
  overlay, so it can sit anywhere in the scope's tree.
- `Modifier.glass(config, cornerRadius, tint, group, groupMergeRadius, scale, mergeRadius)`
  makes a node glass. Its content draws on top of the glass. `group` is a
  string key; elements sharing one render as a single surface.
- Shapes sharing a group key render as one smooth-union surface and blob
  together within the merge radius. At most `MAX_GLASS_SHAPES` (8) per group.
- `GlassShader.kt` holds the AGSL source. `GlassScopeNode` gathers shapes and
  feeds it; `GlassElementNode` is one element; `GlassBackdrop` captures what's
  behind.

### Components

Each component file follows the same shape: a `…Colors` data class, a
`…Defaults` object (sizes, colors, `Appearance`, `TravelMergeRadius`,
springs), and a `Glass…()` composable. All of them must be called
inside a `GlassEffect`.

## Building and running

```sh
./gradlew :app:compileDebugKotlin          # fast check of the demo app
./gradlew :glass:assembleRelease \
          :components:assembleRelease     # build the library AARs
./gradlew publishToMavenLocal              # install both libraries to ~/.m2
./gradlew :app:installDebug                # install on the connected device
adb shell am start -n dev.supergooey.materialglass/.MainActivity --es scene <Name>
```

CI (`.github/workflows/android-build.yml`) assembles both release AARs and the
debug app, then runs `publishToMavenLocal` and prints the published POM.

`<Name>` is an enum name from `scenes/Scenes.kt`: a `Prototype` (`Pinboard`,
`Photos`, `MediaPlayer`, `Camera`) or a `ComponentPage` (`Lineup`,
`SplitButton`, `ButtonGroup`, `IconButton`, `FabMenu`, `FloatingToolbar`,
`MediaControls`, `RadialMenu`). Without it the app opens on the landing screen.

Prefer a real device: the glass is almost all GPU cost and the emulator
doesn't represent it. Requires API 34+.

## Rules the code follows

- **Glass floats above content.** Put glass only on the fixed, floating
  layer (toolbars, FABs, controls), never on scrolling content.
- **One press formula.** Every pressable piece uses `PressShape`: morph to
  one even rounded rect at `PressShape.corner(height)` and scale 1.12×
  uniformly. The springs that drive it stay per component.
- **Merge only while traveling.** Merge radius is 0 at rest and follows a
  `4t(1 − t)` bell during travel. No press or resting merge.
- **Animate in layout and draw.** Read `Animatable`s in measure, layout and
  draw lambdas, not in composition.
- **Progress uses Material's wavy indicator**, not glass.
- **Theme:** scenes and playground pages wrap themselves in `SharedTheme`, so
  seed, dark mode and palette style carry across screens. Change them
  through `ThemeSettings`.

The full design rules are in [docs/appearance.md](docs/appearance.md) and
[docs/motion.md](docs/motion.md). Read them before adding or changing a component.

## Adding things

- **A component:** add `components/src/main/java/com/materialglass/components/GlassX.kt`
  in the `:components` module following the shape above, a
  `playground/XPlayground.kt` page in `:app` using `ComponentPlayground`, and a
  `ComponentPage` entry in `scenes/Scenes.kt`.
- **A prototype:** add `scenes/XScene.kt` wrapped in `SharedTheme`, and a
  `Prototype` entry in `scenes/Scenes.kt` with its art.
