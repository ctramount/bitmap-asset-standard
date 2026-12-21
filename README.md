# Bitmap Artifact Standard

An open standard for minting and owning NFTs in the Bitmap ecosystem on Bitcoin, as inscriptions read through ord. It covers collection membership, burns, mint guidance, optional add-ons and optional profiles for apps and worlds. Bitmap artifacts need no custom indexer or external API: they are resolved natively through Bitcoin and ord recursion.

- **Specification:** [SPEC.md](SPEC.md) (a PDF copy of version 1.0 is included in this repository)
- **Status:** Version 1.1 (draft), a backward-compatible update to version 1.0 (November 4, 2026). See [CHANGELOG.md](CHANGELOG.md).
- **Collection types:** Bitmap-holder collections (each item has a Bitmap parent), open collections (the collection inscription is the only parent; the launchpad decides what it signs; writers tie each item to a Bitcoin block with `h`), and parcel-holder collections (provisional, pending agreement on parcel indexing). On chain is law for every type: if the designated parents signed, the mint is a member, and launchpad rules never change that. A collection is also sealed (declares a cutoff in its metadata) or unsealed, and burned (collection inscription burned, supply final) or not. The 1.0 term "open mint" for an unburned collection is now "unburned collection"; the term "open mint" is retired, not reused. Cutoffs and maximum supply are declared only in the master metadata (`mintEndHeight`, `mintEndTime`, `maxSupply`); `MINT_RULES.closeHeight` and `supplyCap` are deprecated.
- **License:** [CC0 1.0 Universal](LICENSE) (public domain dedication), for the specification text and the reference code
- **Feedback:** open a GitHub issue in this repository

## Reference code

Reference code is optional example code, inscribed on Bitcoin, that shows one way to follow the standard (SPEC.md, section 12.4). It is not yet inscribed. Inscription IDs will be listed in this repository when published. The standard itself is the text of SPEC.md.
