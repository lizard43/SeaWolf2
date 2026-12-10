# Sea Wolf II — Development Remnants

December 9, 2026 · v20261209-0001

## Scope

Original DNA software first. Re-examine shipped ROMs for host development residue, motivated by the Extra Inning source fragments and recent Demons & Dragons and Ten Pin Deluxe investigations. This pass reads the original ZIP, not an assembled replacement.

## Binary Scan

All four 2048-byte members of `roms/original/seawolf2.zip` were decompressed, scanned individually and joined in X1–X4 order. Every member sums to $FF modulo 256. ASCII runs of at least five bytes were enumerated; the joined image was additionally checked for runs of at least eight bytes. Literal runs of three or more dollar signs, --> and <-- were absent.

| Member | CPU range | Additive sum |
|---|---|---|
| sw2x1.bin | $0000–$07FF | $FF |
| sw2x2.bin | $0800–$0FFF | $FF |
| sw2x3.bin | $1000–$17FF | $FF |
| sw2x4.bin | $1800–$1FFF | $FF |

Printable candidates include $00CA (repeated $55), $0CE6 (repeated $33), $0D4F (printable binary table), $119F–$1350 (font patterns), $1370 (SEAWOLF@II), and $1AE7–$1FB3 (localized game text region). The existing source classifies all reachable native code and 2,761 bytes of intentional data. Checksum filler at $0015, $0ACA, $1385 and $1FFF; erased tail $1FB4–$1FFE; six unused font slots $1203–$123E.

## Residual Development Assets

![Residual explosion patterns](../images/residual-explosion-patterns.svg)

The original source reconstruction identifies the following:

- `UNUSED_LARGE_HIT_PATTERN_TAIL`: two four-byte rows after the 13-row large hit descriptor, extending it to 15 rows. Active frames use 13, 10, 7, 4 and 2 rows; their masks are exact prefixes.
- `UNUSED_MEDIUM_HIT_PATTERN_12_ROWS`: complete 26-byte descriptor ($1044–$105D), including width 2 and height 12. Active frames at $105E, $1072, $1080 and $108A use 9, 6, 4 and 2 rows, exact prefixes of the unused descriptor.
- Bitmap padding labels at $1144, $115E and $116F remain classified separately.

Large unused tail bytes: `03 FC CC 00 00 9F 88 00`.

Medium unused descriptor: `02 0C 08 00 0C 40 0E 80 3F 00 1F 88 0F DC 07 FE 03 FC 01 F8 00 FC 00 78 00 20`.

The SVG is a transparent-canvas rendering from the existing original-byte declarations, with dark bitmap backgrounds and amber extra rows. Master-pattern derivation is a plausible production workflow, not proof of a specific host tool or editing history. The entire medium descriptor is unselected; amber distinguishes only the rows absent from its longest selected derivative.

## Interpretation and Limits

The earliest known TERSE game in this research series has 11 kernel words and 21 native application words. No recognizable editor marker or ASCII source screen was identified in the fresh scan. This is not an exhaustive exclusion of host data: high-bit text, binary dictionary headers, host threaded pointers and alternate archives remain to be investigated against the 1979 host vocabulary.

No ROM, source assembly, build output or runtime was changed. No build or emulator run was performed in this documentation pass.

Reference: [reconstructed assembly](../src/seawolf2.asm), [existing project research](../README.md).
