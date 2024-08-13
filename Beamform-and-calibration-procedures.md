# New approach (as of 240813)

There are a few components to the updates:

### Split the [board] and [common] sections of the fpga_configs
'zcu216_100g_config2_log.py' has both a lower case '-c' option and an upper case '-C' option. The lower case '-c <config>' can take a full config file, identical to the original version. However, it can also take an abbreviated '-c <board_config>', where <board_config> contains only the [board] section of the full config. The [common] section should be specified by the upper case '-C <common_config>'. This change is introduced to improve the maintenance of the config files. Changing one <common_config> is enough.

### Saves only the instrumental calibration information per FPGA
The 'save_eigenmode.py' now saves the bandpass equalization and the instrumental delay correction into a single array (.npy file) in the .check output folder.

Note that 'save_eigenmode.py' now takes the geometric delay into account. Therefore the calibration data (16-bit data) does not have to be taken at transit time. Any time when the Sun is above the local horizon can be used.

The .npy files have been renamed and copied to burstt9:~/rfsoc/python_zcu216/BFM/eigen_240719/
```
(rfsoc) [ubuntu@burstt9 python_zcu216]$ ls BFM/eigen_240719/
FUS_row01.fpga223.fpga0.20240719142121.bin.eigen.h5.antCal.npy  FUS_row09.fpga107.fpga0.20240719142915.bin.eigen.h5.antCal.npy
FUS_row02.fpga224.fpga1.20240719142121.bin.eigen.h5.antCal.npy  FUS_row10.fpga105.fpga1.20240719142915.bin.eigen.h5.antCal.npy
FUS_row03.fpga222.fpga2.20240719142121.bin.eigen.h5.antCal.npy  FUS_row11.fpga110.fpga2.20240719142915.bin.eigen.h5.antCal.npy
FUS_row04.fpga229.fpga3.20240719142121.bin.eigen.h5.antCal.npy  FUS_row12.fpga248.fpga3.20240719142915.bin.eigen.h5.antCal.npy
FUS_row05.fpga252.fpga0.20240719142454.bin.eigen.h5.antCal.npy  FUS_row13.fpga111.fpga0.20240719143215.bin.eigen.h5.antCal.npy
FUS_row06.fpga250.fpga1.20240719142454.bin.eigen.h5.antCal.npy  FUS_row14.fpga108.fpga1.20240719143215.bin.eigen.h5.antCal.npy
FUS_row07.fpga244.fpga2.20240719142454.bin.eigen.h5.antCal.npy  FUS_row15.fpga109.fpga2.20240719143215.bin.eigen.h5.antCal.npy
FUS_row08.fpga247.fpga3.20240719142454.bin.eigen.h5.antCal.npy  FUS_row16.fpga104.fpga3.20240719143215.bin.eigen.h5.antCal.npy
```

### The 1st beamform is calculated on the fly
There is a new script 'zcu216_writeBFM_log.py'. It takes '-b <BFM_ID>', where <BFM_ID> is now the subfolder name that contains the .npy file (i.e. eigen_240719 shown above). It also '--beam0' and '--flag' similar to the 'eigen2bfm.py'. It additionally takes a '--theta_off' option to shift the beams on top of the 'beam0' setting. The result is written to FPGA directly.

### New reload_fpga.py
Combining the new 'zcu216_100g_config2_log.py' and 'zcu216_writeBFM_log.py', this new script 'reload_fpga.py' can be used on an arbitrary number of boards specified on the command line. Please check the usage for an explanation. (or wait till this part is fleshed up later)

### New second_cal64.py
Given a set of baseband data from bf64 (i.e. ring?.YYYYmmsddHHMMSS.bin), this script derives the delay correction needed for each FPGA. The main result (the delay correction) is shown in the terminal. However, several diagnostic plots are also generated and saved in 'cal_YYYYmmddHHMMSS.check/'. 

Note that the geometric delay is also taken into account (similar to the save_eigenmode.py mentioned above). Therefore calibration (baseband) data can be taken any time the Sun is above the local horizon, not limited to the transit time.

# Earlier approach
still works. (to be added later)