# CloudBeaver Settings System Overview

## Architecture Overview

The CloudBeaver settings system is a hierarchical, layered configuration management system that resolves settings from multiple sources with priority-based inheritance. Settings are resolved through a chain of layers, where higher-level layers can override values from lower-level layers.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Settings Resolution Flow                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐    ┌──────────────┐ │
│  │ Settings        │    │ Settings        │    │  Settings    │ │
│  │ Consumers       │◄───┤ Resolver        │◄───┤  Sources     │ │
│  │                 │    │ Service         │    │              │ │
│  └─────────────────┘    └─────────────────┘    └──────────────┘ │
│                                │                                │
│                                ▼                                │
│                    ┌─────────────────┐                          │
│                    │ Layer System    │                          │
│                    │ (Hierarchy)     │                          │
│                    └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### SettingsSource (Abstract Base Class)
**Location:** `core-settings/src/SettingsSource.ts`

The abstract base class that all settings sources must extend. Provides:
- Observable state management via MobX
- CRUD operations: `has()`, `getValue()`, `setValue()`, `clear()`
- Change notifications through `onUpdate` executor
- Snapshot functionality for persistence

### SettingsResolverService
**Location:** `core-settings/src/SettingsResolverService.ts`

Central coordinator service that:
- Registers settings sources for specific layers
- Resolves setting values by walking up the layer hierarchy
- Provides the main API for settings access: `getValue()`, `setValue()`, `has()`
- Manages the mapping between layers and their corresponding sources

### Layer System
**Location:** `core-settings/src/SettingsLayer.ts`

Defines the hierarchical structure using `ISettingsLayer` interface:
- Each layer has a `parent`, `level`, and `name`
- Level is automatically calculated from hierarchy depth
- Layers are created using `createSettingsLayer(parent, name)` pattern

## Layer Hierarchy

Settings layers are **global scope objects** that are exported and used across different plugins. They form a strict hierarchy from lowest to highest priority:

```
ROOT_SETTINGS_LAYER (level 0)
├── PRODUCT_SETTINGS_LAYER (level 1)
    ├── SERVER_SETTINGS_LAYER (level 2)  
        ├── SESSION_SETTINGS_LAYER (level 3)
            ├── USER_SETTINGS_LAYER (level 4)
                ├── TEAM_SETTINGS_LAYER (level 5)
                    ├── ROLE_SETTINGS_LAYER (level 6)
                        └── HIGHEST_SETTINGS_LAYER (level 7)
```

**Layer Details:**

| Layer | Level | Purpose | Defined In |
|-------|-------|---------|------------|
| `ROOT_SETTINGS_LAYER` | 0 | Base layer, foundation for all settings | `core-settings/SettingsLayer.ts` |
| `PRODUCT_SETTINGS_LAYER` | 1 | Product-level configuration | `core-product/ProductSettingsService.ts` |
| `SERVER_SETTINGS_LAYER` | 2 | Server configuration settings | `core-root/Settings/ServerSettingsService.ts` |
| `SESSION_SETTINGS_LAYER` | 3 | Session-specific settings | `core-root/Settings/SESSION_SETTINGS_LAYER.ts` |
| `USER_SETTINGS_LAYER` | 4 | User-specific preferences | `core-root/Settings/USER_SETTINGS_LAYER.ts` |
| `TEAM_SETTINGS_LAYER` | 5 | Team-level settings (EE) | `core-root/Settings/TEAM_SETTINGS_LAYER.ts` |
| `ROLE_SETTINGS_LAYER` | 6 | Role-based settings (EE) | `core-root/Settings/ROLE_SETTINGS_LAYER.ts` |
| `HIGHEST_SETTINGS_LAYER` | 7 | Highest priority overrides | `core-root/Settings/HIGHEST_SETTINGS_LAYER.ts` |

**Priority Resolution:**
- Higher level numbers = higher priority
- Settings from higher layers override those from lower layers
- Each layer can inherit settings from its parent chain
- The `SettingsResolverService` walks up the hierarchy to resolve values

**Layer Creation Pattern:**
```typescript
export const CHILD_LAYER = createSettingsLayer(PARENT_LAYER, 'child_name');
```

## Settings Sources

### Core Settings Sources

| Class | Purpose | Layer | Package |
|-------|---------|-------|---------|
| `ProductSettingsService` | Product-level defaults | PRODUCT | `core-product` |
| `ServerSettingsService` | Server configuration | SERVER | `core-root` |
| `UserSettingsService` | User preferences | SESSION | `core-settings-user` |

### Enterprise Settings Sources (EE Only)

