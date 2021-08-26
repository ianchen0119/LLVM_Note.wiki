## What's TableGen

TableGen 為 llvm 專案中一個重要的模組，它能幫助開發者更快速的維護 Domain-specific info，像是:
1. 描述 Target Machine 的相關訊息
2. 程式語言的相關訊息

此外，TableGen 的主要功能就是讀取一個 `.td` 檔案並解析它，解析完成後會輸出成不同的目標檔案，像是: C++ 語法的 `.inc` 檔案。
至於 TD 檔案的資訊如下:
- 一種類似於 C++ 的描述語言
- 副檔名為 `.td` (Target Description)

## 實例解析

以 [riscv-llvm](https://github.com/lowRISC/riscv-llvm) 專案為例，該專案集合了多個 Patch，目標是讓 llvm 支持 RISC-V Platform。

![](https://i.imgur.com/OnosGTP.png)

我們觀察專案內的第五個 Patch - [0005-RISCV-Add-basic-RISCV-InstrFormats-InstrInfo-Registe.patch](https://github.com/lowRISC/riscv-llvm/blob/master/0005-RISCV-Add-basic-RISCV-InstrFormats-InstrInfo-Registe.patch) 來看可以發現它針對了以下部分進行擴充:
- `+++ b/lib/Target/RISCV/RISCV.td`
參考 sifive 的 [riscv-llvm](https://github.com/sifive/riscv-llvm/blob/dev/llvm/lib/Target/RISCV/RISCV.td) 可以得知，RISCV.td 主要彙整了其他的子目標檔案，像是:
1. Registers, [calling conventions](https://zh.wikipedia.org/wiki/%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A), instruction descriptions.
2. Named operands for CSR instructions.
3. RISC-V processors supported.
4. Define the RISC-V target.
```
def RISCVInstrInfo : InstrInfo {
  let guessInstructionProperties = 0;
}

def RISCVAsmParser : AsmParser {
  let ShouldEmitMatchRegisterAltName = 1;
  let AllowDuplicateRegisterNames = 1;
}

def RISCVAsmWriter : AsmWriter {
  int PassSubtarget = 1;
}

def RISCV : Target {
  let InstructionSet = RISCVInstrInfo;
  let AssemblyParsers = [RISCVAsmParser];
  let AssemblyWriters = [RISCVAsmWriter];
  let AllowRegisterRenaming = 1;
}
```
5. RISC-V subtarget features and instruction predicates.
```
def FeatureStdExtM
    : SubtargetFeature<"m", "HasStdExtM", "true",
                       "'M' (Integer Multiplication and Division)">;
def HasStdExtM : Predicate<"Subtarget->hasStdExtM()">,
                           AssemblerPredicate<"FeatureStdExtM">;

def FeatureStdExtA
    : SubtargetFeature<"a", "HasStdExtA", "true",
                       "'A' (Atomic Instructions)">;
def HasStdExtA : Predicate<"Subtarget->hasStdExtA()">,
                           AssemblerPredicate<"FeatureStdExtA">;

def FeatureStdExtF
    : SubtargetFeature<"f", "HasStdExtF", "true",
                       "'F' (Single-Precision Floating-Point)">;
def HasStdExtF : Predicate<"Subtarget->hasStdExtF()">,
                           AssemblerPredicate<"FeatureStdExtF">;
// ...
```
- `+++ b/lib/Target/RISCV/RISCVInstrFormats.td`
定義了各個 Type 的指令格式:
```
class RVInstR<bits<7> funct7, bits<3> funct3, RISCVOpcode opcode, dag outs,
              dag ins, string opcodestr, string argstr>
    : RVInst<outs, ins, opcodestr, argstr, [], InstFormatR> {
  bits<5> rs2;
  bits<5> rs1;
  bits<5> rd;

  let Inst{31-25} = funct7;
  let Inst{24-20} = rs2;
  let Inst{19-15} = rs1;
  let Inst{14-12} = funct3;
  let Inst{11-7} = rd;
  let Opcode = opcode.Value;
}
```
- `+++ b/lib/Target/RISCV/RISCVInstrInfo.td`
以 [RV32**M**](https://github.com/sifive/riscv-llvm/blob/dev/llvm/lib/Target/RISCV/RISCVInstrInfoM.td) 為例:
```
//===----------------------------------------------------------------------===//
// Instructions
//===----------------------------------------------------------------------===//

let Predicates = [HasStdExtM] in {
def MUL     : ALU_rr<0b0000001, 0b000, "mul">;
def MULH    : ALU_rr<0b0000001, 0b001, "mulh">;
def MULHSU  : ALU_rr<0b0000001, 0b010, "mulhsu">;
def MULHU   : ALU_rr<0b0000001, 0b011, "mulhu">;
def DIV     : ALU_rr<0b0000001, 0b100, "div">;
def DIVU    : ALU_rr<0b0000001, 0b101, "divu">;
def REM     : ALU_rr<0b0000001, 0b110, "rem">;
def REMU    : ALU_rr<0b0000001, 0b111, "remu">;
} // Predicates = [HasStdExtM]

let Predicates = [HasStdExtM, IsRV64] in {
def MULW    : ALUW_rr<0b0000001, 0b000, "mulw">;
def DIVW    : ALUW_rr<0b0000001, 0b100, "divw">;
def DIVUW   : ALUW_rr<0b0000001, 0b101, "divuw">;
def REMW    : ALUW_rr<0b0000001, 0b110, "remw">;
def REMUW   : ALUW_rr<0b0000001, 0b111, "remuw">;
} // Predicates = [HasStdExtM, IsRV64]
```

- `+++ b/lib/Target/RISCV/RISCVRegisterInfo.td`
定義暫存器資訊:
```
let Namespace = "RISCV" in {
class RISCVReg<bits<5> Enc, string n, list<string> alt = []> : Register<n> {
  let HWEncoding{4-0} = Enc;
  let AltNames = alt;
}

class RISCVReg32<bits<5> Enc, string n, list<string> alt = []> : Register<n> {
  let HWEncoding{4-0} = Enc;
  let AltNames = alt;
}
// ...
let RegAltNameIndices = [ABIRegAltName] in {
  def X0  : RISCVReg<0, "x0", ["zero"]>, DwarfRegNum<[0]>;
  let CostPerUse = 1 in {
  def X1  : RISCVReg<1, "x1", ["ra"]>, DwarfRegNum<[1]>;
  def X2  : RISCVReg<2, "x2", ["sp"]>, DwarfRegNum<[2]>;
  def X3  : RISCVReg<3, "x3", ["gp"]>, DwarfRegNum<[3]>;
  def X4  : RISCVReg<4, "x4", ["tp"]>, DwarfRegNum<[4]>;
  def X5  : RISCVReg<5, "x5", ["t0"]>, DwarfRegNum<[5]>;
  def X6  : RISCVReg<6, "x6", ["t1"]>, DwarfRegNum<[6]>;
  def X7  : RISCVReg<7, "x7", ["t2"]>, DwarfRegNum<[7]>;
  }
  def X8  : RISCVReg<8, "x8", ["s0"]>, DwarfRegNum<[8]>;
  def X9  : RISCVReg<9, "x9", ["s1"]>, DwarfRegNum<[9]>;
  def X10 : RISCVReg<10,"x10", ["a0"]>, DwarfRegNum<[10]>;
  def X11 : RISCVReg<11,"x11", ["a1"]>, DwarfRegNum<[11]>;
  def X12 : RISCVReg<12,"x12", ["a2"]>, DwarfRegNum<[12]>;
  def X13 : RISCVReg<13,"x13", ["a3"]>, DwarfRegNum<[13]>;
  def X14 : RISCVReg<14,"x14", ["a4"]>, DwarfRegNum<[14]>;
  def X15 : RISCVReg<15,"x15", ["a5"]>, DwarfRegNum<[15]>;
  let CostPerUse = 1 in {
  def X16 : RISCVReg<16,"x16", ["a6"]>, DwarfRegNum<[16]>;
  def X17 : RISCVReg<17,"x17", ["a7"]>, DwarfRegNum<[17]>;
  def X18 : RISCVReg<18,"x18", ["s2"]>, DwarfRegNum<[18]>;
  def X19 : RISCVReg<19,"x19", ["s3"]>, DwarfRegNum<[19]>;
  def X20 : RISCVReg<20,"x20", ["s4"]>, DwarfRegNum<[20]>;
  def X21 : RISCVReg<21,"x21", ["s5"]>, DwarfRegNum<[21]>;
  def X22 : RISCVReg<22,"x22", ["s6"]>, DwarfRegNum<[22]>;
  def X23 : RISCVReg<23,"x23", ["s7"]>, DwarfRegNum<[23]>;
  def X24 : RISCVReg<24,"x24", ["s8"]>, DwarfRegNum<[24]>;
  def X25 : RISCVReg<25,"x25", ["s9"]>, DwarfRegNum<[25]>;
  def X26 : RISCVReg<26,"x26", ["s10"]>, DwarfRegNum<[26]>;
  def X27 : RISCVReg<27,"x27", ["s11"]>, DwarfRegNum<[27]>;
  def X28 : RISCVReg<28,"x28", ["t3"]>, DwarfRegNum<[28]>;
  def X29 : RISCVReg<29,"x29", ["t4"]>, DwarfRegNum<[29]>;
  def X30 : RISCVReg<30,"x30", ["t5"]>, DwarfRegNum<[30]>;
  def X31 : RISCVReg<31,"x31", ["t6"]>, DwarfRegNum<[31]>;
  }
}
```

## TableGen 基本操作
### print register
```
llvm-tblgen RISCV.td -print-enums -class=Register
```
該命令要求 llvm-tblgen 處理 RISCV 架構下的 td 檔案，並印出其中所有暫存器類別中 enum 值的列表信息。

### print instruction
```
llvm-tblgen RISCV.td -print-enums -class=Instruction
```
該命令要求 llvm-tblgen 處理 RISCV 架構下的 td 檔案，並印出其中所有指令類別中 enum 值的列表信息。

### Help
```sh
llvm-tblgen -help
```

## Reference

- [有关于 TableGen 的简单介绍](https://zhuanlan.zhihu.com/p/141265959)
- [sifive 的 riscv-llvm 專案](https://github.com/sifive/riscv-llvm/blob/dev/llvm/lib/Target/RISCV/RISCV.td)
- [30 個 patch 教你學會 LLVM 編譯器後端移植：以 RISC-V 為例](https://coscup.org/2018/programs/llvm-risc-v/)