# 【初階】【LabVIEW】陣列換位

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】陣列換位](https://mcyy23633.blogspot.com/2018/11/labview_70.html)**
**來源：部落格「DR工坊」搬遷。**


同時顯示原陣列、反轉後的陣列（array (last n elements first)）與排序後的陣列（sorted array）。本篇的重點是陣列反轉與排序，方塊圖同時用了反轉與排序兩個陣列函式。

![陣列換位](../images/labview-array-transpose-70.png)

圖 1：前置面板同時顯示原陣列、反轉後的陣列與排序後的陣列；方塊圖以反轉與排序函式處理陣列。

**關鍵字：**陣列反轉、陣列排序

**相關文章：**[數據矩陣排版](data-matrix-layout.md)、[隨機矩陣](random-matrix.md)、[平行矩陣整理](parallel-matrix.md)、[按鈕排列矩陣](button-matrix.md)、[陣列換位（labview_42）](array-transpose-42.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["輸入原陣列"] --> B["反轉陣列：後面的元素排到前面"]
    B --> C["排序陣列"]
    C --> D["同時顯示三個陣列"]
    D --> E["原陣列"]
    D --> F["反轉後的陣列"]
    D --> G["排序後的陣列"]
```

```mermaid
mindmap
  root((陣列換位))
    陣列反轉
      後面的元素排到前面
    陣列排序
      由小到大排序
    顯示
      原陣列
      反轉後的陣列
      排序後的陣列
    LabVIEW 函式
      反轉陣列函式
      排序陣列函式
```

```mermaid
timeline
    title 陣列換位：學習歷程
    section 學習順序
      階段一 : 閱讀範例的前置面板
      階段二 : 觀察反轉與排序的方塊圖
      階段三 : 動手模仿練習
      階段四 : 驗證三個陣列的顯示結果
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
