# 【初階】【LabVIEW】讀取段落原理

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】讀取段落原理](https://mcyy23633.blogspot.com/2018/11/labview_43.html)**
**來源：部落格「DR工坊」搬遷。**


從「Vol:111.3V.Current:2.5A.frequency:59.6Hz.」讀出電壓、電流與頻率三個數值。

![讀取段落原理](../images/labview-read-paragraph.png)

圖 1：方塊圖以比對子字串解析段落，讀出 111.3、2.5 與 59.6 三個數值。

**關鍵字：**段落讀取、子字串比對、字串轉數值

**相關文章：**[文字串疊加＋讀取文字＋指定顯示](string-concat-read-display.md)

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["讀取段落"] --> B["解析段落內容"]
    B --> C["顯示讀取結果"]
```

```mermaid
mindmap
  root((讀取段落原理))
    段落讀取
      讀取文字段落
    文字處理
      解析段落內容
    顯示
      顯示讀取結果
```

```mermaid
timeline
    title 讀取段落原理：學習歷程
    section 學習順序
      階段一 : 閱讀範例截圖
      階段二 : 觀察段落讀取方式
      階段三 : 動手模仿練習
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
