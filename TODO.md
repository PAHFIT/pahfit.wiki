
# November, 2022 Community Workshop TODOs:

- Complete and test PR #233.
- Take a look at the [233 Docs](https://pahfit--233.org.readthedocs.build/en/233/)
- Simple example notebooks! STScI "live" notebook hosting? 
- Add example data sets to data/.

## Plan
### Data selection
ISO if it works fine

If both ISO and NIRspec require substantial extra work, prefer putting the extra work into
NIRspec

### Things to mention in for ~5 minute introduction

Fully customizable feature list, not only PAHs.

Simultaneous fitting of everything.

What are science packs and instrument packs? A way of supporting certain physics and certain instruments.

Science pack: 
- *what physical features* do we fit, and what parameters to these have
- Lines and features you are expected to see in a class of objects: galaxies / pdrs / ...
- Initial value and bounds for all parameters of these features
- Fixed or fitted: central wavelength, FWHM tweaks for broad features

Instrument pack:
- Support different spectroscopic instruments with one science pack. Can be used in
combination with any of the science packs (some subtleties there with the number of observable lines).
- Wavelength range of instrument determines which features to select from the science pack.
- Decides the FWHM for unresolved features (a.k.a lines)

Output
- Parameters
- Some utilities for extracting components e.g. PAHs only.

### Draft notebook
[example_with_explanation.ipynb.zip](https://github.com/PAHFIT/pahfit/files/9701064/example_with_explanation.ipynb.zip)

# Older notes

* Input Model Pack format:
    * Human readable/editable
    * How much expressiveness and adaptability to plan for?  At least as much as we (development group) need for our science needs (and packs)
* Generic Model framework:
    * astropy.modeling.  Range of specific modelers?
    * MCMC-style shim for same modeling framework?  Additional complexity of model input needed.
* Attenuation model:
    * Better specify range of Ice, CO, CO2 bands, and ties between.
    * Capture variability in shape (and band ratio?) between Silicate bands.  Compare Karl's latest pair-method extinction curve. 
    * QuestFit-style fitting for deep silicate absorption: ability to fix or _substantially_ fix PAH band ratios.
    * Explore modeling flexibility for **partial** attenuation application (e.g. PAH/line emission not attenuated, continuum attenuated).
* 