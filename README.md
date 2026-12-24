
# 256×8 RAM — RTL to GDSII Implementation

A complete RTL-to-GDSII implementation of a parameterized **256×8 synchronous RAM**, using **Verilog, Yosys, OpenROAD and the Sky130HD standard-cell library**.

The project covers RTL design, functional verification, synthesis, floorplanning, placement, Clock Tree Synthesis (CTS), routing, timing analysis, DRC and LVS verification.

## Project Overview

The objective was to implement a synchronous RAM and take it through a complete open-source ASIC physical design flow, generating a final GDSII layout.

### Design Specifications

| Parameter | Specification |
|---|---|
| Design | Synchronous RAM |
| Data width | 8 bits |
| Memory depth | 256 words |
| Total capacity | 2048 bits |
| Address width | 8 bits |
| Read operation | Synchronous |
| Write operation | Synchronous |
| Read-during-write behavior | Read-first |
| Reset | Synchronous reset for output register |
| Target clock period | 10 ns |
| Target frequency | 100 MHz |

**Architecture:** The memory is implemented using standard-cell logic and flip-flops rather than a dedicated SRAM macro.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Verilog | RTL design |
| ModelSim | Functional simulation |
| Yosys | RTL synthesis |
| OpenROAD | Physical design |
| OpenROAD Flow Scripts (ORFS) | Automated RTL-to-GDSII flow |
| Sky130HD | Standard-cell technology library |
| KLayout | GDSII visualization and physical verification |
| Docker + WSL | Development environment |

## RTL-to-GDSII Flow

The design was taken through the following implementation stages:

1. **RTL Design:** Developed a parameterized synchronous RAM in Verilog.
2. **Functional Verification:** Tested read, write and reset operations using a Verilog testbench.
3. **Synthesis:** Converted RTL into a gate-level standard-cell netlist using Yosys.
4. **Floorplanning:** Defined core dimensions, aspect ratio, utilization and floorplan constraints.
5. **Power Planning:** Generated the power distribution network.
6. **Placement:** Performed standard-cell placement.
7. **Clock Tree Synthesis:** Built the clock distribution network.
8. **Routing:** Completed global and detailed routing.
9. **Timing Analysis:** Evaluated setup and hold timing.
10. **GDSII Generation:** Generated the final physical layout.
11. **Physical Verification:** Performed DRC and LVS checks.

## Physical Design Results

### Implementation Summary

| Parameter | Result |
|---|---:|
| Technology | Sky130HD |
| Target clock period | 10 ns |
| Target frequency | 100 MHz |
| Synthesized cell area | 79,852.84 µm² |
| Sequential area | 61,659.14 µm² |
| Sequential area percentage | 77.22% |
| Critical path delay | 5.3304 ns |
| Estimated total power | 17.5 mW |

*Area and power are tool-reported estimates from the implementation flow, not measured silicon results.*

### Timing Verification

| Parameter | Result |
|---|---:|
| Worst setup slack | +5.19 ns |
| Worst hold slack | +0.48 ns |
| WNS | 0.00 ns |
| TNS | 0.00 ns |
| Setup violations | 0 |
| Hold violations | 0 |

The design met the specified 10 ns clock constraint with no reported setup or hold violations.

### Physical Verification

| Check | Result |
|---|---|
| Design Rule Check (DRC) | 0 violations |
| Layout Versus Schematic (LVS) | Netlists match |
| Final GDSII | Generated |

## Design Visualizations

### 1. Floorplan and Placement

![Final Placement<img width="1099" height="1099" alt="final_clocks" src="https://github.com/user-attachments/assets/5c9c9d1e-8c7e-47e7-b1f5-8c60111db03d" />
<img width="1099" height="1099" alt="final_placement" src="https://github.com/user-attachments/assets/25f17396-ba0c-485e-80b7-993cf48e1b09" />


### 2. Clock Tree Synthesis

![Clock Tree](<img width="1099" height="1099" alt="final_clocks" src="https://github.com/user-attachments/assets/502a871c-eb1c-4161-8b3c-73a20af490fc" />
]()
)

### 3. Final Routing

![Final Routing](<img width="1099" height="1099" alt="final_routing" src="https://github.com/user-attachments/assets/d11ba04e-f5ee-4bd6-af53-67cfa5275280" />

)

### 4. Final Physical Layout

![Final Layout](<img width="1099" height="1099" alt="final_all" src="https://github.com/user-attachments/assets/738de8dc-ba10-46e8-b3ee-20a61ff29fc7" />

)

### 5. GDSII Layout in KLayout

![GDSII Layout](<img width="1920" height="1080" alt="Screenshot (705)" src="https://github.com/user-attachments/assets/b3ffb49d-1f8f-4e36-8e42-97016bc0995e" />

)

*Replace the image paths above with the actual screenshots committed to the repository.*

## Repository Structure

```text
256x8-RAM-RTL-to-GDSII/
│
├── rtl/
│   └── RAM_design.v
│
├── verification/
│   └── ram_tb.v
│
├── synthesis/
│   ├── synth.ys
│   ├── techmap.ys
│   ├── mapping.ys
│   ├── RAM_design_netlist.v
│   └── synth_stat.txt
│
├── physical_design/
│   ├── config.mk
│   ├── constraint.sdc
│   └── run_commands.sh
│
├── reports/
│   ├── timing_summary.txt
│   ├── area_summary.txt
│   ├── drc_summary.txt
│   └── lvs_summary.txt
│
├── layout/
│   └── RAM_design.gds
│
├── docs/
│   ├── final_placement.png
│   ├── final_clocks.png
│   ├── final_routing.png
│   ├── final_all.png
│   └── klayout_screenshot.png
│
├── README.md
└── LICENSE
```

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/256x8-RAM-RTL-to-GDSII.git

cd 256x8-RAM-RTL-to-GDSII
```

### 2. Run RTL simulation

Use ModelSim or another compatible Verilog simulator to compile the RTL and testbench.

### 3. Run synthesis and physical design

The physical design flow uses OpenROAD Flow Scripts (ORFS) with the Sky130HD platform.

After setting up the required tools, PDK and ORFS environment, configure the design and execute:

```bash
make DESIGN_CONFIG=designs/sky130hd/ram_design/config.mk
```

Run physical verification:

```bash
make DESIGN_CONFIG=designs/sky130hd/ram_design/config.mk drc

make DESIGN_CONFIG=designs/sky130hd/ram_design/config.mk lvs
```

*The configuration path and source locations may need adjustment according to your ORFS installation.*

## Key Learnings

- RTL coding and synchronous memory behavior.
- Synthesis and standard-cell technology mapping.
- Understanding sequential and combinational area.
- Floorplanning and utilization constraints.
- Standard-cell placement and clock tree synthesis.
- Global and detailed routing.
- Setup and hold timing analysis.
- GDSII generation and layout inspection.
- DRC and LVS physical verification.

## Future Improvements

- Explore SRAM macro integration instead of flip-flop-based memory.
- Compare area and timing across different utilization targets.
- Experiment with different clock constraints.
- Analyze critical paths and optimize RTL.
- Explore power optimization and clock-gating techniques.

## Acknowledgements

- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)
- [OpenROAD Flow Scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk)

---

**Project Focus:** RTL Design | Digital ASIC | Synthesis | Physical Design | STA | DRC | LVS | GDSII
