# 【中階】【LabVIEW】數據矩陣排版

**原文日期：2018-11-18。原文：[【中階】【LabVIEW】數據矩陣排版](https://mcyy23633.blogspot.com/2018/11/labview_51.html)**
**來源：部落格「DR工坊」搬遷。**


以迴圈產生 0 至 88 的 9 列 10 行二維陣列，並取出子陣列排版顯示。

![數據矩陣排版](../images/labview-data-matrix.png)

圖 1：前置面板的 Array（0–88）、subarray 與 subarray 2，以及方塊圖中的迴圈排版。

**關鍵字：**二維陣列、子陣列、迴圈

**相關文章：**[隨機矩陣](random-matrix.md)、[平行矩陣整理](parallel-matrix.md)、[按鈕排列矩陣](button-matrix.md)、[陣列換位（labview_70）](array-transpose-70.md)、[陣列換位（labview_42）](array-transpose-42.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["輸入數據"] --> B["整理為矩陣形式"]
    B --> C["排版對齊行列"]
    C --> D["顯示排版後的矩陣"]
```

```mermaid
mindmap
  root((數據矩陣排版))
    數據輸入
      多筆數據
    矩陣結構
      行
      列
    排版
      對齊
      順序
    顯示
      排版後的矩陣
```

```mermaid
timeline
    title 數據矩陣排版：學習歷程
    section 學習順序
      階段一 : 閱讀範例截圖
      階段二 : 觀察矩陣的排版方式
      階段三 : 動手模仿練習
      階段四 : 驗證排版結果
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
