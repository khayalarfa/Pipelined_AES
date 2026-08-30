# AES-128 Hardware Implementation

This project implements AES-128 encryption in Verilog and includes a small Vitis C program for communicating with the hardware through memory-mapped registers.

The AES datapath is split into separate modules for the main AES operations. The design is pipelined using registers between rounds so that encryption progresses over multiple clock cycles.

## Project Structure

```text
.
├── AESEncrypt.v       # Main AES-128 encryption datapath
├── AddRoundKey.v      # XOR state with round key
├── KeyGen.v           # AES-128 key expansion
├── MixColumns.v       # MixColumns transformation
├── ShiftRows.v        # ShiftRows transformation
├── SubBytes.v         # Applies the S-box to all state bytes
├── SubTable.v         # AES S-box lookup table
├── Update.v           # Clocked register used between pipeline stages
├── test_AES128.v      # Verilog testbench
└── vitis.c            # Vitis/embedded C program for hardware access
```

## AES-128 Datapath

The implementation follows the standard AES-128 encryption flow.

For the first step, the plaintext is XORed with the original key:

```text
Initial AddRoundKey
        |
        v
     SubBytes
        |
        v
     ShiftRows
        |
        v
    MixColumns
        |
        v
    AddRoundKey
        |
        v
      ... 
        |
        v
     Round 10
        |
        v
    Ciphertext
```

There are 10 AES rounds in total. `MixColumns` is used in rounds 1–9, while the final round skips `MixColumns`, as required by AES.

### Main modules

**`AESEncrypt.v`**

This is the top-level module. It connects all AES operations and places `Update` registers between stages. The module takes a 128-bit plaintext and 128-bit key and produces a 128-bit ciphertext.

**`KeyGen.v`**

Performs AES-128 key expansion. The 128-bit key is divided into four 32-bit words. The last word is rotated, passed through the S-box, XORed with the round constant, and then used to generate the next four words.

**`SubBytes.v` / `SubTable.v`**

`SubBytes` applies the AES S-box independently to all 16 bytes of the state. `SubTable` contains the lookup table used for the substitution.

**`ShiftRows.v`**

Rearranges the bytes of the AES state by shifting each row by its corresponding offset:

- Row 0: no shift
- Row 1: shift by 1 byte
- Row 2: shift by 2 bytes
- Row 3: shift by 3 bytes

**`MixColumns.v`**

Performs the AES MixColumns operation on each of the four columns. The implementation uses the `xtime` function for multiplication by 2 in the AES finite field.

**`AddRoundKey.v`**

The round key is XORed with the current state.

**`Update.v`**

A simple clocked register with an asynchronous reset. It is used to store intermediate results between pipeline stages.

## Simulation

The testbench in `test_AES128.v` checks the implementation with four plaintext values using a 128-bit all-zero key.

The test vectors included in the testbench are:

| Test | Plaintext | Key | Expected Ciphertext |
|---|---|---|---|
| 1 | `4142434445464748494a4b4c4d4e4f50` | `00000000000000000000000000000000` | `61d78258eb1abd6fff479d1dabb6103b` |
| 2 | `00000000000000000000000000000000` | `00000000000000000000000000000000` | `66e94bd4ef8a2c3b884cfa59ca342b2e` |
| 3 | `ffffffffffffffffffffffffffffffff` | `00000000000000000000000000000000` | `3f5b8cc9ea855a0afa7347d23e8d664e` |
| 4 | `0123456789abcdef0123456789abcdef` | `00000000000000000000000000000000` | `27ba3ada4e61bcb03ad82126fe4e0a23` |

The testbench also generates an `aes_waveform.vcd` file, which can be opened in a waveform viewer such as GTKWave.

## Running the Simulation

For example, with Icarus Verilog:

```bash
iverilog -o aes_sim \
    AESEncrypt.v \
    AddRoundKey.v \
    KeyGen.v \
    MixColumns.v \
    ShiftRows.v \
    SubBytes.v \
    SubTable.v \
    Update.v \
    test_AES128.v

vvp aes_sim
```

The testbench prints the plaintext, key, generated ciphertext, expected ciphertext, and whether each test passed.

## Hardware / Vitis

`vitis.c` is used to access the AES hardware through memory-mapped registers.

The base address used by the program is:

```c
Xuint32 *baseaddr = (Xuint32 *)0x43C00000;
```

The program writes the input words and reads the four 32-bit ciphertext words from the corresponding registers. The ciphertext is then printed in 32-bit chunks:

```text
cipher[127:96]
cipher[95:64]
cipher[63:32]
cipher[31:0]
```

The C program also toggles the control register used for reset before sending the input values.

## Notes

This repository is mainly intended as a hardware implementation and study of the AES-128 encryption datapath. The Verilog modules are kept separate so that each AES transformation can be simulated and tested independently.

Before using the design as a cryptographic implementation, the RTL should be verified against additional AES test vectors and checked carefully for synthesis, timing, reset, and interface behavior on the target FPGA platform.
