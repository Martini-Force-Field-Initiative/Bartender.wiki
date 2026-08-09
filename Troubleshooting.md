If your Bartender run crashes, please check the following

## Simple checks

1. Check the correctness of both the geometry file and the input. Some programs produce versions of PDBs or even XYZs that don't actually follow the correct format for those files. That might cause problems in Bartender runs.

1. Is the charge of the molecule correct? By default, Bartender assumes neutrality. If your system is charged, you need to specify the total charge with the options '-c'

1. In Bartender, all the flags/options need to be given _before_ the geometry and input. Flags given after the geometry/input will be ignored.
Unfortunately, this will often _not_ cause a crash but just silently run something different from what the user wanted.


## Complex checks

Bartender uses the [xtb program](https://github.com/grimme-lab/xtb) to run a QM-MD simulation. The resulting trajectory is analyzed to obtain bonded parameters. 

### Immediate crashes 

If Bartender crashes straight away after invoked, it means that the simulation did not run. If the input files and flags are correct, a likely cause is an issues with the xtb run. Check the gochem.out file, which contains the xtb output of that run. Very often, the xtb output will tell you what went wrong and even propose workarounds. The charge of the molecule could be wrong, there could be an issue with OpenMP shell variables, etc.

* A likely cause is a problem with the xtb installation, possibly involving shell variables such as PATH.
In that case, gochem.out will likely be empty. Check your xtb installation by issuing the following command:

```
xtb -h
```

Which should produce the xtb help output. If it does not, there is an issue with the installation.

* If xtb crashes mid-run, there might be something wrong with the initial geometry/charge, or the system might be too large/complex. The file xtb.trj can be renamed to xtb.xyz and analyzed with any suitable program like PyMOL or VMD. 

### Delayed crashes

If Bartender takes a long time to crash, the simulation might have been completed (check gochem.out to see if this was the case) and the analysis might have somehow failed. Check that the input file is correct and look at the xtb.trj.

It might also happen that the simulation crashed half way for some reason. Check the gochem.out file.

If none of the previous solve the issue, there might be a bug in the program, so please fill an issue or contact the developer.