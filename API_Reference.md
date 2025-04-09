# リファレンス

---
[Open](#Open)  
[Close](#Close)  
[Write](#Write)  
[SetCallbackUpdateFunction](#SetCallbackUpdateFunction)  
[SetOriginMode](#SetOriginMode)  
[GetOriginMode](#GetOriginMode)  
[SetAxisProcessingMode](#SetAxisProcessingMode)  
[GetAxisProcessingMode](#GetAxisProcessingMode)  
[SetSpeedGainMode](#SetSpeedGainMode)  
[GetSpeedGainMode](#GetSpeedGainMode)  
[GetAppCode](#GetAppCode)  
[GetWIZMOSerialNumber](#GetWIZMOSerialNumber)  
[GetState](#GetState)  
[GetWIZMOStatus](#GetWIZMOStatus)  
[GetWIZMODevice](#GetWIZMODevice)  
[GetVersion](#GetVersion)  
[IsRunning](#IsRunning)  
[GetStatusEXT4](#GetStatusEXT4)

---
# WIZMODataPacket 構造体
**メソッド名**  
_simvr_data_packet ー WIZMO Data packet（データパケット）  
**Ｃ言語記述**  
WIZMODataPacket packet;  
packet.axis[0] = 0.0f;  
packet.axis[1] = 0.0f;  
...  
　
**メンバ名**  
| 型 | 名前 | 説明 |
|-----------|-----------|:------------|
| float |axis[WIZMODATA_AXIS_SIZE]  | 軸位置[配列]:0.0～1.0 |
| float | speedAxis[WIZMODATA_AXIS_SIZE] | 軸速度[配列]:0.0～1.0 |
| float | accelAxis | 軸加速度レート:0.0～1.0 |
| float | roll | ロール:-1.0～1.0 |
| float | pitch | ピッチ:-1.0～1.0 |
| float | yaw | ヨー:-1.0～1.0 |
| float | heave | ヒーブ:-1.0～1.0 |
| float | sway | スウェイ:-1.0～1.0 |
| float | surge | サージ:-1.0～1.0 |
| float | rotationMotionRatio | 回転モーション比率:0.0～1.0 |
| float | gravityMotionRatio | Gモーション比率:0.0～1.0 |
| int | commandSendCount | コマンド送信回数 |
| char | command[256] | コマンド送信文字列 

---
# WIZMO クラス

**メソッド名**
#### Open
**Ｃ言語記述**  
void Open(const char* appCode);  
void Open(const char* appCode, const char* assign);  
**引数**  
appCode　　アプリコード  
assign　　シリアル番号でデバイスを指定  
**説明**  
WIZMOをオープンし動作可能モードにする  

---
**メソッド名**
#### Close  
**Ｃ言語記述**  
void Close();  
**引数**  
無し  
**説明**  
WIZMOを閉じる

---
**メソッド名**
#### Write  
**Ｃ言語記述**  
int Write(const WIZMODataPacket* packet);  
**引数**  
packet　　パケット  
**説明**  
アクチュエータ制御にパケットの書き込み送信  

---
**メソッド名**
#### SetCallbackUpdateFunction
**Ｃ言語記述**  
void SetCallbackUpdateFunction(void(*func)());  
**引数**  
func　　呼び出す関数  
**説明**  
コールバック関数メソッド  
	
---
**メソッド名**
#### SetOriginMode
**Ｃ言語記述**  
void SetOriginMode(bool value);  
**引数**  
value　　モードON or OFF  
**説明**  
乗降モード設定	

---
**メソッド名**
#### GetOriginMode
**Ｃ言語記述**  
bool GetOriginMode();  
**引数**  
無し  
**説明**  
現在の乗降モード取得
	
---
**メソッド名**
#### SetAxisProcessingMode
**Ｃ言語記述**  
void SetAxisProcessingMode(bool value);  
**引数**  
value　　モードON or OFF  
**説明**  
軸プロセスモード設定（自動計算）

---
**メソッド名**
#### GetAxisProcessingMode
**Ｃ言語記述**  
bool GetAxisProcessingMode();  
**引数**  
無し  
**説明**  
現在の軸プロセスモードを取得

---
**メソッド名**
#### SetSpeedGainMode
**Ｃ言語記述**  
void SetSpeedGainMode(WIZMOSpeedGain value);  
**引数**  
value　　ゲインモード一覧(WIZMOSpeedGain)  
**説明**  
速度ゲインモード設定

---		
**メソッド名**
#### GetSpeedGainMode
**Ｃ言語記述**  
WIZMOSpeedGain GetSpeedGainMode();  
**引数**  
無し  
**説明**  
現在の速度ゲインモードを取得
	
---		
**メソッド名**
#### GetAppCode
**Ｃ言語記述**  
const char* GetAppCode() const;  
**引数**  
無し  
**説明**  
現在接続されているアプリコードを取得

---		
**メソッド名**
#### GetWIZMOSerialNumber
**Ｃ言語記述**  
const char* GetWIZMOSerialNumber() const;  
**引数**  
無し  
**説明**  
現在接続されているシリアル番号を取得

---		
**メソッド名**
#### State GetState
**Ｃ言語記述**
State GetState();
**引数**  
無し  
**説明**  
デバイスの状態を取得

---		
**メソッド名**
#### GetWIZMOStatus
**Ｃ言語記述**  
bool GetWIZMOStatus();  
**引数**  
無し  
**説明**  
ライブラリが動作中かどうか	

---		
**メソッド名**
#### GetWIZMODevice  
**Ｃ言語記述**  
WIZMODevice GetWIZMODevice();  
**引数**  
無し  
**説明**  
接続されているデバイスの種類を取得

---	
**メソッド名**
#### GetVersion  
**Ｃ言語記述**  
const char* GetVersion() const;  
**引数**  
無し  
**説明**  
ライブラリのバージョンを取得

---	
**メソッド名**
#### IsRunning
**Ｃ言語記述**  
bool IsRunning() const;  
**引数**  
無し  
**説明**  
デバイスが動作中かどうかを返す

---	
**メソッド名**
#### GetStatusEXT4
**Ｃ言語記述**  
int GetStatusEXT4() const;  
**引数**  
無し  
**説明**  
外部データを取得

---		