# Worked example for FDT-P Ele

FDT-P Ele (C6 in the manuscript) illustrates how a four-component electrolyte was represented, scored at 25 °C and 5C, and evaluated in an NCM811/graphite full cell.

## 1. Represent the formulation

Four organic-component slots and two lithium-salt slots accommodate the three organic components and one salt in FDT-P Ele. The table illustrates how to fill the slots using the reported composition and the SMILES identifiers from Supplementary Table S1.

| Slot | Component | Reported mol% | SMILES or placeholder |
| --- | --- | ---: | --- |
| Organic 1 | FEC | 3.7 | `O=C1OCC(F)O1` |
| Organic 2 | DMC | 78.5 | `COC(=O)OC` |
| Organic 3 | TMM | 7.4 | `COC(OC)OC` |
| Organic 4 | Empty | 0 | `O<sep>0` |
| Salt 1 | LiPF₆ | 10.3 | `[Li+].F[P-](F)(F)(F)(F)F` |
| Salt 2 | Empty | 0 | `O<sep>0` |

The mole percentages include the salt and sum to 99.9% because the manuscript reports them to one decimal place. The table illustrates the slot layout. For model input, the workflow uses the normalised composition and the fixed slot order used for training. Each occupied slot pairs its SMILES with its mole percentage, for example `O=C1OCC(F)O1<sep>3.7` using the rounded FEC value. A `<sep>` delimiter also joins consecutive slots.

## 2. Predict retention at 25 °C and 5C

Pass the complete formulation sequence to the frozen SMI-TED encoder to obtain one 768-dimensional embedding. Append the numerical temperature and charging rate (25 and 5) to form the 770-dimensional input. Apply the feature standardisation fitted during training and pass the result to the trained MLP. The output, $\widehat{R}_{5C}$, is the predicted ratio of the discharge specific capacity after 5C charging to the corresponding 1C reference.

## 3. Interpret the ranking and enrichment

A formulation with LiPF₆ as its only salt enters the LiPF₆ single-salt group for ranking. The workflow retained up to 100,000 candidates from each of the ten salt systems, giving 579,014 candidates from 1,397,575 distinct formulation sequences. The top 1% was then taken across the combined retained set by predicted $R_{5C}$.

Within the retained set, 950 candidates shared the FEC/DMC/TMM/LiPF₆ component combination, and 56 entered the top 1%. The selection rate for this combination was $56/950 \approx 5.89\%$, or about **5.89 times** the overall 1% selection rate. This enrichment describes the combination across different proportions. The model score used to rank an individual formulation depends on its own proportions.

## 4. Check the prediction against the full-cell experiment

For each of six representative formulations, compare the prediction with the experimental ratio $R_{5C}=Q_{5C}/Q_{1C}$. Both terms are discharge specific capacities from the same formulation and rate-test series at 25 °C, measured after charging at the indicated rates.

FDT-P Ele ranked first among the six formulations in both the predicted and measured comparisons. Its measured $R_{5C}$ was **72.11%**, and the predictor overestimated the absolute retention for this formulation. In the subsequent full-cell performance evaluation, FDT-P Ele delivered a discharge specific capacity of **130.89 mAh g⁻¹** under 5C charge and discharge.

[Return to the screening workflow](../README.md)
