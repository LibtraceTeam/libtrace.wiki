# Notes on Libtrace Intel Data Plane Development Kit (DPDK) Support - Experimental

**_This format is considered experimental and has limitations that should be understood before using, be prepared for things to break_**

## For the latest DPDK support we recommend building from develop

> Libtrace release: [develop](https://github.com/wanduow/libtrace/tree/develop/)

> Supported DPDK version: 16.04 and newer 

> Unsupported but might work: 1.5 onwards

> Wont work: 1.4 and earlier

#### Latest stable libtrace release (not recommended)

> Libtrace release: 4.0.0

> Supported DPDK version: 1.7.1 [download](http://dpdk.org/browse/dpdk/snapshot/dpdk-1.7.1.tar.gz)

> Unsupported but might work: 1.5 to 2.0 releases

> Wont work: 1.4 and earlier, 2.1 and newer do not yet have support


The Intel Data Plane Development Kit format allows packets to be captured in a truly zero copy manner and provides direct access to every packet with almost zero overhead. This means more CPU is left for your application to process the packet. Libtraces Intel DPDK capture format works in a very similar way to the DAG capture format.
The format supports most Intel NIC's see the DPDK release notes pdf.

Documentation and source code for the Intel DPDK can be downloaded from http://www.intel.com/go/DPDK (the links are in a box at the bottom of that page) or http://www.dpdk.org .

DPDK development is occurring rapidly and the DPDK library API is very unstable, changes between patch releases r0 vs r2 can break the API. We are always happy to accept patch/pull requests to fill in any gaps.

## System Requirements 
* Gettimeofday() and/or clock_gettime() must be implemented as virtual system calls for your Linux kernel, these are called for every packet received so the advantage of using DPDK will be lost if a system call still has to be made.
* DPDK is a polling format hence it is highly recommended to use a multi-core system so other processes can be run on the remaining cores.
* For best performance the CPU core that has DPDK bound to it should only be running DPDK as such interrupts could be disabled on this core.
* Typically DPDK should not be run on hyper-threads for best performance.
* For best performance use a core on the same NUMA node as the PCI card. This can be selected when starting a
format using the dpdk:\<PCI\>-\<core\> notation. E.g. dpdk:0000:42:0.1-2 to use the second CPU core.

## Libtrace application requirements
* The same thread must be used to create, start and read/write packets and all other calls to libtrace format dependent functions.
* Minimal processing should be done on the thread interacting with libtrace and the DPDK format, for two main reasons:
  1. Packets will be dropped when queues fill up, this applies to all formats
  2. The timestamping of DPDK packets occurs when trace_read_packet() is called (using gettimeofday()) so the longer packet processing takes the less accurate the timestamps are, unless hardware timestamping is being used.
* When using the DPDK format the system should remain on at all times, don't put it to sleep or into hibernation.
* There is a limitation of the DPDK format that only allows one trace to be created at any given time. This means only a single interface can be reading or writing (but not both) using the DPDK format at a given time. This does not stop other libtrace formats being used. We now support separate instances of libtrace applications using the DPDK format, however within each instance the one interface rule still applies. Each instance will try use 256mb of huge pages so make sure you've got a lot. Also note there is no protection to stop two formats using the same port, in this case the behaviour is undefined if not a crash you'll probably only receive packets on the most recently launched instance.


# Basic Setup Guide for Libtrace with Intel DPDK
_It is strongly recommended that you build and test Intel DPDK with its included samples and verify they are functioning correctly before attempting to use build libtrace with DPDK._

1. Read the DPDK Getting Started Guide and make sure the prerequisites are met such as hugepages.
2. Download the most recent release from http://dpdk.org/download

 ```
wget http://dpdk.org/browse/dpdk/snapshot/dpdk-16.11.tar.gz
 ```
3. Extract the archive:

 ```
tar -xf dpdk-16.11.tar.gz
cd dpdk-16.11
 ```
4. Apply optional patches, only try this after a successful unmodified build. (For a specific card HW timestamping etc.. make sure changes are also made to libtrace defines where needed)

5. Make the DPDK library with the CONFIG_RTE_BUILD_COMBINE_LIBS=y and EXTRA_CFLAGS="-fPIC" added. This should create the static library x86_64-native-linuxapp-gcc/libs/libintel_dpdk.a required by libtrace.
 * For DPDK to build your CPU requires SSE3 support, if this is not detected correctly you can try using EXTRA_CFLAGS="-fPIC -march=core2" to force it.
 * Prior to DPDK 1.7 x86_64-native-linuxapp-gcc was named x86_64-default-linuxapp-gcc .

 ```
make install T=x86_64-native-linuxapp-gcc CONFIG_RTE_BUILD_COMBINE_LIBS=y EXTRA_CFLAGS="-fPIC" -j 4
 ```

6. Export RTE_SDK and RTE_TARGET, these are used by the libtrace configure script (if updated re-run configure)

 ```
export RTE_SDK=`pwd`
export RTE_TARGET=x86_64-native-linuxapp-gcc
 ```

7. Set any advance options within libtrace if required if you have applied patches (defines at top of ./lib/format_dpdk.c)
8. Configure and build - RTE_SDK and RTE_TARGET must be set in the environment for Intel DPDK to be detected

 ```
cd ..
wget http://research.wand.net.nz/software/libtrace/libtrace-latest.tar.bz2
cd libtrace*
./configure --with-dpdk=yes
make
sudo make install
 ```

9. Load the DPDK modules

 ```
cd $RTE_SDK/$RTE_TARGET/kmod
sudo modprobe uio
sudo insmod ./igb_uio.ko
 ```

10. Use the dpdk_nic_bind.py tool (found in DPDK/tools/) to bind the port to the igb_uio driver. This tool changes name a lot, so it might be called something else.

 ```
cd $RTE_SDK/tools/
sudo ./dpdk_nic_bind.py -b igb_uio 0000:01:00.0
sudo ./dpdk_nic_bind.py --status
<none>
 ```

11. Test a libtrace tool here the pci address can be found with the dpdk_nic_bind.py tool

 ```
sudo tracesummary dpdk:0000:01:00.0
 ```

## Known issues

### Packet counters
DPDK drivers are known to count dropped and errored packets in different ways; sometimes dropped packets are counted as errored other times they are separated. This is down the individual driver, so there is no good way to solve this issue. If you are relying on these counters double check they are correct for your hardware.

Many of these inconsistencies were fixed in DPDK 16.04, however we have not tested all drivers.

## Advance Settings (Defines at the top of libtrace/lib/dpdk.c)
_This is section is **out of date** based upon testing using the Intel DPDK 1.3.1_7(No longer supported by libtrace) and an Intel 82580 based Ethernet controller. Some of these settings are not supported by all controllers._

###  NB_RX_MBUF - Number of memory buffers i.e. number of packets in the ring buffer

Patch included libtrace/Intel DPDK Patches/larger_ring.patch

NB_RX_MBUF controls the maximum number of packets the DPDK format can buffer at one time. In general the larger this is the lower the packet drop rate is (Ideally this becomes 0).
 
There is a limit placed on the NB_RX_MBUF of 4k per RX ring by the pmd driver. This is controlled by a define for the IGB driver it is located in IntelDPDK/lib/librte_pmd_e1000/igb_rxtx.c line 1063 

```
#define IGB_MAX_RING_DESC
```

It appears this can be increased without any side-effects (except more memory usage). There is a limit of 65535 due to DPDK using a uint16_t to represent this size. In order to exceed this multiples queues would need to be used (not supported by libtrace). NOTE: 65535 itself cannot be used directly due to the alignment size however 65536 - ''alignment''(such as 128) can be used.
If you want to use this setting on your Intel NIC, check with the documentation to make sure there isn't a hardware limit placed on this value.

### Capturing Bad Packets - Those with an ethernet checksum mismatch

A minor change can be made to the pmd driver IntelDPDK/lib/librte_pmd_e1000/igb_rxtx.c that keeps packets with bad ethernet checksums which would otherwise be dropped by default.
Simply change rctl &= ~E1000_RCTL_SBP; to rctl |= E1000_RCTL_SBP;

NOTE: Bad packets don’t appear to get timestamped, so this will cause problems if used with Hardware Timestamping because there is no way of knowing if a packet is bad or not and if a timestamp is sitting in front of the packet.

### HAS_HW_TIMESTAMPS_82580 - Hardware Timestamping Packets (Implemented for Intel 82580 based NICs)

To get a hardware timestamp from the Intel DPDK a change must be made to the pmd driver.
I’ve made a patch for Intel 82580 based NICs see libtrace/Intel DPDK Patches/hardware_timestamp.patch.
This must be first applied to DPDK and then set the HAS_HW_TIMESTAMPS_82580 define in dpdk.c to 1. Once applied the libtrace DPDK format can only be used with Intel 82580 Controllers.
Packets must be read by calling trace_read_packet within half of the hardware clocks wrap around time which for Intel 82580 controller is 18/2 seconds.

In order to use timestamping the Intel NIC must support Receive Packet Timestamp in Buffer. This means the NIC will place the timestamp in a header before packet data. Libtrace then needs to correctly interpret this header things that need to be considered are:
* Clock resolution - convert this to nanoseconds
* Synchronising with the current time - record the time of the first packet you've received and add this to all packets after it.
* Timer wrap around - Compare system time to that of the last packet received and estimate how many times the timer has (possibly) wrapped around then pick what makes sense.
* Consider what happens after the device is paused - You need to restart timestamps because the clock will be reset when starting it again.
The current implementation gets a system timestamp (hopefully via vsyscall) every time a packet is received. This could be done differently on a system that didn’t implement vsys calls by starting a background thread to increase a counter (i.e. do what estimated_wraps does) every 18 seconds when the clock is expected to wrap around. At this point you should get the system time to make sure you stay correctly in sync with it and the next sleep should be based on the difference.

### GET_MAC_CRC_CHECKSUM

This option can be turned on by setting the define GET_MAC_CRC_CHECKSUM to 1. This gets the full packet including the checksum. This is safe to turn on, however it should be noted when writing to native interfaces like int: and ring: it's assumed that there is no checksum.

### USE_CLOCK_GETTIME

Use get_clocktime() instead of gettimeofday() (nanoseconds vs microseconds). This should only be considered if clock_gettime() is a virtual system call for your system. One should remember that this timestamp is added by libtrace when trace_read_packet() is called so it's likely that the accuracy of this timestamp isn't close enough to hardware to support nanosecond accuracy anyway. If you require accurate timestamping to the nanosecond hardware timestamping is the only way to truly achieve this.

NOTE: This setting has no effect if hardware timestamping is already being used.

### Capturing Jumbo Frames

Jumbo frames can be captured by setting the TRACE_OPTION_SNAPLEN using trace_config(). The size specified here excludes the checksum size and is limited to around 9k by most Intel NIC's.
TRACE_OPTION_SNAPLEN may be set to less than the maximum Ethernet packet size of 1514 however this setting will drop any packets that fall above that size.
So if snaplen was set to 100 then any packet over 100 bytes + 4 bytes (Ethernet CRC) will be dropped automatically by the NIC.
