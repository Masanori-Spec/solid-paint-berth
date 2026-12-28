# SolidPaintBerth

[配布ZIPをダウンロード](./SolidPaintBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A small offline tool for turning **SVG Tiny 1.2 solidColor paint servers into static SVG 1.1 literal fill and stroke paints**, with exact, auditable reversal. No rendering library is required to convert. Python 3 standard library only.

## Why this exists

A shared flat-color paint definition can contain its own opacity. A shape can also set fill-opacity or stroke-opacity separately. On one ordinary authored example Inkscape 1.4 rendered the Tiny server black and did not incorporate its opacity. The independently authored SVG 1.1 counterpart showed the intended blue color with effective alpha 64 and 128; **608 pixels differed** on a 46×32 canvas. The observed reference RGB code 159 instead of 160 illustrates raster quantization. This is a compatibility observation of this version and example, not a claim about all SVG renderers.

The [W3C Tiny 1.2 Recommendation, §11.14.2](https://www.w3.org/TR/SVGTiny12/painting.html) specifies solid-color with a black default and solid-opacity with a default of 1, separately from the referencing paint's opacity. For a uniform literal sRGB paint, replacing the reference by its exact RGB code and multiplying those opacities preserves the ideal premultiplied contribution. The filled and stroked paths remain separate and in their original order.

This is different from ColorMixBerth (which resolves CSS color-mix calculations), ContextPaintBerth (per-use context paint), and gradient normalization. An [Inkscape SVG2 wiki discussion](https://wiki.inkscape.org/wiki/SVG2) proposed one-stop gradients for sharing palettes. This tool instead deliberately freezes *each* local reference into literal paint and provides a byte-exact undo receipt. It does not preserve linked editing in the candidate. No claim of being the only existing conversion method.

## Usage

~~~sh
python3 solid_paint_berth.py inspect examples/generated/020-source.svg
python3 solid_paint_berth.py convert examples/generated/020-source.svg out
python3 solid_paint_berth.py inspect out/candidate.svg
python3 solid_paint_berth.py restore out/candidate.svg out/receipt.json original.svg
cmp original.svg examples/generated/020-source.svg
~~~

convert requires a new directory. restore requires a new output path. No input is overwritten. HOLD exits 2. The candidate is an SVG 1.1 full-profile static document; the leading definitions are replaced by an empty defs. The receipt stores the original profile/version, original full defs text (including unused definitions), and exact changed paint/opacity lexemes, keyed by positions and source/candidate SHA-256. Restore re-validates and recomputes the supported conversion. **The receipt is not a redaction or confidentiality mechanism.** Anyone holding it has access to the removed definition text. Keep it with the source if reversibility matters.

Example:
~~~xml
<solidColor id="p" solid-color="#4060a0" solid-opacity="0.5"/>
<rect x="3" y="4" width="16" height="20" fill="url(#p)" fill-opacity="0.5"/>
~~~

The literal rectangle retains its geometry and paint order; its fill becomes #4060a0, fill-opacity 0.25. A different stroke referencing p can receive a different effective opacity.

## Deliberately narrow profile

- One ASCII SVG root with the SVG namespace, explicit version="1.2", baseProfile="tiny", integer width/height 1–512, and absent or identity viewBox. No other root attributes.
- A leading, plain defs containing 1–64 self-closing solidColor elements. Unique ASCII IDs of at most 64 characters: one document-wide style of id or xml:id for the definitions. In the xml:id case no shape id is permitted. A color is exactly six hex digits or omitted (black); an opacity is an explicit decimal in [0,1] or omitted (1).
- 1–512 direct, self-closing rect/circle/ellipse/line elements, finite bounded unitless geometry, explicit fill. Stroke is optional; painted stroke requires positive explicit width. Plain hex RGB6 and none paints are retained. Supported line cap/join styles are retained. Every URL must be a plain same-document url(#id) referencing a validated solidColor. At least one reference is required.
- Exact decimal multiplication with at most 12 decimal places in the resulting opacity. No silent rounding or clamping; values outside the declared range or exact representation are HOLD. The original server color code is retained in each literal. Both XML quote styles and lexical attribute ordering are allowed.
- No style/class/CSS, inheritance, currentColor, arbitrary paint values, fallback paint URLs, external resources, scripts, animation, entities, comments, text, group effects, transforms, viewport-fill, nonidentity views, other paint servers, duplicate/conflicting IDs, unknown attrs/children, or document structure. This is not a general SVG Tiny or SVG 1.1 converter. The narrow static profile is not a security sanitizer for arbitrary files. Only self-authored synthetic examples are provided.
- Bounded 500,000-byte input, 1,500,000-byte receipt. No arbitrary document loading, network access, dependency installation or embedded media. No music/audio.

## Verification and limitations

tests/oracle.py independently authors varied documents and literal references and checks semantic equality using XML parsing, decimal arithmetic and rational compositing rather than the production lexical parser. It checks the receipt's untouched spans independently, exact original restoration, and refusal cases. The absolute RGB codes and scalar alpha agree mathematically, including offscreen/transparent or partial coverage; raster engines are free to quantize coverage and premultiplied RGB.

- 1,600 synthetic documents, 9,575 shapes; 7,113 definitions, 12,256 references (5,327 fills, 6,929 strokes), 3,404 shapes with both roles; 2,864 shared definitions and 2,269 unused definitions; 1,742 xml:id definitions. All 256 RGB8 code values covered.
- 3,020 opacity insertions, 5,942 multiplications changing an existing value, 1,389 effective-zero, 1,204 opaque, 9,663 partial references, 44,637 exact sample source-over checks against arbitrary coverage and background.
- 26,018 patches; 1,369,156 unchanged bytes independently matched; 2,110,420 restored bytes exact; 40 static input HOLD and 12 receipt HOLD. HOLD inputs are not given to renderers.
- Normal candidate/reference suites: Qt 5.15.15 and Inkscape 1.4 each matched all 64 pairs, 609,990 RGBA pixels, plus 16 analytically opaque interior centers per renderer. Nontransparent pixel counts were 247,828 and 248,388 respectively; engines are not assumed mutually identical. See docs/qt.json and docs/inkscape.json for exact results. They do not assert Qt and Inkscape raster arrays are identical to one another or to an unsupported source. The one-time source preflight is preserved in examples/preflight and not replayed.
- No representative hardware, real user files, general SVG Tiny viewer, dynamic editing, color-managed environment, print/physical dimensions, or universal render parity validated. Exact ideal geometry and uniform paint equivalence does not imply pixel-identical rendering by an old implementation of solidColor.

~~~sh
sh tests/verify_release.sh ../solid-paint-replay
~~~

Replay requires Python 3, Pillow, system Python PyQt5/QtSvg and Inkscape, installed independently. Default Linux launcher paths are used; adjust paths locally if necessary. The conversion CLI itself needs none of those renderers. The script generates a separate directory, replays the successful normal cases, compares all generated fixture bytes and engine JSON, and exercises refusal/no-clobber/restore. The preflight source is not re-fed. No paid service is used.

See source notes（配布ZIP内: docs/sources.md）, Japanese README（配布ZIP内: README.ja.md） and MIT LICENSE. All examples are original synthetic shapes. Portions of the lexical parser, inverse receipt, and render harness derive from ColorMixBerth under MIT; its notice is retained.
