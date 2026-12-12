# 【初階】【LabVIEW】陣列換位

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】陣列換位](https://mcyy23633.blogspot.com/2018/11/labview_42.html)**
**來源：部落格「DR工坊」搬遷。**


以 length 與 index 3 從陣列刪除一段子集，分別顯示刪除後的陣列與被刪除的部分。本篇的重點是刪除陣列子集，方塊圖用了刪除陣列元素的函式。

![陣列換位](../images/labview-array-transpose-42.png)

圖 1：前置面板的 Array 3、刪除子集後的陣列（array w/ subset deleted）與被刪除的部分（deleted portion）。

**關鍵字：**刪除子集、陣列索引、陣列長度

**相關文章：**[數據矩陣排版](data-matrix-layout.md)、[隨機矩陣](random-matrix.md)、[平行矩陣整理](parallel-matrix.md)、[按鈕排列矩陣](button-matrix.md)、[陣列換位（labview_70）](array-transpose-70.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["輸入原陣列"] --> B["指定 length 與 index 3"]
    B --> C["從陣列刪除一段子集"]
    C --> D["顯示刪除後的陣列"]
    C --> E["顯示被刪除的部分"]
```

```mermaid
mindmap
  root((陣列換位))
    刪除子集
      刪除陣列元素的函式
    陣列索引
      index 3
    陣列長度
      length
    顯示
      刪除後的陣列
      被刪除的部分
```

```mermaid
timeline
    title 陣列換位：學習歷程
    section 學習順序
      階段一 : 閱讀範例的前置面板
      階段二 : 觀察刪除子集的方塊圖
      階段三 : 動手模仿練習
      階段四 : 驗證刪除後與被刪除的陣列
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
