# FFShell FFmpeg Runtime Builder for Android

Build and package FFmpeg runtime packages for FFmpegRuntime.

A runtime package is a single `.zip` that can be imported in the app's **System → Add Runtime** screen. It contains:

* `<abi>/libffmpeg.so` for each built ABI
* `manifest.json` (version, build type, FFmpeg configuration/version, ABI checksums, alignment, license, SDK/API details)
* `LICENSE`
* `INSTALL.txt`

Supported ABIs:

| Android ABI | `android.sh --arch` value |
| --- | --- |
| `arm64-v8a` | `armv8a` (or `arm64-v8a`) |
| `armeabi-v7a` | `armv7a` (or `armeabi-v7a`) |
| `x86` | `x86` |
| `x86_64` | `x86-64` (or `x86_64`) |

The build uses Android NDK `r28c` (auto-provisioned if missing), Android API 25 minimum, and validates ELF type, SONAME, exported FFShell symbols, 16 KB page alignment, and unwanted `DT_NEEDED` dependencies.

## Build Types

| Type | Flag / workflow input | Contents | Distribution |
| --- | --- | --- | --- |
| Minimal | default (no flag) / `Minimal` | LGPL/permissive codecs and libs, no GPL/non-free components, no network protocols | LGPL-2.1-or-later; suitable for the bundled app runtime |
| GPL | `--gpl` / `GPL` | Full feature set with GPL components (x264, x265, xvid, etc.), no non-free libraries | GPL terms; redistributable with source compliance |
| Full | `--full` / `Full` | GPL plus non-free libraries (for example `libfdk-aac`) | Not redistributable; local/private testing only |

**Important:** the GitHub package workflow defaults to `GPL` for manual runs. Select **`Minimal`** explicitly when building the LGPL bundled runtime.

## GitHub Actions: Build a Runtime Package (Recommended)

Use the packaging workflow, not the raw compile workflow, to get an importable runtime `.zip`.

1. Fork this repository.
2. Open your fork on GitHub and enable **Actions** if prompted.
3. Open **Actions → Build and Release FFmpeg Runtime Package** (`package.yml`).
4. Click **Run workflow**.
5. Choose **Build Type**: `Minimal`, `GPL`, or `Full`.
6. Run the workflow.

What happens:

1. The reusable `Build FFShell FFmpeg runtime for Android` (`compile.yml`) workflow builds all four ABIs in parallel.
2. The package job downloads all per-ABI artifacts into `combined/`.
3. `package.sh` stages the libraries, creates `manifest.json`, generates the runtime zip, and writes checksums.
4. On manual runs, the workflow uploads the final package artifact named:

```text
ffmpeg-runtime-<version>-<build_type>
```

Download that artifact and extract the runtime `.zip` inside it. The zip is ready to import into the app. Manual-run artifacts are retained for 30 days and do not create a GitHub Release.

### Publishing a Release with a Tag

Push a tag matching `v*` (for example `v1.0.0`):

```bash
git tag v1.0.0
git push origin v1.0.0
```

The `Build and Release FFmpeg Runtime Package` workflow automatically builds the `GPL` runtime package and creates a GitHub Release containing:

* `ffmpeg-runtime-<version>-gpl.zip`
* `manifest.json`
* `sha256sums.txt`

It then removes the intermediate per-ABI `ffshell-libffmpeg-*` artifacts. To publish a `Minimal` or `Full` package instead, run the package workflow manually and use its uploaded artifact.

### Per-ABI Compile Workflow (Advanced)

**Actions → Build FFShell FFmpeg runtime for Android** (`compile.yml`) builds only raw per-ABI artifacts named `ffshell-libffmpeg-<abi>` containing:

```text
<abi>/lib/libffmpeg.so
<abi>/include/...
```

These are build inputs for the packaging workflow, not the final runtime package. Use `package.yml` when you want a zip to import into FFmpegRuntime.

## Local Build and Package

### Requirements

* Linux or macOS shell with `bash`, `git`, `python3`, `zip`/`unzip`
* Build tools: `build-essential` (or compiler/make toolchain), `meson`, `ninja-build`, `nasm`, `pkg-config`, `autoconf`, `patch`, `file`, `cmake`
* Android NDK `r28c`; if not installed, `android.sh` attempts to provision it automatically

### Option 1: One-Step Wrapper (Recommended)

`build.sh` copies the source to a temporary directory, runs `android.sh`, runs `package.sh`, and copies the package output back to `build/package/`.

```bash
chmod +x build.sh android.sh package.sh

# Minimal LGPL runtime for all four ABIs
./build.sh

# Minimal LGPL runtime for selected ABIs
./build.sh --arch armv8a,armv7a,x86,x86-64

# GPL runtime
./build.sh --arch armv8a,armv7a,x86,x86-64 --gpl

# Full (non-free) runtime
./build.sh --arch armv8a,armv7a,x86,x86-64 --full
```

Useful wrapper flags:

* `--keep-temp` keeps the temporary build directory for inspection
* `--no-package` runs only the raw library build (skips `package.sh`)

### Option 2: Manual Two-Step Build

```bash
chmod +x android.sh package.sh

# Build all four ABIs with the chosen build type
./android.sh --arch armv8a,armv7a,x86,x86-64          # Minimal
./android.sh --arch armv8a,armv7a,x86,x86-64 --gpl    # GPL
./android.sh --arch armv8a,armv7a,x86,x86-64 --full   # Full

# Package the built libraries into a runtime zip
./package.sh
```

`package.sh` infers `build_type` and license from the build configuration when not supplied. You can pass them explicitly:

```bash
BUILD_TYPE=minimal ./package.sh
# or: ./package.sh <version> <build_type>
```

Build all four ABIs to produce a complete package. If only some ABIs are built, packaging still succeeds with a warning and creates a partial package for the available ABIs.

## Package Output

Local builds write to:

```text
build/package/ffmpeg-runtime-<version>-<build_type>.zip
build/package/manifest.json
```

Inspect the package before importing:

```bash
unzip -l build/package/ffmpeg-runtime-*.zip
unzip -p build/package/ffmpeg-runtime-*.zip manifest.json | python3 -m json.tool
```

Expected flat package layout (no outer folder):

```text
manifest.json
LICENSE
INSTALL.txt
arm64-v8a/libffmpeg.so
armeabi-v7a/libffmpeg.so
x86/libffmpeg.so
x86_64/libffmpeg.so
```

`manifest.json` includes `version`, `build_type`, `ffmpeg_version`, `ffmpeg_configuration`, `api_level`, `ndk`, `abIs`, `minSdk`, `license`, `build_date`, and per-ABI `path`, `size`, `sha256`, `soname`, and `align`.

## Import the Runtime in the App

Copy the generated `ffmpeg-runtime-*.zip` to your Android device, then:

1. Open FFmpegRuntime.
2. Go to **System → Runtime**.
3. Tap **Add Runtime** and select the zip.
4. Activate the imported runtime. The installer validates `manifest.json` and extracts only the library matching the device ABI.

## License

See `LICENSE`. Bundled Minimal builds are LGPL-2.1-or-later with vetted LGPL/permissive codec libraries. Verify FFmpeg and all third-party codec/library licenses, notices, source offers, and patent considerations before distributing custom builds. GPL builds require GPL compliance; Full builds include non-free components and are not redistributable.
