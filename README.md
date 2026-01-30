# Asynchronous-FIFO
📌 Project Overview
In digital systems, passing data between components running on different clock frequencies (Clock Domain Crossing) is a classic challenge. This project implements a **parameterized Asynchronous FIFO** (First-In-First-Out) buffer designed to transfer data safely between two independent clock domains.

This design focuses on solving **metastability** issues using multi-stage synchronization and **Gray code** pointer arithmetic to ensure high reliability in hardware.

---

## 🚀 Key Features
* **Dual-Clock Architecture:** Independent `wr_clk` and `rd_clk` domains.
* **CDC Safety:** Uses 2-stage Flip-Flop synchronizers for cross-domain pointer passing.
* **Gray Code Pointers:** Prevents multi-bit transition errors during synchronization.
* **Fully Parameterized:** Easily adjust `DATA_WIDTH` and `FIFO_DEPTH` to fit any system.
* **Standard Handshaking:** Includes `full`, `empty`, `wr_en`, and `rd_en` control signals.

---

## 🏗️ Architecture & Logic
The FIFO is divided into four main functional blocks to maintain modularity:

1.  **FIFO Memory:** A dual-port RAM array where data is stored.
2.  **Write Control Logic:** Manages the write pointer and generates the `full` flag. It compares the local binary pointer with the synchronized read pointer.
3.  **Read Control Logic:** Manages the read pointer and generates the `empty` flag.
4.  **Synchronizer Block:** A 2-stage shift register that passes the Gray-coded pointers across the clock boundary to minimize the risk of metastability.

### Why Gray Code?
In an asynchronous system, we cannot guarantee when the receiving clock will "sample" a multi-bit binary counter. If a binary counter changes from `3 (011)` to `4 (100)`, all three bits change. If sampled mid-transition, the result could be nonsense. 
**Gray Code** ensures only **one bit** changes at a time, making it safe for asynchronous sampling.
