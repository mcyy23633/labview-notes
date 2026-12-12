# 【初階】【LabVIEW】LabVIEW 連接 ARDUINO

**原文日期：2018-11-18。原文：[【初階】【LebVIEW】【LebVIEW連接ARDUINO】【使用範例】](https://mcyy23633.blogspot.com/2018/11/lebviewlebviewarduino.html)**
**來源：部落格「DR工坊」搬遷，內容為 Luo 原文。**

LabVIEW 連接 Arduino，用 8 顆 LED 做範本：LabVIEW 傳字元 `1`–`8` 過去，
對應的 LED 就亮，傳 `c` 全部熄滅。LED 接在腳位 22–29。

> 圖片待補：原文的 LabVIEW 截圖存在 Google Keep，公開下載需要登入，正在想辦法取回。
> 原圖連結：[Google Keep 原圖](https://keep.google.com/u/0/media/v2/1KHZuCLsbcWf0lwO6Cyj4z0z8-ZCdcMfdAqgm0YQmO9yTkcMEGtFYH-Xq43u5a3c/13NTor2hX0Di8PqcNbyWANr9O1GQi3O91UrTFjcClc7Yeni6FG9GmBoqECtGqoeE?accept=image/gif,image/jpeg,image/jpg,image/png,image/webp,audio/aac&sz=1920)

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
