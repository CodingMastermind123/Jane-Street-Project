# 32-day plan: Jane Street protocol emulator ASIC

Competition: https://blog.janestreet.com/protocol-emulator-asic-competition/

Goal: a tiny reprogrammable CPU whose instructions read and write pins and count cycles, so UART, SPI and I2C run as programs instead of fixed hardware. UART comes first, SPI is the stretch, I2C is a bonus.

Deadline: 11:59pm AoE on Jan 18, 2027 (that is 5:59am Central on Jan 19). We submit on Jan 17.

## Roles

- **A: Core.** The CPU in Verilog. Owns the core design and decides design disputes.
- **B: Toolchain.** The assembler and the protocol programs (mostly Python and assembly).
- **C: Verification.** Tests, the chip build flow, and docs. Helps A if A gets blocked.

## Milestones

| Date | Milestone |
|---|---|
| Dec 22 | Freeze the instruction set |
| Jan 4 | Real design through the chip flow |
| Jan 11 | Feature freeze |
| Jan 17 | Submit |

## Timeline

| Dates | A: Core | B: Toolchain | C: Verification |
|---|---|---|---|
| Dec 17-21 | Learn FSMs and CPU basics | Learn UART, SPI, I2C timing | Get empty template through the GDS flow (done Dec 18) |
| Dec 22-28 | Core in sim: fetch, decode, pin and wait instructions | Assembler v0, first UART TX program | Testbench for UART TX in sim |
| Dec 29-Jan 4 | Cycle-exact timing, branches, fit the area | UART RX and SPI programs (cut next) | Real design through chip flow, start gate-level sim |
| Jan 5-11 | Fix bugs, close gaps SPI and I2C expose | I2C program, example programs (cut first) | Test per protocol, gate-level sim |
| Jan 12-17 | Instruction set docs, final fixes | Toolchain docs, examples | Verification write-up, AI-use note, optional demo video |

C is away Dec 24-29.

## If we fall behind, cut in this order

1. I2C
2. SPI
3. UART RX

UART TX alone with a clean design and a real verification write-up still counts. The judges said fewer protocols with strong architecture and verification can be competitive.

## Working rules

- A full chip build (the gds workflow) takes about 75 minutes. Do not push small changes to `main` casually.
- If a commit cannot affect the chip (README, docs, this plan), put `[skip ci]` in the commit message.
- Tests, docs and gds should all stay green on `main`.
