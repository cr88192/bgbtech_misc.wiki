Simplistic Register VM
* Registers: 16x 64-bit
** With control registers.
** C0: LR (Program Link Register)
** C1: SP (Stack Pointer)
** C2: PC (Program Counter)
** C3: CT (Constant Table)
* Base Types:
** Int (Integer, 32-bit)
** Float (Stored as a double)
** Pointer (Machine-dependent)
** Vector (Register Pair, 128-bit)
* Intended to run C.

Opcodes, 16/32 2-register forms.
* 00nm  ADDI Rn, Rm
* 01nm  SUBI Rn, Rm
* 02nm  MULI Rn, Rm
* 03nm  ANDI Rn, Rm
* 04nm  ORI Rn, Rm
* 05nm  XORI Rn, Rm
* 06nm  SHLI Rn, Rm
* 07nm  SARI Rn, Rm
* 08nm  ADDF Rn, Rm
* 09nm  SUBF Rn, Rm
* 0Anm  MULF Rn, Rm
* 0Bnm  DIVF Rn, Rm
* 0Cnm  CVTI2F Rn, Rm
* 0Dnm  CVTF2I Rn, Rm
* 0Exx  LDCR CRn, Rm
** Load register into control register.
* 0Fxx  STCR Rn, CRm
** Store control register into register.
* 1nxx  LDC8I Rn, imm8s
* 2nxx  LDCT Rn, idx8
** Load constant from constant-table.

* 30ni  ADDIC Rn, imm4
* 31ni  SUBIC Rn, imm4
* 32ni  MULIC Rn, imm4s

* 34ni  SHLIC1 Rn, imm4 (0..15)
* 35ni  SHLIC1 Rn, imm4 (16..31)
* 34ni  SARIC2 Rn, imm4 (0..15)
* 37ni  SARIC2 Rn, imm4 (16..31)
