# SPC — Satellite Processing Correlator Linux Kernel Driver (`spc.ko`)

Out-of-tree Linux platform driver (`compatible = "microchip,spc"`) for the 8-channel hardware GPS L1 C/A correlator IP block on the **BeagleV-Fire** (Microchip PolarFire SoC FPGA + RISC-V)[cite: 1, 7].

`spc.ko` acts as the hard real-time top-half harvester between the FPGA fabric APB bus (`0x41600000`) and user-space tracking/navigation daemons (`/dev/spc`), while disciplining the PolarFire SoC GEM0 IEEE-1588 PTP Timestamp Unit (TSU) directly to the FPGA's hardware 1PPS edge[cite: 1, 2, 7].

---

## Key Features

* **1 kHz Top-Half Epoch Harvesting (`spc_isr`):** Services the 1 ms master epoch interrupt (`IRQ 176`), latches all 8 correlator channels (Early, Prompt, Late, Noise `I/Q` accumulators, 32-bit carrier NCO phase, fractional sample index, C/A rollover counter, and `data_ready` status) across the APB bus, acknowledges the fabric interrupt, and pushes packed `spc_epoch_data` frames into a spinlock-protected `kfifo`[cite: 1, 2, 5, 6].
* **Character Device Interface (`/dev/spc`):**
  * `read()` / `poll()`: Blocking and `epoll`/`poll`-compatible streaming of 1 ms `spc_epoch_data` frames to the real-time tracking daemon (`l1iftrkd`)[cite: 1, 2, 5].
  * `ioctl()`: Atomic hardware control via `SPC_IOC_CONFIG_CH` (arm channel PRN seeds, initial code phase, spacing, and integration period), `SPC_IOC_UPDATE_NCO` (closed-loop carrier/code NCO steering), `SPC_IOC_STEER_PPS` (1PPS period slew and jam-sync), and `SPC_IOC_RESET_TIMEBASE`[cite: 5, 6].
  * `mmap()`: Non-cached direct userspace mapping of the `0x41600000` APB register window for diagnostics and raw snoop-FIFO capture[cite: 2, 5, 6].
* **Hardware 1PPS-to-GEM0 PTP TSU Sync:** Configures the Cadence GEM0 TSU (`0x20110000`) for the 50 MHz `FIC_3_PCLK` fabric clock domain and latches hardware second/nanosecond timestamps (`0x1D0`/`0x1D4`) on 1PPS rollover edges for sub-microsecond system time discipline[cite: 2, 6].
* **Embedded Build Provenance:** Embeds the exact Git commit hash (`GIT_CI`) and UTC build timestamp (`BUILD_TIMESTAMP`) into `.modinfo` and `/sys/module/spc/version` at compile time[cite: 2, 3].

---

## Repository Contents

* `spc.c` — Linux platform driver, top-half ISR, `kfifo` ring buffer, `file_operations`, and GEM0 TSU synchronization logic[cite: 2, 6].
* `spc.h` — Shared kernel/user-space UAPI header defining packed telemetry structs (`spc_channel_data`, `spc_epoch_data`), register offsets, and `SPC_IOC_*` commands[cite: 5].
* `Makefile` — Out-of-tree Kbuild Makefile with automatic `GIT_CI` / `BUILD_TIMESTAMP` injection, `install` target, and diagnostic utilities (`spc_mmap_test`, `spc_reader`, `arm_ch0`)[cite: 2, 3].

---

## Building & Installing on BeagleV-Fire

### Prerequisites
* BeagleV-Fire running the Microchip PolarFire SoC Linux kernel (`linux4microchip+fpga`) with kernel headers/source tree available (default: `/home/beagle/lab/kernel/BeagleV-Fire-ubuntu/linux/`)[cite: 3].
* `L1IFGW` FPGA gateware loaded with the `microchip,spc` device-tree overlay active.

### Build & Load
```bash
# Build spc.ko and diagnostic utilities
make

# Install to /lib/modules/$(uname -r)/extra/, run depmod, and load via modprobe
make install

Verification
Confirm the module metadata, active /dev/spc node, and 1,000 Hz interrupt rate:

Bash
modinfo spc
cat /sys/module/spc/version && echo ""
ls -l /dev/spc
grep -E "(spc|176)" /proc/interrupts
