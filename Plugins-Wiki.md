# Plugins Documentation

This directory contains the plugin system for the application. Plugins extend the application's functionality and can be installed, managed, and configured through this system.

## Table of Contents

1. [Plugin System Overview](#plugin-system-overview)
2. [Plugin Architecture](#plugin-architecture)
3. [Core Components](#core-components)
4. [Plugin Installation](#plugin-installation)
5. [Plugin Structure](#plugin-structure)
6. [Override System](#override-system)
7. [Internationalization (i18n)](#internationalization-i18n)
8. [Plugin Lifecycle](#plugin-lifecycle)
9. [Testing](#testing)
10. [Troubleshooting](#troubleshooting)

## Plugin System Overview

The plugin system allows developers to extend the application's capabilities through ZIP-based plugins. Each plugin is identified by a unique `id_plugin` and can declare permissions, dependencies, and a runtime environment.

Plugins are stored in two locations:

- **Built-in plugins**: Under `plugins/` directory (this folder)
- **Installed plugins**: Under the application's user data directory (`app.getPath("userData")/plugins`)

## Plugin Architecture

### Plugin Modes

- **Plugin Mode**: Can be disabled by creating an empty `plugins/lock.json` file
- **Installed Plugins**: ZIP archives that are validated, staged, and left disabled until the user enables them
- **Built-in Plugins**: Directly loaded from the `plugins/` directory

### Plugin Discovery

The installer discovers application module folders under `app/` at install time. A matching top-level ZIP folder maps to `plugins/<module>/<plugin-id>/`.

## Core Components

### 1. Override System (`override/`)

The override engine allows functions to be overridden at runtime with preserved arguments, `this`, and return values.

**Key Features:**

- `.override(implementation, options)` - Replace function implementation
- `.restore()` - Remove all overrides
- `.original` - Read-only reference to original function
- Supports synchronous and asynchronous functions
- Can explicitly call original with `{ withOriginal: true }`

**Usage Example:**

```js
import { createOverrideable } from "./override/override.js";

const showIntro = createOverrideable(function showIntro() {
    // Original implementation
});

showIntro.override(() => {
    // Complete replacement
});

showIntro.restore();
```

### 2. Internationalization (`i18n/`)

Plugin i18n system supports language overriding and deep merging of translations.

**Key Functions:**

- `normalize(payload)` - Normalize locale payload to metadata and translations
- `deepMerge(base, overlay)` - Deep merge two objects
- `resolveLanguage(originalPayload, pluginPayload, selectedLang)` - Resolve language selection
- `applyOverride(originalPayload, pluginPayload, selectedLang)` - Apply plugin overrides

**Plugin Locale Format (`META.json`):**

```json
{
    "name": "Sample Plugin",
    "id_plugin": "sample_plugin",
    "desc": "An example plugin",
    "version": "1.0.0",
    "runtime": "sandbox-worker-v1",
    "entry": "plugins/custom-feature/sample_plugin/app.js",
    "dependencies": {
        "base_plugin": "^1.0.0"
    },
    "permissions": ["ui", "storage", "routes", "i18n"]
}
```

### 3. Plugin Bridge (`pluginBridge`)

Enables communication between plugin worker and application.

**Usage:**

```js
import { createPluginBridge } from "./plugin-core.js";
const bridge = createPluginBridge();
bridge.connect(moduleUrl); // Connect to a module
```

### 4. Plugin Directories

| Directory        | Description                                    |
| ---------------- | ---------------------------------------------- |
| `configuration/` | Plugin for creation_tools/Configuration        |
| `converter/`     | Plugin for Converter                           |
| `creator/`       | Plugin for Creator(The Novel Creation Manager) |
| `custom/`        | Custom plugins (new mini-app or global app)    |
| `ereader/`       | E-book reader plugins                          |
| `i18n/`          | Internationalization files                     |
| `info/`          | Plugin metadata and info                       |
| `mdt/`           | Plugin for MDT(Máy Đọc Truyện)                 |
| `override/`      | Function override bridge                       |
| `parser/`        | Document parsing plugins                       |
| `routes/`        | Route definitions                              |

## Plugin Installation

### Adding a Plugin

1. Use **Add Plugin** to select a ZIP file
2. The installer validates the archive and metadata
3. Files are staged under `plugins/<module>/<plugin-id>/`
4. Each plugin is left disabled until the user enables it

### Plugin Metadata (`META.json`)

Required fields:

- `name` - Plugin display name
- `id_plugin` - Unique plugin identifier
- `desc` - Plugin description
- `version` - Plugin version (semver)
- `runtime` - Target runtime (e.g., `sandbox-worker-v1`)

Optional fields:

- `dependencies` - semver range dependencies
- `optionalDependencies` - optional semver ranges
- `permissions` - Required permissions array

### Plugin Entry Point

For `sandbox-worker-v1` runtime, the entry must be a classic JavaScript file that assigns `self.activate`:

```js
self.activate = async function (api) {
    await api.on("home-render", () => api.toast("Plugin is active"));
};
```

## Plugin Structure

### ZIP Package Format

```
plugin.zip
├── META.json
├── route.js                         # optional
└── plugins/
    ├── mdt/                         # app/<module>/ directory correspondence
    │   └── entry.js
    ├── custom-feature/              # unknown folders are preserved under custom/
    │   └── pages/nested/index.html
    └── i18n/
        └── en-us.json
```

### Built-in Plugin Layout

```
plugins/
├── <module>/                        # e.g., mdt, ereader, custom
│   └── <plugin-id>/                # e.g., hello_world, example_id_plugin
│       ├── app.js                   # Main plugin script
│       ├── index.html               # HTML entry point
│       └── worker.js                # Worker script (if needed)
└── override/                        # Override bridge modules
```

## Override System

### Creating Overrideable Functions

```js
import { createOverrideable } from "./override/override.js";

const myFunction = createOverrideable(function myFunction(param) {
    // Original implementation
});
```

### Override Methods

| Method                               | Description                               |
| ------------------------------------ | ----------------------------------------- |
| `.override(implementation, options)` | Replace with new implementation           |
| `.restore()`                         | Remove all overrides and restore original |
| `.original`                          | Access the original function              |

### Override Options

- `withOriginal: true` - Pass original as first argument to override

**Example withOriginal:**

```js
showIntro.override(
    function (original, ...args) {
        console.log("Before");
        const result = original.apply(this, args);
        console.log("After");
        return result;
    },
    { withOriginal: true },
);
```

## Internationalization (i18n)

### Language Resolution

The i18n system resolves languages with these priorities:

1. Plugin's `plugin_lang_code_overrided` if override mode is active and matches selected language
2. Original language from application locale
3. Fallback to selected language

### Deep Merge

Plugin translations are deep-merged with original translations, ensuring missing keys fall back to the original language.

## Plugin Lifecycle

1. **Discovery** - Plugin ZIP is validated and metadata extracted
2. **Staging** - Files are placed in `plugins/<module>/<plugin-id>/`
3. **Activation** - User enables the plugin via UI
4. **Loading** - Plugin's `self.activate(api)` is called
5. **Deactivation** - Plugin is disabled, state preserved
6. **Uninstallation** - Plugin files removed, metadata cleaned up

## Testing

Run the focused plugin tests:

```sh
node --test libs/plugins/plugin-core.test.cjs libs/plugins/plugin-permission-manager.test.cjs libs/plugins/plugin-runtime.test.cjs libs/plugins/plugin-sandbox.test.cjs libs/plugins/plugin-capability-bridge.test.cjs libs/plugins/plugin-store-sandbox.test.cjs libs/plugins/plugin-loader-compatibility.test.cjs
```

## Troubleshooting

### Common Issues

1. **Plugin Mode disabled**: Check if `plugins/lock.json` exists and remove it to enable
2. **Plugin not loading**: Verify `META.json` has valid format and required fields
3. **Runtime mismatch**: Ensure plugin's `runtime` matches the supported runtime (`sandbox-worker-v1`)
4. **Permission denied**: Check that required permissions are declared in `META.json`
5. **Override conflicts**: Ensure override functions are created before overrides are applied

### Lock File Management

- **Create** `plugins/lock.json` (empty file) to disable Plugin Mode
- **Remove** `plugins/lock.json` to enable Plugin Mode
- This is useful for Capacitor builds and browser environments
