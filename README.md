<img width="1854" height="933" alt="floorplan" src="https://github.com/user-attachments/assets/0ffb82f7-21e4-41d5-8d3e-30dba4e188ed" />
# Mini-SoC: RTL-to-GDSII Implementation Using OpenLane 2

## Project Overview

This project focuses on the implementation of a Mini System-on-Chip (Mini-SoC) design through the complete RTL-to-GDSII physical design flow using **OpenLane 2** and the **SkyWater SKY130A Process Design Kit (PDK)**.

The primary objective was to explore the digital ASIC implementation process, starting from RTL design and synthesis and progressing through physical design stages to generate a final GDSII layout.

The project provided practical exposure to the interaction between RTL-level hardware descriptions, logic synthesis, standard-cell mapping, physical implementation, and layout generation.

## Tools and Technologies

- **HDL:** Verilog
- **RTL-to-GDSII Flow:** OpenLane 2
- **Synthesis:** Yosys
- **Physical Design:** OpenROAD
- **Layout and Physical Verification:** Magic, Netgen
- **Technology:** SkyWater SKY130A
- **Standard Cell Library:** sky130_fd_sc_hd
- **Operating Environment:** Ubuntu Linux (VirtualBox)

## Implementation Flow

The design was processed through the following stages:

1. **RTL Design:** Developed and organized the Verilog hardware description of the Mini-SoC.
2. **Logic Synthesis:** Used Yosys to elaborate the RTL, perform logic optimization, and map the design to the target standard-cell library.
3. **Floorplanning:** Defined the core area, utilization targets, and initial physical design constraints.
4. **Placement:** Arranged the synthesized standard cells within the designated core area.
5. **Clock Tree Synthesis (CTS):** Implemented the clock distribution network to manage clock delivery across the design.
6. **Routing:** Performed global and detailed routing to establish physical interconnections between standard cells.
7. **Physical Verification:** Used the available verification tools to inspect the generated layout and connectivity.
8. **GDSII Generation:** Generated the final layout database for the Mini-SoC.

## Key Learning Outcomes

- Gained practical understanding of the complete RTL-to-GDSII implementation workflow.
- Explored RTL elaboration, synthesis, and standard-cell technology mapping.
- Developed familiarity with floorplanning, placement, clock tree synthesis, and routing.
- Worked with the SKY130A PDK and its standard-cell library.
- Understood the relationship between RTL descriptions and their corresponding physical layouts.
- Gained hands-on experience with open-source ASIC implementation tools.

## Final Output

The implementation flow successfully generated the final GDSII layout:

`mini_soc.gds`

This project demonstrates a practical exploration of the open-source digital ASIC implementation ecosystem and the process of translating a hardware description into a physical chip layout.

## Acknowledgements

This project was developed as part of my continued learning in Digital VLSI Design, ASIC Design, and Physical Design, using the open-source OpenLane and SKY130A ecosystem.
