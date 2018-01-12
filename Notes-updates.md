## Problems to Address (notes from meeting on 11/01/17)
**12/01/17**

The four major directions discussed at the meeting yesterday:
1. "Detsim"
- development of a fast "detsim"
- reads Nexus HDF5 output and simulates physics of diffusion, energy smearing, voxelization, and light response of EL plane and PMT plane
- **outputs sensor responses as PMaps**; optionally outputs voxels and SiPM responses in format suitable for DNN training

2. Data/MC agreement
- use 208Tl MC and data
- after some discussion today, will probably involve comparing **voxels** generated from the fast simulation step

3. "Ultimate" simulation for NEXT 2.0
- "ideal" case calculation of signal vs. background rejection
- employ diffusion corresponding to optimal case (Xe+He?)
- assume background for a large radiopure detector with SiPMs only

4. Pitch and EL parameters
- perform fast MC + DNN analysis for varying parameters
- consider SiPM pitch, EL gap width