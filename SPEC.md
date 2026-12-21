# Bitmap Artifact Standard

**Version 1.1 (draft)**  
December 2026 (draft, not yet published; version 1.0: November 4, 2026)  
Feedback: GitHub issues in this repository

## Why this standard

Bitmap is a decentralized project. It relies solely on `N.bitmap` inscriptions, secured by the Bitcoin network, read through ord. Among the apps being built on that foundation, NFTs such as art, buildings and avatars are a natural fit for how people interact with their Bitmaps. Anyone can create and support Bitmap NFTs however they choose, and no one needs permission.

Even so, the Bitmap ecosystem benefits from a generally accepted standard for NFT minting and ownership that's easy for builders to support. The more interoperable these NFTs are, the more value can accrue to these NFTs and the Bitmap ecosystem as a whole.

This document proposes a standard with three goals: minimize trust in third parties, make it practical for builders to implement, and give creators a way to distribute, and potentially earn from, NFTs that work across Bitmap apps.

Adopting it is optional. However, a platform or app that claims to conform follows its MUST rules.

Most importantly, on chain is law. A mint child is a member when it names the collection inscription as a parent and meets its collection type's requirements. This version defines two types. In a Bitmap-holder collection, the mint child also names a valid `N.bitmap` as a parent. In an open collection, it needs no other parent. Writers include a block height, `h`, that ties it to a Bitcoin block. A third type, for parcel holders, is described as provisional. Burning the collection inscription is the supply lock.

The master inscription, a child of the collection inscription, holds the display code and the creator's mint guidance, which launchpads use when deciding what to co-sign. The master inscription SHOULD be burned right after it confirms, which fixes the collection's art and mint settings for good.

An optional Add-ons root inscription lets the creator publish add-ons, such as avatar versions, sounds or AI personas, until the creator burns the Add-ons root and its sets.

## Contents

