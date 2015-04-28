# Fonts and Text

The SWF file format specification supports a variety of text-drawing primitives.
In SWF 6 or later files, all text is represented using Unicode encodings,
eliminating dependencies on playback locale for text and strings.
As of version 10, the Flash Player also supports right-to-left scripts and support for Hebrew,
Arabic, Thai, and other complex scripts.

## Glyph text and device text

The SWF file format supports two kinds of text: glyph text and device text.

Glyph text works by embedding character shapes in the SWF file,
while device text uses the text rendering capabilities of the playback platform.

Glyph text looks identical on all playback platforms.
It can be drawn with either the standard anti-aliasing used by all shapes on a Flash Player Stage, or, in SWF 8 file format and later,
rendered with the advanced text rendering engine.
The usage of glyph text creates larger SWF files than for device text,
especially in files that use many different characters from a large character set.

Device text is anti-aliased by the operating system that hosts Flash Player,
and its appearance varies depending on the playback platform.
Fonts for device text can be specified in two ways: directly, as a font name that will be sought verbatim on the playback platform; or indirectly,
using one of a small number of special font names that are mapped to highly available fonts that differ in name from platform to platform,
but are chosen to be as similar in appearance as possible across platforms.

Glyph text characters are defined using the DefineFont, DefineFont2, or DefineFont3 tag.
Device text fonts are defined using the DefineFont and DefineFontInfo tags together,
or the DefineFont2 tag.
DefineFont2 tags for device text fonts do not need to include any character glyphs if they will only be used for dynamic text (see next section),
although it is a good idea to include them if there is any doubt about the specified font being available at playback time on any platform.
It is possible to use a given DefineFont or DefineFont2 tag as a glyph font for certain text blocks,
and as a device font for others,
as long as both glyphs and character codes are provided.

## Static text and dynamic text

Text can be defined as static text or, in SWF 4 file format or later, dynamic text.
Dynamic text can be changed programmatically at runtime, and, optionally,
can be made editable for Adobe Flash Player users as well.

Dynamic text can emulate almost all features of static text; exact positioning of individual characters is the only advantage of static text,
aside from implementation effort and version compatibility. Dynamic text also has many formatting capabilities that static text does not have.
These rich formatting capabilities are expressed as a subset of HTML text-markup tags.

Static text is defined using the DefineText tag.
Dynamic text is defined using the DefineEditText tag.
Both of these tags make reference to DefineFont or DefineFont2 tags to obtain their character sources.
DefineEditText tags require DefineFont2 tags rather than DefineFont tags;
DefineText tags can use either DefineFont or DefineFont2 tags.

The DefineEditText tag provides a flag that indicates whether to use glyph text or device text.
However, the DefineText tag does not.
This means that, for static text, SWF file format provides no means to indicate whether to use glyph text or device text.
This situation is resolved by runtime flags.
Normally, all static text is rendered as glyph text.
When a Flash Player plug-in is embedded in an HTML page,
an HTML tag option called devicefont will cause Flash Player to render all static text as device text,
if possible; as usual, glyph text is used as a fallback.
The ability of the DefineEditText tag to specify glyph text
or device text is another reason to consider dynamic text superior to static text.

## Glyph text

### Glyph definitions

Glyphs are defined once in a standard coordinate space called the EM square.
The same set of glyphs are used for every point size of a given font.
To render a glyph at different point sizes,
Flash Player scales the glyph from EM coordinates to point-size coordinates.

