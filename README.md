# Scopes

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The measurement is
> verified numerically by an offline harness that drives the real plugin class in
> a headless GL context: the trace is checked against 75% and 100% colour bars in
> all three matrices, and the GLSL is measured against an independent C++
> implementation (see [Status](#status)). v1.0.7 has run in Resolume Arena 7.29
> on macOS, where its presets were checked and Arena's input was measured to be
> premultiplied, as the plugin assumes; and its shipped Windows build has run in
> Arena 7.27.1 on a Windows VM with software rendering, where it passed the
> plugin-bench gate and its presets recall exactly too. Check it in your own rig
> before you trust it in a show.

Waveform, vectorscope, histogram and picture assist as a single FFGL effect for
Resolume Arena and Avenue. Drop it on a layer and it measures whatever's
arriving at that point in the chain, either replacing the picture or sitting
over it.

**Video:** [What it does, in 49 seconds](https://www.youtube.com/watch?v=5fIK9vonhas)

The [project page](https://stoatworks-labs.com/software/resolume-scopes/) has the downloads, the [user guide](https://stoatworks-labs.com/software/resolume-scopes/guide/) and the video.

![An RGB parade overlaid on a clip](docs/hero.png)

<sub>One frame of Resolume's own bundled demo media with an RGB parade overlaid,
rendered by `sctest`, the offline harness, rather than captured from Resolume.</sub>

| Scope | Modes |
|---|---|
| **Waveform** | Luma · RGB parade · Y Cb Cr parade |
| **Vectorscope** | 75% / 100% targets, 1× to 8× zoom, skin-tone line |
| **Histogram** | RGB · Luma · RGB + Luma, 256 bins |
| **Picture Assist** | False colour · Zebra · Focus peaking |

| | |
|---|---|
| ![Y Cb Cr parade](docs/waveform.png) | ![Vectorscope](docs/vectorscope.png) |
| Y Cb Cr parade — luma, then the two colour differences centred on chroma zero | Vectorscope — target boxes and the skin-tone line, both derived from the selected matrix |
| ![Histogram](docs/histogram.png) | ![False colour](docs/assist.png) |
| Histogram — RGB and luma together; overlaps add, so white means all four agree | False colour — the exposure scale, from crushed blue through to clipping |

Every image above is one frame of Resolume's own bundled demo media pushed
through the shipped shaders by the offline harness. Regenerate them with
`tools/screenshots.sh`.

## The thing to know before you trust a reading

**A scope in Resolume never sees a video signal.** It sees whatever RGB the
engine has in the texture by the time the effect runs, and by then three
decisions have already been made and thrown away:

- which matrix took the clip from Y'CbCr to RGB (BT.601, BT.709, BT.2020),
- whether studio-range levels (16–235) were expanded to full range,
- whether the colour has been multiplied by its alpha.

None of them is recorded in the pixels, and every one of them changes the
reading. A BT.709 clip read as BT.601 throws every vectorscope target about
**5.7° off its box**. Unexpanded studio levels put reference white at **92 IRE**.
A clip at 50% layer opacity reads a stop down. Each of those looks like a mildly
misadjusted picture rather than a measurement error, which is what makes
it dangerous.

So **Matrix**, **Range** and **Unpremultiply** are parameters, and this plugin
doesn't guess at any of them. A scope that picks an interpretation without telling
you will be confidently wrong about half the time, and I'd rather it asked. Set them
to match your source.

The defaults are BT.709, full range, unpremultiply on, which is what a modern
composition on a modern machine usually is. They're still defaults, though, not
detection. The last one has been measured: Arena 7.29 hands an effect
premultiplied colour (see [Status](#status)).

## Try it in your browser

**<https://resolume-scopes-demo.stoatworks-labs.com>**

It isn't the plugin: it's the GLSL from `source/Shaders.cpp`, copied across unedited and run
in WebGL2 over clips generated in the page, with the parameters this plugin's
constructor declares and the conversions its own code applies. There's nothing to install,
and nothing you load leaves your machine.

Put the colour bars up, pick the vectorscope and change Matrix: the target boxes and the trace
move **together**, because the graticule is built from the same `Colorimetry` module the shader
plots with. Then pick the wrong one on purpose and see how plausible a mismatch looks.

It's a port, so it isn't evidence about the plugin: a browser isn't Resolume,
GLSL ES 3.00 isn't desktop GL 4.1 core, and nothing on that page measures
anything. The page says all that itself, in a disclosure at the foot. The
numbers worth trusting are in [Status](#status) and come from the offline
harness in this repository.

<!-- downloads:start -->

## Download

**[v1.0.7](https://github.com/stoatworks-labs/resolume-scopes/releases/tag/v1.0.7)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`resolume-scopes-1.0.7-macos-universal.dmg`](https://github.com/stoatworks-labs/resolume-scopes/releases/download/v1.0.7/resolume-scopes-1.0.7-macos-universal.dmg) | 266 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`resolume-scopes-macos-universal.zip`](https://github.com/stoatworks-labs/resolume-scopes/releases/latest/download/resolume-scopes-macos-universal.zip) | 222 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`resolume-scopes-1.0.7-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/resolume-scopes/releases/download/v1.0.7/resolume-scopes-1.0.7-windows-x86_64-setup.exe) | 268 KB |
| x64 · .zip archive | [`resolume-scopes-windows-x86_64.zip`](https://github.com/stoatworks-labs/resolume-scopes/releases/latest/download/resolume-scopes-windows-x86_64.zip) | 143 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/resolume-scopes/releases](https://github.com/stoatworks-labs/resolume-scopes/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Building

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
```

Add `-DCMAKE_OSX_ARCHITECTURES=arm64` for a much faster single-arch dev build.
Install into Resolume's plugin folder with:

```bash
cmake --install build
```

## Controls

**Scope:** which scope, plus the mode selector for each, trace **Intensity**,
vectorscope **Zoom**, and **Quality** (how many source pixels get measured).

**Layout:** *Scope Only* replaces the picture; *Overlay* draws the scope over
it at a **Size**, **X**, **Y** and **Scope Opacity** you choose. Picture Assist
ignores all of these: it's the picture with a different shader on it, not a
rectangle on top of one.

**Scope Opacity** was called **Opacity** until v1.0.7. Arena puts an
**Opacity** of its own at the top of every effect, which mixes the effect with
the picture it was given, and Arena's REST API reaches only that one, so the
scope's own opacity couldn't be set through it. A composition saved with the old
name opens with Scope Opacity at its default, 85%.

**Graticule:** brightness, 75%/100% **Bars** targets, and the scope's
**Background**. At Background 0 the scope has no backdrop and composites over
whatever is on the layers below.

**Signal:** Matrix, Range, Unpremultiply. See above.

**Assist:** one **Assist Level** that means the zebra threshold in IRE when
Zebra is showing and the gradient threshold when Focus Peaking is. Zebra
stripes are black, so they show on the clipped white they're there to mark.

Intensity is a *density* control, not a brightness. The trace is drawn
additively, so it says how much one sample contributes, and so how many
coincident samples it takes to saturate. It's normalised against the sample
count, so changing Quality changes the resolution of the measurement without
changing how bright the trace looks.

## Presets

Resolume's own preset menu (the dropdown at the top of the effect's panel) has
one preset for each thing Scopes shows:

| Preset | What it is |
|---|---|
| **Luma Waveform** | The waveform in luma: the defaults, named |
| **RGB Parade** | The waveform as R, G and B side by side |
| **Y Cb Cr Parade** | Luma, then the two colour differences centred on chroma zero |
| **Vectorscope** | 1× zoom |
| **Vectorscope 2x** | 2× zoom, for low-saturation pictures and skin tones |
| **RGB Histogram** | R, G and B |
| **Luma Histogram** | Luma alone |
| **False Colour** | The exposure scale over the picture |
| **Zebra 95 IRE** | Stripes on anything at 95 IRE or more: near clipping |
| **Zebra 70 IRE** | Stripes on anything at 70 IRE or more: the skin-tone check |
| **Focus Peaking** | Sharp edges outlined |

They change what's measured and leave how it's read alone: none of them
touches **Matrix**, **Range**, **Unpremultiply**, **Quality**, the layout
(**Layout**, **Size**, **X**, **Y**, **Scope Opacity**), **Graticule**, **Bars** or
**Background**. So pick a matrix and a corner once, and the presets switch the
scope inside it.

There is nothing to install. The first time Arena or Avenue loads the plugin it
writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Scopes/`,
before Resolume reads that folder, so they're there on the first launch.
They're ordinary Resolume presets: the plugin only ever replaces one it wrote
and you haven't changed, so an edited preset keeps your edit and a deleted one
stays deleted. Delete the folder to get them back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop the plugin writing anything.

The preset XML is committed under `presets/arena/` and compiled into the
plugin. Its source is `presets/arena.json`, built by the fleet's
`resolume-presets` kit.

## Performance

Milliseconds a frame on one M4 Max, from `sctest --bench`: an effect on a
composition the size of its source, at the default layout (an overlay at Size
0.45). Each cell is *bars / gradient*: colour bars are the worst case, where
every sample of a bar lands on one spot, and a smooth gradient spreads them
out. Real footage falls between.

| | 1080p Good (default) | 1080p Full | 4K Full |
|---|---|---|---|
| Waveform, luma | 1.3 / 0.2 | 7.2 / 1.3 | 3.2 / 0.6 |
| RGB parade | 6.5 / 2.1 | 34 / 12 | 18 / 8.3 |
| Vectorscope | 6.9 / 0.6 | 24 / 3.0 | 25 / 2.0 |
| Histogram, RGB | 0.5 / 0.3 | 1.7 / 1.1 | 1.9 / 1.2 |
| Picture Assist | 0.01 | 0.01 | 0.03 |

Full quality measures every pixel up to a 1080p's worth, and above that it
skips evenly, so 4K Full measures as many samples as 1080p Full. A waveform or
vectorscope is drawn by adding every sample into the picture, and a GPU adds the
samples that land on one pixel one after another, so a flat field at Full is the
expensive case: 34 ms for a 1080p parade is two frames at 60 fps. Good, the
default, measures a quarter of the pixels.

Until v1.0.7 the histogram was the expensive one: every sample landed in one of
256 bins, so a frame of colour bars took **229 ms** at 1080p Full and 57 ms at
Good. It now counts across 256 rows and adds them up afterwards (1.7 ms and
0.5 ms), and `sctest --bins` checks that every bin still holds exactly the
count a CPU makes of the same samples.

## Status

**Verified**, by `tools/verify.sh` on one M4 Max:

- Every scope reports the right number against 75% and 100% colour bars, in
  BT.601, BT.709 and BT.2020. The waveform trace lands on each bar's luma to
  within **0.08 IRE** (which is the readback's row quantisation, not the maths);
  the vectorscope trace lands within **1.2 px** of each derived target box; the
  histogram spikes in the right bin for all seven bars and nowhere else.
- The GLSL's false-colour banding agrees with the C++ `falseColourBandFor()` on
  every column of a neutral ramp, in all three matrices and both ranges.
- All 19 parameters measurably affect the output. That's the check that catches a
  uniform name that doesn't match between the C++ and the GLSL, which otherwise
  fails silently.
- Every histogram bin, in all four channels, holds exactly the count a CPU makes
  of the same samples, at 896×504 to 4K and Fast to Full (`sctest --bins`). Its
  negative, a build that sums half the rows, fails.
- A zebra set halfway between the white bar and the yellow stripes the white
  bar where it can be seen, and leaves the yellow alone. White stripes, as
  v1.0.6 drew them, fail it.
- The macOS bundle is universal (arm64 + x86_64) and exports `plugMain`.

**In Resolume Arena 7.29 on macOS** (an M4 Max, driven by its REST API), v1.0.7
loads, all eleven presets are listed in Resolume's own menu and recall exactly,
and the input was measured: a white picture at 50% alpha, through Scopes'
histogram, reads 50 IRE with Unpremultiply off and 100 IRE with it on. So Arena
hands an effect premultiplied colour, and Unpremultiply's default (on) is right.

Separately, the shipped Windows build is loaded into Resolume Arena 7.27.1 at
every release: at v1.0.7, on a Windows VM with software rendering, 9 checks
passed, none failed, and 1 was skipped (Unpremultiply, which can't change a pixel of
the gate's opaque test picture). All 19 controls it could measure moved the picture,
six of them with the scope they belong to selected first. The eleven presets recall
exactly there too.

The expected readings are derived from `source/Colorimetry.cpp`, which is also
where the shaders' uniforms and the graticule come from, so the trace has to
land in the box, and if it doesn't, something between the parameter and the
pixel is wrong.

**Not verified:**

- **Real footage in Resolume.** The Arena checks used a still test picture.
  Whether a reading off a real clip matches a hardware scope fed the same clip
  hasn't been tried.
- **A real Windows graphics driver.** The Windows check runs on software
  rendering, so it says nothing about an NVIDIA or AMD card, and the
  performance figures above are from one Mac.
- **How the parameter groups land in Resolume's inspector** hasn't been looked
  at by eye.

## Diagnostics

`source/Diag.cpp` writes a log to `~/Library/Logs/resolume-scopes/` (macOS). It's
there for the one failure that actually happens: a shader that won't
compile, which from the operator's side looks like "the effect does nothing"
with no message anywhere. It names the stage and logs the GL vendor, renderer
and version next to it.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT. See [LICENSE](LICENSE).
