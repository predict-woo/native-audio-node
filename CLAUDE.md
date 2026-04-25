# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TypeScript npm package providing native audio capture for Node.js on macOS and Windows. Uses platform-specific prebuilt binaries distributed via `optionalDependencies` — **no node-gyp required for end users**.

See `packages/native-audio-node/README.md` for end-user API docs.

## Monorepo Layout

```
packages/
  native-audio-node/      # Main TS package — edit src/ here
  darwin-arm64/           # macOS Apple Silicon prebuilt binary
  darwin-x64/             # macOS Intel prebuilt binary
  win32-x64/              # Windows x64 prebuilt binary
  win32-arm64/            # Windows ARM64 prebuilt binary
native/
  napi/audio_napi.cpp     # Node-API wrapper (shared)
  macos/swift/            # macOS Swift implementation
  windows/                # WASAPI implementation
scripts/copy-binary.js    # Copies built .node into matching platform package
CMakeLists.txt            # cmake-js build config
```

`packages/native-audio-node/src/`:
- `index.ts` — public exports
- `binding.ts` — platform/arch detection + native loader
- `types.ts` — public TS interfaces
- `base-recorder.ts` — abstract base, polling loop
- `system-audio-recorder.ts`, `microphone-recorder.ts`
- `devices.ts`, `permission.ts`

## Commands

```bash
pnpm install                  # Install workspace deps

# Build
pnpm run build                # Full: native + copy-binary + ts
pnpm run build:native         # cmake-js compile
pnpm run build:native:debug   # Debug symbols for lldb/gdb
pnpm run rebuild              # cmake-js rebuild (clean compile)
pnpm run clean:native         # cmake-js clean
pnpm run copy-binary          # Move built .node to platform package
pnpm run build:ts             # tsup build of main package
pnpm run dev                  # tsup watch mode

# Publish (platform packages MUST publish before main package)
pnpm run publish:all          # pnpm -r publish --access public
pnpm run version:all          # Bump versions across all workspace packages
```

## Testing

No test framework. Verify changes by running examples after `pnpm run build`:

```bash
node examples/record-system.mjs -d 3
node examples/record-mic.mjs
node examples/test-devices.mjs
node examples/test-permission.mjs
```

## How Binary Loading Works

1. User installs `native-audio-node`
2. npm auto-installs the matching `@native-audio-node/{platform}-{arch}` via `optionalDependencies`
3. `binding.ts` does `require(\`@native-audio-node/${process.platform}-${process.arch}\`)`
4. Platform package exports the `.node` binary directly

After editing native code: `pnpm run build` chains `build:native` → `copy-binary` → `build:ts`. Skipping `copy-binary` leaves stale binary in the platform package.

## Native Addon Interface

```typescript
interface NativeAddon {
  AudioRecorderNative: new () => {
    startSystemAudio(options): void
    startMicrophone(options): void
    stop(): void
    isRunning(): boolean
    processEvents(): NativeEvent[]
  }
  listDevices(): AudioDevice[]
  getDefaultInputDevice(): string | null
  getDefaultOutputDevice(): string | null
  getSystemAudioPermissionStatus(): 'unknown' | 'denied' | 'authorized'
  isSystemAudioPermissionAvailable(): boolean
  requestSystemAudioPermission(callback): void
  getMicPermissionStatus(): 'unknown' | 'denied' | 'authorized'
  requestMicPermission(callback): void
  openSystemSettings(): boolean
}
```

## Platform Notes

- **macOS**: 14.2+ (Sonoma) for system audio. Core Audio for mic. TCC permission required for system audio.
- **Windows**: 10 build 19041+ (2004). WASAPI. Process-specific loopback is **single-PID only** — capturing multiple processes requires multiple recorders.

## Audio Format

Raw PCM. Mono or stereo. 8kHz–48kHz. 32-bit float (default) or 16-bit int. Chunk timing default 200ms, configurable 0–5000ms.

## Code Style

### TypeScript

- ES2022 target, NodeNext modules
- Strict mode — **do not bypass with `as any` or `@ts-ignore`**
- ESM-first (`"type": "module"` everywhere)
- **Local imports must use `.js` extension** (ESM requirement, even for `.ts` source):
  ```typescript
  import { BaseAudioRecorder } from './base-recorder.js'
  import type { AudioChunk } from './types.js'
  ```
- Group imports: external first, blank line, then local
- Use `import type` for type-only imports

### Prettier

```json
{ "trailingComma": "es5", "semi": false, "singleQuote": true, "printWidth": 120 }
```

No semicolons. Single quotes. ES5 trailing commas. 120-col width.

### Naming

| Type | Convention | Example |
|------|------------|---------|
| Variables, functions | camelCase | `sampleRate`, `getDefaultInputDevice` |
| Classes, interfaces | PascalCase | `SystemAudioRecorder`, `AudioChunk` |
| Constants | camelCase or UPPER_SNAKE | `cachedBinding`, `POLL_INTERVAL` |
| Files | kebab-case | `system-audio-recorder.ts` |

### Types

- Public interfaces live in `types.ts`, re-exported via `index.ts`
- Explicit return types on public functions
- Interfaces for object shapes; type aliases for unions
- Custom error classes (e.g. `PermissionError`) with descriptive messages

### Class Pattern

Abstract base with `protected` for subclass-accessible state, `private` for internals:

```typescript
export abstract class BaseAudioRecorder {
  protected events = new EventEmitter()
  protected native: AudioRecorderNativeClass
  private pollInterval: ReturnType<typeof setInterval> | null = null
  abstract start(): Promise<void>
}
```

### Async

Wrap callback-based native APIs in Promises:

```typescript
export function requestSystemAudioPermission(): Promise<boolean> {
  return new Promise((resolve) => {
    loadBinding().requestSystemAudioPermission(resolve)
  })
}
```

### JSDoc

Required on all public APIs. Include `@example`. Mark platform-specific behavior with `**macOS:**` / `**Windows:**` prefixes.

## Adding a New Public API

1. Add interface to `types.ts`
2. Implement in appropriate file
3. Export from `index.ts`
4. JSDoc with `@example`
5. `pnpm run build:ts` to verify

## Debugging Native Code

```bash
pnpm run build:native:debug
# Then attach lldb (macOS) or gdb to the .node binary
```
