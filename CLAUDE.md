# scrim

A theatre gauze, for Resolume Arena/Avenue, as one FFGL **mixer**: a projection on the gauze
(Src), a scene behind it (Dest), and the light that decides which one the audience sees. What
the audience sees is the light the threads reflect plus the light through the holes; the
projection's light through the holes lands on the set, magnified, dimmer and out of focus;
the weave beats against the projector's pixels. C++/GLSL, CMake MODULE → universal `.bundle`
(macOS) + Windows `.dll`. MIT.

| id | display name | bundle | type | inputs |
| --- | --- | --- | --- | --- |
| `SM01` | `SW Scrim` | `Scrim.bundle`, `com.stoatworks.ffgl.scrim` | mixer | Dest = the layer below (the scene behind), Src = this layer (the projection) |

Read `AGENTS.md` before touching the screen pass (`source/Shaders.cpp`), the frame's numbers
(`source/Model.cpp`), the output alpha or clamp, index 0, the lights' defaults, or any
tolerance in `tools/smtest/main.cpp`. Read genlock's AGENTS.md (mixer section) before
touching `ProcessOpenGL`'s inputs. The design is `~/Projects/resolume/specs/SPEC-scrim.md`;
its "As built" section says where the code departs from it.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64` (iteration builds here are arm64)
- Build: `cmake --build build -j8`
- Install to Resolume: `cmake --install build` (into Arena's Extra Effects). Arena on this
  Mac opens Allan's current show composition and may be in use: only when it is not
  running, add two layers for the test, delete them, and quit with Quit, never Save & Quit
  (the .avc's mtime is the check). AGENTS.md has what Arena showed.
- Render offline: `./build/smtest --out /tmp/scrim.png` (the `stage` card as Dest, the
  `projection` card as Src, on the defaults, which clip on these cards)
- Inputs: `--input-a NAME` (Dest) and `--input-b NAME` (Src), each one of `stage stage-alpha
  projection projection-alpha quads black white clear grey`; `--src-size WxH`; `--size WxH`
- List parameters: `./build/smtest --list`
- Set anything by name: `./build/smtest --set "Front Light=0.25" --set "Draw Mesh=off"` (host
  0..1 values; a boolean also takes on/off/true/false; anything unparsable, or a name that
  doesn't exist, exits 2)
- A clip through it: `ffmpeg -nostdin -i scene.mov -f rawvideo -pix_fmt rgba - | ./build/smtest
  --pipe --size WxH --pipe-src projection.rgba | ffmpeg -f rawvideo -pix_fmt rgba -s WxH -i -
  out.mp4`. stdin is Dest, `--pipe-src` (a file or FIFO) is Src; without it, `--input-b` is
  held. The run ends with the shorter input; a partial last frame is dropped; a reader that
  hangs up ends it with exit 1 (SIGPIPE ignored). `--stats` prints each frame's p99 brightest
  channel on stderr, and pooled at the end.
- Cue sheets for `--pipe`: `--script cues`, `frame Name value` per line; standard and colour
  parameters ramp between keys, booleans step; a bad line exits 2.
- Render cost: `./build/smtest --bench` (720p and 1080p, at the defaults and at the biggest
  disc the controls allow; each frame timed alone, GL_TIME_ELAPSED and wall clock, medians.
  Never time frames queued back to back: on this GPU they measure nothing).

## Verify
- Everything: `TMPDIR=<a writable dir> OXBOW=/path/to/oxbow tools/verify.sh [BUILD_DIR]`
  (source greps, both shaders through `glslc`, a fresh universal build in `build-verify` with
  no warnings outside the SDK, every check on the GPU and again on Apple's software renderer
  at both rasters, the pipe, the bundle, `oxbow probe` and `selftest`, 42 mutants, the sweep,
  Arena's clips, the bench): 57 checks, 42 negative controls, at v0.1.1; 569 s in v0.1.0's full
  run on this Mac (M4 Max, load average 15–22). It ends with one line, `verify: all N checks passed (M negative controls; logs in
  …)`, or the failures.
- **Set `TMPDIR`** to a writable scratch directory in a sandboxed Claude session, or the
  heredocs hang.
- **Set `OXBOW`** to a built `oxbow`. There is no default, and verify **fails** without one.
  Build it out of tree: `cmake -S ~/Projects/resolume/oxbow -B <scratch>/oxbow-build &&
  cmake --build <scratch>/oxbow-build` (never inside ~/Projects). oxbow is an effect host and
  hands a mixer one input, so its `selftest` must be refused on frame 0.
- **The checks** (GL, each at 1280×720 and 320×180, each with negative controls): `--mixer`,
  `--closed`, `--unlit`, `--superpose`, `--spill`, `--moire`, `--alpha`, `--state`,
  `--mutation`; `--names` needs no GL. Since v0.1.1 also `--glstate` (a host's own GL state back
  after InitGL, a frame and DeInitGL), `--construct` (the first constructor under 1 ms, no log
  folder until the first InitGL; not run on the software renderer) and `--cost` (the spill's
  gather at most 11 × 11 texels from 320 to 16384 wide, and the coarse gather at 2560 and 3840
  still passing `--spill`'s size, brightness and blur checks; negative control
  `kFaultFineSpill`, 1<<17). ctest runs the same list (`construct`, `glstate` and `cost`
  added). `SMTEST_RENDERER=software` runs any of them on Apple's
  software renderer, which gives different floats (a few ULP) for a draw whose sizes it has not
  met, for a few hundred ms: `--state` compares within a derived 5.39e-5 there, 0 bits on the
  GPU (AGENTS.md, "The software renderer moves"). `SMTEST_STATE_WIDEN=N` runs `--state` at new
  sizes; `--settle-probe` shows the renderer moving.
- The checks can fail: `tools/mutate.sh` (42 one-character mutants, arm64, a 300 s perl alarm
  each; about a minute).
- No dead controls: `python3 tools/sweep.py` (`--bare` drops the contexts).
- Arena's clips: `python3 tools/clips.py alpha` and `python3 tools/clips.py defaults` (needs
  `/Applications/Resolume Arena/media`; about 30 s).

## Notes
- **Index 0 is Opacity** (since v0.1.1): Arena hides a mixer's first parameter from its panel
  and REST, and drives the parameter NAMED `Opacity` from the layer fader wherever it sits:
  here, the projector's level. Linear Light was index 0 until v0.1.0, stuck on. Arena keys
  parameters by name, so the reorder keeps saved compositions' values.
- All host parameters are 0..1 and mapped in `source/Controls.cpp`.
- **Premultiplied in, opaque out** (since v0.1.1; v0.1.0 read straight, `kFaultStraight` keeps
  that as a negative control). Linear Light on: a texel's light is decode(rgb / a) · a; off: rgb
  as it stands, never above a. A resized input is a bilinear of that light by hand, never the
  texture's filter.
- **The harness premultiplies on upload** (`MixRig::premultiplied`), as Arena does: its pictures
  and predictions are straight. `--pipe` premultiplies in float; an 8-bit premultiply moves
  the clips' defaults.
- **No state, no clock**: one pass into the host's framebuffer, and with a spill disc wider
  than 4 px a pass before it into a coarse copy of the projection's light (allocated on resize
  only, rewritten every frame); `SetTimeSupported(false)`.
- **Point an unused sampler at a bound unit**: `CoarseLight` sits on unit 0 until the coarse
  pass binds unit 2. Apple's GL logs "unloadable" for a sampler on an empty unit.
- **GL state**: `ScopedGLState` (`source/GLState.h`) puts back the host's program, textures on
  units 0–2, draw/read framebuffers, renderbuffer, pack/unpack state and blend equation, in
  ProcessOpenGL, InitGL and DeInitGL.
- **The constructor touches no disk**: `diag::init()` runs in the first InitGL; lines logged
  before it (SetHostInfo's) are held, at most 64.
- GLSL reserved words must not be identifiers; `verify.sh` greps for them. No `sin`/`atan`.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no host can
  instantiate the plugin.
- The macOS build must be universal. Check with `lipo`, never the build log.
- **macOS make compares whole-second mtimes**: mutate.sh deletes the touched objects and the
  binary before every build; never hand-mutate a source file in a shared build directory.
- `smtest`'s `fmt()` takes doubles only: never pass it a `%s` or `%d` format.
- **Generated, never edit here:** `source/StoatworksAbout.h`, `ATTRIBUTIONS.md` (and the
  README's attributions block), the issue forms and `.github/FUNDING.yml` come from
  stoatworks-backend's sync scripts (registered 2026-11-18). Edit them there and re-sync.
  The About block's User guide button makes 20 parameters; release.yml's wincheck expects 20.
- **The workflows.** The repo is public (`stoatworks-labs/scrim`, since 2026-11-18), which
  is what allows Actions. `ci.yml` builds on macOS and Windows on every push and pull
  request; `release.yml` (penumbra's, xenon's shape, with pepper's `tools/wincheck.ps1`)
  builds the universal bundle and the Windows DLL, loads the DLL as a host would, and on a
  `v*` tag publishes the zips, the dmg and the installer. A `workflow_dispatch` run builds
  without publishing. `scripts/release-lib.sh` is stoatworks-backend's
  `release/release-lib.sh`, verbatim.
- The fleet checkout is `~/Projects/resolume/scrim`; work on it in a worktree.

## Not done yet
- Loaded in Resolume Arena 7.29.0 (Mac) and 7.27.1 (Windows, llvmpipe) on test stills only (README Status): never with
  real clips through a show, never timed inside Resolume.
- v0.1.1 in Arena: loaded on the Mac (7.29) and its controls listed, Opacity hidden at index
  0, Linear Light writable over REST; not drawn there, so the premultiplied fix is unseen in
  Arena. v0.1.1 on Windows: loaded in Arena 7.27.1 on win-lab (software rendering, 2026-12-05): SW Scrim listed as a blend mode; 19 controls listed, starting Front Light, Pixel Fill, Linear Light, Opacity hidden; Linear Light take values, over REST.
- At layer Opacity 0 Arena shows the layers below instead of Scrim's picture.
- No OpenFX port. No Arena presets: the fleet's preset kit mounts effects and sources, and
  this is a mixer.
- Browser demo: `demo/` is <https://scrim-demo.stoatworks-labs.com>, redeployed by
  `deploy.yml` on a push to main (a route over a proxied AAAA 100:: record: `wrangler.toml`).
  After a shader edit run `python3 demo/tools/check_shaders.py --write`; after a change to
  Controls, Model or ProcessOpenGL change `demo/port.js` too (verify.sh fails until the
  hashes in check_shaders.py's PORTED_FROM are renewed; `--hashes` prints them). Crosscheck
  by hand: AGENTS.md, "Browser demo". Not re-run for v0.1.1 (the parameter order and the
  coarse pass, which falls back to the full grid without `EXT_color_buffer_float`).

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).

    ~/Library/Logs/scrim/scrim.YYYY-MM-DD.log
    %LOCALAPPDATA%\scrim\logs\scrim.YYYY-MM-DD.log

`SCRIM_LOG_DIR` overrides the folder, which the first InitGL makes (never the constructor). It
logs the first frame's sizes, each change of Opacity (up to 400 per instance: file I/O on the
GL thread, a candidate to drop), the spill's disc reaching its cap (once), a coarse buffer the
GL would not complete (once a size), and every guard that refused a frame.
