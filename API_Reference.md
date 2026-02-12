# WIZMO C++ API リファレンス

## 目次

### 定数
- [WIZMODATA_AXIS_SIZE](#wizmodata_axis_size)
- [WIZMO_SDKVERSION](#wizmo_sdkversion)

### 列挙型
- [State](#state)
- [WIZMODevice](#wizmodevice)
- [WIZMOSpeedGain](#wizmospeedgain)

### 構造体
- [WIZMODataPacket](#wizmodatapacket-構造体)

### グローバル関数
- [DefaultWIZMOPacket](#defaultwizmopacket)

### WIZMO クラス
- [WIZMO (コンストラクタ)](#wizmo-コンストラクタ) / [~WIZMO (デストラクタ)](#wizmo-デストラクタ)
- [Open](#open) / [Close](#close) / [Write](#write)
- [SetCallbackUpdateFunction](#setcallbackupdatefunction)
- [SetOriginMode](#setoriginmode) / [GetOriginMode](#getoriginmode)
- [SetAxisProcessingMode](#setaxisprocessingmode) / [GetAxisProcessingMode](#getaxisprocessingmode)
- [SetSpeedGainMode](#setspeedgainmode) / [GetSpeedGainMode](#getspeedgainmode)
- [GetAppCode](#getappcode) / [GetWIZMOSerialNumber](#getwizmoserialnumber)
- [GetState](#getstate) / [GetWIZMOStatus](#getwizmostatus) / [GetWIZMODevice](#getwizmodevice)
- [GetVersion](#getversion) / [IsRunning](#isrunning)
- [GetStatusEXT4](#getstatusext4)

---

## 定数
### WIZMODATA_AXIS_SIZE
```cpp
const int WIZMODATA_AXIS_SIZE = 6;
```
WIZMOシリーズ 最大の軸配列（`axis[]`, `speedAxis[]`）のサイズを定義する定数。

### WIZMO_SDKVERSION

```cpp
#define WIZMO_SDKVERSION "XX.XX"
```

SDK のバージョン文字列。

---

## 列挙型

### State

デバイスの状態を表す列挙型。`GetState()` の戻り値として使用される。

```cpp
enum class State
{
    CanNotFindUsb = 0,    // USB 未接続
    CanNotFindWizmo,      // WIZMO 未接続
    CanNotCalibration,    // キャリブレーション起動失敗
    TimeoutCalibration,   // キャリブレーション中の失敗
    ShutDownActuator,     // アクチュエータ停止
    CanNotCertificate,    // 認証失敗

    Initial,              // 初期状態
    Running,              // 動作中
    StopActuator,         // アクチュエータ一部停止
    CalibrationRetry,     // キャリブレーション再設定
};
```

| 値 | 説明 |
|---|---|
| `CanNotFindUsb` | USB デバイスが見つからない |
| `CanNotFindWizmo` | WIZMO デバイスが見つからない |
| `CanNotCalibration` | キャリブレーションの起動に失敗 |
| `TimeoutCalibration` | キャリブレーション中にタイムアウトで失敗 |
| `ShutDownActuator` | アクチュエータが停止した |
| `CanNotCertificate` | ライセンス認証に失敗 |
| `Initial` | 初期状態（起動直後） |
| `Running` | 正常動作中 |
| `StopActuator` | アクチュエータの一部が停止 |
| `CalibrationRetry` | キャリブレーションの再設定中 |

### WIZMODevice

接続されているデバイスの種類を表す列挙型。`GetWIZMODevice()` の戻り値として使用される。

```cpp
enum class WIZMODevice {
    NONE = 0,
    SIMVR4DOF,
    SIMVR6DOF,
    SIMVR6DOF_MASSIVE,
    SIMVRDRIVEX,
    ANTSEAT,
    SIMVRMASSIVE_KV,
    SIMVR2DOF_KV,
    SIMVR2DOF,
    SIMVRKICKBOARD_KV,
};
```

| 値 | 説明 |
|---|---|
| `NONE` | デバイス未接続 |
| `SIMVR4DOF` | SIMVR 4DOF |
| `SIMVR6DOF` | SIMVR 6DOF |
| `SIMVR6DOF_MASSIVE` | SIMVR 6DOF MASSIVE |
| `SIMVRDRIVEX` | SIMVR DRiVe-X |
| `ANTSEAT` | ANTSEAT |
| `SIMVRMASSIVE_KV` | SIMVR MASSIVE (KV) |
| `SIMVR2DOF_KV` | SIMVR 2DOF (KV) |
| `SIMVR2DOF` | SIMVR 2DOF |
| `SIMVRKICKBOARD_KV` | SIMVR KICKBOARD (KV) |

### WIZMOSpeedGain

速度ゲインモードを表す列挙型。`SetSpeedGainMode()` / `GetSpeedGainMode()` で使用される。

```cpp
enum class WIZMOSpeedGain {
    SPEEDGAIN_MODE_NORMAL = 0,   // ノーマル速度ゲイン（全軸固定速度設定）
    SPEEDGAIN_MODE_VARIABLE,     // 可変速度ゲイン（追従速度モード）
    SPEEDGAIN_MODE_MANUAL,       // マニュアル速度ゲイン（軸別の速度設定）
};
```

| 値 | 説明 |
|---|---|
| `SPEEDGAIN_MODE_NORMAL` | ノーマル速度ゲイン — 全軸を固定速度で制御 |
| `SPEEDGAIN_MODE_VARIABLE` | 可変速度ゲイン — 追従速度モードで自動調整 |
| `SPEEDGAIN_MODE_MANUAL` | マニュアル速度ゲイン — 軸ごとに個別の速度を設定 |

---

## WIZMODataPacket 構造体

アクチュエータへ送信するデータパケット。`Write()` の引数として使用する。

**型名:** `_simvr_data_packet`（typedef: `WIZMODataPacket`）

```cpp
WIZMODataPacket packet = DefaultWIZMOPacket(); // デフォルト値で初期化
packet.roll  = 0.5f;
packet.pitch = -0.3f;
```

### メンバ一覧

#### 軸オペレーション

| 型 | メンバ名 | 範囲 | 説明 |
|---|---|---|---|
| `float` | `axis[WIZMODATA_AXIS_SIZE]` | 0.0 ～ 1.0 | 軸位置（6軸分の配列） |

#### 軸速度・加速度オペレーション

| 型 | メンバ名 | 範囲 | 説明 |
|---|---|---|---|
| `float` | `speedAxis[WIZMODATA_AXIS_SIZE]` | 0.0 ～ 1.0 | 軸速度（6軸分の配列） |
| `float` | `accelAxis` | 0.0 ～ 1.0 | 軸加速度レート |

#### 軸プロセッシング（モーションデータ）

| 型 | メンバ名 | 範囲 | 説明 |
|---|---|---|---|
| `float` | `roll` | -1.0 ～ 1.0 | ロール（左右の傾き） |
| `float` | `pitch` | -1.0 ～ 1.0 | ピッチ（前後の傾き） |
| `float` | `yaw` | -1.0 ～ 1.0 | ヨー（水平回転） |
| `float` | `heave` | -1.0 ～ 1.0 | ヒーブ（上下動） |
| `float` | `sway` | -1.0 ～ 1.0 | スウェイ（左右動） |
| `float` | `surge` | -1.0 ～ 1.0 | サージ（前後動） |

#### レシオ（比率設定）

| 型 | メンバ名 | 範囲 | 説明 |
|---|---|---|---|
| `float` | `rotationMotionRatio` | 0.0 ～ 1.0 | 回転モーション比率 |
| `float` | `gravityMotionRatio` | 0.0 ～ 1.0 | G モーション比率 |

#### コマンド

| 型 | メンバ名 | 説明 |
|---|---|---|
| `int` | `commandSendCount` | コマンド送信回数 |
| `char` | `command[256]` | コマンド送信文字列 |

---

## グローバル関数

### DefaultWIZMOPacket

```cpp
WIZMODataPacket DefaultWIZMOPacket();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WIZMODataPacket` — デフォルト値で初期化されたパケット |
| **説明** | 全メンバがデフォルト値に設定された `WIZMODataPacket` を返す。パケットの初期化に使用する。 |

---

## WIZMO クラス

### WIZMO (コンストラクタ)

```cpp
WIZMO();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **説明** | WIZMO オブジェクトを構築する。使用前に `Open()` を呼び出す必要がある。 |

### ~WIZMO (デストラクタ)

```cpp
~WIZMO();
```

| 項目 | 内容 |
|---|---|
| **説明** | WIZMO オブジェクトを破棄し、リソースを解放する。 |

---

### Open

```cpp
void Open(const char* appCode);
void Open(const char* appCode, const char* assign);
```

| 項目 | 内容 |
|---|---|
| **引数** | `appCode` — アプリケーションコード |
| | `assign` — シリアル番号でデバイスを指定（オーバーロード版） |
| **戻り値** | なし |
| **説明** | WIZMO をオープンし、動作可能モードにする。複数台のデバイスが接続されている場合は、`assign` にシリアル番号を指定して対象デバイスを特定できる。 |

### Close

```cpp
void Close();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | なし |
| **説明** | WIZMO を閉じ、接続を終了する。 |

### Write

```cpp
int Write(const WIZMODataPacket* packet);
```

| 項目 | 内容 |
|---|---|
| **引数** | `packet` — 送信するデータパケットへのポインタ |
| **戻り値** | `int` |
| **説明** | アクチュエータ制御のためにパケットを書き込み送信する。 |

---

### SetCallbackUpdateFunction

```cpp
void SetCallbackUpdateFunction(void(*func)());
```

| 項目 | 内容 |
|---|---|
| **引数** | `func` — コールバックとして呼び出す関数ポインタ |
| **戻り値** | なし |
| **説明** | 更新時に呼び出されるコールバック関数を設定する。 |

---

### SetOriginMode

```cpp
void SetOriginMode(bool value);
```

| 項目 | 内容 |
|---|---|
| **引数** | `value` — `true` で ON、`false` で OFF |
| **戻り値** | なし |
| **説明** | 乗降モードを設定する。ON にすると原点位置（乗降可能な状態）へ移動する。 |

### GetOriginMode

```cpp
bool GetOriginMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — 現在の乗降モード状態 |
| **説明** | 現在の乗降モードの ON/OFF を取得する。 |

---

### SetAxisProcessingMode

```cpp
void SetAxisProcessingMode(bool value);
```

| 項目 | 内容 |
|---|---|
| **引数** | `value` — `true` で ON、`false` で OFF |
| **戻り値** | なし |
| **説明** | 軸プロセスモード（自動計算）を設定する。ON にすると、`roll` / `pitch` / `yaw` / `heave` / `sway` / `surge` の値から `axis[]` が自動計算される。 |

### GetAxisProcessingMode

```cpp
bool GetAxisProcessingMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — 現在の軸プロセスモード状態 |
| **説明** | 現在の軸プロセスモードの ON/OFF を取得する。 |

---

### SetSpeedGainMode

```cpp
void SetSpeedGainMode(WIZMOSpeedGain value);
```

| 項目 | 内容 |
|---|---|
| **引数** | `value` — 速度ゲインモード（[WIZMOSpeedGain](#wizmospeedgain) を参照） |
| **戻り値** | なし |
| **説明** | 速度ゲインモードを設定する。 |

### GetSpeedGainMode

```cpp
WIZMOSpeedGain GetSpeedGainMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WIZMOSpeedGain` — 現在の速度ゲインモード |
| **説明** | 現在の速度ゲインモードを取得する。 |

---

### GetAppCode

```cpp
const char* GetAppCode() const;
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `const char*` — アプリケーションコード文字列 |
| **説明** | 現在接続されているアプリケーションコードを取得する。 |

### GetWIZMOSerialNumber

```cpp
const char* GetWIZMOSerialNumber() const;
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `const char*` — シリアル番号文字列 |
| **説明** | 現在接続されているデバイスのシリアル番号を取得する。 |

---

### GetState

```cpp
State GetState();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `State` — デバイスの状態（[State](#state) を参照） |
| **説明** | デバイスの現在の状態を取得する。 |

### GetWIZMOStatus

```cpp
bool GetWIZMOStatus();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — ライブラリが動作中なら `true` |
| **説明** | ライブラリが動作中かどうかを取得する。 |

### GetWIZMODevice

```cpp
WIZMODevice GetWIZMODevice();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WIZMODevice` — デバイスの種類（[WIZMODevice](#wizmodevice) を参照） |
| **説明** | 接続されているデバイスの種類を取得する。 |

### GetVersion

```cpp
const char* GetVersion() const;
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `const char*` — バージョン文字列 |
| **説明** | ライブラリのバージョンを取得する。 |

### IsRunning

```cpp
bool IsRunning() const;
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — デバイスが動作中なら `true` |
| **説明** | デバイスが動作中かどうかを返す。 |

---

### GetStatusEXT4

```cpp
int GetStatusEXT4() const;
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `int` — 外部データ値 |
| **説明** | 外部データ（EXT4）を取得する。 |