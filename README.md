# spectralSeparability

> Spectral separability analysis for two-photon microscopy fluorescence imaging -- genetic algorithm optimization for fluorophore selection.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
graph LR
    A[2PM System<br/>Constraints]:::input --> B[Fluorophore<br/>Candidates]
    B --> C[GA Optimization]
    C --> D[Separability Index]
    D --> E[Optimal Selection]:::output

    classDef input fill:#FDF2E9,stroke:#D4A574
    classDef output fill:#EAFAF1,stroke:#82C9A1
```

## Overview

spectralSeparability computes the spectral separability index X_ijk for two-photon microscopy (2PM) fluorescence imaging systems. Given the constraints of a specific 2PM setup (excitation sources, dichroic mirrors, emission filters, PMT sensitivities), the toolkit evaluates how well candidate fluorophore combinations can be spectrally distinguished, and uses a genetic algorithm to find the optimal fluorophore panel.

The separability index accounts for the full optical path -- excitation spectra, fluorophore absorption and emission, dichroic splitting, emission filtering, and detector sensitivity -- enabling researchers to make informed decisions about fluorophore selection before running experiments.

## Key Features

- **Spectral separability index (X_ijk)** -- quantitative metric for fluorophore distinguishability in a given 2PM configuration
- **Genetic algorithm optimization** -- automated search for optimal fluorophore combinations under system constraints
- **Full optical path modeling** -- excitation source, dichroic mirrors, emission filters, PMT spectral sensitivity, and tissue attenuation
- **System-specific analysis** -- pre-configured for Olympus FV1000MPE but adaptable to any 2PM setup
- **Spectral unmixing** -- linear unmixing to improve signal separation in multi-channel acquisitions
- **Visualization** -- separability matrices, spectral overlap plots, and optimization convergence plots

## Quick Start

```bash
git clone https://github.com/petteriTeikari/spectralSeparability
```

In MATLAB:

```matlab
addpath(genpath('spectralSeparability'));

% Analyze spectral characteristics for FV1000MPE system
analyzeSpectralCharacteristics_FV1000MPE

% Run GA optimization for fluorophore selection
optimize_2PM_system
```

## Project Structure

```
spectralSeparability/
├── analyzeSpectralCharacteristics_FV1000MPE.m  # Main analysis script
├── optimize_2PM_system.m          # GA optimization entry point
├── computeSpectralSeparabilityMatrix.m  # X_ijk computation
├── computeSpectralMixing.m        # Spectral mixing analysis
├── import_fluorophoreData.m       # Fluorophore database import
├── import_filterTransmissionData.m     # Filter spectra import
├── import_lightSources.m          # Excitation source spectra
├── import_SpectralSensitivityPMT.m     # PMT sensitivity import
├── optim_Xijk_costFunction_ga.m   # GA cost function
├── data/                          # Spectral databases (fluorophores, filters, sources)
├── figures/                       # Reference figures
├── figuresOut/                    # Generated output figures
├── 3rdParty/                      # Third-party dependencies
└── tools/                         # Utility functions
```

## Citation

If you use this software in your research, please cite:

```bibtex
@software{teikari2015spectralseparability,
  author = {Teikari, Petteri},
  title  = {{spectralSeparability}: Spectral Separability Analysis for Two-Photon Microscopy},
  year   = {2015},
  url    = {https://github.com/petteriTeikari/spectralSeparability}
}
```

## License

MIT License. See [LICENSE](LICENSE) for details.