- [1\. Status](#1-status)
- [2\. Abstract](#2-abstract)
- [3\. Goals and non-goals](#3-goals-and-non-goals)
- [4\. Terminology](#4-terminology)
- [Part A. Core standard (normative, required)](#part-a-core-standard-normative-required)
- [5\. Inscriptions and references](#5-inscriptions-and-references)
    - [5.1 Collection inscription](#51-collection-inscription)
    - [5.2 Master](#52-master)
    - [5.3 Master metadata](#53-master-metadata)
    - [5.4 Mint children](#54-mint-children)
    - [5.5 Art file](#55-art-file)
    - [5.6 Preview](#56-preview)
    - [5.7 References: inscription IDs](#57-references-inscription-ids)
- [6\. Membership and mint guidance](#6-membership-and-mint-guidance)
    - [6.1 Membership: on chain is law](#61-membership-on-chain-is-law)
    - [6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)
    - [6.3 Collection order](#63-collection-order)
    - [6.4 Eligibility](#64-eligibility)
    - [6.5 Membership check](#65-membership-check)
    - [6.6 Closing, burns and supply](#66-closing-burns-and-supply)
    - [6.7 Mint transaction layout](#67-mint-transaction-layout)
    - [6.8 Open collections](#68-open-collections)
    - [6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)
- [7\. Add-ons (optional, off by default)](#7-add-ons-optional-off-by-default)
    - [7.1 Add-ons root](#71-add-ons-root)
    - [7.2 Sets](#72-sets)
    - [7.3 Add-ons](#73-add-ons)
    - [7.4 Add-on metadata](#74-add-on-metadata)
    - [7.5 Layers, not replacements](#75-layers-not-replacements)
    - [7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)
    - [7.7 Master burn](#77-master-burn)
- [8\. Enforcement summary](#8-enforcement-summary)
- [9\. Security and reader considerations](#9-security-and-reader-considerations)
- [Part B. Optional profiles (normative only when declared)](#part-b-optional-profiles-normative-only-when-declared)
- [10\. Optional profiles](#10-optional-profiles)
    - [10.1 How profiles work](#101-how-profiles-work)
    - [10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file)
    - [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression)
    - [10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)
- [Part C. Informative](#part-c-informative)
- [11\. Platform guidance](#11-platform-guidance)
    - [11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)
    - [11.2 Example: Orange.City](#112-example-orangecity)
    - [11.3 Games and experiences](#113-games-and-experiences)
    - [11.4 Examples: open collections](#114-examples-open-collections)
- [12\. For app developers: supporting the standard](#12-for-app-developers-supporting-the-standard)
    - [12.1 What an app reads](#121-what-an-app-reads)
    - [12.2 Endpoints](#122-endpoints)
    - [12.3 Conforming reader checklist](#123-conforming-reader-checklist)
    - [12.4 Reference code](#124-reference-code)
    - [12.5 Known gap: first-is-first](#125-known-gap-first-is-first)
- [13\. Worked examples](#13-worked-examples)
    - [Frozen launch with a profile](#frozen-launch-with-a-profile)
    - [Traits mint child metadata](#traits-mint-child-metadata)
    - [Mint transaction layout and pointers](#mint-transaction-layout-and-pointers)
    - [Membership check results](#membership-check-results)
    - [Open collection membership check results](#open-collection-membership-check-results)
    - [Add-on metadata](#add-on-metadata)
- [14\. Profile extensions under discussion](#14-profile-extensions-under-discussion)
- [15\. Open questions and watch notes](#15-open-questions-and-watch-notes)
    - [15.1 Watch note: blocators](#151-watch-note-blocators)
- [16\. License](#16-license)

## 1. Status

- **Document:** Bitmap Artifact Standard: a core standard (ownership, membership, mint guidance and optional add-ons) plus optional profiles.
- **Status:** Version 1.1 (draft), a backward-compatible minor version of 1.0. Feedback via GitHub issues in this repository. App developers can start with section 12 (For app developers: supporting the standard).
- **Version history:** 1.0 (November 4, 2026): first public release. 1.0.1 (December 2026): non-breaking editorial update: the standard is now named the Bitmap Artifact Standard (BAS, acronym unchanged; the CBOR metadata key `assetId` is unchanged), and the example platform is now Orange.City (https://orange.city). No rule changes. 1.1 (draft, December 2026): adds the open collection type ([6.8 Open collections](#68-open-collections)) and a provisional parcel-holder collection type ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)); adds optional declared cutoff fields and the terms sealed and unsealed ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)), and deprecates `MINT_RULES.closeHeight` and `supplyCap` in favor of them ([5.2 Master](#52-master)); lets apps show an informational warning on a member past a declared cutoff, in every type ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)); and renames the 1.0 term "open mint" (a collection whose collection inscription is not burned) to "unburned collection", with no change to any rule. The term "open mint" is retired, not reused. Backward compatible: every 1.0 collection keeps its meaning, and no Bitmap-holder membership rule changes. A checker that doesn't support a type yet reports `UNSUPPORTED_TYPE` for it until it updates. Details are in CHANGELOG.md in this repository.
- **Version numbers:** the master metadata `v`, profile names (for example `bitmap-3d/1`) and the `E3_LAUNCH` `version` string are independent of the version of this document.
- **License:** CC0 1.0 (section 16, License).
- **Based on:** the Bitmap base rules (the claim rule in section 6.2, N.bitmap: valid Bitmap claim), working mint code tested on signet and regtest, and feedback from Bitmap creators and builders.

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119. Adopting this standard is completely opt-in. But for a platform or app that claims to conform, every MUST and MUST NOT is binding. SHOULD and MAY keep their RFC 2119 meaning. Nothing enforces the standard beyond Bitcoin itself (membership and burns).

**Scope of this version.** This version defines two collection types and describes a third as provisional ([5.2 Master](#52-master), [6.1 Membership: on chain is law](#61-membership-on-chain-is-law)):

- **Bitmap-holder collections** (`bitmap-holders`): a Bitmap (`N.bitmap`) is a parent of each mint child, alongside the collection inscription. Unchanged from 1.0.
- **Open collections** (`open`): the collection inscription is the only required parent. The launchpad decides what it signs. Writers MUST give each mint child a block height `h`, which ties it to a Bitcoin block but is not a membership input ([6.8 Open collections](#68-open-collections)).
- **Parcel-holder collections** (`parcel-holders`, provisional): a parcel is a parent of each mint child, alongside the collection inscription. Parcel holders are an important group for Bitmap artifacts, so the type is described now, but its rules depend on parcel indexing that is not yet agreed. Until a later version marks it final, apps MAY report it as unsupported (`UNSUPPORTED_TYPE`) ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)).

Two further labels apply to every type and never decide membership. A collection is **sealed** when its master metadata declares a cutoff (an end height, an end time and/or a maximum supply), and **unsealed** when it declares none; the launchpad honors the declaration, and no checker enforces it. A collection is **burned** when its collection inscription is burned, which is the only on-chain way to make supply final ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). Future versions may define other collection types.

**How the rules apply.**

- **Opt-in to adopt.** Adopting this standard is completely opt-in. No platform or app has to use it.
- **Binding once adopted.** A platform or app that claims to conform MUST apply every MUST rule that applies to it. It can't pick and choose. An app that skips one doesn't conform.
- **Membership rules come first.** **Membership rule: a mint child is part of a collection only if the collection inscription is its parent and it meets its collection type's requirements. In a Bitmap-holder collection, one valid `N.bitmap` must also be its parent. In an open collection, no other parent is needed. Each parent's owner must sign the reveal. Any app that conforms to this standard MUST apply this rule.** In detail: `collectionParent` is taken from the canonical master inscription, and in a Bitmap-holder collection exactly one parent is a valid `N.bitmap` (the first valid claim for N), ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), [6.5 Membership check](#65-membership-check)). The master inscription's `collectionType` names the collection type ([5.2 Master](#52-master)). A conforming app decides membership this way and no other way. The other MUST rules, such as finding the canonical master inscription ([5.2 Master](#52-master)) and reading mint child metadata ([5.4 Mint children](#54-mint-children)), are binding too.
- **Mint settings are guidance.** The per-Bitmap limit, declared cutoffs and the other mint settings guide whoever co-signs mints. They never decide membership, and a conforming app treats every member the same ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), including the table there).
- **What enforces it.** Nothing enforces this standard beyond Bitcoin itself. Bitcoin enforces membership (a mint child needs the collection inscription holder's signature and, in a Bitmap-holder collection, the Bitmap holder's too) and burns. No indexer, marketplace or contract enforces the rest: MUST and SHOULD say what a conforming app does; they are not a validation layer. Indexers index ord inscriptions; they don't enforce this standard.
- **The one outside input.** In a Bitmap-holder collection, the first-is-first Bitmap claim ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)) comes from an indexer the platform chooses to trust. An open collection needs no outside input: its check uses only ord recursion. A parcel-holder collection would need a parcel indexer ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)).
- **Why builders adopt it.** Builders adopt the standard only if it helps: less work, better performance, simpler code, or what their users ask for. Reference code, open example code inscribed on chain that any viewer can load, is optional and enforces nothing ([12.4 Reference code](#124-reference-code)).

The document has three parts. Part A, the core standard (sections 5–9), is normative and applies to every collection. Part B, the optional profiles (section 10), is normative only for a collection or add-on that declares a profile. Part C (sections 11–15) is informative.

## 2. Abstract

The Bitmap Artifact Standard is an open way to own and mint items for the Bitmap ecosystem on Bitcoin, as inscriptions, using modern features of ord, the ordinals indexer and explorer, and no outside server. These Bitmap artifacts are digital artifacts in the full sense: they need no custom indexer or external API, and are resolved natively through Bitcoin and ord recursion. In a Bitmap-holder collection, each item belongs to a Bitmap, `N.bitmap`. In an open collection, the platform that issues it decides who may mint, and writers tie each item to a Bitcoin block through its height, `h`, which doesn't decide membership.

On chain is law. A mint child is a member of a collection when it names, on chain, the collection inscription as a parent. In a Bitmap-holder collection, it must also name a valid `N.bitmap` as a parent. In an open collection, it needs no other parent. Naming a parent takes its holder's signature, so Bitcoin itself enforces membership. Whatever else a launchpad requires of a mint, such as patterns, limits or cutoffs, is the launchpad's rule: if the designated parents signed, the mint is a member. Burning the collection inscription when the mint closes is the real supply lock ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

Each collection has one master inscription, which shows the art and carries the creator's mint settings (`MINT_RULES`): in a Bitmap-holder collection, the eligible Bitmaps and the per-Bitmap limit. A declared cutoff or maximum supply goes in the master metadata ([5.3 Master metadata](#53-master-metadata)). Platforms SHOULD follow these mint settings when deciding what to co-sign. But on chain is law: only the parents decide membership. The mint settings are guidance; they never decide membership, and readers never use them to exclude or mark an item: every member counts the same, and the supply shown is the number of members. Anyone can check membership through ord recursion, without trusting any one indexer ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), [6.5 Membership check](#65-membership-check)). By guidance, each item is a tiny, empty delegate child of the master inscription with a few bytes of CBOR (Concise Binary Object Representation) metadata.

The creator is ultimately responsible for the collection's inscriptions and their burns. A creator can make them personally, but generally hands that responsibility to a platform, which then inscribes and burns on the creator's behalf.

The master inscription SHOULD be burned right after it confirms, so the collection's art and mint settings are fixed forever and collectors know their items can't be changed; the mint children still render ([7.7 Master burn](#77-master-burn)). The art file inscription and the preview inscription always belong to the creator and are never burned ([5.5 Art file](#55-art-file), [5.6 Preview](#56-preview)).

A launch MAY also name an Add-ons root inscription. It gives the creator the option to enhance the collection, or parts of it, over time, with add-ons such as avatar versions, sounds or AI personas. There is an on-chain link: the master inscription names the Add-ons root inscription, add-on sets are its children, and add-ons are children of the sets. No add-on is a child of the art file inscription or the master inscription, add-ons never alter the minted art, and apps MAY load them ([7.5 Layers, not replacements](#75-layers-not-replacements)). A launch that names no Add-ons root is frozen from launch, which is the default.

The standard is about ownership, not file formats. It does not require or exclude any file format, so creators keep maximum freedom. Instead it gives guidance to platforms, meaning minting and marketplace platforms and games and other experiences, on which file formats and file constraints they should support for maximum interoperability, based on common practice. The collection metadata stays tiny and rendering is left to each app. In a Traits collection, art can be drawn from the block data for the item's height, for example through ord's `/r/blockinfo` endpoint: the Bitmap's height in a Bitmap-holder collection, or `h` in an open collection.

The standard is open to every creator and every platform. Fees, caps and other policies are set by each platform, outside the standard.

This standard depends only on the Bitmap base rules, the claim rule in section 6.2 (N.bitmap: valid Bitmap claim), which applies to Bitmap-holder collections, and takes no position on Bitmap governance.

## 3. Goals and non-goals

### Goals

This version of the standard covers Bitmap-holder collections, where a Bitmap (`N.bitmap`) is a parent of each mint child, and open collections, where the collection inscription is the only required parent. Parcel-holder collections are provisional (section 1, Status).

1. Bitcoin enforces what matters: membership needs the collection inscription holder's signature (and, in a Bitmap-holder collection, the Bitmap holder's), and every lock is a burn: the collection inscription for supply, the master inscription for the art and mint settings, and the Add-ons root inscription and each set for add-ons.
2. Anyone can verify through recursion: one deterministic membership check, with the same result from the master inscription, an indexer or a third-party reader. Adopting it is opt-in, but a conforming reader runs it. It helps builders agree; it does not enforce anything.
3. Cheap mints: an empty body plus about 17–40 bytes of metadata per item.
4. Room for creativity: an item's art file can be any content type, and interoperability between worlds comes from optional, opt-in profiles and platform guidance.
5. Tiny collection metadata (in the master inscription, [5.3 Master metadata](#53-master-metadata)), rendering left to apps, with optional reference code that shows one way to read the data ([12.4 Reference code](#124-reference-code)).
6. Extensible without breaking: optional versioned profiles, and new kinds of artifacts such as avatars arrive as add-ons; readers ignore unknown names.
7. Open to every creator, launchpad and world. Interoperability is a goal, not a claim.

### Non-goals

- Turning mint guidance into a membership test: the mint settings (`MINT_RULES`) and the master metadata never decide membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- Defining avatar and wearable formats: the profile names are reserved, and avatar and wearable versions of a collection come as add-ons ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).
- Placement inside a world: the owner's build decides; worlds only load and scale items ([10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file)).
- Holder whitelists or allow-lists: platform-only, never in the standard or the on-chain rules.
- Who may mint in an open collection, and any discounts or perks for Bitmap holders: platform policy, outside the standard ([6.8 Open collections](#68-open-collections)).
- Parallel mint queues: a platform concern, outside the standard.
- Fees, prices, payouts, mint windows and other launch rules: each platform's own terms, outside the standard ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)).
- A renderer: the standard ships none.
- Bitmap governance: the standard takes no position ([2 Abstract](#2-abstract)).
- Collection types beyond the Bitmap-holder, open and provisional parcel-holder types: future versions may define them ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).

## 4. Terminology

Terms follow the labels in Figure 1 ([5 Inscriptions and references](#5-inscriptions-and-references)).

| Term | Meaning |
| --- | --- |
| `N.bitmap` | A text inscription whose body is exactly `N.bitmap` for block height N |
| Valid Bitmap claim | The first `N.bitmap` inscription for N that passes the claim rule ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)) |
| Collection inscription | A small inscription that defines the collection and proves a mint is official. It is the parent of the master inscription and of every mint child; its holder, usually the platform the creator designates, co-signs mints, and burning it closes the collection for good ([5.1 Collection inscription](#51-collection-inscription)). |
| Collection type | The type of a collection, named by `collectionType` in the master inscription ([5.2 Master](#52-master)). This version defines two types, the Bitmap-holder collection (`bitmap-holders`) and the open collection (`open`), and describes a provisional third, the parcel-holder collection (`parcel-holders`). The type says which parents a mint child needs. |
| Bitmap-holder collection | A collection whose mint children each name one valid `N.bitmap` as a parent, alongside the collection inscription. Its `collectionType` is `bitmap-holders`, or missing. Its rules are unchanged from 1.0 ([5.2 Master](#52-master), [6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). |
| Open collection | A collection whose mint children need only the collection inscription as a parent. Its `collectionType` is `open`, always written explicitly. The platform that holds the collection inscription decides who may mint, and any pattern or limit on what it signs is the launchpad's own rule. Writers tie each mint child to a Bitcoin block with `h` ([6.8 Open collections](#68-open-collections)). Not the same as an unburned collection, which 1.0 called an "open mint". |
| Parcel-holder collection (provisional) | A collection whose mint children each name one valid parcel as a parent, alongside the collection inscription. Its `collectionType` is `parcel-holders`. Provisional in this version: apps MAY show it as unsupported until a later version marks it final ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)). |
| Parcel | A `text/plain` inscription whose body is `i.N.bitmap`, for a transaction index i in block N, that marks part of a Bitmap district. Its validity rules are not yet agreed ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)). |
| Member | A mint child that names, among its parents on chain, the collection inscription and, in a Bitmap-holder collection, exactly one `N.bitmap`, which is a valid Bitmap claim ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). In an open collection, the collection inscription alone is enough ([6.8 Open collections](#68-open-collections)). Membership is the ground truth. |
| Master inscription (master) | One `text/html` inscription per collection, a child of the collection inscription, holding the display code, the mint settings (`MINT_RULES`), `E3_LAUNCH` and the membership check code, with the collection info in its ord metadata ([5.2 Master](#52-master)). It never decides membership and is never a member. It SHOULD be burned right after it confirms ([7.7 Master burn](#77-master-burn)). |
| Mint guidance | The master inscription's mint settings (`MINT_RULES`): its limits (per-Bitmap limit, eligibility, delegate, metadata): what launchpads use when deciding what to co-sign. A declared cutoff or maximum supply lives in the master metadata (`mintEndHeight`, `mintEndTime`, `maxSupply`, [5.3 Master metadata](#53-master-metadata)). `MINT_RULES.supplyCap` and `closeHeight` are deprecated and stay mint guidance only in 1.0 master inscriptions that set them ([5.2 Master](#52-master)). Never a membership input ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). |
| Mint child (child, item) | An inscription naming the collection inscription as a parent and, in a Bitmap-holder collection, its `N.bitmap` too ([5.4 Mint children](#54-mint-children)). By guidance it is empty, delegates to the master inscription and carries CBOR metadata. Collectors hold mint children. |
| Art file (art file inscription) | The inscription the master inscription renders, named by `assetId`, of any content type ([5.5 Art file](#55-art-file)). It always belongs to the creator and is never burned. |
| Preview (preview inscription) | An inscription holding a still image of the item for thumbnails and lists, named by `previewId` ([5.6 Preview](#56-preview)). It always belongs to the creator and is never burned. |
| Master metadata | The collection info (name, creator, art file, preview, profiles, launch setting, Add-ons root and so on), as CBOR in the master inscription's ord metadata field ([5.3 Master metadata](#53-master-metadata)). Never a membership input. |
| Add-ons root (Add-ons root inscription) | An optional small inscription, held by the creator, whose children are add-on sets; named by the master inscription as `addonsRoot`. The collection's only long-lived key ([7.1 Add-ons root](#71-add-ons-root)). |
| Set (add-on set) | A bundle: a child of the Add-ons root whose children are add-ons; burning it ends that set ([7.2 Sets](#72-sets)) |
| Add-on | A child of a set: an extra, recommended to be a data file, never code, that apps MAY load alongside the art ([7.3 Add-ons](#73-add-ons)). Its metadata says what it applies to ([7.4 Add-on metadata](#74-add-on-metadata)). It is never a member. |
| Burn | Sending an inscription to a valued `OP_RETURN` output, so it can never move again; ord marks it `burned` ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Sealed collection | A collection whose master metadata declares a cutoff: `mintEndHeight`, `mintEndTime` and/or `maxSupply` ([5.3 Master metadata](#53-master-metadata)). A declaration the launchpad honors; no checker enforces it. Applies to every collection type ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Unsealed collection | A collection whose master metadata declares no cutoff, so the mint runs until the launchpad stops signing or the collection is burned. Applies to every collection type ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Burned collection | A collection whose collection inscription has been burned, so its supply is final. The only on-chain supply lock. Applies to every collection type ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Unburned collection | A collection whose collection inscription has not been burned. Version 1.0 called this an "open mint"; renamed in 1.1 with no change to any rule. The term "open mint" is retired, not reused ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Fully frozen collection | A collection that can never change, because of burns: its master inscription is burned, and its Add-ons root and every set are burned, or the launch named no Add-ons root ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) |
| Collection tag | The `f` value every mint child carries, e.g. `BM10a1b2c3d4e` |
| K | `perBitmap`: the mint guidance limit of mint children per Bitmap, in a Bitmap-holder collection |
| Result | The outcome of the membership check: member, not a member (with one reason), could not verify, or unsupported collection type ([6.5 Membership check](#65-membership-check)) |
| Collection order | The order of the collection inscription's children by ord sequence, also called sibling order ([6.3 Collection order](#63-collection-order)) |
| Edition / Traits | One fixed art file for every mint child, or art derived from the block data of the item's height: the Bitmap's in a Bitmap-holder collection, or `h` in an open collection |
| Profile | An optional, named and versioned set of shared conventions (such as a recommended file format, units or scaling), declared in `profiles` by the master metadata for the launch art file, or by an add-on for itself ([10.1 How profiles work](#101-how-profiles-work)) |
| Filter | A rule on the Bitmap block height alone, built from the tests in [6.4 Eligibility](#64-eligibility) (such as a range, a remainder or a digit mask). The one grammar for picking Bitmaps: `eligible` uses it, and so does an add-on's `scope` ([6.4 Eligibility](#64-eligibility), [7.4 Add-on metadata](#74-add-on-metadata)) |
| Stored bytes | The inscription body's length as inscribed, after any content-encoding (tag 9), per file. Size limits in this standard count stored bytes ([5.6 Preview](#56-preview), [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression)) |
| Inscription ID | The ord identifier `<txid>i<n>`; the only way this standard identifies an inscription, never a sat ([5.7 References: inscription IDs](#57-references-inscription-ids)) |
| Reference code | Open, inscribed example code that shows one way to read Bitmap artifacts correctly. Optional and never enforced; the standard is the rules ([12.4 Reference code](#124-reference-code)) |

## Part A. Core standard (normative, required)

Sections 5–9 apply to every collection. They cover inscriptions, ownership and membership, the master inscription and its mint guidance, mint children and their CBOR metadata, references, the claim rule, the membership check, closing and burns, the mint transaction layout, the open and parcel-holder collection types, and optional add-ons.

## 5. Inscriptions and references

![How a collection fits together](figures/collection-structure.png)

*Figure 1. How a collection fits together, shown for a Bitmap-holder collection. An open collection has the same structure without the Bitmap parent; a provisional parcel-holder collection has a parcel in its place. Solid arrows run from parent to child: the child names the parent on chain. Dashed arrows mean "points to" by inscription ID: a mint child delegates to the master inscription, and the master inscription names the art file, the preview and the Add-ons root. The gold dotted line is optional and app side only: apps may load add-ons alongside the art file, which stays unchanged. Colors show who holds each inscription: collectors (orange), the platform (purple), the creator (green), or no one because it is burned (gray). The labels use the standard's generic wording: burns are recommended, and the art file and the preview are held by the creator, never burned ([5.5 Art file](#55-art-file)). Add-ons are linked on chain through the sets and the Add-ons root, never through the art file or the master inscription ([7.5 Layers, not replacements](#75-layers-not-replacements)).*

### 5.1 Collection inscription

The collection inscription defines the collection and proves a mint is official. It is a small inscription, inscribed and confirmed before the master inscription. It is the parent of the master inscription ([5.2 Master](#52-master)) and of every mint child ([5.4 Mint children](#54-mint-children)), and membership comes first from it, then from the collection type's requirements: a valid `N.bitmap` in a Bitmap-holder collection, or nothing more in an open collection ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).

- Holder: the creator is responsible for it. Usually the platform the creator designates holds it during the mint and co-signs every mint, because a mint spends it as a parent. A creator MAY hold it and mint themselves. Whoever holds it controls future supply, which is a key risk for as long as it is held ([9 Security and reader considerations](#9-security-and-reader-considerations)).
- Closing: burning it when the mint closes is the supply lock and the recommended end state. A collection whose collection inscription has not been burned is an unburned collection ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
- Open collections: the collection inscription is the only required parent of a mint child, so any child of it is a member, whatever else the launchpad intended. Its holder SHOULD NOT inscribe other children under it that aren't mints ([6.8 Open collections](#68-open-collections), [9 Security and reader considerations](#9-security-and-reader-considerations)).
- Holder changes: the collection inscription MAY move, for example from a platform to the creator or to another platform. Membership and collection order don't change when it moves; only who can co-sign future mints changes ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)).
- Content: its content is not read by the membership check; readers never fetch it to decide a result. It is referenced only by its inscription ID, including in `MINT_RULES.collectionParent`.

*Template: the collection inscription.*

```
Content type (tag 1):  text/plain;charset=utf-8
Body:                  <COLLECTION_NOTE> (any short text/plain note)
```

### 5.2 Master

The master inscription shows the collection's art and states its mint guidance; it does not decide membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). The master inscription MUST be one `text/html;charset=utf-8` inscription. It holds the display code and the mint settings (`MINT_RULES`), and its ord metadata carries the collection info ([5.3 Master metadata](#53-master-metadata)). It MAY use `content-encoding: br` (tag 9); readers MUST decode it before reading the mint settings. It MUST contain exactly one `MINT_RULES` object between `/*MINT-RULES-BEGIN*/` and `/*MINT-RULES-END*/`. Apart from `collectionParent`, which names the collection inscription used by the membership check, and `parentPattern`, which the check uses to find the `N.bitmap` parent in a Bitmap-holder collection, its fields are mint guidance or fixed values ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)):

| Field | Meaning |
| --- | --- |
| `collection` | The tag every mint child's `f` should equal (mint guidance) |
| `heightKey` | MUST be `'h'` |
| `parentPattern` | MUST be `'^(0\|[1-9][0-9]*)\\.bitmap$'` |
| `collectionParent` | The collection inscription's inscription ID. MUST be set, to the master inscription's own parent. |
| `minHeight` / `maxHeight` | Eligible N, inclusive; null max = tip (mint guidance; Bitmap-holder collections) |
| `eligible` | Optional Bitmap filter ([6.4 Eligibility](#64-eligibility); mint guidance; Bitmap-holder collections) |
| `perBitmap` | K, integer ≥ 1, default 1 (mint guidance; Bitmap-holder collections) |
| `claimAtOrAfterN` | `true`: the mint child should be inscribed in block ≥ N (mint guidance; Bitmap-holder collections) |
| `closeHeight` | Deprecated in 1.1: new master inscriptions SHOULD set it to `null`; a declared end height goes in the master metadata's `mintEndHeight` ([5.3 Master metadata](#53-master-metadata)). Kept in the schema so one parser reads every master inscription and 1.0 master inscriptions stay valid. In a 1.0 master inscription that sets it, it stays mint guidance |
| `supplyCap` | Deprecated in 1.1: new master inscriptions SHOULD set it to `null`; a declared maximum supply goes in the master metadata's `maxSupply` ([5.3 Master metadata](#53-master-metadata)). Kept in the schema, as for `closeHeight`. In a 1.0 master inscription that sets it, it stays mint guidance: the most mint children a launchpad should co-sign in total. Never the displayed supply |
| `requireDelegate` | `true` (mint guidance) |
| `bitmapFirstIsFirst` | MUST be `true`. Readers ignore its value: in a Bitmap-holder collection, the membership check always requires the first valid claim for N ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), [6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)), so a master inscription that sets anything else gets the same membership result |

- Fields by collection type: in an open collection, the Bitmap-holder fields (`minHeight`, `maxHeight`, `eligible`, `perBitmap` and `claimAtOrAfterN`) have no meaning. Writers SHOULD keep their defaults (`0`, `null`, `null`, `1`, `true`), and readers ignore them. The fixed fields (`heightKey`, `parentPattern`, `bitmapFirstIsFirst`) keep their fixed values in every type, so one parser reads every master inscription ([6.8 Open collections](#68-open-collections)).
- Cutoffs, one home: the master metadata fields `mintEndHeight`, `mintEndTime` and `maxSupply` are the only place a new collection declares a cutoff or a maximum supply ([5.3 Master metadata](#53-master-metadata)). `closeHeight` and `supplyCap` are deprecated, and writers SHOULD set both to `null` in new master inscriptions. Launchpads: for a master inscription that sets a master metadata cutoff, use the master metadata value; for a 1.0 master inscription that sets only `supplyCap` or `closeHeight`, keep honoring those values as mint guidance.
- Master inscription is a child of the collection inscription: it MUST name the collection inscription as its only parent (tag 3). It is never a member, in any collection type, and never counts toward `perBitmap` or the supply. This follows from its role, not from any metadata: a child whose only parent is the collection inscription and which holds `MINT_RULES` is a master child, and a master child is never a member ([6.8 Open collections](#68-open-collections), [6.5 Membership check](#65-membership-check)). In a Bitmap-holder collection, it also names no `N.bitmap`.
- Exactly one master inscription: a master child is a child of the collection inscription that names it as its only parent and contains a `MINT_RULES` block. If more than one exists, the first in collection order ([6.3 Collection order](#63-collection-order)) is the master inscription, and readers MUST ignore the others.
- The master inscription MUST contain `E3_LAUNCH = {type, version, fields?, launchSetting, addonsRoot?, collectionType?}`: `type` is `edition` or `traits`; `version` is a version string chosen by the platform that builds the master inscription; `fields` lists Traits extra fields; `launchSetting` is `frozen` or `addons-allowed`, the same value as in the master metadata ([5.3 Master metadata](#53-master-metadata)); `addonsRoot` is the inscription ID of the Add-ons root ([7.1 Add-ons root](#71-add-ons-root)), present only when `launchSetting` is `addons-allowed`; `collectionType` is the collection type (below).
- Collection type: `collectionType` names the collection's type, in `E3_LAUNCH` and with the same value in the master metadata ([5.3 Master metadata](#53-master-metadata)). This version defines two values: `bitmap-holders`, a Bitmap-holder collection, whose mint children each name one valid `N.bitmap` as a parent ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)), and `open`, an open collection, whose mint children need no other parent ([6.8 Open collections](#68-open-collections)). It also describes `parcel-holders` as provisional ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)): an app that doesn't implement the provisional rules treats it as an unknown type. A missing or null `collectionType` means `bitmap-holders`, so existing master inscriptions made before this field stay valid. Writers SHOULD write `collectionType` explicitly as "bitmap-holders" in new master inscriptions, never null. Writers MUST write "open" explicitly in both `E3_LAUNCH` and the master metadata of an open collection: a missing value reads as `bitmap-holders`, under which its mint children show as non-members, never as wrong members. Any other value, including a value that isn't text (other than null), is an unknown type. If the master metadata's value differs, readers use the `E3_LAUNCH` value ([5.3 Master metadata](#53-master-metadata)). The membership check reads the value in the canonical master inscription's `E3_LAUNCH`. An app MUST NOT treat children of a collection with an unknown `collectionType` as members or as non-members; it shows the collection as unsupported (`UNSUPPORTED_TYPE`, [6.5 Membership check](#65-membership-check)). Examples: `"collectionType": "bitmap-holders"`, `"collectionType": "open"`.
- The master inscription SHOULD embed the membership check code ([6.5 Membership check](#65-membership-check)) verbatim, so it can check its own children through recursion, and SHOULD identify each embedded code block by its sha256 hash so readers can confirm which code it runs.
- An inscription's content can never change, so new art or mint settings MUST be a new master inscription and a new collection ([6.6 Closing, burns and supply](#66-closing-burns-and-supply), Starting over). The master inscription SHOULD be burned right after it confirms, so nobody holds it and collectors know their items can't change ([7.7 Master burn](#77-master-burn)).
- The collection inscription MUST be inscribed and confirmed before the master inscription, and the master inscription's ord sequence MUST be after it. Inscribing the master inscription as its child spends the collection inscription, so its holder signs.
- The master inscription SHOULD draw as soon as N (in an open collection, `h`, when it has a valid one) is known, run the membership check in the background, and overlay only a definite result (never `UNVERIFIED`), and no banner in the two cases in [7.7 Master burn](#77-master-burn) (`NO_PARENT`, and the master inscription viewed on its own). It shows every member the same way ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- The master inscription MUST use only `/content/` and `/r/` paths, with no outside calls, and MUST NOT read or load add-ons ([7.5 Layers, not replacements](#75-layers-not-replacements)).

### 5.3 Master metadata

The collection info lives in the master inscription's ord metadata field (tag 5), as CBOR. Marketplaces and indexers read it in one call, `/r/metadata/<master id>`. It describes the collection; it is never a membership input.

```
{ name, description, creator, collectionTag, assetId, format, previewId?, profiles?,
  colliders?, launchSetting, addonsRoot?, collectionType?, intendedHeights?, v: 1 }
```

| Field | Meaning |
| --- | --- |
| `name` | The collection's name |
| `description` | A short description, may be empty |
| `creator` | Who made the collection: a name or an address the creator chooses |
| `collectionTag` | The tag; SHOULD equal `MINT_RULES.collection` and every mint child's `f` |
| `assetId` | The inscription ID of the art file inscription, which the master inscription renders ([5.5 Art file](#55-art-file)). The field name is kept for compatibility. |
| `format` | The art file's standard content type (MIME type), for example `model/gltf-binary`, `image/png` or `text/html`. VRM has no registered type yet; the avatar profile will pin the one it uses ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)). |
| `previewId` (optional) | The inscription ID of the preview inscription ([5.6 Preview](#56-preview)) |
| `profiles` (optional) | Profiles the art file follows, e.g. `["bitmap-3d/1"]` for a GLB that follows the 3D conventions. Describes only the launch art file ([10.1 How profiles work](#101-how-profiles-work)). |
| `colliders` (optional) | Only for an Edition: one collection-wide collider for the art file, in the form defined in [10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file). Per-item colliders never go here. |
| `launchSetting` | `frozen` (the default) or `addons-allowed` ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) |
| `addonsRoot` (optional) | The Add-ons root inscription's inscription ID, as named in `E3_LAUNCH`. Left out when the launch is frozen ([7.1 Add-ons root](#71-add-ons-root)) |
| `collectionType` (optional) | The collection type, the same value as in `E3_LAUNCH`: `bitmap-holders` or `open` (or the provisional `parcel-holders`). Missing or null means `bitmap-holders`; an open collection MUST state `open` explicitly ([5.2 Master](#52-master)). For listing and display; the membership check reads `E3_LAUNCH`. |
| `intendedHeights` (optional) | Open collections only, informational: the heights the launchpad intends to use for `h`, as `{ "filter": <filter>, "note": "<text>" }` with at least one of the two keys. `filter` uses the grammar in [6.4 Eligibility](#64-eligibility); `note` is plain text of at most 140 bytes, for rules the grammar can't state, such as a launchpad that only uses blocks whose hash is divisible by 420: "Block hash (display order) divisible by 420, up to block 979,979". Apps MAY display it and warn on a mismatch; it never affects membership and MUST NOT be used to exclude or hide a member ([6.8 Open collections](#68-open-collections)). |
| `mintEndHeight` (optional) | Informational, every type: the last block height at which the launchpad intends to sign mints. A declared cutoff (see the sealed and unsealed bullet below). Unsigned integer. |
| `mintEndTime` (optional) | Informational, every type: the time after which the launchpad intends to sign no more mints, as Unix time in seconds, UTC. A declared cutoff. Unsigned integer. |
| `maxSupply` (optional) | Informational, every type: the most mints the launchpad intends to sign in total. A declared cutoff. Unsigned integer, at least 1. Never the displayed supply, which is the member count ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). |
| `v` | The schema version (1) |

- `format` MUST state the art file's real content type. Readers MUST NOT reject the metadata for a type they don't support; they MAY skip rendering it.
- Readers MUST ignore unknown profile names and MUST NOT reject the metadata because of them.
- The master metadata SHOULD stay under 1 KB and MUST NOT carry rendering hints (lights, cameras, extra materials).
- A reader seeing a higher `v` SHOULD still read the fields it knows, and MUST ignore unknown keys.
- Mismatch with `E3_LAUNCH`: if a value in the master metadata differs from the same field in `E3_LAUNCH`, readers MUST use the `E3_LAUNCH` value and MAY flag the mismatch. A mismatch alone does not make a collection malformed or unsupported.
- Absent optional keys: an optional key that doesn't apply is left out, never written as null. For example, a frozen launch has no `addonsRoot` key. Readers MUST treat a missing key and a null value the same.
- The master metadata SHOULD declare `profiles` for the launch art file when it follows one, for example `["bitmap-3d/1"]` ([10 Optional profiles](#10-optional-profiles)). Profiles are optional; most art files follow none.
- No price or payout goes in the master metadata. A mint window goes there only as a declared cutoff (`mintEndHeight`, `mintEndTime`).
- Sealed and unsealed: a collection is sealed when its master metadata has at least one of `mintEndHeight`, `mintEndTime` and `maxSupply`, and unsealed when it has none. These are declarations the launchpad honors, never membership rules: no checker enforces them, and a mint signed past a cutoff, or beyond `maxSupply`, is still a member ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). These fields are the only place a new collection declares a cutoff or a maximum supply; `MINT_RULES.closeHeight` and `supplyCap` are deprecated ([5.2 Master](#52-master)).
- Readers that don't know `intendedHeights`, `mintEndHeight`, `mintEndTime` or `maxSupply` ignore them, as they ignore every unknown key; they don't change `v`.

*Template: the master inscription ([5.2 Master](#52-master), [5.3 Master metadata](#53-master-metadata)).*

```
Content type (tag 1):  text/html;charset=utf-8
Parent (tag 3):        <COLLECTION_ID>i0
Metadata (tag 5):      CBOR, shown as JSON:
  { "name": "<COLLECTION_NAME>", "description": "<DESCRIPTION>",
    "creator": "<CREATOR>", "collectionTag": "<COLLECTION_TAG>",
    "assetId": "<ART_ID>i0", "format": "text/html", "previewId": "<PREVIEW_ID>i0",
    "launchSetting": "addons-allowed", "addonsRoot": "<ADDONS_ROOT_ID>i0",
    "collectionType": "bitmap-holders", "maxSupply": 21, "v": 1 }
Body (abbreviated):
  <!doctype html> … <iframe id="art" src="/content/<ART_ID>i0" sandbox=""> …
  /*MINT-RULES-BEGIN*/
  const MINT_RULES = {
    "collection": "<COLLECTION_TAG>", "heightKey": "h",
    "parentPattern": "^(0|[1-9][0-9]*)\\.bitmap$",
    "collectionParent": "<COLLECTION_ID>i0",
    "minHeight": 0, "maxHeight": null, "eligible": null, "perBitmap": 1,
    "claimAtOrAfterN": true, "closeHeight": null, "supplyCap": null,
    "requireDelegate": true, "bitmapFirstIsFirst": true };
  /*MINT-RULES-END*/
  const E3_LAUNCH = {"type": "edition", "version": "<PLATFORM_VERSION>",
    "launchSetting": "addons-allowed", "addonsRoot": "<ADDONS_ROOT_ID>i0",
    "collectionType": "bitmap-holders"};
  /*MAKEIO-BEGIN*/ … /*MAKEIO-END*/   /*VALIDATE-BEGIN*/ … /*VALIDATE-END*/
  … display code: window.E3 = {valid, code, …}; overlay only a definite result: valid false,
    not NO_PARENT, not the master viewed on its own (7.7) …
In-page result:        steps 1-5 pass and step 6 not checked: valid null, code UNVERIFIED
                       (6.5); readers show the indexer's result
```

### 5.4 Mint children

A mint child is the item a collector owns. Its parent tags decide membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)); everything else about it is guidance.

| Envelope field (ord tag number) | Value |
| --- | --- |
| Parent (tag 3) | Membership: the collection inscription and, in a Bitmap-holder collection, exactly one `N.bitmap`, the holder's; in an open collection, only the collection inscription ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), [6.8 Open collections](#68-open-collections)). Guidance: write exactly these, in either order. |
| Delegate (tag 11) | Guidance: the master inscription's inscription ID |
| Metadata (tag 5) | Guidance: CBOR map, schema below |
| Content type (tag 1) | Guidance: optional |
| Body | Guidance: empty |
| Pointer (tag 2) (MAY) | The mint child's own output ([6.7 Mint transaction layout](#67-mint-transaction-layout)) |
| Metaprotocol (tag 7) (MAY) | A platform MAY write its own metaprotocol name; readers MUST NOT require it |

| Key | Guidance |
| --- | --- |
| `f` | Text; SHOULD equal `MINT_RULES.collection` |
| `h` | Unsigned int; in a Bitmap-holder collection, SHOULD equal N of the Bitmap parent. On a mismatch the parent decides N. In an open collection, writers MUST include it: a CBOR unsigned integer, SHOULD be no greater than the height of the block that confirms the mint child (any past block, or the block it is inscribed in, never a future block). It is not a membership input: a member with a missing, invalid or future `h` is still a member, and apps MAY show a warning and render a fallback ([6.8 Open collections](#68-open-collections)). |
| Extras (Traits only) | Name: a letter then up to 7 of `[a-z0-9_]`, not `f`/`h`. Value 1–32 bytes, no control, bidi or zero-width characters. All extras add at most 64 bytes, at most 8 fields. Platforms MAY allow fewer. |

- Platforms SHOULD write every mint child as this section describes. A mint child that departs from it is still a member, treated like any other, if it meets the membership rule ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- Edition mint children SHOULD be exactly `{f, h}`. The membership check never reads metadata, so extras never change a result. K is never in metadata. Readers MUST ignore unknown keys.
- Mint children delegate content only, so they never inherit the master metadata or its `profiles`.
- Two parent tags make ord curse the mint child (`duplicate_field`) before the jubilee; past it they are vindicated. Readers MUST NOT drop them and MUST read every parent tag, because in a Bitmap-holder collection membership depends on both.
- No fee, price or payment field goes in a mint child, the master inscription or any other inscription this standard defines.

*Template: a mint child on 840000.bitmap.*

```
Content type (tag 1):  none
Parent (tag 3):        <BITMAP_840000_ID>i0
Parent (tag 3):        <COLLECTION_ID>i0
Delegate (tag 11):     <MASTER_ID>i0
Pointer (tag 2):       1092, bytes 4404 (single mint, 546-sat inputs; 6.7)
                       4404 is 1092 as little-endian hex (0x0444 → 44 04)
Metadata (tag 5):      {"f": "<COLLECTION_TAG>", "h": 840000}, as CBOR
Body:                  empty
Result:                indexer MEMBER; in-page check UNVERIFIED, valid null (6.5)
```

### 5.5 Art file

The art file inscription is the file the master inscription renders, named by `assetId` in the master metadata. It can be any content type, for example an image, a 3D model or HTML. The master inscription's HTML view is the live view of the art, opaque by default, transparent only on request.

- Source: the art file MAY be inscribed for the launch, or the master inscription MAY point to an inscription the creator already owns, for example an existing 1/1 used as the art for an edition. Both are handled the same way.
- Custody: the art file inscription always belongs to the creator. A platform that creates it at launch SHOULD inscribe it so the new inscription lands directly in the creator's wallet (the platform never takes custody) and MUST NOT keep holding it. An art file the creator already owns stays where it is. Art files are never burned: the art can't change either way.
- Why no burn: an inscription's content is fixed, and every item shows the art by inscription ID, so whoever holds the art file can't change what the collection shows. Children of the art file are never members or add-ons (below), and a reinscription on its sat is ignored, because readers go by inscription ID ([5.7 References: inscription IDs](#57-references-inscription-ids)). Selling it is fine, since it is the creator's original. Burning it would lock nothing more: a collection can never change once its master inscription is burned and no add-ons are possible, because the Add-ons root and every set are burned or the launch named no Add-ons root ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)).
- Showing the holder: readers MAY show "Art file held by the creator".
- Children of the art file: anything inscribed as a child of the art file is never a member and never an add-on. Membership comes only from the parents ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)), and add-ons come only through the Add-ons root ([7.3 Add-ons](#73-add-ons)).

*Template: the art file inscription (an Edition: one art file for every member).*

```
Content type (tag 1):  text/html;charset=utf-8
Body (abbreviated):    <!doctype html> … <svg … aria-label="<COLLECTION_NAME>"> … </svg> …
```

### 5.6 Preview

The preview inscription is a still image of the item for thumbnails and lists, named by `previewId` in the master metadata.

- A collection SHOULD provide a preview, so marketplaces can render each mint child as an individual image.
- Format: previews SHOULD be WebP or PNG. Any image type MAY be used; platforms also accept JPEG, GIF and AVIF.
- Size: previews SHOULD be at most 512 px on the long side, opaque, and at most 50 KB of stored bytes ([4 Terminology](#4-terminology)).
- Custody: like the art file inscription ([5.5 Art file](#55-art-file)), the preview inscription always belongs to the creator. A platform that creates it at launch SHOULD inscribe it so it lands directly in the creator's wallet and MUST NOT keep holding it; a preview the creator already owns stays where it is. Previews are never burned. Readers MAY show "Preview held by the creator".
- The preview never changes after launch, because the master inscription never loads add-ons ([7.5 Layers, not replacements](#75-layers-not-replacements)).

*Template: the preview inscription.*

```
Content type (tag 1):  image/webp
Body (abbreviated):    <WebP image, 512 × 512 px, opaque, under 50 KB>
```

### 5.7 References: inscription IDs

This standard identifies inscriptions only by inscription ID.

- Identify by inscription ID, never by sat: readers, marketplaces, games and indexers MUST identify every inscription this standard names (the collection inscription, the master inscription, a member, the art file inscription, the preview inscription, the Add-ons root inscription, a set and an add-on) by its inscription ID, never by its sat or by "the latest inscription on a sat". Collectors hold their members and can reinscribe on the same sat, and so can the holder of any unburned inscription; a reinscription is a different inscription and never changes what the original one is, shows or means.
- Canonical form: every reference in `MINT_RULES`, the master metadata, add-on metadata, parent tags, the delegate tag and results uses the inscription ID (`<txid>i<n>`). Parent and delegate tags on chain are always inscription IDs, as ord defines them.
- Writers (creators, platforms, indexers, reference code) SHOULD write inscription IDs.

## 6. Membership and mint guidance

### 6.1 Membership: on chain is law

**Membership rule: a mint child is part of a collection only if the collection inscription is its parent and it meets its collection type's requirements. In a Bitmap-holder collection, one valid `N.bitmap` must also be its parent. In an open collection, no other parent is needed. Each parent's owner must sign the reveal. Any app that conforms to this standard MUST apply this rule.**

This section is the one place the membership rule is set; the rest of the document refers back to it.

**Collection types.** Membership is layered. The collection parent comes first: a mint child is a member only if the collection inscription is its parent, and only that inscription's holder can sign for it. The master inscription's `collectionType` then says what else a member needs ([5.2 Master](#52-master)). This version defines two types: the Bitmap-holder collection (`bitmap-holders`), where one valid `N.bitmap` MUST also be a parent, and the open collection (`open`), where no other parent is needed ([6.8 Open collections](#68-open-collections)). Each type names its designated parents, and a mint child that names them is a member. A missing `collectionType` means `bitmap-holders`. The parcel-holder collection (`parcel-holders`) is provisional ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)). An app MUST NOT treat children of a collection with an unknown `collectionType` as members or as non-members; it shows the collection as unsupported ([6.5 Membership check](#65-membership-check)). Sealed, unsealed and burned apply to every type, and never decide membership ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). Future versions may define other collection types.

- **The rule.** A mint child is a member of a collection when, among its parents on chain, it names:
    - the collection inscription, in every collection, and
    - in a Bitmap-holder collection, exactly one `N.bitmap`, which is a valid claim: the first valid claim for block N, inscribed in block N or later, with N at or below the chain tip ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)), or
    - in an open collection, nothing more ([6.8 Open collections](#68-open-collections)).
- **On chain is law.** Naming the collection inscription as a parent takes its holder's signature, and in a Bitmap-holder collection naming the `N.bitmap` takes the Bitmap holder's signature too, so Bitcoin enforces membership. Nothing else decides it: no pattern, eligible height, one-per-block, per-Bitmap or per-parcel limit, signature policy, cutoff or supply cap. Those are launchpad rules. If a launchpad makes a mistake and the designated parents still signed, the mint is a member.
- **Copies don't count.** In a Bitmap-holder collection, a mint child whose Bitmap parent is a copy of a Bitmap (an invalid Bitmap: a later `N.bitmap` for the same N, not the first valid claim for N) is not a member. A mint child whose `N.bitmap` parent is not a valid claim for any other reason is not a member either.
- **Only one Bitmap parent.** In a Bitmap-holder collection, extra parents are fine as long as exactly one of them is a Bitmap: a child naming two or more `N.bitmap` parents is not a member. In an open collection, extra parents of any kind, including an `N.bitmap`, don't affect membership and confer no status ([6.8 Open collections](#68-open-collections)).
- **Every member counts the same.** Readers, marketplaces and indexers MUST NOT flag, label, hide, delist or otherwise treat a member differently because of its mint: not for going beyond a 1.0 master inscription's deprecated `supplyCap`, or `perBitmap`, a Bitmap outside the height range or the `eligible` filter, a different or missing delegate or art link, wrong or missing metadata, extra parents that are not Bitmaps, its mint transaction layout, or who held the collection inscription. Two exceptions are informational. In every collection type, including Bitmap-holder collections, apps MAY show a warning on a member minted past a declared cutoff: `mintEndHeight`, `mintEndTime` or `maxSupply` in the master metadata ([5.3 Master metadata](#53-master-metadata), [6.6 Closing, burns and supply](#66-closing-burns-and-supply)). In an open collection, apps MAY also show a warning when a member's `h` is missing, invalid, in the future or outside the issuer's `intendedHeights` ([6.8 Open collections](#68-open-collections)). Either way, apps MUST NOT hide, delist, exclude or leave the member out of the supply, and its membership doesn't change.
- **The master is never a member.** The canonical master inscription, and any other master child, is not a member in any collection type. A master child is a child whose only parent is the collection inscription and which holds `MINT_RULES` ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)).
- **Supply shown is the member count.** A collection's supply is the total number of members, shown as one number. Readers MUST NOT show `maxSupply`, or a 1.0 master inscription's `supplyCap`, as the supply or split the count against it.
- **Mint guidance.** The other `MINT_RULES` fields (the height range, `eligible`, `perBitmap`, `claimAtOrAfterN`, the delegate, the `f` and `h` metadata, and, in a 1.0 master inscription, the deprecated `supplyCap` and `closeHeight`) are mint guidance, and so is the master metadata, including its declared cutoff (`mintEndHeight`, `mintEndTime`, `maxSupply`; [5.3 Master metadata](#53-master-metadata)). The height range, `eligible`, `perBitmap` and `claimAtOrAfterN` apply to Bitmap-holder collections. Launchpads use them when deciding what to co-sign. Readers never use them to exclude a child. A launchpad that co-signs a mint outside them still creates a member.
- **What Bitcoin enforces.** Only membership and the burns. The real supply lock is the burn of the collection inscription ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
- The membership check ([6.5 Membership check](#65-membership-check)) applies this rule the same way for every reader. If the data it needs can't be fetched, the result is "could not verify", never "not a member".

**Membership rules and mint settings.** Only the collection-parent rule and, in a Bitmap-holder collection, the Bitmap checks below decide membership; in an open collection, the collection parent alone does. The delegate and metadata are mint settings. This table only sorts what 6.1, 5.2 and 6.5 already say. The left column decides membership; each line gives the [6.5 Membership check](#65-membership-check) result when the rule fails. The right column never decides membership.

| Membership rules (MUST) | Mint settings (guidance for co-signers, do not decide membership) |
| --- | --- |
| **Every collection:** `collectionParent` comes from the canonical master inscription: the first master child of the collection inscription ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)) | Declared cutoffs in the master metadata: `mintEndHeight`, `mintEndTime`, `maxSupply` (informational; apps MAY warn on a member past one) |
| **Every collection:** `collectionType` is missing, `bitmap-holders` or `open` (or `parcel-holders`, in an app that implements the provisional rules, [6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)); otherwise the collection is unsupported, and no child is shown as a member or a non-member (`UNSUPPORTED_TYPE`) | The delegate (`requireDelegate`; by guidance, the master inscription) |
| **Every collection:** the mint settings name the collection inscription by inscription ID (`NOT_MEMBER`, `MALFORMED_RULES`) | Mint child metadata `f` and `h`, and Traits extras |
| **Every collection:** the mint child has at least one parent (`NOT_MEMBER`, `NO_PARENT`) | Deprecated `supplyCap` and `closeHeight` (mint guidance only in a 1.0 master inscription that sets them) |
| **Every collection:** the collection inscription, `collectionParent`, is a parent (`NOT_MEMBER`, `NO_COLLECTION_PARENT`) | The master metadata, collection order and the mint transaction layout |
| **Bitmap-holder collections:** exactly one parent is an `N.bitmap`: `text/plain`, body matching `parentPattern` (`NOT_MEMBER`, `NOT_BITMAP`) | Who held the collection inscription when the mint was signed |
| **Bitmap-holder collections:** the Bitmap's block N is at or below the chain tip (`NOT_MEMBER`, `FUTURE_BLOCK`) | Bitmap-holder collections: per-Bitmap limit, `perBitmap` (K) |
| **Bitmap-holder collections:** the `N.bitmap` was inscribed in block N or later (`NOT_MEMBER`, `BAD_BITMAP`) | Bitmap-holder collections: height range, `minHeight` and `maxHeight`, and the `eligible` filter |
| **Bitmap-holder collections:** the `N.bitmap` is the first valid claim for N, not a copy (`NOT_MEMBER`, `BITMAP_COPY`) | Bitmap-holder collections: `claimAtOrAfterN` |
| **Every collection:** the child is not a master child (`NOT_MEMBER`, `IS_MASTER`; checked only in an open collection, because in the other types the master already fails the Bitmap step) | Open collections: `intendedHeights`, the writers' `h`, and how many members share an `h` |

If data for a step can't be fetched, the result is "could not verify" (`UNVERIFIED`), never "not a member" ([6.5 Membership check](#65-membership-check)). A mint beyond a mint setting, such as an extra mint on a Bitmap that already has K items, is still a member when the left column holds, and it counts the same as every other member. Supply shows as the member count, with "Supply not locked" until the collection inscription's burn is confirmed ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

### 6.2 N.bitmap: valid Bitmap claim

This rule defines a valid Bitmap and is part of the membership test for Bitmap-holder collections.

1. The body is exactly `/^(0|[1-9][0-9]*)\.bitmap$/` with content type `text/plain` (any charset).
2. It was inscribed in block ≥ N.
3. It is the first such inscription for N by block, then tx position, then envelope order (the Bitmap first-is-first rule, ruleset 1.5). Pointers don't reorder.
4. Unbound and pre-jubilee cursed inscriptions don't count; vindicated ones do; a reinscription never replaces the first claim.

Indexers MUST enforce rule 3 at every height. The on-chain OCI module covers blocks 0–941,999 only and master inscriptions don't load it, so the indexer result is the authority, with LiveOCI as a cross-check.

*Template: an `N.bitmap` claim.*

```
Content type (tag 1):  text/plain;charset=utf-8
Body:                  840000.bitmap
```

### 6.3 Collection order

Why it exists: some questions depend on who came first. If two master children exist, which one is the master inscription? When a launchpad applies `perBitmap` or a declared `maxSupply` (or a 1.0 master inscription's `supplyCap`) before co-signing, which earlier items does it count? Collection order gives every reader the same answer, and a stable order for listing items.

The rules:

- Collection order (also called sibling order) is ord's sequence order of the collection inscription's children: first by block, then by position in the block, then by envelope order within the transaction. It is the same order as the collection inscription's child list.
- If a collection inscription has two or more master children, the first in collection order is the master inscription; readers MUST ignore the rest ([5.2 Master](#52-master)).
- Collection order never decides membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- The master inscription sits in the same child list, but it is never a member and never counts toward the supply (in a Bitmap-holder collection, it also names no Bitmap).
- A mint child MUST get the same result whether it was minted alone or in a batch.
- The order never changes when the collection inscription changes hands.

### 6.4 Eligibility

Why it exists: in a Bitmap-holder collection, a creator may want a collection only for certain Bitmaps, such as palindromes, round numbers, multiples of a number or a block range. The `eligible` filter states that choice in a form every tool evaluates the same way. It is mint guidance: launchpads use it to decide which Bitmaps they will co-sign on, and it never decides membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).

The rules:

- `eligible` is either null (every Bitmap in the height range is eligible) or a filter built from tests on the block height N.
- Tests use only the block height N, never the block hash, the block time or any other block data, so eligibility is known before the mint.
- The tests are below. N is read in base 10 with no leading zeros; digit values are text of 1–8 digits, and a `digits` mask is text of 1–10 characters.

| Test | Form | Matches when |
| --- | --- | --- |
| `palindrome`, `prime`, `fibonacci`, `powerOf10` | `{"palindrome": true}` | N is a palindrome, a prime, a Fibonacci number or a power of 10 |
| `sameDigits` | `{"sameDigits": true}` | N has two or more digits and all of them are the same (for example 7777). A one-digit N never matches. |
| `square` | `{"square": true}` | N = k × k for some integer k (a perfect square) |
| `cube` | `{"cube": true}` | N = k × k × k for some integer k (a perfect cube) |
| `mod` | `{"mod": [m, r]}` | N mod m = r, with m ≥ 2 and r < m. `{"mod": [7, 0]}` means divisible by 7. |
| `halving` | `{"halving": true}` | Shortcut for `{"mod": [210000, 0]}` |
| `difficultyAdjustment` | `{"difficultyAdjustment": true}` | Shortcut for `{"mod": [2016, 0]}` |
| `contains`, `startsWith`, `endsWith` | `{"contains": "314"}` | N's digits contain, start with or end with the given digits |
| `digitSum` | `{"digitSum": {"eq": s}}` or `{"digitSum": {"multipleOf": k}}` | The sum of N's digits equals s, or is a multiple of k (k ≥ 1) |
| `digitAt` | `{"digitAt": [p, d]}` | The digit at position p, counted from the right starting at 1, is d (0–9). No match when N has fewer than p digits. |
| `digits` | `{"digits": "8400??"}` | N has the same number of digits as the mask, and every mask character that isn't `?` equals N's digit in the same place. The mask is 1–10 characters, each 0–9 or `?`, and MUST NOT start with 0 unless it is `"0"`. `"8400??"` matches 840000–840099. |
| `range` | `{"range": [from, to]}` | from ≤ N ≤ to; from MUST NOT be larger than to |
| `heights` | `{"heights": [h, ...]}` | N is in the list of 1 to 1,000 heights |

- Tests combine with `any` (at least one matches), `all` (every one matches) and `not` (`{"not": filter}`).
- A filter is at most 3 levels deep with at most 16 tests; a `heights` list counts as one test.
- Numbers MUST be plain unsigned integers from 0 to 2^53 − 1 (9,007,199,254,740,991). Larger numbers, floats, negative numbers and numbers written as text are malformed. Every test uses an exact integer formula (squares and cubes by integer root, never floating point), so every reader gets the same answer.
- Fail closed: a filter that breaks these rules or limits, or that a tool can't evaluate exactly, never counts as a match.
- This is the one grammar for picking Bitmaps: the same filter form selects items in an add-on's `scope` ([7.4 Add-on metadata](#74-add-on-metadata)).
- Test vectors for `eligible` accompany the reference code; the set will be extended to cover `square`, `cube`, `mod`, `digits`, `digitSum`, `digitAt`, `sameDigits` and `heights`.

These tests cover every block-height rule in a sample traits rule set (divisible by 7, 9, 47 or 69; perfect square; palindrome; contains 314, 100, 420, 888 or 300; a height range) and common Bitmap patterns. Examples (informative):

```
Divisible by 7, 9, 47 or 69:
{ "any": [ {"mod": [7, 0]}, {"mod": [9, 0]}, {"mod": [47, 0]}, {"mod": [69, 0]} ] }

Contains 314, 100, 420, 888 or 300:
{ "any": [ {"contains": "314"}, {"contains": "100"}, {"contains": "420"},
           {"contains": "888"}, {"contains": "300"} ] }

Palindromes, or 840000–849999:
{ "any": [ {"palindrome": true}, {"range": [840000, 849999]} ] }

Perfect squares that are not halvings:
{ "all": [ {"square": true}, {"not": {"halving": true}} ] }

Bitmaps 840000–840099:
{ "digits": "8400??" }
```

### 6.5 Membership check

Why it exists: marketplaces, indexers, collectors and the master inscription itself need one shared way to apply the membership rule ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). The check runs through ord recursion, so anyone can run it without trusting any one indexer.

How it works: the input is a mint child `C`, its canonical master inscription's mint settings, `MINT_RULES` (`R`), and the collection type `T`, read from `E3_LAUNCH.collectionType` in the same master inscription (missing means `bitmap-holders`, [5.2 Master](#52-master)). The check reads only `T`, `R.collectionParent` and, in a Bitmap-holder collection, `R.parentPattern`. In an open collection it reads only the parents and, for step 3m, a child's content type and, in one narrow case, its body. First, if `T` is an unknown type, stop: the result is `UNSUPPORTED_TYPE`. Next, if `R` names no collection inscription, the result is `MALFORMED_RULES`. Then run the steps in order; the first step that fails gives the reason. If a step can't fetch the data it needs, the result is "could not verify". Never guess from partial data.

Every collection:

1. **Has a parent** (`NO_PARENT`): `/r/parents/C` lists at least one parent.
2. **Has the collection inscription as a parent** (`NO_COLLECTION_PARENT`): `R.collectionParent` is a parent.

Bitmap-holder collections (`T` is `bitmap-holders`):

3. **Has exactly one N.bitmap parent** (`NOT_BITMAP`): exactly one parent other than `R.collectionParent` has content type `text/plain` (any charset) and a body matching `R.parentPattern`, and its number is N ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim), rule 1). The step fails if no parent matches or if two or more do. A parent whose text matches but whose content type is not `text/plain` is not an `N.bitmap`. Never fetch the collection inscription. Other parents that are not Bitmaps don't matter.
4. **The Bitmap's block exists** (`FUTURE_BLOCK`): N is at most the chain tip (`/r/blockheight`).
5. **The Bitmap was inscribed in time** (`BAD_BITMAP`): it was inscribed in block N or later.
6. **The Bitmap is the first claim** (`BITMAP_COPY`): it is the first valid claim for N, not a copy ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)).

Open collections (`T` is `open`). Skip every Bitmap step (3–6). The collection inscription as a parent is all a mint child needs:

- **3m. Is not a master child** (`IS_MASTER`): the master inscription is never a member ([5.2 Master](#52-master), [6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). `C` is a master child when its only parent is `R.collectionParent`, its content type (`/r/inscription/C`) is `text/html`, and its body (`/content/C`, after any content-encoding) contains a `MINT_RULES` block. Fetch the body only when the first two conditions hold; a normal mint child has no content type, so it costs no body fetch. If `C` is a master child the step fails; otherwise the mint child is a member. If a needed fetch fails, the result is "could not verify". No step needs an indexer, and the check never reads `h` or any other metadata.
- **Warnings, optional (`HEIGHT_WARNING`).** After a member result, an app MAY read `/r/metadata/C` and `/r/inscription/C` and attach the warning `HEIGHT_WARNING` when `h` is missing, isn't a CBOR unsigned integer, or is greater than the height of the block that confirmed `C` (writers MUST include a valid `h`, [5.4 Mint children](#54-mint-children)). A warning is informational: it never changes the result, never makes a mint child a non-member, and apps render a fallback for the item (for example the block it was confirmed in, or a placeholder). A failed fetch for a warning is not a warning and not an error.

Parcel-holder collections (`T` is `parcel-holders`, provisional): steps P3–P6 in [6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional). An app that doesn't implement the provisional rules stops at the start with `UNSUPPORTED_TYPE`.

| Outcome | Code | When |
| --- | --- | --- |
| Member | `MEMBER` (master code MAY report `OK` only when it checked step 6, or step 3m in an open collection). In an open collection, an optional informational warning `HEIGHT_WARNING` MAY accompany it | Every step for the collection's type passes |
| Unsupported collection type: neither a member nor a non-member | `UNSUPPORTED_TYPE` (`valid` null) | `collectionType` is not missing, `bitmap-holders` or `open` (or `parcel-holders`, in an app that implements the provisional rules); the app shows the collection as unsupported |
| Not a member: malformed mint settings | `NOT_MEMBER`, `MALFORMED_RULES` | `MINT_RULES` names no collection inscription |
| Not a member: no parent | `NOT_MEMBER`, `NO_PARENT` | Step 1 fails |
| Not a member: no collection inscription parent | `NOT_MEMBER`, `NO_COLLECTION_PARENT` | Step 2 fails |
| Not a member: no N.bitmap parent, or more than one | `NOT_MEMBER`, `NOT_BITMAP` | Step 3 fails, including when the only matching text is in a parent that is not `text/plain` |
| Not a member: the Bitmap claims a future block | `NOT_MEMBER`, `FUTURE_BLOCK` | Step 4 fails |
| Not a member: the Bitmap was inscribed before its block | `NOT_MEMBER`, `BAD_BITMAP` | Step 5 fails |
| Not a member: the Bitmap is a copy | `NOT_MEMBER`, `BITMAP_COPY` | Step 6 fails |
| Not a member: a master child (open collections) | `NOT_MEMBER`, `IS_MASTER` | Step 3m fails |
| Could not verify | `UNVERIFIED` | Data needed for a step can't be fetched, or, in a Bitmap-holder collection, step 6 was not checked |

- Malformed mint settings (`MALFORMED_RULES`): if `MINT_RULES` names no collection inscription (`collectionParent` missing or not an inscription ID), the mint settings are malformed and no child is a member under them.
- The check reads nothing else: not the delegate, the mint child's metadata (including `h`), the master metadata, the mint guidance or collection order, so none of them can change the result. The only extra read is step 3m's content type and, in one narrow case, body, in an open collection.
- `UNSUPPORTED_TYPE` is not a membership result: it means this version of the standard can't decide membership for that collection. Apps MUST NOT count, list or flag its children as members or as non-members.
- The check never reads `bitmapFirstIsFirst`: step 6 always requires the first valid claim for N, whatever the field says ([5.2 Master](#52-master)).
- Burning the master inscription never changes the result ([7.7 Master burn](#77-master-burn)).
- In-page check, open collections: every step runs through recursion, so the master inscription's in-page check can report a definite result, member or not. The master inscription viewed on its own reports `IS_MASTER` (no banner, [7.7 Master burn](#77-master-burn)).
- In-page check, Bitmap-holder collections: the master inscription can't detect a copied Bitmap, because step 6 needs an indexer ([12.5 Known gap: first-is-first](#125-known-gap-first-is-first)). When step 6 is not checked, the master inscription MUST NOT present a definite member result: if steps 1–5 pass, it reports `valid = null` (code `UNVERIFIED`), and readers show the indexer's result. A failure at steps 1–5 is still a definite non-member result.
- The code `NO_COLLECTION_PARENT` and the field `collectionParent` keep their names for compatibility; both refer to the collection inscription.

Authority: a copied master inscription could say anything, so indexers and marketplaces MUST decide membership from the parents themselves and take `collectionParent` from the canonical master inscription: the first master child of the collection inscription ([5.2 Master](#52-master)), identified by inscription ID. Unconfirmed mint children can't be checked yet.

### 6.6 Closing, burns and supply

This section covers the supply lock, how every burn in this standard is made and detected, the sealed and unsealed declarations, and how supply is shown to users. Two separate labels apply to every collection type: sealed or unsealed (a declaration), and burned or not (the chain). None of them decides membership.

**Closing.** The mint closes by burning the collection inscription. The burn is the real supply lock: no mint child can name the collection inscription after it. It is final, so burn only after the last intended mint confirms. Burning is the recommended end state for every collection, whatever its type. A collection whose collection inscription has been burned is a burned collection. Other burns (the master inscription, the Add-ons root inscription, a set) are made the same way, but none of them is a supply lock: only the collection inscription's burn stops new members.

**The burn output.** A burn sends the inscription to a valued `OP_RETURN` output, and ord charms it `burned`. An `OP_RETURN` output has no address; it is identified by its output script. The closing burn of the collection inscription, and only that burn, uses this script:

`6a126269746d61702d6d696e742d636c6f736564`

Read from the left: `6a` is the `OP_RETURN` opcode; `12` means "push the next 18 bytes" (hexadecimal 12 is 18); and the 18 bytes are the text `bitmap-mint-closed` in hexadecimal. New closing burns SHOULD use this `OP_RETURN` form. An older P2WSH burn form also exists, and readers MUST treat both forms as closed.

Every other burn (the master inscription, the Add-ons root inscription, a set) SHOULD use the neutral tag `bitmap-burn` instead, with this script:

`6a0b6269746d61702d6275726e`

Here `0b` means "push the next 11 bytes", and the 11 bytes are the text `bitmap-burn`. The tags are for people reading the transaction; they never decide whether something is burned.

*Template: a burn transaction (here, the closing burn of the collection inscription).*

```
Input 0:   <COLLECTION_ID>i0 (its UTXO, value V, signed by its holder)
Input 1:   fee UTXO
Output 0:  V sats (the whole inscription UTXO) to 6a126269746d61702d6d696e742d636c6f736564
           (OP_RETURN "bitmap-mint-closed")
Output 1:  change
Every other burn (master inscription, Add-ons root inscription, set): the same,
with output 0 to 6a0b6269746d61702d6275726e (OP_RETURN "bitmap-burn").
```

**Detecting a burn.** Readers and indexers MUST treat an inscription as burned only when ord reports the `burned` charm for it (`charms` in `/r/inscription/<id>`) or its current output is a confirmed `OP_RETURN`. They MUST count only confirmed burns, MUST NOT rely on any text in the `OP_RETURN`, and MUST treat a failed fetch as unknown, never as burned. This applies to every burn in this standard, whichever tag it carries or if it carries none; for the collection inscription, readers also accept the P2WSH form.

**Unburned collections.** The standard allows a collection whose collection inscription is never burned. It has no on-chain end, and whoever holds the collection inscription can co-sign new mints for as long as it is unburned. Version 1.0 called this an "open mint"; the rules are unchanged, and the term "open mint" is retired, not reused. The new collection type is the open collection ([6.8 Open collections](#68-open-collections)) ([5.1 Collection inscription](#51-collection-inscription), [9 Security and reader considerations](#9-security-and-reader-considerations)).

**Sealed and unsealed (declared cutoffs).** A collection is sealed when its master metadata declares a cutoff: `mintEndHeight` (a last block height), `mintEndTime` (an end time) and/or `maxSupply` (a maximum supply), and unsealed when it declares none ([5.3 Master metadata](#53-master-metadata)). An unsealed collection's mint runs indefinitely, until all its artifacts are minted, the launchpad stops signing, or the collection is burned. Both are declarations the launchpad honors. They are not enforced by Bitcoin, and checkers do not enforce them: a mint signed past a cutoff, or beyond `maxSupply`, by a launchpad that made a mistake is still a member, because the designated parents signed it ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). In every collection type, including Bitmap-holder collections, apps MAY show an informational warning on such a member. They MUST NOT hide, delist or exclude it, or leave it out of the supply, and its membership doesn't change ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).

**Supply labels.** Show sealed or unsealed and burned or not burned separately, for every collection, whatever its type.

- Burned status comes only from the chain. Readers and marketplaces MUST NOT describe a collection's supply as locked, capped or final unless the collection inscription's burn is confirmed. In particular they MUST NOT describe a sealed collection's declared cutoff or an unburned collection's supply as locked.
- While the collection inscription is unburned, they SHOULD show "Supply not locked" (or "Not burned"). Once its burn is confirmed, they MAY show "Burned" or "Supply locked".
- Sealed status is a declaration: they SHOULD show it as one, for example "Sealed: declared end at block 900000" or "Declared max supply 21 (not enforced on chain)", or "Unsealed: no declared end". A declared cutoff never makes supply locked, and readers still show supply as the member count, never as a fraction of `maxSupply` ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- On chain, a collection meant to stay unburned looks the same as one that will be burned later, so the burned label depends only on the burn, never on a platform's stated plans.

**Displayed supply.** Supply is shown as the member count ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)); the burned label depends only on the burn, and a declared cutoff never changes the count.

**Starting over.** Before the master inscription is inscribed, a creator who finds a mistake simply inscribes a corrected art file or preview and names it in the master inscription; the old one stays with the creator and counts for nothing. Once the master inscription exists it can't be replaced: the first master child wins ([5.2 Master](#52-master)). To start over, the creator, or a platform on the creator's behalf, burns the collection inscription with the `bitmap-mint-closed` tag, then launches a new collection with a new collection inscription and a new master inscription. This burn can be made at any time, including before the planned end; an early close is the same burn, with no new tag. Members confirmed before the burn stay members of the burned collection.

### 6.7 Mint transaction layout

Normative, for interoperability. This layout is for Bitmap-holder collections. Open collections use the shorter layout in [6.8 Open collections](#68-open-collections); the parcel-holder layout is provisional ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)). Platforms, wallets and co-signing tools that build or sign mint transactions MUST use this layout, so that any Bitmap holder's wallet and any collection inscription holder's signer can check and sign the same transaction. The layout is not a membership input: a mint child minted with another layout is still a member if [6.1 Membership: on chain is law](#61-membership-on-chain-is-law) holds.

One reveal MAY carry several mint children, and the standard sets no cap (the 400,000 WU standard relay limit allows about 500 safely). Platforms MAY cap lower. Child j is the j-th inscription envelope in the commit input, and it names Bitmap j and the collection inscription as its parents.

| | Inputs, in order | Outputs, in order |
| --- | --- | --- |
| Single mint | 1. Bitmap; 2. collection inscription; then any other inputs (such as a buyer's funding inputs); last, the commit | 1. Bitmap returned; 2. collection inscription returned; 3. mint child (330 sats); then payment, fee and change outputs |
| Several mint children (1..N) | Bitmaps 1..N; then the collection inscription; then any other inputs; last, the commit | Each Bitmap returned (1..N, same order); then the collection inscription returned; then mint children 1..N (330 sats each); then payment, fee and change outputs |

- Returned outputs: each returned output MUST have exactly the value of the input it returns and come in the same order, so every Bitmap and the collection inscription land back at the same offset of their own output. Each Bitmap returns to its holder and the collection inscription returns to its holder (or is burned, when the mint closes).
- Fresh sats: each mint child sits at offset 0 of its own 330-sat output on a fresh sat, never on a Bitmap or collection inscription sat.
- Input order: the designated parent inputs first (each Bitmap, 1..N, then the collection inscription), then any other inputs, such as a buyer's funding inputs, then the commit input last. The child envelopes stay in the last input.
- Output order: the returned parent outputs, then mint children 1..N (330 sats each, on fresh sats), then payment, fee and change outputs.
- Other inputs add no outputs before the mint children, so R and the pointer below don't change. Their sats flow, in input order, into the mint child outputs and the outputs after them, so other inputs SHOULD carry no inscriptions.
- The commit input is the reveal input that carries the inscription envelopes. It carries no existing inscription.
- Pointer: ord's pointer (tag 2) is a sat offset across all of the reveal's outputs, counted from the first sat of the first output. Let R be the sum of the values, in sats, of the returned outputs (every returned Bitmap output plus the returned collection inscription output). Numbering the mint children from 1, child j's pointer is R + 330 × (j − 1), which is the first sat of its own 330-sat output. (Numbered from 0, the same pointer is R + 330 × j.) For a single mint, the pointer is R: the Bitmap output's value plus the collection inscription output's value.
- Signatures: the Bitmap holder signs the Bitmap inputs (key path, `SIGHASH_ALL`), and the collection inscription holder signs its input. A buyer signs its own funding inputs. Every input is in place before anyone signs, because `SIGHASH_ALL` commits to the whole transaction. The commit input is signed through the inscription script by whoever built the commit, normally the platform. Each signer SHOULD check the whole transaction against this layout before signing ([9 Security and reader considerations](#9-security-and-reader-considerations)).
- Payment, fee and change outputs are platform-specific and never affect validity or membership.
- The child envelopes sit in the last input, not the first; ord vindicates such inscriptions after the jubilee, as it does the duplicate parent tag ([5.4 Mint children](#54-mint-children)).

See [13 Worked examples](#13-worked-examples) for a worked example.

### 6.8 Open collections

New in 1.1. In an open collection, the collection inscription is the only designated parent: any child that names it, signed by its holder, is a member. A mint child never needs a Bitmap parent. The platform that holds the collection inscription, the launchpad, decides who may mint and what it signs, for example the winners of a live game in which items appear on Bitmap maps, or only Bitmaps whose claim transaction hash ends in certain digits. Writers tie each mint child to a Bitcoin block through its height, `h`. Nothing about Bitmap-holder collections changes.

The rules:

1. **Type value.** An open collection's `collectionType` is `open`. Writers MUST state it explicitly in `E3_LAUNCH` and in the master metadata ([5.2 Master](#52-master), [5.3 Master metadata](#53-master-metadata)). A missing or null value still means `bitmap-holders`. That is safe: an open collection that wrongly leaves out its type reads as a Bitmap-holder collection, whose members need a Bitmap parent, so its mint children show as non-members, never as wrong members.
2. **Membership.** A mint child is a member of an open collection when it names the collection inscription as a parent, and is not a master child (rule 7). No other parent is required, and nothing else is checked. Naming the collection inscription takes its holder's signature, so Bitcoin enforces membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
3. **Extra parents.** If a mint child names more parents, such as an `N.bitmap`, they don't affect membership and confer no status. Apps MUST NOT display a member as Bitmap-linked, holder-minted or "native" because of an extra parent. This type has no optional Bitmap parent.
4. **Height.** Mint child metadata has the same shape as in every collection, `{f, h}`, plus optional extras under the Traits rules ([5.4 Mint children](#54-mint-children)). Writers MUST include `h`, a CBOR unsigned integer, and SHOULD NOT give a value greater than the height of the block that confirms the mint child: `h` can name any past block, or the block the mint child is inscribed in, never a future block. `h` is not a membership input. A mint child with a missing, invalid or future `h` is still a member. Apps MAY show a warning for it (`HEIGHT_WARNING`, [6.5 Membership check](#65-membership-check)) and render a fallback, and MUST NOT hide, delist or leave it out of the supply.
5. **Launchpad rules.** Patterns, eligible heights, one item per block, signature policy, cutoffs, supply caps and similar limits are the launchpad's rules, not membership rules: on chain is law. If a launchpad makes a mistake and the collection inscription's holder still signed, the mint is a member. Many members may share the same `h`, and apps MAY show how many do.
6. **Intended heights (optional, informational).** The master metadata MAY describe the heights the launchpad intends to use, in `intendedHeights` ([5.3 Master metadata](#53-master-metadata)): for example heights containing 111, as `{"filter": {"contains": "111"}}`, or, as a `note`, a launchpad rule the grammar can't state, such as "Block hash (display order) divisible by 420, up to block 979,979" (the launchpad, not the standard, decides which blocks get a mint). Apps MAY display it and MAY warn when a member's `h` falls outside it, but it MUST NOT affect membership, and apps MUST NOT exclude, hide or delist a member because of it.
7. **Master inscription.** The master inscription is never a member, in any type. In an open collection it is identified by its role, not by any metadata: a child of the collection inscription whose only parent is the collection inscription and which holds `MINT_RULES` is a master child, and a master child is never a member (`IS_MASTER`, [5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)). This holds even though it names the collection inscription.
8. **Supply and cutoffs.** An open collection can be sealed or unsealed (a declared cutoff) and burned or not, like every other type. Declared cutoffs are launchpad rules and never decide membership. Burning the collection inscription makes supply final ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

**Mint settings.** `collectionParent` is required, as in every collection. `requireDelegate` and the `f` metadata are mint guidance, as in every collection. `supplyCap` and `closeHeight` are deprecated: writers SHOULD set both to `null`, and a cutoff goes in the master metadata ([5.2 Master](#52-master), [5.3 Master metadata](#53-master-metadata)). The Bitmap-holder fields have no meaning in an open collection ([5.2 Master](#52-master)). Who may mint, and any discount or perk, is the launchpad's policy, outside the standard.

**Membership check.** The check keeps its usual order: unsupported type, then malformed mint settings, then steps 1 and 2 (the collection parent), then step 3m (not a master child), skipping every Bitmap step ([6.5 Membership check](#65-membership-check)). It reads no mint child metadata. Every step uses ord recursion, so anyone can check an open collection's members, including the master inscription's in-page check, without an indexer.

**Mint transaction layout.** Open collection transactions have no Bitmap inputs. Launchpads SHOULD use the layout in [6.7 Mint transaction layout](#67-mint-transaction-layout) without them: the inputs are the collection inscription, then any other inputs (such as a buyer's funding inputs), then the commit last, which carries the child envelopes; the outputs are the collection inscription returned, then mint children 1..N (330 sats each, on fresh sats), then payment, fee and change outputs. Other inputs add no outputs before the mint children, so R is the value of the returned collection inscription output, and child j's pointer is R + 330 × (j − 1). Each envelope names only the collection inscription as its parent. See [13 Worked examples](#13-worked-examples) for a single mint with a buyer's funding input.

**Rendering and discovery.** Apps render a member from its `h` when it is valid, for example from block data through ord's recursive endpoints such as `/r/blockinfo/<h>`, and use a fallback when it is not. Collection previews work as in every collection ([5.6 Preview](#56-preview)). Members are the children of the collection inscription, other than master children, so no lookup of Bitmap ownership is needed. Add-on scopes select members by `h` ([7.4 Add-on metadata](#74-add-on-metadata)).

**Display.** Marketplaces and wallets SHOULD label these collections "Open collection" and MUST NOT describe them as Bitmap-holder collections. They SHOULD show sealed or unsealed (declared) and burned or not burned (on chain) separately, as for every collection ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

*Template: an open collection's master inscription and a mint child.*

```
Master inscription
Content type (tag 1):  text/html;charset=utf-8
Parent (tag 3):        <COLLECTION_ID>i0
Metadata (tag 5):      CBOR, shown as JSON:
  { "name": "<COLLECTION_NAME>", "description": "<DESCRIPTION>",
    "creator": "<CREATOR>", "collectionTag": "<COLLECTION_TAG>",
    "assetId": "<ART_ID>i0", "format": "text/html", "previewId": "<PREVIEW_ID>i0",
    "launchSetting": "frozen", "collectionType": "open",
    "intendedHeights": { "filter": {"contains": "111"} },
    "mintEndHeight": 900000, "maxSupply": 1000, "v": 1 }
Body (abbreviated):
  /*MINT-RULES-BEGIN*/
  const MINT_RULES = {
    "collection": "<COLLECTION_TAG>", "heightKey": "h",
    "parentPattern": "^(0|[1-9][0-9]*)\\.bitmap$",
    "collectionParent": "<COLLECTION_ID>i0",
    "minHeight": 0, "maxHeight": null, "eligible": null, "perBitmap": 1,
    "claimAtOrAfterN": true, "closeHeight": null, "supplyCap": null,
    "requireDelegate": true, "bitmapFirstIsFirst": true };
  /*MINT-RULES-END*/
  const E3_LAUNCH = {"type": "traits", "version": "<PLATFORM_VERSION>",
    "launchSetting": "frozen", "collectionType": "open"};

Mint child
Content type (tag 1):  none
Parent (tag 3):        <COLLECTION_ID>i0
Delegate (tag 11):     <MASTER_ID>i0
Pointer (tag 2):       546, bytes 2202 (collection inscription output of 546 sats)
Metadata (tag 5):      {"f": "<COLLECTION_TAG>", "h": 871111}, as CBOR
Body:                  empty
Result:                MEMBER (it names the collection inscription); the in-page
                       check gives the same definite result
```

### 6.9 Parcel-holder collections (provisional)

New in 1.1, provisional. Many builders build on parcels, not only on whole Bitmap districts, and building on either is a valid use of Bitmap. A parcel-holder collection lets parcel holders mint, the way a Bitmap-holder collection lets Bitmap holders mint. This is an important collection type, raised in feedback on 1.0, so this version describes it now, consistent with the other types: its designated parents are the collection inscription and a parcel.

**Status: provisional.** The rules below are this version's best current statement. They depend on parcel indexing, and indexers don't yet agree on what counts as a parcel (Open questions, below). So in this version:

- An app MAY implement these rules, or MAY report every parcel-holder collection as unsupported (`UNSUPPORTED_TYPE`, [6.5 Membership check](#65-membership-check)). Either way it conforms. An app MUST NOT apply any other rules to `parcel-holders`.
- A later version will mark the type final, possibly with changes. If the final rules differ, a collection launched under these provisional rules could read differently. Creators and platforms SHOULD NOT launch parcel-holder collections on mainnet until the type is final.
- Nothing here changes Bitmap-holder or open collections, and district rules don't change.

The provisional rules:

1. **Type value.** `collectionType` is `parcel-holders`, written explicitly in `E3_LAUNCH` and the master metadata, as for open collections. A missing value means `bitmap-holders`, never `parcel-holders`.
2. **Parcel.** A parcel is a `text/plain` inscription (any charset) whose body is exactly `i.N.bitmap`, matching `/^(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.bitmap$/`, where N is the block height of its Bitmap district and i is a transaction index in block N.
3. **Membership.** On chain is law, as in every type: a mint child is a member when, among its parents on chain, it names the collection inscription and exactly one valid parcel (the designated parents). Each parent's holder signs the reveal, so the parcel holder signs, and Bitcoin enforces membership. Nothing else decides it.
4. **Valid parcel.** What counts as a valid parcel defines the designated parent, so it is part of the type. Pending agreement, a valid parcel is expected to need at least: (a) N at or below the chain tip; (b) i below the number of transactions in block N; (c) the parcel is a child of the valid Bitmap claim for N ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)); and (d) it is the first such parcel inscription for `i.N`, by the same first-is-first order as Bitmaps. None of this is final (Open questions 1–3).
5. **Extra parents.** Extra parents that are not parcels, including the parcel's own `N.bitmap`, don't affect membership and confer no status. A mint child naming two or more parcels has no single designated parcel and is not a member; this mirrors the Bitmap-holder rule (Open question 10).
6. **Height.** Writers SHOULD set `h` to N of the parcel's district. `h` is not a membership input, and the check never reads it.
7. **Launchpad rules.** Limits such as one mint per parcel, patterns, eligible parcels, signature policy, cutoffs and supply caps are the launchpad's rules, never membership: if the parcel holder and the collection inscription's holder signed, the mint is a member. Until a field is defined, launchpads SHOULD co-sign at most one mint per parcel per collection (Open question 5).
8. **Supply and cutoffs.** Sealed or unsealed (a declared cutoff) and burned or not apply as for every type ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

**Check (provisional).** After steps 1 and 2 of [6.5 Membership check](#65-membership-check):

- **P3. Has exactly one parcel parent** (`NOT_PARCEL`): exactly one parent other than the collection inscription is a `text/plain` inscription whose body matches rule 2.
- **P4. The parcel's block exists** (`FUTURE_BLOCK`): N is at most the chain tip.
- **P5. The parcel is valid** (`BAD_PARCEL`): it passes the parcel validity rule (rule 4).
- **P6. The parcel is the first claim** (`PARCEL_COPY`): it is the first valid parcel for `i.N`.

Steps P5 and P6 need a parcel indexer, so an in-page check reports `UNVERIFIED` (`valid` null) when steps 1 to P4 pass, as it does for step 6 ([12.5 Known gap: first-is-first](#125-known-gap-first-is-first)). The codes `NOT_PARCEL`, `BAD_PARCEL` and `PARCEL_COPY` are provisional.

**Mint transaction layout (provisional).** The layout in [6.7 Mint transaction layout](#67-mint-transaction-layout), with each parcel in the place of a Bitmap.

**Display and indexing.** Label these collections "Parcel-holder collection", with "(provisional)" while the type is provisional, and show the parcel (`i.N.bitmap`) with each item. Finding members and checking parcels needs a parcel indexer; the on-chain OCI module and LiveOCI cover Bitmap districts, not parcels.

**Open questions.** To be settled before the type is final. Feedback is welcome in this repository's issues.

1. What counts as a parcel: the exact format, the transaction-index limit, being a child of the valid district, first qualifying reveal wins, and whether any staking or other step is required. How are cursed or reinscribed districts and parcels handled?
2. Indexer agreement: which parcel indexers are consistent enough to rely on, and how should apps cross-check them?
3. Trustless verification: which on-chain or recursive endpoints let an app verify a parcel and its holder without trusting one indexer? Can the transaction count of block N be read through recursion?
4. Ownership at mint: beyond the parcel holder signing, should the standard require the new item to go to the parcel holder?
5. Per-parcel limit: read `perBitmap` as "per parcel", or add a `perParcel` field? (A launchpad rule either way.)
6. Parcels of parcels: can a parcel be divided further, and would such a part count as a parcel?
7. Districts and parcels together: should an item be allowed to name both a district and one of its parcels, and what would that mean?
8. Add-on scope: should a scope select parcels by `i.N` as well as by height N, since several parcels share one N ([7.4 Add-on metadata](#74-add-on-metadata))?
9. Display: how should district-level and parcel-level artifacts show side by side in the same world?
10. Several parcels: should a child naming two or more parcels be a member (and of which parcel), or, as drafted, not a member because it has no single designated parcel?


## 7. Add-ons (optional, off by default)

Add-ons let a creator publish extras for a collection after launch, such as animation clips, sounds, avatar and wearable versions, or AI personas, to enhance the whole collection or parts of it over time. They are optional, opt-in and off by default, and they never change the minted art.

### 7.1 Add-ons root

The Add-ons root inscription is the key to add extras. A launch MAY inscribe a small Add-ons root inscription before the master inscription; the master inscription names it in `E3_LAUNCH` and in the master metadata as `addonsRoot: <id>` ([5.2 Master](#52-master), [5.3 Master metadata](#53-master-metadata)). The root exists only when the launch is Add-ons allowed, and the creator holds it. A launch that names none is frozen from launch: no add-ons, ever. That is the default.

Root custody: the root is the collection's only long-lived key, because it can create new sets for as long as it is unburned. Creators SHOULD keep the root in cold storage and use it only to inscribe a new set (and finally to burn it). Nothing else ever needs the root's key. A platform that inscribes the root for a creator SHOULD transfer it to the creator.

*Template: the Add-ons root inscription.*

```
Content type (tag 1):  text/plain;charset=utf-8
Body:                  <ADDONS_ROOT_NOTE> (any short text/plain note)
```

### 7.2 Sets

The creator MAY inscribe any number of add-on sets, each a bundle, as children of the Add-ons root, at any time; add-ons are children of a set. Each set carries CBOR `{ name, kinds? }`.

| Set CBOR key | Meaning |
| --- | --- |
| `name` | The set's name |
| `kinds` (optional) | Advisory: the add-on kinds the set is meant to hold, e.g. `animation`, `avatar`, `sound` |

`kinds` is advisory. Readers MUST NOT refuse an add-on because its `kind` isn't listed in its set's `kinds`, and add-on resolution never reads `kinds` ([7.4 Add-on metadata](#74-add-on-metadata)).

Set custody: creators SHOULD inscribe each new set straight to a working (hot) wallet, use that wallet to inscribe the set's add-ons, and SHOULD burn the set once it is done. A leaked working-wallet key then exposes only that one open set, never the root or other sets.

*Template: a set inscription.*

```
Content type (tag 1):  text/plain;charset=utf-8
Parent (tag 3):        <ADDONS_ROOT_ID>i0
Metadata (tag 5):      {"name": "<SET_NAME>", "kinds": ["avatar", "sound", "persona"]}
Body:                  <SET_NOTE> (any short text/plain note)
```

### 7.3 Add-ons

An add-on is a child of a set, not directly of the root. Only the set's holder can inscribe one.

- Authority: an add-on is official only because it descends, through its set, from the Add-ons root named in the master inscription's `addonsRoot`. Files published anywhere else, including children of the art file or the master inscription, are not add-ons of the collection, whatever they declare.
- Data, not code: creators SHOULD make add-ons data files, not code: 3D (for example GLB animation clips or models), images or textures, audio, or data such as JSON. Readers MUST never execute code from an add-on, whatever its content type. Add-on code would come from whoever holds a set, not from the platform, so running it could let a hacked or malicious set drain a user's wallet, steal their data or hijack the page.
- No format ban: the standard does not ban any format, because a ban could not be enforced: whoever holds a set can inscribe anything under it. Platforms MAY set stricter rules in their own creator tools ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms), [11.2 Example: Orange.City](#112-example-orangecity)).
- Readers SHOULD apply the same size limits and fail-closed parsing to add-ons that they use for art files ([9 Security and reader considerations](#9-security-and-reader-considerations)).

Examples of add-ons (informative):

- Avatar versions of the items, and wearables ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles))
- Game-ready models
- Alternate styles: pixel, voxel, seasonal
- Sound: themes and effects
- Lore and trait data (JSON)
- AI personas, as data only: personality, voice, backstory; never code

### 7.4 Add-on metadata

Each add-on MUST carry CBOR metadata `{ kind, scope, replaces?, profiles? }`.

| CBOR key | Meaning |
| --- | --- |
| `kind` | Text: what the add-on is, e.g. `animation`, `avatar`, `sound`. There is no fixed list; an app simply doesn't use add-ons of a kind it doesn't support, and never treats an unknown kind as an error. |
| `scope` | Which items the add-on applies to (below) |
| `replaces` (optional) | The inscription ID of one earlier add-on in the same set that this one supersedes. It removes only that one add-on, whatever its scope level, before "latest wins" is applied; it never clears a whole level. |
| `profiles` (optional) | Profiles this add-on follows, in the same `name/major` format as the master metadata's ([10.1 How profiles work](#101-how-profiles-work)) |

An add-on SHOULD declare `profiles` when it follows one, for example `["bitmap-avatar/1"]` for an avatar version ([10 Optional profiles](#10-optional-profiles)). Profiles are optional; most add-ons follow none.

*Template: an add-on (an avatar version for the whole collection).*

```
Content type (tag 1):  model/gltf+json
Parent (tag 3):        <SET_ID>i0
Metadata (tag 5):      {"kind": "avatar", "scope": "collection",
                        "profiles": ["bitmap-avatar/1"]}
Body (abbreviated):    {"asset":{"version":"2.0","generator":"<GENERATOR>"}, … }
```

Why scope is required: the common case for games is a 3D model or animation for one specific item, not the whole collection. Without a declared scope, two games would interpret the same add-on differently, which breaks interoperability. In a Bitmap-holder collection, every member is tied to one `N.bitmap`, so the Bitmap height N (decided by the member's Bitmap parent, [5.4 Mint children](#54-mint-children)) is the item identifier. In an open collection, the item's height is its `h`, and many members can share one `h`, so a height-list or filter scope applies to every member with that `h` ([6.8 Open collections](#68-open-collections)). Scope uses N and nothing else: never trait values, other metadata or off-chain data.

A scope takes exactly one of three forms:

- **The whole collection.** Applies to every member. Example: `"collection"` on a walk clip for every item. An app uses it for any item that has no more specific add-on of the same kind.
- **Specific Bitmaps.** Applies to the members on the listed Bitmap heights, 1 to 1,000 of them. Example: `[840000, 840021]` for custom models of the items on 840000.bitmap and 840021.bitmap. An app uses it for those items ahead of any filter or collection-wide add-on. With `perBitmap` above 1, one height can cover more than one item.
- **A filter.** Applies to the members whose Bitmap height passes a filter, written as `{ "filter": <filter> }`. The filter is exactly the one defined in [6.4 Eligibility](#64-eligibility), with the same tests, combinators and limits as `eligible`. Examples: `{ "filter": { "digits": "8400??" } }` for every Bitmap from 840000 to 840099, and `{ "filter": { "any": [ {"mod": [7, 0]}, {"square": true} ] } }` for every Bitmap divisible by 7 or a perfect square. An app uses a match ahead of any collection-wide add-on.

*Template: a filter-scoped add-on (an AI persona as data for Bitmaps 840000–840099).*

```
Content type (tag 1):  application/json
Parent (tag 3):        <SET_ID>i0
Metadata (tag 5):      {"kind": "persona", "scope": {"filter": {"digits": "8400??"}}}
Body (abbreviated):    {"name": "<PERSONA_NAME>", "personality": […], "voice": {…},
                        "backstory": "…"}
```

Written without the `filter` wrapper, as `{"digits": "8400??"}`, the same scope is malformed and the add-on is ignored.

A height list or filter that matches no member applies to nothing. The exact grammar, for implementers (CBOR, shown as JSON):

```
scope   = "collection"
        | [ height, ... ]                 1 to 1,000 heights
        | { "filter": filter }            a filter as defined in 6.4
height  = unsigned integer, 0 to 2^53 - 1 (9,007,199,254,740,991)
filter  = as in 6.4: same tests, any/all/not, at most 3 levels and 16 tests
```

- Numbers MUST be plain CBOR unsigned integers (major type 0) from 0 to 2^53 − 1, the limit in [6.4 Eligibility](#64-eligibility); floats, negative numbers, tagged numbers and numbers written as text are malformed.
- Block-height tests such as `range`, `mod` and `digits` appear only inside a `filter`, and follow [6.4 Eligibility](#64-eligibility). A test, `any` or `all` written directly as the `scope` is malformed. A `filter` that breaks any rule of [6.4 Eligibility](#64-eligibility), or uses a test the reader can't evaluate exactly, is malformed scope. A height list holds integers only; duplicates are allowed. No regular expressions are used anywhere.
- Malformed scope is ignored: readers MUST ignore an add-on whose metadata is missing or isn't CBOR, has no text `kind`, or has a `scope` that does not follow this grammar exactly (including any unknown key inside `scope`), rather than guess, so an add-on can never land on the wrong items by mistake. Readers MUST ignore unknown keys at the top level of the add-on metadata, and unknown profile names in its `profiles`.

Resolution for one item (height N) and one `kind`, within one set:

1. Drop every add-on named in the `replaces` of another add-on in the same set. A `replaces` that names an inscription outside the set is ignored.
2. Tier 1: the add-ons whose `scope` is a height list containing N. If there are none, tier 2: the add-ons whose `scope` is a filter that matches N. If there are none, tier 3: the add-ons whose `scope` is `"collection"`.
3. Within the first non-empty tier, the latest by ord sequence wins.

Resolution never reads the set's `kinds` ([7.2 Sets](#72-sets)).

So specific heights beat filters, and filters beat collection-wide, whatever their order; within each level, the latest wins. How apps combine add-ons across sets is left to apps for now ([15 Open questions and watch notes](#15-open-questions-and-watch-notes)).

### 7.5 Layers, not replacements

The original art file and its preview stay the default forever. Add-ons are layers an app may put on top, never replacements.

- There is an on-chain link: the master metadata names the Add-ons root ([5.3 Master metadata](#53-master-metadata)), each set is a child of the root, and each add-on is a child of a set. Apps find add-ons by following it ([11.3 Games and experiences](#113-games-and-experiences)).
- But no add-on is a child of the art file or the master inscription, and add-ons never alter the minted art.
- The master inscription MUST NOT read or load add-ons, so the master inscription's own view and marketplace thumbnails never change after launch.
- Apps MAY load add-ons alongside the art and show them; each app makes that choice for itself.

### 7.6 Freeze, validity and disclosure

- Burning sets and the root: burning a set (a valued `OP_RETURN` burn, [6.6 Closing, burns and supply](#66-closing-burns-and-supply)) ends that set; burning the root ends new sets. Burning the root does not end existing sets: any set that has not been burned can still receive add-ons. The supply lock (the burn of the collection inscription) and the upgrade lock (the root and its sets) are separate.
- No more add-ons: a collection can take no more add-ons only when the Add-ons root and every set under it are burned, or when the launch names no Add-ons root (frozen from launch).
- Fully frozen collection: a collection is fully frozen only through burns: its master inscription is burned ([7.7 Master burn](#77-master-burn)), and the Add-ons root and every set are burned, or the launch named no Add-ons root. Then the collection can never change. The supply lock is separate and still closes the mint ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
- Validity: add-ons are never children of the collection inscription and never delegate to the master inscription. They never change membership.
- Disclosure: the master metadata carries `launchSetting` and `addonsRoot` ([5.3 Master metadata](#53-master-metadata)).
- Freeze labels: launch pages and marketplaces SHOULD show "Frozen" only when no add-ons are possible (no `addonsRoot`, or the root and every set burned), and SHOULD show "Add-ons possible until frozen" while the root or any set is open. "Master burned" MAY be shown as a badge; since master inscriptions are recommended to be burned at launch, it is not a freeze label on its own. They MUST NOT show any freeze label from an unconfirmed burn or a failed fetch ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). Exact label wording is an open question ([15 Open questions and watch notes](#15-open-questions-and-watch-notes)).
- Freeze labels say nothing about supply; supply labels follow [6.6 Closing, burns and supply](#66-closing-burns-and-supply).

### 7.7 Master burn

The master inscription SHOULD be burned right after it confirms and before the first mint, for every collection, with or without add-ons, once the creator has checked the art and mint settings. The burn is a valued `OP_RETURN` output like every other burn ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). Bitcoin does not require it, and an unburned master inscription is still valid.

- Purpose: integrity for the collection's items. Once nobody holds the master inscription, collectors are assured their items can't be changed; the only way to enhance a collection after launch is optional add-ons, which are opt-in and off by default (7 Add-ons).
- What it locks: a burned master inscription can never move again, so it can never be the parent of a new inscription or carry a reinscription on its sat. Its content (the display code, `MINT_RULES`, `E3_LAUNCH` including `addonsRoot`, and the master metadata) was fixed when it was inscribed; the burn makes that final, with no holder left. This is the on-chain lock on the collection's art and mint settings.
- Rendering: a burned master inscription stays the canonical master inscription. Mint children delegate to it by inscription ID and ord keeps serving its content, so each mint child serves the same bytes through `/content` and the preview after the burn as before. Readers MUST NOT treat a burned master inscription as fake, or treat its children differently, because of the burn.
- What it does not lock: membership and supply stay with the collection inscription, so mints continue until it is burned, or indefinitely for an unburned collection ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). The collection inscription MUST stay unburned while minting continues, because every mint spends it as a parent ([6.7 Mint transaction layout](#67-mint-transaction-layout)).
- Add-ons after the burn: a master burn does not end the Add-ons root or any set ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)). Readers MUST keep applying add-ons from sets that are still open after the master inscription is burned, as [7.4 Add-on metadata](#74-add-on-metadata) describes. This is what makes the Add-ons allowed setting work.
- Timing: right after the master inscription confirms, because minting never spends the master inscription, while waiting until close would leave a hot key holding it for the whole mint. The master inscription is the only inscription burned at launch; the art file inscription and the preview inscription stay with the creator ([5.5 Art file](#55-art-file), [5.6 Preview](#56-preview)). The burn is final.
- Check before the burn: before burning, the creator SHOULD open the master inscription on a mainnet explorer and confirm it renders. For a test render, use a throwaway inscription that only delegates to the master inscription and has no parents, or rehearse on signet. Never use a real mint child: it would become a member, and the master inscription SHOULD be burned before the first mint.
- No banner without parents: a master inscription SHOULD NOT overlay a non-member banner when the viewing inscription has no parents (`NO_PARENT`), since it claims no membership. Likewise, the master inscription viewed on its own (the viewing inscription is the master inscription itself, whose only parent is the collection inscription) returns `NOT_BITMAP` by design (`IS_MASTER` in an open collection), so it SHOULD NOT overlay a banner in that case either. In both cases `window.E3` still reports the result ([6.5 Membership check](#65-membership-check), [12.2 Endpoints](#122-endpoints)). As in [5.2 Master](#52-master), the master inscription overlays only a definite result, so there is never a banner for `UNVERIFIED` or `UNSUPPORTED_TYPE`.
- Mistakes: once the master inscription exists it can't be replaced. Before it exists, fix the art file or preview by inscribing a corrected one; after, start over with a new collection ([6.6 Closing, burns and supply](#66-closing-burns-and-supply), Starting over).

Why burn by default (informative). Nobody can change an inscription's content, whoever holds it, so a stolen master inscription can't alter the art. What a holder can do: (1) inscribe children under the master inscription, which a game or marketplace might mistake for official updates; (2) sell it as a fake collection key; (3) reinscribe on its sat, which readers that follow this standard ignore ([5.7 References: inscription IDs](#57-references-inscription-ids)) but a third-party tool might show. Burning closes all three. Keeping the master inscription only gives a keepsake in the creator's wallet, and the Add-ons root can sit there instead. Cost: the master inscription's postage (its whole output value, for example 330 or 546 sats), sent to `OP_RETURN`, plus a small fee. Marketplaces may show a burned badge on the master inscription, which is fine.

Test evidence (signet and regtest, October 2026): a master inscription was burned on signet and ord marked it `burned`; its mint child still served byte-identical content through `/content` and the preview afterward. On regtest, 21 mint children were minted after the master burn, and all of them render the master inscription.

## 8. Enforcement summary

Only the rows marked "Bitcoin" are enforced by the network. Every other row is a convention: it binds only readers, platforms and indexers that choose to conform, and nothing enforces it ([1 Status](#1-status), How the rules apply).

| Property | Enforced by |
| --- | --- |
| Collection membership | Bitcoin: the collection inscription as a parent and, in a Bitmap-holder collection, a valid `N.bitmap` too; in an open collection, the collection inscription alone, whose holder also signs `h`; each parent's holder signs ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)) |
| Declared cutoffs (sealed or unsealed) and launchpad rules (patterns, eligible heights, per-block, per-Bitmap and per-parcel limits, signature policy, supply caps) | The launchpad, when deciding what to sign; never a membership input, and a mint that breaks them is still a member; apps MAY show an informational warning on a member past a declared cutoff, in every type ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law), [6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Master is never a member | Readers and indexers, from the master's role: its only parent is the collection inscription and it holds `MINT_RULES` ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)) |
| Supply lock | Bitcoin: burn of the collection inscription, the only real cap; an unburned collection is never locked, and a declared cutoff (sealed) is not a lock ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| Supply control | Bitcoin: whoever holds the collection inscription can co-sign new mints until it is burned; a holder change never changes membership ([5.1 Collection inscription](#51-collection-inscription)) |
| Mint guidance (K, range, eligible, delegate, metadata; in 1.0 master inscriptions, the deprecated cap and close height) | Launchpads, when deciding what to co-sign; never a membership input, and readers never use it to exclude or mark a member ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)) |
| Supply labels and displayed supply | Readers and marketplaces: "locked" only from a confirmed burn ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)); supply shown as the member count ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)) |
| Mint transaction layout | Platforms, wallets and co-signing tools; not a membership input ([6.7 Mint transaction layout](#67-mint-transaction-layout)) |
| Art and mint settings lock | Bitcoin: burning the master inscription ([7.7 Master burn](#77-master-burn)) |
| Art file and preview | Recommended practice, not on chain: always held by the creator, never burned; platforms SHOULD inscribe launch-created ones so they land directly in the creator's wallet and MUST NOT keep holding them ([5.5 Art file](#55-art-file), [5.6 Preview](#56-preview)) |
| Add-on authenticity | Bitcoin: a new set needs the Add-ons root's key; an add-on needs its set's key; official only under the root the master inscription names ([7.3 Add-ons](#73-add-ons)) |
| Add-on code | Readers: they MUST never execute code from an add-on; not on chain, since a set's holder can inscribe anything ([7.3 Add-ons](#73-add-ons)) |
| Add-on scope and precedence | Readers: heights, then filters, then collection-wide; latest wins within each; malformed scope ignored ([7.4 Add-on metadata](#74-add-on-metadata)) |
| Upgrade lock | Bitcoin: burning a set ends that set; burning the root ends new sets ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) |
| Freeze labels | Readers and indexers, from confirmed burns only ([6.6 Closing, burns and supply](#66-closing-burns-and-supply), [7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) |
| Identity of inscriptions | Readers, marketplaces, games and indexers: by inscription ID only, never by sat ([5.7 References: inscription IDs](#57-references-inscription-ids)) |
| Custody | Recommended practice, not on chain ([9 Security and reader considerations](#9-security-and-reader-considerations)) |
| Valid Bitmap claim (part of membership in a Bitmap-holder collection) | Indexer (authority), LiveOCI cross-check ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)) |
| Valid parcel (part of membership in a parcel-holder collection, provisional) | A parcel indexer; the rules are not yet agreed ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)) |
| Who may mint in an open collection, discounts and perks | The issuing platform's policy; not in the standard ([6.8 Open collections](#68-open-collections)) |
| Canonical master inscription | Indexers and marketplaces: the first master child of the collection inscription, by inscription ID; its `collectionParent` is the one the membership check uses ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)) |
| Fees and payment | Not in the standard: each platform's own terms; payment outputs never affect validity ([6.7 Mint transaction layout](#67-mint-transaction-layout)) |
| Profiles | Not on chain: readers and worlds that support a profile judge the art file by the master metadata's `profiles` and each add-on by its own; never affects membership ([10.1 How profiles work](#101-how-profiles-work)) |

## 9. Security and reader considerations

This section covers key risks and custody. Other risks point to the section that sets the rule.

- Custody under the recommended flow: the master inscription is burned right after it confirms ([7.7 Master burn](#77-master-burn)). The art file inscription and the preview inscription always belong to the creator and are never burned: a platform that creates them inscribes them so they land directly in the creator's wallet, never on its own keys ([5.5 Art file](#55-art-file), [5.6 Preview](#56-preview)). The collection inscription is usually held by the platform the creator designates until the mint closes, and is then burned ([5.1 Collection inscription](#51-collection-inscription)). The creator holds the Add-ons root inscription in cold storage and each open set in a working wallet, burning each set when done ([7.1 Add-ons root](#71-add-ons-root), [7.2 Sets](#72-sets)). A platform that inscribes the root or a set for a creator SHOULD transfer it to the creator.
- Collection inscription holder key: whoever holds it controls future supply. Because membership follows the parents, a leaked key can create real members that the holder's policy would refuse, until the collection inscription is burned or moved to a fresh key. It can't change the art or mint settings. Use an isolated signer with policy, rate limits and alerts.
- Unburned collections: an unburned collection keeps that key risk for as long as the collection inscription is unburned, with no end date. A platform that holds it indefinitely takes on open-ended key risk and an open-ended service promise; a hand-over moves that risk to the new holder ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)). Burning it is the only way to end the risk ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
- Open collection keys: in an open collection, the collection inscription's holder, usually a platform server that signs mints automatically, is the only signer a mint needs. If that key is compromised, an attacker can mint unlimited members that every conforming app counts. Platforms SHOULD use one collection inscription per collection, move it to a fresh address after each spend, monitor and alert on the mint rate, and burn the collection inscription after a compromise or once the mint should close. The holder SHOULD NOT inscribe anything under the collection inscription that it doesn't mean to be a member, since any child, other than a master child, is a member ([6.8 Open collections](#68-open-collections)).
- Open collection throughput: a collection inscription can be spent by only one transaction at a time, and default mempool policy limits chains of unconfirmed transactions, so one collection inscription limits how fast mints can go out. Batching several mint children in one reveal is an option that helps; one mint per transaction is also fine, and simpler when each buyer signs their own payment ([6.7 Mint transaction layout](#67-mint-transaction-layout)).
- Open collection display: an extra `N.bitmap` parent on an open collection member confers no status; apps MUST NOT present such a member as Bitmap-linked or holder-minted ([6.8 Open collections](#68-open-collections)).
- Parcel-holder collections are provisional: their membership depends on a parcel indexer whose rules are not yet agreed ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)).
- Master holder risks: an unburned master inscription lets its holder inscribe look-alike "updates", sell a fake collection key or reinscribe on its sat; burning closes all three ([7.7 Master burn](#77-master-burn)).
- Add-ons keys: a leaked root key lets whoever holds it create sets that look official until the root is burned, and a leaked set key lets them inscribe add-ons that look official until that set is burned. Burning the root alone does not stop add-ons in existing sets ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)). This is why the root stays cold and sets are burned when done.
- Co-signing: a mint needs the signature of each parent's holder: the collection inscription's and, in a Bitmap-holder collection, the Bitmap's. Each signer SHOULD check the whole transaction against the mint transaction layout ([6.7 Mint transaction layout](#67-mint-transaction-layout)) before signing: its own inscription returns whole to its own output, the pointer lands on a fresh 330-sat output, and nothing it holds goes to an `OP_RETURN` or the fee.
- Burns built by a platform: the creator's wallet or the platform's signing page SHOULD show exactly which inscription is burned and where every other input goes, so a burn can't take the wrong inscription or a Bitmap ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)). Burning is final: burn only after the last intended mint or add-on confirms.
- Fake master inscriptions: a fake master inscription can't make a member, because it can't sign with the collection inscription ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). Never trust an on-page badge alone.
- Add-on code and scope: never execute add-on code ([7.3 Add-ons](#73-add-ons)), and ignore malformed scope rather than guess ([7.4 Add-on metadata](#74-add-on-metadata)).
- Identity: a reader that shows "the latest inscription on this sat" could show something else in place of a member, the master inscription or an add-on; identify by inscription ID ([5.7 References: inscription IDs](#57-references-inscription-ids)).
- A failed fetch is "could not verify" (`UNVERIFIED`), never "not a member" ([6.5 Membership check](#65-membership-check)).
- Indexers that drop cursed inscriptions or read one parent tag miss members ([5.4 Mint children](#54-mint-children)).
- Master inscriptions and loaders are permanent code: only `/content/` and `/r/`, escape `<` in embedded JSON, refuse control, bidi and zero-width characters in extras.
- Readers SHOULD cap art file and add-on size (and, for 3D models, nodes, meshes and vertices), refuse non-`/content/` resources and fail closed on files they can't parse.
- Readers that show many mint children SHOULD show still images in lists and run live art only on demand, isolated, with a hang watchdog.

## Part B. Optional profiles (normative only when declared)

Section 10 holds opt-in profiles. A collection or add-on that declares none is fully valid under the core.

## 10. Optional profiles

### 10.1 How profiles work

- Every profile is opt-in. A profile collects shared conventions that help a file work the same way across worlds. Its format choices are recommendations, never requirements, so creators keep maximum room for creativity; its other rules (such as how a world scales an item, or the per-file size limit) apply to files that declare it.
- `profiles` holds `name/major` strings. A breaking change bumps the major (`bitmap-3d/2`); support is by exact name and major. Readers and worlds choose which profiles to support and MUST ignore unknown names.
- Master profiles: the master metadata's `profiles` ([5.3 Master metadata](#53-master-metadata)) describes only the art file inscribed at launch, for example `["bitmap-3d/1"]` for a GLB that follows the 3D conventions. It is fixed when the master inscription is inscribed and never changes. A master inscription MUST NOT declare a profile its art file does not follow.
- Add-on profiles: an add-on's metadata MAY include `profiles` in the same format ([7.4 Add-on metadata](#74-add-on-metadata)). Readers judge each add-on by its own `profiles`. An add-on's profiles never change what the master inscription or the minted children claim.
- Avatars, wearables and future artifact profiles live in add-ons, not in the collection core: a collection gains them by publishing add-ons that declare those profiles ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).
- A reader that supports a profile MAY report that a file doesn't follow it; that never changes membership ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- Versioning: `E3_LAUNCH.version` and the hashes of the embedded code blocks identify a master inscription's code, and `v` identifies the master metadata schema. Master inscriptions stay valid forever.

### 10.2 Profile bitmap-3d/1: model file

- Recommended format: a single GLB (`model/gltf-binary`, glTF 2.0), inscribed once and referenced by inscription ID. A self-contained GLB is recommended over `.gltf` JSON with external buffers because one inscription loads in one fetch and nothing can go missing. Common practice favors GLB for general 3D objects (buildings, vehicles and other objects). Avatars are outside this profile ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).
- Resources MUST be embedded or `/content/<id>` paths; no http(s).
- Export conventions: meters at real size, +Y up, front facing +Z, right-handed, origin (pivot) at the bottom center with the feet or base on y = 0.
- Size variation SHOULD be applied by the reader or the master inscription, not baked into separate files.
- Scaling: a world MUST scale an item uniformly (the same factor on every axis, keeping its proportions) and MUST NOT stretch it to fill a parcel. This applies to items under this profile; it does not require a world to change builds made before it.
- Placement: an item MUST NOT place itself. Placement is the owner's build, which references the item by its inscription ID ([5.7 References: inscription IDs](#57-references-inscription-ids)). An item is a model, never a world script.
- Default collider: readers SHOULD use the model's axis-aligned bounding box (AABB) as the default collider. The AABB is taken in model space, with node transforms applied, then scaled by the world's uniform factor (Scaling, above). For a skinned mesh, the AABB is taken at the bind pose, with node transforms applied and no animation.
- Honest bounding box: a file that declares `bitmap-3d/1` SHOULD have an honest bounding box: no hidden, collider or far-away nodes, since worlds size and collide items by it.
- Optional colliders: a file MAY carry dedicated collider data in one of two forms: up to 8 primitives (box, sphere or capsule), or a separate collider GLB that is convex only and has at most 500 triangles. Full-mesh colliders are not used. Collider data uses meters and the model's own axes, as in the export conventions above (+Y up, front +Z, origin at the base). Readers MAY use collider data in place of the AABB.
- Collider form: in a GLB's `extras`, primitives are listed under `bitmapColliders`, and a collider GLB is named by inscription ID under `bitmapColliderGlb`. All values are in meters, in model space.
    - Box: `center` [x, y, z] plus `size` [x, y, z], the full extents (not half), axis-aligned in model space.
    - Sphere: `center` [x, y, z] plus `radius`.
    - Capsule: `center` [x, y, z], `radius` and `totalHeight`, standing along +Y. `totalHeight` includes both end caps; the cylinder part is `totalHeight` − 2 × `radius` (three.js, Rapier and cannon take the height without the caps).
- Where collider data goes: per-item primitives go in the GLB's own `extras` (the glTF root `extras`), and a collider GLB is referenced from the same place. A collection launched without colliders can add them later with an add-on of kind `collider`, scoped by Bitmap height ([7.4 Add-on metadata](#74-add-on-metadata)). The master metadata carries `colliders` (unprefixed, the same primitive list) only for a single collection-wide collider in an Edition ([5.3 Master metadata](#53-master-metadata)), and it SHOULD still stay under 1 KB.
- Clip names SHOULD be plain; shared names are under discussion ([14 Profile extensions under discussion](#14-profile-extensions-under-discussion), item 3).
- Informative: placeable objects with animation, such as pets, should use the shared clip names ([14 Profile extensions under discussion](#14-profile-extensions-under-discussion), item 3: `idle`, `walk` and so on), so worlds can animate them without special cases.

*Template: collider primitives in a GLB's `extras` (shown as JSON).*

```
"extras": { "bitmapColliders": [
  { "type": "box",     "center": [0, 0.5, 0], "size": [1.2, 1.0, 0.8] },
  { "type": "sphere",  "center": [0, 1.3, 0], "radius": 0.3 },
  { "type": "capsule", "center": [0, 0.9, 0], "radius": 0.25, "totalHeight": 1.8 } ] }
or, with a collider GLB:
"extras": { "bitmapColliderGlb": "<COLLIDER_GLB_ID>i0" }
```

### 10.3 Profile bitmap-3d/1: budgets and compression

- The model SHOULD fit in one inscription. A reveal has to stay under the standard relay limit of 400,000 WU (about 390 KB of content).
- Size limit: each GLB MUST be at most 256 KiB (262,144 bytes) of stored bytes. Stored bytes are the inscription body's length as inscribed, after any content-encoding (tag 9), per file. The limit is per file, never per whole model, so a model built from several GLB parts, including reused parts, counts each file on its own. A master inscription or add-on MUST NOT declare `bitmap-3d/1` for a GLB over this limit.
- Recommended budgets, per file: GLBs SHOULD have at most 10,000 triangles and SHOULD NOT exceed 20,000; at most 4 materials; and at most 2 textures, each at most 1,024 px on the long side (512 px recommended), in WebP or PNG.
- Joints: there is no fixed joint limit. Keep the joint count as low as practical. Watch note: a recommended joint count may be added later.
- Creators SHOULD keep models small. Platforms set their own upload limits and MAY set lower ones.
- Draco MAY be used. Meshopt (meshoptimizer compression) for general objects is under discussion, because not every world engine loads it yet ([14 Profile extensions under discussion](#14-profile-extensions-under-discussion); [15 Open questions and watch notes](#15-open-questions-and-watch-notes), question 9).

### 10.4 Avatar and wearable profiles

- Reserved names: `bitmap-avatar/1` for a companion avatar profile (skeleton, bind pose, animations), and `wearable` for a later wearable profile. Neither is defined in this document.
- They apply to add-ons. A collection gains avatar or wearable versions by publishing add-ons that declare these profiles, scoped to the whole collection or to specific Bitmaps ([7.4 Add-on metadata](#74-add-on-metadata)).
- An edition, where every item shares one art file, needs one add-on, scoped to `"collection"`. A collection where each item differs needs one add-on per item, scoped by Bitmap height.
- A collection launched frozen (no Add-ons root) cannot gain avatar or wearable versions.
- Authority: only add-ons under the Add-ons root the master inscription names are official ([7.3 Add-ons](#73-add-ons)). Avatar or wearable files published anywhere else are unofficial, whatever profile they declare.
- Informative: `bitmap-avatar/1` is expected to recommend VRM for the base humanoid avatar. VRM is an open file format for humanoid 3D avatars, built on glTF, that adds a standard humanoid rig and avatar settings. Clothing, hair and accessories would be separate GLB parts that attach to the base avatar, and both Meshopt and Draco compression would be allowed. This matches how existing Bitmap worlds handle avatars today.

## Part C. Informative

Sections 11–15 explain, give examples and track open work. They add no requirements.

## 11. Platform guidance

Informative. This chapter turns the core rules into practical guidance for each audience. It adds no requirements; where it mentions a MUST or SHOULD, the rule lives in the section it cites. Developers of wallets, marketplaces, explorers, games and renderers should also read section 12 (For app developers: supporting the standard).

### 11.1 Minting and marketplace platforms

Platforms set their own policies and decide which art file types and profiles they support. Every platform is bound by the membership rule ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). Launchpads use the master inscription's mint guidance when deciding what to co-sign; marketplaces and other readers never use it to exclude or mark an item.

**Doing the work for creators.** The creator is ultimately responsible for the inscriptions and the burns. A creator can do every step personally, but generally hands that responsibility to the platform, which then acts on the creator's behalf: it inscribes the collection inscription, the master inscription and, if needed, the art file and preview inscriptions (landing directly in the creator's wallet), holds the collection inscription during the mint, and does the burns.

**Launch settings.** A platform can offer creators two launch settings built on the core rules. In both, the collection inscription usually stays with the platform until the mint closes, and is then burned ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

| Setting | At launch | Later |
| --- | --- | --- |
| Frozen (the default) | No `addonsRoot`; `launchSetting` is `frozen` | Nothing about the collection can change, and it can never gain add-ons such as avatar versions; the mint still closes when the collection inscription is burned |
| Add-ons allowed | The Add-ons root inscription is inscribed to the creator's wallet and the master inscription names it | The creator adds sets and add-ons later, including avatar and wearable versions; burning the root and every set ends add-ons for good ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) |

**Burns at launch.** The master inscription should be burned right after it confirms and before the first mint ([7.7 Master burn](#77-master-burn)). It is the only inscription burned at launch. Inscribe any new art file or preview so it lands directly in the creator's wallet, never in your own; if the creator points to art or a preview they already own, leave it where it is. Either way, you may show "Art file held by the creator" ([5.5 Art file](#55-art-file)). The creator should check the art and rules first, because every burn is final.

**Who broadcasts a burn (mainnet).** A burn to a valued `OP_RETURN` depends on Bitcoin Core's `maxburnamount` setting: `sendrawtransaction` refuses a transaction that sends more than `maxburnamount` (0 by default) to an `OP_RETURN`. Most creator wallets won't broadcast valued OP_RETURNs, so a platform can build the burn and broadcast it through its own node while the creator signs. This applies to every burn in the standard. The signing page should show exactly which inscription is burned and where every other input goes ([9 Security and reader considerations](#9-security-and-reader-considerations)).

**Collection inscription holder and unburned collections.** Today a platform typically holds the collection inscription for the mint window and burns it at close ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). A creator may want a collection that stays unburned with no end date, but a platform shouldn't hold the collection inscription indefinitely, because that is open-ended key risk and an open-ended service promise ([9 Security and reader considerations](#9-security-and-reader-considerations)). The standard leaves room for this:

- Unburned collections are allowed; show "Supply not locked" for them, never a locked supply ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
- Hand-overs: the collection inscription may move from a platform to the creator or to another platform, and membership and collection order don't change when it moves ([5.1 Collection inscription](#51-collection-inscription)).
- Showing who controls supply: when the collection inscription isn't held by a known platform, show who controls supply, for example "Supply controlled by the creator". Who counts as a known platform is each reader's own judgment.
- Future tooling: after a hand-over, the creator can run public mints only once tooling coordinates the signatures. Today ord's wallet mints only when one wallet holds every parent, for example a creator minting onto their own Bitmaps. The reference implementation plans a self-hostable co-signing kit, and the hand-over option will be offered once it exists.
- End state: burning the collection inscription remains the recommended end state. Rules such as renewable mint windows, or burn-or-hand-over at the end of a window with burning as the default, are each platform's own rules, published by the platform, not part of the standard.

**Open collections.** An open collection lets the platform decide who may mint, with no Bitmap parent ([6.8 Open collections](#68-open-collections)). In practice:

- Pricing and perks: platforms MAY give Bitmap holders discounts or free mints, verified off chain, for example by a BIP-322 message signature from the address holding the Bitmap, checked against ord at claim time. These perks are platform policy, sit outside the standard like all fees, and leave nothing on chain. The minted item is not Bitmap-linked.
- Custody: the collection inscription is usually held and signed automatically by a platform server. Use one collection inscription per collection, move it to a fresh address after each spend, monitor and alert on the mint rate, and burn the collection inscription after a compromise or once the mint should close ([9 Security and reader considerations](#9-security-and-reader-considerations)).
- Throughput: one collection inscription can be spent by only one transaction at a time, and chains of unconfirmed spends are limited, so batching several mint children in one reveal is an option; one mint per transaction is also fine, and simpler when each buyer signs their own payment ([6.7 Mint transaction layout](#67-mint-transaction-layout)).
- Launchpad rules: patterns, one item per block, cutoffs and caps are enforced by the launchpad's co-signer, not by the standard; a mint it signs by mistake is still a member.
- Display: label the collection "Open collection", never as a Bitmap-holder collection, and show sealed or unsealed (declared) separately from burned or not burned (on chain).

**Creator keys and add-on tools.** In Add-ons allowed launches, guide creators to keep the Add-ons root in cold storage, inscribe each new set straight to a working wallet, and offer a one-step burn when a set is done ([7.1 Add-ons root](#71-add-ons-root), [7.2 Sets](#72-sets)). Make the add-on `scope` an explicit choice, never a silent default: the whole collection, a list of Bitmaps or a filter, such as a block range or digit mask ([7.4 Add-on metadata](#74-add-on-metadata)). Validate the scope against the grammar and show how many current members it matches before the creator inscribes. Let creators declare an add-on's `profiles`, for example `bitmap-avatar/1` for an avatar version ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).

**Mint transactions.** Build every mint in the mint transaction layout ([6.7 Mint transaction layout](#67-mint-transaction-layout)), so wallets and co-signers can check it. Payment outputs go after the mint children and never affect validity.

**Labels and supply.** In practice: read `launchSetting` and `addonsRoot` from the master metadata ([5.3 Master metadata](#53-master-metadata)), check the `burned` charm on the root and on each set for the freeze label ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)), check it on the collection inscription for the supply label ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)), and show supply as the member count ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). Show "Master burned" as a badge, not as a freeze label.

**Previews.** Use `previewId` for thumbnails and lists, and run the master inscription's live view only on demand, isolated ([5.6 Preview](#56-preview), [9 Security and reader considerations](#9-security-and-reader-considerations)).

**Formats to accept.** The standard requires and excludes no file format. The reason is maximum room for creativity: creators keep the freedom to use new formats, and each platform decides what it supports. For interoperability, common practice points to:

- 3D objects: GLB (glTF 2.0), following `bitmap-3d/1`, at most 256 KiB stored bytes per file ([10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file), [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression)), within your own upload limits.
- Avatars, as add-ons: VRM for the base humanoid avatar, with GLB parts ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).
- Previews and images: WebP or PNG; for previews, opaque, at most 512 px on the long side and 50 KB ([5.6 Preview](#56-preview)).
- Add-ons: data files, such as GLB, glTF, PNG, WebP, JPEG, audio and JSON ([7.3 Add-ons](#73-add-ons)). You MAY refuse formats that can carry code, such as HTML, SVG with script, or JS, in your creator tools.

**Fees and payment.** Fees, prices, payouts and payment handling are platform-level terms, outside the standard. Nothing about them goes on chain.

### 11.2 Example: Orange.City

This is how one platform, Orange.City (https://orange.city), makes judgment calls on the guidance above. These are Orange.City's platform choices, not rules of the standard.

![Orange.City's choices: how a collection fits together](figures/orange-city-structure.png)

*Figure 2. Orange.City's choices: how a collection fits together. Same structure and legend as Figure 1 ([5 Inscriptions and references](#5-inscriptions-and-references)), with Orange.City's own labels: Orange.City holds the collection inscription and burns it when the mint closes; the master inscription is burned right after it confirms, while the art file and the preview are held by the creator; Orange.City's add-on creator tools will accept only the listed formats; and Orange.City's add-on creator tools are still coming.*

- Mints: every mint child has the two parents of a Bitmap-holder collection, its `N.bitmap` and the collection inscription. The master inscription is a child of the collection inscription and is burned right after it confirms. Orange.City holds the collection inscription during the mint and burns it at close.
- Co-signing: Orange.City's co-signer applies the master inscription's mint guidance. For now, Orange.City offers one mint per Bitmap: every Orange.City collection sets `perBitmap` to 1, and its co-signer never signs a second mint of the same collection on the same Bitmap. Other platforms may offer more, using `perBitmap` as the standard allows. It refuses to co-sign a mint beyond `maxSupply` (or, for a 1.0 master inscription, `supplyCap`) or `perBitmap`, on a Bitmap outside the height range or the `eligible` filter, or with the wrong delegate or metadata. This is Orange.City's policy when it co-signs; it never changes who is a member ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
- Art file: the Create flow accepts an image, a 3D model or HTML (PNG, WebP, GIF, SVG, AVIF, GLB, glTF JSON or HTML). HTML is allowed for the art file but refused for add-ons, because the art file is fixed and reviewed at launch, while add-ons can arrive later from a set holder.
- Art file and preview custody: Orange.City never burns the art file or the preview. The launch page says "Art file held by the creator" (and "Preview held by the creator"), whether the launch uploaded them or the creator pointed to inscriptions they already own.
- Orange.City inscribes uploaded art and previews straight to the creator's wallet, so they never sit on a platform key.
- Add-ons: the Add-ons root goes to the creator's wallet (cold storage recommended), and each set goes to a working wallet and is burned when done. Orange.City's add-on creator tools, when they ship, will accept GLB, glTF, PNG, WebP, JPEG, audio and JSON, and will refuse HTML, SVG with script, and JS (SVG is named because an SVG file can carry script). This is stricter than the standard, which recommends data files and bans no format ([7.3 Add-ons](#73-add-ons)).
- Add-on scope: Orange.City's reader supports all three scope forms ("collection", Bitmap height lists and filters); its add-on creator tools are coming.
- Showing add-ons: Orange.City's app may load add-ons as an optional, app-side layer; the art never changes. Every inscription is identified by its inscription ID, never by its sat.

### 11.3 Games and experiences

**Formats and budgets.** Each game or experience decides what it loads. For interoperability, support GLB (glTF 2.0) for 3D objects following `bitmap-3d/1` ([10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file), [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression)), VRM with GLB parts for avatar add-ons ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)), and PNG or WebP for images. Scale items uniformly and never stretch them ([10.2 Profile bitmap-3d/1: model file](#102-profile-bitmap-3d1-model-file)). Cap file sizes and fail closed on files you can't parse ([9 Security and reader considerations](#9-security-and-reader-considerations)). Size limits and budgets are in [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression).

**In-app browsers.** In-app browsers, such as those inside X or Telegram, often block screen rotation and fullscreen. Viewers should handle portrait layouts and show an "open in browser" prompt when rotation or fullscreen is blocked.

**Finding add-ons.** Follow the on-chain link ([7.5 Layers, not replacements](#75-layers-not-replacements)): read `addonsRoot` from the master metadata ([5.3 Master metadata](#53-master-metadata)), walk `/r/children/<root>` to find the sets, then `/r/children/<set>` to find each set's add-ons, and read each add-on's metadata ([7.4 Add-on metadata](#74-add-on-metadata)). Only add-ons found this way are official ([7.3 Add-ons](#73-add-ons)).

**Applying add-ons to one item.** Identify the item by its inscription ID, take its height N from its Bitmap parent ([5.4 Mint children](#54-mint-children)), or, in an open collection, from its `h` ([6.8 Open collections](#68-open-collections)), and resolve each `kind` within each set you apply as [7.4 Add-on metadata](#74-add-on-metadata) describes: specific heights first, then filters, then collection-wide, with the latest winning in each. Use an add-on's `profiles` to decide whether your app can use it, for example as an avatar ([10.1 How profiles work](#101-how-profiles-work)). Which sets to apply, and how to combine them, is your choice for now ([15 Open questions and watch notes](#15-open-questions-and-watch-notes)).

**Loading add-ons.** Your app may load add-ons as optional layers; the original art file and its preview stay the default ([7.5 Layers, not replacements](#75-layers-not-replacements)). Keep applying add-ons from sets that are still open after the master inscription is burned ([7.7 Master burn](#77-master-burn)). Never execute code from an add-on, whatever its type ([7.3 Add-ons](#73-add-ons)).

### 11.4 Examples: open collections

These examples show how launchpads might run open collections. They are one platform's choices, not rules of the standard.

**A game.**

- **The game.** Items appear on Bitmap maps in a live game. A player who wins an item claims it, and the platform mints it as a member of the game's open collection.
- **Launch.** The platform inscribes one collection inscription and a master inscription with `"collectionType": "open"` in `E3_LAUNCH` and in the master metadata. The master metadata MAY state `intendedHeights`, for example the heights of the Bitmaps where items appear, and a cutoff such as `mintEndHeight`. The master inscription is burned right after it confirms ([7.7 Master burn](#77-master-burn)).
- **Minting.** For each win, the platform's server builds the mint in the open collection layout ([6.8 Open collections](#68-open-collections)), signs it with the collection inscription and sends the new item to the player's address. `h` is the height of the block tied to the item, for example the Bitmap whose map it appeared on. That Bitmap is not a parent: its height is only data in `h`.
- **Bitmap holder discount.** The platform gives Bitmap holders a discount. It checks this off chain at claim time: the player signs a message (BIP-322) with the address that holds the Bitmap, and the platform checks that address against ord. The discount is platform policy, outside the standard like all fees, and leaves nothing on chain. The minted item is shown like every other member, not as Bitmap-linked.
- **Custody and throughput.** The collection inscription sits on a server signer with rate limits and alerts, and moves to a fresh address after each spend. Because a collection inscription can be spent by only one transaction at a time, the platform can batch several wins into one reveal. That is optional: one claim per transaction is also fine, and simpler when each player signs their own payment ([6.7 Mint transaction layout](#67-mint-transaction-layout)).
- **Closing.** When the season ends, or right away if the signer is ever compromised, the platform burns the collection inscription ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

**A launchpad-only pattern.** A launchpad runs an open collection where each item is tied to a Bitcoin block, and it applies its own rules about which blocks it will sign for.

- **The rules.** The launchpad signs only for block heights whose `N.bitmap` claim transaction hash ends in certain digits, and for at most one item per height. It states this in the master metadata as an informational `intendedHeights` `note`, and may declare a `maxSupply` or `mintEndHeight`.
- **Where they are enforced.** Only in the launchpad's co-signer, which looks up each height's claim transaction before it signs. Nothing in the standard, in checkers or in the master inscription reads the hash or counts items per height.
- **If it makes a mistake.** If the launchpad signs a second item for the same height, or a height outside its pattern, or goes past its declared cutoff, the item is still a member, because the collection inscription's holder signed it. Apps MAY show a warning and MUST NOT hide it or leave it out of the supply.

Common questions:

- **Why no Bitmap parent?** A Bitmap parent needs the Bitmap holder's signature, so only Bitmap holders could receive items. An open collection lets the launchpad mint to anyone, such as a game's winners, or only to the holders it chooses to serve. Bitmap holders can still get perks off chain.
- **How is a member tied to its block?** Through `h`, the block height in its metadata, which writers MUST include. Apps can draw the item from that block's data. If `h` is missing or invalid, the item is still a member and apps show a fallback ([6.8 Open collections](#68-open-collections), rule 4).
- **What does sealed mean?** The collection's master metadata declares a cutoff: an end height, an end time and/or a maximum supply. Unsealed means it declares none. Both are declarations the launchpad honors; they don't decide membership. A collection is burned only when its collection inscription is burned, which is the only on-chain supply lock ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).

## 12. For app developers: supporting the standard

Informative. This section is for developers of wallets, marketplaces, explorers, games and renderers who want their app to support the standard. It adds no rules. It collects what is already in Parts A and B and points to the section that sets each rule. Supporting the standard is a choice: an app that follows these sections is a conforming reader, and nothing enforces it ([1 Status](#1-status), How the rules apply). Choosing to conform is opt-in. Once an app claims to conform, the MUST rules cited here are binding.

### 12.1 What an app reads

- **Membership, from the parents.** A mint child is a member when its parents name the collection inscription and, in a Bitmap-holder collection, exactly one valid `N.bitmap`, or, in an open collection, nothing more, unless it is a master child ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)). Read `collectionType` from the canonical master inscription's `E3_LAUNCH` first: a missing value means `bitmap-holders`, and a collection with an unknown type is shown as unsupported ([5.2 Master](#52-master)). Read every parent tag, including on cursed mint children ([5.4 Mint children](#54-mint-children)). Run the membership check in [6.5 Membership check](#65-membership-check).
- **The master inscription and the delegate.** A mint child delegates its content to the master inscription, which renders the art file named by `assetId` ([5.2 Master](#52-master), [5.5 Art file](#55-art-file)). The collection info is in the master metadata, read with one call ([5.3 Master metadata](#53-master-metadata)). The canonical master inscription is the first master child of the collection inscription ([5.2 Master](#52-master)). The delegate is not a membership input ([6.5 Membership check](#65-membership-check)).
- **Mint child metadata `{f, h}`.** `f` is the collection tag and `h` is the Bitmap height. If `h` and the Bitmap parent disagree, the parent decides N. In an open collection, `h` is the item's block height but not part of membership: an invalid or missing `h` gets an optional warning and a fallback render, never a non-member result ([6.8 Open collections](#68-open-collections)). Ignore unknown keys ([5.4 Mint children](#54-mint-children)).
- **Discovery.** Members are children of the collection inscription (other than master children). In an open collection, no lookup of Bitmap ownership is needed ([6.8 Open collections](#68-open-collections)).
- **Burns.** A confirmed burn of the collection inscription is the supply lock: the collection is burned. Burns of the master inscription, the Add-ons root and sets lock art, mint settings and add-ons ([6.6 Closing, burns and supply](#66-closing-burns-and-supply), [7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure), [7.7 Master burn](#77-master-burn)).
- **Optional: add-ons and profiles.** Follow `addonsRoot` to sets and add-ons ([7.1 Add-ons root](#71-add-ons-root) through [7.5 Layers, not replacements](#75-layers-not-replacements), [11.3 Games and experiences](#113-games-and-experiences)). Use `profiles` to decide what your app can load ([10.1 How profiles work](#101-how-profiles-work)).

### 12.2 Endpoints

All reads use ord recursion endpoints. Not every explorer serves all of them ([15 Open questions and watch notes](#15-open-questions-and-watch-notes), question 6).

| Endpoint | Used for |
| --- | --- |
| `/r/blockhash/0` | Network detection |
| `/r/parents/<id>` | The mint child's parents (membership) |
| `/r/inscription/<id>` | Height, delegate, `content_length`, and `charms`: `burned` marks a burned master inscription, root, set or collection inscription ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)) |
| `/content/<id>` | The `N.bitmap` text |
| `/r/metadata/<id>` | CBOR hex (404 = none): a mint child's `{f, h}` (in an open collection, the `h` writers MUST include, used only for rendering and the optional warning), or the collection info on the master inscription ([5.3 Master metadata](#53-master-metadata)) |
| `/r/blockheight` | Chain tip |
| `/r/blockinfo/<height>` | Block data for an item's height, for Traits art (optional; not used by the membership check) |
| `/r/children/<id>/inscriptions/<page>` | Child lists (404 → `/r/children/<id>/<page>`), including the master inscription under the collection inscription, sets under the Add-ons root, then add-ons under each set |
| `/content/<OCI module>` | First-is-first, blocks 0–941,999 |

- Master inscription interface: `window.E3` = `{valid, code, rules, launch, …}`, where `rules` holds the mint settings and `launch` holds `E3_LAUNCH`, including `collectionType` when present. Read `valid` and `code` as the membership check outcome ([6.5 Membership check](#65-membership-check)). In a Bitmap-holder collection, `valid` is null when step 6 was not checked; show the indexer's result then. In an open collection, the in-page result is definite (`IS_MASTER` for the master itself).

### 12.3 Conforming reader checklist

A reader that supports the standard does the following. Each item restates a rule from the section cited; none is new. A conforming reader applies every item: skipping a MUST item means it doesn't conform. Items marked SHOULD keep their RFC 2119 meaning.

1. **Membership rule: a mint child is part of a collection only if the collection inscription is its parent and it meets its collection type's requirements. In a Bitmap-holder collection, one valid `N.bitmap` must also be its parent. In an open collection, no other parent is needed. Each parent's owner must sign the reveal. Any app that conforms to this standard MUST apply this rule.** It reads `collectionType` first (a missing value means `bitmap-holders`), supports `open` ([6.8 Open collections](#68-open-collections)), and shows a collection with an unknown type as unsupported, never as members or non-members ([5.2 Master](#52-master)). It decides membership from the parents only, with the steps in [6.5 Membership check](#65-membership-check), taking `collectionParent` from the canonical master inscription ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)).
2. Reads every parent tag and does not drop cursed mint children ([5.4 Mint children](#54-mint-children)).
3. Shows a failed fetch as "could not verify" (`UNVERIFIED`), never as "not a member" ([6.5 Membership check](#65-membership-check)).
4. Never uses mint guidance to exclude or mark a member, apart from the optional informational warnings in 6.1 (a declared cutoff, in every type; `h` and `intendedHeights`, in open collections), and shows supply as the member count ([6.1 Membership: on chain is law](#61-membership-on-chain-is-law)).
5. Calls supply locked (burned) only after a confirmed burn of the collection inscription, and detects burns from the `burned` charm or a confirmed `OP_RETURN`, never from tag text. Until that burn, it SHOULD show "Supply not locked". It shows sealed or unsealed, which is only a declaration in the master metadata, separately from burned status, and never as a lock or a membership input ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)).
6. Identifies every inscription by inscription ID, never by sat ([5.7 References: inscription IDs](#57-references-inscription-ids)).
7. Decodes a `br`-encoded master inscription before reading its mint settings ([5.2 Master](#52-master)).
8. Never executes code from an add-on, and treats add-ons as official only under the Add-ons root the master inscription names ([7.3 Add-ons](#73-add-ons), [7.5 Layers, not replacements](#75-layers-not-replacements)).
9. SHOULD cap file sizes, fail closed on files it can't parse, and show still images in lists ([9 Security and reader considerations](#9-security-and-reader-considerations)).
10. Ignores unknown keys and names ([5.4 Mint children](#54-mint-children), [3 Goals and non-goals](#3-goals-and-non-goals)).
11. Labels open collections "Open collection", never as Bitmap-holder collections, and never shows an extra `N.bitmap` parent on an open collection member as Bitmap-linked ([6.8 Open collections](#68-open-collections)). It never excludes a member for a bad or missing `h`, a pattern, a cutoff or a cap: those get, at most, a warning.

**Adding open collection support (new in 1.1).** A checker or reader written for 1.0 adds: `open` as a supported `collectionType`; after step 2, a branch by type that, for `open`, skips steps 3–6 and runs step 3m (not a master child: look at the child's content type and, only for a one-parent `text/html` child, its body); the `IS_MASTER` code; a definite in-page result; the "Open collection" label; sealed or unsealed and burned or not shown separately; and, optionally, the `HEIGHT_WARNING` warning, `intendedHeights` and how many members share an `h`. Until it updates, it reports `UNSUPPORTED_TYPE` for open collections, which is safe: it never shows wrong members. Support for the provisional parcel-holder type is optional ([6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional)).

### 12.4 Reference code

Reference code is open, inscribed example code: small modules inscribed on Bitcoin that use only the `/content/` and `/r/` recursion endpoints and show one way to read Bitmap artifacts correctly. The standard is the rules. Reference code is an optional, reusable example of following them, so that apps that use it read the same data the same way. It is not required and not enforced. It is not software to install, a platform or a contract, and it decides nothing: what counts is the text of this standard.

An app can use reference code, write its own code from this standard, or mix the two. Either way, the result should match the rules in the sections cited above. Planned modules, all optional, with no renderer:

- Reader: parents, CBOR, master metadata, collection type, mint settings, add-on lists, and freeze labels and supply status from confirmed burns.
- Checker: the same membership check as the master code ([6.5 Membership check](#65-membership-check)).
- Profile loaders: for example GLB and Draco for `bitmap-3d/1`, and add-on `profiles` matching ([10 Optional profiles](#10-optional-profiles)).
- Importers and exporters, plus unit and type conversions.
- Mint builder and co-signer: builds and checks mints in the mint transaction layout ([6.7 Mint transaction layout](#67-mint-transaction-layout)), including the pointer for each mint child, and can apply the master inscription's mint guidance before co-signing. A self-hostable co-signing kit, so a creator can hold the collection inscription after a hand-over and still run public mints, is planned ([11.1 Minting and marketplace platforms](#111-minting-and-marketplace-platforms)).

Reference code modules will be inscribed on Bitcoin. Inscription IDs will be listed in this repository when published. Before any module is inscribed, the Reader and the Checker will support `collectionType`: a missing value read as `bitmap-holders`, `open` checked as [6.8 Open collections](#68-open-collections) describes, and an unknown value reported as unsupported ([5.2 Master](#52-master), [6.5 Membership check](#65-membership-check)). They will report the provisional `parcel-holders` type as unsupported until a later version marks it final.

### 12.5 Known gap: first-is-first

This gap applies only to Bitmap-holder collections (and, while provisional, parcel-holder collections); an open collection has no indexer-only step. The master inscription runs no first-is-first check, so step 6 of the membership check is indexer-only ([6.2 N.bitmap: valid Bitmap claim](#62-nbitmap-valid-bitmap-claim)). The in-page check can't detect a copied Bitmap, so it MUST NOT present a definite member result: it reports `valid = null` and readers show the indexer's result ([6.5 Membership check](#65-membership-check)).

## 13. Worked examples

The templates in sections 5–7 show each inscription. The examples below cover cases they don't.

### Frozen launch with a profile

A frozen launch whose art file follows `bitmap-3d/1`: the `E3_LAUNCH` and the master metadata (shown as JSON, inscribed as CBOR).

```
E3_LAUNCH = { "type": "edition", "version": "<platform version string>",
              "launchSetting": "frozen", "collectionType": "bitmap-holders" }

{ "name": "Example 3D Edition", "description": "", "creator": "<creator name or address>",
  "collectionTag": "BM10a1b2c3d4e", "assetId": "<GLB art file inscription id>",
  "format": "model/gltf-binary", "previewId": "<PNG or WebP preview inscription id>",
  "profiles": ["bitmap-3d/1"], "launchSetting": "frozen",
  "collectionType": "bitmap-holders", "v": 1 }
```

### Traits mint child metadata

```
{"f": "BM10a1b2c3d4e", "h": 840000, "artist": "...", "series": "..."}
```

### Mint transaction layout and pointers

Following [6.7 Mint transaction layout](#67-mint-transaction-layout). Values are in sats; offsets count from the first sat of output 0.

Single mint, with a Bitmap UTXO of 546 sats and a collection inscription UTXO of 546 sats:

```
inputs:   0 Bitmap (546)   1 collection inscription (546)   2 commit
outputs:  0 Bitmap returned        546   offsets      0 –   545
          1 collection insc. ret.  546   offsets    546 – 1,091
          2 mint child             330   offsets  1,092 – 1,421
          3+ payment outputs, if any
R = 546 + 546 = 1,092, so the mint child's pointer is 1,092
```

Three mint children in one reveal, with Bitmap UTXOs of 546, 10,000 and 600 sats and a collection inscription UTXO of 546 sats:

```
inputs:   0 Bitmap 1 (546)  1 Bitmap 2 (10,000)  2 Bitmap 3 (600)
          3 collection inscription (546)  4 commit (envelopes 1, 2, 3)
outputs:  0 Bitmap 1 returned         546   offsets      0 –    545
          1 Bitmap 2 returned      10,000   offsets    546 – 10,545
          2 Bitmap 3 returned         600   offsets 10,546 – 11,145
          3 collection insc. ret.     546   offsets 11,146 – 11,691
          4 mint child 1              330   offsets 11,692 – 12,021
          5 mint child 2              330   offsets 12,022 – 12,351
          6 mint child 3              330   offsets 12,352 – 12,681
          7+ payment outputs, if any
R = 546 + 10,000 + 600 + 546 = 11,692
pointer(j) = R + 330 × (j − 1):  child 1 = 11,692, child 2 = 12,022, child 3 = 12,352
```

Each pointer is the first sat of that mint child's own output. Mint child 2 names Bitmap 2 and the collection inscription as parents. The Bitmap holder (or each Bitmap's holder) signs inputs 0–2 (key path, `SIGHASH_ALL`), the collection inscription holder signs input 3, and the commit's builder signs input 4.

Single mint in an open collection ([6.8 Open collections](#68-open-collections)), with a collection inscription UTXO of 546 sats and one buyer funding input of 20,000 sats:

```
inputs:   0 collection inscription (546)   1 buyer funding input (20,000)   2 commit (envelope)
outputs:  0 collection insc. ret.  546   offsets    0 –   545
          1 mint child             330   offsets  546 –   875
          2+ payment, fee and change outputs (for example the platform's payment, then the buyer's change)
R = 546 (the returned collection inscription output), so the mint child's pointer is 546
```

The buyer's input adds no output before the mint child, so R and the pointer are the same as without it. The mint child's sats come from the buyer's input, the first input after the collection inscription, so they are fresh sats. The collection inscription holder signs input 0, the buyer signs input 1, and the commit's builder signs input 2. The envelope names only the collection inscription as its parent.

### Membership check results

Mint children of a Bitmap-holder collection, delegating to one master inscription, checked by an indexer (all six steps) and by the master inscription's in-page check (steps 1–5 only, [6.5 Membership check](#65-membership-check)):

| Parents | Indexer | In-page check |
| --- | --- | --- |
| 840000.bitmap, collection inscription | `MEMBER` | `UNVERIFIED`, `valid` null |
| A later copy of 840000.bitmap, collection inscription | `NOT_MEMBER`, `BITMAP_COPY` | `UNVERIFIED`, `valid` null |
| 840000.bitmap, 840021.bitmap, collection inscription | `NOT_MEMBER`, `NOT_BITMAP` | the same |
| A `text/html` "840022.bitmap", collection inscription | `NOT_MEMBER`, `NOT_BITMAP` | the same |
| 840000.bitmap only | `NOT_MEMBER`, `NO_COLLECTION_PARENT` | the same |
| 840000.bitmap, collection inscription, an extra non-Bitmap parent | `MEMBER` | `UNVERIFIED`, `valid` null |
| 840000.bitmap, collection inscription, minted after 840000.bitmap already has K items | `MEMBER` (`perBitmap` is guidance only) | `UNVERIFIED`, `valid` null |
| 840000.bitmap, collection inscription, minted past the master metadata's `mintEndHeight` or beyond its `maxSupply` | `MEMBER` (declared cutoffs are guidance; an app MAY show an informational warning) | `UNVERIFIED`, `valid` null |
| Any, under mint settings whose `collectionParent` is not an inscription ID | `NOT_MEMBER`, `MALFORMED_RULES` | the same, `valid` false |
| Collection inscription only | `NOT_MEMBER`, `NOT_BITMAP` (a Bitmap-holder collection also needs a Bitmap parent) | the same |
| Any, under a master inscription with no `collectionType`, or a null one | Checked as `bitmap-holders`: the rows above apply | the same |
| Any, under a master inscription whose `collectionType` is unknown, for example `"other-type"` | `UNSUPPORTED_TYPE`: neither member nor non-member; the collection shows as unsupported | the same, `valid` null |

### Open collection membership check results

Mint children of an open collection (`"collectionType": "open"`), checked by an indexer and by the master inscription's in-page check. Every step uses recursion, so both give the same result. Each child was confirmed in block 871,200. The check never reads `h`; the last column shows the optional warning.

| Parents | Metadata | Result | Optional warning |
| --- | --- | --- | --- |
| Collection inscription | `{"f": "<TAG>", "h": 871111}` | `MEMBER` | none |
| Collection inscription | `{"f": "<TAG>", "h": 871200}` (the block it was confirmed in) | `MEMBER` | none |
| Collection inscription | `{"f": "<TAG>", "h": 871111}`, a second child with the same `h` | `MEMBER` (shared heights are allowed) | none |
| Collection inscription | `{"f": "<TAG>", "h": 871201}` (a future block when confirmed) | `MEMBER` | `HEIGHT_WARNING` |
| Collection inscription | `{"f": "<TAG>"}` (no `h`), or no metadata | `MEMBER` | `HEIGHT_WARNING` |
| Collection inscription | `{"f": "<TAG>", "h": "871111"}` (text, not an integer) | `MEMBER` | `HEIGHT_WARNING` |
| Collection inscription | `{"f": "<TAG>", "h": 900000}`, outside `intendedHeights`, or past a declared cutoff | `MEMBER` | an app MAY warn |
| Collection inscription, 840000.bitmap | `{"f": "<TAG>", "h": 840000}` | `MEMBER`; the Bitmap parent confers no status | none |
| 840000.bitmap only | `{"f": "<TAG>", "h": 840000}` | `NOT_MEMBER`, `NO_COLLECTION_PARENT` | n/a |
| The master inscription (only parent: the collection inscription; `text/html` with `MINT_RULES`) | the master metadata | `NOT_MEMBER`, `IS_MASTER`; no banner ([7.7 Master burn](#77-master-burn)) | n/a |
| Any, under a master inscription that leaves out `collectionType` by mistake | `{"f": "<TAG>", "h": 871111}` | Checked as `bitmap-holders`: `NOT_MEMBER`, `NOT_BITMAP` | n/a |
| Any, read by a 1.0 checker that doesn't support `open` | any | `UNSUPPORTED_TYPE`, `valid` null | n/a |

### Add-on metadata

Four add-ons in the same set, in ord sequence order, shown as JSON (inscribed as CBOR). Each is a child of the set with content type `model/gltf-binary`.

```
A  { "kind": "animation", "scope": "collection" }
   a walk clip for every member
B  { "kind": "animation", "scope": { "filter": { "digits": "8400??" } } }
   a clip for Bitmaps 840000-840099
C  { "kind": "animation", "scope": [840000, 840021] }
   a custom clip for the items on 840000.bitmap and 840021.bitmap
D  { "kind": "animation",
     "scope": { "filter":
       { "all": [ { "range": [840000, 849999] }, { "mod": [10, 7] } ] } } }
   a clip for Bitmaps 840000-849999 ending in 7
```

Resolving `animation`:

| Height N | Tier 1 (height list) | Tier 2 (filter) | Tier 3 (collection) | Result |
| --- | --- | --- | --- | --- |
| 840000 | C | B | A | C |
| 840021 | C | B | A | C |
| 840050 | none | B | A | B |
| 840057 | none | B, D | A | D (latest of the filter tier) |
| 845007 | none | D | A | D |
| 900000 | none | none | A | A |

If a later add-on E `{ "kind": "animation", "scope": [840000], "replaces": "<C's inscription id>" }` were added, C would be dropped: 840000 would get E, and 840021 would fall back to the filter tier and get B.

Malformed examples, all ignored: `{ "digits": "8400??" }` (a test outside a `filter`), `{ "filter": { "digits": "08400?" } }` (leading zero), `{ "filter": { "mod": [10, 10] } }` (r not less than m), `{ "filter": { "range": [5, 1] } }` (from larger than to), `{ "filter": { "range": [0, 9007199254740992] } }` (above 2^53 − 1), `{ "trait": "gold" }` (unknown key).

An avatar version of an edition is one add-on scoped to `"collection"`, as in the add-on template ([7.4 Add-on metadata](#74-add-on-metadata)). For a collection where each item differs, each item gets its own avatar add-on, scoped by its Bitmap height, for example `[840000]` ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)).

## 14. Profile extensions under discussion

Proposed additions to `bitmap-3d/1` or `bitmap-avatar/1`, never to the core. None is part of the standard yet.

1. `bitmap-3d/1`: a BRC-420-style tag in the master inscription, `<metaverse src=/content/<GLB>>` plus `<materialdata><texture src>`, for worlds that need the texture (a shared 1×1 white PNG for flat colors).
2. `bitmap-3d/1` file guidance: Draco and WebP; no required meshopt, quantization or KTX2; ≤ 1,024 meshes; joints as few as practical; validate before inscribing. Meshopt for general objects depends on world-engine support. Size limits and budgets are set in [10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression).
3. `bitmap-3d/1` and `bitmap-avatar/1` animation names: `idle`, `walk`, `run`, `fall`, `fly`, plus optional `jump`.
4. `bitmap-3d/1`: a collection table mapping Traits variants to GLB ids, color slots and 2D images (a shared format, or JSON).
5. Profile tooling: reference code with no 3D engine, plus adapters for individual worlds ([12.4 Reference code](#124-reference-code)).
6. Shop hook (`offer`) from an in-world shop to a launch: needs a public mint API or an inscribed mint module; the mint child goes to the buyer's Bitmap. An integration hook for a profile or a platform, not the core.
7. `bitmap-3d/1` units: physical facts in meters and degrees; placement in each world's own units, converted by each app (reference code may include converters).

## 15. Open questions and watch notes

1. Worlds that read only the first 100 children of a Bitmap could miss an owner's later build once items are minted under it. Should the standard give readers guidance on this?
2. Do the main Bitmap worlds match the `bitmap-3d/1` conventions (GLB meters, +Y up, +Z front, feet origin), and will they support named color slots?
3. Is the master metadata (`/r/metadata/<master id>`) enough for world engines, or is a BRC-420-style tag also needed ([14 Profile extensions under discussion](#14-profile-extensions-under-discussion), item 1)? Who builds the mint transaction for an in-world shop?
4. Profile name: is `bitmap-3d/1` final?
5. On-chain first-Bitmap coverage past block 941,999: an OCI module update, or the LiveOCI cross-check only.
6. Reader compatibility: add-ons and the master inscription lookup need `/r/children`, and membership needs `/r/parents`; not every explorer serves both.
7. Labels (burn tags settled: `bitmap-mint-closed` for the collection inscription's closing burn only, the neutral `bitmap-burn` for every other burn, and readers never rely on the tag; [6.6 Closing, burns and supply](#66-closing-burns-and-supply)): final wording of the freeze labels ([7.6 Freeze, validity and disclosure](#76-freeze-validity-and-disclosure)) and the supply labels ([6.6 Closing, burns and supply](#66-closing-burns-and-supply)). Do common readers report the `burned` charm in `/r/inscription`?
8. Add-ons across sets: how should apps combine add-ons from several sets? Proposal: apps choose which sets to apply, and within each set the resolution order in [7.4 Add-on metadata](#74-add-on-metadata) applies (height list, then filter, then collection; latest wins within a tier). Should a creator keep several sets open at once? Scope selection itself is settled in [7.4 Add-on metadata](#74-add-on-metadata): it uses the Bitmap height only, and trait-based targeting is out of scope.
9. Meshopt compression for general 3D objects in `bitmap-3d/1` ([10.3 Profile bitmap-3d/1: budgets and compression](#103-profile-bitmap-3d1-budgets-and-compression)).
10. Declared cutoffs: sealed and unsealed are declarations in the master metadata (`mintEndHeight`, `mintEndTime`, `maxSupply`, [5.3 Master metadata](#53-master-metadata)), honored by the launchpad and shown by apps; only a burn is on chain. Should the field names be pinned, and should `mintEndTime` use a block-based form too? Version 1.0 called a collection whose collection inscription is not burned an "open mint"; that is now an "unburned collection", and the term "open mint" is retired, not reused. The new collection type is the open collection ([6.8 Open collections](#68-open-collections)).
11. Wearable profile name: `wearable` is reserved ([10.4 Avatar and wearable profiles](#104-avatar-and-wearable-profiles)). Should it be pinned as a `name/major` string such as `bitmap-wearable/1`, matching the other profiles?
12. Parcel-holder collections: the open questions in [6.9 Parcel-holder collections (provisional)](#69-parcel-holder-collections-provisional), to be settled before the type is final.
13. Open collections: should `intendedHeights` gain a grammar for block-hash and transaction-hash patterns, or is a text `note` enough ([5.3 Master metadata](#53-master-metadata))?
14. Open collections: should writers be required to put the confirming block's height bound on `h` at all, or is "MUST include, SHOULD NOT be in the future" enough? Apps only warn today.

### 15.1 Watch note: blocators

Blocators (block-based inscription locators), including the planned bloc suffix `/content/<inscription id>?bloc=<reveal block>`, are a pending third-party proposal by blockamoto (Bitoshi). They are not part of Bitcoin or ord. No BIP has been published. If one is adopted, support would be optional for apps, and this standard requires no compliance with it. This standard depends only on inscription IDs and will not adopt blocators or bloc; any use of them is optional and up to each app.

## 16. License

The specification text and the reference code are released under CC0 1.0 Universal (public domain dedication). Anyone may copy, modify, distribute and use them, even commercially, without asking permission. See the LICENSE file in this repository or https://creativecommons.org/publicdomain/zero/1.0/.
