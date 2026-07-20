# AUX for Ascension CoA

An Auction House replacement for Ascension's Conquest of Azeroth client.

This fork targets the original WoW 3.3.5a client (`Interface: 30300`) used by
Ascension CoA. It builds on the Ascension-compatible AUX port and adds support
for CoA's custom item IDs, variants, qualities, required levels, and auction
behavior.

## Features

- Full AUX search, posting, auction, bid, and price-history interface.
- Dynamic caching of custom CoA items, including item IDs above 1,000,000.
- Persistent indexing of same-name CoA item variants.
- Variant item IDs shown in relevant listings and tooltips.
- Required levels read from auction tooltips to account for CoA overrides.
- Dynamic item-quality filters with safe custom-quality colors.
- TBC and WotLK disenchant value tables.
- CoA client-native auction deposit calculations.
- Expanded support for charged oils and drums.
- Optional Pawn score column when a compatible Pawn addon is installed.
- Configurable Auction House query pacing.

## Installation

1. Download or clone this repository.
2. Ensure the addon folder is named exactly `aux-addon`.
3. Place it in `Interface\AddOns` inside the Ascension CoA client directory.
4. Restart the client and enable `aux` in the addon list.

For the standard Ascension Launcher installation, the resulting path is:

```text
C:\Ascension\Launcher\resources\ascension-live\Interface\AddOns\aux-addon
```

AUX replaces the visible Auction House interface while enabled. Disable other
Auction House replacements if they conflict.

## Commands

```text
/aux
/aux scale <factor>
/aux ignore owner
/aux post bid
/aux tooltip value
/aux tooltip daily
/aux tooltip merchant buy
/aux tooltip merchant sell
/aux tooltip disenchant value
/aux tooltip disenchant distribution
/aux clear item cache
/aux populate wdb [first-id last-id]
/aux query delay <seconds>
```

Custom ID ranges can be preloaded when needed, for example:

```text
/aux populate wdb 1000000 1070000
```

The default query delay is `0.2` seconds and can be set between `0` and `10`.
The game server still controls when an Auction House query is accepted.

## CoA Compatibility Notes

- Custom items are learned when encountered in bags, auctions, or tooltips.
- Same-name variants retain separate item metadata and price history.
- Exact-name searches avoid applying one variant's level and quality to every
  other variant with the same name.
- Disenchant estimates use standard TBC/WotLK distributions. Ascension may use
  different results for specific custom items.
- Pawn scores depend on the installed Pawn version understanding the item's
  custom stats.

## Credits

This project is derived from and would not exist without:

- [shirsig/aux-addon](https://github.com/shirsig/aux-addon), the original AUX
  Auction House addon by shirsig.
- [Deiwulf/Aux-addon-Ascension](https://github.com/Deiwulf/Aux-addon-Ascension),
  the 3.3.5 Ascension/Project Epoch port used as the direct base for this fork,
  including work by its contributors and its Pawn integration.

Please support and credit the upstream authors when redistributing derivative
versions.

## Status

This is an unofficial community addon and is not affiliated with or endorsed
by Ascension.
