Generic Dual-Port SRAM (Read-Before-Write) for MIL-STD-1553 :

This repository contains a generic, synthesizable Dual-Port SRAM (DPRAM) designed for MIL-STD-1553 avionics communication systems, implementing a Read-Before-Write (RBW) memory behavior.
The DPRAM is intended as a shared memory buffer between 1553 protocol logic (Bus Controller / Remote Terminal / Bus Monitor) and a host controller, DMA, or FSM, ensuring deterministic and safe data exchange.

📌 Key Characteristics

True dual-port SRAM
Read-Before-Write (RBW) behavior
Independent access from two functional domains
Deterministic operation suitable for avionics
Generic and parameterized RTL
FPGA and ASIC friendly

🔁 Read-Before-Write (RBW) Behavior

When a read and write occur to the same address in the same clock cycle:

✅ The old data is read first,
then the new data is written.
This behavior is intentional and critical for MIL-STD-1553 systems, where:
Status words must reflect previous message state
Data coherency is required during command/response cycles
FSMs depend on stable, predictable memory semantics



⚙️ Memory Architecture
Ports
Port	Typical Role
Port A	1553 Protocol Engine
Port B	Host CPU / DMA / Control FSM

Each port includes:

Clock
Enable
Write Enable
Address
Data In
Data Out

Ports may operate:

On the same clock, or
On independent clocks (implementation-dependent)

🧩 Parameterization

The DPRAM is configurable via generics/parameters:
DATA_WIDTH (default: 16 bits for 1553 words)
ADDR_WIDTH
MEM_DEPTH
RBW mode fixed
Optional registered outputs

🛠️ Interface Signals (Example)
Port A:
- clk_a
- en_a
- we_a
- addr_a
- din_a
- dout_a

Port B:
- clk_b
- en_b
- we_b
- addr_b
- din_b
- dout_b

🔹 Why RBW is Important for 1553

MIL-STD-1553 systems require:
Deterministic timing
Predictable data visibility
Safe concurrent access

RBW ensures:

Old status/data is visible during reads
Write updates do not corrupt in-flight transactions
FSM sequencing remains deterministic
This makes RBW preferred over write-first for:
Remote Terminal message handling
Bus Monitor logging
Ping-pong buffers
Command/status tables

🧪 Verification Strategy

Read-before-write collision tests
Same-address, same-cycle access
Cross-port simultaneous access
Reset and initialization checks
Deterministic timing verification



🚀 Applications

MIL-STD-1553 Remote Terminal (RT)
MIL-STD-1553 Bus Controller (BC)
MIL-STD-1553 Bus Monitor (BM)
Avonics message buffering
Safety-critical shared memory
FPGA-based communication systems

⚠️ Notes & Disclaimer

Protocol encoder/decoder is not included
This is a generic reference DPRAM
Final timing and redundancy must be validated per system requirements
Suitable for aerospace & defense-grade designs

👤 Author

Shishir A
Electronics & Communication Engineer
Focus Areas:

Avionics Systems

FPGA / RTL Design

MIL-STD-1553

Safety-Critical Architectures
