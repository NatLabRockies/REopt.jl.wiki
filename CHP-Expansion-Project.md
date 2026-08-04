### CHP Expansion Project
Multiple PRs are in progress and ready to review to significantly expand the capabilities of the CHP module in REopt:
- https://github.com/orgs/NatLabRockies/projects/187

### Branch: multiple-chps
**Status:** Ready for Review  
**Brief Summary:** Add the ability to include multiple CHPs in a single evaluation, using the same approach as the current multiple-PVs framework for which a list of dictionaries is provided to define each CHP inputs. This enables the ability to model different technologies represented by the CHP module, especially with the additional modeling features that are developed in the branches described below.

### Branch: chp-prodfactor
**Status:** Ready for Review  
**Brief Summary:** Add an input for CHP production_factor_series to be able to use CHP to model technologies such as hydropower, geothermal (maybe not needed), and nuclear (maybe not needed) which have a timeseries limiting maximum production relative to the capacity rating.

### Branch: offgrid-chp
**Status:** Ready for Review  
**Brief Summary:** Add CHP technology to off-grid analysis, including a unique aspect of operational reserve where it can either require reserve if >0 or provide reserve if 0. The idea of CHP requiring reserve even though it is dispatchable is to account for ramp limitations of technologies such as nuclear which may need faster ramping generation or storage if the load profile actually fluctuates more rapibly than is modeled with the load profile input.

### Branch: chp-independent-thermal
**Status:** Ready for Review  
**Brief Summary:** Add an option for modeling CHP where it can produce thermal energy independent of electric energy. The purpose is to be able to use CHP to model technologies like nuclear and geothermal which can separately and independently produce thermal directly for heating or convert the thermal heat to electricity. This can currently be accomplished by modeling Boiler with SteamTurbine, but adding this ability to CHP allows leveraging all the other existing and new (see other branches) modeling capabilities of CHP, whereas additional development would be needed for Boiler and SteamTurbine.

### Branch: ramp-chp
**Status:** Ready for Review  
**Brief Summary:** Add optional ramp rate limitation to CHP, so that it can only increase or decrease electric production by a limited amount in consecutive time steps.

### Branch: avoid-chp-binaries
**Status:** Ready for Review  
**Brief Summary:** Model efficiency/speed improvement to avoid CHP timeseries binary decision variables if they are not needed; an example scenario is if efficiency is not a function of loading and minimum turndown fraction is 0.

### Branch: boiler-steamturbine
**Status:** Ready for Review  
**Brief Summary:** Fix an issue with Boiler plus SteamTurbine results which came up when running a test to evaluate a technology like nuclear or geothermal where the Boiler represents the heat source/reactor (steam generation) and the SteamTurbine represents the heat-to-electric conversion device which could be a steam turbine, organic rankine cycle (ORC), reversible heat pump, etc.