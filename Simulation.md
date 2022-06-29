# Run genie and Geant4 simulation

<pre>lar -c prodgenie_nuspill_dunendlartms.fcl
lar -c dunendlartms_g4.fcl genie_nu_spill_gen.root</pre>

The first command generates 10 neutrino spills in the LArTPC. The second command runs Geant4 propagation on the particles from neutrino interactions.

The Geant4 simulation output is saved in the format of [sim::SimEnergyDeposit](https://github.com/LArSoft/lardataobj/blob/develop/lardataobj/Simulation/SimEnergyDeposit.h).

# GENIE simulation

## Flux
LBNF beam simulation is documented in this [wiki](https://cdcvs.fnal.gov/redmine/projects/lbne-beamsim/wiki) page.

The location and names of the flux files are specified in [genie_dunend.fcl](../blob/main/dunendlar/Generator/genie_dunend.fcl).