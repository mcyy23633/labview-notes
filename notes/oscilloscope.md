# 【初階】【LabVIEW】示波器

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】示波器](https://mcyy23633.blogspot.com/2018/11/labview.html)**
**來源：部落格「DR工坊」搬遷。**


以正弦波同時示範 Waveform Chart 與 Waveform Graph 兩種波形顯示方式。

![示波器](../images/labview-oscilloscope.png)

圖 1：前置面板的 Waveform Chart 與 Waveform Graph 同時顯示正弦波；方塊圖以迴圈產生波形。

**關鍵字：**示波器、波形圖、波形表、正弦波

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["以迴圈產生正弦波"] --> B["Waveform Chart 顯示波形"]
    A --> C["Waveform Graph 顯示波形"]
    B --> D["比較兩種波形顯示方式"]
    C --> D
```

```mermaid
mindmap
  root((示波器))
    正弦波
      以迴圈產生波形
    Waveform Chart
      波形表
    Waveform Graph
      波形圖
    比較
      兩種顯示方式同時呈現
```

```mermaid
timeline
    title 示波器：學習歷程
    section 學習順序
      階段一 : 閱讀範例的前置面板
      階段二 : 觀察迴圈產生正弦波的方式
      階段三 : 比較 Waveform Chart 與 Graph
      階段四 : 動手模仿練習
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
