## What's SSA Form

在編譯器的設計中，SSA (Static Single Assignment Form) 是 IR 的特性，每個變數僅被賦值一次。在原始的 IR 中，已存在的變數可被分割成許多不同的版本，在許多教科書當中通常會將舊的變數名稱加上一個下標而成為新的變數名稱，以至於標明每個變數及其不同版本。
在 SSA 中，use-define chain 中:
- 賦值代表 define
- 使用變數代表 use
- 每個僅包含單一元素

### SSA 的用途

SSA 最主要的用途，是藉由簡化變數的特性，來進行簡化及改進編譯器最佳化的結果，像是:
```
y := 1
y := 2
x := y
```
上面的程式中，第一行的 `y := 1` 是沒有意義的，因為 `y` 在第二行就被二度賦值了。
在 SSA 的情況下，上面的程式碼會變成:
```
y1 := 1
y2 := 2
x1 := y2
```

編譯器最佳化的演算法，可以藉由 SSA 的使用，達到以下的改進：

- 常數傳播 （constant propagation）
- 值域傳播（value range propagation）
- 稀疏有條件的常數傳播 （sparse conditional constant propagation）
- 消除無用的程式碼 （dead code elimination）
- 全域數值編號 （global value numbering）
- 消除部分的冗餘 （partial redundancy elimination）
- 強度折減 （strength reduction）
- 暫存器組態 （register allocation）

## What's mem2reg



## Reference
- [LLVM-Clang-Study-Notes](https://llvm-clang-study-notes.readthedocs.io/en/latest/ssa/Mem2Reg.html)
- [靜態單賦值形式](https://zh.wikipedia.org/wiki/%E9%9D%99%E6%80%81%E5%8D%95%E8%B5%8B%E5%80%BC%E5%BD%A2%E5%BC%8F)
- [COSCUP 2016 Day1 R0 0 LLVM框架,由淺入淺](https://www.youtube.com/watch?v=7og5pjTq0kI)