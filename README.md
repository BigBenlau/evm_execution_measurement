# Supplementary Material for "Measuring Ethereum Execution Clients"

This repository contains the full experimental datasets for the opcode-level performance measurement of Geth and Reth execution clients.

## Data Files

### 1. `data/opcode_stats.csv`
This dataset corresponds to **Table XIV** in the paper appendix. It contains the complete execution statistics for all measured opcodes across 100,000 blocks.

* **Opcode**: The name of the EVM opcode.
* **Geth Total Time (ns)**: Total aggregated execution time in Geth (nanoseconds).
* **Reth Total Time (ns)**: Total aggregated execution time in Reth (nanoseconds).
* **Execution Count**: Total number of times the opcode was executed.
* **Geth Share (%)**: The percentage of total execution time contributed by this opcode in Geth.
* **Reth Share (%)**: The percentage of total execution time contributed by this opcode in Reth.

### 2. `data/opcode_ratios.csv`
This dataset corresponds to **Table XV** in the paper appendix. It compares the relative performance of each opcode between the two clients.

* **Ratio Geth / Reth**: Values > 1 indicate the opcode is slower in Geth.
* **Ratio Reth / Geth**: Values > 1 indicate the opcode is slower in Reth.

## Usage

You can view the data directly on GitHub by clicking the `.csv` files above. GitHub provides built-in search and sorting capabilities for these tables.