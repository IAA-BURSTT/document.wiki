## Basic

Different bitcodes packs the binary data into (UDP) packets differently. In most cases, the payload of the UDP is fixed to 8192 bytes, plus a 64 bytes packet header (total 8256 bytes). Please note that this packet header is part of the datagram (or user data) and is not to be confused with the transport or internet layer headers. The definition of the packet header is shown below:

```
struct packet_header {
   uint64_t packet_counter;
   uint64_t time_stamp;
   uint32_t epoch_second;
   uint32_t pps_count;
   uint32_t local_ip;
   uint32_t dest_ip;
   uint16_t number_antenna;
   uint16_t number_channel;
   uint16_t packet_order;
   uint32_t rcs_app;
   uint32_t rcs_lib;
   uint64_t error_flag;
   char reserved[10];
} __attribute__((packed));
```

<!--- 
<img width="1564" alt="Header2 format" src="https://github.com/user-attachments/assets/528a4446-01e9-4f0a-bab7-6e79b508ebbf" />
--->

## Commonly used packet formats
### rudp256 (aka bf256)
This is the format used for 256-ant beamforming in Fushan, where the 1st beamforming of 16 antennas to 16 beams is done within the FPGA. Each frame of 400MHz spectrum (e.g. 400-800MHz) is divided into 8 packets and sent to 8 processing nodes for the 2nd beamforming, which will combine signals from 16 FPGAs. The 400MHz bandwidth is channelized into 1024 spectral channels and compressed to a 4-bit-real + 4-bit-imaginary complex number per channel in the FPGA. The packets are divided so that each will take 1/8 of the bandwidth or 128 channels. However, a 128-channel 16-beam spectrum takes only 2048 bytes, which is not very efficient in the UDP transmission. Therefore, 4 frames of spectra are put into one 8kB packet instead. Please note also that each frame = 1024 complex samples at 400MHz sampling = 2.56e-6 sec/frame. This is our data frame rate. Data packet rate would depend on the packet content, but is typically 2 packets /frame (or 8 packets / 4 frames). Therefore the packet rate = 781250 pack/sec. 

* In the ring buffer or an output binary data, packets of the same 128-ch from 16 FPGAs are stored consecutively:
pack_f0, pack_f1, pack_f2, ..., pack_f15, pack_f0, pack_f1, ...

* In each packet, there is a packet header and then the 4 frames are consecutive: pack_hd, frame_0, frame_1, frame_2, frame_3 (64B + 2048B * 4 frames = 8256B)

* In each frame, the 128 channels are divided into groups of 2 channels: grp_0, grp_1, ..., grp_63, grp_0, grp_1, ... (32B * 64 groups = 2048B)

* In each group, two channels of one beam are followed by two channels of the next beam (note that the even/odd channels are reversed: b0ch1, b0ch0, b1ch1, b1ch0, ..., b15ch1, b15ch0 (32B per group)
(i.e. the next groups are (ch3, ch2), and then (ch5, ch4) and so on)

* The FPGA output binary data should be read as little-Endian (header etc.). However, Re/Im uses only 4 bits each, which is less than a byte and is not affected by the Endianness. I typically interpret the right 4-bit as Re and the left 4-bit as Im. 


For the ring buffer, there is an additional meta data header (ring buffer header). The definition is as follows:
```
struct ringbuffer_header {
   uint16_t server_id;
   uint16_t ver_id;
   uint16_t buffer_id;     // 0, 1
   uint16_t packet_size;   // 8192 + 64 bytes
   uint16_t block_number;  // total number of blocks
   int16_t beam_id;
   uint32_t packet_number;  // total number of packets in a block
   uint16_t head_block_id;  //
   uint16_t tail_block_id;  // start from -1
   uint16_t n_sum;
   uint16_t processed_block_id;
   uint64_t data_offset;     // starting location of data
   uint64_t bitmask_offset;  // starting location of the bit mask
   uint64_t beam_offset;
   uint64_t intensity_offset;
   uint64_t matrix_offset;
};
```

For an output file, the file meta data header (file header) is similarly defined:
```
struct file_header {
   uint16_t server_id;
   uint16_t ver_id;
   uint16_t buffer_id;     // 0, 1
   uint16_t packet_size;   // 8192 + 64 bytes
   uint16_t block_number;  // total number of blocks
   int16_t beam_id;
   uint32_t
       packet_number;  // total number of packets in a block (for all FPGAs)
   uint32_t second_start;
   uint32_t second_end;
   uint64_t data_offset;     // starting location of data
   uint64_t bitmask_offset;  // starting location of the bit mask
   uint64_t reserved_2;
   uint64_t reserved_3;
   uint64_t reserved_4;
};
```

### rudp64 (aka bf64)
Basically the same as the rudp256 format above. The main difference is
* There are only 4 FPGAs (instead of 16 FPGAs) in the ring buffer or file.
* Each frame is divided and sent to two processing nodes. Each node thus covers 512 spectral channels.
* One frame of 512-ch 16-beam spectrum is 8192B. So each packet contains only one frame.


### rudp16 (aka bf16)
The packet is identical to the rudp64 above. However, the ring buffer or file structure is different. Each ring buffer takes both packets of the frame (1024 channels) of one FPGA only. 


### rudp16, 16-bit mode
The 16-bit mode is used to retain most of the numerical precision without the bit reduction. It is typically used when we want to calibrate the complex bandpass of each FPGA. In this mode, each spectral channel is represented by a 16-bit-real + 16-bit-imaginary complex number (4 bytes). For each frame (1024-ch and 16-ant), the spectrum takes 65536 bytes and should be split into 8 packets. On the other hand, in the time span of one spectral frame, we can only send out 2 packets (8kB each) to the server. As a tradeoff, we are sending only one out of four frames in the 16-bit mode. 

* In the ring buffer, there is only one FPGA and packets of the same frame are consecutive: pack_0, pack_1, ..., pack_7, pack_0, pack_1, ...
* In each packet (128 channels), the 16 antennas are consecutive: ch0(a0, a1, ..., a15), ch1(a0, a1, ..., a15), ch2(...), ...
* For each spectral channel, when read as little-Endian long integer, the first long is interpreted as Re and the 2nd long is interpreted as the Im.

