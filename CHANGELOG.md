# Changelog

## 1.0.1 (December 2026)

A non-breaking editorial update. No rule, wire format or schema changes.

- **Terminology:** the standard is now named the **Bitmap Artifact Standard**, and human-facing references to "Bitmap assets" and "assets" now say "Bitmap artifacts" and "artifacts". The acronym **BAS** is unchanged. Wire compatibility is preserved: the CBOR metadata key `assetId`, the glTF `"asset"` schema key and every other identifier are untouched, so 1.0 inscriptions, readers and writers keep working as they are.
- **On-chain resolution:** the introduction now states that Bitmap artifacts need no custom indexer or external API and are resolved natively through Bitcoin and ord recursion.
- **Ecosystem references:** the example platform in section 11.2 is now Orange.City (https://orange.city), replacing the earlier example name, and Figure 2 is updated to match (`figures/orange-city-structure.png`).
- The archived PDF of version 1.0 keeps its original file name and contents.

## 1.0 (November 4, 2026)

First public release.
