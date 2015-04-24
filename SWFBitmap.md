# Bitmaps

The SWF file format specification supports a variety of bitmap formats.
All bitmaps are compressed to reduce file size.
Lossy compression, best for imprecise images such as photographs,
is provided by JPEG bitmaps; lossless compression,
best for precise images such as diagrams, icons,
or screen captures, is provided by ZLIB bitmaps.
Both types of bitmaps can optionally contain alpha channel (opacity) information.

The JPEG format, officially defined as ITU T.81 or ISO/IEC 10918-1,
is an open standard developed by the Independent Joint Photographic Experts Group.
The JPEG format is not described in this document.
For general information on the JPEG format, see JPEG at www.jpeg.org/.
For a specification of the JPEG format,
see the International Telecommunication Union at www.itu.int/ and search for recommendation T.81.
The JPEG data in SWF files is encoded using the JPEG Interchange Format specified in Annex B.
Flash Player also understands the popular JFIF format, an extension of the JPEG Interchange Format.

In all cases where arrays of non-JPEG pixel data are stored in bitmap tags,
the pixels appear in row-major order,
reading like English text,
proceeding left to right within rows and top to bottom overall.

## DefineBits

This tag defines a bitmap character with JPEG compression. It contains only the JPEG compressed image data (from the Frame Header onward). A separate JPEGTables tag contains the JPEG encoding data used to encode this image (the Tables/Misc segment).

Note: Only one JPEGTables tag is allowed in a SWF file, and thus all bitmaps defined with DefineBits must share common encoding tables.

The data in this tag begins with the JPEG SOI marker 0xFF, 0xD8 and ends with the EOI marker 0xFF, 0xD9. Before version 8 of the SWF file format, SWF files could contain an erroneous header of 0xFF, 0xD9, 0xFF, 0xD8 before the JPEG SOI marker.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 6 |
| CharacterID               | UI16              | 1+  | ID for this character |
| JPEGData                  | UI8[image data size] | 1+ | JPEG compressed image |

## JPEGTables

This tag defines the JPEG encoding table (the Tables/Misc segment) for all JPEG images defined using the DefineBits tag.
There may only be one JPEGTables tag in a SWF file.

The data in this tag begins with the JPEG SOI marker 0xFF, 0xD8 and ends with the EOI marker 0xFF, 0xD9.
Before version 8 of the SWF file format, SWF files could contain an erroneous header of 0xFF, 0xD9, 0xFF, 0xD8 before the JPEG SOI marker.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 8 |
| JPEGData                  | UI8[encoding data size] | 1+ | JPEG encoding table |

## DefineBitsJPEG2

This tag defines a bitmap character with JPEG compression.
It differs from DefineBits in that it contains both the JPEG encoding table and the JPEG image data.
This tag allows multiple JPEG images with differing encoding tables to be defined within a single SWF file.

The data in this tag begins with the JPEG SOI marker 0xFF,
0xD8 and ends with the EOI marker 0xFF, 0xD9.
Before version 8 of the SWF file format,
SWF files could contain an erroneous header of 0xFF, 0xD9, 0xFF, 0xD8 before the JPEG SOI marker.

In addition to specifying JPEG data,
DefineBitsJPEG2 can also contain PNG image data and non-animated GIF89a image data.

- If ImageData begins with the eight bytes 0x89 0x50 0x4E 0x47 0x0D 0x0A 0x1A 0x0A,
    the ImageData contains PNG data.
- If ImageData begins with the six bytes 0x47 0x49 0x46 0x38 0x39 0x61,
    the ImageData contains GIF89a data.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 2+  | TagType = 21 |
| CharacterID               | UI16              | 2+  | ID for this character |
| ImageData                 | UI8[data size]    | 2+, 8+ | Compressed image data in either JPEG(SWF 2+), PNG(SWF 2+), GIF89a format(SWF 8+) |

## DefineBitsJPEG3

