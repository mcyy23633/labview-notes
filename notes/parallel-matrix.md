# 【初階】【LabVIEW】平行矩陣整理

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】平行矩陣整理](https://mcyy23633.blogspot.com/2018/11/labview_34.html)**
**來源：部落格「DR工坊」搬遷。**


以 index 與 index 2 從陣列取出元素，並顯示陣列大小與輸出陣列。

![平行矩陣整理](../images/labview-parallel-matrix.png)

圖 1：前置面板的 array、index、index 2、size(s)、element 與 output array；方塊圖以索引取出陣列元素。

**關鍵字：**陣列索引、陣列大小、輸出陣列

**相關文章：**[數據矩陣排版](data-matrix-layout.md)、[隨機矩陣](random-matrix.md)、[按鈕排列矩陣](button-matrix.md)、[陣列換位（labview_70）](array-transpose-70.md)、[陣列換位（labview_42）](array-transpose-42.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["輸入陣列"] --> B["指定 index 與 index 2"]
    B --> C["以索引取出陣列元素"]
    C --> D["顯示陣列大小"]
    C --> E["顯示輸出陣列"]
```

```mermaid
mindmap
  root((平行矩陣整理))
    陣列索引
      index
      index 2
    取出元素
      element
    陣列大小
      size
    輸出陣列
      output array
    前置面板
      array
      index
      element
```

```mermaid
timeline
    title 平行矩陣整理：學習歷程
    section 學習順序
      階段一 : 閱讀範例的前置面板
      階段二 : 觀察以索引取出元素的方式
      階段三 : 動手模仿練習
      階段四 : 驗證陣列大小與輸出陣列
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
