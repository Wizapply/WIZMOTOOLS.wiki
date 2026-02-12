# WIZMO C# API リファレンス
---

## 目次

### 列挙型

- [WizmoState](#wizmostate)
- [WizmoDevice](#wizmodevice)
- [WizmoSpeedGain](#wizmospeedgain)

### クラス

- [wizmoPacket](#wizmopacket-クラス)

### WIZMO クラス

- [コンストラクタ](#コンストラクタ)
- [Starter](#starter) / [Close](#close)
- [PacketUpdate](#packetupdate)
- [SimplePoseUpdate](#simpleposeupdate)
- [SimpleMotionRatioUpdate](#simplemotionratioupdate)
- [SimpleMotionSpeedUpdate](#simplemotionspeedupdate) / [SimpleMotionPowerUpdate](#simplemotionpowerupdate)
- [SetOriginMode](#setoriginmode) / [GetOriginMode](#getoriginmode)
- [SetAxisProcessingMode](#setaxisprocessingmode) / [GetAxisProcessingMode](#getaxisprocessingmode)
- [SetSpeedGainMode](#setspeedgainmode) / [GetSpeedGainMode](#getspeedgainmode)
- [GetAppCode](#getappcode) / [GetSerialNumber](#getserialnumber)
- [GetStatus](#getstatus) / [GetSystemStatus](#getsystemstatus) / [IsRunning](#isrunning)
- [GetDevice](#getdevice) / [GetVersion](#getversion) / [GetStatusEXT4](#getstatusext4)
- [UpdateBackLog](#updatebacklog)

### 非推奨メソッド

- [SetVariableGainMode](#setvariablegainmode-非推奨) / [GetVariableGainMode](#getvariablegainmode-非推奨)

### 付録

- [C++ API との対応表](#c-api-との対応表)

---

## 列挙型

### WizmoState

デバイスの状態を表す列挙型。`GetStatus()` の戻り値として使用される。

```csharp
public enum WizmoState : int
{
    CanNotFindUsb      = 0,  // USB 未接続
    CanNotFindWizmo    = 1,  // WIZMO 未接続
    CanNotCalibration  = 2,  // キャリブレーション起動失敗
    TimeoutCalibration = 3,  // キャリブレーション中の失敗
    ShutDownActuator   = 4,  // アクチュエータ停止
    CanNotCertificate  = 5,  // 認証失敗
    Initial            = 6,  // 初期状態
    Running            = 7,  // 動作中
    StopActuator       = 8,  // アクチュエータ一部停止
    CalibrationRetry   = 9,  // キャリブレーション再設定
}
```

| 値 | 名前 | 説明 |
|---|---|---|
| 0 | `CanNotFindUsb` | USB デバイスが見つからない |
| 1 | `CanNotFindWizmo` | WIZMO デバイスが見つからない |
| 2 | `CanNotCalibration` | キャリブレーションの起動に失敗 |
| 3 | `TimeoutCalibration` | キャリブレーション中にタイムアウトで失敗 |
| 4 | `ShutDownActuator` | アクチュエータが停止した |
| 5 | `CanNotCertificate` | ライセンス認証に失敗 |
| 6 | `Initial` | 初期状態（起動直後） |
| 7 | `Running` | 正常動作中 |
| 8 | `StopActuator` | アクチュエータの一部が停止 |
| 9 | `CalibrationRetry` | キャリブレーションの再設定中 |

### WizmoDevice

接続されているデバイスの種類を表す列挙型。`GetDevice()` の戻り値として使用される。

```csharp
public enum WizmoDevice : int
{
    NONE              = 0,
    SIMVR4DOF         = 1,
    SIMVR6DOF         = 2,
    SIMVR6DOF_MASSIVE = 3,
    SIMVRDRIVEX       = 4,
    ANTSEAT           = 5,
    SIMVRMASSIVE_KV   = 6,
    SIMVR2DOF_KV      = 7,
    SIMVR2DOF         = 8,
    SIMVRKICKBOARD_KV = 9,
}
```

| 値 | 名前 | 説明 |
|---|---|---|
| 0 | `NONE` | デバイス未接続 |
| 1 | `SIMVR4DOF` | SIMVR 4DOF |
| 2 | `SIMVR6DOF` | SIMVR 6DOF |
| 3 | `SIMVR6DOF_MASSIVE` | SIMVR 6DOF MASSIVE |
| 4 | `SIMVRDRIVEX` | DRiVe-X |
| 5 | `ANTSEAT` | ANTSEAT |
| 6 | `SIMVRMASSIVE_KV` | SIMVR MASSIVE (KV) |
| 7 | `SIMVR2DOF_KV` | SIMVR 2DOF (KV) |
| 8 | `SIMVR2DOF` | SIMVR 2DOF |
| 9 | `SIMVRKICKBOARD_KV` | SIMVR KICKBOARD (KV) |

### WizmoSpeedGain

速度ゲインモードを表す列挙型。`SetSpeedGainMode()` / `GetSpeedGainMode()` で使用される。

```csharp
public enum WizmoSpeedGain : int
{
    Normal   = 0,  // ノーマル速度ゲイン（全軸固定速度設定）
    Variable = 1,  // 可変速度ゲイン（追従速度モード）
    Manual   = 2,  // マニュアル速度ゲイン（軸別の速度設定）
}
```

| 値 | 名前 | 説明 |
|---|---|---|
| 0 | `Normal` | ノーマル速度ゲイン — 全軸を固定速度で制御 |
| 1 | `Variable` | 可変速度ゲイン — 追従速度モードで自動調整 |
| 2 | `Manual` | マニュアル速度ゲイン — 軸ごとに個別の速度を設定 |

---

## wizmoPacket クラス

アクチュエータへ送信するデータパケット。`PacketUpdate()` の引数として使用する。  
`StructLayout(LayoutKind.Sequential)` 属性が付与されており、ネイティブライブラリとのマーシャリングに対応している。

```csharp
var packet = new wizmoPacket();  // デフォルト値で初期化
packet.roll  =  0.5f;
packet.pitch = -0.3f;
```

### フィールド一覧

#### 軸位置（Axis Position）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `axis1` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 1 位置 |
| `axis2` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 2 位置 |
| `axis3` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 3 位置 |
| `axis4` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 4 位置 |
| `axis5` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 5 位置 |
| `axis6` | `float` | 0.5f | 0.0 ～ 1.0 | 軸 6 位置 |

#### 軸速度・加速度（Axis Speed/Accel）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `speed1_all` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 1 速度（全軸共通時はこの値が使用される） |
| `speed2` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 2 速度 |
| `speed3` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 3 速度 |
| `speed4` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 4 速度 |
| `speed5` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 5 速度 |
| `speed6` | `float` | 0.667f | 0.0 ～ 1.0 | 軸 6 速度 |
| `accel` | `float` | 0.5f | 0.0 ～ 1.0 | 軸加速度レート |

#### モーションデータ（Axis Processing）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `roll` | `float` | 0.0f | -1.0 ～ 1.0 | ロール（左右の傾き） |
| `pitch` | `float` | 0.0f | -1.0 ～ 1.0 | ピッチ（前後の傾き） |
| `yaw` | `float` | 0.0f | -1.0 ～ 1.0 | ヨー（水平回転） |
| `heave` | `float` | 0.0f | -1.0 ～ 1.0 | ヒーブ（上下動） |
| `sway` | `float` | 0.0f | -1.0 ～ 1.0 | スウェイ（左右動） |
| `surge` | `float` | 0.0f | -1.0 ～ 1.0 | サージ（前後動） |

#### レシオ（比率設定）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `rotationMotionRatio` | `float` | 1.0f | 0.0 ～ 1.0 | 回転モーション比率 |
| `gravityMotionRatio` | `float` | 0.0f | 0.0 ～ 1.0 | G モーション比率 |

#### コマンド

| フィールド名 | 型 | デフォルト値 | 説明 |
|---|---|---|---|
| `commandSendCount` | `int` | 0 | コマンド送信回数 |
| `command` | `string` | `""` | コマンド送信文字列（最大 256 文字） |

---

## WIZMO クラス

### パブリックフィールド

| 型 | 名前 | デフォルト値 | 説明 |
|---|---|---|---|
| `string` | `appPassCode` | `""` | `Starter()` で設定されたアプリケーションコード |

---

### コンストラクタ

```csharp
var wiz = new WIZMO(verbose: true);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `verbose` | `bool` | `true` にするとデバッグメッセージをコンソールに出力する |

WIZMO オブジェクトを構築し、内部パケットを初期化する。

---

### Starter

```csharp
wiz.Starter(appCode);
wiz.Starter(appCode, serialAssign);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `appCode` | `string` | アプリケーションコード |
| `serialAssign` | `string` | シリアル番号でデバイスを指定（省略時は空文字列） |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | WIZMO をオープンし動作可能モードにする。既にオープン済みの場合は何もしない。`serialAssign` が空の場合は `wizmoOpen` が、指定された場合は `wizmoOpenSerialAssign` が呼び出される。 |

### Close

```csharp
wiz.Close();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `void` |
| **説明** | WIZMO を閉じ、接続を終了する。未オープン時は何もしない。 |

---

### PacketUpdate

```csharp
wiz.PacketUpdate(packet);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `packet` | `wizmoPacket` | 送信するデータパケット |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | `wizmoPacket` を直接指定してアクチュエータにパケットを送信する。全フィールドを細かく制御したい場合に使用する。 |

```csharp
var packet = new wizmoPacket();
packet.roll = 0.5f;
packet.pitch = -0.3f;
packet.rotationMotionRatio = 0.8f;
wiz.PacketUpdate(packet);
```

---

### SimplePoseUpdate

```csharp
wiz.SimplePoseUpdate(roll, pitch, yaw, heave, sway, surge);
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `roll` | `float` | -1.0 ～ 1.0 | ロール（左右の傾き） |
| `pitch` | `float` | -1.0 ～ 1.0 | ピッチ（前後の傾き） |
| `yaw` | `float` | -1.0 ～ 1.0 | ヨー（水平回転） |
| `heave` | `float` | -1.0 ～ 1.0 | ヒーブ（上下動） |
| `sway` | `float` | -1.0 ～ 1.0 | スウェイ（左右動） |
| `surge` | `float` | -1.0 ～ 1.0 | サージ（前後動） |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 6 軸のモーション値を指定してパケットを送信する。内部で保持しているパケットを更新して送信する。 |

---

### SimpleMotionRatioUpdate

```csharp
wiz.SimpleMotionRatioUpdate(rotation, gravity);
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `rotation` | `float` | 0.0 ～ 1.0 | 回転モーション比率 |
| `gravity` | `float` | 0.0 ～ 1.0 | G モーション比率 |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | モーション比率を更新してパケットを送信する。 |

---

### SimpleMotionSpeedUpdate

```csharp
wiz.SimpleMotionSpeedUpdate(accel, speed1, speed2, speed3, speed4, speed5, speed6);
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `accel` | `float` | 0.0 ～ 1.0 | 加速度レート |
| `speed1` | `float` | 0.0 ～ 1.0 | 軸 1 速度 |
| `speed2` | `float` | 0.0 ～ 1.0 | 軸 2 速度 |
| `speed3` | `float` | 0.0 ～ 1.0 | 軸 3 速度 |
| `speed4` | `float` | 0.0 ～ 1.0 | 軸 4 速度 |
| `speed5` | `float` | 0.0 ～ 1.0 | 軸 5 速度 |
| `speed6` | `float` | 0.0 ～ 1.0 | 軸 6 速度 |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 各軸の速度と加速度を個別に設定してパケットを送信する。軸ごとに異なる速度を指定したい場合に使用する。 |

### SimpleMotionPowerUpdate

```csharp
wiz.SimpleMotionPowerUpdate(accel, speed);
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `accel` | `float` | 0.0 ～ 1.0 | 加速度レート |
| `speed` | `float` | 0.0 ～ 1.0 | 全軸共通の速度 |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 全軸を同一の速度に設定してパケットを送信する。全軸を均一に制御したい場合に使用する。 |

---

### SetOriginMode

```csharp
wiz.SetOriginMode(true);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `value` | `bool` | `true` で ON、`false` で OFF |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 乗降モードを設定する。ON にすると原点位置（乗降可能な状態）へ移動する。 |

### GetOriginMode

```csharp
bool mode = wiz.GetOriginMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — 現在の乗降モード状態 |
| **説明** | 現在の乗降モードの ON/OFF を取得する。 |

---

### SetAxisProcessingMode

```csharp
wiz.SetAxisProcessingMode(true);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `value` | `bool` | `true` で ON、`false` で OFF |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 軸プロセスモード（自動計算）を設定する。ON にすると `roll` / `pitch` / `yaw` / `heave` / `sway` / `surge` の値から軸位置が自動計算される。 |

### GetAxisProcessingMode

```csharp
bool mode = wiz.GetAxisProcessingMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — 現在の軸プロセスモード状態 |
| **説明** | 現在の軸プロセスモードの ON/OFF を取得する。 |

---

### SetSpeedGainMode

```csharp
wiz.SetSpeedGainMode(WizmoSpeedGain.Variable);
```

| 引数 | 型 | 説明 |
|---|---|---|
| `value` | `WizmoSpeedGain` | 速度ゲインモード（[WizmoSpeedGain](#wizmospeedgain) を参照） |

| 項目 | 内容 |
|---|---|
| **戻り値** | `void` |
| **説明** | 速度ゲインモードを設定する。 |

### GetSpeedGainMode

```csharp
WizmoSpeedGain mode = wiz.GetSpeedGainMode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WizmoSpeedGain` — 現在の速度ゲインモード |
| **説明** | 現在の速度ゲインモードを取得する。 |

---

### GetAppCode

```csharp
string? code = wiz.GetAppCode();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `string?` — アプリケーションコード文字列（取得失敗時は `null`） |
| **説明** | 現在接続されているアプリケーションコードを取得する。 |

### GetSerialNumber

```csharp
string? serial = wiz.GetSerialNumber();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `string?` — シリアル番号文字列（取得失敗時は `null`） |
| **説明** | 現在接続されているデバイスのシリアル番号を取得する。 |

---

### GetStatus

```csharp
WizmoState state = wiz.GetStatus();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WizmoState` — デバイスの状態（[WizmoState](#wizmostate) を参照） |
| **説明** | デバイスの現在の状態を取得する。 |

```csharp
if (wiz.GetStatus() == WizmoState.Running)
{
    Console.WriteLine("デバイス動作中");
}
```

### GetSystemStatus

```csharp
bool status = wiz.GetSystemStatus();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — ライブラリが動作中なら `true` |
| **説明** | ライブラリが動作中かどうかを取得する。 |

### IsRunning

```csharp
bool running = wiz.IsRunning();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — デバイスが動作中なら `true` |
| **説明** | デバイスが動作中かどうかを返す。 |

---

### GetDevice

```csharp
WizmoDevice device = wiz.GetDevice();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `WizmoDevice` — デバイスの種類（[WizmoDevice](#wizmodevice) を参照） |
| **説明** | 接続されているデバイスの種類を取得する。 |

### GetDeviceName
```csharp
public string GetDeviceName()
```

### GetVersion

```csharp
string? version = wiz.GetVersion();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `string?` — バージョン文字列（取得失敗時は `null`） |
| **説明** | ライブラリのバージョンを取得する。 |

### GetStatusEXT4

```csharp
int ext4 = wiz.GetStatusEXT4();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `int` — 外部データ値 |
| **説明** | 外部データ（EXT4）を取得する。 |

---

### UpdateBackLog

```csharp
string log = wiz.UpdateBackLog();
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `string` — バックログ文字列（ログがない場合は空文字列） |
| **説明** | ライブラリ内部のバックログを取得する。`verbose` が `true` の場合、コンソールにも出力される。 |

---

## 非推奨メソッド

以下のメソッドは後方互換のために残されていますが、新規コードでの使用は推奨しません。

| 項目 | 内容 |
|---|---|
| **戻り値** | `string` — デバイス名の文字列 |
| **代替** | `GetDevice()` — `WizmoDevice` 列挙型を返す |

### SetVariableGainMode (非推奨)

```csharp
[Obsolete("SetSpeedGainMode(WizmoSpeedGain) を使用してください")]
public void SetVariableGainMode(bool value)
```

| 項目 | 内容 |
|---|---|
| **説明** | `true` → `WizmoSpeedGain.Variable`、`false` → `WizmoSpeedGain.Normal` として設定 |
| **代替** | `SetSpeedGainMode(WizmoSpeedGain)` — 3 段階のモードを指定可能 |

### GetVariableGainMode (非推奨)

```csharp
[Obsolete("GetSpeedGainMode() を使用してください")]
public bool GetVariableGainMode()
```

| 項目 | 内容 |
|---|---|
| **説明** | 現在のモードが `Variable` なら `true` を返す |
| **代替** | `GetSpeedGainMode()` — `WizmoSpeedGain` 列挙値を返す |

---

## 使用例

### 基本的な使い方

```csharp
using wizmo;

var wiz = new WIZMO(verbose: true);
wiz.Starter("YOUR_APP_CODE");

// 接続待ち
while (wiz.GetStatus() <= WizmoState.Initial)
{
    wiz.UpdateBackLog();
    Thread.Sleep(100);
}

// 軸プロセスモードを有効化
wiz.SetAxisProcessingMode(true);

// モーション送信ループ
for (int i = 0; i < 100; i++)
{
    float roll = (float)Math.Sin(i * 0.1) * 0.5f;
    wiz.SimplePoseUpdate(roll, 0.0f, 0.0f, 0.0f, 0.0f, 0.0f);
    Thread.Sleep(16);  // 約 60Hz
}

// バージョン表示
Console.WriteLine($"WIZMO Version: {wiz.GetVersion()}");

wiz.Close();
```

### シリアル番号指定で複数台を制御

```csharp
using wizmo;

var wiz1 = new WIZMO(verbose: true);
var wiz2 = new WIZMO(verbose: true);

wiz1.Starter("APP_CODE", "SERIAL_001");
wiz2.Starter("APP_CODE", "SERIAL_002");

wiz1.SimplePoseUpdate(0.5f, 0.0f, 0.0f, 0.0f, 0.0f, 0.0f);
wiz2.SimplePoseUpdate(-0.5f, 0.0f, 0.0f, 0.0f, 0.0f, 0.0f);

wiz1.Close();
wiz2.Close();
```

### 速度ゲインモードの切り替え

```csharp
// マニュアル速度ゲインに切り替え、軸別に速度を設定
wiz.SetSpeedGainMode(WizmoSpeedGain.Manual);
wiz.SimpleMotionSpeedUpdate(
    accel:  0.5f,
    speed1: 0.8f, speed2: 0.6f, speed3: 0.7f,
    speed4: 0.8f, speed5: 0.6f, speed6: 0.7f
);

// ノーマルに戻して全軸統一速度
wiz.SetSpeedGainMode(WizmoSpeedGain.Normal);
wiz.SimpleMotionPowerUpdate(accel: 0.5f, speed: 0.667f);
```

---

## C++ API との対応表

| C++ (WIZMO クラス) | C# (WIZMO クラス) | 備考 |
|---|---|---|
| `WIZMO()` | `WIZMO(bool verbose)` | C# 版は `verbose` 引数が必須 |
| `~WIZMO()` | — | C# は GC によるメモリ管理 |
| `Open(appCode)` | `Starter(appCode)` | |
| `Open(appCode, assign)` | `Starter(appCode, serialAssign)` | |
| `Close()` | `Close()` | |
| `Write(packet)` | `PacketUpdate(packet)` | |
| `SetCallbackUpdateFunction(func)` | — | C# 版には存在しない |
| `SetOriginMode(value)` | `SetOriginMode(value)` | |
| `GetOriginMode()` | `GetOriginMode()` | |
| `SetAxisProcessingMode(value)` | `SetAxisProcessingMode(value)` | |
| `GetAxisProcessingMode()` | `GetAxisProcessingMode()` | |
| `SetSpeedGainMode(WIZMOSpeedGain)` | `SetSpeedGainMode(WizmoSpeedGain)` | |
| `GetSpeedGainMode()` | `GetSpeedGainMode()` | |
| `GetAppCode()` | `GetAppCode()` | |
| `GetWIZMOSerialNumber()` | `GetSerialNumber()` | |
| `GetState()` | `GetStatus()` | C# 版は `WizmoState` 列挙型を返す |
| `GetWIZMOStatus()` | `GetSystemStatus()` | |
| `GetWIZMODevice()` | `GetDevice()` | C# 版は `WizmoDevice` 列挙型を返す |
| `GetVersion()` | `GetVersion()` | |
| `IsRunning()` | `IsRunning()` | |
| `GetStatusEXT4()` | `GetStatusEXT4()` | |
| — | `SimplePoseUpdate()` | C# 独自の簡易メソッド |
| — | `SimpleMotionRatioUpdate()` | C# 独自の簡易メソッド |
| — | `SimpleMotionSpeedUpdate()` | C# 独自の簡易メソッド |
| — | `SimpleMotionPowerUpdate()` | C# 独自の簡易メソッド |
| — | `UpdateBackLog()` | C# 独自のログ取得メソッド |