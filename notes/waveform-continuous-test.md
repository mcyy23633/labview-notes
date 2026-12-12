# 【初階】【LabVIEW】波形連續測試

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】波形連續測試](https://mcyy23633.blogspot.com/2018/11/labview_22.html)**
**來源：部落格「DR工坊」搬遷。**


以迴圈連續產生正弦波，顯示於 Waveform Chart。

![波形連續測試](../images/labview-waveform.png)

圖 1：前置面板的 Waveform Chart 顯示正弦波，Numeric 為 452；方塊圖以迴圈與 Time Delay 連續產生波形。

**關鍵字：**波形圖、正弦波、迴圈

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["產生波型訊號"] --> B["連續測試"]
    B --> C["顯示波型"]
    C --> B
```

```mermaid
mindmap
  root((波型連續測試))
    波型產生
      波型訊號
    連續執行
      迴圈測試
    測試觀察
      觀察波型變化
    顯示
      波型圖
```

```mermaid
timeline
    title 波型連續測試：學習歷程
    section 學習順序
      階段一 : 閱讀範例截圖
      階段二 : 觀察連續測試的執行方式
      階段三 : 動手模仿練習
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
