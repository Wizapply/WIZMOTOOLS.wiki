# Timelineを用いた開発(Unity2017以降)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- TODO:SIMVRって書いてあるところをWIZMOに変更する -->

- [SIMVR用Timelineのセットアップ](TimeLine-Unity2017#simvr%E7%94%A8timeline%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
- [SIMVRPlayableAsset](TimeLine-Unity2017#simvrplayableasset)
- [SIMVRPAUniformMotion](TimeLine-Unity2017#simvrpauniformmotion)
- [SIMVRPATweenMotion](TimeLine-Unity2017#simvrpatweenmotion)
- [SIMVRPASpeed](TimeLine-Unity2017#simvrpaspeed)
- [SIMVRPAAcceleration](TimeLine-Unity2017#simvrpaacceleration)
- [SIMVRPASinWave](TimeLine-Unity2017#simvrpasinwave)
- [SIMVRPACosWave](TimeLine-Unity2017#simvrpacoswave)
- [SIMVRPAQuake](TimeLine-Unity2017#simvrpaquake)
- [SIMVRPASpring](TimeLine-Unity2017#simvrpaspring)


<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## SIMVR用Timelineのセットアップ
1. [**こちら**](https://github.com/Wizapply/SIMVR-Tools/wiki/GEUnity)のwikiを参照して、Unity向けにセットアップを行います。

2. Unity、`hierarchy`内を右クリックし`CreateEnpty`をクリック、空のゲームオブジェクトを作成します。
![timeline01](resources/timline/timeline01.png)  

1. 先ほど作成したゲームオブジェクトを選択し、右の`Inspector`→`AddComponent`よりWIZMOControllerを検索クリックします。  

![timeline02](resources/timline/timeline02.png)  

1. `Add Component`をクリックし、`WIZMO Time Line Mover`をGameObjectにアタッチします。

![timeline03](resources/timline/timeline03.png)  

1. WIZMO Time Line MoverでSIMVRのシリンダーの速度をScene実行中に変更させたい場合は`Speed Change`のチェックボックスをONにします。同様に、加速度を変更させたい場合は`Accelerate Change`をONにします。

![timeline04](resources/timline/timeline04.png)  

6. Projectウィンドウで右クリックし、`Create`→`Timeline`を選択します。

![timeline05](resources/timline/timeline05.png)  

7. Unityエディタのメニューバーから`Window`→`Sequencing`→`Timeline`を選択し、Timelineウィンドウを表示させます。

![timeline06](resources/timline/timeline06.png)  
![timeline07](resources/timline/timeline07.png)  

8. Timelineウィンドウから`＋`→`Playable Track`を選択し、Trackを作成します。

![timeline08](resources/timline/timeline08.png)  

9. Trackを右クリックし、`Add Clip`から任意のClipを選択し、Timelineに配置します。

![timeline09](resources/timline/timeline09.png)

10. 配置したそれぞれのクリップのパラメータを設定します。
***各クリップごとに必ずMoverを設定をしてください（Moverの設定は手順12後に可能です）***

![timeline21](resources/timline/timeline21.png)

11. GameobjectのInspectorウィンドウで. `Add Component`をクリックし、`Playable Director`をアタッチします。

![timeline10](resources/timline/timeline10.png)

12.  手順6で作成したTimelineを`Playable Director`の`Playable`に設定します。

![timeline11](resources/timline/timeline11.png)

13.  Sceneを実行して、SIMVRが正常に動作するか確認します。

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[**こちら**](Home#simvr%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご確認くださいませ。

※Scene実行時には、毎回SIMVRとの接続処理を行うため、約2秒のロード時間が発生します。その際に受け取った信号は破棄しますので、ご注意ください。

## SIMVRPlayableAsset
![timeline12](resources/timline/timeline12.png)

SIMVRTimeLineMoverに直接値を入力をするPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Roll Behavior Force | 0.0 | SIMVR正面から見て、左右回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| Pitch Behavior Force | 0.0 | SIMVR正面から見て、前後回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| Yaw Behavior Force | 0.0 | SIMVR正面から見て、上下軸の回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| Heave Behavior Force | 0.0 | 上下移動で上下Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |
| Sway Behavior Force | 0.0 | SIMVR正面から見て、左右回転で左右Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |
| Surge Behavior Force | 0.0 |SIMVR正面から見て、前後回転で前後Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |
| Speed Axis　123 | 1 | 4本のシリンダのうち、縦に伸びている3本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 |
| Accele Axis 123 | 0.5 | 本のシリンダのうち、縦に伸びている3本のシリンダの加速度および減速度を制御します。初期値は0.5,最小値0.0,最大値1.0です。 |
| Speed Axis4　| 1.0 | 4本のシリンダのうち、横に伸びている1本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 |
| Accele Axis4　| 0.5 | 4本のシリンダのうち、横に伸びている1本のシリンダの加速度および減速度を制御します。初期値は0.5,最小値0.0,最大値1.0です。 |


## SIMVRPAUniformMotion
![timeline13](resources/timline/timeline13.png)

OnBehaviourPlay時のSIMVR Controllerから取得したから軸位置から、Positionに設定した位置までをTrackのDurationの時間を使って補完移動するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Axis |  | Roll,Pitch,Yaw,Heave,Sway,Surgeから任意の軸を選択します。　|
| Position | 0.0 | Trackの時間を使って移動させたい軸の位置を設定します。　最小値-1.0,最大値1.0です。  |

## SIMVRPATweenMotion
![timeline14](resources/timline/timeline14.png)

Startpositionから、Endpositionに設定した位置までをTrackのDurationの時間を使って補完移動するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Axis |  | Roll,Pitch,Yaw,Heave,Sway,Surgeから任意の軸を選択します。　|
| Start Position | 0.0 | Trackの時間を使って移動させたい軸の位置を設定します。　最小値-1.0,最大値1.0です。  |
| End Position | 0.0 | Trackの時間を使って移動させたい軸の位置を設定します。　最小値-1.0,最大値1.0です。  |
| Continuous Flg | FALSE | チェックをつけると、StartPositionを無視して、OnBehaviourPlay時のSIMVR Controllerから取得したから軸位置を開始位置に設定します。  |

## SIMVRPASpeed
![timeline15](resources/timline/timeline15.png)

Timeline実行中にSIMVRのシリンダーの速度を動的に変更するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Speed Axis　123 | 0.5 | 4本のシリンダのうち、縦に伸びている3本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。  |
| Speed Axis　4| 0.5 | 4本のシリンダのうち、横に伸びている1本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 |
| Revert Flg  | FALSE | チェックをつけると、OnBehaviourPlay時のシリンダーの速度を保持し、OnBehaviourPause時に保持した速度に戻します。  |

## SIMVRPAAcceleration
![timeline16](resources/timline/timeline16.png)

Timeline実行中にSIMVRのシリンダーの加速度を動的に変更するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Accelerate Axis　123 | 0.5 | 4本のシリンダのうち、縦に伸びている3本のシリンダの加速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。  |
| Accelerate Axis　4| 0.5 | 4本のシリンダのうち、横に伸びている1本のシリンダの加速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 |
| Revert Flg  | FALSE | チェックをつけると、OnBehaviourPlay時のシリンダーの加速度を保持し、OnBehaviourPause時に保持した加速度に戻します。  |

## SIMVRPASinWave
![timeline17](resources/timline/timeline17.png)

開始角度と終了角度を設定したSin波を作成するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Axis |  | Roll,Pitch,Yaw,Heave,Sway,Surgeから任意の軸を選択します。　|
| Step | 1.0 | Start AngleからEnd Angleまでどれくらいの角度で刻んでいくのかを設定します。  |
| Start Angle | 0 | SIn波の開始角度を設定します。単位はDegreeで初期値は0,最小値0,最大値360です。  |
| End Angle | 0 | SIn波の終了角度を設定します。単位Degreeで初期値は0,最小値0,最大値360です。  |
| Rand Flg  | FALSE | チェックをつけると、1周期が終わるたびに0～Stepの間でint型のランダム値を生成し、次回周期で使用します。  |
| Pingpong Flg  | FALSE | チェックをつけると、End Angleに到達後、Start Angleまで往復します。Randの周期はStartAngleまで戻るまでが1周期となります。|

## SIMVRPACosWave
![timeline18](resources/timline/timeline18.png)

開始角度と終了角度を設定したCos波を作成するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。|
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Axis |  | Roll,Pitch,Yaw,Heave,Sway,Surgeから任意の軸を選択します。　|
| Step | 1.0 | Start AngleからEnd Angleまでどれくらいの角度で刻んでいくのかを設定します。  |
| Start Angle | 0 | Cos波の開始角度を設定します。単位はDegreeで初期値は0,最小値0,最大値360です。  |
| End Angle | 0 | Cos波の終了角度を設定します。単位Degreeで初期値は0,最小値0,最大値360です。  |
| Rand Flg  | FALSE | チェックをつけると、1周期が終わるたびに0～Stepの間でint型のランダム値を生成し、次回周期で使用します。  |
| Pingpong Flg  | FALSE | チェックをつけると、End Angleに到達後、Start Angleまで往復します。Randの周期はStartAngleまで戻るまでが1周期となります。|

## SIMVRPAQuake
![timeline19](resources/timline/timeline19.png)

最大値と最小値を設定したランダムな振動を作成するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Axis |  | Roll,Pitch,Yaw,Heave,Sway,Surgeから任意の軸を選択します。　|
| Max | 1.0 | 乱数の最大値を設定します。  |
| Min | -1.0 | 乱数の最大値を設定します。  |

## SIMVRPASpring
![timeline20](resources/timline/timeline20.png)

バネのような動きを作成するPlayableTrackです。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Mover |  | HierarchyのWIZMOControllerを追加したGameobjectを設定します。 |
| Csvrownum | 0 | 外部csv接続番号です。(未実装) |
| Power | 0.0 | バネが引っ張られる強さを設定します。初期値は0.0,最小値-5.0,最大値5.0です。 |
| Accel Factor | 0.0 |  バネの加速度を設定します。 初期値は0.0,最小値-1.0,最大値1.0です。 |
| Damping | 0.0 |  バネの減衰度を設定します。 初期値は0.0,最小値-1.0,最大値1.0です。 |
