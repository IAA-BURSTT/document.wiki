
realtime pipeline 

* sampling rate: 400 MHz clock x 4 = 1.6 Gsample/s
* ADC: 14-bit resolution
#received analog signal digitized by 14-bit ADC and recorded by 16-bit short integer, 
# FFT result also stored as 16-bit
# truncate the data at 0-400 MHz and keeping only the most significant 4 bits out of the 16 bits. After multiplying the fgain (a free parameter of FPGA), the output is 4+4 bit complex number.


==Latest Configuration and Program==
(2024) The following uses programs on burstt5 at Nantou as an example.

===Sampling===
* There are 1024 frequency '''channels''' at 400-800 MHz
** There are FPGA bitcodes for observing at 300-700 MHz.
* a '''frame''' contains 4096 samples: 1 frame =  1.6 G sample /s  * 4096 samples = 2.56 μs duration. FFT is performed on each frame.

* 1024 frequency channel* 1Byte * 16 antennas = 16 kB per frame

===Data Format===
[[ https://github.com/IAA-BURSTT/internal/blob/e4a0ee9b689f9ede01591d0c0c7b14905ac709d0/wiki_image/BURSTT-data-format-wsh-20230824.png  | height=350px|thumb |right | BURSTT data format (ver 2023/08/24). ]]
[[ https://github.com/IAA-BURSTT/internal/blob/e4a0ee9b689f9ede01591d0c0c7b14905ac709d0/wiki_image/BURSTT-PacketHeader-64B-v2.png  | height=350px |thumb |right | BURSTT event header v2 with 64 Bytes size.]]

ZCU216 FPGA only can handle up to ~8 kB at a time, so
* each RUDP packet has 64 Byte header and 8192 Byte payload = 8192 Byte long.
** header version: 2
** 4-bit data:  1024 [channel] * 16 [input] * 2 [Re & Im] * 0.5 Byte = 16384 Byte = 2 packets per frame
** 16-bit data: 1024 [channel] * 16 [input] * 2 [Re & Im] * 2 Byte = 65536 Byte = 8 packets per frame


since 2023/12 for Nantou station:
* 1 '''block''' = 128000 packets ~1GB size
** before 2023/12:  1 block = 1M packet = 16 GB
* 60 blocks in ring buffer (hugepage) ~64 GB size



===DAQ programs===
latest program at
* 64-antenna beamforming ''/home/ubuntu/rudp64/''
* sock2shmd, bursttd64 , readshm, etc.: 
* script:  (station dependent)
**  ''~/shwang/script/initDAQ.sh bf64''

* 16-antenna beamforming ''/home/ubuntu/rudp16/''
* sock2shmd, bursttd16 , readshm, etc.: 
* script: submit64_burstt5.sh  (station dependent)

==Digital Signal Processing==
===Fast Fourier Transform (FFT)===
===IQ sampling===
in-phase and quadrature
* I-Q data: [https://pysdr.org/content/sampling.html PySDR: IQ sampling] 
* phasor: expressed in amplitude and phase, or by real and imaginary parts
**Advantages:  amplitude and phase encoded by two amplitudes (I and Q): it's easier to control by summing two sinusoidal waves (for transmitter),  (for receiver)


===Polyphase filter bank (PFB)===

* Polyphase filter banks:  [https://casper.astro.berkeley.edu/wiki/The_Polyphase_Filter_Bank_Technique CASPER: The Polyphase Filter Bank Technique]
 The polyphase filter bank (PFB) technique is a mechanism for alleviating the aforementioned drawbacks (spectral leakage and scalloping loss) of the straightforward DFT. The PFB not only produces a flat response across the channel, but also provides excellent suppression of out-of-band signals

===Beamforming===
fixed beams



==How to Configure ZCU216 FPGA==
See [[How to Configure ZCU216 FPGA]]


==Remote Destop with VNC==

===Starting VNC desktop with an independent password===

Please consult with admin about which one is assigned to you. Suppose you are using desktop :N
*[optional] kill the previous attempts of the the desktop :N
 vncserver -kill :N
* create a new passwd file:
 vncpasswd ~/.vnc/passwd_N

VNC Viewer software is also available for Windows.


*    Use the new passwd file to start the desktop :N . This step is required after server reboot.
 vncserver -geometry 1680x1050 -rfbauth ~/.vnc/passwd_N :N
1680x1050: resolution. 1900x1080 also fine.


* Connect the the desktop with the VNCviewer, e.g.
 10.24.121.101:N


==Configure DAQ==


===Ring buffer (hugepages)===

Ring buffer in memory of server, minimum 2 blocks for writing one block to disk and receiving data from FPGA at the other block at the same time. currently there are 60 blocks in ring buffer.
This is for buffering the baseband data, with two different options:
 /dev/hugepages/fpga{0,1,2,3}   # for each FPGA;
or
 /dev/hugepages/ring{0,1}   # for beamforming with > 4 FPGA; ring0 for 400-600 MHz,  ring 1 for 600-800 MHz
each one is 64GB.
* The number of blocks depends on how long we'd like to capture the dispersed pulse, i.e., max DM.


* (To be updated) Intensity ring buffer (by YH)


KY: Sometimes if the hugepage was not set large enough, we may need to delete the ring buffers of the other kind:
i.e. 
when recording bf64 (ring0, ring1), we may need to delete /dev/hugepages/fpga?
vice versa
when recording bf16 (fpag0,1,2,3), we may need to delete /dev/hugepages/ring?

===Mount Disk Arrays===
script  (refer to /data/wsh/script/mount_burstt5.sh) 

 sudo mount -t xfs UUID="${UUIDs[$i]}" ${TARGET_PATH}


```

The UUID of each disk can be found by ''lsblk'' command:
$ lsblk -f -m
sda                                                            16.4T
\u2514\u2500sda1 xfs            5ba5be1f-6433-43d8-aa92-e03dcb8d072a     16.4T
sdb                                                            16.4T
\u2514\u2500sdb1 xfs            d3315621-cb24-44bf-9fac-cec9bc7a16cd     16.4T
sdc                                                            16.4T
\u2514\u2500sdc1 xfs            102eccef-894a-4070-bac2-7fcf765cdcd9     16.4T
sdd                                                            16.4T
\u2514\u2500sdd1 xfs            badc781f-febe-425c-9919-c3f42fbab6dc     16.4T
sde                                                            16.4T
\u2514\u2500sde1 xfs            3487aa41-cd6b-4526-a500-b85de534b88b     16.4T
sdf                                                            16.4T
\u2514\u2500sdf1 xfs            80195246-fafd-4d1b-aa6d-1f351613a78f     16.4T
sdg                                                            16.4T
\u2514\u2500sdg1 xfs            f3f61783-b7a9-4310-a413-5b345864bd27     16.4T
sdh                                                            16.4T
\u2514\u2500sdh1 xfs            d275c429-b613-41e1-be49-09b190c35405     16.4T

$ lsscsi
[0:2:17:0]   disk    SEAGATE  ST18000NM004J    E002  /dev/sda 
[0:2:18:0]   disk    SEAGATE  ST18000NM004J    E002  /dev/sdb 
[0:2:19:0]   disk    SEAGATE  ST18000NM004J    E002  /dev/sdc 
[0:2:20:0]   disk    SEAGATE  ST18000NM004J    E002  /dev/sdd 
```

show result of SATA devices:  
 df -lhT | grep '/dev/sd'
where -T for filesystem type

===Shared Memory===

to start DAQ program, bursttd16, run
sudo ./submit_burstt[*].sh
The script assigns CPU, memory, and disk to each FPGA. The script should be customized for different FPGAs and server.

TCP socket to shared memory
 sock2shmd
to kill it
 sudo kill -9 [PID of sock2shmd]

===Receiving packets===

starting  (sudo inside)
 /home/ubuntu/rudp16/submit64_burstt5.sh
which contains

```
sudo VMA_SPEC=latency LD_PRELOAD=/usr/lib64/libvma.so numactl --membind=0 /home/ubuntu/rudp16/bursttd16 -i ens2f0np0 -cpu  0 -fpga 0 -out /burstt5/disk1/data/ -autostart -sum 128
sudo VMA_SPEC=latency LD_PRELOAD=/usr/lib64/libvma.so numactl --membind=0 /home/ubuntu/rudp16/bursttd16 -i ens2f1np1 -cpu 16 -fpga 1 -out /burstt5/disk2/data/ -autostart -sum 128
sudo VMA_SPEC=latency LD_PRELOAD=/usr/lib64/libvma.so numactl --membind=1 /home/ubuntu/rudp16/bursttd16 -i ens4f0np0 -cpu 32 -fpga 2 -out /burstt5/disk3/data/ -autostart -sum 128
sudo VMA_SPEC=latency LD_PRELOAD=/usr/lib64/libvma.so numactl --membind=1 /home/ubuntu/rudp16/bursttd16 -i ens4f1np1 -cpu 48 -fpga 3 -out /burstt5/disk4/data/ -autostart -sum 128
```

What it does includes
* numactl: Control NUMA policy for processes or shared memory, binding the memory address with CPU 
* start receiving RUDP packets from given Ethernet interface to ring buffer, ''bursttd16''.
* assign where to save the data from ring buffer to disk when receiving a trigger.


===Save baseband data!===
at the latest program folder

* start (not needed since 2024, bursttd16 automatically start it)
  ./sendsocket -cmd 1
* take baseband data, e.g.:
 ./sendsocket -cmd 4 -from -1 to -1
which saves the last block
  

* To regularly record the data: e.g., record 1 block every 300 seconds, lasting for 8 hours:
 ./loopdump2d.py 28800 -w 300 -n 1
output folders are defined in ''submit_burstt*.sh''. 
* To schedule it at specific time (using ''at'' command, time in hh::mm MMDDYY format) with log
echo  './loopdump2d.py 28800 -w 300 -n 1 > [log name].log 2>&1>' | at 08:30 011824


* (Optional) To check Sun position and transit time, when it is at the local meridian), one can run (need ky environment)
 obs_planner.py sun
The default location is at Fushan site.

*To stop bursttd16:
 ./sendsocket -cmd -1

===Save beamformed data===

(After beamforming bitcode is loaded)

similar as 16-bit version
```
echo '/home/ubuntu/rudp16/loop_dump2d.py 3600 -w 120 -n 1 > /data/wsh/run-20240329-day.log 2>&1' | at 11:35 032924
```

The difference is it saves the baseband data of 16 beams with 4-bit resolution.

To select beam No. X to save beamformed baseband data:
 $ /home/ubuntu/rudp16/sendsocket -beamid X
then "Beam ID" of all 4 FPGAs at ''readshm'' monitor will be changed to X. To set the beam ID for individual FPGA, use argument "beamid_0, beamid_1, beamid_2, beamid_3", e.g.,
 $ /home/ubuntu/rudp16/sendsocket -beamid_0 X
(see  ./rudp16/sendsocket.c for details).

Therefore, to record the intensity data of a specific beam, one can run similarly as follows  (entering the ky environment first)
 echo '/home/ubuntu/rudp16/sendsocket -beamid 0' | at 11:29 123023
 echo '/home/ubuntu/rudp16/beam2disk.py 0 4 3600' | at 11:30 123023
i.e., save beam ID #0 data for 3600 seconds from FPGA #0 into 4 HDDs.


bursttd can extract a beam of data from selected FPGA and put it in the same ring buffer /dev/hugepages/fpga[0-3].
beam2disk.py will save 1 beam data from 1 FPGA (/dev/hugepages/fpga#) to /burstt?/disk#/beam

```
syntax:
    %s FPGA_ID N_disk DUR_sec [options]

    [mandatory arguments]
    FPGA_ID::   0,1,2,3 select the FPGA to use
    N_disk::    1 or 4; use 1 SSD or 4 HDD to save the data (needs 400MB/s)
    DUR_sec::   the duration to save

    [options]
    -v          output diagnostic info
```

===Save beamformed intensity data===

(After beamforming bitcode is loaded)

 python ./rudp16/intensity2disk.py [FPGA_ID] [Duration in sec]
FPGA_ID = {0,3}
currently it is hard-coded, e.g., for Nantou station, "/burstt5/disk4/intensity"

==Data Analysis==

Loading conda environment by typing '''ky''' or '''bursttda'''

By default: the data of FPGA #{0,1,2,3} are saved to /burstt*/disk{1,2,3,4}/data/


===Read binary data file===

The packets are loaded and parsed by functions in '''packet_func.py'''

===Plot average spectra===

To plot spectrum of 16-bit data, header version 2, 64 Byte metadata, using 40000 packets:
 plot_rudp.py -v --16bit --hd 2 --meta 64 --blocklen 128000 -n 40000  [binary file name]
where 40000 packets or more are recommended for enough integration time for Sun observation.

===plot_intensity===

===plot_intensity64.py===

2 ring buffer    ring 0 (400-600) ring 1 (600-800 MHz)
generate    -r 0 [dir0]  -r 1 [dir1] -o [odir]
 combined plot will be generated

=== plot_bf64 for intensity data===

better no to take baseband and intensity data at the same time, because 
unique ID for bfm
copy2BFM.py 

burstt*/fpga 0123/ 


===Cross-correlation between antennas===
'''multi_fpga_vis.py''' select multiple (or all) inputs from one or more FPGA boards for cross-correlation



for example, cross-correlate all antenna pairs in 16-bit data, header v2 of 64B size, 128k packet per block:
 multi_fpga_vis.py -v --16bit --meta 64 --hd 2 --blocklen 128000 -g ./sun64-20240329/fpga0 all -o result-sun64-240329_fpga0.vish5 -n 40000

* -g <input_dir> 'idx...':  
** <input_dir> should contain binary packets files to be analyzed.each dir is expected to contain data from one FPGA board 
** 'idx...' is a list of array indices to correlate or use  "all" for all 16 antennas
 -g [folder name] '0 3 6 9'
 -g [folder name] 'all'

Some plots such as correlation amplitude and phase of each antenna pair will be generated under the folder ''[output vish5 file name].check/''. To view them:
 $ eog [folder name]
 

To show summary of the contents in HDF5 file, including output .vish5 file, use ''info_h5.py
```
$ info_h5.py [h5 file name]
```

 example datasets in the .vish5
*      freq: spectral channel freq in MHz
*      winSec: window time in seconds (first window being 0sec). this is currently based on file opening time, and will be based on packet header info later
*      winNFT: the averaged amplitude of each antenna per time window
*      winSpec: the averaged complex cross-correlation spectrum per window
*      winTauRes: instrumental delay in nanosec, per baseline per window


use ''show_fpga_window.py'' to plot all windows of a given .vish5 file
 show_fpga_window.py result_short2_4ant.vish5 --aconf FUSHAN6_test.config --flux 5e5 --gant 6.0 --plot

* --flux: Look up solar flux in Jy at 410 and 610 MHz 
** [https://www.sws.bom.gov.au/World_Data_Centre/1/10  https://www.sws.bom.gov.au/World_Data_Centre/1/10] : However, 410 & 610 MHz data became unstable since 2024-03-19 and later unavailable.


 Accessing the .vish5 in python
```
      import loadh5 as lh5
      fvis = ‘result_short2_4ant.vish5’
      win_spec = lh5.getData(fvis, ‘winSpec’)
#      both ‘winSpec’ and ‘winSpec.mask’ are used to return an np.ma.MaskedArray
      win_sec = lh5.getData(fvis, ‘winSec’)
      attrs = lh5.getAttrs(fvis)
      epoch0 = attrs[‘unix_utc_open’]
#      this is the Unix epoch time of the first window
      from astropy.time import Time
      winDT = Time(win_sec + epoch0, format=’unix’).to_datetime()
```

===Eigenmode decomposition of covariance matrix===
calculate eigenmode and save the result 
 save_eigenmode.py [binary data file at Sun transit]  -o [output file].h5

convert eigenmode to beamforming matrix. It assumes the leading mode is dominated by the Sun (not true for bands with strong RFI). It calibrates instrumental delay at Sun transit when geometric delay equals 0. 
bad antenna input #2, 6, 7 are flagged and excluded:
 eigen2bfm_16.py [eigenmode file].h5 --coeff --flag '2 6 7'
which generates 3 output files 
* identity matrix (idt)
* positive part of matrix (pos)

==Beamforming Test==

===Preparing beamforming matrix===
* use Sun for calibration. Take 16-bit data during Sun transit (at local Meridian where antenna array along E-W direction is supposed to have zero geometric delay between antennas)

**  configure FPGAs --> reset FPGA PPS counter --> run rudp16/sock2shmd --> run submit64_burstt5.sh to start rudp16/bursttd16
** rudp16/loop_dump2d.py  , e.g. Nantou site with transit time at 12:01

```
echo '/home/ubuntu/rudp16/loop_dump2d.py 3600 -w 120 -n 1 > /data/wsh/run-20240329-day.log 2>&1' | at 11:35 032924
```
** create symbolic links of binary data at transit time at personal folder
** use Sun transit data to calculate covariance matrix and eigenmodes, 

* generate the calibration eigenmodes using the transit data process the data with the script
 save_eigenmode [file0] [file1] [file2] [file3] --combine  -n [number of packets]
e.g.,
```
save_eigenmode.py ./fpga0.20240329120101.bin  ./fpga1.20240329120101.bin ./fpga2.20240329120101.bin ./fpga3.20240329120101.bin  --combine  -n 40000
```
where the number of packets (option "-n") can be adjusted for higher SNR.
*  --flag 'a1 a2 ...' to exclude some antennas by providing a list of antenna id's in a quoted string



* generate the beamform matrix from the calibration eigenmodes:
 /data/kylin/bin/eigen2bfm_64.py <eigen.h5_file(s)> [options]
or
 /data/kylin/bin/eigen2bfm_64.py.test <eigen.h5_file(s)> [options]

Note: currently only x (E-W) coordinates are loaded from antenna coordinates and median separation is used for generating BFM. 



Option:
* --aconf ACONF: (Essential) specify an antenna configuration file. default: 1m spacing E-W array
* --beam0 B0  (Essential) specify the offset of the beams (default: -16.0). 
** 0 puts the East-most beam at zenith; 
** -7.5 puts equal number of beams to the West and East; 
** -16 shifts all the beams to the East (including the last West-most beam)
*--beq <med_BEQ>     # set target median value of the BFM parameters
                        # range: (0, 127), default: 32

Three matrices (.npy files) will be created:
* _pos (positive) --> matrix for 16 beams (use --beam0 to control the beam offset angle)
* _idt (identity) --> matrix for 16 antennas (identity matrix), with bandpass equalized, reduced to 4-bit
* _vis --> matrix for recording cross-correlation of 4 antennas (use --vis_sel) to select the antennas
as well as a fpga*.info.txt, e.g.,

```
cws = /data/wsh/sun64-20240529
odir = 64ant_240601_12h.scale.out
beam0 = 0
ant_flag = []
ant_sel = [0, 2, 9, 15]
renorm = 1.0
BEQ min,max = 44.60778513236063 3647.9263223802363
norm BEQ min,max,med = 1.3831027128441895 113.10709056208252 30.79549992193025
```
check if resulting ''BEQ'' is close to the value specified in ''--beq'' argument.

Copy the resulting BFM to working directory ''~/rfsoc/python_zcu216/BFM/'':
 copy2BFM.py [input directory]
* caution: existing files under ''BFM/'' will be overwritten




Alternative script which assign an unique ID (''bfmID'') and create a sub-folder under BFM/[bfmID]:  (by SH 2024/06/01)
 copy2BFM-id.py [input directory] [BFM ID]

===Loading BFM to FPGA===

(which name depending on server),  
 reload_burstt*.py <bc_type> [options]

 ./reload_burstt*.py [] --no-reload -t <type>
* bitcode type: 16bit, bf16, bf64, 300m for 300-700 MHz
--no-reload: the script loads FPGA bitcode by default. Use this to avoid that.
* -t  <type>:  {pos, idt, vis}
* --bfmid  : (test by SH) specify the unique ID of BFM, e.g. 'bf16-240519' for loading 'fpga*-bf16-240519.{idt,pos,vis}.npy'


which calls
 ./zcu216_bf16_writeBFM.py [FPGA IP:192.168.40.*] [FPGA ID, e.g., 0,1,2,3] -t [type, e.g., pos, idt, vis]

or (by SH 2024/06/01)
 ./zcu216_bf16_writeBFM_log.py  [FPGA IP:192.168.40.*] [FPGA ID, e.g., 0,1,2,3] -t [type, e.g., pos, idt, vis] -b [BFM ID]

==Check DAQ Status==

===Monitor===
Open a new terminal tab and run
 /home/ubuntu/rudp16/readshm

===Data Header===
To check if PPS count, timestamp (time counter), and packet order of FPGAs are synchronized with each other. These information are stored in metadata (header)

2024/03/29

*ring buffer (hugepage): 128-Byte header "--meta 128"
*binary data: 64-Byte header  "--meta 64"

(kylin) [ubuntu@burstt5 script]$ disp_header.py  --meta 64 /burstt5/disk1/data/fpga0.20240322100000.bin 
file: /burstt5/disk1/data/fpga0.20240322100000.bin
(29224832000, 313983641, 1711035390, 37407, 1)
(29224832001, 313983897, 1711035390, 37407, 2)
(29224832002, 313984665, 1711035390, 37407, 1)
(29224832003, 313984921, 1711035390, 37407, 2)

* for 16-bit data the last column should be '''(4,5,6,7)'''

An example to check the ring buffer:


 (kylin) [ubuntu@burstt5 script]$ disp_header.py  --meta 128 /dev/hugepages/fpga*
 file: /dev/hugepages/fpga0
 (130560000, 66846719886, 1711682541, 167, 3)
 (130560001, 66846720398, 1711682541, 167, 4)
 (130560002, 66846720910, 1711682541, 167, 5)
 (130560003, 66846721422, 1711682541, 167, 6)
 file: /dev/hugepages/fpga1
 (130560000, 66846719886, 1711682541, 167, 3)
 (130560001, 66846720398, 1711682541, 167, 4)
 (130560002, 66846720910, 1711682541, 167, 5)
 (130560003, 66846721422, 1711682541, 167, 6)
 file: /dev/hugepages/fpga2
 (130560000, 66846719886, 1711682541, 167, 3)
 (130560001, 66846720398, 1711682541, 167, 4)
 (130560002, 66846720910, 1711682541, 167, 5)
 (130560003, 66846721422, 1711682541, 167, 6)
 file: /dev/hugepages/fpga3
 (130560000, 66846719886, 1711682541, 167, 3)
 (130560001, 66846720398, 1711682541, 167, 4)
 (130560002, 66846720910, 1711682541, 167, 5)
 (130560003, 66846721422, 1711682541, 167, 6)


An example of misaligned PPS counter and packet:
 (kylin) [ubuntu@burstt5 script]$ disp_header.py  --meta 64 /burstt5/disk*/data/fpga*.20240328111507.bin
 file: /burstt5/disk1/data/fpga0.20240328111507.bin
 (53258624000, 27268415488398, 1711527533, 68098, 4)
 (53258624001, 27268415488910, 1711527533, 68098, 5)
 (53258624002, 27268415489422, 1711527533, 68098, 6)
 (53258624003, 27268415489934, 1711527533, 68098, 7)
 file: /burstt5/disk2/data/fpga1.20240328111507.bin
 (53239168000, 27258454016398, 1711527558, 68058, 4)
 (53239168001, 27258454016910, 1711527558, 68058, 5)
 (53239168002, 27258454017422, 1711527558, 68058, 6)
 (53239168003, 27258454017934, 1711527558, 68058, 7)
 file: /burstt5/disk3/data/fpga2.20240328111507.bin
 (53220480000, 27248885759886, 1711527582, 68079, 3)
 (53220480001, 27248885760398, 1711527582, 68079, 4)
 (53220480002, 27248885760910, 1711527582, 68079, 5)
 (53220480003, 27248885761422, 1711527582, 68079, 6)
 file: /burstt5/disk4/data/fpga3.20240328111507.bin
 (53204096000, 27240497151886, 1711527603, 68021, 3)
 (53204096001, 27240497152398, 1711527603, 68021, 4)
 (53204096002, 27240497152910, 1711527603, 68021, 5)
 (53204096003, 27240497153422, 1711527603, 68021, 6)

===Check binary file===

 xxd -l 64 -s 0 [binary file, e.g. *.fpga.bin]
example output,


```
00000000: 00e9 97ae 43cc bbaa 0707 0707 0703 0080  ....C...........
00000010: 010e 010e 010e 010e b1f7 d12f 5d87 0000  .........../]...
00000020: aee9 d12f 5d54 494d 8000 0000 0002 0080  .../]TIM........
00000030: 0600 0000 0503 0453 4255 5253 5454 5454  .......SBURSTTTT
```

==Realtime Pulse Detection==
See [[https://github.com/IAA-BURSTT/document/wiki/Bonsai-pulse-searching Real-time Dedispersion with bonsai]]


==DAQ Log and Summary==
see [https://github.com/IAA-BURSTT/document/wiki/DAQ-Log-and-Trigger-Summary DAQ Log and Trigger Summary]

==Details==
===show_fpga_window.py===
calibrate with known celestial radio sources (default: Sun)


* Input file: *.vish5, also output file
Input solar radio flux at 410 and 610 MHz, look up flux intensity, interpolate linearly
**Solar radio flux [https://www.sws.bom.gov.au/World_Data_Centre/1/10  https://www.sws.bom.gov.au/World_Data_Centre/1/10] 

* Calculate position of celestial body
** object: from PyEphem
** site: (latitude, longitudem elevation, date, epoch in J2000), parse the file name of antenna config file (containing local antenna coordinates, x,y,z), e.g., FUSHAN*.conf or LONGTIEN*.conf

* load cross-correlation spectra previously calculated by multi_fpga_vis.py,  [N_window][N_baseline][N_freq]

* antenna gain and radiation pattern, approximated by Gaussian beam (for main lobe)
** input: gain in dB,  half-width at half-maximum (HWHM) of main lobe in degree

* Create plots in  [vish5 file name].output/ folder

* Plot spectrogram (frequency vs time) of real / imaginary part, amplitude and phase, with 4 variations
** spec_raw:  from input file 'winSpec', size [N_win][N_bl][N_ch]
** spec_sub:  spec_raw with its time average subtracted,  also saved to vish5 as 'winSpecSub'
** coeff_raw: complex cross-correlation coefficient, from input file, size [N_win][N_bl][N_ch]
** coeff_sub: coeff_raw with its time average subtracted,  also saved to vish5 as 'winCoeffSub'


* fit source delay (assuming the x-cor mainly from the radio source) if not exist, (Optional) forced redo the fitting.  save as 'winTAU', size [N_win][N_bl]
**Fitting range is at 450-760 MHz, based on RFI at Fushan (self-generated RFI, 4G-LTE)
** delay range 2 iterations with max log-likelihood and grid search :  1st search (+- 250ns, step 2.5ns) ; 2nd search (+- 2.5ns, 0.25 ns step)
** delay -> phase of x-cor spectrum of each baseline at every time window
** get residual phase by subtracting the observed phase with the best-fit delay --> convert to (real, imag) parts and get the media, respectively --> convert median (real, imag) to median phase  --> save as 

system equivalent flux density (SEFD), i.e., the noise floor in given direction noise power / antenna gain, and system noise temperature (T_sys)
