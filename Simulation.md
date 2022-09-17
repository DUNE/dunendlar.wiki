# Run genie and Geant4 simulation

## Simulate neutrino spills

<pre>lar -c prodgenie_nuspill_dunendlartms.fcl
lar -c dunendlartms_g4.fcl genie_nu_spill_gen.root</pre>

The first command generates 10 neutrino spills in the LArTPC. The second command runs Geant4 propagation on the particles from neutrino interactions.

The Geant4 simulation output is saved in the format of [sim::SimEnergyDeposit](https://github.com/LArSoft/lardataobj/blob/develop/lardataobj/Simulation/SimEnergyDeposit.h).

Here is an example analyzer module to save the Genie and Geant4 information into a TTree: [SimDump_module.cc](https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Analysis/SimDump_module.cc).
<pre>lar -c runsimdump.fcl genie_nu_spill_gen_g4.root</pre>

## Simulate single neutrino interactions

<pre>lar -c prodgenie_nu_dunendlartms.fcl
lar -c dunendlartms_g4.fcl genie_nu_gen.root</pre>

The above commands are all you need to simulate neutrino events in the ND LArTPC. If you are interested in the details in simulation, read on. 

# GENIE simulation

LBNF beam simulation is documented in this wiki [page](https://cdcvs.fnal.gov/redmine/projects/lbne-beamsim/wiki) page.

The location and names of the flux files are specified in [genie_dunend.fcl](../blob/develop/dunendlar/Generator/genie_dunend.fcl).

Currently we use the `dk2nu` flux. Those files are located in `/cvmfs/dune.osgstorage.org/pnfs/fnal.gov/usr/dune/persistent/stash/Flux/g4lbne/v3r5p4/QGSP_BERT/OptimizedEngineeredNov2017/`. The ntuple branches are described on this [page](https://cdcvs.fnal.gov/redmine/projects/lbne-beamsim/wiki/Dk2nu_ntuples).

One important configuration file is [LBNFFlux.xml](../blob/develop/dunendlar/Generator/LBNFFlux.xml). This file is specified by the environment variable `GDK2NUFLUXXML`, which is automatically setup when you setup dunendlar (through `mrbslp`). There are important configurations in this file:
***
This sets the length unit to be meter in the xml file.
```xml
    <units> m </units>
```
***
This specifies the beam direction is -0.101 rad going downward.
```xml
    <beamdir type="series">
       <rotation axis="x" units="rad"> -0.101 </rotation>
    </beamdir>
```
***
This specifies the transformation between the detector (gdml) coordinate system and the flux coordinate system. The assumption is that the beam will go through the center of LArTPC. `( 0.0, -0.05, 6.66 )` is the center of the LArTPC in the detector coordinate system. `562.1179` is the distance between the beam target and the LArTPC. 
```xml
    <beampos> ( 0.0, -0.05, 6.66 ) = ( 0, 0, 562.1179 ) </beampos>
```
***
This specifies a beam window where the neutrinos from the flux file will be placed initially. Currently this is a 10x6 m^2 rectangle in front of the muon tagger (z = 2 m).
```xml
    <window>
      <point coord="det"> 5, -3, 2 </point>
      <point coord="det"> -5,  -3, 2 </point>
      <point coord="det">  5, 3, 2 </point>
    </window>
```

A fiducial volume for neutrino interactions is specified in [genie_dunend.fcl](../blob/develop/dunendlar/Generator/genie_dunend.fcl). The unit is cm. This defines a box that surrounds the ArgonCube.
```
dunendlartms_genie_nu.FiducialCut:             "box:-500,-300,200,500,300,1000"
```

# Geometry
Blue: muon tagger; Red: LArTPC; Magenta: TMS. 

<img src="https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Geometry/images/dunend.png"><br>
<img src="https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Geometry/images/xz.png" width = 400>
<img src="https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Geometry/images/yx.png" width = 400>
<img src="https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Geometry/images/yz.png" width = 400>

# Event display
One simulated neutrino spill:
<img src="https://github.com/DUNE/dunendlar/blob/develop/dunendlar/Generator/images/nuspill.png">