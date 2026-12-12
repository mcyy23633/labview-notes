# 【初階】【LabVIEW】三角函數：XY 邊長求 Z 邊長

**原文日期：2018-10-25。原文：[【初階】【LabVIEW】【三角函數】【XY邊長】求出【Z邊長】](https://mcyy23633.blogspot.com/2018/10/labviewxyz.html)**
**來源：部落格「DR工坊」搬遷。**

接下來挑戰挺有用處的三角函數。

做法是畢氏定理：以 X、Y 兩邊長求斜邊 Z，Z = √(X² + Y²)；圖 2 的前置面板輸入 X = 5、Y = 12，得到 Z = 13。

![三角函數 1](../images/labview-trig-1.png)

圖 1：方塊圖：X、Y 各自平方，相加後開根號，得到 Z。

![三角函數 2](../images/labview-trig-2.png)

圖 2：前置面板：數值 5、數值 2 為 12，結果欄位顯示 13。

下載連結：[Google Drive](https://drive.google.com/open?id=1ZAQXRbAXHugjlSk67qh5ZFzEqBUSX4Sq)

**相關文章：**[加法](addition.md)、[乘法](multiplication.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["輸入 X = 5、Y = 12"] --> B["X、Y 各自平方"]
    B --> C["平方相加"]
    C --> D["開根號得到 Z"]
    D --> E["前置面板顯示 Z = 13"]
```

```mermaid
mindmap
  root((三角函數))
    畢氏定理
      Z 等於 X 平方加 Y 平方再開根號
    輸入
      X = 5
      Y = 12
    計算
      平方
      相加
      開根號
    結果
      Z = 13
    方塊圖
      平方方塊
      加法方塊
      開根號方塊
```

```mermaid
timeline
    title 三角函數：學習歷程
    section 學習順序
      階段一 : 先做加法練習
      階段二 : 用畢氏定理求斜邊
      階段三 : 輸入 5 與 12 驗證得到 13
    section 發表
      2018-10-25 : 發表於部落格「DR工坊」
```