This tag defines a bitmap character with JPEG compression.
This tag extends DefineBitsJPEG2, adding alpha channel (opacity) data.
Opacity/transparency information is not a standard feature in JPEG images,
so the alpha channel information is encoded separately from the JPEG data,
and compressed using the ZLIB standard for compression.
The data format used by the ZLIB library is described by Request for Comments (RFCs) documents 1950 to 1952.

The data in this tag begins with the JPEG SOI marker 0xFF, 0xD8 and ends with the EOI marker 0xFF, 0xD9.
Before version 8 of the SWF file format,
SWF files could contain an erroneous header of 0xFF, 0xD9, 0xFF, 0xD8 before the JPEG SOI marker.

In addition to specifying JPEG data,
DefineBitsJPEG2 can also contain PNG image data and non-animated GIF89a image data.

- If ImageData begins with the eight bytes 0x89 0x50 0x4E 0x47 0x0D 0x0A 0x1A 0x0A, the ImageData contains PNG data.
- If ImageData begins with the six bytes 0x47 0x49 0x46 0x38 0x39 0x61, the ImageData contains GIF89a data.

If ImageData contains PNG or GIF89a data,
the optional BitmapAlphaData is not supported.

The minimum file format version for this tag is SWF 3.
The minimum file format version for embedding PNG of GIF89a data is SWF 8.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 35 |
| CharacterID               | UI16              | 3+  | ID for this character. |
| AlphaDataOffset           | UI32              | 3+  | Count of bytes in ImageData. |
| ImageData                 | UI8[data size]    | 3+, 8+ | Compressed image data in either JPEG(SWF 3+), PNG(SWF 3+), GIF89a format(SWF8+) |
| BitmapAlphaData           | UI8[alpha data size] | 3+ | ZLIB compressed array of alpha data. Only supported when tag contains JPEG data. One byte per pixel. Total size after decompression must equal (width * height) of JPEG image. |

## DefineBitsLossless

Defines a lossless bitmap character that contains RGB bitmap data compressed with ZLIB.
The data format used by the ZLIB library is described by Request for Comments (RFCs) documents 1950 to 1952.

Two kinds of bitmaps are supported.
Colormapped images define a colormap of up to 256 colors,
each represented by a 24-bit RGB value,
and then use 8-bit pixel values to index into the colormap.
Direct images store actual pixel color values using 15 bits (32,768 colors) or 24 bits (about 17 million colors).


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 2+  | TagType = 20 |
| CharacterID               | UI16              | 2+  | ID for this character |
| BitmapFormat              | UI8               | 2+  | Format of compressed data: 3 = 8-bit colormapped image 4 = 15-bit RGB image, 5 = 24-bit RGB image |
| BitmapWidth               | UI16              | 2+  | Width of bitmap image |
| BitmapHeight              | UI16              | 2+  | Height of bitmap image |
| BitmapColorTableSize      | If BitmapFormat = 3 UI8; Otherwise absent | 2+ | This value is one less than the actual number of colors in the color table, allowing for up to 256 colors. |
| ZlibBitmapData            | If BitmapFormat = 3, COLORMAPDATA If BitmapFormat = 4 or 5, BITMAPDATA | 2+ | ZLIB compressed bitmap data |

The COLORMAPDATA and BITMAPDATA structures contain image data.
These structures are each compressed as a single block of data.
Their layouts before compression follow.

Note: Row widths in the pixel data fields of these structures must be rounded up to the next 32-bit word boundary.
For example, an 8-bit image that is 253 pixels wide must be padded out to 256 bytes per line.
To determine the appropriate padding,
make sure to take into account the actual size of the individual pixel structures;
15-bit pixels occupy 2 bytes and 24-bit pixels occupy 4 bytes (see PIX15 and PIX24).

## COLORMAPDATA

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| ColorTableRGB             | RGB[color table size] | ? | Defines the mapping from color indices to RGB values. Number of RGB values is BitmapColorTableSize + 1 |
| ColormapPixelData         | UI8[image data size] | ?  | Array of color indices. Number of entries is BitmapWidth * BitmapHeight, subject to padding (see note preceding this table). |

