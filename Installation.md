Currently dunendlar is a ups product that depends on dunecore. Several releases are installed in cvmfs and can be used directly. One can also build a local release in the same way as for other larsoft products.

### Use an installed release

Log into a dunegpvm machine, e.g.
<pre>ssh dunegpvm10.fnal.gov</pre>

Setup environment variables:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh</pre>

List available dunendlar products:
<pre>ups list -aK+ dunendlar</pre>

Setup a tagged release:
<pre>setup dunendlar v01_01_00 -q e20:prof</pre>

Now you can run lar commands to simulate neutrino interactions. 

The following instructions are for building a local release in case you want to modify or add new things. 

### First time installation

Log into a dunegpvm machine, e.g.
<pre>ssh dunegpvm10.fnal.gov</pre>

Setup environment variables:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh</pre>

List available dunendlar products:
<pre>ups list -aK+ dunendlar</pre>

Setup a tagged release:
<pre>setup dunendlar v01_01_00 -q e20:prof</pre>

Go to your directory in /dune/app and create a new directory
<pre>cd /dune/app/users/your_user_name
mkdir larsoft_nd
cd larsoft_nd
</pre>

Setup a new local release:
<pre>mrb newDev
source localProducts_larsoft_v09_58_01_e20_prof/setup
cd srcs
git clone git@github.com:DUNE/dunendlar.git
mrb uc
cd $MRB_BUILDDIR
mrbsetenv
mrb i --generator ninja
mrbslp
</pre>

The last command sets up the local products. Now make sure your environment variable GDK2NUFLUXXML points to a xml file LBNFFlux.xml. If you want to use the GENIE generator for 2x2, please change line 25 to GNuMIFlux.xml in srcs/dunendlar/ups/product_deps and then redo mrbsetenv and mrbslp. This links the dk2nu package to the MINERvA hall instead of the DUNE ND hall.
<pre>echo $GDK2NUFLUXXML</pre>

Also check the ups product dunendlar is setup:
<pre>ups active | grep dunendlar</pre>

### Following development
The next time you log into a dunegpvm machine, you only need to do the following:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
cd to your local release
source localProducts_larsoft_v09_58_01_e20_prof/setup
mrbslp
</pre>

Check the ups product dunendlar is setup:
<pre>ups active | grep dunendlar</pre>

### Other tips

You need to run `mrbsetenv` once before you build the code. You need to run `mrbslp` once after you build the code. 