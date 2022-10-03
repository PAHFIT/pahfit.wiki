
# November, 2022 Community Workshop TODOs:

- Complete and test PR #233.
- Take a look at the [233 Docs](https://pahfit--233.org.readthedocs.build/en/233/)
- Simple example notebooks! STScI "live" notebook hosting? 
- Add example data sets to data/.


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