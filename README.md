# Air-Permeable Acoustic Metamaterial Window Insert

> **Passive Broadband Noise Cancellation with Continuous Natural Ventilation Using Sub-Wavelength Labyrinthine Resonators**

<p align="center">
  <img src="concept_how_it_works.png" alt="Working Principle — Destructive Interference with Open Airflow" width="720"/>
</p>

---

## 📋 Project Information

| Field | Details |
|-------|---------|
| **Project Title** | Air-Permeable Acoustic Metamaterial Window Insert |
| **Course** | Computer-Aided Product Development (CAPD) |
| **Professor** | Dr. Sunil Agrawal |
| **Department** | Department of Mechanical Engineering |
| **Institution** | Indian Institute of Technology (IIT) |
| **Academic Year** | 2026 |

### 👥 Team Members

| Name | Roll Number |
|------|------------|
| Nallimilli Sarath Pavan Kumar Reddy | 24BSM040 |
| Palthi Anji | 24BSM041 |

---

## 📌 Problem Statement

Urban environments expose building occupants to severe exterior noise pollution (75–85+ dB(A) from traffic, construction, and machinery). The fundamental engineering dilemma:

- **Open windows** → Fresh air ✅ but unbearable noise ❌
- **Closed windows** → Noise blocked ✅ but stale air, CO₂ buildup, HVAC dependency ❌
- **Traditional soundproofing** relies on heavy, airtight mass barriers — fundamentally incompatible with ventilation

### Our Solution

A **completely passive, zero-energy** window insert that uses **acoustic metamaterial geometry** to cancel sound waves through destructive interference while maintaining 33.3% open cross-section for continuous natural airflow. No electronics, no power, no maintenance.

---

## 🔬 Working Principle

The insert operates on four coupled physical principles:

### 1. Acoustic Wave Splitting
Incoming sound encounters a dual-channel junction: a direct central airway and narrow side entry slits leading to coiled labyrinth chambers.

### 2. Half-Wavelength Path Delay
- **Direct path** through central airway: L₁ = 30 mm
- **Labyrinth path** through serpentine baffles: L₂ ≈ 107 mm
- **Path difference**: ΔL = L₂ − L₁ = λ/2 (engineered for 400–1500 Hz urban traffic noise)

### 3. Destructive Interference
The labyrinth wave emerges 180° out of phase relative to the direct wave:

$$\Delta\phi = k \cdot \Delta L = \pi \quad (180°)$$

Crests meet troughs → net acoustic pressure ≈ 0 → **>30 dB noise attenuation**

### 4. Continuous Natural Ventilation
Bulk airflow (mass + momentum) follows the path of least resistance through the 20 mm open central airway. Sound cancellation occurs without obstructing ventilation.

---

## 🧩 System Architecture & Components

| Component | Dimensions | Function |
|-----------|-----------|----------|
| **Central Airway Channel** | 20.0 × 30.0 × 30.0 mm | Unobstructed ventilation duct (33.3% open cross-section) |
| **Serpentine Labyrinth Baffles** | 3 staggered partitions, 1.50 mm thick, 23.0 mm height | Compress ≈107 mm acoustic path into 20 mm side envelope |
| **Acoustic Entry Slits** | 2.00 mm calibrated doorways | Capture acoustic waves while bypassing bulk airflow |
| **Labyrinth Cavity & Back Plate** | 1.50 mm back plate, 28.5 mm deep chambers | Rigid acoustic impedance boundaries |
| **3×3 Modular Panel** | 180.0 × 180.0 × 30.0 mm lattice | 9 unit cells with 18 side resonators for full window coverage |
| **Window-Track Flange** | 5.0 mm perimeter lip (190 × 190 mm outer) | Toolless retrofit into existing window frames |
| **Acoustic Air Domain** | 60.0 × 230.0 × 30.0 mm | Inverse volume for FEA acoustic simulation |

### Visual Reference

<table>
  <tr>
    <td align="center"><img src="render_unit_cell_iso.png" width="200"/><br/><b>Unit Cell (Isometric)</b></td>
    <td align="center"><img src="render_unit_cell_front.png" width="200"/><br/><b>Unit Cell (Front Cross-Section)</b></td>
    <td align="center"><img src="render_unit_cell_top.png" width="200"/><br/><b>Unit Cell (Top View)</b></td>
  </tr>
  <tr>
    <td align="center"><img src="render_panel_3x3_iso.png" width="200"/><br/><b>3×3 Panel (Isometric)</b></td>
    <td align="center"><img src="render_panel_3x3_front.png" width="200"/><br/><b>3×3 Panel (Front)</b></td>
    <td align="center"><img src="render_air_domain_iso.png" width="200"/><br/><b>Acoustic Air Domain</b></td>
  </tr>
