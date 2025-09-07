# CoffeeScript to TypeScript Migration Plan

## Overview

This document outlines the strategy for migrating the MicroStudio codebase from CoffeeScript to TypeScript. The goal is to eliminate the CoffeeScript compilation layer and modernize the codebase with proper type safety.

## Current State Analysis

- **Mixed codebase**: Both `.coffee` source files and compiled `.js` files exist
- **No active compilation**: No watch processes or automatic compilation detected
- **Manual compilation required**: Changes to `.coffee` files require manual recompilation
- **Outdated JavaScript patterns**: Compiled JS uses `var`, function wrappers, and older syntax

## Migration Strategy

### Phase 1: Assessment and Preparation (1-2 days)

1. **Audit existing files**
   ```bash
   # Count CoffeeScript files
   find . -name "*.coffee" | wc -l
   
   # List all CoffeeScript files by directory
   find . -name "*.coffee" | sort
   ```

2. **Identify critical paths**
   - Server core files (`server/server.coffee`, `server/webapp.coffee`)
   - API endpoints (`server/api.coffee`)
   - Database layer (`server/db/`)
   - Session management (`server/session/`)

3. **Set up TypeScript environment**
   ```bash
   npm install --save-dev typescript @types/node @types/ws
   npx tsc --init
   ```

### Phase 2: Core Infrastructure Migration (3-5 days)

**Priority Order:**
1. Database and core utilities (`server/db/`)
2. Session management (`server/session/`)
3. Main server files (`server/server.coffee`, `server/webapp.coffee`)
4. API layer (`server/api.coffee`)

**Migration Process per File:**
1. Copy the compiled `.js` file to `.ts`
2. Add TypeScript interfaces and types
3. Modernize JavaScript syntax:
   - Replace `var` with `const/let`
   - Convert function expressions to arrow functions
   - Remove CoffeeScript binding patterns
   - Add proper error handling
4. Test the converted file
5. Delete the original `.coffee` file

### Phase 3: Application Layer Migration (5-7 days)

**Areas to convert:**
- Build system (`server/build/`)
- Content management (`server/content/`)
- Forum functionality (`server/forum/`)
- Relay system (`server/relay/`)
- File storage (`server/filestorage/`)

### Phase 4: Frontend Migration (3-5 days)

**Client-side CoffeeScript files:**
- Editor components (`static/js/editor/`)
- Project management (`static/js/project/`)
- Language parsers (`static/js/languages/`)

## Migration Template

### Before (CoffeeScript-compiled JavaScript)
```javascript
var MyClass;
MyClass = (function() {
  function MyClass(config) {
    this.config = config != null ? config : {};
  }
  
  MyClass.prototype.method = function() {
    return (function(_this) {
      return function() {
        return _this.config.value;
      };
    })(this);
  };
  
  return MyClass;
})();
```

### After (Modern TypeScript)
```typescript
interface MyClassConfig {
  value?: string;
  // other properties
}

class MyClass {
  private config: MyClassConfig;
  
  constructor(config: MyClassConfig = {}) {
    this.config = config;
  }
  
  method(): string | undefined {
    return this.config.value;
  }
}
```

## TypeScript Configuration

### Recommended `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "commonjs",
    "lib": ["ES2018"],
    "outDir": "./dist",
    "rootDir": "./server",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true
  },
  "include": ["server/**/*"],
  "exclude": ["node_modules", "**/*.test.ts"]
}
```

## Testing Strategy

1. **Unit testing setup**
   ```bash
   npm install --save-dev jest @types/jest ts-jest
   ```

2. **Migration testing process**
   - Run existing functionality tests after each file conversion
   - Add new TypeScript-specific tests
   - Verify API endpoints still work correctly

## Build Process Changes

### Current Build (if any)
```bash
# Remove CoffeeScript compilation
coffee -c server/
```

### New Build Process
```bash
# TypeScript compilation
npx tsc

# Or with watch mode for development
npx tsc --watch
```

## File-by-File Migration Checklist

For each file being migrated:

- [ ] Copy `.js` file to `.ts`
- [ ] Add proper TypeScript interfaces for data structures
- [ ] Replace `var` with `const/let`
- [ ] Convert function expressions to arrow functions where appropriate
- [ ] Remove CoffeeScript binding patterns `(function(_this) { ... })(this)`
- [ ] Add proper return types to functions
- [ ] Add error handling with typed exceptions
- [ ] Test the converted functionality
- [ ] Update any imports/requires to reference the new TypeScript file
- [ ] Delete the original `.coffee` file
- [ ] Commit the changes

## Risk Mitigation

1. **Backup strategy**: Work on a separate branch for each major component
2. **Incremental deployment**: Convert and test one module at a time
3. **Rollback plan**: Keep compiled `.js` files until migration is complete and tested
4. **Documentation**: Update any build documentation and deployment scripts

## Timeline Estimation

- **Phase 1 (Preparation)**: 1-2 days
- **Phase 2 (Core Infrastructure)**: 3-5 days  
- **Phase 3 (Application Layer)**: 5-7 days
- **Phase 4 (Frontend)**: 3-5 days
- **Testing and Documentation**: 2-3 days

**Total Estimated Time**: 14-22 days

## Benefits After Migration

1. **No compilation step** for development (direct TypeScript compilation)
2. **Type safety** catches errors at compile time
3. **Better IDE support** with IntelliSense and refactoring
4. **Modern JavaScript features** improve code readability
5. **Easier onboarding** for new developers
6. **Better debugging** with source maps and direct source code
7. **Improved maintainability** with explicit interfaces and types

## Getting Started

1. Create a new branch: `git checkout -b migrate-to-typescript`
2. Start with Phase 1 assessment
3. Begin with the smallest, most isolated modules first
4. Test thoroughly before proceeding to the next module

---

*This migration will significantly improve the codebase quality and developer experience while eliminating the unnecessary CoffeeScript compilation layer.*
