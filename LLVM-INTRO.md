LLVM 是一套編譯器基礎設施專案，為自由軟體，以 C++ 開發，它包含了一系列模組化的編譯器元件和工具鏈，用來開發編譯器的前端和後端。它是為了任意一種程式語言而寫成的程式，利用虛擬技術創造出編譯時期、鏈結時期、執行時期以及「閒置時期」的最佳化。
該專案最初由 Swift 之父 - Chris Lattner 打造，LLVM 起初是 Low Level Virtual Machine 的縮寫，不過隨著時間的發展，它已經演化成一套編譯器基礎設施專案 (The LLVM Compiler Infrastructure)。想當然的，Low Level Virtual Machine 也就不再是 LLVM 的代名詞。

## LLVM 的大架構

![](https://i.imgur.com/U9MBGyG.png)

LLVM 可以被拆分成三大部分:
- Front-end
解析開發者所撰寫的程式碼，經過 LLVM 前端分析後會變成類似於語法樹的結構 (IR)。
- Optimizer
負責尋找程式邏輯中有沒有可以簡化來提升執行速度的可能，並改良邏輯 (例如刪除 a = a + 0 這種無意義的指令)。
- Back-end
將 Optimizer 產出的內容生成機械碼，舉例: 若想要讓 LLVM 可以編譯出在 RISC-V 平台上執行的 Machine Code，我們就需要針對後端定義 RISC-V 的詳細資訊 (指令集、暫存器、elf format、各類型指令的資料格式與行為...等)。

## IR
![](https://i.imgur.com/N9RvRVP.png)

一個 LLVM Pass 的 input 是 LLVM IR，output 是經過 Optimizer 最佳化後產生的 LLVM IR。每個 LLVM Pass 都只會做一項改良（例如直接使用 register 中的值來做計算，而省下 memory 存取次數），而實際要編譯語言的時候，我們就可以依照語言與用途的特性，挑選適合的 LLVM Pass 來裝載。

> 還有一點是，LLVM 包含了主流平台的 LLVM IR interpreter（或 JIT Compiler），也就是說，任何 LLVM 上的語言，可以是編譯語言（整份原始程式碼翻成 LLVM IR 並最佳化後，再編譯出機器語言執行），又同時也能用直譯的方式執行（一句一句把原始程式碼翻成 LLVM IR 並馬上拿來跑）！
Cling 就是基於這個架構做出來的 Interactive C++ Interpreter（類似 Ruby 的 irb、Python 的 Python Shell，是個在開發時測試 C++ 語法的方便工具）。


## Reference
- [編譯器 LLVM 淺淺玩](https://medium.com/@zetavg/%E7%B7%A8%E8%AD%AF%E5%99%A8-llvm-%E6%B7%BA%E6%B7%BA%E7%8E%A9-42a58c7a7309)