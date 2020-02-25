Available configured MRI protocols, which can be adjusted on a per-study basis.

# Functional MRI

- [ABCD_MB_EPI_01](https://github.com/FIU-Neuro/FIU-CIS/blob/master/base-protocols/ABCD_MB_EPI_01.pdf): A multiband fMRI protocol based on the ABCD protocol. This protocol emphasizes temporal resolution.
    - MB factor: 6
    - 2.5mm3 voxels
    - 0.8s TR
- [CMRR_MB_ME_EPI_01](https://github.com/FIU-Neuro/FIU-CIS/blob/master/base-protocols/CMRR_MB_ME_EPI_01.pdf): A multiband, multi-echo fMRI protocol using the CMRR MB-EPI sequence (vR016). This protocol is designed to maximize denoising, using both signal decay features (the multiple echoes) and phase-related features (the Mag+Phase reconstruction).
    - MB factor: 3
    - Four echoes
    - 2.4mm3 voxels
    - 1.5s TR
    - Magnitude+Phase reconstruction
        - SENSE1 coil combine turned **on**, as recommended for vR016 when reconstructing phase.
