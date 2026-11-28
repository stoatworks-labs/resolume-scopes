# Scopes user guide

Scopes is a waveform, vectorscope, histogram and picture assist, all in one FFGL effect for
Resolume Arena and Avenue. Drop it on a layer and it measures whatever's arriving at that point
in the chain, either replacing the picture or sitting over it.

![An RGB parade overlaid on a clip](hero.png)

| Scope | Modes |
|---|---|
| **Waveform** | Luma · RGB parade · Y Cb Cr parade |
| **Vectorscope** | 75% / 100% targets, 1× to 8× zoom, skin-tone line |
| **Histogram** | RGB · Luma · RGB + Luma, 256 bins |
| **Picture Assist** | False colour · Zebra · Focus peaking |

> **Before you rely on this:** every scope reports the right number against 75% and 100% colour
> bars, in BT.601, BT.709 and BT.2020. The waveform trace lands on each bar's luma to within
> **0.08 IRE** (which is the readback's row quantisation rather than the maths), the vectorscope
> trace lands within **1.2 px** of each derived target box, and the histogram spikes in the right
> bin for all seven bars and nowhere else. All 19 parameters measurably affect the output.
>
> **It runs in Resolume Arena.** On macOS, v1.0.7 has run in Arena 7.29: its presets were checked
> there, and Arena's input was measured to be **premultiplied**, as the plugin assumes. The
> shipped Windows build is checked in a real Arena 7.27.1 at every release, and v1.0.7 passed it:
> every control it could measure moved the picture, and the presets recall exactly. That check runs
> on software rendering, so it says nothing about an NVIDIA or AMD driver. A reading off real
> footage hasn't been compared with a hardware scope.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Read this before you trust a reading

**A scope in Resolume never sees a video signal.** It sees whatever RGB the engine has in the
texture by the time the effect runs, and by then three decisions have already been made and
thrown away:

- which matrix took the clip from Y'CbCr to RGB (BT.601, BT.709, BT.2020),
- whether studio-range levels (16–235) were expanded to full range,
- whether the colour has been multiplied by its alpha.

None of them is recorded in the pixels, and every one of them changes the reading:

| Mistake | What you see |
| --- | --- |
| A BT.709 clip read as BT.601 | Every vectorscope target about **5.7° off its box** |
| Studio levels not expanded | Reference white at **92 IRE** |
| A clip at 50% layer opacity | Reads a stop down |

Each of those looks like a mildly misadjusted picture rather than a measurement error, which is
what makes it dangerous.

So **Matrix**, **Range** and **Unpremultiply** are parameters, and this plugin doesn't guess at any
of them. A scope that picks an interpretation without telling you will be confidently wrong about
half the time, and I'd rather it asked. **Set them to match your source.**

The defaults are BT.709, full range, unpremultiply on, which is what a modern composition on a
modern machine usually is. They're still defaults, though, not detection. The last one has been
measured: Arena 7.29 hands an effect premultiplied colour, so leave **Unpremultiply** on unless
something upstream has already divided it out.

---

## Installing

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

The macOS builds are signed and notarised. Drop the effect on the layer you want to measure.
**Where** in the chain you put it is the measurement, since it reads what arrives at that point.

---

## The four scopes

| | |
|---|---|
| ![Y Cb Cr parade](waveform.png) | ![Vectorscope](vectorscope.png) |
| **Y Cb Cr parade** — luma, then the two colour differences centred on chroma zero | **Vectorscope** — target boxes and the skin-tone line, both derived from the selected matrix |
| ![Histogram](histogram.png) | ![False colour](assist.png) |
| **Histogram** — RGB and luma together; overlaps add, so white means all four agree | **False colour** — the exposure scale, from crushed blue through to clipping |

The graticule is built from the same colorimetry module the shader plots with, so **the targets
move when you change Matrix**. That's the useful bit: put colour bars up, pick the
vectorscope and switch Matrix, and the targets and trace move together, and a mismatch looks
plausible rather than obviously wrong.

---

## The controls

**Scope:** which scope, its mode, trace **Intensity**, vectorscope **Zoom**, and **Quality** (how
many source pixels get measured).

**Intensity is a density control, not a brightness.** The trace is drawn additively, so it says how
much one sample contributes, and so how many coincident samples it takes to saturate. It's
normalised against the sample count, so **changing Quality changes the resolution of the
measurement without changing how bright the trace looks**.

**Layout:** *Scope Only* replaces the picture; *Overlay* draws the scope over it at a **Size**,
**X**, **Y** and **Scope Opacity** you choose. **Picture Assist ignores all of these**: it's the
picture with a different shader on it, not a rectangle on top of one.

**Scope Opacity** was called **Opacity** until v1.0.7. Arena puts an **Opacity** of its own at the
top of every effect, which mixes the effect with the picture it was given, and Arena's REST API only
reaches that one, so the scope's own couldn't be set through it. A
composition saved with the old name opens with Scope Opacity at its default, 85%.

**Graticule:** brightness, 75%/100% **Bars** targets, and the scope's **Background**. At
Background 0 the scope has no backdrop and composites over whatever is on the layers below.

**Signal:** Matrix, Range, Unpremultiply. See above.

**Assist:** one **Assist Level**, which means the zebra threshold in IRE when Zebra is showing and
the gradient threshold when Focus Peaking is. Zebra stripes are black, so they show on the clipped
white they're there to mark.

**Quality** sets how many pixels are measured: *Fast* one in 16, *Good* one in 4 (the default),
*Full* every one, up to a 1080p's worth. At Full, a waveform or vectorscope of a flat
picture is expensive, because every sample lands on the same few pixels: on an M4 Max a 1080p RGB
parade of colour bars costs 34 ms a frame at Full and 6.5 ms at Good. A real picture costs less.

---

## Presets

Resolume's own preset menu, the dropdown at the top of the effect's panel, has one preset for
each thing Scopes shows:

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

They change what's measured and leave how it's read alone. None of them touches **Matrix**,
**Range**, **Unpremultiply**, **Quality**, the layout (**Layout**, **Size**, **X**, **Y**,
**Scope Opacity**), **Graticule**, **Bars** or **Background**, so set your matrix and your corner once
and the presets switch the scope inside it.

There's nothing to install. The first time Arena or Avenue loads the plugin, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Scopes/` before Resolume reads that folder, so
they're there on the first launch. The plugin only replaces a preset it wrote and you haven't
changed: edit one and yours stays, delete one and it stays gone. Delete the whole folder to get
them all back. Set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## If it looks wrong

**Every vectorscope target sits just off its box.** Wrong **Matrix**. About 5.7° is the BT.709
against BT.601 signature.

**Reference white reads 92 IRE.** Studio-range levels that were never expanded. Set **Range**.

**Everything reads a stop down.** Layer opacity below 100%, or **Unpremultiply** set wrongly for
this source.

**The trace is a solid block.** Intensity is high for the number of coincident samples. Wind it
down; it's a density.

**The frame rate drops with a waveform or vectorscope up.** Quality is on Full over a flat
picture. Go back to Good.

**No presets in Resolume's menu.** The plugin writes them the first time Resolume loads it, so
restart Resolume once after installing. If they're still missing, check that
`STOATWORKS_ARENA_PRESETS` isn't set to `off`.

**The effect does nothing at all.** That's what a shader that wouldn't compile looks like from
the operator's side, with no message anywhere. The log names the stage, and records the GL vendor,
renderer and version next to it:

```
~/Library/Logs/resolume-scopes/
```
