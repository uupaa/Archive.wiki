# Appendix A: SWF Uncovered: A Simple SWF File Dissected

To write SWF files, you must be able to read and understand the raw bits and bytes. This appendix examines a simple, one-frame SWF file that contains only a rectangle.

Here is a hex dump of the SWF file:

```
000000      46 57 53 03  4F 00 00 00  78 00 05 5F  00 00 0F A0
000010      00 00 0C 01  00 43 02 FF  FF FF BF 00  23 00 00 00
000020      01 00 70 FB  49 97 0D 0C  7D 50 00 01  14 00 00 00
000030      00 01 25 C9  92 0D 21 ED  48 87 65 30  3B 6D E1 D8
000040      B4 00 00 86  06 06 01 00  01 00 00 40  00 00 00
```

A SWF file always begins with a header.
It describes the file version, the length of the file in bytes,
the frame size in twips (twentieths of a pixel),
frame rate in frames per second, and the frame count.

The types are defined in [Basic Data Types](./SWFBasicDataTypes).

## SWF File Header

The first three bytes are the standard signature for all SWF files. They are the ASCII values of the characters ‘F’ (or ‘C’), ‘W’, and ‘S’ in that order. The fourth byte indicates the version of the file.

```
0x46 -> F
0x57 -> W
0x53 -> S
0x03 -> 3
```

The next four bytes represent an unsigned 32-bit integer indicating the file size.
Here’s where it starts getting tricky and machine architecture gets involved.
The next four bytes are 0x4F000000 so that would imply that the file length is 1325400064 bytes,
a very large number which doesn’t make sense.
What we failed to do is swap all the bytes.

In SWF files, bytes are swapped whenever reading words and dwords such that a 32-bit value B1B2B3B4 is written as B4B3B2B1,
and a 16-bit value B1B2 is written as B2B1.
Single bytes are written unchanged since there is no bit-swapping.
The reason for this is the differences in storage and retrieval between the Mac and PC processors.

Reversing the bytes we can read the four bytes correctly and see that file is 79 bytes long.

```
0x4F000000 -> 0x0000004F -> 79
```