| Class | Purpose | Layer | Package |
|-------|---------|-------|---------|
| `SessionPermissionsSourceService` | User permission settings | USER | `plugin-user-permissions` |
| `TeamSettingsSource` | Team-based settings | Varies | `plugin-team-permissions-administration` |
| `AuthRoleSettingsResolverSource` | Role-based access control | HIGHEST/SERVER | `plugin-auth-role-access` |
| `FileSystemSettingsResolverSource` | File system configuration | HIGHEST | `plugin-auth-role-access` |

## Usage Patterns

### Layer Registration
Layers are global scope objects typically exported from files and registered in plugin bootstrap services:

```typescript
// In PluginBootstrap.register() method
@injectable()
export class PluginBootstrap extends Bootstrap {
  constructor(
    private readonly settingsResolverService: SettingsResolverService,
    private readonly userSettingsService: UserSettingsService,
  ) {
    super();
  }

  override register(): void {
    // Register settings source for a specific layer
    this.settingsResolverService.addResolver(SESSION_SETTINGS_LAYER, this.userSettingsService);
  }
}
```

### Settings Source Implementation
```typescript
@injectable()
export class MySettingsService extends SettingsSource {
  private readonly settings: Map<string, any>;

  constructor() {
    super();
    this.settings = new Map();
    makeObservable(this, {
      settings: observable.shallow,
    });
  }

  override has(key: any): boolean {
    return this.settings.has(key) || super.has(key);
  }

  getValue(key: any): any {
    return this.settings.get(key);
  }

  override setValue(key: any, value: any): void {
    this.update(() => {
      this.settings.set(key, value);
    });
  }

  async save(): Promise<void> {
    // Implement persistence logic
  }
}
```

### Settings Resolution
```typescript
// Consumers use SettingsResolverService
constructor(private readonly settingsResolverService: SettingsResolverService) {}

// Get setting value (walks up hierarchy)
const value = this.settingsResolverService.getValue('my.setting.key');

// Set setting value (on appropriate layer)
this.settingsResolverService.setValue('my.setting.key', 'new value');
```

## Enterprise Features

### Role-Based Access Control (RBAC)
**Package:** `plugin-auth-role-access`

The CloudBeaver Enterprise Edition includes sophisticated role-based access control through specialized settings sources:

**AuthRoleSettingsResolverSource:** Provides role-based settings resolution
- Configures feature access based on user roles (VIEWER, EDITOR, MANAGER, etc.)
- Uses `HIGHEST_SETTINGS_LAYER` for role restrictions
- Uses `SERVER_SETTINGS_LAYER` for default role configurations

**Example role-based configurations:**
```typescript
// Disable data editing for VIEWER role
this.createResolver(HIGHEST_SETTINGS_LAYER, this.dataViewerSettingsService.settings).configure({
  VIEWER: {
    'plugin.data-viewer.disableEdit': true,
  },
});

// Disable SQL editor for VIEWER and EDITOR roles
this.createResolver(HIGHEST_SETTINGS_LAYER, this.sqlEditorSettingsService.settings).configure({
  VIEWER: {
    'plugin.sql-editor.disabled': true,
  },
  EDITOR: {
    'plugin.sql-editor.disabled': true,
  },
});
```

### Team-Based Settings
**Package:** `plugin-team-permissions-administration`

**TeamSettingsSource:** Manages team-level configuration
- Used within team permission forms for configuration
- Created as needed rather than globally registered
- Provides team-specific settings management

### Permission-Based Settings
**Package:** `plugin-user-permissions`

**SessionPermissionsSourceService:** User permission-based settings
- Registered on `USER_SETTINGS_LAYER` 
- Provides user-specific permission settings
- Integrates with authentication and authorization systems

### File System Settings (Multi-Project)
**Package:** `plugin-auth-role-access`

**FileSystemSettingsResolverSource:** Project-specific file system settings
- Registered on `HIGHEST_SETTINGS_LAYER`
- Handles multi-project workspace configurations
- Provides project-scoped file system access settings

## Interfaces and APIs

### ISettingsLayer
```typescript
interface ISettingsLayer {
  parent: ISettingsLayer | null;
  level: number;
  name: string;
}
```

### SettingsSource Methods
```typescript
abstract class SettingsSource {
  abstract has(key: any): boolean;
  abstract getValue(key: any): any;
  abstract setValue(key: any, value: any): void;
  abstract clear(): void;
  abstract save(): Promise<void>;
  
  // Observable state management
  readonly onUpdate: IExecutor<void>;
}
```

### SettingsResolverService API
```typescript
class SettingsResolverService {
  addResolver(layer: ISettingsLayer, source: SettingsSource): void;
  getValue(key: any): any;
  setValue(key: any, value: any): void;
  has(key: any): boolean;
}
```

This settings system provides CloudBeaver with flexible, hierarchical configuration management that supports both community and enterprise features while maintaining clean separation of concerns and extensibility.