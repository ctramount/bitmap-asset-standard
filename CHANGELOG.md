# Changelog

## 1.1 (draft, December 2026; not yet published)

A backward-compatible minor version. Every 1.0 collection keeps its meaning, and no Bitmap-holder membership rule changes. The one change to how Bitmap-holder members may be displayed is the optional cutoff warning below.

### Principle, stated for every type

On chain is law: each collection type names its designated parents, and a mint child that names them is a member. Patterns, eligible heights, one-per-block or per-Bitmap or per-parcel limits, signature policy, cutoffs and supply caps are launchpad rules. If a launchpad makes a mistake and the designated parents still signed, the mint is a member (SPEC 6.1).

### Added

- **Open collection type** (`collectionType: "open"`, SPEC 6.8). The collection inscription is the only designated parent. Extra parents, including an `N.bitmap`, confer no status. Writers MUST state `"open"` explicitly in `E3_LAUNCH` and the master metadata; a missing or null value still means `bitmap-holders`. Writers MUST include a block height `h` in each mint child's metadata, but `h` is not a membership input: a member with a missing, invalid or future `h` is still a member, and apps MAY show a warning (`HEIGHT_WARNING`, informational) and render a fallback. The master inscription is never a member in any type, by its role (`IS_MASTER`, step 3m of the check). No indexer is needed. Marketplaces and wallets SHOULD label these collections "Open collection".
- **Provisional parcel-holder collection type** (`collectionType: "parcel-holders"`, SPEC 6.9). Designated parents: the collection inscription and one parcel. What counts as a parcel is part of the type and is still open, with 10 open questions listed. One-per-parcel is a launchpad rule. Apps MAY report it as `UNSUPPORTED_TYPE` until a later version marks it final. Provisional codes `NOT_PARCEL`, `BAD_PARCEL`, `PARCEL_COPY`.
- **Declared cutoffs and the terms sealed and unsealed** (SPEC 5.3, 6.6), for every type. Optional master metadata fields `mintEndHeight`, `mintEndTime` and `maxSupply`, now the only place a new collection declares a cutoff or a maximum supply. A collection that declares at least one is **sealed**; one that declares none is **unsealed** and runs until all its artifacts are minted or the launchpad stops. These are declarations the launchpad honors; no checker enforces them, and they never decide membership. Apps show sealed or unsealed separately from burned or not burned.
- **Cutoff warning, every type** (SPEC 6.1, 6.6). Apps MAY show an informational warning on a member minted past a declared cutoff (`mintEndHeight`, `mintEndTime` or `maxSupply`), in every collection type, including Bitmap-holder collections. Apps MUST NOT hide, delist, exclude or leave such a member out of the supply. This is the one change to how Bitmap-holder members may be displayed: it is informational only and changes no membership rule. Every other 1.0 rule against flagging a member stays (`perBitmap`, the height range, `eligible`, the delegate, metadata, extra non-Bitmap parents, the mint layout, and the deprecated `supplyCap`).
- **Other inputs in the mint transaction** (SPEC 6.7, 6.8; by reference 6.9). Inputs: the designated parent inputs (Bitmaps or parcels 1..N, then the collection inscription), then any other inputs such as a buyer's funding inputs, then the commit input last, which still carries the child envelopes. Outputs: the returned parent outputs, then mint children 1..N (330 sats each, on fresh sats), then payment, fee and change outputs. R and the pointer formula don't change. Other inputs SHOULD carry no inscriptions. New worked example: a single open collection mint with a buyer's funding input (SPEC 13).
- **`intendedHeights`** (optional master metadata key, open collections, SPEC 5.3, 6.8): informational; the heights or hash patterns the launchpad intends to use. Apps may display it and warn on a mismatch, and MUST NOT exclude or hide a member because of it.
- New code `IS_MASTER` (6.5). Optional warning `HEIGHT_WARNING` (6.5).
- Guidance for open collections: pricing and perks verified off chain, custody and security, throughput (batching several mints in one reveal is optional), rendering, discovery and display (6.8, 9, 11.1), examples including a launchpad-only pattern (11.4), open collection check results (13), and a conformance note for checkers (12.3).

### Deprecated

- **`MINT_RULES.closeHeight` and `MINT_RULES.supplyCap`** (SPEC 5.2). In new master inscriptions, writers SHOULD set both to `null` and declare any cutoff in the master metadata instead. Both stay in the `MINT_RULES` schema, so one parser reads every master inscription and 1.0 master inscriptions stay valid. Launchpads use the master metadata value when a master inscription sets one, and keep honoring `supplyCap` or `closeHeight` as mint guidance for a 1.0 master inscription that sets only those.

### Renamed (no rule change)

- The 1.0 term "open mint" (a collection whose collection inscription has not been burned) is now **"unburned collection"**; a collection whose collection inscription has been burned is a **"burned collection"**. The term "open mint" is retired, not reused: the new collection type is the **open collection**.
- Section 6.6 is now "Closing, burns and supply" (was "Closing, burns and open mints"). The burn scripts and the `bitmap-mint-closed` tag are unchanged.

### Compatibility

- Checkers and readers that don't support `open` report `UNSUPPORTED_TYPE` for open collections until they update. That is safe: they never show wrong members.
- Master metadata `v` stays 1; the new keys are optional and older readers ignore them.

## 1.0.1 (December 2026)

A non-breaking editorial update to 1.0, also applied to this 1.1 draft. No rule, wire format or schema changes.

- **Terminology:** the standard is now named the **Bitmap Artifact Standard**, and human-facing references to "Bitmap assets" and "assets" now say "Bitmap artifacts" and "artifacts". The acronym **BAS** is unchanged. Wire compatibility is preserved: the CBOR metadata key `assetId`, the glTF `"asset"` schema key and every other identifier are untouched.
- **On-chain resolution:** the introduction now states that Bitmap artifacts need no custom indexer or external API and are resolved natively through Bitcoin and ord recursion.
- **Ecosystem references:** the example platform in section 11.2 is now Orange.City (https://orange.city), replacing the earlier example name, and Figure 2 is updated to match (`figures/orange-city-structure.png`).

## 1.0 (November 4, 2026)

First public release.
