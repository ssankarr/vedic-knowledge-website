---
layout: default
title: "Vedic Knowledge Universe — graph v1 coverage note"
---

# Vedic Knowledge Universe — graph v1 coverage note

Created 12 Dec 2026 (Phase 2 of the library upgrade). Dataset: `graph.json` in this directory.
Method: three parallel extractors read the files below, each writing a JSON fragment; the fragments were merged with exact-duplicate and near-duplicate removal, then validated (JSON parse, every edge endpoint in the node set, kind and deck in the allowed sets, no empty summaries or sources).

## Counts

- **70 nodes, 211 edges** (214 extracted, 3 dropped as duplicates — see below).
- Kinds: deity 20, hero 24, sage 8, text 9, graha 9.
- Decks: Itihasas 23, Puranas 22, Vedas 9, Jyotisha 9, Upanishads 6, Gita 1.
- **No isolated nodes.** Two nodes looked isolated inside a single extractor's part but connect through the merged graph: Sanjaya (no edges from the five Purana/Itihasa files, but linked by the Gita chapters) and Vayu (no edges from the Veda files, but father of Hanuman and Bhima per MAHABHARATA.md, and a Krishna vibhuti in Gita 10.31).
- Hubs (by degree): Krishna 36, Vishnu 30, Mahabharata (text) 22, Bhagavata Purana 19, Rama 13, Bhagavad Gita 12, Garuda 12, Hanuman 11, Ramayana 10, Arjuna 10.
- Thinnest nodes: Brahma (1 edge — appears in the Ramayana, Bala 1.2), Shvetaketu (1 edge — taught by his father Uddalaka, Chandogya 6.1–6.16).

## Files used (27)

- Puranas/Itihasas: `puranas/RAMAYANA.md`, `puranas/BHAGAVATA.md`, `puranas/GARUDA.md`, `puranas/MAHABHARATA.md`, `puranas/DASHAVATARA.md`
- Gita: `gita/CHAPTER_01.md`, `gita/CHAPTER_10.md`, `gita/CHAPTER_11.md`
- Upanishads: `upanishads/BRIHADARANYAKA.md`, `CHANDOGYA.md`, `KATHA.md`, `ISHA.md`, `KENA.md`, `MUNDAKA.md`, `MANDUKYA.md`, `TAITTIRIYA.md`, `AITAREYA.md`, `PRASHNA.md`, `SHVETASHVATARA.md`, `KAUSHITAKI.md`, `MAITRI.md`
- Vedas: `vedas/RIG_VEDA.md`, `SAMA_VEDA.md`, `YAJUR_VEDA.md`, `ATHARVA_VEDA.md`
- Jyotisha: `jyotisha/FOUNDATIONS.md`, `jyotisha/SIVA_CHART.md`

## Duplicates dropped at merge (3)

- `uddalaka → shvetaketu` "taught" (SAMA_VEDA.md §6.1) — kept the Chandogya version, "taught his son" (CHANDOGYA.md 6.1–6.16), the primary source.
- `nachiketa → yama` "asked what happens after death" (YAJUR_VEDA.md §7.3) — kept the Katha version, "questioned" (KATHA.md 1.1.20–1.1.29), the primary source.
- `arjuna → bhagavad-gita` "appears in" (CHAPTER_01.md 1.1–1.47) — kept the MAHABHARATA.md §3.5 (Bhishma Parva 6.25–42) version; both sources support the edge.

## Sources flagged "(verse to confirm)" (20 edges)

All 20 are DASHAVATARA.md Bhagavata chapter references (1.3.24/25/28, 3.13, 3.18–19, 7.8, 8.6–8, 8.18–22, 8.24, 9.15–16, 12.2). DASHAVATARA.md §7 itself states those chapter numbers were not re-checked against a printed edition and should be confirmed in the next audit. The stories and the DASHAVATARA.md section citations are as stated in the file; only the Bhagavata chapter numbers carry the flag. No other edge carries the flag — every other verse number used was verified in its file.

## Figures left out and why

Kept to the 70-node v1 target; the following named figures from the read files are not nodes yet. Their stories stay in the library files for v2.

- Puranas/Itihasas: Devahuti (Kapila's mother), Hiranyaksha (Varaha's foe), Manu/Satyavrata, Hayagriva, Bali, Aruna (Garuda's brother), Kaushalya, Bharata, Uddhava, Parikshit.
- Upanishads: Satyakama, Gargi, Maitreyi, Ajatashatru, Balaki, Jabala, Raikva, Sanatkumara. (Narada is in, as a Puranas sage; his Chandogya teacher Sanatkumara is not, so that link is absent.)
- Vedas: Mitra, Savitri, Ushas, Rudra, Brihaspati.
- No rashi or nakshatra nodes in v1, so no graha→rashi or graha→nakshatra edges, even though the Jyotisha files state placements. The grahas connect instead through the Vimshottari dasha chain, the Rahu–Ketu axis, Sade Sati (Shani→Chandra), dispositors, and the 13 traditional-aspect (drishti) edges from SIVA_CHART.md §6 — all specific to Siva's chart, as their sources say.

## Deliberate omissions (strict-rule calls)

- Dhritarashtra → Duryodhana "is the father of" and Gandhari → Dhritarashtra "is the wife of" were NOT added: neither relationship is explicitly stated in the five Purana/Itihasa files read, so both were left out rather than inferred.
- Gita 11.26–27 (Arjuna seeing Bhishma, Drona and Karna entering Krishna's mouths) was NOT turned into edges: it is a vision-sighting, not a relationship.
- No deity→Veda edge was added unless the file names that deity in connection with that Veda. Hence no deity edge to the Yajur Veda (its named god in the file is Rudra, not a v1 node) and only a narrow "has a hymn addressed to him in" edge for Varuna→Atharva Veda (hymn 4.16).

## Notes for v2

- The `vishnu → narada` and `vishnu → vyasa` "descended as" edges come from the Bhagavata 1.3 twenty-two list, not the ten — the file states both are named among the twenty-two descents.
- The dasha chain includes `ketu → shukra` (Venus): Shukra is Venus and is in the node list, so the chain Saturn → Mercury → Ketu → Venus is complete as SIVA_CHART.md §8.1 states it.
- Kind is a coarse bucket in v1: epic antagonists (Ravana, Kamsa, Duryodhana, Hiranyakashipu) are filed as `hero` alongside protagonists, since the schema has no antagonist kind.
- Lenses are tagged only where the files support them: Vaishnava for Vishnu, Krishna, Rama, Sita, Lakshmana, Hanuman, Balarama, Dhruva, Prahlada, Garuda, the avataras, Parashurama, Kalki, Bhagavata Purana and Garuda Purana; Shaiva for Shiva; nothing else tagged.
