# Firmware Integration Guide

This repository provides the firmware used to validate your ChampionCHIP processor.

There are two recommended ways to use it:

1. **Simple Mock** — for a quick OpenLane test.
2. **Full Firmware** — for simulation and processor validation required on the Challenge.

---

## 1. Simple Mock — OpenLane Test

For your OpenLane run, you **do not need to synthesize the complete firmware**.

The full firmware contains many instructions and implementing all of them as a large `case` block can generate unnecessary cells.

Instead, create a small Instruction Memory block:

```verilog
module mock_imem (
    input  wire [31:0] i_address,
    output reg  [31:0] o_instruction
);

always @(*) begin
    case (i_address)

        32'h00400000: o_instruction = 32'h00A00293; // addi x5, x0, 10
        32'h00400004: o_instruction = 32'h00500313; // addi x6, x0, 5
        32'h00400008: o_instruction = 32'h006283B3; // add  x7, x5, x6

        default:
            o_instruction = 32'h00000013; // NOP

    endcase
end

endmodule
```

This simple program executes:

```text
x5 = 10
x6 = 5
x7 = x5 + x6
```

Expected result:

```text
x7 = 15
```

---

## 2. Full Firmware — Processor Validation

For functional validation, use the complete `firmware.txt` provided in this repository.

The firmware starts at:

```text
0x00400000
```

Therefore, your processor should start execution at:

```verilog
PC = 32'h0040_0000;
```

### Using the Firmware in ChipInventor Digital

Create a Verilog block to work as your **Instruction Memory (IMEM)**.

The block receives the instruction address from your processor and returns the corresponding instruction:

```verilog
module firmware_memory (
    input  wire [31:0] i_address,
    output reg  [31:0] o_instruction
);

always @(*) begin
    case (i_address)

        32'h00400000: o_instruction = 32'h123452B7;
        32'h00400004: o_instruction = 32'h12345337;
        32'h00400008: o_instruction = 32'h3E629463;
        32'h0040000C: o_instruction = 32'h00001297;
        32'h00400010: o_instruction = 32'h3E028063;
        32'h00400014: o_instruction = 32'h00A00293;
        32'h00400018: o_instruction = 32'hFFD28313;
        32'h0040001C: o_instruction = 32'h00700393;

        // Continue with the remaining firmware instructions

        default:
            o_instruction = 32'h00000013; // NOP

    endcase
end

endmodule
```

> **Important:** The code above contains only the first few instructions as an example. To test the **complete processor**, copy **all address/instruction lines from the provided `firmware.txt`** into the `case` statement of your Firmware IMEM block.

Connect the block to your processor:

```text
Processor Instruction Address
            |
            v
     +---------------+
     | Firmware IMEM |
     +---------------+
            |
            v
    Processor Instruction
```

### Checking the Result

At the end of the firmware execution, register `x4` indicates the result:

```text
x4 = 0x00000000   -> PASS
x4 = 0xFFFFFFFF   -> FAIL
```

Monitor `x4` during your simulation to verify the execution.

> **Remember:** use the **small mock for a simple OpenLane test** and copy the **complete `firmware.txt`** into your IMEM block for full processor validation.
