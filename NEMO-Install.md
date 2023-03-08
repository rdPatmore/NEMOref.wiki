This page outlines the basic NEMO install for version 4.0.4. This is broadly based on a [guide](http://christopherbull.com.au/nemo4/nemo4-arc2-02/) written by Chris Bull. **Skip this step if NEMO is already installed**

Before proceeding, clone this repository to the location where NEMO will be run from.

1. Download NEMO. 

<pre>svn -r 15194 co https://forge.ipsl.jussieu.fr/nemo/svn/NEMO/branches/UKMO/NEMO_4.0.4_momentum_trends NEMO</pre>

This is a version that enables computation of NEMO momentum budgets directly from diagnostics.

2. Load relevant files for compilation.
<pre>
module restore
module load cray-hdf5-parallel 
module load cray-netcdf-hdf5parallel 
module load xpmem 
module load perftools-base
</pre>

3. Link arch file.
<pre>
ln -s NEMOref/arch/arch-X86_ARCHER2-Cray.fcm NEMO/arch/arch-X86_ARCHER2-Cray.fcm
</pre>

4. Find NEMO/ext/FCM/lib/Fcm/Config.pm and ad -J flag as below.
<pre>
FC_MODSEARCH => '-J',                # FC flag, specify "module" path
</pre>

5. Copy case from NEMOref.
<pre>
cp -r NEMOref/cfgs/SOCHIC_ICE_48 NEMO/cfgs
</pre>
