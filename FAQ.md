To reduce repetitive inquiries, thereby decreasing the time burden on the developers, I put this FAQ page here. I will slowly add all the common issues on this page. 

To all users, please check the FAQ before opening an issue/discussion. If a question/issue is answered here, I will close your inquiries and will not answer them. If you go through the FAQ, the closed issues, and discussions, but still cannot find an answer, feel free to open an issue/discussion on GitHub. Note that I'll not reply to any email enquiries starting 1st March 2025. 

## 1. Python environment

We ask users to check their Python environment to align with https://github.com/dongqi-DQ/WRF4PALM/blob/v1.1.2/wrf4palm_env.yml. Users may create a WRF4PALM Python environment using this yml file (refer to conda's documentation). The Xarray compatibility issue should be fixed in [Issue #44](https://github.com/dongqi-DQ/WRF4PALM/issues/44).

## 2. RAM issue

It is common that Python uses too much RAM when interpolating WRF onto the very fine PALM grid. Please check that you did not overload your RAM. To work around this issue, you can either try domain nesting by having a coarser parent PALM domain, or only process one timestamp of WRF at a time and then combine the dynamic drivers.

## 3. Geography projection

Please make sure that you are using your local geography projection for PALM, not the New Zealand projection `palm_proj = "EPSG:2193",`

## 4. Surface NaN solver or the "underground" issue

If your routine crashed at `Resolving surface NaNs...`, it is likely that your PALM domain is too shallow at its lateral boundaries, such that the PALM domain is under WRF's topography. WRF is terrain-following, while PALM is not. This means if in WRF the terrain height is, for example, 1000 m, PALM must have a domain height more than this such that [the surface NaN solver](https://github.com/dongqi-DQ/WRF4PALM/blob/v1.1.2/Surface_NaN_Solver.pdf) can find a value to fill the "underground" NaNs. If most parts of your PALM domain have high topography, use `z_origin` to lift the PALM domain and avoid artificial filling. For example, `z_origin = 250.0` will lift the PALM domain to 250.0 m level. 

## 5. PALM reports an error

Check if this is because of your PALM configuration. If this is related to PALM itself, please go to PALM's ticket system. If this is related to the dynamic driver, please check carefully that you have the correct NetCDF library configuration. 

## 6. How to open an issue?

Please provide your WRF4PALM namelist and a small portion of WRF files (3 timestamps of WRF) so we can do testing and make the diagnosis. If no input files are provided, the issue will be closed and not answered.

