# neopets-collector — catalog data

Generated data for the **Neopets Plushie Collection Tracker** userscript, built from the itemdb dump
of 2026-07-01. Written by the tracker's ingest pipeline — not edited by hand.

- `data/plushies.json` — 3237 entries, short-keyed
- `data/meta.json` — dump date, counts, source ETag

```jsonc
{ "i": 446,        // internal_id — stable primary key
  "d": 11812,      // item_id — exact match key (null for a few entries)
  "n": "Blue Kacheek Plushie",
  "g": "toy_kacheekblue",  // image_id -> images.neopets.com/items/{g}.gif
  "c": "Plushies", // category, case-normalized
  "r": 46,         // rarity
  "nc": 0, "w": 0, // isNC, isWearable
  "y": "cat",      // why included: cat | name | wearable | scenery
  "amb": 1 }       // set when another entry shares this sprite
```

## Attribution and licence

Item data comes from **[itemdb.com.br](https://itemdb.com.br)** and is used under the **MPL-2.0**
licence, per [itemdb's terms of use](https://itemdb.com.br/terms). It is provided as-is and may not
be current, complete, or accurate.
