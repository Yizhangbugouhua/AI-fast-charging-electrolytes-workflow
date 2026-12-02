# Computational workflow for fast-charging electrolyte screening

This repository documents the workflow used to screen multicomponent electrolytes for fast charging in NCM811/graphite full cells. The predictor estimates discharge capacity retention relative to a 1C reference for a given formulation, temperature and charging rate.

## 1. Curate literature records and match the 1C reference

Use a large language model to extract electrolyte compositions, test conditions and capacity data from published studies. Of the 15,824 initial records, retain relevant NCM811/graphite full-cell results, remove duplicates and verify the charging rates and discharge capacities against the source text, tables and plots.

For each target charging rate, match the reported discharge specific capacity to the 1C reference from the same formulation, cell system and rate-test series. Calculate the target as $R_{xC} = Q_{xC}/Q_{1C}$, where both capacities are discharge specific capacities measured after charging at their respective rates. This yields 163 verified literature records for initial modelling.

## 2. Encode each formulation in six slots

Convert reported compositions to normalised mole percentages over the complete electrolyte, including the salts. Map each component to its SMILES representation and arrange the pairs in a fixed sequence of four organic-component slots and two lithium-salt slots. Write each occupied slot as `SMILES<sep>mol%` and use `O<sep>0` for unused slots. Join the slots with `<sep>`. The resulting sequence represents the complete formulation and is used consistently for both measured records and generated candidates.

## 3. Embed formulations with SMI-TED and train the MLP

Encode the complete formulation sequence with the frozen, pretrained SMI-TED encoder to obtain a 768-dimensional embedding. Append temperature (°C) and charging rate (C-rate) to obtain a 770-dimensional feature vector. Train a multilayer perceptron (MLP) regressor to predict $R_{xC}$ from these features.

For the final model, use a stratified 70:10:20 training, validation and test split. Fit feature standardisation on the training subset and reuse it for validation, testing and candidate screening. The output is a predicted capacity retention at the specified temperature and charging rate.

## 4. Update the model and formulation constraints in two feedback rounds

Fit the initial model to the curated literature records and use its predictions to select candidates for experimental evaluation.

- **Round 1.** Add valid full-cell measurements from successfully prepared formulations to the modelling dataset and retrain the MLP. Use preparation observations, such as incomplete salt dissolution, to revise the composition constraints for subsequent candidate generation.
- **Round 2.** Use the updated model and revised constraints to select the next candidates. Add the valid full-cell measurements to the modelling dataset and retrain the MLP again. The final modelling dataset contains 267 formulation–condition–performance records.

## 5. Screen candidates at 25 °C and 5C and compare with experiments

1. Sample candidate compositions from the component library under the composition and feasibility constraints. Convert the sampled mass proportions to mole percentages and use the same six-slot encoding. Count unique formulations by their full encoded sequences to obtain 1,397,575 distinct candidates.
2. Predict $R_{5C}$ at 25 °C with the final model. Rank the distinct candidates within each of the ten lithium-salt systems, retaining up to 100,000 per system. This produces a set of 579,014 candidates for subsequent screening and analysis.
3. Identify the top 1% by predicted $R_{5C}$ within the retained set. Compare the frequencies of component classes and combinations in this group with their frequencies in the full retained set.
4. Compare predictions with experimental $R_{5C}$ for six formulations spanning different predicted retention ranges. Among these, FDT-P Ele (FEC, DMC, TMM and LiPF₆) achieved the highest measured $R_{5C}$ (72.11%) and was selected for further full-cell evaluation.

## Worked example

[Follow FDT-P Ele from six-slot encoding to full-cell validation](docs/worked-example.md).
