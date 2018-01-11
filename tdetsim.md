# tdetsim: "True" detsim

## Summary
tdetsim is a way to simulate the SiPM (and eventually PMT) responses starting from Nexus output (in HDF5).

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