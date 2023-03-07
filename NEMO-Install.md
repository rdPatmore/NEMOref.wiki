This page outlines the basic NEMO install for version 4.0.4. This is broadly based on that of [Chris Bull's](http://christopherbull.com.au/nemo4/nemo4-arc2-02/). **Skip this step if NEMO is already installed**

Before proceeding clone this repository to the location where NEMO will be run from.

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
cd NEMO/arch/
ln -s arch-X86_ARCHER2-Cray.fcm 
</pre>