</table>

---

## 📐 Parametric CAD Design (SolidWorks 2022)

All geometry is 100% equation-driven using SolidWorks Equation Manager:

| Global Variable | Formula / Value | Evaluated | Purpose |
|----------------|----------------|:---------:|---------|
| `W_cell` | `60 mm` | 60.00 mm | Unit cell total width (X) |
| `H_cell` | `30 mm` | 30.00 mm | Unit cell total height (Y) |
| `D_cell` | `30 mm` | 30.00 mm | Extrusion depth (Z) |
| `W_airway` | `20 mm` | 20.00 mm | Central ventilation duct width |
| `t_wall` | `1.5 mm` | 1.50 mm | Uniform wall/baffle thickness |
| `w_slit_entry` | `2.0 mm` | 2.00 mm | Acoustic entry slit width |
| `N_passes` | `4` | 4 | Folded vertical passes per chamber |
| `W_chamber` | `(W_cell − W_airway) / 2` | 20.00 mm | Side resonator chamber width |
| `w_slit` | `(W_chamber − (N_passes+1)×t_wall) / N_passes` | 3.125 mm | Folded acoustic channel width |
| `L_baffle` | `H_cell − 2×t_wall − w_slit_entry` | 23.00 mm | Internal baffle wall length |
| `L_waveguide` | `100 mm` | 100.00 mm | Simulation duct port length |

The parametric equations file ([`metamaterial_equations.txt`](metamaterial_equations.txt)) can be imported directly into SolidWorks via `Tools > Equations > Import`.

---

## 📂 Project Folder Structure

```
Group_40_41_Acoustic_Metamaterial/
│
├── 01_Report/
│   └── (Project Report — DOCX/PDF)
│
├── 02_Videos/
│   └── (Simulation demonstration video)
│
├── 03_Source_Code/
│   ├── CAD_Models/
│   │   ├── Solid_Metamaterial_Frame.SLDPRT     # Unit Cell — SolidWorks native
│   │   ├── Solid_Metamaterial_Frame.STEP       # Unit Cell — STEP AP214 exchange
│   │   ├── Solid_Metamaterial_Frame.STL        # Unit Cell — 3D printable mesh
│   │   ├── Modular_Window_Panel_3x3.SLDPRT    # 3×3 Panel — SolidWorks native
│   │   ├── Modular_Window_Panel_3x3.STEP      # 3×3 Panel — STEP exchange
│   │   ├── Modular_Window_Panel_3x3.STL       # 3×3 Panel — 3D printable mesh
│   │   ├── Acoustic_Air_Domain.SLDPRT         # Fluid Domain — SolidWorks native
│   │   ├── Acoustic_Air_Domain.STEP           # Fluid Domain — STEP exchange
│   │   └── Acoustic_Air_Domain.STL            # Fluid Domain — mesh
│   │
│   ├── Automation_Scripts/
│   │   ├── build_all_models.py                # Python win32com automation — generates all 3 CAD models
│   │   ├── Acoustic_Metamaterial_Macro.bas     # SolidWorks VBA macro — builds unit cell from scratch
│   │   ├── create_presentation.py             # Python-pptx — generates 12-slide presentation
│   │   └── make_concept_diagram.py            # Matplotlib — generates concept physics diagram
│   │
│   ├── Presentation/
│   │   └── Acoustic_Metamaterial_Presentation.pptx  # 12-slide widescreen presentation
│   │
│   ├── Visual_Assets/
│   │   ├── concept_how_it_works.png           # Physical principle conceptual graphic
│   │   ├── render_unit_cell_iso.png           # Isometric render — unit cell
│   │   ├── render_unit_cell_front.png         # Front cross-section render — unit cell
│   │   ├── render_unit_cell_top.png           # Top view render — unit cell
│   │   ├── render_panel_3x3_iso.png           # Isometric render — 3×3 panel
│   │   ├── render_panel_3x3_front.png         # Front view render — 3×3 panel
│   │   ├── render_air_domain_iso.png          # Isometric render — acoustic air domain
│   │   └── render_air_domain_front.png        # Front view render — acoustic air domain
│   │
│   └── Parameters/
│       └── metamaterial_equations.txt          # SolidWorks parametric global variables
│
├── 04_README.md                               # This file
├── 05_GitHub_Link.txt                         # GitHub repository URL
├── .gitignore                                 # Git ignore configuration
└── README.md                                  # GitHub repository documentation
```

