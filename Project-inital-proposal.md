## Project Summary  
The COCO-RVTB project is centered around developing a generic functional verification testbench. The testbench leverages the [RISC-V Formal Interface](https://github.com/SymbioticEDA/riscv-formal/blob/master/docs/rvfi.md) (RVFI) to extract detailed data packets from the Device Under Test (DUT). These data packets are systematically compared against a reference model, Spike, to validate correct functionality.

The goal is to design the testbench with flexibility and scalability so it can accommodate various RISC-V cores with minimal modifications. By utilizing RVFI for extracting verification information, COCO-RVTB aims to streamline the verification process and ensure consistency and accuracy in the outcomes.

## Workflow  
The overall workflow is designed for iterative and synchronized execution of the DUT and Spike, with real-time comparison of data packets. Here's a more detailed walkthrough of the workflow steps:

### Memory Preloading  
Instruction Memory (IMEM) and Data Memory (DMEM) are preloaded with the program under test on both Spike and the DUT to ensure identical execution paths.
Preloading involves parsing the input program (either in ELF or binary format) and distributing the respective sections to corresponding memory spaces.

### Execution Initiation  
Execution begins simultaneously on both Spike and the DUT.
This step requires careful synchronization to ensure both systems start at the same state and with the same inputs.

### Stepwise Synchronization  
As the DUT completes the retirement of each instruction, signaled by the RVFI asserting valid, the testbench triggers Spike to execute a corresponding single instruction.
This step guarantees that both systems remain in lockstep.

### Comparison of Packets  
The testbench extracts the output from the RVFI of the DUT and the Spike packet for the same instruction.
A packet comparison module (Scoreboard) checks for any discrepancies in outputs such as register values, memory updates, or any side effects.

### Mismatch Handling  
If any mismatch is detected, the testbench halts further execution and logs the error for debugging purposes.

### Challenges and Proposed Solutions

- Preloading Memories  
Challenge: ELF files require parsing of the text (code) and data (static variables) sections to determine their placement in respective memory locations.  
Solution: Develop a utility to parse ELF files and extract relevant memory segments to be mapped correctly in the IMEM and DMEM.

- Binary Format  
Challenge: Binary files lack structural context, necessitating separate binaries for code and data sections.  
Solution: Generate separate binary files for both IMEM and DMEM to simplify preloading. 

- Implementing a Bus Protocol  
    Challenge: The DUT requires an interconnect that bridges it with the external memories. Since RISC-V cores may have unique bus protocols (e.g., Ibex), the testbench must support these.  
    Solution: Implement a configurable bus interface for the testbench. For initial implementation, support the [Ibex](https://github.com/lowRISC/ibex) bus protocol. Additional protocols can be incrementally added later.

- Connecting the DUT with Testbench Interconnect  
    Challenge: Signal mapping between the DUT's bus interface and the testbench's bus interface can vary across cores, adding complexity.  
    Solution: Utilize a YAML configuration file that specifies the DUT's interface signal names and their mapping to the testbench's bus interface.
    The testbench dynamically reads this YAML file during initialization and establishes the connections.

## Proof of Concept  
The proof of concept will focus on the following:

### DUT Selection  
Use the open-source Ibex core as the initial DUT due to its lightweight design and compatibility with RISC-V standards.

### Bus Interface Implementation  
Design a bus interface that connects the memory models (IMEM, DMEM) with the DUT's bus protocol.

### RVFI Integration  
Capture data from the DUT via its RVFI and compare it against Spike's reference model.

### Error Handling and Debugging  
Log any packet mismatches along with their corresponding instruction and state for detailed debugging.

### Future Roadmap   
Once the initial implementation is completed and tested with Ibex, the testbench can be extended to support:
Additional bus protocols to accommodate other RISC-V cores.
Advanced verification features, such as coverage-driven verification and formal property checking.
Integration with open-source tools for automated test generation and coverage analysis.

### Why Ibex?
Open Source: Ibex is an open-source RISC-V core developed by the LowRISC team, making it accessible and suitable for community-driven projects like COCO-RVTB.

- Lightweight Design: It is a small, efficient, and highly configurable RISC-V core, perfect for initial implementation as it simplifies integration and debugging.

- Compatibility: Ibex adheres to the RISC-V standard and includes features like RVFI, which simplifies connecting it to the testbench for functional verification purposes.

Proven Use Cases: Ibex has been widely used in academic and industrial projects, ensuring good documentation and community support.

### How Ibex Fits Into the Testbench  
- Bus Interface: The testbench will implement the specific bus protocol required by Ibex to connect its memory interface (IMEM and DMEM). This ensures proper communication and data transfer between the DUT and the testbench interconnect.

- RVFI Integration: Ibex includes a built-in RISC-V Formal Interface (RVFI), which allows the testbench to extract committed instruction data for functional comparison against Spike.

- Signal Mapping: A YAML configuration file will define the specific signal names used by Ibex’s interface. This file enables dynamic mapping between the DUT and the testbench, reducing manual effort and enhancing reusability for other cores in the future.

- Memory Preloading: Ibex supports preloading IMEM and DMEM, aligning seamlessly with the workflow. The input program is loaded into these memories to initialize execution.  

Document credit: [Auringzaib Sabir](https://github.com/AuringzaibSabir)  
