---
name: xxd-panel-433
description: "XXD Panel 433｜Relief-Line Stamp: keeps the photograph and turns its subject into a geometric emblem in a square stamp on a warm grey-white ground. One colour is cut in bold relief lines and sits on masses stippled in the other, with dry-brush gaps. The hues follow the photo, a complementary pair in a bright mid-high key, nostalgic, bright and dignified. The stamp sits centred and slightly high, with even margins, and image plus lettering roughly matches the empty ground. Arc lettering and the name at the foot share that knife. Below, a short heavy title at the left, a small place at the right, and museum-label lines. The title names an object or place, English only alongside, any language, simplified Chinese when used, no musings. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-433 or asks for a relief-line stamp or stippled souvenir emblem from a photo."
---

# XXD Panel 433

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

Above, the photograph stays as it was taken, with no added words. Below, the subject and its large masses become a geometric emblem inside a square travel-souvenir stamp on a warm pale grey-white ground, centred slightly high on the axis. Bold relief-cut lines in one colour cut the subject and sit on masses stippled in the other, with dot gradients and the dry-brush gaps of a pressed stamp. The two hues change with the photograph and lock as one complementary pair in strong contrast, in a bright mid-high key, nostalgic, bright and dignified. Image and lettering together roughly equal the empty ground; margins stay even, and nothing touches an edge. Small letters along the arc and the name at the stamp's foot are cut with the same knife as the picture. Under the stamp a left-aligned caption holds the weight: a short heavy title on the left, a small place name on the right, and two lines of museum-label notes. The title names a specific object or place in the photograph, not a reflection. Text may be in any language; Chinese, when used, is in simplified characters, and English sits alongside only as an accompaniment. Reject a photographic lower half, a third colour, a non-complementary pair, a dark low-key ground, flat colour without stipple, stipple without relief lines, a smooth stamp with no dry-brush gaps, an off-axis or low stamp, decoration in the empty ground, anything touching an edge, a sentimental title, traditional Chinese characters, and lettering cut apart from the image.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-433/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-433-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
