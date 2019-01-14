This page contains notes on the preparation of Monte Carlo events to be used in training a DNN for single-electron/e+e- pair classification.

# Nexus step
The GEANT-based simulation of the events is performed using NEXUS which can be installed from the `nextsw` GitLab repository.  

### Installing Nexus
To install this software locally on neutrinos:

- Download the Releases project from GitLab:
```console
 git clone https://next.ific.uv.es:8888/nextsw/Releases.git`
```

- Execute the `ReleaseManager` script using the neutrinos conf file to set the paths.  For example, to retrieve and build release v1_05_01:
```console
 ./ReleaseManager -c .rman.conf.neutrinos retrieve releases/v1_05_01
```

- If an ssh key has not been set up, you can still get around this by opening the `ReleaseManager` script and setting the variable `GITREP = “https://user@next.ific.uv.es:8888/nextsw/“`Replace `user` with the correct username.  You will have to type the password for every package installed, though the installed packages can be limited by commenting out the lines for example `NEXTSW.append(("irene","scons"))` in the script.
- Note, if there is trouble connecting, it may be because `http://` is used instead of `https://`

### Running NEXUS
Once the NEXT software has been installed, set the necessary environment variables by running the `setup.sh` file in the directory created for the release installed.  Note that before doing this, it may be a good idea to connect to `neutrinos7` with `ssh -X user@neutrinos7` (long analysis and simulation jobs should not be run on `neutrinos1`).  Then navigate to the top-level `nexus` directory.  In the above example, this would be:
```console
cd /path/to/Releases/NEXT_v1_05_01
source setup.sh
cd sources/nexus
```

To quickly generate e+e- events without the 511 keV gammas from positron annihilation (possibly adding additional unwanted tracks), the Geant physics list can be modified.  Place the following files in the `source/physics_lists/` subdirectory of the top-level nexus directory:

[G4EmStandardPhysics_option4_mod.hh](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/source/physics_lists/G4EmStandardPhysics_option4_mod.hh)<br>
[G4EmStandardPhysics_option4_mod.cc](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/source/physics_lists/G4EmStandardPhysics_option4_mod.cc)

Then compile nexus:
```console
scons
```
Nexus should already have been compiled when the `ReleaseManager` script was run, so only the `G4EmStandardPhysics_option4_mod` class should need compiling, followed by relinking of the executable.  If everything worked, the output should look something like:
```console
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
Compiling source/physics_lists/G4EmStandardPhysics_option4_mod.cc
Linking nexus
scons: done building targets
```

Now create a `macros/dnn/` subdirectory of the top-level nexus directory and place the following files there:

[MagBox_Xe_SE.init.mac](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/macros/dnn/MagBox_Xe_SE.init.mac)<br>
[MagBox_Xe_SE.config.mac](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/macros/dnn/MagBox_Xe_SE.config.mac)<br>
[MagBox_Xe_EPEM.init.mac](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/macros/dnn/MagBox_Xe_EPEM.init.mac)<br>
[MagBox_Xe_EPEM.config.mac](https://github.com/jerenner/ICARONB/blob/master/icaro/analysis/csth/topology/nexus/macros/dnn/MagBox_Xe_EPEM.config.mac)

In the `.config.mac` files, change the `/nexus/persistency/outputFile` field to the location at which the files should be output.  Finally nexus can be run.  For example, to run 10k events of single-electrons:
```console
./nexus -n 10000 macros/dnn/MagBox_Xe_SE.init.mac
```

The resulting `.next.h5` files contain the relevant Geant MC information from which the voxelized tracks will be constructed.