# qrcode

Pure-Blood QR Code encoder (ISO/IEC 18004): byte mode, versions 1–10,
error-correction levels L/M/Q/H, automatic smallest-version selection,
module matrix plus SVG and terminal renderers.

**Status:** `alpha` (early / foundational subset) · `caps: []` · zero `unsafe` · zero FFI

## Quick start

```blood
fn make_svg(text: str) -> str fails { qrcode.Error } {
    let code = qrcode.encode_text(text, qrcode.Level.M)?
    code.to_svg(8, 4)?
}

fn make_matrix(data: [u8]) -> qrcode.Code fails { qrcode.Error } {
    qrcode.encode(data, qrcode.Level.Q)?
}
```

Callers own all I/O. `encode` takes payload bytes as `[u8]`;
`encode_text` encodes the string's UTF-8 bytes. The returned `Code`
carries `version`, `size`, `level`, chosen `mask`, and row-major
`modules: Vec<bool>` (true is dark, no quiet zone). `Code.get(x, y)`
reads one module; `Code.to_svg(scale, border)` and
`Code.to_terminal(border)` render with a quiet zone.

## Supported vs Missing

| Area | Status | Notes |
|---|---|---|
| Byte mode | Supported | 8-bit character count (versions 1–9), 16-bit (version 10); UTF-8 via `encode_text`, no ECI segment |
| Versions 1–10 | Supported | Smallest fitting version chosen automatically; `encode_at_version` forces one |
| Error correction L/M/Q/H | Supported | Reed–Solomon over GF(256), block interleaving, format and version information |
| Mask selection | Supported | All 8 masks scored with the ISO penalty rules (runs, 2×2 blocks, 1:1:3:1:1 patterns, dark proportion) |
| SVG output | Supported | Standalone document string, integer scale 1–64, quiet zone 0–16 modules |
| Terminal output | Supported | Two-character cells (`██`), quiet zone 0–16 modules |
| Numeric / alphanumeric / kanji modes | Missing | Byte mode only; digits and uppercase text use more space than optimal |
| Versions 11–40 | Missing | Payload cap is 271 bytes (version 10, level L) |
| Micro QR | Missing | No M1–M4 symbols |
| ECI / structured append / FNC1 | Missing | No mode segments beyond byte data |
| Decoding | Missing | Encoder only; no image input or error correction of scanned codes |
| PNG / raster output | Missing | Render `modules` yourself, or use the SVG string |

## Built-in safety limits

- `MAX_INPUT` (271 bytes), `MAX_VERSION` (10), `MIN_VERSION` (1)
- `MAX_SCALE` (64), `MAX_BORDER` (16) for renderers
- Empty input, oversized input, out-of-range version, and invalid
  render parameters fail with typed `qrcode.Error` variants
  (`Empty`, `TooLong { len, max }`, `InvalidVersion { version }`,
  `InvalidRender { scale, border }`); nothing traps on caller input
- No host access: `caps: []`, no file, network, clock, or environment use

## Verification

`qrcode_tests.blood` pins FNV-1a hashes of full module matrices for
10 payloads across all four levels and versions 1–10 (including a
271-byte version-10 symbol and UTF-8 Chinese text). Reference
matrices were produced by an independent Python implementation of the
same algorithm; its data/ECC codewords were cross-checked by decoding
matrices from the `qrcode` Python library, and its mask penalty
scores against `segno`'s ISO `evaluate_mask`. Note: `segno` inserts
an extra `0x00` pad byte when the bit stream ends byte-aligned after
the terminator, so its matrices differ from this package (and from
`qrcode`) in those cases; both forms decode, this package follows
the standard pad sequence (`0xEC`, `0x11`, …).
