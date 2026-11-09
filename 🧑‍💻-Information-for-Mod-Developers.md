# 🧰 Adding it to your project

Artifacts are built by [JitPack](https://jitpack.io/#Darkorg69/LightConfig).

| Artifact | Add it to                                | Coordinate                                                          |
|----------|------------------------------------------|---------------------------------------------------------------------|
| Common   | `common` module of a multiloader project | `com.github.Darkorg69.LightConfig:lightconfig-common:<mod_version>` |
| Fabric   | Fabric module                            | `com.github.Darkorg69.LightConfig:lightconfig-fabric:<mod_version>` |
| Forge    | Forge module                             | `com.github.Darkorg69.LightConfig:lightconfig-forge:<mod_version>`  |

## Multiloader projects

Add each artifact only to the module that needs it:

- **`common`** compiles against `lightconfig-common` with a plain `compileOnly` (or `implementation`).
- **`fabric`** uses `lightconfig-fabric` through Loom's `modImplementation`.
- **`forge`** uses `lightconfig-forge` through `modImplementation` (ModDevGradle) or `fg.deobf` (ForgeGradle / NeoGradle 6).

Each loader jar already contains the common classes, so `lightconfig-common` is only required by the common module.

## Groovy

```groovy
repositories {
    maven { url = "https://jitpack.io" }
}

dependencies {
    // VanillaGradle
    compileOnly "com.github.Darkorg69.LightConfig:lightconfig-common:<mod_version>"
    // Fabric Loom
    modImplementation "com.github.Darkorg69.LightConfig:lightconfig-fabric:<mod_version>"
    // Forge (ModDevGradle)
    modImplementation "com.github.Darkorg69.LightConfig:lightconfig-forge:<mod_version>"
    // Forge (ForgeGradle / NeoGradle 6)
    implementation fg.deobf("com.github.Darkorg69.LightConfig:lightconfig-forge:<mod_version>")
}
```

## Kotlin DSL

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    // VanillaGradle
    compileOnly("com.github.Darkorg69.LightConfig:lightconfig-common:<mod_version>")
    // Fabric Loom
    modImplementation("com.github.Darkorg69.LightConfig:lightconfig-fabric:<mod_version>")
    // Forge (ModDevGradle)
    modImplementation("com.github.Darkorg69.LightConfig:lightconfig-forge:<mod_version>")
    // Forge (ForgeGradle / NeoGradle 6)
    implementation(fg.deobf("com.github.Darkorg69.LightConfig:lightconfig-forge:<mod_version>"))
}
```

## Declaring the runtime dependency

Light Config stays a separate mod, so declare it in your mod's metadata.

**Fabric — `fabric.mod.json`:**

```json
"depends": {
  "lightconfig": ">=<mod_version>"
}
```

**Forge — `META-INF/mods.toml`:**

```toml
[[dependencies.<your_mod_id>]]
modId = "lightconfig"
mandatory = true
versionRange = "[<mod_version>,)"
ordering = "AFTER"
side = "BOTH"
```

# 📝 Creating a mod config class

Defining a config is super easy and similar to how Forge defines configs.

<details>
<summary>📄 Show code</summary>

```java
public final class ExampleConfig {
    public static final ExampleClient CLIENT;
    public static final ModConfig CLIENT_SPEC;

    public static final ExampleServer SERVER;
    public static final ModConfig SERVER_SPEC;

    static {
        Pair<ExampleClient, ModConfig> pair = ConfigRegistry.configureClient("example_mod", "example_config_filename", ExampleClient::new);
        CLIENT = pair.getLeft();
        CLIENT_SPEC = pair.getRight();
    }

    static {
        Pair<ExampleServer, ModConfig> pair = ConfigRegistry.configureServer("example_mod", "example_config_filename", ExampleServer::new);
        SERVER = pair.getLeft();
        SERVER_SPEC = pair.getRight();
    }

    public static class ExampleClient {
        public ExampleClient(ConfigBuilder pConfigBuilder) {

        }
    }

    public static class ExampleServer {
        public ExampleServer(ConfigBuilder pConfigBuilder) {

        }
    }
}
```

</details>

# 🚀 Register entrypoint

Register your configs during your mod initialization.

<details>
<summary>📄 Show code</summary>

```java
// Call from common initialization so both sides know the server spec.
public static void initCommon() {
    LightConfig.register(SERVER_SPEC);
}

