# FallbackSpanBerth 1.0

[配布ZIPをダウンロード](./FallbackSpanBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Context-stable font fallback planning for short, single-script UI text.**

A codepoint's presence in a font does not prove that splitting text there preserves its rendering. A fallback may split an fi ligature, lose a pair adjustment, alter a joining form or silently ignore an unsupported variation selector. FallbackSpanBerth plans explicit contiguous font spans using actual HarfBuzz shaping and ICU extended grapheme boundaries, rather than only nominal cmap coverage. Suitable for bounded game/localization UI labels and handoff to a renderer that accepts explicit font runs.

## Try it

Python 3.10+ standard library, installed native HarfBuzz and ICU C shared libraries. Tested Linux (HarfBuzz 10.2.0, ICU 76.1); other OS/library setups are unverified. No network, paid service, API key or system-font search at runtime. Provide only trusted local, static TrueType files.

    python fallback_span.py examples/ligature/plan.json my-result

New output folder: report.json and runs.json. On hold (exit 2), report.json only. Input text and fonts are not modified. All bundled fonts are original synthetic geometric glyphs, not real typography, commercial fonts or registered variation collections. Examples include Latin ligature/kerning, combining marks, canonical composition, synthetic UVS, Arabic joining features, a ZWJ ligature, protected span, RTL runs and explicit feature toggles. Planned and nominal-mask PNGs are native RAQM render evidence.

## Plan format

Copy an example plan beside the font files and modify it. SHA-256 values bind the exact fonts; use a local checksum utility or Python:

    python -c "import hashlib; print(hashlib.sha256(open('my-font.ttf','rb').read()).hexdigest())"

Example (replace hashes):

    {
      "text": "AfiC",
      "direction": "ltr",
      "script": "Latn",
      "language": "en",
      "features": {"liga": 1, "kern": 1},
      "fonts": [
        {"file": "primary.ttf", "sha256": "...", "penalty": 0},
        {"file": "fallback.ttf", "sha256": "...", "penalty": 2}
      ],
      "protected": [],
      "single_glyph": []
    }

- direction: ltr or rtl; script is an explicit ISO 15924 short code, e.g. Latn/Arab/Hani/Zyyy; language is passed to HarfBuzz.
- features: explicit whole-string OpenType feature tags and values (integer 0..65535). Omitted features use shaper defaults. Disable liga or kern with value 0.
- fonts: 1..8 unique sibling .ttf files ordered as specified, with nonnegative integer penalties 0..1000. Lower means preferred.
- protected: [start,end] pairs of Unicode scalar indexes (zero-based, half-open) that must stay within one run. Must align to ICU extended grapheme boundaries, not UTF-8 byte positions. Example for fi in AfiC: [1,3].
- single_glyph: similarly aligned spans required to shape into exactly one nonzero glyph with that span's cluster boundaries, not split. Use when an icon/ligature or ZWJ glyph must be indivisible. No guarantee that a glyph is aesthetically appropriate or visible; it is a structural policy.

Output runs are in logical text order. visual_run_starts_cp orders horizontal runs for this uniform-direction profile. Each run has font index/file, scalar span, units per em, exact glyph IDs and design-unit x/y advances and offsets, with global scalar and UTF-8 cluster positions. Use selected fonts and matching features/script/language; do not reassign by ordinary fallback. For Godot, the included tests/godot_verify.gd shows loading FontFile resources and appending each selected font span to TextServer with system fallback disabled. No Godot project is modified by the tool.

## Decision rule

ICU character breaks establish permissible run boundaries (root locale). Each supplied font shapes the complete string using the same explicit direction/script/language/features. For a proposed run:

1. Start/end must be ICU boundaries and HarfBuzz full-text cluster boundaries, and may not split protected spans.
2. The corresponding full-text glyph interval must contain only nonzero glyph IDs. For every variation selector, explicit HarfBuzz variation-glyph mapping of its base is required; a shaper's silent omission of an unsupported selector is insufficient.
3. A requested single-glyph span must have the specified start/end cluster boundaries and exactly one resulting glyph.
4. Shape the run in isolation (BOT/EOT, monotone grapheme clusters), align cluster offsets to the full string, and require exact equality of glyph IDs, clusters and all four position components to the full-font slice.

Optimize over the finite set of valid contiguous spans: minimize total penalty × assigned ICU-grapheme count, then number of runs, then lexicographic per-grapheme font index sequence. Adjacent runs using the same font cannot be artificially split. Full-string font reference can have missing glyphs elsewhere; the selected run cannot. The output includes a nominal-only diagnostic baseline (choose the lowest-penalty font covering each grapheme's ordinary codepoints, ignoring VS/ZWJ; coalesce adjacent selections). This baseline is distinct from Godot's actual fallback test below.

## Limits

- One horizontal script/direction at a time, 1..128 Unicode scalars and ≤48 ICU graphemes. No bidi controls, mixed-direction or mixed-primary-script input, line/paragraph layout, RTL digit sequences, private-use/control/unassigned characters, warping or editing. Common/Inherited codepoints accepted where compatible. Script-extension, locale-specific, multi-script, full bidi layout and newest Unicode scalars outside the local Python UCD are deliberately conservative holds. For mixed text, segment into verified script/direction runs yourself; cross-run behavior remains your renderer's responsibility.
- Local single-face static monochrome OpenType glyf TTF only, ≤32 MiB per font, hash checked; no TTC/OTF-CFF, color, variable, Graphite/AAT or external fonts. No font installation or alteration. Trusted inputs only; not a sanitizer.
- Context-stable is a precise test for this exact string and font's specific shaping under the installed libraries. This does not ensure the desired font's typographic quality, semantic correctness, language coverage, actual cross-font kerning/ligatures, equal x-height, baseline alignment, word wrapping or that all viewers implement the same shaping. Cross-font ligatures and joining cannot be presumed. Use protected/single-glyph spans to preserve intended units; ZWJ is not automatically required to form one glyph unless specified.
- No arbitrary mixed-direction layout, vertical text, font subsetting, machine translation or font licensing advice. Renderer versions, fonts and size/hinting differ; verify intended output at actual text size. User text is stored in report, so keep sensitive text local.

## Verification

Optional test dependencies: fontTools 4.61.1, NumPy 2.3.5, Pillow 13.0.0 with RAQM, and installed Godot 4.8. Native libraries are also required. Use fresh output folders.

    python -m pip install -r requirements-test.txt
    python -B tests/test_oracle.py --output oracle-check
    python -B tests/test_native.py --output native-check

- 12 named synthetic shaping examples, 18 runs, 26 glyphs; expected ligature, kerning, mark, composition, UVS, joining, ZWJ and feature-off results. Nominal-only diagnostic is unsafe/unavailable in eight.
- 96 separate actual synthetic font sets: independent manual Latin GSUB/GPOS model and exhaustive assignment oracle. All 1,899 valid spans and optimal runs matched across 61,362 enumerated assignments, 83 solved / 13 held, 378 glyphs matched. 5,030 assignments feasible. In 23 cases the nominal-only diagnostic was unsafe/unavailable. 17 malformed/unsupported/unsatisfiable cases held separately.
- 1,600 additional abstract DP problems compared with 1,226,123 exhaustive assignments, including 388 no-solution cases; all optimality decisions matched.
- Godot 4.8 stable, actual TextServerAdvanced and 23 saved/reopened FontFile resources: all 12 planned runs sets (26 glyphs; 18 isolated runs also tested) exactly matched selected font, glyph ID, cluster start/end, advance and offset at font size = 1000 UPEM for these fixtures. System fallback disabled. The ordinary same priority-list Godot fallback differs in seven examples (e.g., splits fi into two glyphs); five match. Difference is against the explicit requested result, not a general claim Godot fallback is defective.
- Pillow RAQM 0.11.0 (HarfBuzz 14.5.0, FreeType 2.14.3): each planned run width at 80 px differs from design prediction by at most 0.014375 px. Nominal control rendered in 11 cases; seven masks differ, 6,893 total differing grayscale pixels, four identical; one composition case has no complete nominal-only assignment. This demonstrates actual shaping/raster effects on synthetic glyphs, not visual quality.
- verification/ contains machine-readable results; examples/ contains original fonts, plans, reports, native JSON and metadata-free masks. Actual Godot resources are ephemeral test artifacts; no audio or media playback.

## Primary references / distinction

- [Unicode Standard UAX #29, grapheme boundaries](https://www.unicode.org/reports/tr29/)
- [ICU boundary analysis](https://unicode-org.github.io/icu/userguide/boundaryanalysis/)
- [HarfBuzz clusters](https://harfbuzz.github.io/clusters.html), [font variation glyph API](https://harfbuzz.github.io/harfbuzz-hb-font.html), [buffer API](https://harfbuzz.github.io/harfbuzz-hb-buffer.html)
- [Godot fonts and fallback](https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html), [TextServer](https://docs.godotengine.org/en/4.6/classes/class_textserver.html)

Grapheme segmentation, shaping and runtime fallback already exist. The bounded practical difference is a reviewable explicit-font partition with exact context slice tests, requested glyph constraints and finite minimum-penalty optimization. No novelty, patent or market-demand claim.

MIT covers code and original synthetic fixtures. See README.ja.md.
