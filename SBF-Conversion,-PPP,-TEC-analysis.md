This is my notes on the offline analysis of the GNSS receiver data. Feel free to contact me if you have any questions. \
-- Kai-Yang (Kyle) Lin (2024/Jul/11)

## Hardware
We use the PMG3T, a custom-designed unit, from [PMGNSS](http://pmgnss.ddns.net/). The core module is a [Septentrio Mosaic-T](https://www.septentrio.com/en/products/gps/gnss-receiver-modules/mosaic-t). The unit supports locking to an external 10MHz reference clock. Hence the receiver time solution from the GNSS measurements can be interpreted as the error of the reference signal. The operation modes include precise-point positioning (PPP) with a single unit or differential solutions between rover units and the base unit. 

There are many materials on the position-velocity-time (PVT) solution from GNSS signals. Here is a comprehensive document on [PVT](https://gnss-sdr.org/docs/sp-blocks/pvt/) from the open-source [GNSS-SDR project](https://gnss-sdr.org/).

## SBF conversion
The raw measurement is in Septentrio's proprietary binary format (SBF), which we can download from the PMG3T unit. After obtaining the raw data, it is useful to convert the data to other common formats, such as RINEX (Receiver INdependent EXchange) format, for post-processing. Here we will use Septnetrio's [RxTools](https://www.septentrio.com/en/products/gps-gnss-receiver-software/rxtools). After registration (free), you can download the installation file and the manual. It can be installed in Windows or Linux both. We have tested it on Ubuntu 20.04 and Rocky Linux 8.6.

After installation, we will use the 'sbf2rin' tool to convert the data:
> sbf2rin -f <input_sbf> -nPO

For example, using a binary file, ASIAATB01_2024-192.txt, from 2024/Jul/10 (day 192), we will obtain two output files: SEPT1910.24O and SEPT1910.24P. The 'O' file stands for the observation data, while the 'P' file stands for mixed navigation data of multiple constellations. The '-n' option in the command controls which type of output files will be saved (i.e. -nPO for 'O' and 'P' files). 

![image](https://github.com/IAA-BURSTT/document/assets/28125085/b0641b97-f41e-4b82-bba0-3d3618cca1ed)


## PPP solution
We have yet to test the precision of the PMG3T's own PPP timing solutions. The method that I am using now is uploading the RINEX data to Natural Resources Canada (NRCan) [online PPP service](https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/tools-outils/ppp.php?locale=en)to obtain the solution. You will also need to register and sign in to use the service. 

We need to upload the observation RINEX file ('O' file). Note that RINEX are plain ASCII files and take a lot of bandwidth. For example, the SEPT1910.24O from the example above is about 450MB in size. Fortunately, the online service accepts zipped files (or other compressed formats). The zipped version is about 120MB in size. After uploading and submitting the job, the result is emailed back to the registered account after a short period (can be as fast as a few minutes). 

![image](https://github.com/IAA-BURSTT/document/assets/28125085/a8a85eb3-fc11-49d6-b2ab-e2c8c44b3f6e)

The .clk file is the timing solution we are looking for. However, the summary PDF file and other results may be of use a some points.

The slides below summarize a test of the PPP solution to other timing measurement methods:
<img width="1151" alt="image" src="https://github.com/user-attachments/assets/edc62b2a-9133-4d36-96da-2e15b835b077">
<img width="1150" alt="image" src="https://github.com/user-attachments/assets/fbfcd049-c735-4263-a6ca-9d29d41ccc20">


## Getting the Total Electron Content (TEC)
I arbitrarily picked a tool [GNSS-TEC](https://github.com/gnss-lab/gnss-tec) to derive TEC from the RINEX observation file. However, the tool is a bit out-of-date and supports only up to RINEX 3.03 out-of-the-box. I had to manually edit the installed python scripts (__init__.py, rinex.py, nav.py) under ~/miniconda3/lib/python-3.9/site-packages/gnss-tec/ to include the default RINEX 3.04 converted by the sbf2rin program. We can optionally change the output RINEX version from sbf2rin though. An example script 'get_tec.py' can be found in the Google Drive link below.

## Getting the AZ/EL tracks of the satellites
There are probably many ways to do this, too. Here I use another tool [RTKlib](https://www.rtklib.com/rtklib.htm), which can be installed in Ubuntu easily by the following command:
> sudo apt install rtklib rtklib-qt rtklib-doc

After installing the package, I used the program 'rtkplot_qt' to display the RINEX file and manually saved the AZ/EL tracks.
![image](https://github.com/IAA-BURSTT/document/assets/28125085/5bb75ffd-c298-434c-af9f-ac3ae82a0811)

I use the scripts 'extract_tec_azel.py' and 'map_tec.py' to combine and visualize the TEC as a function of time and AZ/EL (an example of each is shown below).

![image](https://github.com/IAA-BURSTT/document/assets/28125085/af1df334-0631-4aed-817b-9abb76c5da66)
![image](https://github.com/IAA-BURSTT/document/assets/28125085/b36b0cc3-0b41-43e0-b408-521fa97fc342)


The example data, the scripts and the results can be found in this [Google Drive folder](https://drive.google.com/drive/folders/1BQT3b-oZEq53i12gGpEmnakWXJfyqY6j?usp=sharing).


***
## External PPS recording
***
At the moment (early 2026), two of the RTK modules (asiaat02 and asiaat09) have been modified to also take an external PPS as input signal. This external PPS is the same signal that synchronizes the FPGAs, which comes from the site master clock. Within the RTK module, the PPS is treated as an external event and is saved in the SBF file as ExtEvent1.

To extract the external PPS information, we use the 'bin2asc' tool provided by Septentrio's rxtools:\
> bin2asc -f <sbf_file> -m ExtEvent1 \
(for burstt0, the binary can be found at /home/shared/local/Septentrio/bin/bin2asc)

Output is saved into '<sbf_file>_SBF_ExtEvent1.txt'. For example, if <sbf_file>='asiaat02_2025-344.txt', then the output is in 'asiaat02_2025-344.txt_SBF_ExtEvent1.txt'.

Example content is shown below: \
<img width="688" height="105" alt="image" src="https://github.com/user-attachments/assets/a5992085-d747-4e31-92cc-1a65518bc940" />

The columns are:\
TOW [s],WNc [w],Source,Polarity,Offset [s],Offset_TOW,RxClkBias [s],PVTAge [s]

Column 6 (RxClkBias) represents the arrival time of the PPS in RTK receiver's timestamp. It can be compared to the receiver clock error derived from the PPP solution. There is a systematic bias between the two (~10ns). The PPP solution should be more accurate. However, the PPS ExtEvent can be used to remove the large offset (-170us in the example below). The ~10ns offset remains to be calibrated.

<img width="576" height="557" alt="image" src="https://github.com/user-attachments/assets/a3182338-7581-49cf-a1a4-a6bbe6d1520c" />



***
## GNSS RTK module vs. Site
***
FUS, Fushan
* asiaat02 (since 2025-10-16)
* asiaatb01 (earlier)

LTN, Longtien (Nantou)
* asiaat09 (since 2026-01-08)
* asiaat04 (earlier)

GRN, Green Island (Lyudao)
* asiaat01 (since 2025-12-13)
* asiaat08 (earlier)

KMN, Kinmen
* asiaat10 (since 2025/Sep)

OGA, Ogasawara
* asiaat07 (since 2025/Sep)

***
## PPP Conversion Workflow
***
* log in burstt0
* download raw data from stations:
>* cd /home/shared/gnss/raw
>* ./get_data.py <station_id>
* convert raw data to rinex:
>* cd /home/shared/gnss/rinex
>* ./auto_convert.py ../raw/<raw_txt_file>
* upload gzipped rinex data to NRCan PPP service (https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/tools-outils/ppp.php)
* download full_output.zip from the email notification and save it on burstt0
>* cd /home/shared/gnss/ppp
>* mv ~/Downloads/full_output.zip <e.g. FUS-2025-339_full_output.zip>
>* (from uploaded data asiaat02_SEPT3390.25O.gz)


