# BmpRle24Berth

[配布ZIPをダウンロード](./BmpRle24Berth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Reversible conversion of a narrow, dense IBM OS/2 2.x true-color
RLE24 bitmap to an ordinary Windows 24-bit BI_RGB BMP.
The numeric B,G,R sample codes and bottom-up scanline positions are
retained exactly, with the original physical run/literal packet layout
recoverable from a receipt. No palette conversion, color quantization,
delta interpretation, or pixel filling.

日本語 README.ja.md（配布ZIP内: README.ja.md） · Verification（配布ZIP内: docs/verification.md） · [MIT](LICENSE)

## Why

A normal synthetic 5×3 OS/2 BMP with a 64-byte DIB, compression code 4
(BCA_RLE24), 24-bit BGR run and literal records and fully covered rows
was refused by Pillow 13.0.0 with "Unsupported BMP compression (4)".
An independent ordinary BI_RGB 24-bit bitmap made from the same
color model opened and matched all 15 RGB pixels. This is one
reader/version compatibility gap, not an assertion that valid OS/2
bitmaps are inherently invalid.

This tool targets existing dense true-color RLE24, reconstructs a
normal uncompressed BMP without changing color values or row layout,
and preserves enough physical control information to reconstruct the
source exactly. Generic image editing/export is already possible when
a reader understands the source. The distinctive operation is this
specific legacy RLE24-to-ordinary-BMP mapping and inverse. RleGapBerth
generates/optimizes indexed RLE4/8 packets, including sparse profiles;
BmpMaskBerth handles 32-bit mask/byte lanes. Neither performs this
dense 24-bit OS/2 packet restoration workflow.

## Run

Python 3.10+ standard library only, free, offline; no additional packages,
network, account or fees needed for conversion.

~~~sh
python3 -B bmp_rle24_berth.py inspect examples/case-01/source.bmpdata
python3 -B bmp_rle24_berth.py convert examples/case-01/source.bmpdata fixed.bmp receipt.json --accept-os2-bgr
python3 -B bmp_rle24_berth.py restore fixed.bmp receipt.json original.bmpdata
~~~

The flag explicitly confirms the known OS/2 BGR byte-order provenance
of the input, rather than inferring RGB/BGR from pixels. Open normal
fixed.bmp in your image application. Source examples are archived as
.bmpdata, normal candidates .bmp and independent reference grids .ppm.
Inspect is read-only. Outputs must be fresh and different paths, with
no overwriting. Exit 0 READY/PASS/RESTORED, exit 2 HOLD or I/O error.
Receipt hashes are restoration/reproducibility records, not authentication
signatures. Keep the unchanged candidate plus its receipt.

## Supported profile

- Single BM bitmap, 14-byte on-disk file header, full 64-byte OS/2
  BITMAPINFOHEADER2, offset exactly 78, hotspot fields zero, 1 plane,
  24 bpp, ulCompression 4. Source cbSize accepts only 78 (the full
  header structure size per IBM documentation) or the exact file size
  (the observed file-length convention). Full compressed byte length
  cbImage must equal actual payload, regardless of that field.
- Width/height positive 1–4096, area ≤1,000,000 pixels. All resolution,
  palette, recording/rendering/extension/identifier fields zero; bottom-up
  BGR true color, no metadata, color table, alpha, icon, array or other
  variants. Ordinary static decorative images only; no physical, print,
  calibrated or industrial use.
- Encoded run: one nonzero count byte (1–255 pixels), followed by one
  three-byte BGR triple. Absolute literal: zero escape followed by
  COUNT in bytes (3,6,…,255), then COUNT BGR bytes and zero padding
  if COUNT odd. COUNT is not a pixel count in the RLE24 literal mode.
  All runs/literals fit the current scanline and cover it exactly.
- Intermediate rows end with EOL 00 00. Final full row may end
  with EOL then EOB 00 01, or direct EOB. Exactly one final EOB and
  no extra bytes. Delta, skipped pixels, early EOL/EOB, row crossing,
  nonzero literal padding, unknown or ambiguous records HOLD.
- Output: ordinary 40-byte Windows BITMAPINFOHEADER, BI_RGB
  compression 0, positive height (bottom-up), exact image/file size,
  zero newly generated DWORD row padding, no palette/metadata.
- Source ≤6,100,000 bytes; candidate ≤3,020,000 bytes; receipt
  ≤5,000,000 bytes. Out-of-profile conditions are HOLD with no partial
  conversion. A valid unsupported file is not necessarily damaged.
  This is a bounded converter, not a general-purpose sanitizer.

## Exact proof and inverse

For a run n,B,G,R, the row obtains n copies of the BGR triple.
For an absolute packet, the next COUNT bytes are COUNT/3 consecutive
BGR triples; optional zero alignment byte is not a pixel component.
The fully written row therefore has exactly 3×width meaningful bytes.
The Windows BMP stores these same bytes in the same bottom-up order,
followed by zero bytes to reach the DWORD stride. Input compressed
literal padding and output raw row padding are separate concepts.

The receipt stores original cbSize, final-row EOL choice, and an exact
sequence of physical run control bytes and absolute escape/count bytes
by row (not source image bytes). The inverse traverses the validated
candidate rows. For each encoded run it verifies equal triples, writes
the run count and one triple. For each literal it writes escape/count
and exactly those bytes, plus the proved zero literal pad if needed.
EOL/EOB and known OS/2 header fields/lengths are reproduced. Source
and candidate have SHA-256/size identities; the inverse must reproduce
both the original bytes and canonical conversion/receipt. Source BGR
and display row order are invariant; color-managed appearance or
physical sizing are not guaranteed.

## Verification

Independent source packet-plan writer, scalar RLE24 decode, separately
constructed ordinary BMP expected bytes and P6 reference:
1,693 synthetic files, 2,401,207 pixels, 7,203,621 BGR payload bytes,
all 255 run counts, all 85 absolute byte counts, all four raw row
padding sizes and both cbSize/final-EOL choices (four combinations).
18,407 encoded runs, 10,022 absolute records, 6,994 source literal pad
bytes, 38,451 physical control bytes, 1,965,926 original bytes restored.
44 unsupported inputs and 24 altered receipt/candidate checks HOLD.
Three cases explicitly exercise width, height and pixel area limits.

Pillow 13.0.0, ImageMagick 7.1.1-43 Q16 (RGB8 output), and FFmpeg
7.1.6 (one static RGB24 frame, audio disabled) each compare 64
ordinary BI_RGB candidate/independent PPM pairs, 59,073 pixels each,
all RGB exactly match the known original model. Initial unsupported
source is not re-input; HOLD inputs are not opened by native readers.
All examples are original synthetic stationary abstract color grids.
See verification（配布ZIP内: docs/verification.md） for primary sources, exact
scope and version results.

~~~sh
sh tests/verify_release.sh
python3 -B tests/native.py examples pillow-replay.json pillow
python3 -B tests/native.py examples imagemagick-replay.json imagemagick
python3 -B tests/native.py examples ffmpeg-replay.json ffmpeg 32
~~~

Optional installed readers are only needed for native verification.
A subsequent FFmpeg invocation continues from recorded completed normal
pairs. Unexpected difference or refusal stops that route.
