# IS 10262 Mix Designer

Single-file concrete mix proportioning web app to **IS 10262:2019**, built for Boominathan on 30 December 2026.
Open `index.html` in any browser — no build step and no internet connection required.

## Scope

- Ordinary and standard grades **M10–M60**
- Plain and reinforced concrete durability limits from **IS 456:2000 Table 5**, including the Table 6
  minimum-cement adjustment for 10 mm (+40 kg/m³) and 40 mm (−30 kg/m³) aggregate
- Target mean strength as the higher of `fck + 1.65S` and `fck + X`
- Good/fair site control or a user-entered tested standard deviation
- Free w/c estimated from digitised IS 10262 Fig. 1 curves for OPC 33, OPC 43/PPC/PSC and OPC 53,
  with a manual override for chart readings or trial data
- Water content from aggregate size, shape, slump and chemical-admixture water reduction
- Fly ash, GGBS, silica fume and metakaolin replacement; optional 10% cementitious increase for
  fly ash at 20% or more for the first trial
- Coarse-aggregate fraction by aggregate size and fine-aggregate zone, corrected for w/c and pumping
- Absolute-volume quantities per cubic metre on an SSD aggregate basis
- Field batching correction using aggregate absorption and total moisture
- Quantities for a selected batch volume and per 50 kg bag of cement
- Trial Mixes 1–4 quantities, with Trials 3 and 4 at approximately ±10% w/c and the same free water
- Print/PDF report, copyable summary and CSV download

## Verification

Checked on 30 December 2026 against published worked examples:

- **IS 10262 Annex A M40 example** — PPC, severe exposure, 75 mm slump, 1% superplasticiser,
  23% water reduction, adopted w/c 0.36:
  app gives cement 410 kg/m³, water 148 kg/m³, fine aggregate 650 kg/m³,
  coarse aggregate 1,237 kg/m³, admixture 4.10 kg/m³ and field water 160 kg/m³,
  against the published rounded values 412 / 148 / 648 / 1,234 / 4.12 / 160 kg/m³.
- **Pumped M30 example** — severe exposure, w/c 0.45, 100 mm slump, 20% water reduction:
  app gives cement 351 kg/m³, water 158 kg/m³, fine aggregate 824 kg/m³ and
  coarse aggregate 1,116 kg/m³.
- **Default M25 example** — moderate exposure, OPC 53, 75 mm slump, 20 mm angular aggregate,
  Zone II sand: target strength 31.60 N/mm², w/c 0.50, cement 383 kg/m³,
  water 192 kg/m³, fine aggregate 682 kg/m³ and coarse aggregate 1,150 kg/m³.

## Limitations

The app provides preliminary trial proportions only. Final proportions require tested material
properties, trial batches, workability observation and cube-strength confirmation. High-strength
concrete (M65 and above), self-compacting concrete and mass concrete use separate IS 10262
procedures and are not included.
