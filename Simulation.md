### Run genie simulation

<pre>lar -c prodgenie_nuspill_dunendlartms.fcl
lar -c dunendlartms_g4.fcl genie_nu_spill_gen.root</pre>

The first command generates 10 neutrino spills in the LArTPC. The second command runs Geant4 propagation on the particles from neutrino interactions.