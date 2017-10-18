
== FeLz32 ==

FELZ32: LZ in terms of 32-bit DWORDs

Structure consists of Tag DWORDs followed by runs of zero or more literal DWORDs.
The DWORDs for this compression format are stored in little-endian ordering.

Tag:
* Bits  0..15: md, Match Distance (DWORDs)
* Bits 16..22: ml, Match Length (DWORDs)
* Bits 23..29: rl, Raw Length (DWORDs)
* Bits 30..31: al, Type or Align

Cases:
* ml!=0:
**  md=distance
**  ml=length
**  mr=raw length
**  al=align (0=DWORD aligned, others: byte offset)
* ml==0, rl==0, al==0:
**  md==0: EOB
**  md!=0: Long run of raw DWORDs, md gives the raw length.
* Otherwise: Reserved

Distance is in terms of how many DWORDs back the match is relative to the current output position. The distance for a match may not be 0.

Align is relative to this position, and indicates how many bytes forward the match is.
* Distance=1 byte : md=1, al=3
* Distance=2 bytes: md=1, al=2
* Distance=3 bytes: md=1, al=1
* Distance=4 bytes: md=1, al=0 (1 DWORD)
* Distance=5 bytes: md=2, al=3
* Distance=6 bytes: md=2, al=2
* Distance=7 bytes: md=2, al=1
* Distance=8 bytes: md=2, al=0 (2 DWORDs)
