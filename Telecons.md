# Telecons

## 25 Mar 2019 : March Monthly

Agenda
- Summary of discussions at "Dusting the Universe" meeting
  - from JD, Karl, Karin, Thomas
- PAHFIT 2.0 testing
  - how does it go?
- Other topics?

## 28 Jan 2019 : Start of monthly telecons

Agenda
- Intro
  - funding via JWST PDR ERS!
    - NIRSpec/MIRI IFU simulations - STScI
    - support for Thomas - Toledo
  - AAS: ERS-PI meeting
    - Lee Armus - another ERS
    - working on complimentary(?) python package: CAFE
    - blend between a template fitter and PAHFIT
    - should consider a telecon with this group to coordinate
      - JD to reach out
- PAHFIT 2.0 progress (see [v2.0](https://github.com/PAHFIT/pahfit/wiki/Planning#version-20-python))
  - "straight" translation of IDL PAHFIT
  - with an eye towards the future
  - progress report
    - results can be saved to disk
    - code quality check added
    - [pull requests](https://github.com/PAHFIT/pahfit/pulls?q=is%3Apr+is%3Aclosed)
  - still needed
    - input file format (maybe?)
      - JD demoed a very flexible YML file format
    - documentation
    - continuous integration tests
    - [v2.0 Milestone](https://github.com/PAHFIT/pahfit/milestone/2)
      - this milestone has everything, more than needed for v2.0
      - Karl G. and JD S. to rebalance for v2.0, v2.1, and v2.2 milestones'
- PAHFIT 2.1 and 2.2 progress (see [v2.1](https://github.com/PAHFIT/pahfit/wiki/Planning#version-21) & [v2.2](https://github.com/PAHFIT/pahfit/wiki/Planning#version-22))
  - updates from Thomas/JD and Els/Alexandros
- Other topics
  - push to have v2.0 ready by next telecon

Attendees: Karin S., Cory, Thomas L, Els P., Alexandros, JD S., Karl G., and others

## 30 Jan 2018 : Kickoff

Agenda & notes
- Introductions
  - who are you and why are you interested in pyPAHFit
  - please note if you have dedicated funding/resources for this effort
  - Karl
     - PDR programs: GTO (2 PDRs) & ERS (1 PDR)
     - GTO & ERS funding to contribute to python version
  - Karin/Cory
     - IRS/Spitzer spectroscopy
     - star formation
  - JD/Thomas
     - PAHFIT originator
     - PhD thesis: Adding in AKARI (2.5-5 microns)
  - Els/Alexandros
     - ERS PDR program
     - ERS funding to contribute to python version
     - already working on pyPAHFIT
  - Henrick
     - fitting 3.5 thousand(!) Sptizer spectra
- PAHFit background (JD)
  - motivated by SINGS project
  - Spitzer IRS spectral cubes
  - better method needed than hand picking spline continuum points
  - needed a high quality training set
     - best SINGS spectra
  - constrain the fits as much as possible
  - trained to fit the average spectra of galaxies
  - a number of special case applications
     - required hand tuning for the specific case
     - how to modify the constraints
     - basically, specialized version for each specific case
- What is needed for JWST (all)
  - shorter wavelength (< 5 microns)
  - ices
  - resolution
  - configuration packs for different use cases
     - change constraints/priors
  - shifts in features of up to 0.7 microns seen from ISO
  - more structure in features
  - more new, weak features
  - remove degrees of freedom from fit as much as possible
  - good training sets
     - low res Spitzer
     - high res Spitzer
     - AKARI
     - ISO
  - separate instrument from science model
  - lessons learned from fitting many spectra (Henrick)
     - iterative
     - after first fit, switch off non-detections
     - no Si emission, no ices
     - too many features is band
        - link features through constraining feature ratios
- github repository idea (Karl)
  - based on astropy collaboration techniques
  - agreed this sounds like a good plan
- How to organized effort (all)
  - JD/Thomas
    - PATHFIT 1.1 Spitzer/AKARI on galaxies
    - Spitzer/AKARI training set
    - 1 to 1.5 years
  - Karin/Cory
    - PAHFIT 1.0 testing IDL versus python
    - Spitzer galaxy spectra
    - Spitzer training set (low + high res spectra
  - Henrick
    - low res training set
    - feature lists from many Spitzer spectra
    - ices
    - ISO spectra for galaxies (small sample)
  - Els/Alexandros
    - PAHFIT 2.0 for JWST in 2-3 years (ERS PDR program)
    - SF complexes in M33/M83 with Spitzer
    - ISO training set
  - Karl 
    - setup github repository
    - setup google doc for planning (switched to github wiki)
  
