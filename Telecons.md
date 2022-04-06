# Telecons

## 4 April 2022: All-hands meeting

1. Organization:
   - Keep (bi-weekly) Monday 1-5pm hackathons? 
     - Yes (even weeks)
     - 1st week of month: re-group & discuss
   - Set-up a hackathon week in May/June to finish items required for STScI delivery in June 2022? No
     - In August: need IFU data: ERO + commissioning data + potential ERS data (date TBD in May)
   - Data depository: Box set-up & PAHFIT books repository (Karl)
   - Future: STScI set-up notebooks/binder/…
   - Make issues for items below (Els)
2. Priority list:
   - Finish v2.1
   - #3 (packs), #6 (ISO-PDR), #7 (JWST-sim.data), #9 (doc), #11e (bounding box)
   - #5b (errors: quick fix), #8a,b (fitting), #10 (validation)
   - #8c (fitting cube), #4 (YAML)  
   - #13a, b (extinction curves, screen)
   - #5c (errors: MCMC), #11a-d (priors/constraints)
   - #12 (JWST real data)
   - #13c, d (ext. Model, ext. determination), #14 (stellar models)
   - #15 (PAHFIT UI), #16 (asym prof settings in science packs)
3. Create separate instrument packs & science packs [Thomas, JD]  #183
   - Requires defining intrinsic widths of lines in science pack and “spectral breaks”.
   - What is in a science pack? 
   - What is in an instrument pack? 
   - Instrument packs should allow spectral resolution changing w/ wavelength (possible using additional files, or a resolution model)
     - Also include min/max wavelengths for each instrument (can be by each spectral segment in an instrument too)
   - Pack Generator: Function to combine science and instrument packs to a pack (output: astropy table) to be read by PAHFIT #184
   - Need to convert to Gauss1D,... into … Areagauss1D, areadrude1D, ….[Karl] #181
   - Class-based instrument pack for IRS [JD] #182
4. Science pack format: [JD]
   - YAML with simple syntax -> astropy table #47
5. Errors: [JD issue#149 to find the problem for current model]
   - Current model (scipy does not always/often return matrix)
   - Quick fix: take auto-derivative [JD, Karl]
   - MCMC: see https://github.com/astropy/astropy/pull/10839 
   - FYI (priors & samplers like Dynasty): https://github.com/astropy/astropy-APEs/pull/73 [see#11]
   - Karl is highly uncertain about the uncertainties (!!)
6. ISO extension [Ameek, Bethany, …]
   - Updated science pack file(s) with new lines as needed
   - Create ISO instrument pack file
   - PDR training
     - Update continuum model
     - Update feature model where needed
   - Check ISO-SWS spectra on 2 galaxies to see which changes to model are related to high R and which to switch to PDR
7. JWST extension (simulated data) [Alexandros, Dries, … ]
   - Update science pack file(s) with new lines as needed
   - Create JWST instrument pack file
   - Allow cubes as input (in main repo or separate package?)
8. Fitting
   - Use JointFitter (in astropy): input multiple spec with each their pack, information which parameters need to be the same in all spec. [https://docs.astropy.org/en/latest/modeling/jointfitter.html]
     - Use ‘SpectrumCollect’: each spectrum does not have the same instrument (object from SpecUtils)
     - Use AKARI + Spitzer as a test run …. [Thomas provides data]
   - Update fitting procedure [e.g. first fit NIR segments individually, second fit all with fixed line/feature parameters for NIR segment]
   - Enhance speed of fitting cubes [See #11e]
   - Optimize fitting: multi-processors
9. Documentation [all]
   - Update
   - Make jupyter notebooks
   - Documentation needed for each science pack! (what it is for, what it is trained on, …)
10. Validation:
    - Compare all parameters between different versions of PAHFIT for a test spectrum
11. Towards smarter priors/constraints:
    - Include in the likelihood model?
    - Wait for Karl’s APE to bring this into astropy? https://github.com/astropy/astropy-APEs/pull/73 
    - “Helper” functions for non-trivial constraints. 
    - Introduce joint priors? 
    - Astropy modeling includes bounding boxes     (https://docs.astropy.org/en/stable/modeling/models.html#bounding-boxes) <- look into this
12. JWST extension (JWST data) [all]
    - Train PAHFIT on different type of sources to optimize science packs
    - Training samples: ← put in separate repository
      - ERS Orion
      - ERS Lee Armus
      - ERS Wolf-Rayet star(s)
    - Documentation needed for each science pack! [see #9c]
13. Extinction
    - Include different extinction curves [Thomas, JD] - in science pack
    - Add screen
    - Expand extinction models 
    - Use different attenuation models for different set of features
    - Implement extinction determination methods
14. Expand stellar model
    - Stellar population synthesis models (facilitate the use of pre-computed tabulated model)
    - Provide N templates for single stars and for stellar population ← do we want this
15. PAHFIT “UI”:
    - Jupyter Notebooks! [see #9]
    - Live updating zoomable plot showing the fitting process. 
    - Post-run “compound” plotting conveniences,  
    - Potentially a small in-notebook widget interface for enabling/disabling components.  Maybe this widget can be used for the live updating plot too.
16. Asymmetric profiles: constraints for science packs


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
  
