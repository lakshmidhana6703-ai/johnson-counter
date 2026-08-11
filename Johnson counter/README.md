# Johnson Counter (Verilog)

## 📌 Description

A Johnson counter (twisted ring counter) is a shift register where the inverted output of the last flip-flop is fed back to the first.

## ⚙️ Features

* 4-bit Johnson Counter
* Synchronous design using clock
* Reset functionality included
* Simple and beginner-friendly Verilog project

## 🧠 Working

The counter shifts bits and feeds back the inverted first bit:

```
q <= {~q[0], q[3:1]};
```

## ▶️ Output Sequence

```
0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 → repeat
```

## 🧪 Simulation

* Testbench included
* Run using ModelSim / Icarus Verilog / Vivado

## 🚀 How to Run

1. Compile:

   ```
   iverilog johnson_counter.v johnson_counter_tb.v
   ```
2. Run:

   ```
   vvp a.out
   ```

## 📁 Files

* `johnson_counter.v` → Main module
* `johnson_counter_tb.v` → Testbench
* `README.md` → Documentation

## 👨‍💻 Author

Your Name
thasmia
