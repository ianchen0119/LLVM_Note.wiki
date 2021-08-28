## Calling convention
Calling convention 定義函式呼叫前後的行為，包含了:
- 哪些暫存器屬於 Callee/Caller Save
- 函式的參數會傳到哪些暫存器上，超過的內容會放在哪
- 如果函式有返回值，需要存入哪個暫存器內

![](https://i.imgur.com/w4b1YLU.png)

再來，是上面提到的 Callee/Caller Save，我們參考 RISC-V Spec 的定義:

![](https://i.imgur.com/fCeQ8nA.png)

- 以 Return Address 為例，當函式 A 呼叫 函式 B 時，函式 A 會將當前的 Return Address 存到 Stack，所以 `ra` 是 **Caller Save**。
- 反之，Stack pointer 會等到 PC 跳到函式 B 後，才更動 `sp` 的位置 (函式 A 的 Stack 位置會存入 Stack 當中)，並且等函式 B 處理完成後，將函式 A 的 Stack 起始點 POP 到 `sp` 上，所以 `sp` 是屬於 **Callee Save**。

## CodeGen Support

![](https://i.imgur.com/xzO5Yms.png)

### Directed Acyclic  (DAG)
![](https://i.imgur.com/8aP6gpM.png)

- 探訪 IR Node 並轉為像是上圖的 DAG Node。
- 有向無環圖

![](https://i.imgur.com/f2OCRXt.png)

## Target Lowering

將 IR 轉為 DAG 後，llvm 會接著進行 Target Lowering。
至於什麼是 Target Lowering，主要就是將對於 Target 平台來說非法的指令轉換成合法的指令，像是:
- 如果 Target 不支援乘法，我們必須使用其他方式將乘法指令轉為相容於 Target 的指令 (Shift 等操作)
- 如果 Target 只支援 32 bits，而指令卻帶有 64 bits 的型別，我們也須將其進行轉換

```cpp
/* llvm/lib/CodeGen/TargetLoweringBase.cpp */
  /// Indicate that the specified operation does not work with the specified
  /// type and indicate what to do about it. Note that VT may refer to either
  /// the type of a result or that of an operand of Op.
  void setOperationAction(unsigned Op, MVT VT,
                          LegalizeAction Action) {
    assert(Op < array_lengthof(OpActions[0]) && "Table isn't big enough!");
    OpActions[(unsigned)VT.SimpleTy][Op] = Action;
  }
```

### Legalize Actions
- Legal
使 Target 支援該運算。
```cpp
setOperationAction(ISD::ADD, MVT::i32, Legal);
```
- Promote
將較小的型別提升成較大的型別。
```cpp
setOperationAction(ISD::ADD, MVT::i8, Promote);
AddPromotedToType(ISD::ADD, MVT::i8, MVT::i32);
```
- Expand
嘗試將不支援的操作以其他操作代替，若不支援則替換成 Library Call。
```cpp
setOperationAction(ISD::MUL, MVT::i32, Expand);
```
- LibCall
轉為 Library Call。
- Custom
使用 LowerOperation hook 進行轉換。
```cpp
setOperationAction(ISD::GlobalAddress, i32, Custom);
```

### 實例分析