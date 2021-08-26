筆者先前在研究 RISC-V 架構時參考了很多 Jim 前輩的[文章](https://tclin914.github.io/3ad6268d/)，網站中有提到他預計會撰寫 **30 個 patch 教你學會 LLVM 編譯器後端移植：以 RISC-V為例**一文，後來才發現該主題已經在 2018 年的 COSCUP [議程](https://coscup.org/2018/programs/llvm-risc-v/)中討論過了。為此，我會以該議程為基礎學習 LLVM 的相關知識並寫成筆記，希望對大家有幫助。

## 相關資訊
- [LLVM Programmer’s Manual](https://llvm.org/docs/ProgrammersManual.html)
- [llvm basic porting for risc v](https://www.slideshare.net/ssusera6674e/llvm-basic-porting-for-risc-v)
- [LLVM 總是打開你的心：從電玩模擬器看編譯器應用實例](https://www.slideshare.net/jserv/nes-llvm)
- [COSCUP 2016 - LLVM 框架、由淺入淺](https://www.slideshare.net/hydai/coscup2016-llvm)

## Basic

- [LLVM 介紹](https://github.com/ianchen0119/LLVM_Note/wiki/LLVM-INTRO)
- [使用 LLVM 編譯可執行檔](./LLVM_HelloWorld)

## Optimizer
- [mem2reg](./mem2reg)

## Back-end
研究 llvm for RISC-V platform 的 Patch 來了解開發者是如何讓 llvm 專案支援 RISC-V 的後端。
- [0005-RISCV-Add-basic-RISCV-InstrFormats-InstrInfo-Registe.patch](./Patch5)
- [0013-RISCV-Initial-codegen-support-for-ALU-operations.patch](./Patch13)