---

## 🚀 Installation & Execution Guide

### Prerequisites

| Software | Version | Purpose |
|----------|---------|---------|
| **SOLIDWORKS** | 2022 or newer | Opening and editing CAD models |
| **Python** | 3.8+ | Running automation scripts |
| **pip packages** | `pywin32`, `python-pptx`, `matplotlib`, `numpy` | Script dependencies |

### Step 1: Clone the Repository

```bash
git clone https://github.com/ninja967/Air-Permeable-Acoustic-Metamaterial-Window-Insert.git
cd Air-Permeable-Acoustic-Metamaterial-Window-Insert
```

### Step 2: Install Python Dependencies

```bash
pip install pywin32 python-pptx matplotlib numpy
```

### Step 3: Open CAD Models in SolidWorks

1. Launch **SOLIDWORKS 2022** (or newer).
2. Go to `File > Open`.
3. Navigate to `03_Source_Code/CAD_Models/` and open any `.SLDPRT` file:
   - `Solid_Metamaterial_Frame.SLDPRT` — Single unit cell
   - `Modular_Window_Panel_3x3.SLDPRT` — 3×3 window cassette
   - `Acoustic_Air_Domain.SLDPRT` — Inverse fluid domain for simulation
4. To inspect parametric formulas: `Tools > Equations`.
5. To modify dimensions: Edit any global variable and all dependent geometry updates automatically.

### Step 4: Run the SolidWorks VBA Macro (Optional — Rebuild from Scratch)

1. In SolidWorks, open a **blank new part** document.
2. Go to `Tools > Macro > Run`.
3. Browse to `03_Source_Code/Automation_Scripts/Acoustic_Metamaterial_Macro.bas`.
4. The macro automatically constructs the complete unit cell with all parametric equations, cuts, baffles, and material assignment.

### Step 5: Regenerate All 3 Models via Python Automation (Optional)

> ⚠️ **Requires**: Windows OS with SolidWorks installed and `pywin32` package.

```bash
cd 03_Source_Code/Automation_Scripts
python build_all_models.py
```

This script automates the creation of all three CAD models:
1. **Solid_Metamaterial_Frame** — Single unit cell with verified cuts
2. **Modular_Window_Panel_3x3** — 3×3 architectural cassette with mounting flange
3. **Acoustic_Air_Domain** — Inverse fluid domain with 100 mm simulation waveguides

Each model is saved as `.SLDPRT`, `.STEP`, and `.STL` with auto-generated renders.

### Step 6: Generate the Concept Diagram

```bash
cd 03_Source_Code/Automation_Scripts
python make_concept_diagram.py
```

Outputs `concept_how_it_works.png` — a high-resolution (300 DPI) physics diagram showing wave splitting, path delay, and destructive interference.

### Step 7: Generate the Presentation

```bash
cd 03_Source_Code/Automation_Scripts
python create_presentation.py
```

Outputs a 12-slide widescreen (16:9) PowerPoint presentation with embedded renders and technical content.

---

## 📝 Source Code Explanation

### Python Scripts (`.py` files)

| File | Purpose | Key Functions |
|------|---------|---------------|
| **`build_all_models.py`** | Master SolidWorks automation script | `build_unit_cell()` — Creates unit cell with parametric equations, base block extrusion, central airway cut, resonator cavity cuts, staggered baffle extrusions, and acoustic entry slit cuts. `build_modular_panel()` — Scales to 3×3 array with 54 baffles and mounting flange. `build_air_domain()` — Creates inverse fluid domain for FEA simulation with 100 mm waveguide ports. Uses `win32com.client` to interface with SolidWorks COM API. |
| **`create_presentation.py`** | Automated PowerPoint generator | Uses `python-pptx` to create a 12-slide widescreen presentation with custom styling (slate blue theme), embedded CAD renders, parametric tables, and technical content. Functions: `add_header()`, slide-by-slide content creation with shape positioning. |
| **`make_concept_diagram.py`** | Physics conceptual diagram generator | Uses `matplotlib` and `numpy` to render a visual schematic showing: incoming noise waves (sine curve), wave bifurcation into labyrinth chambers, baffle-guided serpentine path, and destructive interference (crest + trough = silence) with continuous airflow arrow. |

### VBA Macro (`.bas` file)

