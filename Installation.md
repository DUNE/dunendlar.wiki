Currently dunendlar is a ups product that depends on larsoft. It can be installed in the same way as for other larsoft products.

### First time installation

Log into a dunegpvm machine, e.g.
<pre>ssh dunegpvm10.fnal.gov</pre>

Setup environment variables:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh</pre>

Setup larsoft:
<pre>setup larsoft v09_53_02 -q e20:prof</pre>

Go to your directory in /dune/app and create a new directory
<pre>cd /dune/app/users/your_user_name
mkdir larsoft_nd
cd larsoft_nd
</pre>

Setup a new local release:
<pre>mrb newDev
source localProducts_larsoft_v09_53_02_e20_prof/setup
cd srcs
git clone git@github.com:DUNE/dunendlar.git
mrb uc
cd $MRB_BUILDDIR
mrbsetenv
mrb i --generator ninja
mrbslp
</pre>

The last command sets up the local products. Now make sure your environment variable GDK2NUFLUXXML points to a xml file LBNFFlux.xml.
<pre>echo $GDK2NUFLUXXML</pre>

Also check the ups product dunendlar is setup:
<pre>ups active | grep dunendlar</pre>

### Following development
The next time you log into a dunegpvm machine, you only need to do the following:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
cd to your local release
source localProducts_larsoft_v09_53_02_e20_prof/setup
mrbslp
</pre>