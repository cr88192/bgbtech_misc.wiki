Packed Fixed Vector
* Intended to simplify CBR use-case.
* Aim is high speed.
* Uses 8x8 pixel blocks.

Design will use a bitstream (LSB first).
* However, entropy coding will not be used.

Will encode blocks as a series of spans.
* Span will encode the number of blocks
** 4 bits: 0-7=1-8 blocks
*** 8-14(+4b): Encodes up to 112 blocks
*** 15(+12b): Encodes up to 4096 blocks.
* Span will encode the color-vector and block type.

Block Type
* 2 bits: Chroma Interpolation
** 0=Flat (YUVD), 1=4:2:0 (YUVDyuv), 2=4:2:2 (YUVDyuv), 3=4:4:4 (YUVDyuv)
* 3 bits: Color Vector Type
** 0=Abs YUV=16:16:16, Dyuv=16
** 1=Abs YUV=10:10:10, Dyuv=10
** 2=Abs YUV=8:8:8, Dyuv=8
** 3=Abs YUV=6:5:5, Dy=6, Duv=5
** 4=None, No Color Vector
** 5=Delta YUV=6:5:5, Dy=6, Duv=5
** 6=Delta YUV=8:8:8, Dyuv=8
** 7=Delta YUV=10:10:10, Dyuv=10
* 3 bits: Block Type
** 0=Flat (0 bits), Color=YUV
** 1=2x2x2 (8 bits)
** 2=2x4x2 (16 bits)
** 3=4x4x2 (32 bits)
** 4=8x4x2 (64 bits)
** 5=4x8x2 (64 bits)
** 6=8x8x2 (128 bits)
** 7=8x8x3 (192 bits)