// Call from client initialization, server shouldn't know about the client spec.
public static void initClient() {
    LightConfig.register(CLIENT_SPEC);
}
```

</details>

# 🧩 Creating a config without a holder class

If you do not need typed getters, use `ConfigRegistry.createClientConfig` / `createServerConfig` instead. They take a `Consumer<ConfigBuilder>` and return a
`ModConfig` directly, so no static holder class is required.

<details>
<summary>📄 Show code</summary>

```java
public static final ModConfig CLIENT_SPEC = ConfigRegistry.createClientConfig("example_mod", "example_config_filename", pBuilder -> pBuilder.define("showHud", true, "Whether to show the HUD."));

public static final ModConfig SERVER_SPEC = ConfigRegistry.createServerConfig("example_mod", "example_config_filename", pBuilder -> pBuilder.defineInRange("radius", 8, 0, 32, "Maximum radius."));
```

</details>

Register the returned specs exactly like the holder-based configs above. Read values with `SERVER_SPEC.get("radius")`, or use `SERVER_SPEC.getValue("radius")`
when you need the `Optional<ConfigValue<?>>` itself.

# 🔢 Supported config value types

| Type           | Builder method                                                   |
|----------------|------------------------------------------------------------------|
| `boolean`      | `define(key, default)`                                           |
| `int`          | `define(key, default)` · `defineInRange(key, default, min, max)` |
| `long`         | `define(key, default)` · `defineInRange(key, default, min, max)` |
| `float`        | `define(key, default)` · `defineInRange(key, default, min, max)` |
| `double`       | `define(key, default)` · `defineInRange(key, default, min, max)` |
| `Enum`         | `define(key, default)` · `define(key, default, allowed...)`      |
| `String`       | `define(key, default)`                                           |
| `List<String>` | `defineList(key, default)`                                       |

# ⚙️ Defining config values

Values are defined with `ConfigBuilder`. Every `define*` method also has an overload with a trailing `String` comment that is written to the TOML file.

<details>
<summary>📄 Show code</summary>

```java
public static class Example {
    public BooleanValue booleanValue;
    public IntValue intValue;
    public LongValue longValue;
    public FloatValue floatValue;
    public DoubleValue doubleValue;
    public StringValue stringValue;
    public ListStringValue listStringValue;
    public EnumValue<TestEnum> enumValue;

    public Example(ConfigBuilder pConfigBuilder) {
        this.booleanValue = pConfigBuilder.define("booleanValue", false, "Example Description");
        this.intValue = pConfigBuilder.defineInRange("intValue", 0, 0, 100, "Example Description");
        this.longValue = pConfigBuilder.defineInRange("longValue", 0L, 0L, 100L, "Example Description");
        this.floatValue = pConfigBuilder.defineInRange("floatValue", 0.0F, 0.0F, 100.0F, "Example Description");
        this.doubleValue = pConfigBuilder.defineInRange("doubleValue", 0.0D, 0.0D, 100.0D, "Example Description");
        this.stringValue = pConfigBuilder.define("stringValue", "Hello, World!", "Example Description");
        this.listStringValue = pConfigBuilder.defineList("listStringValue", Arrays.asList("examplemod:exampleitem", "example_mod:example_item"), "Example Description");
        this.enumValue = pConfigBuilder.define("enumValue", ExampleEnum.A, "Example Description");
    }
}
```

</details>

# 🔍 Reading values from code

| Getter                               | Returns              |
|--------------------------------------|----------------------|
| `ExampleServer.radius.get()`         | Synced / local value |
| `ExampleServer.radius.getDefault()`  | Default value        |
| `ExampleServer.radius.getMinValue()` | Minimum value        |
| `ExampleServer.radius.getMaxValue()` | Maximum value        |

# 📁 Config files and defaults

Every config lives in a folder named after the owning mod ID, so multiple mods can safely use the same file name.

| Type             | Location                                                  |
|------------------|-----------------------------------------------------------|
| Client           | `<root>/config/<mod_id>/<name>-client.toml`               |
| Server (World)   | `<root>/<world>/serverconfig/<mod_id>/<name>-server.toml` |
| Server (Default) | `<root>/defaultconfigs/<mod_id>/<name>-server.toml`       |