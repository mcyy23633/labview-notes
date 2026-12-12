# 【初階】【LabVIEW】LabVIEW 連接 Arduino

**原文日期：2018-11-18。原文：[【初階】【LabVIEW】【LabVIEW連接Arduino】【使用範例】](https://mcyy23633.blogspot.com/2018/11/lebviewlebviewarduino.html)**
**來源：部落格「DR工坊」搬遷。**

## 摘要

LabVIEW 經序列埠（Serial）傳送字元給 Arduino，控制接在腳位（pin）22–29 的 8 顆 LED：傳字元 `1`–`8` 點亮對應的 LED，傳 `c` 全部熄滅。

**關鍵字：**LabVIEW、Arduino、序列埠（Serial）、LED、腳位（pin）

## 背景／動機

LabVIEW 可以支援 Arduino 這類硬體，本篇以 8 顆 LED 為範本，練習從 LabVIEW 經序列埠傳送字元，控制 Arduino 腳位輸出。

LabVIEW 連接 Arduino，用 8 顆 LED 做範本：LabVIEW 傳字元 `1`–`8` 過去，
對應的 LED 就亮，傳 `c` 全部熄滅。LED 接在腳位 22–29。

![LabVIEW 連接 Arduino 方塊圖](../images/labview-arduino.png)

圖 1：LabVIEW 方塊圖（1030_LabVIEW.vi），以 VISA 序列埠 COM4、傳輸速率 9600 連接 Arduino，傳送字元控制 LED。

## Arduino 程式碼（8 顆 LED 範本）

```cpp
unsigned readbyte;
byte led1= 22;
byte led2= 23;
byte led3= 24;
byte led4= 25;
byte led5= 26;
byte led6= 27;
byte led7= 28;
byte led8= 29;

void setup() {
 // put your setup code here, to run once:
 Serial.begin(9600);
 pinMode(led1,OUTPUT);
 pinMode(led2,OUTPUT);
 pinMode(led3,OUTPUT);
 pinMode(led4,OUTPUT);
 pinMode(led5,OUTPUT);
 pinMode(led6,OUTPUT);
 pinMode(led7,OUTPUT);
 pinMode(led8,OUTPUT);
}
void loop() {
 if(Serial.available())
 {
 readbyte=Serial.read();
 switch(readbyte){
 case '1':
 digitalWrite(led1,HIGH);
 break;
 case '2':
 digitalWrite(led2,HIGH);
 break;
 case '3':
 digitalWrite(led3,HIGH);
 break;
 case '4':
 digitalWrite(led4,HIGH);
 break;
 case '5':
 digitalWrite(led5,HIGH);
 break;
 case '6':
 digitalWrite(led6,HIGH);
 break;
 case '7':
 digitalWrite(led7,HIGH);
 break;
 case '8':
 digitalWrite(led8,HIGH);
 break;
 case 'c':
 digitalWrite(led1,LOW);
 digitalWrite(led2,LOW);
 digitalWrite(led3,LOW);
 digitalWrite(led4,LOW);
 digitalWrite(led5,LOW);
 digitalWrite(led6,LOW);
 digitalWrite(led7,LOW);
 digitalWrite(led8,LOW);
}
}
}
```

註：程式中 `readbyte` 宣告為 `unsigned`，而 `Serial.read()` 的回傳值為 `int`（無資料時為 -1），兩者型別並不一致；本程式先以 `Serial.available()` 確認有資料才讀取，實務上仍可運作。2018 年原文程式碼維持不變。

## 小結

本篇完成 LabVIEW 經序列埠控制 Arduino 的基本範例：LabVIEW 傳一個字元，Arduino 就點亮對應的 LED 或全部熄滅，傳輸速率 9600，LED 接在腳位 22–29。

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["開始"] --> B["設定 LED 腳位 22 至 29 為輸出"]
    B --> C["開啟序列埠 9600"]
    C --> D["等待 LabVIEW 傳送字元"]
    D --> E{"收到字元"}
    E -->|"1 至 8"| F["點亮對應編號的 LED"]
    E -->|"c"| G["全部 LED 熄滅"]
    F --> D
    G --> D
```

```mermaid
mindmap
  root((LabVIEW 連接 Arduino))
    硬體連接
      8 顆 LED
      腳位 22 至 29
    序列通訊
      傳輸速率 9600
      檢查是否有資料
      讀取一個字元
    字元對應
      字元 1 至 8
        點亮對應 LED
      字元 c
        全部 LED 熄滅
    Arduino 程式
      setup
        設定腳位為輸出
      loop
        等待字元並判斷
```

```mermaid
timeline
    title LabVIEW 連接 Arduino：製作與發表
    section 製作步驟
      接線 : LED 接上腳位 22 至 29
      撰寫程式 : 開啟序列埠 9600 並設定腳位為輸出
      傳送測試 : LabVIEW 傳送字元 1 至 8 點亮對應 LED
      全部熄滅 : 傳送字元 c 關閉全部 LED
    section 發表
      2018-11-18 : 發表於部落格「DR工坊」
```
