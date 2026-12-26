# ReporTrade world trade files

Aggregates of world merchandise trade, taken from the BACI database of CEPII. The ReporTrade
application reads them for the indicators that compare a regional bloc's trade with the
world's: trade intensity, trade complementarity and revealed comparative advantage.

## What a file holds

Each release carries one file per bloc, named `world_trade_<bloc>_V<release>.zip`, where
`<release>` is the BACI edition. Inside:

| Table | Content |
|---|---|
| `manifest.json` | source, edition, licence, citation, the bloc's members, the years, and the SHA-256 of every table |
| `bloc_flows.csv` | year, exporter, importer, HS6 product, value: every flow with a member (or former member) of the bloc on either side |
| `imports.csv` | year, importer, HS6 product, value: each country's imports from the world |
| `countries.csv` | country code and name |

Values are in US dollars, FOB, as BACI gives them after reconciling exporter and importer
declarations.

`world_trade_index.json` lists the files published, with their checksum. The application
downloads from it (Configuration page, "World trade data" card) and refuses a file whose checksum
does not match. A computer without network access can import the zip from the same card.

## Source and licence

CEPII, BACI, edition 202601 (HS 2022 nomenclature), released 22 January 2026:
https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37

Gaulier, G. and Zignago, S. (2010). BACI: International Trade Database at the Product-Level.
The 1994-2007 Version. CEPII Working Paper N°2010-23.

BACI is published under the Licence Ouverte / Open Licence 2.0 (Etalab). These files are
derived from it by aggregation, with no other change to the values, and are distributed under
the same licence: https://www.etalab.gouv.fr/licence-ouverte-open-licence/
