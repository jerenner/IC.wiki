This page contains notes on the preparation of Monte Carlo events to be used in training a DNN for single-electron/e+e- pair classification.

# NEXUS step
The GEANT-based simulation of the events is performed using NEXUS which can be installed from the `nextsw` GitLab repository.  To install this software locally on neutrinos:

- Download the Releases project from GitLab: `
```console
 git clone https://next.ific.uv.es:8888/nextsw/Releases.git`
```

- Execute the `ReleaseManager` script using the neutrinos conf file to set the paths.  For example, to retrieve and build release v1_05_01:
```console
 ./ReleaseManager -c .rman.conf.neutrinos retrieve releases/v1_05_01
```

- If an ssh key has not been set up, you can still get around this by opening the `ReleaseManager` script and setting the variable `GITREP = “https://user@next.ific.uv.es:8888/nextsw/“`Replace `user` with the correct username.  You will have to type the password for every package installed, though the installed packages can be limited by commenting out the lines for example `NEXTSW.append(("irene","scons"))` in the script.
- Note, if there is trouble connecting, it may be because `http://` is used instead of `https://`

## Running NEXUS
Once the NEXT software has been installed, set the necessary environment variables by running the `setup.sh` file in the directory created for the release installed.  Then navigate to the top-level `nexus` directory and compile NEXUS using `scons`.  In the above example, this would be:
```console
cd /path/to/Releases/NEXT_v1_05_01
source setup.sh
cd sources/nexus
scons
```