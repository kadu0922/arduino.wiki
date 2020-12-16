# LoRa + Arudino
- LoRaモジュールをArduinoを使って設定値を書き込む
- [code](https://github.com/kadu0922/arduino/blob/master/LoraSerial_1/LoraSerial_1.ino)
## 設定
# 設定値
設定内容 | シリアル通信
-- | --
ノード種別設定 | Coordinator
帯域幅 | 250
拡散率設定 | 12
無線チャンネル設定 | 1
PAN   ネットワークアドレス設定 | 0002
自ノードネットワークアドレス設定 | 0012
送信先ノードネットワークアドレス設定 | 1012
Acknowledge   使用設定 | OFF
受信電波強度(RSSI)付与設定  | ON
動作モード設定 | Config
UART   転送速度 | 115200
自動送信間隔設定 | 5
自動送信データ設定 | 1234567890(10個)

# 配線図
![](https://user-images.githubusercontent.com/31153352/100974550-c78da680-357f-11eb-82dc-f14cdb263b1c.png)
# 接続ポート表
Arduino | ES920LR
-- | --
Arduino | ES920LR 
GND | GND
拡散率設定 | 12
無線チャンネル設定 | 1
PAN   ネットワークアドレス設定 | 0002
自ノードネットワークアドレス設定 | 0012
送信先ノードネットワークアドレス設定 | 1012
Acknowledge   使用設定 | OFF
受信電波強度(RSSI)付与設定  | ON
動作モード設定 | Config
UART   転送速度 | 115200
自動送信間隔設定 | 5
自動送信データ設定 | 1234567890(10個)
# 配線上の注意点
- ES920LRをTera Termなどで捜査したならArduinoと一度切り離す必要がある
- **ES920EBをUSB_PではなくBATTにする**
![image](https://user-images.githubusercontent.com/31153352/100983830-345b6d80-358d-11eb-840e-bfcf381fb30c.png)

## 参考サイト
- [ArduinoでLoRaを動かす](https://ta2mi.hatenablog.com/entry/2019/10/07/171134)
