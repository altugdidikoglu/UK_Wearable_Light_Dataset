# Didikoglu et al. — Manchester, UK Wearable Light Dataset

Wearable light exposure, sleep diaries, subjective sleepiness, screening and questionnaire data collected in Manchester, UK. The release includes all 119 participants across both phases, including three light recordings whose first and last timestamps are less than 48 hours apart.

## Related study publications

- Phase 1. Didikoglu et al. (2023), “Associations between light exposure and sleep timing and sleepiness while awake in a sample of UK adults in everyday life,” *PNAS*. [Article](https://doi.org/10.1073/pnas.2301608120)
- Phase 2. Didikoglu et al. (2026), “Relationships between light exposure and aspects of cognitive function in everyday life,” *Communications Psychology*. [Article](https://doi.org/10.1038/s44271-025-00373-9)

## Light recordings

Light recordings are split by participant and Device_id. Each `light_<Device_id>.csv` contains records from that device only. A participant who used more than one device has a file for each device. The `Device_id` column and the GLC device reference identify the same logger.

The five α-opic equivalent daylight illuminance quantities and photopic illuminance were calculated offline from SpectraWear sensor counts. A lower limit of 0.1 lx was applied to the estimates. The `NIR` column contains raw sensor counts in arbitrary units. The device datasheet lists the ten physical AS7341 light channels. [SpectraWear technical paper](https://doi.org/10.1109/JIOT.2024.3355330)

## Package contents

- `datapackage.json` describes the package and supplementary table schemas.
- `data/` contains the metadata, questionnaire tables and recordings.
- `schemas/3.2.0/` contains the GLC schemas referenced by the package.

The recordings and tables come from the two-phase Manchester dataset at the linked source revision. [UK Wearable Light Dataset](https://github.com/altugdidikoglu/UK_Wearable_Light_Dataset/tree/46e0989fb063eb6444232a40d748cd681681970e)

## Run GLC validation

This package uses inclusive participant age ranges, including `66-inf` for ages 66 and older. Use the GLC 0.7.1 validation workflow to check these ranges.

1. Place the extracted package contents at the root of the dataset repository, with `datapackage.json` at the root.
2. Save the [0.7.1 workflow template](https://github.com/GlobalLightCommons/glc-framework/blob/validator-v0.7.1/validator/templates/github-actions/validate-glc-dataset.yml) as `.github/workflows/validate-glc-dataset.yml` in that repository.
3. In GitHub Actions, open **Validate GLC Dataset** and select **Run workflow**. Download the `validation-report` artifact from the completed run.
