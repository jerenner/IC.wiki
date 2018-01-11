# tdetsim: "True" detsim

## Summary
tdetsim is a way to simulate the SiPM (and eventually PMT) responses starting from Nexus output (in HDF5).  It performs the following:

- reads in true MC hits produced by Nexus and stored in HDF5 format
- "voxelizes" the true MC hits by dividing space into a 3D grid and filling the cubical elements ("voxels") of that grid with the energy of the hits that lie inside them
- applies diffusion and smearing to each voxel.  Note that this is done on a voxel-by-voxel basis rather than a hit-by-hit basis to allow the user to choose a voxel size and reduce the necessary amount of computation if necessary.
- casts a cone of light on a plane of SiPM sensors for each voxel.  Once diffused and smeared, it is assumed that the voxels are now at the (x,y) locations at which the electrons they represent strike the EL plane, and the z-coordinate corresponds to the time at which they do so.  The light cone is assumed to emanate from a single point at the center of the voxel with an intensity that corresponds to its energy.
- saves the simulated SiPM sensor values with the specified time binning.

A rough outline of the flow of the code:

```python
# read nexus information into a collection of MC hits
mchits = read_nexus(cfg.nexus_file, cfg.Nevts, cfg.Nstart)

# create voxels from the MC hits
voxels = create_voxels(mchits,cfg.vox_size,
                       cgf.detector_range, cfg.center_voxels)

# apply diffusion and smearing
dvoxels = diffuse_and_smear_voxels(voxels, cfg.diff_transv,
                                   cfg.diff_long, cfg.resolution_FWHM)

# write voxels to HDF5 if the option is set
if(cfg.write_voxels):
    write_voxels(dvoxels)

# cast light on SiPM plane
sipm_plane = simulate_tracking_plane(dvoxels, light_func, cfg.zbins_voxels)

# save the SiPM waveforms
write_waveforms(sipm_plane)
```