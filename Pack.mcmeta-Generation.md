# Pack Metadata (`pack.mcmeta`)

Pantheon provides a simplified API for generating `pack.mcmeta` files without having to manually construct Mojang's JSON schema.

## Basic Example

```java
PackMCMeta meta = PackMCMeta.builder()
    .description("My Awesome Resource Pack")
    .packFormat(61)
    .supports(61, 81)
    .build();
```

This produces a `pack.mcmeta` file similar to:

```json
{
  "pack": {
    "description": "My Awesome Resource Pack",
    "pack_format": 61,
    "min_format": 61,
    "max_format": 81,
    "supported_formats": {
      "min_inclusive": 61,
      "max_inclusive": 81
    }
  }
}
```

---

## Description

Sets the pack description shown in Minecraft.

```java
.description("My Resource Pack")
```

---

## Pack Format

Sets the primary pack format.

```java
.packFormat(61)
```

Result:

```json
{
  "pack": {
    "pack_format": 61
  }
}
```

---

## Supported Formats

Defines the range of supported pack formats.

```java
.supports(61, 81)
```

Result:

```json
{
  "pack": {
    "min_format": 61,
    "max_format": 81,
    "supported_formats": {
      "min_inclusive": 61,
      "max_inclusive": 81
    }
  }
}
```

---

## Feature Flags

Enable experimental Minecraft features.

```java
.addFeature("minecraft:bundle")
.addFeature("minecraft:vanilla")
```

Result:

```json
{
  "features": {
    "enabled": [
      "minecraft:bundle",
      "minecraft:vanilla"
    ]
  }
}
```

---

## Filters

Filters files from lower-priority packs.

```java
.addFilter(
    "minecraft",
    "textures/.*"
)
```

Result:

```json
{
  "filter": {
    "block": [
      {
        "namespace": "minecraft",
        "path": "textures/.*"
      }
    ]
  }
}
```

Multiple filters may be added:

```java
.addFilter("minecraft", "textures/.*")
.addFilter("example", "models/.*")
```

---

## Overlays

Adds version-specific overlays.

```java
.addOverlay(
    "legacy_models",
    46,
    60
)
```

Result:

```json
{
  "overlays": {
    "entries": [
      {
        "directory": "legacy_models",
        "min_format": 46,
        "max_format": 60,
        "formats": {
          "min_inclusive": 46,
          "max_inclusive": 60
        }
      }
    ]
  }
}
```

Multiple overlays are supported.

```java
.addOverlay("legacy_models", 46, 60)
.addOverlay("modern_models", 61, 81)
```

---

## Languages

Registers additional languages.

```java
.addLanguage(
    "pirate_en",
    "Pirate Speak",
    "Seven Seas",
    false
)
```

Result:

```json
{
  "language": {
    "pirate_en": {
      "name": "Pirate Speak",
      "region": "Seven Seas",
      "bidirectional": false
    }
  }
}
```

### Bidirectional Languages

For right-to-left languages:

```java
.addLanguage(
    "ar_sa",
    "Arabic",
    "Saudi Arabia",
    true
)
```

---

## Complete Example

```java
PackMCMeta meta = PackMCMeta.builder()
    .description("Pantheon Example Pack")
    .packFormat(61)
    .supports(61, 81)

    .addFeature("minecraft:bundle")

    .addFilter(
        "minecraft",
        "textures/.*"
    )

    .addOverlay(
        "legacy_models",
        46,
        60
    )

    .addLanguage(
        "en_us",
        "English",
        "United States",
        false
    )

    .build();
```

Once configured, serialize the metadata:

```java
PackMCMetaSerializer.serialize(
    packDirectory,
    meta
);
```

This will generate the `pack.mcmeta` file in the specified pack directory.
