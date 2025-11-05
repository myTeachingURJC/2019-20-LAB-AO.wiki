# RV32I: Lista completa de instrucciones

|    | Instruccion           | Tipo |Funcionamiento           |
|----|-----------------------|------|-------------------------|
| 1  | lui rd, imm20         | U    | rd = imm << 12)         |
| 2  | auipc rd, imm20       | U    | rd = pc + (imm << 12)   |
|──  |──────────             |──    |──────────────           |
| 3  | addi rd, rs1, imm12   | I    | rd = rs1 + ext(imm12)   |
| 4  | slti rd, rs1,imm12    | I    | rd = rs1 < ext(imm12)   |
| 5  | sltiu rd, rs1, imm12  | I    | rd = rs1 < ext(imm12)   |
| 6  | xori rd, rs1, imm12   | I    | rd = rs1 ^ ext(imm12)   |
| 7  | ori rd,rs1,imm        | I    | rd = rs1 | ext(imm12)   |
| 8  | andi rd,rs1,imm       | I    | rd = rs1 & ext(imm12)   |
| 9  | slli rd,rs1,shamt     | I    | rd = rs1 << shamt       |
| 10 | srli rd,rs1,shamt     | I    | rd = rs1 >>u shamt      |
| 11 | srai rd,rs1,shamt     | I    | rd = rs1 >>s shamt      |
|──  |──────────             |──    |──────────────           |
| 12 | add rd,rs1,rs2        | R    | rd = rs1 + rs2          |
| 13 | sub rd,rs1,rs2        | R    | rd = rs1 - rs2          |
| 14 | sll rd,rs1,rs2        | R    | rd = rs1 << rs2         |
| 15 | slt rd,rs1,rs2        | R    | rd = rs1 <s rs2         |
| 16 | sltu rd,rs1,rs2       | R    | rd = rs1 <u rs2         |
| 17 | xor rd,rs1,rs2        | R    | rd = rs1 ^ rs2          |
| 18 | srl rd,rs1,rs2        | R    | rd = rs1 >>u rs2        |
| 19 | sra rd,rs1,rs2        | R    | rd = rs1 >>s rs2        |
| 20 | or rd,rs1,rs2         | R    | rd = rs1 | rs2          |
| 21 | and rd,rs1,rs2        | R    | rd = rs1 & rs2          |
|──  |──────────             |──    |──────────────           |
| 22 | lb rd,offset(rs1)     | L    | rd = ext(M[rs1 + ext(offset)]) |
| 23 | lh rd,offset(rs1)     | L    | rd = ext(M[rs1 + ext(offset)]) |
| 24 | lw rd,offset(rs1)     | L    | rd = ext(M[rs1 + ext(offset)]) |
| 25 | lbu rd,offset(rs1)    | L    | rd = M[rs1 + ext(offset)])     |
| 26 | lhu rd,offset(rs1)    | L    | rd = M[rs1 + ext(offset)])     |
|──  |──────────             |──    |──────────────           |
| 27 | sb rs2,offset(rs1)    | S    | M[rs1 + ext(offset)] = x[rs2] |
| 28 | sh rs2,offset(rs1)    | S    | M[rs1 + ext(offset)] = x[rs2] |
| 29 | sw rs2,offset(rs1)    | S    | M[rs1 + ext(offset)] = x[rs2] |
|──  |──────────             |──    |──────────────           |
| 30 | jal rd,offset         | J    | rd = pc+4; pc = pc + ext(offset)  |
| 31 | jalr rd,rs1,offset    | J    | rd = pc+4; pc = rs1 + ext(offset) |
|──  |──────────             |──    |──────────────           |
| 32 | beq rs1,rs2,offset    | B    | if (rs1 == rs2) pc = pc + ext(offset) |
| 33 | bne rs1,rs2,offset    | B    | if (rs1 != rs2) pc = pc + ext(offset) |
| 34 | blt rs1,rs2,offset    | B    | if (rs1 < rs2) pc = pc + ext(offset) |
| 35 | bge rs1,rs2,offset    | B    | if (rs1 >= rs2) pc = pc + ext(offset) |
| 36 | bltu rs1,rs2,offset   | B    | if (rs1 < rs2) pc = pc + ext(offset) |
| 37 | bgeu rs1,rs2,offset   | B    | if (rs1 >= rs2) pc = pc + ext(offset) |


# Recursos

* Ensamblador RISCV On-line: https://riscvasm.lucasteske.dev/#
* Curso de arquitecrura, que usan el RARs (Inglés): https://cass-kul.github.io/
* Control and Status registers: https://five-embeddev.com/quickref/csrs.html
* Instrucciones RISCV: https://msyksphinz-self.github.io/riscv-isadoc/html/rvi.html
* RISC-V assembler reference: https://michaeljclark.github.io/asm.html


🚧 TODO 🚧