
## Name
  - JD expressed interest in having a different name for repository
  - instead of 'pypahfit' it could be 'pahfit'
  - or we could name it something different
    - possible words in name: ism, gas, dust, pahs, ices, mid-infrared, near-infrared, absorption, emission
  - please list possibilities here
    - pahfit
      - heritage clear
      - some possible confusion between python and IDL versions?
    - ismfit: 
      - emphasizes that the code fits dust (PAHs, silicates, & ices) and gas (ionized, atomic, & molecular) features
      - does not emphasize that the fitting in for the near- & mid-IR
    - ???

## Features
  - Science model
    - Dust features: PAHs, Silicates, Ices
    - Gas Features: Ionized, Atomic, Molecular (H_2)  
    - includes intrinsic widths/profiles
  - Instrument model
    - spectral resolutions/profiles
       - allow for variations with wavelength
  - Fitting
    - use different fitters
      - chisqr minimum optimizers
      - MCMC optimizers (emcee)
      - grid search?
    - constraint packs
      - vary with data and source type
      - at least: min/max for feature properties including ratios between features
      - ideal: full prior specifications for more complicated than min/max flat constraints

## version 1.0
  - Spitzer
  - straight translation of IDL version to python
  - update pyISMFit to use astropy.modeling framework
  - Karl
  - timeframe: Apr/May 2018

## version 1.1
  - Spitzer+AKARI
  - ices
  - Thomas/JD
  - timeframe: Summer 2019(?)

## version 1.2
  - ISO
  - Els/Alexandros?
  - timeframe: ??

## version 2.0
  - JWST
  - Karl/Els/Alexandros/...
  - timeframe: end of 2019 (modulo launch slips)

## Training sets
  - it would be good to have publicly available sets of data
  - use them as part of jypter notebooks, tutorials, automated testing, etc.
  - Spitzer
    - Galaxies: JD/Henrick?
    - MW objects: ??
  - Spitzer+AKARI
    - Thomas: ??
  - ISO
    - MW objects: Els?
    - Galaxies: Henrick?
  - JWST
    - ERS PDR program: Karl/Els/Alexandros/...




