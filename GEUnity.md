# Unityを用いて開発

## はじめに

１．WIZMOTOOLS.zipをダウンロード、解凍します。
　https://github.com/Wizapply/WIZMOTOOLS

![Download_WIZMOTOOLS.png](C:\Users\WIZAPPLY-EVENT\Desktop\picture\Download_WIZMOTOOLS.png)

２．Unityをインストールします。Personal版も対応しております。
https://unity3d.com/jp/get-unity/update

３．ダウンロード、解凍したWIZMOTOOLSの中にある　`puts build_unity`→`puts wizmo-tools`をクリックします。

![UnityOpen_WIZMOTOOLS.png](C:\Users\WIZAPPLY-EVENT\Desktop\picture\UnityOpen_WIZMOTOOLS.png)

４．ファイルをすべてインポートします。

５．Unity、`puts hierarchy`内を右クリックし`puts CreateEnpty`をクリック、空のゲームオブジェクトを作成します。

![Unity1_WIZMOTOOLS.png](C:\Users\WIZAPPLY-EVENT\Desktop\picture\Unity1_WIZMOTOOLS.png)

６．先ほど作成したゲームオブジェクトを選択し、右の`puts Inspector`→`puts AddComponent`よりWIZMOControllerを検索クリックします。

![Unity2_WIZMOTOOLS.png](C:\Users\WIZAPPLY-EVENT\Desktop\picture\Unity2_WIZMOTOOLS.png)

７．先ほど作成したゲームオブジェクトを選択してパラメータを調整します。Unity実行中でもパラメータは動的に調整可能です。

![Unity3_WIZMOTOOLS.png](C:\Users\WIZAPPLY-EVENT\Desktop\picture\Unity3_WIZMOTOOLS.png)

８．Unityを実行して問題なく稼働するか確認します。

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[こちら](https://github.com/Wizapply/WIZMOTOOLS?tab=readme-ov-file)
をご確認くださいませ。

## WIZMOControllerについて

### パラメータについて

**MachineStatus**  
　接続している筐体の状態をリアルタイムで表示します。
**EnableAutoOpen**  
　trueに指定した場合、スクリプト実行に自動でWIZMOをオープンします。  
**Enable Axis Processer**  
　trueに指定した場合、6DOFパラメータの計算を自動で行いアクチュエータ軸を処理します。falseにするとアクチュエータ軸別に動作パラメータを指定することができます。

---

### WIZMOControllerツール内容

**Roll**  
　モーションシミュレータに乗った状態から見て、左右回転を制御します。＋方向は右に傾き、－方向で左に傾きます。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**Pitch**  
　モーションシミュレータに乗った状態から見て、前後回転を制御します。＋方向は後ろに傾き、－方向で前に傾きます。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**Yaw**  
　モーションシミュレータに乗った状態から見て、旋回を制御します。＋方向はに右に旋回、－方向で左に旋回します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。 

**Heave**  
　モーションシミュレータに乗った状態から見て、上下移動で上下Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**Sway**  
　モーションシミュレータに乗った状態から見て、左右移動で左右Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**Surge**  
　モーションシミュレータに乗った状態から見て、前後移動で前後Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。

**EnableOrigin**  
　trueの間、モーションシミュレータを強制的にホームポジションに設定します。

---

### MachineConfiguresツール内容

**SpeedGainMode**  
・NORMAL…リアルタイムでアクチュエータを稼働させることができます。  
・VARIABLE…NORMALよりも滑らかに稼働させることができます。  
・MANUAL…各アクチェータを稼働させることができます。  

**Speed**  
　4本のアクチェータのうち、縦に伸びている3本のアクチェータの速度を制御します。初期値＝1.0，最小値＝0.0，最大値＝1.0です。 

**Accelerate**  
　アクチェータの加速度および減速度を制御します。　初期値＝0.5，最小値＝0.0，最大値＝1.0です。

**RotationMotionRation**  
　回転パラメータに対して、どのくらい椅子傾きに反映させるかを設定します。　初期値＝0.8，最大値＝1.0，最小値＝0.0。  

**Gravity Motion Ratio**  
　Ｇパラメータに対して、どのくらい傾きを利用した重力加速度に反映するかを設定します。　初期値＝0.8，最大値＝1.0，最小値＝0.0。  
モーションシミュレータ 6DOFの場合0.0にすることでパラメータに対して回転が掛からないようになります。

`Set Default`ボタンを押すと値がデフォルトにリセットされます。

## WIZMOMoverについて

### はじめに

１．追従させたいゲームオブジェクトを作成します。  
２．作成したゲームオブジェクトをWIZMOMover内にある、`TrackingObject`にトラックします。  
３．作成したゲームオブジェクトを使用するか、スライダーを使用して、SIMVRを挙動させます。

### パラメータについて

**TrackingObject**  
　追従・計算させるオブジェクトを指定します。

**WorldScaleMeter**  
　ワールド座標系のメートル値になります。1.0＝1ｍ。

**UpdateMethod**  
　・Update…フレームごとに呼び出されます。  
　・FixedUpdate…一定間隔で呼び出されます。Updateよりも滑らかに挙動させることができます。   

**RollForce**  
　モーションシミュレータに乗った状態から見て、強制的に左右回転を制御します。＋方向は右に傾き、－方向で左に傾きます。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。

**PitchForce**  
　モーションシミュレータに乗った状態から見て、強制的に前後回転を制御します。＋方向は後ろに傾き、－方向で前に傾きます。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**YawForce**  
　モーションシミュレータに乗った状態から見て、強制的に旋回を制御します。＋方向はに右に旋回、－方向で左に旋回します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。 

**HeaveForce**  
　モーションシミュレータに乗った状態から見て、強制的に上下移動で上下Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**SwayForce**  
　モーションシミュレータに乗った状態から見て、強制的に左右移動で左右Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  

**SurgeForce**  
　モーションシミュレータに乗った状態から見て、強制的に前後移動で前後Ｇを制御します。　初期値＝0.0，最小値＝-1.0，最大値＝1.0です。  
