# Detsim (in IC)

## Plan
The diagram below roughly describes the currently proposed scheme of detsim:

[![](https://github.com/jerenner/IC/blob/tdetsim/invisible_cities/detsim/wiki/detsim_diagram.png)](https://raw.githubusercontent.com/jerenner/IC/tdetsim/invisible_cities/detsim/wiki/detsim_diagram.png)

## Status (branch [tdetsim](https://github.com/jerenner/IC/tree/tdetsim))
tdetsim is a way to simulate the SiPM (and eventually PMT) responses starting from Nexus output (in HDF5).  It performs the following:

- reads in true MC hits produced by Nexus and stored in HDF5 format
- applies diffusion and smearing to each hit.
- "voxelizes" the true MC hits by dividing space into a 3D grid and filling the cubical elements ("voxels") of that grid with the energy of the hits that lie inside them. (Note: we may want to translate the voxels to a coordinate system with minimum (0,0,0) and integer values for (x,y,z), which has not yet been done)
- casts a cone of light on a plane of SiPM sensors for each voxel.  Once diffused and smeared, it is assumed that the voxels are now at the (x,y) locations at which the electrons they represent strike the EL plane, and the z-coordinate corresponds to the time at which they do so.  The light cone is assumed to emanate from a single point at the center of the voxel with an intensity that corresponds to its energy.  Currently, analytical functions are used to describe the light cones, but eventually a more sophisticated 
- saves the simulated SiPM sensor values.  This is currently done as roughly-constructed PMaps, though the longer-term plan is to output information that can be read in directly by ISIDORA.

## Current issues

- the writer for the true voxels is currently being defined in tdetsim_functions.py rather than some MC file in the IO folder: this can be moved later if necessary