| File | Purpose | Key Procedures |
|------|---------|----------------|
| **`Acoustic_Metamaterial_Macro.bas`** | SolidWorks VBA macro | `Sub main()` — Automated construction sequence: (1) Creates new part, (2) Sets MMGS units, (3) Populates 11 parametric global equations via `EquationMgr.Add2()`, (4) Extrudes 60×30×30 mm base block, (5) Cuts central 20 mm airway through-all, (6) Cuts resonator cavities to 28.5 mm depth, (7) Extrudes 6 staggered baffles (3 per side), (8) Cuts 2.0 mm acoustic entry slits, (9) Assigns ABS material. |

### Configuration Files

| File | Purpose |
|------|---------|
| **`metamaterial_equations.txt`** | SolidWorks-importable parametric equations defining all 11 global variables that drive the entire geometry. Import via `Tools > Equations > Import`. |
| **`.gitignore`** | Excludes SolidWorks temp/lock files (`~$*`, `*.bak`), Python caches, legacy unrelated files, cropped render duplicates, and editor metadata. |

---

## 🖨️ Design for Additive Manufacturing (DFAM)

| Parameter | Specification |
|-----------|---------------|
| **Recommended Material** | ABS or PETG (high acoustic impedance, UV/weather resistant) |
| **Nozzle Diameter** | Standard 0.4 mm FDM |
| **Wall Configuration** | 4 solid perimeters (4 × 0.4 mm = 1.6 mm solid wall) — no hollow infill in baffles |
| **Build Orientation** | Vertical (Z-axis aligned with printer build direction) — self-supported, no internal overhangs |
| **Estimated Mass** | ≈220 g for 180 × 180 × 30 mm ABS panel |

---

## 🔧 Tools & Technologies Used

| Category | Tools |
|----------|-------|
| **CAD Software** | SOLIDWORKS 2022 (Parametric Equation-Driven Design) |
| **Programming** | Python 3.x, VBA (SolidWorks Macro) |
| **Python Libraries** | `pywin32` (COM automation), `python-pptx` (presentation), `matplotlib` + `numpy` (visualization) |
| **File Formats** | `.SLDPRT` (native), `.STEP` (exchange), `.STL` (3D printing), `.PPTX` (presentation) |
| **Version Control** | Git + GitHub |
| **Manufacturing Target** | FDM 3D Printing (ABS/PETG) |

---

## 📊 Expected Results

- **Noise Attenuation**: >30 dB reduction in the 400–1500 Hz urban traffic frequency range
- **Ventilation**: 33.3% open cross-section maintained for continuous natural airflow
- **Energy Cost**: Zero — completely passive, no electronics or power required
- **Installation**: Toolless retrofit into existing sliding window frames
- **Target Frequency**: Optimized for peak urban traffic noise (400–1500 Hz)

---

## 🔮 Future Scope

1. **Multi-frequency tuning** — Stacking panels with different labyrinth path lengths for wider bandwidth coverage
2. **FEA acoustic simulation** — COMSOL Multiphysics or ANSYS validation of transmission loss curves
3. **Large-scale field testing** — Installation in real urban buildings with calibrated SPL measurements
4. **Material optimization** — Exploring recycled PETG and bio-based polymers for sustainable manufacturing
5. **Active-passive hybrid** — Integrating MEMS microphones with the passive metamaterial for adaptive cancellation

---

## 📚 References

1. Ghaffarivardavagh, R., et al. (2019). "Ultra-open acoustic metamaterial silencer based on Fano-like interference." *Physical Review B*, 99(2), 024302.
2. Li, Y., & Assouar, B. M. (2016). "Acoustic metasurface-based perfect absorber with deep subwavelength thickness." *Applied Physics Letters*, 108(6), 063502.
3. Cummer, S. A., Christensen, J., & Alù, A. (2016). "Controlling sound with acoustic metamaterials." *Nature Reviews Materials*, 1(3), 16001.
4. Kumar, S., & Lee, H. P. (2019). "The present and future role of acoustic metamaterials for architectural and urban noise mitigations." *Acoustics*, 1(3), 590-607.
5. SolidWorks API Help Documentation — Dassault Systèmes (2022).
6. Python `pywin32` Documentation — Mark Hammond.

---

## 📜 License & Acknowledgments

Developed as part of the **Computer-Aided Product Development (CAPD)** curriculum under the guidance of **Dr. Sunil Agrawal**, Department of Mechanical Engineering.

**© 2026 — Nallimilli Sarath Pavan Kumar Reddy (24BSM040) & Palthi Anji (24BSM041)**

Released for academic, research, and non-commercial use.
