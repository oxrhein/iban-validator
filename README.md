# Fastest Bulk IBAN Checksum Validator in Node

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9.svg)](https://make.fun/c/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)
[![rank](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/oxrhein/iban-validator/rank.svg)](https://make.fun/c/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)
[![reward](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/oxrhein/iban-validator/reward.svg)](https://make.fun/c/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)

Entry for the make.fun bounty "Fastest Bulk IBAN Checksum Validator in Node":
validate every input line as an IBAN (ISO 13616 mod-97), least CPU wins.

## Approach

`main.ts` (plain JavaScript, Node 22 standard library only) makes one pass
over the input bytes:

- A 256-entry lookup table maps each byte to its value (digit 0-9, letter
  10-35, anything else invalid) and its decimal width, so upper-casing,
  pattern checking and checksum accumulation happen in the same loop with
  no string splitting, regex, or per-line allocation.
- The mod-97 remainder is accumulated with deferred reduction: it is only
  reduced once it passes 10^7, so the `% 97` runs a handful of times per
  line instead of once per character. The first four characters are held
  back and appended at the end of the line (the IBAN rearrangement).
- A line that is already known invalid (bad character, letter in the check
  digits, a 35th character, fewer than two leading letters) is answered
  immediately and skipped to its LF with a native `Buffer.indexOf` memchr.
- Answers are written byte-by-byte into one preallocated buffer and flushed
  with a single `writeFileSync`.

It reads the only file in `$MAKEFUN_INPUT_DIR` (fallback `/input`) and writes
`<id>.out` to `$MAKEFUN_OUTPUT_DIR` (fallback `/output`).

## Local measurement

On the kit's 95,189-line practice case, measured on the build machine as
whole processes (Node start included, 30 runs each): ~126 ms/run for this
entry vs ~356 ms/run for a string-functions + BigInt implementation, and
~93 ms/run for a do-nothing program that only reads and writes the files.
All three public examples reproduce byte-identically.
