<img width="919" height="311" alt="Screenshot 2026-12-14 at 7 29 02 PM" src="https://github.com/user-attachments/assets/3cc2dcd0-5609-48f5-a0a5-921f484601b8" />
<img width="618" height="607" alt="Screenshot 2026-12-14 at 7 28 32 PM" src="https://github.com/user-attachments/assets/124566c0-5e06-4c71-ae4f-2fc2a5c94d27" />
<img width="658" height="625" alt="Screenshot 2026-12-14 at 7 28 11 PM" src="https://github.com/user-attachments/assets/ab3881d9-e1e2-4f5e-8566-dab0297b6dd5" />

# Tri-Channel Buck-Boost Converter

This is a 3-channel adjustable buck-boost converter that I designed to learn PCB designing and power electronics. The idea was to have three independently adjustable outputs using a single DC input.

I used KiCad for schematic designing and PCB layout, and LTspice for circuit simulation.

## Specifications

- Input voltage: 9–35V DC
- Output voltage target: 2V to VIN + 6V
- Target output current: 5A per channel
- Controller: LT8390EFE
- MOSFETs: BSC096N10LS5
- PCB layers: 4
- PCB size: 157 × 160 mm
- Total components: 86

## Project Files

- KiCad schematic and PCB files
- LTspice simulations
- Bill of Materials (BOM)
- Gerber and drill files
- 3D STEP model
- PCB screenshots

## Current Status

The PCB design and single-channel simulations are complete for now. Some improvements are still needed in power handling, fuse selection, thermal design, output voltage limiting and missing 3D models.

This is a learning project and has not been manufactured or physically tested. The specifications are design targets, and the PCB is not ready for manufacturing.

## License

This project is licensed under the CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0).

Feel free to explore, learn from and modify my design under the terms of the license. This project was created for educational purposes and has not been physically tested or validated for manufacturing.
