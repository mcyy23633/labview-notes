# 【初階】【LabVIEW】這程式到底是多厲害

**原文日期：2018-10-25。原文：[【初階】【LabVIEW】【這程式到底是多厲害】](https://mcyy23633.blogspot.com/2018/10/labview.html)**
**來源：部落格「DR工坊」搬遷。**

小弟我正在學 LabVIEW。

我相信身為一個專業的，動不動就想做發明，最愛做實驗的小朋友們，的研究生，
一定要學會使用的必殺武器。

因為剛接觸的時候，你就可以接觸到自己打造人機介面，人機介面可以做啥？
他可以模擬示波器螢幕、按鈕、用轉的控制輪、程式界面等等，
幾乎想不到他有什麼「無法模擬」的東西，就算沒你要的零件，你可以快速自己打造。

如果多拉A夢可以撈出拿出各種法寶的神奇內褲袋子，
這軟體就是可以【支援、開發】出，所有設備的軟體。

對身為 Maker，我必須學會這套軟體，成為優秀又專業的工具人工程師，
創造出最人性化，可以自己使用，也可以用在別人身上的神奇商品。

沒錯，他可以支援各種硬體，小朋友也可以一起開發的 Arduino 也在他支援範圍。

相關練習：[LabVIEW 連接 Arduino](arduino-8-leds.md)。

目前最強大的開發小電腦 Raspberry Pi 也是完美支援，
不管是內用還是外帶外面開發，或者安裝在裡面。

這是 MyRIO，我畢業大概會馬上去買，這台真的很貴，
身為窮窮的研究生，戶頭常常有一千沒一千，
所以藉由學校管道借來練習的，他可以完美支援 LabVIEW，來實驗與開發各種模擬實戰。

## 小結

以上是我用的設備，此文章對於想升學的學弟妹一些建議，
這軟體真的要好好摸看看，門檻雖然高，但是只要真的會了，你簡直無所不能，還可以出去接案子。

![LabVIEW 介紹 1](../images/labview-intro-1.png)

圖 1：LabVIEW 的加法函式圖示。

![LabVIEW 介紹 2](../images/labview-intro-2.png)

圖 2：以 Waveform Chart 與 Waveform Graph 顯示正弦波的示波器範例（與〈示波器〉一文為同一畫面）。

![LabVIEW 介紹 3](../images/labview-intro-3.jpg)

圖 3：NI PXI 量測硬體與螢幕上的 LabVIEW 程式。

![LabVIEW 介紹 4](../images/labview-intro-4.jpg)

圖 4：在工作檯前動手實驗的手繪插圖。

![LabVIEW 介紹 5](../images/labview-intro-5.jpg)

圖 5：Arduino 光敏電阻接線圖與讀取光強度的 LabVIEW 方塊圖。

![LabVIEW 介紹 6](../images/labview-intro-6.jpg)

圖 6：Raspberry Pi 2 點亮 LED 的 Blink 範例前置面板（RPI2 Main.vi）。

![LabVIEW 介紹 7](../images/labview-intro-7.jpg)

圖 7：NI myRIO 開箱照片。

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["想做發明、做實驗"] --> B["認識 LabVIEW"]
    B --> C["打造自己的人機介面"]
    C --> D["模擬示波器螢幕、按鈕、控制輪與程式界面"]
    D --> E["支援各種硬體"]
    E --> F["Arduino、Raspberry Pi、myRIO"]
    F --> G["做出自己用、別人也能用的商品"]
```

```mermaid
mindmap
  root((這程式到底是多厲害))
    人機介面
      模擬示波器螢幕
      按鈕
      控制輪
      程式界面
    支援硬體
      Arduino
      Raspberry Pi
      NI myRIO
      NI PXI
    快速打造
      沒有的零件可以自己做
    學習動機
      Maker 的必殺武器
      做出人性化的商品
```

```mermaid
timeline
    title 認識 LabVIEW：學習歷程
    section 學習順序
      階段一 : 認識 LabVIEW 與人機介面
      階段二 : 看示波器與加法函式的範例
      階段三 : 認識支援的硬體
    section 發表
      2018-10-25 : 發表於部落格「DR工坊」
```
