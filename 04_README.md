# Air-Permeable Acoustic Metamaterial Window Insert — Project README

## Project Information

- **Title**: Air-Permeable Acoustic Metamaterial Window Insert
- **Course**: Computer-Aided Product Development (CAPD)
- **Professor**: Dr. Sunil Agrawal
- **Team Members**:
  - Nallimilli Sarath Pavan Kumar Reddy — Roll No: 24BSM040
  - Palthi Anji — Roll No: 24BSM041

## Overview

This project designs and develops an **air-permeable acoustic metamaterial window insert** that achieves broadband noise cancellation (>30 dB attenuation in 400–1500 Hz range) while maintaining continuous natural ventilation through a 33.3% open central airway. The insert uses sub-wavelength labyrinthine resonators to create destructive wave interference — a completely passive, zero-energy solution.

## GitHub Repository

🔗 https://github.com/ninja967/Air-Permeable-Acoustic-Metamaterial-Window-Insert

## Dependencies & Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| SOLIDWORKS | 2022+ | CAD model viewing/editing |
| Python | 3.8+ | Automation scripts |
| pywin32 | Latest | SolidWorks COM automation |
| python-pptx | Latest | Presentation generation |
| matplotlib | Latest | Concept diagram generation |
| numpy | Latest | Numerical computation |

## Installation

```bash
git clone https://github.com/ninja967/Air-Permeable-Acoustic-Metamaterial-Window-Insert.git
cd Air-Permeable-Acoustic-Metamaterial-Window-Insert
pip install pywin32 python-pptx matplotlib numpy
```

## Execution Commands

### View CAD Models
Open any `.SLDPRT` file from `03_Source_Code/CAD_Models/` in SOLIDWORKS 2022+.

### Rebuild All Models from Scratch
```bash
python 03_Source_Code/Automation_Scripts/build_all_models.py
```

### Run SolidWorks VBA Macro
In SolidWorks: `Tools > Macro > Run` → Select `03_Source_Code/Automation_Scripts/Acoustic_Metamaterial_Macro.bas`

### Generate Concept Diagram
```bash
python 03_Source_Code/Automation_Scripts/make_concept_diagram.py
```

### Generate Presentation
```bash
python 03_Source_Code/Automation_Scripts/create_presentation.py
```

## Folder Structure

```
├── 01_Report/              → Project report (DOCX/PDF)
├── 02_Videos/              → Simulation demonstration video
├── 03_Source_Code/
│   ├── CAD_Models/         → SolidWorks SLDPRT, STEP, STL files (3 models)
│   ├── Automation_Scripts/ → Python and VBA automation code
│   ├── Presentation/       → PowerPoint presentation
│   ├── Visual_Assets/      → Rendered images and concept diagrams
│   └── Parameters/         → Parametric equations file
├── 04_README.md            → This file
└── 05_GitHub_Link.txt      → GitHub repository URL
```

## Contact

For questions regarding this project, please contact the team members via their institutional email IDs.
