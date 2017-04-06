###  General detector parameters

| Parameter        | Description                            | Preferred units |
|------------------|----------------------------------------|-----------------|
| E<sub>ROI</sub>  | Region of interest for nuclear recoils | keV |
| NR efficiency    | Efficiency to nuclear recoils after cuts | - |
| B(E<sub>R</sub>) | Background as a function of energy, after any discrimination | DRU |
| R(E<sub>R</sub>) | Energy resolution as a function of energy | keV |
| A<sub>i</sub>    | List of isotopes and their fractional abundances | - |

//Comment: how should we accommodate uncertainty in the parameters? perhaps they should be optional..

#### Per-run parameters

| Parameter        | Description               |
|------------------|---------------------------|
| MT               | Exposure, after fiducialization tonne * years |
| N<sub>obs</sub>  | Number of observed events |
| E<sub>i</sub>    | _optional:_ list of energies of observed events |

//Comment: we might need to abandon the idea of having separate detector and per-run sections, since things like background and threshold tend to also change for each run... 

### Wishlist of Experiments

Xenon1t, LUX, LZ, PANDA-X, CDMSII, SuperCDMS, COGENT, CRESST, PICO, DAMA

//Comment: should we differentiate current/past vs future experiments?