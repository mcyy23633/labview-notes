# 【初階】【LabVIEW】加法

**原文日期：2018-10-25。原文：[【初階】【LabVIEW】【加法】](https://mcyy23633.blogspot.com/2018/10/labview_25.html)**
**來源：部落格「DR工坊」搬遷。**

最初，自製有加與減的計算機模擬。這軟體打程式的方式就是，包裝好語法參數的小方塊，
互相配合後達成目的的打程式方式，前面對初學者相當友善。

「最初」是指加法是這三篇同日練習中最早的一篇。內文提到「加與減」，但本篇截圖只示範加法（6 + 4 = 10），未示範減法。

![加法 1](../images/labview-addition-1.png)

圖 1：方塊圖：數值與數值 2 經加法方塊相加，輸出為 x+y。

![加法 2](../images/labview-addition-2.png)

圖 2：前置面板：數值 6、數值 2 為 4，x+y 為 10。

下載連結：[Google Drive](https://drive.google.com/open?id=1087Uf8RhgYCCOG_3CcPJHif5vzFu2Nf_)

**相關文章：**[三角函數：XY 邊長求 Z 邊長](trig-function.md)、[乘法](multiplication.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["自製有加與減的計算機模擬"] --> B["輸入數值 6、數值 2 為 4"]
    B --> C["經加法方塊相加"]
    C --> D["前置面板顯示 x+y = 10"]
```

```mermaid
mindmap
  root((加法))
    計算機模擬
      包裝好語法參數的小方塊互相配合
    加法方塊
      數值與數值 2 相加
    輸入
      數值 6
      數值 4
    輸出
      x+y = 10
    圖形化程式
      對初學者友善
```

```mermaid
timeline
    title 加法：學習歷程
    section 學習順序
      階段一 : 加法是三篇同日練習中最早的一篇
      階段二 : 觀察方塊圖的加法方塊
      階段三 : 在前置面板驗證 6 加 4 等於 10
    section 發表
      2018-10-25 : 發表於部落格「DR工坊」
```
