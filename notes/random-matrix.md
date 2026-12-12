# 【初階】【LabVIEW】隨機矩陣

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】隨機矩陣](https://mcyy23633.blogspot.com/2018/11/labview_9.html)**
**來源：部落格「DR工坊」搬遷。**


以迴圈產生 0 至 1 的隨機數，組成陣列 Array 3。

![隨機矩陣](../images/labview-random-matrix.png)

圖 1：前置面板的 Array 3 與 0 至 1 的隨機數 0.906266；方塊圖以迴圈產生隨機數填入陣列。

**關鍵字：**隨機數、陣列、迴圈

**相關文章：**[數據矩陣排版](data-matrix-layout.md)、[平行矩陣整理](parallel-matrix.md)、[按鈕排列矩陣](button-matrix.md)、[陣列換位（labview_70）](array-transpose-70.md)、[陣列換位（labview_42）](array-transpose-42.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["產生隨機數"] --> B["組成矩陣"]
    B --> C["顯示隨機矩陣"]
```

```mermaid
mindmap
  root((隨機矩陣))
    隨機數產生
      產生隨機數值
    矩陣組成
      行
      列
    顯示
      隨機矩陣
```

```mermaid
timeline
    title 隨機矩陣：學習歷程
    section 學習順序
      階段一 : 閱讀範例截圖
      階段二 : 觀察隨機矩陣的產生方式
      階段三 : 動手模仿練習
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