## BITMAPDATA

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| BitmapPixelData           | If BitmapFormat = 4, PIX15[image data size] If BitmapFormat = 5, PIX24[image data size] | ? | Array of pixel colors. Number of entries is BitmapWidth * BitmapHeight, subject to padding (see note above). |

## PIX15

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Pix15Reserved             | UB[1]             | ?   | Always 0    |
| Pix15Red                  | UB[5]             | ?   | Red value   |
| Pix15Green                | UB[5]             | ?   | Green value |
| Pix15Blue                 | UB[5]             | ?   | Blue value  |

## PIX24

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Pix24Reserved             | UI8               | ?   | Always 0    |
| Pix24Red                  | UI8               | ?   | Red value   |
| Pix24Green                | UI8               | ?   | Green value |
| Pix24Blue                 | UI8               | ?   | Blue value  |

## DefineBitsLossless2

DefineBitsLossless2 extends DefineBitsLossless with support for opacity (alpha values).
The colormap colors in colormapped images are defined using RGBA values,
and direct images store 32-bit ARGB colors for each pixel.
The intermediate 15-bit color depth is not available in DefineBitsLossless2.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 36 |
| CharacterID               | UI16              | 3+  | ID for this character |
| BitmapFormat              | UI8               | 3+  | Format of compressed data 3 = 8-bit colormapped image 5 = 32-bit ARGB image |
| BitmapWidth               | UI16              | 3+  | Width of bitmap image |
| BitmapHeight              | UI16              | 3+  | Height of bitmap image |
| BitmapColorTableSize      | If BitmapFormat = 3, UI8; Otherwise absent | 3+ | This value is one less than the actual number of colors in the color table, allowing for up to 256 colors. |
| ZlibBitmapData            | If BitmapFormat = 3, ALPHACOLORMAPDATA If BitmapFormat = 4 or 5, ALPHABITMAPDATA | 3+ | ZLIB compressed bitmap data |

The COLORMAPDATA and BITMAPDATA structures contain image data.
These structures are each compressed as a single block of data.
Their layouts before compression follow.

Note: Row widths in the pixel data field of ALPHACOLORMAPDATA must be rounded up to the next 32-bit word boundary.
For example, an 8-bit image that is 253 pixels wide must be padded out to 256 bytes per line.
Row widths in ALPHABITMAPDATA are always 32-bit aligned because the ARGB structure is 4 bytes.

## ALPHACOLORMAPDATA

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| ColorTableRGB             | RGBA[color table size] | ? | Defines the mapping from color indices to RGBA values. Number of RGBA values is BitmapColorTableSize + 1. |
| ColormapPixelData         | UI8[image data size]  |  ? | Array of color indices. Number of entries is BitmapWidth * BitmapHeight, subject to padding (see note preceding this table). |

## ALPHABITMAPDATA

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| BitmapPixelData           | ARGB[image data size] | ? | Array of pixel colors. Number of entries is BitmapWidth * BitmapHeight. The RGB data must already be multiplied bythe alpha channel value. |

## DefineBitsJPEG4

This tag defines a bitmap character with JPEG compression. This tag extends DefineBitsJPEG3, adding a deblocking parameter. While this tag also supports PNG and GIF89a data, the deblocking filter is not applied to such data.

The minimum file format version for this tag is SWF 10.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 10+ | TagType = 90 |
| CharacterID               | UI16              | 10+ | ID for this character. |
| AlphaDataOffset           | UI32              | 10+ | Count of bytes in ImageData |
| DeblockParam              | UI16              | 10+ | Parameter to be fed into the deblocking filter. The parameter describes a relative strength of the deblocking filter from 0-100% expressed in a normalized 8.8 fixed point format |
| ImageData                 | UI8[data size]    | 10+ | Compressed image data in either JPEG, PNG, or GIF89a format |
| BitmapAlphaData           | UI8[alpha data size] | 10+ | ZLIB compressed array of alpha data. Only supported when tag contains JPEG data. One byte per pixel. Total size after decompression must equal (width * height) of JPEG image |
