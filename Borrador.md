# RV32I: Lista completa de instrucciones

| Instruccion           | Tipo |Funcionamiento           |
|-----------------------|------|-------------------------|
| lui rd, imm20         | U    | rd = imm << 12)         |
| auipc rd, imm20       | U    | rd = pc + (imm << 12)   |
| addi rd, rs1, imm12   | I    | rd = rs1 + ext(imm12)   |
| slti rd, rs1,imm12    | I    | rd = rs1 < ext(imm12)   |
| sltiu rd, rs1, imm12  | I    | rd = rs1 < ext(imm12)   |
| xori rd, rs1, imm     | I    | rd = rs1 ^ ext(imm12)   |








# Recursos

* Ensamblador RISCV On-line: https://riscvasm.lucasteske.dev/#
* Curso de arquitecrura, que usan el RARs (Inglés): https://cass-kul.github.io/
* Control and Status registers: https://five-embeddev.com/quickref/csrs.html
* Instrucciones RISCV: https://msyksphinz-self.github.io/riscv-isadoc/html/rvi.html

🚧 TODO 🚧