# On-device dictation on Android (sherpa-onnx addon)

OpenChamber's local voice input uses `sherpa-onnx-node`. Upstream ships prebuilt
addons for darwin/linux/win only, so on Android the loader fails with
"platform package not installed". `ocphone-sherpa` builds the missing addon
against upstream's official Termux libraries and the matching wrapper sources.

```
Failed to load sherpa-onnx-node for android-arm64. Node v26.14.0 (ABI 147). Load attempts:
- sherpa-onnx-node: Could not find sherpa-onnx-node. Tried
  ../build/Release/sherpa-onnx.node
  ../build/Debug/sherpa-onnx.node
  ./node_modules/sherpa-onnx-android-arm64/sherpa-onnx.node
  ../sherpa-onnx-android-arm64/sherpa-onnx.node
  ./sherpa-onnx.node
- sherpa-onnx-android-arm64: platform package not installed
```

## Why the npm package can't just work

1. `sherpa-onnx-node`'s `addon.js` looks for a platform package named
   `sherpa-onnx-<platform>-<arch>`. On Android that is
   `sherpa-onnx-android-arm64` — **which does not exist on npm**. Its
   optionalDependencies cover darwin, linux and windows only.
2. The `linux-arm64` build cannot substitute: it is linked against **glibc**
   (`libc.so.6`), while Android uses **bionic**. Different libc, not a path
   problem.
3. `npm install -g @openchamber/web` uses `--ignore-scripts`, and later
   reinstalls replace `node_modules`; any hand-copied native addon is wiped.

The speech model itself is downloaded by OpenChamber's UI (for example
`parakeet-tdt-0.6b-v2-int8` under
`~/.config/openchamber/speech-models/`). Only the native addon is missing.

## Fix: `ocphone-sherpa`

```sh
ocphone-sherpa
```

The script:

1. Finds `@openchamber/web`'s `node_modules/sherpa-onnx-node` and reads its
   exact version (for example `2.0.4`).
2. Downloads the **matching** upstream artifacts:
   - `sherpa-onnx-v<ver>-android-aarch64-termux-shared.tar.bz2` (bionic
     `libsherpa-onnx-c-api.so`, `libonnxruntime.so`, headers),
   - the `v<ver>` source tarball (wrapper in
     `scripts/node-addon-api/src/*.cc`),
   - `node-addon-api@8.9.0` headers.
3. Compiles only the thin N-API wrapper with one `c++` command (no cmake, no
   node-gyp, no native build at server runtime):
   ```sh
   c++ -std=c++17 -shared -fPIC -pthread -O2 -fvisibility=hidden \
     -DNAPI_VERSION=9 -DNODE_GYP_MODULE_NAME=sherpa_onnx \
     -I"$PREFIX/include/node" -Inapi -Ilibs/include \
     src/scripts/node-addon-api/src/*.cc \
     -Llibs/lib -lsherpa-onnx-c-api -lonnxruntime \
     -o sherpa-onnx.node
   ```
4. Installs `sherpa-onnx.node` plus the `.so` files into
   `@openchamber/web/node_modules/sherpa-onnx-node/`.
5. Patches `addon.js` to `process.dlopen`-preload `libonnxruntime.so` and
   `libsherpa-onnx-c-api.so` before requiring the addon. Android's linker
   ignores `DT_RPATH`/`DT_RUNPATH`, so the addon cannot find its sibling `.so`
   files by name; preloading puts them in the global symbol scope. The
   "Module did not self-register" warning from the preload is expected and
   harmless.

The compiled artifacts are cached per version at
`~/.cache/ocphone/sherpa/v<ver>/`, so after an OpenChamber upgrade that replaces
`node_modules`, re-running `ocphone-sherpa` is a fast copy. The script also
installs `clang` via `pkg` if `c++` is missing.

`ocphone install` runs `ocphone-sherpa` automatically after installing
OpenChamber; if that optional step fails, chat still works and it can be retried
later. `ocphone update` refreshes the script alongside the other tool scripts.

**Rebuild the addon whenever `sherpa-onnx-node`'s version changes.** The C++
wrapper API changes between releases (2.0.3 and 2.0.4 differ), so an old addon
must not be copied into a new package. The script handles this by keying both
the build and cache on the installed package version.

## Restart after installing

The running OpenChamber server keeps stale dictation failure state from before
the addon existed. Restart **only** the OpenChamber server after installing or
rebuilding the addon. Do not use `ocphone restart` while an agent session is
active: that also restarts OpenCode, which hosts the running agent. From a
Termux shell with no active session, `ocphone restart` is fine.

## Verification

Transcribe the parakeet model's own test WAV in a fresh process:

```sh
MODEL="$HOME/.config/openchamber/speech-models/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8"
node --input-type=module <<'NODE'
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
const sherpa = require('/data/data/com.termux/files/usr/lib/node_modules/@openchamber/web/node_modules/sherpa-onnx-node');
const d = process.env.HOME + '/.config/openchamber/speech-models/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8';
const wave = sherpa.readWave(`${d}/test_wavs/0.wav`);
const rec = new sherpa.OfflineRecognizer({
  featConfig: { sampleRate: 16000, featureDim: 80 },
  modelConfig: {
    transducer: {
      encoder: `${d}/encoder.int8.onnx`,
      decoder: `${d}/decoder.int8.onnx`,
      joiner: `${d}/joiner.int8.onnx`,
    },
    tokens: `${d}/tokens.txt`,
    modelType: 'nemo_transducer',
    numThreads: 2,
    provider: 'cpu',
    debug: 0,
  },
  decodingMethod: 'greedy_search',
  maxActivePaths: 4,
});
const stream = rec.createStream();
stream.acceptWaveform({ samples: wave.samples, sampleRate: wave.sampleRate });
rec.decode(stream);
console.log(rec.getResult(stream).text);
NODE
```

Expected output:

> Well, I don't wish to see it any more, observed Phebe, turning away her eyes.
> It is certainly very like the old portrait.

## Version history

- `@openchamber/web` 2.9.0 used `sherpa-onnx-node` **2.0.3**.
- `@openchamber/web` 2.10.2 uses `sherpa-onnx-node` **2.0.4**; rebuilt against
  `sherpa-onnx` v2.0.4 Termux shared libs, verified on node v26.14.0 (ABI 147).
- Recipe adapted from upstream's official
  `android-aarch64-termux-shared` release and
  [`Mooling0602/dsh-termux-fix`](https://github.com/Mooling0602/dsh-termux-fix)
  step 6.
