# RTCでLoRa+Arduinoの起動時間の制御

## ピンアサインなどは以下を参照
- [RTC](https://github.com/kadu0922/arduino/wiki/RTC)
- [LoRa](https://github.com/kadu0922/arduino/wiki/LoRa)

![](https://i.imgur.com/ltiprGB.png)

## 配線上のピンアサイン
**送受信両方**
arduino | Lora
-- | --
GND | GND
5V | 2
5V | 13
D12 |  16 (SW_INT)
D4 | 8
D5 | 9
D13 | 24

arduino |  RTC
-- | --
GND | 4(VSS)
5V | 8(VDD)
SCL |  6(SCL)
SDA | 5(SDA)
D12 |  16 (SW_INT)
D2 | 3(INT)

