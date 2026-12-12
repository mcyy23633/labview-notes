# 【初階】【LabVIEW】按鈕排列矩陣

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】按鈕排列矩陣](https://mcyy23633.blogspot.com/2018/11/labview_18.html)**
**來源：部落格「DR工坊」搬遷。**


將七個 OK 按鈕排成陣列，找出被按下的按鈕在陣列中的索引。

![按鈕排列矩陣](../images/labview-button-matrix.png)

圖 1：前置面板的七個 OK 按鈕陣列與 index of element（圖中為 -1，表示尚未按下任何按鈕）。

**關鍵字：**按鈕陣列、元素索引、布林陣列

**相關文章：**[數據矩陣排版](data-matrix-layout.md)、[隨機矩陣](random-matrix.md)、[平行矩陣整理](parallel-matrix.md)、[陣列換位（labview_70）](array-transpose-70.md)、[陣列換位（labview_42）](array-transpose-42.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["七個 OK 按鈕排成陣列"] --> B["等待按鈕被按下"]
    B --> C{"有按鈕被按下？"}
    C -->|"是"| D["找出被按下的按鈕在陣列中的索引"]
    C -->|"否"| E["index of element 顯示 -1"]
    D --> F["顯示按下的按鈕索引"]
```

```mermaid
mindmap
  root((按鈕排列矩陣))
    按鈕陣列
      七個 OK 按鈕
    元素索引
      index of element
      未按下時為 -1
    布林陣列
      按鈕開關狀態
    顯示
      被按下的按鈕索引
```

```mermaid
timeline
    title 按鈕排列矩陣：學習歷程
    section 學習順序
      階段一 : 閱讀範例的前置面板
      階段二 : 觀察按鈕陣列與索引的關係
      階段三 : 動手模仿練習
      階段四 : 按下按鈕驗證索引顯示
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
