# WIZMO Python API リファレンス
---

## 目次

### 定数
- [WIZMO_HANDLE_ERROR](#wizmo_handle_error)

### 列挙型
- [wizmoStatus](#wizmostatus)
- [wizmoDevice](#wizmodevice)
- [wizmoSpeedGain](#wizmospeedgain)

### 構造体（ctypes）
- [wizmoPacket](#wizmopacket-構造体)

### wizmo クラス
- [コンストラクタ / コンテキストマネージャ](#コンストラクタ--コンテキストマネージャ)
- [starter](#starter) / [starter_serialassign](#starter_serialassign) / [close](#close)
- [packet_update](#packet_update)
- [simple_pose_update](#simple_pose_update) / [simple_pose_update_tuple](#simple_pose_update_tuple)
- [simple_motion_ratio_update](#simple_motion_ratio_update)
- [simple_motion_speed_update](#simple_motion_speed_update) / [simple_motion_power_update](#simple_motion_power_update)
- [origin_mode](#origin_mode) / [axis_processing_mode](#axis_processing_mode) / [speed_gain_mode](#speed_gain_mode)
- [get_status](#get_status) / [is_running](#is_running) / [get_device_name](#get_device_name)
- [get_backlog](#get_backlog)

---

## インストール
```bash
pip install "wizmo@git+https://github.com/Wizapply/WIZMOTOOLS.git#subdirectory=build_python"
```

### 対応プラットフォーム・ネイティブライブラリ

| OS | アーキテクチャ | ライブラリ |
|---|---|---|
| Windows | x86_64 | `wizmo.dll` |
| Windows | x86 | `wizmo32.dll` |
| Windows | ARM64 | `wizmoARM64.dll` |
| Linux | x86_64 | `libwizmo.so` |
| Linux | x86 | `libwizmo32.so` |
| Linux (RPi) | ARM 64-bit | `libwizmoRPi64.so` |
| Linux (RPi) | ARM 32-bit | `libwizmoRPi32.so` |

---

## 定数

### WIZMO_HANDLE_ERROR

```python
WIZMO_HANDLE_ERROR = -1
```

ハンドルが無効（未接続またはオープン失敗）であることを示す値。

---

## 列挙型

すべて `IntEnum` を継承しており、整数値との比較が可能。

### wizmoStatus

デバイスの状態を表す列挙型。`get_status()` の戻り値として使用される。

```python
class wizmoStatus(IntEnum):
    CanNotFindUsb      = 0   # USB 未接続
    CanNotFindWizmo    = 1   # WIZMO 未接続
    CanNotCalibration  = 2   # キャリブレーション起動失敗
    TimeoutCalibration = 3   # キャリブレーション中の失敗
    ShutDownActuator   = 4   # アクチュエータ停止
    CanNotCertificate  = 5   # 認証失敗
    Initial            = 6   # 初期状態
    Running            = 7   # 動作中
    StopActuator       = 8   # アクチュエータ一部停止
    CalibrationRetry   = 9   # キャリブレーション再設定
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

### wizmoDevice

接続されているデバイスの種類を表す列挙型。`get_device_name()` の戻り値として使用される。

```python
class wizmoDevice(IntEnum):
    NONE              = 0
    SIMVR4DOF         = 1
    SIMVR6DOF         = 2
    SIMVR6DOF_MASSIVE = 3
    DRIVE_X           = 4
    ANTSEAT           = 5
    SIMVRMASSIVE_KV   = 6
    SIMVR2DOF_KV      = 7
    SIMVR2DOF         = 8
```

| 値 | 名前 | 説明 |
|---|---|---|
| 0 | `NONE` | デバイス未接続 |
| 1 | `SIMVR4DOF` | SIMVR 4DOF |
| 2 | `SIMVR6DOF` | SIMVR 6DOF |
| 3 | `SIMVR6DOF_MASSIVE` | SIMVR 6DOF MASSIVE |
| 4 | `DRIVE_X` | DRiVe-X |
| 5 | `ANTSEAT` | ANTSEAT |
| 6 | `SIMVRMASSIVE_KV` | SIMVR MASSIVE (KV) |
| 7 | `SIMVR2DOF_KV` | SIMVR 2DOF (KV) |
| 8 | `SIMVR2DOF` | SIMVR 2DOF |
| 9 | `SIMVRKICKBOARD_KV` | SIMVR KICKBOARD(KV) |
### wizmoSpeedGain

速度ゲインモードを表す列挙型。`speed_gain_mode()` で使用される。

```python
class wizmoSpeedGain(IntEnum):
    Normal   = 0   # ノーマル速度ゲイン（全軸固定速度設定）
    Variable = 1   # 可変速度ゲイン（追従速度モード）
    Manual   = 2   # マニュアル速度ゲイン（軸別の速度設定）
```

| 値 | 名前 | 説明 |
|---|---|---|
| 0 | `Normal` | ノーマル速度ゲイン — 全軸を固定速度で制御 |
| 1 | `Variable` | 可変速度ゲイン — 追従速度モードで自動調整 |
| 2 | `Manual` | マニュアル速度ゲイン — 軸ごとに個別の速度を設定 |

---

## wizmoPacket 構造体

`ctypes.Structure` を継承したデータパケット。`packet_update()` の引数として使用する。

```python
packet = wizmoPacket()       # デフォルト値で初期化
packet.roll  =  0.5
packet.pitch = -0.3
```

### フィールド一覧

#### 軸位置（axis）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `axis1` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 1 位置 |
| `axis2` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 2 位置 |
| `axis3` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 3 位置 |
| `axis4` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 4 位置 |
| `axis5` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 5 位置 |
| `axis6` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸 6 位置 |

#### 軸速度・加速度

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `speed1_all` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 1 速度（全軸共通時はこの値が使用される） |
| `speed2` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 2 速度 |
| `speed3` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 3 速度 |
| `speed4` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 4 速度 |
| `speed5` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 5 速度 |
| `speed6` | `c_float` | 0.667 | 0.0 ～ 1.0 | 軸 6 速度 |
| `accel` | `c_float` | 0.5 | 0.0 ～ 1.0 | 軸加速度レート |

#### モーションデータ（軸プロセッシング）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `roll` | `c_float` | 0.0 | -1.0 ～ 1.0 | ロール（左右の傾き） |
| `pitch` | `c_float` | 0.0 | -1.0 ～ 1.0 | ピッチ（前後の傾き） |
| `yaw` | `c_float` | 0.0 | -1.0 ～ 1.0 | ヨー（水平回転） |
| `heave` | `c_float` | 0.0 | -1.0 ～ 1.0 | ヒーブ（上下動） |
| `sway` | `c_float` | 0.0 | -1.0 ～ 1.0 | スウェイ（左右動） |
| `surge` | `c_float` | 0.0 | -1.0 ～ 1.0 | サージ（前後動） |

#### レシオ（比率設定）

| フィールド名 | 型 | デフォルト値 | 範囲 | 説明 |
|---|---|---|---|---|
| `rotationMotionRatio` | `c_float` | 1.0 | 0.0 ～ 1.0 | 回転モーション比率 |
| `gravityMotionRatio` | `c_float` | 0.0 | 0.0 ～ 1.0 | G モーション比率 |

#### コマンド

| フィールド名 | 型 | デフォルト値 | 説明 |
|---|---|---|---|
| `commandSendCount` | `c_int` | 0 | コマンド送信回数 |
| `command` | `c_char * 256` | — | コマンド送信文字列 |

---

## wizmo クラス

### コンストラクタ / コンテキストマネージャ

```python
wiz = wizmo(verbose=False)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `verbose` | `bool` | `False` | `True` にするとデバッグメッセージを標準出力に表示 |

**例外:** ネイティブライブラリの読み込みに失敗した場合、`RuntimeError` が送出される。

`with` 文によるコンテキストマネージャに対応しており、スコープ終了時に `close()` が自動的に呼び出される。

```python
with wizmo(verbose=True) as wiz:
    wiz.starter("APP_CODE")
    # ... 処理 ...
# close() が自動で呼ばれる
```

---

### starter

```python
handle = wiz.starter(appCode, blocking=False)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `appCode` | `str` | — | アプリケーションコード |
| `blocking` | `bool` | `False` | `True` にするとデバイスが `Initial` 状態を抜けるまでブロックする |

| 戻り値 | 型 | 説明 |
|---|---|---|
| ハンドル | `int` | 成功時は 0 以上のハンドル値、失敗時は `WIZMO_HANDLE_ERROR`（-1） |

WIZMO をオープンし動作可能モードにする。既にオープン済みの場合は `WIZMO_HANDLE_ERROR` を返す。

### starter_serialassign

```python
handle = wiz.starter_serialassign(appCode, assign, blocking=False)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `appCode` | `str` | — | アプリケーションコード |
| `assign` | `str` | — | シリアル番号でデバイスを指定 |
| `blocking` | `bool` | `False` | `True` にするとデバイスが `Initial` 状態を抜けるまでブロックする |

| 戻り値 | 型 | 説明 |
|---|---|---|
| ハンドル | `int` | 成功時は 0 以上のハンドル値、失敗時は `WIZMO_HANDLE_ERROR`（-1） |

複数台のデバイスが接続されている場合に、シリアル番号を指定して特定のデバイスをオープンする。

### close

```python
wiz.close()
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `None` |
| **説明** | WIZMO を閉じ、接続を終了する。未オープン時は何もしない。 |

---

### packet_update

```python
wiz.packet_update(packet)
```

| 引数 | 型 | 説明 |
|---|---|---|
| `packet` | `wizmoPacket` | 送信するデータパケット |

| 項目 | 内容 |
|---|---|
| **戻り値** | なし |
| **説明** | `wizmoPacket` を直接指定してアクチュエータにパケットを送信する。全フィールドを細かく制御したい場合に使用する。 |

```python
packet = wizmoPacket()
packet.roll = 0.5
packet.pitch = -0.3
packet.rotationMotionRatio = 0.8
wiz.packet_update(packet)
```

---

### simple_pose_update

```python
wiz.simple_pose_update(roll, pitch, yaw, heave, sway, surge)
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
| **戻り値** | `None` |
| **説明** | 6 軸のモーション値を指定してパケットを送信する。内部で保持している `simplePacket` を更新して送信する。 |

### simple_pose_update_tuple

```python
wiz.simple_pose_update_tuple(value)
```

| 引数 | 型 | 説明 |
|---|---|---|
| `value` | `tuple` | `(roll, pitch, yaw, heave, sway, surge)` の 6 要素タプル |

| 項目 | 内容 |
|---|---|
| **戻り値** | なし |
| **説明** | `simple_pose_update` のタプル版。要素数が 6 でない場合はエラーとなり送信されない。 |

```python
pose = (0.5, -0.3, 0.0, 0.1, 0.0, 0.0)
wiz.simple_pose_update_tuple(pose)
```

---

### simple_motion_ratio_update

```python
wiz.simple_motion_ratio_update(rotation, gravity)
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `rotation` | `float` | 0.0 ～ 1.0 | 回転モーション比率 |
| `gravity` | `float` | 0.0 ～ 1.0 | G モーション比率 |

| 項目 | 内容 |
|---|---|
| **戻り値** | なし |
| **説明** | モーション比率を更新してパケットを送信する。 |

---

### simple_motion_speed_update

```python
wiz.simple_motion_speed_update(accel, speed1, speed2, speed3, speed4, speed5, speed6)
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
| **戻り値** | なし |
| **説明** | 各軸の速度と加速度を個別に設定してパケットを送信する。軸ごとに異なる速度を指定したい場合に使用する。 |

### simple_motion_power_update

```python
wiz.simple_motion_power_update(accel, speed)
```

| 引数 | 型 | 範囲 | 説明 |
|---|---|---|---|
| `accel` | `float` | 0.0 ～ 1.0 | 加速度レート |
| `speed` | `float` | 0.0 ～ 1.0 | 全軸共通の速度 |

| 項目 | 内容 |
|---|---|
| **戻り値** | なし |
| **説明** | 全軸を同一の速度に設定してパケットを送信する。全軸を均一に制御したい場合に使用する。 |

---

### origin_mode

```python
# 取得
current = wiz.origin_mode()

# 設定
wiz.origin_mode(True)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `value` | `bool` または `None` | `None` | `None` で取得、`True`/`False` で設定 |

| 戻り値 | 説明 |
|---|---|
| `int`（取得時） | 現在の乗降モード状態 |
| `None`（設定時） | — |

乗降モードの取得・設定を行う。ON にすると原点位置（乗降可能な状態）へ移動する。

### axis_processing_mode

```python
# 取得
current = wiz.axis_processing_mode()

# 設定
wiz.axis_processing_mode(True)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `value` | `bool` または `None` | `None` | `None` で取得、`True`/`False` で設定 |

| 戻り値 | 説明 |
|---|---|
| `int`（取得時） | 現在の軸プロセスモード状態 |
| `None`（設定時） | — |

軸プロセスモード（自動計算）の取得・設定を行う。ON にすると `roll` / `pitch` / `yaw` / `heave` / `sway` / `surge` の値から軸位置が自動計算される。

### speed_gain_mode

```python
# 取得
current = wiz.speed_gain_mode()

# 設定
wiz.speed_gain_mode(wizmoSpeedGain.Variable)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `value` | `wizmoSpeedGain` または `None` | `None` | `None` で取得、列挙値で設定 |

| 戻り値 | 説明 |
|---|---|
| `int`（取得時） | 現在の速度ゲインモード値 |
| `None`（設定時） | — |

速度ゲインモードの取得・設定を行う。

---

### get_status

```python
status = wiz.get_status()
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `int` — デバイスの状態（[wizmoStatus](#wizmostatus) と比較可能） |
| **説明** | デバイスの現在の状態を取得する。 |

```python
if wiz.get_status() == wizmoStatus.Running:
    print("デバイス動作中")
```

### is_running

```python
running = wiz.is_running()
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `bool` — デバイスが動作中なら `True` |
| **説明** | デバイスが動作中かどうかを返す。 |

### get_device_name

```python
device = wiz.get_device_name()
```

| 項目 | 内容 |
|---|---|
| **引数** | なし |
| **戻り値** | `int` — デバイスの種類（[wizmoDevice](#wizmodevice) と比較可能） |
| **説明** | 接続されているデバイスの種類を取得する。 |

---

### get_backlog

```python
log = wizmo.get_backlog(printing=False)
```

| 引数 | 型 | デフォルト | 説明 |
|---|---|---|---|
| `printing` | `bool` | `False` | `True` にするとログを標準出力にも表示する |

| 項目 | 内容 |
|---|---|
| **戻り値** | `str` — バックログ文字列（ログがない場合は空文字列） |
| **説明** | ライブラリ内部のバックログを取得する。**スタティックメソッド**のため、インスタンスを経由せずに呼び出せる。 |

```python
log = wizmo.get_backlog(printing=True)
```

---

## 使用例

### 基本的な使い方

```python
from wizmo.wizmo import wizmo, wizmoStatus, wizmoSpeedGain
import time

with wizmo(verbose=True) as wiz:
    handle = wiz.starter("YOUR_APP_CODE", blocking=True)
    if handle < 0:
        print("接続失敗")
        exit()

    # 軸プロセスモードを有効化
    wiz.axis_processing_mode(True)

    # モーション送信ループ
    for i in range(100):
        roll = math.sin(i * 0.1) * 0.5
        wiz.simple_pose_update(roll, 0.0, 0.0, 0.0, 0.0, 0.0)
        time.sleep(0.016)  # 約 60Hz
```

### シリアル番号指定で複数台を制御

```python
from wizmo.wizmo import wizmo

wiz1 = wizmo()
wiz2 = wizmo()

wiz1.starter_serialassign("APP_CODE", "SERIAL_001")
wiz2.starter_serialassign("APP_CODE", "SERIAL_002")

wiz1.simple_pose_update(0.5, 0.0, 0.0, 0.0, 0.0, 0.0)
wiz2.simple_pose_update(-0.5, 0.0, 0.0, 0.0, 0.0, 0.0)

wiz1.close()
wiz2.close()
```

---

## C++ API との対応表

| C++ (WIZMO クラス) | Python (wizmo クラス) |
|---|---|
| `Open(appCode)` | `starter(appCode)` |
| `Open(appCode, assign)` | `starter_serialassign(appCode, assign)` |
| `Close()` | `close()` |
| `Write(packet)` | `packet_update(packet)` |
| `SetOriginMode(value)` | `origin_mode(value)` |
| `GetOriginMode()` | `origin_mode()` |
| `SetAxisProcessingMode(value)` | `axis_processing_mode(value)` |
| `GetAxisProcessingMode()` | `axis_processing_mode()` |
| `SetSpeedGainMode(value)` | `speed_gain_mode(value)` |
| `GetSpeedGainMode()` | `speed_gain_mode()` |
| `GetState()` | `get_status()` |
| `IsRunning()` | `is_running()` |
| `GetWIZMODevice()` | `get_device_name()` |
| — | `simple_pose_update()` ※Python 独自 |
| — | `simple_pose_update_tuple()` ※Python 独自 |
| — | `simple_motion_ratio_update()` ※Python 独自 |
| — | `simple_motion_speed_update()` ※Python 独自 |
| — | `simple_motion_power_update()` ※Python 独自 |
| — | `get_backlog()` ※Python 独自 |

> **補足:** Python 版には C++ 版の `SetCallbackUpdateFunction`、`GetAppCode`、`GetWIZMOSerialNumber`、`GetVersion`、`GetWIZMOStatus`、`GetStatusEXT4` に相当するメソッドは存在しません。