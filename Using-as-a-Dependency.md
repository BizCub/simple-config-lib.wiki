Simple Config Lib can be added to another mod's build as a Gradle dependency.

Two repositories are available:

- **Modrinth Maven** — recommended; coordinates use a readable version number.
- **CurseMaven** — alternative; coordinates use a numeric file ID.

---

## Modrinth Maven

Project ID: `PY2YT7QI`.

```groovy
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content { includeGroup "maven.modrinth" }
    }
}

dependencies {
    implementation "maven.modrinth:PY2YT7QI:<version>"
}
```

Coordinate format: `maven.modrinth:<projectId-or-slug>:<versionNumber-or-versionId>`.

- `<projectId>` — `PY2YT7QI` (the slug `simple-config-lib` also works).
- `<version>` — a readable version number from [Modrinth](https://modrinth.com/mod/simple-config-lib/versions), including any Minecraft suffix, or the `versionId` from the version page URL (`.../version/<versionId>`).

---

## CurseMaven (alternative)

CurseForge project ID: `1652755`.

```groovy
repositories {
    maven {
        name = "CurseMaven"
        url = "https://cursemaven.com"
        content { includeGroup "curse.maven" }
    }
}

dependencies {
    implementation "curse.maven:simple-config-lib-1652755:<fileId>"
}
```

Coordinate format: `curse.maven:<slug>-<projectId>:<fileId>`.

- `<slug>` — any readable label (only affects the cache name).
- `<projectId>` — `1652755`.
- `<fileId>` — the numeric ID of the **specific file**, visible in the file page URL: `.../files/<fileId>`.

Unlike Modrinth Maven, the dependency is tied to a **file ID** rather than a version number, so you must pick the file matching the desired Minecraft version + loader, and update the ID manually when upgrading.

---

## Fabric

For Fabric Legacy consumers, replace `implementation` with `modImplementation`.

The repository and coordinate formats stay the same; only the dependency configuration changes.

## Runtime setup

- On Fabric, include **Fabric API**. Forge and NeoForge require no extra SCL dependency.
- Declare `simple_config_lib` in your loader metadata if the mod requires it. For optional integration, check for SCL before loading classes that reference its types.
- For multiplayer, install compatible SCL and mod versions on both sides. See [[Networking]].

Continue with [[Getting Started]].
