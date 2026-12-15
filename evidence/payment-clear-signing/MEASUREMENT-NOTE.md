# Measurement note: what the XRP app shows for a Payment

**Speculos emulator, no physical hardware.** Every screen in this folder came from the Speculos
emulator running Ledger's XRP application. No physical Ledger device was used. A real device could
differ. This note is independent work. Ledger does not make, endorse or support it.

## What was measured

A `Payment` that carries a source tag, a destination tag, an invoice ID and a memo was sent to the XRP
application (`app-xrp` 2.8.2) on three emulated touch models: Flex, Stax and Apex P. Each model paged the
transaction over 5 review pages and then asked for a deliberate hold to sign.

All three models showed the same ten fields. Screen size changed how the fields are packed onto pages,
not which fields appear.

| Field | Flex | Stax | Apex P |
|---|---|---|---|
| Transaction Type `Payment` | p2 | p2 | p2 |
| Account, in full | p2 | p2 | p2 |
| Source Tag `402` | p2 | p2 | p2 |
| Destination Tag `4242` | p2 | p2 | p2 |
| Invoice ID, all 32 bytes (64 hex characters) | p3 | p3 | p3 |
| Amount `XRP 0.001` | p3 | p3 | p3 |
| Fee `XRP 0.000012` | p3 | p3 | p3 |
| Destination, in full | p4 | p3 | p4 |
| Memo Type [1] `x402/invoice` | p4 | p4 | p4 |
| Memo Data [1] `inv-2026-10-24-0001` | p4 | p4 | p4 |
| "Sign transaction?" and "Hold to sign" | p5 | p5 | p5 |

- The account address, the destination address and the 32-byte invoice ID appear in full, wrapped across lines. Nothing is
  shortened to a prefix or shown as a hash.
- `Reject` is present on every review page.
- The device did not show `Sequence`, `LastLedgerSequence` or `SigningPubKey`, which the transaction carries.

## What this does not show

- **Emulator only.** No physical device, so nothing here says what hardware displays.
- **`Payment` only.** No other transaction type was tested for this note.
- **One transaction.** One memo. A different field mix may page differently.
- **No ledger result.** The transactions were not submitted. Signatures were produced and discarded.
- **Not independent.** The author's own scripts produced the captures. No one outside the author has repeated them, as far as the author knows.
- Whether this display is enough for a person to approve a payment is a judgement this note does not settle.

## Setup

| Item | Value |
|---|---|
| Emulator | Speculos, image `sha256:028d1e368244631578537e7ca50b6f13ca2932b5f3fd220627289b559c07a886` |
| Application | `app-xrp` 2.8.2 on all three models |
| Account | the Speculos default test account `ra7Zr8ddy9tB88RaXL8B87YkqhEJG2vkAJ` (a public test seed: never use it for real funds) |
| Derivation path | `44'/144'/0'/0/0` |
| Serialization | `ripple-binary-codec` 2.11.0 |
| Host library | `@ledgerhq/hw-app-xrp` 6.38.0 over `@ledgerhq/hw-transport-node-speculos-http` 6.36.7 |

| Model | Speculos `--model` | Screen | `app.sha256` |
|---|---|---|---|
| Flex | `flex` | 480x600 | `ca1cda6393977e7840cfe6c6e9804f4be390e908bb156416ab15cafa19afe809` |
| Stax | `stax` | 400x672 | `d50fb4f3eab9478251417f9d69b2d3d2e0533da7ea50c63764990728d1d3bd3b` |
| Apex P | `apex_p` | 300x400 | `ea1645e392b27fefd010e46c26222f3fb7bb78c698fb981dabcb2c6ab7962e56` |

**Copied, not rechecked.** The image digest, the `app.sha256` values and the library versions in this section are copied from the author's earlier notes. They were **not recomputed** for this repository. The application binaries are not here, so the hashes cannot be recomputed from this repository.

The application binary is not in this repository.

## A second set: the unreleased master build

A second set of captures is in `app-master-2026-12-10/`, one folder per model. It uses a **newer, unreleased** build of the
XRP application. It is not 2.8.2. Do not mix it with the first set.

**Speculos emulator, no physical hardware.** This set is also emulated.

| Item | Value |
|---|---|
| Source | CI artifact `compiled_app_binaries` (id 16418176728) of `LedgerHQ/app-xrp`, master at commit `975d4e6b9b`, built 2026-12-10 |
| Zip | 861,951 bytes, SHA-256 `edd4f6e13fd75cbc0912cc1ec6ea4d050c5f2a666e82c0aa21a3938e2deb7d2d` |
| Version | the source at that commit says 2.10.1, which the upstream changelog marks "Unreleased". The ELF itself was not checked for a version string |
| Emulator | the same Speculos image as above, run headless with the default test seed |
| Host library | the same capture script and pinned packages as above |

| Model | `app.sha256` as written by Ledger's CI (not recomputed here) |
|---|---|
| Flex | `4725e8428ce60757e8723584173a56b277a68f54b6bde4b7ed00c942d2c1269c` |
| Stax | `3c88dec07c6ba51334a5b6aca99a7a228e79d1bdf3298fe5c3d004e844d1b0c9` |
| Apex P | `6e2848a0603366cffa8132348670d42f39a2a03ea67bbaf9b9a30a2042f134b8` |

**What matches the first set:** the same transaction, the same ten fields shown in full, the same 5 review pages, the same
page packing on each model, and `Reject` on every review page.

**What differs:** the titles. Page 1 reads "Review transaction to send XRP". Page 5 reads "Sign transaction to send XRP?".
The first set reads "Review transaction" and "Sign transaction?".

- All three runs returned the same 71-byte signature. It was produced and discarded.
- `unsigned-tx.json` and `unsigned-tx.hex` are not repeated. The transaction is identical to the first set.
- This is a CI build of a branch, not a tagged release. A released 2.10.x build may differ.
- The captures were run once per model. Nobody else has repeated them, as far as the author knows.

## Files

Each model has its own folder: `flex/`, `stax/` and `apex-p/`. The first set is at this level. The second set repeats the same three folders inside `app-master-2026-12-10/`.

- `NN-*.png`: the emulator screenshots, in page order, named for the fields they carry.
- `screens.json`: the screen text as the emulator reports it. Its `file` entries (`01.png`, `02.png` and so on) are the
  original capture names. They map to the numbered, named PNGs in the same folder in the same order.
- `unsigned-tx.json` and `unsigned-tx.hex`: the transaction that was sent. It is identical on all three models.
- `flex/capture.cjs`: the script that drives a run.

## Repeat a capture

`@ledgerhq/hw-app-xrp` 6.38.0, `@ledgerhq/hw-transport-node-speculos-http` 6.36.7 and `ripple-binary-codec` 2.11.0 are
dev dependencies of this repository, pinned to those versions. Run `npm install` in the repository root. Then start a
Speculos container for the model you want with the XRP application, and run this in `evidence/payment-clear-signing/flex/`:

```
MODEL=stax PORT=5002 node capture.cjs
```

The script presses the buttons through Speculos's HTTP API. No person touches a screen. It writes its screenshots to `shots-<model>/` beside the script.

- **Checked for this repository:** with these packages, the script's `encode()` reproduces `unsigned-tx.hex` byte for byte.
- **Not checked for this repository:** the script was not run against an emulator again, so the screenshots here come from the original run.
- The maintainer has deprecated `@ledgerhq/hw-transport-node-speculos-http`. `npm install` prints a warning.
