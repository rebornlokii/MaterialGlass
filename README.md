# Material Glass

m3eｘLG: a blending of these two design aesthetics to create a beautiful and playful set of components.

https://github.com/user-attachments/assets/30398506-4ce3-492f-aa33-2f96a65cb558

What started as an exploration is now packaged as two reusable Android libraries plus a demo app:

- **`:glass`** (`com.materialglass:glass`) — the rendering engine: `GlassEffect`, `Modifier.glass` and `GlassConfig`. Use it to turn any Compose surface into liquid glass.
- **`:components`** (`com.materialglass:components`) — the Material 3 Expressive glass component kit (split button, button group, icon button, FAB menu, floating toolbar, media controls, radial menu), built on `:glass`.
- **`:app`** — the demo: four prototype scenes, the all-components lineup, and per-component playgrounds to tweak the glass and Material 3.

The glass is still experimental and almost entirely GPU cost; treat the API as `0.1.x` and expect it to move.

<!-- Prototypes: Pinboard, Photos, Media Player and Camera, side by side. -->

## Components

| Component | What it does |
|---|---|
| `GlassSplitButton` | Icon and label with a trailing toggle, in five sizes |
| `GlassButtonGroup` | Connected toggles, single or multi select |
| `GlassIconButton` | A single glass icon button, in narrow, default and wide |
| `GlassFabMenu` | Menu items bead out of the FAB |
| `GlassHorizontalFloatingToolbar` | A pill that tucks its FAB in and out |
| `GlassMediaControls` | Play shoots out replay and forward |
| `GlassRadialMenu` | A long-press menu that fans out under the finger |

Every component takes `colors`, `appearance` and its motion settings, with
defaults in its `…Defaults` object.

## Usage

Every glass element must live inside a `GlassEffect`. Everything else in the
effect is the backdrop it refracts.

```kotlin
GlassEffect(Modifier.fillMaxSize()) {
    Box(Modifier.fillMaxSize()) {
        PhotoGrid() // what the glass refracts

        var playing by remember { mutableStateOf(false) }
        GlassMediaControls(
            playing = playing,
            onPlayingChange = { playing = it },
            onReplay = {},
            onForward = {},
            modifier = Modifier.align(Alignment.BottomCenter),
        )
    }
}
```

Or put glass on anything with the `glass` modifier:

```kotlin
GlassEffect {
    Box(
        Modifier
            .size(width = 120.dp, height = 56.dp)
            .glass(
                cornerRadius = 28.dp,
                tint = Color.White.copy(alpha = 0.12f),
                config = GlassConfig(blurRadius = 4.dp),
            )
    )
}
```

Shapes that share a string `group` key render as one surface and blob together
within the group's merge radius:

```kotlin
GlassEffect {
    Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
        Box(
            Modifier.size(56.dp)
                .glass(cornerRadius = 28.dp, group = "pair", groupMergeRadius = 24.dp)
        )
        Box(
            Modifier.size(56.dp)
                .glass(cornerRadius = 28.dp, group = "pair", groupMergeRadius = 24.dp)
        )
    }
}
```

## Using it in another app

The libraries aren't on Maven Central yet. Two ways to consume them:

### 1. Maven Local

Build and install both artifacts to `~/.m2`:

```sh
./gradlew :glass:publishToMavenLocal :components:publishToMavenLocal
```

Add `mavenLocal()` to the repositories in the other project's
`settings.gradle.kts` (before `google()`/`mavenCentral()`), then depend on the
kit — it brings the glass engine transitively:

```kotlin
dependencies {
    implementation("com.materialglass:components:0.1.0")
    // Or just the engine, with no Material components:
    implementation("com.materialglass:glass:0.1.0")
}
```

### 2. Copy the modules

Copy the `glass/` and `components/` folders into the other project, add
`include(":glass", ":components")` to its `settings.gradle.kts`, and add
`implementation(project(":components"))` to the app. The module build files use
the Compose BOM and version-catalog aliases — copy the matching entries from
`gradle/libs.versions.toml` (or replace the aliases with direct coordinates).

**Requirements:** minSdk 34 (Android 14), Jetpack Compose, and a recent
toolchain — built with AGP 9.3, Gradle 9.5, Kotlin 2.3 and Compose BOM
`2026.12.00`, compiling against SDK 37.1. The effect is AGSL
`RuntimeShader` + `RenderEffect`, so it does not run on older Android versions.

To publish to a remote Maven (GitHub Packages, Maven Central, …), add a
`publishing { repositories { maven { … } } }` block to each library module; the
Maven publication and sources jar are already configured.

## How it works

`GlassEffect` draws its content as the backdrop, then hands it to one AGSL
`RuntimeShader` along with every glass shape in the effect (hosted internally
by `GlassScopeNode`). The shader merges the shapes into a single signed
distance field, extrudes it into a beveled surface, and bends the backdrop
through that surface's normals. Glass draws in an overlay above the effect's
other content, so it can sit anywhere in the tree.

The design rules the components follow are in [docs/appearance.md](docs/appearance.md)
and [docs/motion.md](docs/motion.md).

## Running it

Requires Android 14 (API 34) or later.

```sh
./gradlew :app:installDebug
```

To open one screen directly, pass its name:

```sh
adb shell am start -n dev.supergooey.materialglass/.MainActivity --es scene Photos
```

Names: `Pinboard`, `Photos`, `MediaPlayer`, `Camera`, `Lineup`,
`SplitButton`, `ButtonGroup`, `IconButton`, `FabMenu`, `FloatingToolbar`,
`MediaControls`, `RadialMenu`.

## Credits

- [Material Kolor](https://github.com/jordond/MaterialKolor) builds the color schemes from a seed.
- Google Sans Flex and IBM Plex Mono, both under the SIL Open Font License.
- Stock video from [Mixkit](https://mixkit.co).
- [Haze](https://github.com/chrisbanes/haze) was the reference for backdrop capture.
- [Claude](https://claude.com/claude-code) helped carry out some of these ideas along the way.

## License

MIT. See [LICENSE](LICENSE).
