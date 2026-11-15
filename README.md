# CrackSC

## Overview

CrackSC is a pavement crack segmentation dataset introduced by Guo et al. (2023).

- Task: segmentation
- Images: 197
- Images with annotations: 195
- Annotations: 535
- Classes: 1 (crack)
- Annotation format: binary PNG masks (255 = crack, 0 = background)
- Split: no official split provided by the dataset release

The dataset contains 197 images (`320x480`) captured by an iPhone 8 around Enoree Ave in Columbia, South Carolina (195 images contain crack masks and 2 images, `147.png` and `148.png`, have empty background masks). Images emphasize complex scenes with shadows, leaves, and moss.

## Source Dataset

- Name: CrackSC
- Source repo: https://github.com/jonguo111/Transformer-Crack
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S0926580522005167
- DOI: https://doi.org/10.1016/j.autcon.2022.104646

## License

MIT License (per the `LICENSE` file in `jonguo111/Transformer-Crack`).

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/cracksc-segmentation
- Source dataset: https://github.com/jonguo111/Transformer-Crack

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