![](http://gyazo.com/c4eebf2998db569745c593541436d397.png)


- Glyph fonts -without using the advanced text rendering engine- do not include any hinting information for improving the quality of small font sizes.
    However, anti-aliasing dramatically improves the legibility of scaled-down text.
    Glyph text remains legible down to about 12 points (viewed at 100%).
    At 12 points and lower, advanced anti-aliasing is recommended for readable glyph text.
    This gives superior text quality at small point sizes and includes extra font meta-information for improved rendering.
- TrueType fonts can be readily converted to SWF glyphs.
    A simple algorithm can replace the Quadratic B-splines (used by TrueType fonts) with Quadratic Bezier curves (used by SWF glyphs).

Example:

To the left is the glyph for the TrueType letter 'b' of Monotype Arial.
It is made up of curved and straight edges.
Squares indicate on-curve points, and crosses indicate off-curve points.
The black circle is the reference point for the glyph.
The blue outline indicates the bounding box of the glyph.

## The EM square

The EM square is an imaginary square that is used to size and align glyphs.
The EM square is generally large enough to completely contain all glyphs, including accented glyphs.
It includes the font’s ascent, descent, and some extra spacing to prevent lines of text from colliding.

![](http://gyazo.com/0e14b8959638207ab1581da4dbb013b6.png)

SWF glyphs are always defined on an EM square of 1024 by 1024 units.
Glyphs from other sources (such as TrueType fonts) may be defined on a different EM square.
To use these glyphs in SWF file format, they should be scaled to fit an EM square of 1024.

## Converting TrueType fonts to SWF glyphs

TrueType glyphs are defined using Quadratic B-Splines, which can be easily converted to the Quadratic Bezier curves used by SWF glyphs.

A TrueType B-spline is composed of one on-curve point,
followed by many off-curve points, followed by another on-curve point.
The midpoint between any two off-curve points is guaranteed to be on the curve.
A SWF Bezier curve is composed of one on-curve point, followed by one off-curve point, followed by another on-curve point.

The conversion from TrueType to SWF curves involves inserting a new on-curve point at the midpoint of two successive off-curve points.

Example:

Following is a four point B-Spline. P0 and P3 are on-curve points. P1 and P2 are successive off-curve points.

![](http://gyazo.com/610f2b2b6f35cfc54d982dec8d35685c.png)

This curve can be represented as two Quadratic Bezier curves by inserting a new point M, at the midpoint of P1,P2. The result is two Quadratic Bezier curves; P0,P1,M and M,P2,P3.

The complete procedure for converting TrueType glyphs to SWF glyphs is as follows:

1. Negate the y-coordinate. (In TrueType glyphs, the y-axis points up; in SWF glyphs, the y-axis points down)
2. Scale the x and y co-ordinates from the EM square of the TrueType font, to the EM square of the SWF glyph (always 1024).
3. Insert an on-curve (anchor) point at the midpoint of each pair of off-curve points.

## Kerning and advance values

Kerning defines the horizontal distance between two glyphs.
Some font systems store kerning information along with each font definition.
SWF file format, in contrast, stores kerning information with every glyph instance (every character in a glyph text block).
This is referred to as an advance value.

![](http://gyazo.com/d1f4c3866694f45e991fcbd8a707c662.png)

In the preceding example, the A glyph overlaps the V glyph. In this case, the advance is narrower than the width of the A glyph.

## Advanced text rendering engine

Glyph text can be rendered using the normal Flash Player renderer or, in SWF 8 and later, with the advanced text rendering engine.

The advanced text rendering engine is a high-quality text renderer supported inside the Flash Player renderer.

The advanced system has the following advantages over using the normal renderer for text:

- Readable, even at small point sizes.
- Maintains the aesthetic look and feel of a font, even at small point sizes.
- Supports pixel snapping for ultra-clear text (when left-aligned dynamic text is used).
- Improved performance over glyph text, typically.
- LCD sub-pixel rendering when Flash Player detects an LCD screen.

A limitation of the advanced text rendering engine, however, is that it does not animate well as compared to glyph text.

The advanced text rendering engine uses Continuous Stroke Modulation (CSM) parameters to tune its performance.
CSM is the continuous modulation of both stroke weight and edge sharpness.
CSM uses two rendering parameters: inside and outside cutoff.
Optimal values for these parameters are highly subjective and can depend on user preferences,
lighting conditions, display properties, typeface, foreground and background colors, and point size.
However, under most circumstances, high-quality type can be achieved with a small set of interpolated values.

The function that creates the edges for advanced anti-aliasing has an outside cutoff (below which the edge isn’t drawn) and an inside cutoff (above which the edge is opaque).
Between these two cutoff values is a linear function ranging from zero at the outside cutoff to the maximum value at the inside cutoff.

Adjusting the outside and inside cutoff values affects stroke weight and edge sharpness.
The spacing between these two parameters is comparable to twice the filter radius of classic

anti-aliasing methods: a narrow spacing provides a sharper edge while a wider spacing provides a softer,
more filtered edge. When the spacing is zero, the resulting density image is a bi-level bitmap.
When the spacing is very wide, the resulting density image has a watercolor-like edge.
Typically, users prefer sharp, high-contrast edges at small point sizes and softer edges for animated text and larger point sizes.

The outside cutoff typically has a negative value, the inside cutoff typically has a positive value,
and their midpoint typically lies near zero.
Adjusting these parameters to shift the midpoint towards negative infinity will increase the stroke weight;
shifting the midpoint towards positive infinity will decrease the stroke weight.
Note that the outside cutoff should always be less than or equal to the inside cutoff.

Flash Player creates a table of CSM parameters as a function of text size and text color for each advanced anti-aliased font in use.
This default table typically provides a suitable set of CSM settings across a wide range of point sizes.
However, you can specify a user-defined table to replace the default table by using the ActionScript function setAdvancedAntialiasingTable().

The CSM parameters are intended to make fonts more readable and not to create effects.
Extreme values of CSM result in rendering artifacts.
To apply effects to text, it is much better to use reasonable CSM values and then apply filters or blend effects.

## DefineFont and DefineText

Of the four text types supported in SWF file format (static glyph, static device, dynamic glyph, and dynamic device),
the most complex is static glyph text.
The other types use simpler variations on the rules used for defining static glyph text.

Static glyph text is defined using two tags:

- The DefineFont tag defines a set of glyphs.
- The DefineText tag defines the text string that is displayed in the font.

The DefineFont tag defines all the glyphs used by subsequent DefineText tags.
DefineFont includes an array of SHAPERECORDs, which describe the outlines of the glyphs.
These shape records are the same records used by DefineShape to define non-text shapes.
To keep file size to a minimum, only the glyphs actually used are included in the DefineFont tag.

The DefineText tag stores the actual text string(s) to be displayed, represented as a series of glyph indices.
It also includes the bounding box of the text object,
a transformation matrix, and style attributes such as color and size.

DefineText contains an array of TEXTRECORDs.
A TEXTRECORD selects the current font, color, and point size, as well as the x and y position of the next character in the text.
These styles apply to all characters that follow, until another TEXTRECORD changes the styles.
A TEXTRECORD also contains an array of indices into the glyph table of the current font.
Characters are not referred to by their character codes, as in traditional programming, but rather by an index into the glyph table.
The glyph data also includes the advance value for each character in the text string.

Note: A DefineFont tag must always come before any DefineText tags that refer to it.

## Static glyph text example

Consider the example of displaying the static glyph text bob in the Arial font, with a point size of 24.

First, define the glyphs with a DefineFont tag.
The glyph table, of type SHAPE, has two SHAPERECORDs.
At index 0 is the shape of a lowercase b (see diagram).
At index 1 is the shape of a lowercase o. (The second b in bob is a duplicate, and is not required).
DefineFont also includes a unique ID so it can be selected by the DefineText tag.

Next, define the text itself with a DefineText tag.
The TEXTRECORD sets the position of the first character, selects the Arial font (using the font’s character ID),
and sets the point size to 24, so the font is scaled to the correct size.
(Remember that glyphs are defined in EM coordinates-the actual point size is part of the DefineText tag).
It also contains an array of GLYPHENTRYs.
Each glyph entry contains an index into the font’s shape array.
In this example, the first glyph entry has index 0 (which corresponds to the b shape),
the second entry has index 1 (the o), and the third entry has index 0 (b again).
Each GLYPHENTRY also includes an advance value for accurately positioning the glyph.

The following diagram illustrates how the DefineText tag interacts with the DefineFont tag:

![](http://gyazo.com/f659f65612cdd1be8fe6ad54be1c5ba0.png)

## Font tags

### DefineFont

The DefineFont tag defines the shape outlines of each glyph used in a particular font.
Only the glyphs that are used by subsequent DefineText tags are actually defined.

DefineFont tags cannot be used for dynamic text.
Dynamic text requires the DefineFont2 tag.
The minimum file format version is SWF 1.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 10 |
| FontID                    | UI16              | 1+  | ID for this font character |
| OffsetTable               | UI16[nGlyphs]     | 1+  | Array of shape offsets |
| GlyphShapeTable           | SHAPE[nGlyphs]    | 1+  | Array of shapes |

The font ID uniquely identifies the font.
It can be used by subsequent DefineText tags to select the font.
Like all SWF character IDs, font IDs must be unique among all character IDs in a SWF file.

If you provide a DefineFontInfo tag to go along with a DefineFont tag,
be aware that the order of the glyphs in the DefineFont tag must match the order of the character codes in the DefineFontInfo tag,
which must be sorted by code point order.

The OffsetTable and GlyphShapeTable are used together.
These tables have the same number of entries,
and there is a one-to-one ordering match between the order of the offsets and the order of the shapes.
The OffsetTable points to locations in the GlyphShapeTable.
Each offset entry stores the difference (in bytes) between the start of the offset table and the location of the corresponding shape.
Because the GlyphShapeTable immediately follows the OffsetTable,
the number of entries in each table (the number of glyphs in the font) can be inferred by dividing the first entry in the OffsetTable by two.

The first STYLECHANGERECORD of each SHAPE in the GlyphShapeTable does not use the LineStyle and LineStyles fields.
In addition, the first STYLECHANGERECORD of each shape must have both fields StateFillStyle0 and FillStyle0 set to 1.


## DefineFontInfo

The DefineFontInfo tag defines a mapping from a glyph font (defined with DefineFont) to a device font.
It provides a font name and style to pass to the playback platform’s text engine,
and a table of character codes that identifies the character represented by each glyph in the corresponding DefineFont tag,
allowing the glyph indices of a DefineText tag to be converted to character strings.

The presence of a DefineFontInfo tag does not force a glyph font to become a device font;
it merely makes the option available.
The actual choice between glyph and device usage is made according to the value of devicefont (see the introduction) or the value of UseOutlines in a DefineEditText tag.
If a device font is unavailable on a playback platform,
Flash Player will fall back to glyph text.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 13 |
| FontID                    | UI16              | 1+  | Font ID this information is for. |
| FontNameLen               | UI8               | 1+  | Length of font name. |
| FontName                  | UI8[FontNameLen]  | 1+  | Name of the font (see following). |
| FontFlagsReserved         | UB[2]             | 1+  | Reserved bit fields. |
| FontFlagsSmallText        | UB[1]             | 1+  | SWF 7 file format or later: Font is small. Character glyphs are aligned on pixel boundaries for dynamic and input text. |
| FontFlagsShiftJIS         | UB[1]             | 1+  | ShiftJIS character codes. |
| FontFlagsANSI             | UB[1]             | 1+  | ANSI character codes. |
| FontFlagsItalic           | UB[1]             | 1+  | Font is italic. |
| FontFlagsBold             | UB[1]             | 1+  | Font is bold. |
| FontFlagsWideCodes        | UB[1]             | 1+  | If 1, CodeTable is UI16 array; otherwise, CodeTable is UI8 array. |
| CodeTable                 | If FontFlagsWideCodes, UI16[nGlyphs], Otherwise, UI8[nGlyphs] | Glyph to code table, sorted in ascending order. |

The entries in the CodeTable must be sorted in ascending order by code point,
by the value they provide.
The order of the entries in the CodeTable must also match the order of the glyphs in the DefineFont tag to which this DefineFontInfo tag applies.
This places a requirement on the ordering of glyphs in the corresponding DefineFont tag.

SWF 6 or later files require Unicode text encoding.
One aspect of this requirement is that all character code tables are specified using UCS-2 (UCS-2 is generally the first 64k code points of UTF-16).
This encoding uses a fixed 2 bytes for each character.
This means that when a DefineFontInfo tag appears in a SWF 6 or later file,
FontFlagsWideCodes must be set, FontFlagsShiftJIS and FontFlagsANSI must be cleared,
and CodeTable must consist of UI16 entries (as always, in little-endian byte order) encoded in UCS-2.

Another Unicode requirement that applies to SWF 6 or later files is that font names must always be encoded using UTF-8.
In SWF 5 or earlier files, font names are encoded in a platform-specific way,
in the codepage of the system on which they were authored.
The playback platform will interpret them using its current codepage,
with potentially inconsistent results.
If the playback platform is an ANSI system, font names will be interpreted as ANSI strings.
If the playback platform is a Japanese shift-JIS system,
font names will be interpreted as shift-JIS strings.
Many other values for the playback platform’s codepage, which governs this decision,
are possible. This playback locale dependency is undesirable,
which is why SWF 6 file format moved toward a standard encoding for font names.
Note that font name strings in the DefineFontInfo tag are not null-terminated;
instead their length is specified by the FontNameLen field. FontNameLen specifies the number of bytes in FontName,
which is not necessarily equal to the number of characters,
since some encodings may use more than one byte per character.

Font names are normally used verbatim,
passed directly to the playback platform’s font system in order to locate a font.
However, there are several special indirect font names that are mapped to different actual font names depending on the playback platform.
These indirect mappings are hard-coded into each platform-specific port of Flash Player,
and the fonts for each platform are chosen from among system default fonts or other fonts that are very likely to be available.
As a secondary consideration, the indirect mappings are chosen so as to maximize the similarity of indirect fonts across platforms.

The following tables describe the indirect font names that are supported.

## Western indirect fonts

![](http://gyazo.com/81335e401a732fa437170d35600b2ff8.png)

## Japanese indirect fonts

| Font name             | alias     | UTF8                                   |
|-----------------------|-----------|----------------------------------------|
| Gothic                | _ゴシック | 5F E3 82 B4 E3 82 B7 E3 83 83 E3 82 AF |
| Tohaba (Gothic Mono)  | _等幅     | 5F E7 AD 89 E5 B9 85                   |
| Mincho                | _明朝     | 5F E6 98 8E E6 9C 9D                   |


## DefineFontInfo2

When generating SWF 6 or later,
it is recommended that you use the new DefineFontInfo2 tag rather than DefineFontInfo.
DefineFontInfo2 is identical to DefineFontInfo, except that it adds a field for a language code.
If you use the older DefineFontInfo, the language code will be assumed to be zero,
which results in behavior that is dependent on the locale in which Flash Player is running.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 6+  | TagType = 62 |
| FontID                    | UI16              | 6+  | Font ID this information is for. |
| FontNameLen               | UI8               | 6+  | Length of font name. |
| FontName                  | UI8[FontNameLen]  | 6+  | Name of the font. |
| FontFlagsReserved         | UB[2]             | 6+  | Reserved bit fields. |
| FontFlagsSmallText        | UB[1]             | 7+  | Font is small. Character glyphs are aligned on pixel boundaries for dynamic and input text. |
| FontFlagsShiftJIS         | UB[1]             | 6+  | Always 0. |
| FontFlagsANSI             | UB[1]             | 6+  | Always 0. |
| FontFlagsItalic           | UB[1]             | 6+  | Font is italic. |
| FontFlagsBold             | UB[1]             | 6+  | Font is bold. |
| FontFlagsWideCodes        | UB[1]             | 6+  | Always 1. |
| LanguageCode              | LANGCODE          | 6+  | Language ID. |
| CodeTable                 | UI16[nGlyphs]     | 6+  | Glyph to code table in UCS-2, sorted in ascending order. |

## DefineFont2

The DefineFont2 tag extends the functionality of DefineFont. Enhancements include the following:

- 32-bit entries in the OffsetTable, for fonts with more than 64K glyphs.
- Mapping to device fonts, by incorporating all the functionality of DefineFontInfo.
- Font metrics for improved layout of dynamic glyph text.

DefineFont2 tags are the only font definitions that can be used for dynamic text.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 48 |
| FontID                    | UI16              | 3+  | ID for this font character. |
| FontFlagsHasLayout        | UB[1]             | 3+  | Has font metrics/layout information. |
| FontFlagsShiftJIS         | UB[1]             | 3+  | ShiftJIS encoding. |
| FontFlagsSmallText        | UB[1]             | 7+  | Font is small. Character glyphs are aligned on pixel boundaries for dynamic and input text. |
| FontFlagsANSI             | UB[1]             | 3+  | ANSI encoding. |
| FontFlagsWideOffsets      | UB[1]             | 3+  | If 1, uses 32 bit offsets. |
| FontFlagsWideCodes        | UB[1]             | 3+  | If 1, font uses 16-bit codes; otherwise font uses 8 bit codes. |
| FontFlagsItalic           | UB[1]             | 3+  | Italic Font. |
| FontFlagsBold             | UB[1]             | 3+  | Bold Font. |
| LanguageCode              | LANGCODE          | 3-5, 6+ | SWF3-5: always 0 <br />SWF6+ language code |
| FontNameLen               | UI8               | 3+  | Length of name. |
| FontName                  | UI8[FontNameLen]  | 3+  | Name of font (see DefineFontInfo). |
| NumGlyphs                 | UI16              | 3+  | Count of glyphs in font. May be zero for device fonts. |
| OffsetTable               | If FontFlagsWideOffsets, UI32[NumGlyphs] Otherwise UI16[NumGlyphs] | Same as in DefineFont. |
| CodeTableOffset           | If FontFlagsWideOffsets, UI32 Otherwise UI16 | 3+  | Byte count from start of OffsetTable to start of CodeTable. |
| GlyphShapeTable           | SHAPE[NumGlyphs]  | 3+  | Same as in DefineFont. |
| CodeTable                 | If FontFlagsWideCodes, UI16[NumGlyphs] Otherwise UI8[NumGlyphs] | 3-5, 6+ | Sorted in ascending order. Always UCS-2 in SWF 6 or later. |
| FontAscent                | If FontFlagsHasLayout, UI16 | 3+ | Font ascender height. |
| FontDescent               | If FontFlagsHasLayout, UI16 | 3+ | Font descender height. |
| FontLeading               | If FontFlagsHasLayout, SI16 | 3+ | Font leading height (see following). |
| FontAdvanceTable          | If FontFlagsHasLayout, SI16[NumGlyphs] | 3+ | Advance value to be used for each glyph in dynamic glyph text. |
| FontBoundsTable           | If FontFlagsHasLayout, RECT[NumGlyphs] | 3-6 | Not used in Flash Player through version 7 (but must be present). |
| KerningCount              | If FontFlagsHasLayout, UI16 | 3-6 | Not used in Flash Player through version 7 (always set to 0 to save space). |
| FontKerningTable          | If FontFlagsHasLayout, KERNINGRECORD[KerningCount] | 3-6 | Not used in Flash Player through version 7 (omit with KerningCount of 0). |

In SWF 6 or later files, DefineFont2 has the same Unicode requirements as DefineFontInfo.
Similarly to the DefineFontInfo tag, the CodeTable (and thus also the OffsetTable, GlyphShapeTable, and FontAdvanceTable) must be sorted in code point order.

If a DefineFont2 tag will be used only for dynamic device text, and no glyph-rendering fallback is desired,
set NumGlyphs to zero, and omit all tables having NumGlyphs entries.
This will substantially reduce the size of the DefineFont2 tag.
DefineFont2 tags without glyphs cannot support static text,
which uses glyph indices to select characters,
and also cannot support glyph text, which requires glyph shape definitions.

Layout information (ascent, descent, leading, advance table, bounds table, kerning table) is useful only for dynamic glyph text.
This information takes the place of the per-character placement information that is used in static glyph text.
The layout information in the DefineFont2 tag is fairly standard font-metrics information
that can typically be extracted directly from a standard font definition, such as a TrueType font.

Note: Leading is a vertical line-spacing metric.
It is the distance (in EM-square coordinates) between the bottom of the descender of one line and the top of the ascender of the next line.

As with DefineFont, in DefineFont2 the first STYLECHANGERECORD of each SHAPE in the GlyphShapeTable does not use the LineStyle and LineStyles fields.
In addition, the first STYLECHANGERECORD of each shape must have both fields StateFillStyle0 and FillStyle0 set to 1.

The DefineFont2 tag reserves space for a font bounds table and kerning table.
This information is not used in Flash Player through version 7.
However, this information must be present in order to constitute a well-formed DefineFont2 tag.
Supply minimal (low-bit) RECTs for FontBoundsTable, and always set KerningCount to zero,
which allows FontKerningTable to be omitted.

## DefineFont3

The DefineFont3 tag is introduced along with the DefineFontAlignZones tag in SWF 8.
The DefineFontAlignZones tag is optional but recommended for SWF files using advanced anti- aliasing,
and it modifies the DefineFont3 tag.

The DefineFont3 tag extends the functionality of DefineFont2 by expressing the SHAPE coordinates in the GlyphShapeTable at 20 times the resolution.
All the EMSquare coordinates are multiplied by 20 at export,
allowing fractional resolution to 1/20 of a unit.
This allows for more precisely defined glyphs and results in better visual quality.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 75 |
| FontID                    | UI16              | 8+  | ID for this font character. |
| FontFlagsHasLayout        | UB[1]             | 8+  | Has font metrics/layout information. |
| FontFlagsShiftJIS         | UB[1]             | 8+  | ShiftJIS encoding. |
| FontFlagsSmallText        | UB[1]             | 8+  | SWF 7 or later: Font is small. Character glyphs are aligned on pixel boundaries for dynamic and input text. |
| FontFlagsANSI             | UB[1]             | 8+  | ANSI encoding. |
| FontFlagsWideOffsets      | UB[1]             | 8+  | If 1, uses 32 bit offsets. |
| FontFlagsWideCodes        | UB[1]             | 8+  | Must be 1. |
| FontFlagsItalic           | UB[1]             | 8+  | Italic Font. |
| FontFlagsBold             | UB[1]             | 8+  | Bold Font. |
| LanguageCode              | LANGCODE          | 8+  | SWF 5 or earlier: always 0; SWF 6 or later: language code |
| FontNameLen               | UI8               | 8+  | Length of name. |
| FontName                  | UI8[FontNameLen]  | 8+  | Name of font (see DefineFontInfo). |
| NumGlyphs                 | UI16              | 8+  | Count of glyphs in font. May be zero for device fonts. |
| OffsetTable               | If FontFlagsWideOffsets, UI32[NumGlyphs] Otherwise UI16[NumGlyphs] | 8+ | Same as in DefineFont. |
| CodeTableOffset           | If FontFlagsWideOffsets, UI32 Otherwise UI16 | 8+ | Byte count from start of OffsetTable to start of CodeTable. |
| GlyphShapeTable           | SHAPE[NumGlyphs]  | 8+  | Same as in DefineFont. |
| CodeTable                 | UI16[NumGlyphs]   | 8+  | Sorted in ascending order. Always UCS-2 in SWF 6 or later. |
| FontAscent                | If FontFlagsHasLayout, UI16 | 8+ | Font ascender height. |
| FontDescent               | If FontFlagsHasLayout, UI16 | 8+ | Font descender height. |
| FontLeading               | If FontFlagsHasLayout, SI16 | 8+ | Font leading height (see following). |
| FontAdvanceTable          | If FontFlagsHasLayout, SI16[NumGlyphs] | 8+ | Advance value to be used for each glyph in dynamic glyph text. |
| FontBoundsTable           | If FontFlagsHasLayout, RECT[NumGlyphs] | 8+ | Not used in Flash Player through version 7 (but must be present). |
| KerningCount              | If FontFlagsHasLayout, UI16 | 8+ | Not used in Flash Player through version 7 (always set to 0 to save space). |
| FontKerningTable          | If FontFlagsHasLayout, KERNINGRECORD [KerningCount] | 8+ | Not used in Flash Player through version 7 (omit with KerningCount of 0). |


## DefineFontAlignZones

The DefineFont3 tag can be modified by a DefineFontAlignZones tag.
The advanced text rendering engine uses alignment zones to establish the borders of a glyph for pixel snapping.
Alignment zones are critical for high- quality display of fonts.

The alignment zone defines a bounding box for strong vertical and horizontal components of a glyph.
The box is described by a left coordinate, thickness, baseline coordinate, and height.
Small thicknesses or heights are often set to 0.

For example, consider the letter I.
The letter I has a strong horizontal at its baseline and the top of the letter.
The letter I also has strong verticals that occur at the edges of the stem-not the short top bar or serif.
These strong verticals and horizontals of the center block of the letter define the alignment zones.

![](http://gyazo.com/381a94ca7b8509ca744de40cd30cc0bc.png)

## DefineFontAlignZones

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 73 |
| FontID                    | UI16              | 8+  | ID of font to use, specified by DefineFont3. |
| CSMTableHint              | UB[2]             | 8+  | Font thickness hint. |
| Reserved                  | UB[6]             | 8+  | Must be 0. |
| ZoneTable                 | ZONERECORD[GlyphCount] | 8+ | Alignment zone information for each glyph. |

### CSMTableHint

Refers to the thickness of the typical stroke used in the font.

- 0 = thin
- 1 = medium
- 2 = thick

Flash Player maintains a selection of CSM tables for many fonts.
However, if the font is not found in Flash Player's internal table, this hint is used to choose an appropriate table.


### ZONERECORD

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| NumZoneData               | UI8               | 8+  | Number of ZoneData entries. Always 2. |
| ZoneData                  | ZONEDATA[NumZoneData] | 8+ | Compressed alignment zone information. |
| Reserved                  | UB[6]             | 8+  | Must be 0. |
| ZoneMaskY                 | UB[1]             | 8+  | Set if there are Y alignment zones. |
| ZoneMaskX                 | UB[1]             | 8+  | Set if there are X alignment zones. |

### ZONEDATA

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| AlignmentCoordinate       | FLOAT16           | 8+  | X (left) or Y (baseline) coordinate of the alignment zone. |
| Range                     | FLOAT16           | 8+  | Width or height of the alignment zone. |

## Kerning record

A Kerning Record defines the distance between two glyphs in EM square coordinates.
Certain pairs of glyphs appear more aesthetically pleasing if they are moved closer together, or farther apart.
The FontKerningCode1 and FontKerningCode2 fields are the character codes for the left and right characters.
The FontKerningAdjustment field is a signed integer that defines a value to be added to the advance value of the left character.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| FontKerningCode1          | If FontFlagsWideCodes, UI16 Otherwise UI8 | 8+ | Character code of the left character. |
| FontKerningCode2          | If FontFlagsWideCodes, UI16 Otherwise UI8 | 8+ | Character code of the right character. |
| FontKerningAdjustment     | SI16              | 8+  | Adjustment relative to left character’s advance value. |

## DefineFontName

The DefineFontName tag contains the name and copyright information for a font embedded in the SWF file.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 9+  | TagType = 88 |
| FontID                    | UI16              | 9+  | ID for this font to which this refers |
| FontName                  | STRING            | 9+  | Name of the font. |
| FontCopyright             | STRING            | 9+  | Arbitrary string of copyright information |

### FontName

For fonts starting as Type 1, this is the PostScript FullName.
For fonts starting in sfnt formats such as TrueType and OpenType,
this is name ID 4, platform ID 1, language ID 0 (Full name, Mac OS, English).


# Static text tags

## DefineText

The DefineText tag defines a block of static text. It describes the font, size, color, and exact position of every character in the text object.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 11 |
| CharacterID               | UI16              | 1+  | ID for this text character. |
| TextBounds                | RECT              | 1+  | Bounds of the text. |
| TextMatrix                | MATRIX            | 1+  | Transformation matrix for the text. |
| GlyphBits                 | UI8               | 1+  | Bits in each glyph index. |
| AdvanceBits               | UI8               | 1+  | Bits in each advance value. |
| TextRecords               | TEXTRECORD[zero or more] | 1+ | Text records. |
| EndOfRecordsFlag          | UI8               | 1+  | Must be 0. |

The TextBounds field is the rectangle that completely encloses all the characters in this text block.

The GlyphBits and AdvanceBits fields define the number of bits used for the GlyphIndex and GlyphAdvance fields,
respectively, in each GLYPHENTRY record.

# Text records

A TEXTRECORD sets text styles for subsequent characters.
It can be used to select a font, change the text color, change the point size,
insert a line break, or set the x and y position of the next character in the text.
The new text styles apply until another TEXTRECORD changes the styles.

The TEXTRECORD also defines the actual characters in a text object.
Characters are referred to by an index into the current font’s glyph table,
not by a character code.
Each TEXTRECORD contains a group of characters that all share the same text style,
and are on the same line of text.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| TextRecordType            | UB[1]             | ?   | Always 1.   |
| StyleFlagsReserved        | UB[3]             | ?   | Always 0.   |
| StyleFlagsHasFont         | UB[1]             | ?   | 1 if text font specified. |
| StyleFlagsHasColor        | UB[1]             | ?   | 1 if text color specified. |
| StyleFlagsHasYOffset      | UB[1]             | ?   | 1 if y offset specified. |
| StyleFlagsHasXOffset      | UB[1]             | ?   | 1 if x offset specified. |
| FontID                    | If StyleFlagsHasFont, UI16 | ? | Font ID for following text. |
| TextColor                 | If StyleFlagsHasColor, RGB If this record is part of a DefineText2 tag, RGBA | ? | Font color for following text. |
| XOffset                   | If StyleFlagsHasXOffset, SI16 | ? | x offset for following text. |
| YOffset                   | If StyleFlagsHasYOffset, SI16 | ? | y offset for following text. |
| TextHeight                | If hasFont, UI16  | ? | Font height for following text. |
| GlyphCount                | UI8               | ? | Number of glyphs in record. |
| GlyphEntries              | GLYPHENTRY[GlyphCount] | ? | Glyph entry (see following). |

The FontID field is used to select a previously defined font.
This ID uniquely identifies a DefineFont or DefineFont2 tag from earlier in the SWF file.

The TextHeight field defines the height of the font in twips.
For example, a pixel height of 50 is equivalent to a TextHeight of 1000. `50 * 20 = 1000`

The XOffset field defines the offset from the left of the TextBounds rectangle to the reference point of the glyph (the point within the EM square from which the first curve segment departs).
Typically, the reference point is on the baseline,
near the left side of the glyph (see the example for Glyph text).
The XOffset is generally used to create indented text or non-left-justified text.
If there is no XOffset specified, the offset is assumed to be zero.

The YOffset field defines the offset from the top of the TextBounds rectangle to the reference point of the glyph.
The TextYOffset is generally used to insert line breaks,
moving the text position to the start of a new line.

The GlyphCount field defines the number of characters in this string, and the size of the GLYPHENTRY table.

# Glyph entry

The GLYPHENTRY structure describes a single character in a line of text.
It is composed of an index into the current font’s glyph table,
and an advance value.
The advance value is the horizontal distance between the reference point of this character and the reference point of the following character.


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| GlyphIndex                | UB[GlyphBits]     | ?   | Glyph index into current font. |
| GlyphAdvance              | SB[AdvanceBits]   | ?   | x advance value for glyph. |


## DefineText2

The DefineText2 tag is almost identical to the DefineText tag.
The only difference is that Type 1 text records contained within a DefineText2 tag use an RGBA value (rather than an RGB value) to define TextColor.
This allows partially or completely transparent characters.

Text defined with DefineText2 is always rendered with glyphs.
Device text can never include transparency.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 33 |
| CharacterID               | UI16              | 3+  | ID for this text character. |
| TextBounds                | RECT              | 3+  | Bounds of the text. |
| TextMatrix                | MATRIX            | 3+  | Transformation matrix. |
| GlyphBits                 | UI8               | 3+  | Bits in each glyph index. |
| AdvanceBits               | UI8               | 3+  | Bits in each advance value. |
| TextRecords               | TEXTRECORD[zero or more] | 3+ | Text records. |
| EndOfRecordsFlag          | UI8               | 3+  | Must be 0. |

# Dynamic text tags

## DefineEditText

The DefineEditText tag defines a dynamic text object, or text field.

A text field is associated with an ActionScript variable name where the contents of the text field are stored.
The SWF file can read and write the contents of the variable,
which is always kept in sync with the text being displayed.
If the ReadOnly flag is not set, users may change the value of a text field interactively.

Fonts used by DefineEditText must be defined using DefineFont2, not DefineFont.


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 4+  | TagType = 37 |
| CharacterID               | UI16              | 4+  | ID for this dynamic text character. |
| Bounds                    | RECT              | 4+  | Rectangle that completely encloses the text field. |
| HasText                   | UB[1]             | 4+  | 0 = text field has no default text. 1 = text field initially displays the string specified by InitialText. |
| WordWrap                  | UB[1]             | 4+  | 0 = text will not wrap and will scroll sideways. 1 = text will wrap automatically when the end of line is reached. |
| Multiline                 | UB[1]             | 4+  | 0 = text field is one line only. 1 = text field is multi-line and scrollable. |
| Password                  | UB[1]             | 4+  | 0 = characters are displayed as typed. 1 = all characters are displayed as an asterisk. |
| ReadOnly                  | UB[1]             | 4+  | 0 = text editing is enabled. 1 = text editing is disabled. |
| HasTextColor              | UB[1]             | 4+  | 0 = use default color. 1 = use specified color (TextColor). |
| HasMaxLength              | UB[1]             | 4+  | 0 = length of text is unlimited. 1 = maximum length of string is specified by MaxLength. |
| HasFont                   | UB[1]             | 4+  | 0 = use default font. 1 = use specified font (FontID) and height (FontHeight). (Can’t be true if HasFontClass is true). |
| HasFontClass              | UB[1]             | 4+  | 0 = no fontClass, 1 = fontClass and Height specified for this text. (can't be true if HasFont is true). Supported in Flash Player 9.0.45.0 and later. |
| AutoSize                  | UB[1]             | 4+  | 0 = fixed size. 1 = sizes to content (SWF 6 or later only). |
| HasLayout                 | UB[1]             | 4+  | Layout information provided. |
| NoSelect                  | UB[1]             | 4+  | Enables or disables interactive text selection. |
| Border                    | UB[1]             | 4+  | Causes a border to be drawn around the text field. |
| WasStatic                 | UB[1]             | 4+  | 0 = Authored as dynamic text; 1 = Authored as static text |
| HTML                      | UB[1]             | 4+  | 0 = plaintext content. 1 = HTML content (see following). |
| UseOutlines               | UB[1]             | 4+  | 0 = use device font. 1 = use glyph font. |
| FontID                    | If HasFont, UI16  | 4+  | ID of font to use. |
| FontClass                 | If HasFontClass, STRING | 4+ | Class name of font to be loaded from another SWF and used for this text. |
| FontHeight                | If HasFont, UI16  | 4+  | Height of font in twips. |
| TextColor                 | If HasTextColor, RGBA | 4+ | Color of text. |
| MaxLength                 | If HasMaxLength, UI16 | 4+ | Text is restricted to this length. |
| Align                     | If HasLayout, UI8 | 4+  | 0 = Left; 1 = Right; 2 = Center; 3 = Justify |
| LeftMargin                | If HasLayout, UI16 | 4+ | Left margin in twips. |
| RightMargin               | If HasLayout, UI16 | 4+ | Right margin in twips. |
| Indent                    | If HasLayout, UI16 | 4+ | Indent in twips. |
| Leading                   | If HasLayout, SI16 | 4+ | Leading in twips (vertical distance between bottom of descender of one line and top of ascender of the next). |
| VariableName              | STRING            | 4+  | Name of the variable where the contents of the text field are stored. May be qualified with dot syntax or slash syntax for non-global variables. |
| InitialText               | If HasText STRING | 4+  | Text that is initially displayed. |

If the HTML flag is set, the contents of InitialText are interpreted as a limited subset of the HTML tag language,
with a few additions not normally present in HTML.

The following tags are supported:


| Tag                       | Description       |
|---------------------------|-------------------|
| `<p> ... </p>`            | Defines a paragraph. The attribute align may be present, with value left, right, or center. |
| `<br>`                    | Inserts a line break. |
| `<a> ... </a>`            | Defines a hyperlink. The attribute href must be present. The attribute target is optional, and specifies a window name. |
| `<font> ... </font>`      | Defines a span of text that uses a given font. The following attributes are available: • face, which specifies a font name that must match a font name supplied in a DefineFont2 tag; • size, which is specified in twips, and may include a leading ‘+’ or ‘-’ for relative sizes; • color, which is specified as a #RRGGBB hex triplet |
| `<b> ... </b>`            | Defines a span of bold text. |
| `<i> ... </i>`            | Defines a span of italic text. |
| `<u> ... </u>`            | Defines a span of underlined text. |
| `<li> ... </li>`          | Defines a bulleted paragraph. The `<ul>` tag is not necessary and is not supported. Numbered lists are not supported. |
| `<textformat>...</textformat>` | Defines a span of text with certain formatting options. The following attributes are available: |
|                               | - leftmargin, which specifies the left margin in twips |
|                               | - rightmargin, which specifies the right margin in twips |
|                               | - indent, which specifies the left indent in twips |
|                               | - blockindent, which specifies a block indent in twips |
|                               | - leading, which specifies the leading in twips |
|                               | - tabstops, which specifies a comma-separated list of tab stops, each specified in twips |
| `<tab>`                       | Inserts a tab character, which advances to the next tab stop as defined with the `<textformat>` tag. |


## CSMTextSettings

In addition to the advanced text rendering tags discussed earlier in this chapter,
the rendering engine also supports a tag for modifying text fields.
The CSMTextSettings tag modifies a previously streamed DefineText, DefineText2, or DefineEditText tag.
The CSMTextSettings tag turns advanced anti-aliasing on or off for a text field,
and can also be used to define quality and options.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | Tag type = 74 |
| TextID                    | UI16              | 8+  | ID for the DefineText, DefineText2, or DefineEditText to which this tag applies. |
| UseFlashType              | UB[2]             | 8+  | 0 = use normal renderer.<br /> 1 = use advanced text rendering engine. |
| GridFit                   | UB[3]             | 8+  |  |
| Reserved                  | UB[3]             | 8+  | Must be 0. |
| Thickness                 | F32               | 8+  | The thickness attribute for the associated text field. Set to 0.0 to use the default (anti-aliasing table) value. |
| Sharpness                 | F32               | 8+  | The sharpness attribute for the associated text field. Set to 0.0 to use the default (anti-aliasing table) value. |
| Reserved                  | UI8               | 8+  | Must be 0. |

GridFit

- 0 = Do not use grid fitting.
    AlignmentZones and LCD sub-pixel information will not be used.
- 1 = Pixel grid fit. Only supported for left-aligned dynamic text.
    This setting provides the ultimate in advanced anti-aliased text readability, with crisp letters aligned to pixels.
- 2 = Sub-pixel grid fit. Align letters to the 1/3 pixel used by LCD monitors.
    Can also improve quality for CRT output.


The Thickness and Sharpness fields are interpretations of the CSM parameters,
applied to a particular text field.
The thickness and sharpness setting will override the default CSM setting for that text field.

The CSM parameters, at render time, are computed from the thickness and sharpness:

```js
outsideCutoff = (0.5f * sharpness - thickness) * fontSize;
insideCutoff = (-0.5f * sharpness - thickness) * fontSize;
```

Using the font size in the cutoff calculations results in linear scaling of CSM parameters,
and linear scaling tends to be a poor approximation when significant scaling is applied.
When a text field will scale, it is usually better to use the default table or provide your own anti- aliasing table.

## DefineFont4

DefineFont4 supports only the new Flash Text Engine. The storage of font data for embedded fonts is in CFF format.

The minimum file format version is SWF 10.

(訳: 省略)