The next nine bytes represent a data structure used in the SWF format called a [Rectangle](./SWFBasicDataTypes#rect).

To understand these bytes, we need to look at the individual bits.

```
HEX   BIN
---------------
78 -> 0111 1000
00 -> 0000 0000
05 -> 0000 0101
5F -> 0101 1111
00 -> 0000 0000
00 -> 0000 0000
0F -> 0000 1111
A0 -> 1010 0000
00 -> 0000 0000
```

There are five fields in a rectangle structure: Nbits, Xmin, Xmax, Ymin, Ymax.
The unsigned Nbits field occupies the first five bits of the rectangle and indicates how long the next four signed fields are.

Another subtle point about the SWF file representation is that reading and writing bits is different from reading and writing words and dwords.
When reading and writing bits, no byte-swapping occurs.
This is because when Flash Player is reading an n-bit field,
it reads a byte at a time until it has read all n bits. Therefore, the next five
bits are read in order and evaluate to 15.

```
BIN      OCT
--------------
01111 -> 15
```

What if Nbit has a value of sixteen?
This is exactly the size of a word so do we read the following fields as words and swap bytes?
No. Fields described by bit size are always read a byte at a time.
No swapping, just read the next n bits in that order.


```
BIN                 OCT
-------------------------------
000000000000000 <     0 = Xmin
010101011111000 < 11000 = Xmax
000000000000000 <     0 = Ymin
001111101000000 <  8000 = Ymax
```

For the header,
the rectangle is used to store the file dimensions with Xmax corresponding to
the file width and Ymax corresponding to the file height, both in twips.
In SWF format, a twip is a twentieth of a pixel,
so if we convert to pixels,
we see that our file is 550 x 400.

Now we have looked at all of the fields of the rectangle and evaluated them,
but what about those last seven bits which are all 0s?
Those bits are filled with 0s so that the structure aligns to a byte boundary.

```
BIN
----------------------
0000000 = padding bits
```

After the end of any structure,
if the structure does not completely fill up its last byte,
then that last byte is filled with 0s to keep the next item byte aligned.
So if the next item is a word or dword,
you can read it as such and not worry about being in the middle of a byte.
In this case, only one bit in the last byte is used so the last seven bits are filled with 0s.

Next in the header is the frame rate.
It is supposed to be stored as a 16-bit integer,
but the first byte (or last depending on how you look at it) is completely ignored.
So the frame rate is 12 fps.

```
0x000C -> 0x0C00 -> 0x0C -> 12 = frame rate
```

Next is the frame count, which is also a 16-bit integer. So the frame count is 1.

```
0x0100 -> 0x0001(byte swapping) -> 1 = frame count
```

Now we are finished with the header. After the header is a series of tagged data blocks. Here is a description of a tag (this is simplifying somewhat; byte swapping is necessary):

[RECORDHEADER (short)](SWFTagFormat#recordheader-short)
[RECORDHEADER (long)](SWFTagFormat#recordheader-long)

There are two types of tags: the short and long tag header.
Regardless of which case you have,
you begin by looking at the first word.

```
0x4302 -> 0x0243 -> 0000 0010 0100 0011
```

The first 10 bits of the tag are the unsigned tag type.
The tag type indicates what type of data is to follow in the body of the data block to follow.
In this case, the value of the tag type is 9, which corresponds to a SetBackgroundColor block.
The last six unsigned bits of the tag header indicate the length of the data block to follow if it is 62 bytes or less.
If the length of the data block is more than 62 bytes, then this field has all 1s and the length is indicated in the following dword.
For the tag we are looking at, the field does not have all 1s, so it does indicate the actual length which is 3 bytes.

```
BIN          OCT
------------------------------------------------------------
0000001001 = 9 = SetBackgroundColor000011 = 3 = body length
```

Since we know that the length of the body is 3 bytes,
let’s take a look at it.
A SetBackgroundColor tag only contains the 3-byte RGB color description so we evaluate it as such.
A color is its own 3-byte data type so there is no byte swapping.

```
HEX
0XFFFFFF = white
```

The next tag is a long tag and is a DefineShape tag.

```
HEX                 BIN
----------------------------------------
0xBF00 -> 0x00BF -> 0000 0000 1011 1111
```

0000000010 = 2 = DefineShape

111111 = 63 = body length (indicates that the body length value is in the next dword)

```
HEX                         OCT
--------------------------------------
0x23000000 -> 0x00000023 -> 35 = body length
```

Here is the file description of [DefineShape](./SWFShapeTag#defineshape).

The body of a DefineShape is composed of an unsigned 16-bit character ID,
a rectangle defining the bounds for the shape,
and a SHAPEWITHSTYLE structure which contains shape information.

0x0100 -> 0x0001 -> 1 = shape ID

Now the Rect, which defines the boundaries:

```
HEX   BIN
-----------------------------------
70 -> 0111 0000
FB -> 1111 1011
49 -> 0100 1001
97 -> 1001 0111
0D -> 0000 1101
0C -> 0000 1100
7D -> 0111 1101
50 -> 0101 0000
```

```
HEX     OCT
-------------------
01110 = 14 = Nbits
```

```
00011111011010 = 2010 = Xmin /20 to covert to pixels from twips     100.5
01001100101110 = 4910 = Xmax                                        245.5
00011010000110 = 1670 = Ymin                                         83.5
00111110101010 = 4010 = Ymax                                        200.5
000 = fill bits
```

The following table describes the [SHAPEWITHSTYLE](SWFShape#shapewithstyle) structure:

A fill style array itself has three fields.
The first field is an 8-bit integer count which indicates how many fill styles are in the array.
This count works similar to the tag’s length field in that if it is all 1s,
you have to look at the next 16 bits to get the actual length.
Here is the file description:

[FILLSTYLEARRAY](./SWFShape#fillstylearray)

In this case, the 8-bit count is equal to 0 so there is nothing to follow it.

```
0x00 = 0 = FillStyleCount -> This is the end of the fill style array because it has no elements
```

A line style array is exactly the same as a fill style array except it stores line styles.
Here is the file description:


[LINESTYLEARRAY](./SWFShape#linestylearray)

```
HEX
---------------------------------------------------------------------
0x01 = 1 = LineStyleCount -> So there is one line style in the array.
```

A line style has two parts,
an unsigned 16-bit integer indicating the width of a line in twips, and a color.
Here is the file description:

[LINESTYLE](./SWFShape#linestyle)

The color in this case is a 24-bit RGB, but if we were doing a DefineShape3,
it would be a 32- bit RGBA where alpha is the opacity of the color.

```
0x1400 -> 0x0014 = 20 = width = 1pixel
0x000000 = RGB = black
```

Back to the ShapeWithStyle, the NumFillBits field is 4 bits, as is the NumLineBits.

```
0x0 = 0 = NumFillBits
0x1 = 1 = NumLineBits
```

Now for the array of shape records.
The following four tables describe the four types of shape records.
Here are the file descriptions:


(訳: 省略)


ENDSHAPERECORD defines the end of the shape record array.
STYLECHANGERECORD defines changes in line style, fill style, position, or a new set of styles.
STRAIGHTEDGERECORD and CURVEDEDGERECORD define a straight or curved edge, respectively.
The first bit in a shape record is a type flag. A 0 corresponds to a non-edge record, and a 1 corresponds to an edge record.
Looking at the first bit of our first shape record, we see that it is not an edge record.
Now we must look at the next five bits which are all flags that tell us what is to follow.
If all of the five bits are 0, then that is a type0 shape record and defines the end of the array of shape records.

```
Hex   BIN
-------------------
25 -> 0010 0101
C9 -> 1100 1001
92 -> 1001 0010
0D -> 0000 1101
21 -> 0010 0001
```

0 = 0 = non edge record

```
01001 = 5 flags line style flag is true, and move to flag is true
```

Since the move to flag is true, the next five bits are the MoveBits field.
This value is 14 so the next two fields which are the MoveDeltaX,
and the MoveDeltaY are of size 14. These are unsigned numbers.

```
01110          = MoveBits
01001100100100 = 4900 (twips) = 245 pixels = MoveDeltaX
00011010010000 = 1680 = 84 pixels = MoveDeltaY
```

Since the line style flag is true,
the next field is a NumLineBits = 1 bit field representing the line style.
This field is equal to 1.
This means that the line style for the line to follow is the first one in the line style array.

```
1 = 1 = line style
```

Now for the rest of the shape records:

```
HEX
---------------------------------
ED  -> 1110 1101
48  -> 0100 1000
87  -> 1000 0111
65  -> 0110 0101
30  -> 0011 0000
3B  -> 0011 1011
6D  -> 0110 1101
E1  -> 1110 0001
D8  -> 1101 1000
B4  -> 1011 0100 
00  -> 0000 0000
00  -> 0000 0000
```

The next shape record begins with a 1, so it is an edge record.
The next bit indicates if it is a straight or curved edge. It is a 1, which stands for a straight edge. The next four bits indicate the size of any delta fields which follow. The formula for the NumBits value is 2 + whatever the value of that 4-bit field. In this case, the value of NumBits is 13. Following the NumBits field is a 1-bit line flag. This indicates whether the line being described is a general line or horizontal/vertical line. The value of 0 corresponds to a hor/vert line, so the next bit is a VertLineFlag field and indicates whether the line is horizontal or vertical. The value of the bit is 1 which corresponds to a vertical line. The next field for a vertical line is the signed DeltaY field which is nbits = 13 bits long. The value corresponds to
116 pixels. That is the end of the shape record.

```
1 = 1 = edge record
1 = 1 = straight edge
1011 = 11+2 = 13 =NumBits
0 = 0 = hor/vert line
1 = 1 = vertical line
```

```
0100100010000 = 2320 twips = 116 pixels = DeltaY The next three records are very similar to the last one:
1 = 1 = edge record
1 = 1 = straight edge
1011 = 11 + 2 = 13 = NumBits
0 = 0 = hor/vert line
0 = 0 = horizontal line
1010011000000 = -2880 twips (2’s complement number) = -144 pixels = DeltaX
1 = 1 = edge record
1 = 1 = straight edge
1011 = 11 + 2 = 13 = NumBits
0 = 0 = hor/vert line
1 = 1 = vertical line
1011011110000 = -2320 twips = -116 pixels = DeltaY
1 = 1 = edge record
1 = 1 = straight edge
1011 = 11 + 2 = 13 = NumBits
0 = 0 = hor/vert line
0 = 0 = horizontal line
0101101000000 = 2880 twips = 144 pixels = DeltaX
```

Finally, the last shape record begins with a 0 which means it is not an edge record. Furthermore, all of its flag bits are equal to 0, which means that it is the last shape record and we are through with our shape record array.

```
0 = 0 = non-edge record
000000 = flags (since they are all 0, this is the end of the shape record array
```

Since we are done with our structure, we must now fill our last byte with 0s to keep byte alignment.

```
000000 = padding bits so that the record aligns on a byte boundary
```

We are also done with our shape with style since the shape record array is the last element of the shape with style. Since we are already byte aligned, we can go on to our next tagged data block.
The Tag type of the block is equal to 26 which corresponds to a PlaceObject2. The length field has a value of 6 so the length of the data block is 6 bytes.

```
0x8606 -> 0x0686 -> 0000 0110 1000 0110
0000011010 = 26 = tag type = PlaceObject2
000110 = 6 = length

HEX    BIN
------------------------------
06  -> 0000 0110
01  -> 0000 0001
00  -> 0000 0000
01  -> 0000 0001
00  -> 0000 0000
00  -> 0000 0000
```

Here is the file description of the [PlaceObject2](./SWFDisplayListTag#placeobject2).

The first eight bits of the body are all flags indicating what is to follow. A 1 in the sixth bit indicates that the body has a transform matrix, and the 1 in the seventh bit indicates that the object to be placed has a character ID.

```
00000110 -> body has a transform matrix and object has a character ID
```

Following the flags is a 16-bit unsigned integer which indicates the depth of the character. In this case, the depth
is 1, which makes sense since the rectangle is the only object in the file.

```
0x0100 -> 0x0001 -> depth = 1
```

Since the object has a character ID, the next field in the body is the unsigned 16-bit ID. Since the rectangle is the only object in the file, the ID of the rectangle is 1.

```
0x0100 -> 0x0001 -> character ID = 1
```

The final field for this PlaceObject2 is the transform matrix. Here is the file description:

[Matrix record](./SWFBasicDataTypes#matrix-record)

Since this shape has no transform information, the matrix is empty. All of its flag bits have values of zero. This is not super efficient but it is valid.

```
0x00 -> completely empty matrix with leftover bits filled
```

Since we are done with our PlaceObject2, let’s take a look at our next tag.

```
0x4000 -> 0x0040 -> 0000 0000 0100 0000
```

```
Tag type = 1 = ShowFrame length = 0
```

We see that the tag is an instruction to show the frame. A ShowFrame has no body. Its length is 0, so we move on to the next tag.

```
0x0000 0x0000 0000 0000 0000 0000
```

```
Tag type = 0 = end length = 0
```

We have reached the end tag which signals the end of our SWF file.

