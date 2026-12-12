# 【初階】【LabVIEW】乘法

**原文日期：2018-10-25。原文：[【初階】【LabVIEW】【乘法】](https://mcyy23633.blogspot.com/2018/10/labview_39.html)**
**來源：部落格「DR工坊」搬遷。**

接下來重新練習一次。你會知道把三角形的方塊替換掉，算的方法會有變。

做法是把[三角函數：XY 邊長求 Z 邊長](trig-function.md)練習的畢氏定理方塊換成乘法方塊，輸入 3 與 4，得到 12。

![乘法 1](../images/labview-multiplication-1.png)

圖 1：方塊圖：兩個數值輸入經乘法方塊得到結果。

![乘法 2](../images/labview-multiplication-2.png)

圖 2：前置面板：數值 3、數值 2 為 4，結果為 12（輸出欄位沿用加法練習的「x+y」標籤）。

下載連結：[Google Drive](https://drive.google.com/open?id=176QsClnfSLLlvUzSTn84Xfa2TSYUJajO)

**相關文章：**[加法](addition.md)、[三角函數：XY 邊長求 Z 邊長](trig-function.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["沿用三角函數練習"] --> B["把畢氏定理方塊換成乘法方塊"]
    B --> C["輸入 3 與 4"]
    C --> D["相乘得到 12"]
    D --> E["前置面板顯示結果 12"]
```

```mermaid
mindmap
  root((乘法))
    替換方塊
      畢氏定理方塊
      乘法方塊
    輸入
      數值 3
      數值 4
    計算
      相乘
    結果
      12
    前置面板
      輸出欄位沿用加法練習的 x+y 標籤
```

```mermaid
timeline
    title 乘法：學習歷程
    section 學習順序
      階段一 : 先做加法練習
      階段二 : 再做三角函數練習
      階段三 : 換成乘法方塊驗證得到 12
    section 發表
      2018-10-25 : 發表於部落格「DR工坊」
```
