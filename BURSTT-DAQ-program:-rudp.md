
header: burstt.h defines the data structure 
* shared memory
* ring buffer
* TCP socket



sendsocket.c :  parse the input arguments and generate a TCP socket


TCP socket to shared memory daemon
sock2shmd.c : listener, defind the reaction

Implementation:  assign member variables of incoming socket struct to those of shared memory struct.


## List of socket commands
Current available command are: 
* -1 : stop DAQ. terminate sock2shmd and bursttd
* 0 : pause DAQ. 
* 1 : resume DAQ if it was stopped (status = 0). If the DAQ is already running (status = 1), it will do nothing, so this can be used for trigger test.
* 2 : save the entire ring buffer. 
* 3 : set beam ID in beamforming mode;  '-beamid [beam ID]'
* 4 : save partial baseband data, with the blocks assigned by '-from [block ID 1] -to [block ID 2]'  , where block ID can be negative, with the same convention as Python array index.
* 5 : 
  * rudp64_wrbd_3: 
* 6 : save baseband data along dispersed curve with given DM and arrival time;  This the main command for sending triggers.
  * rudp16: implemented in sock2shmd.c
  * rudp64_wrbd_3: implemented in wrbd.c