# WindowsAPIで開発

## VisualStudioを用いて開発

### はじめに

１．VisualStudio 2022以降をインストールします。[VisualStudioのインストールはこちらから]("https://visualstudio.microsoft.com/ja/downloads/")  
２．`WIZMOTOOLS`内にある`build_c++`をクリックします。  
３．`build`≫`build_vs`≫`wizmo_app.sln`を開くと、下記画像が開かれます。  

![winapi01](resources/winapi/winapi01.png)

４．VisualStudioを開き、空の新規プロジェクトを作成します。  
５．空の新規プロジェクト作成後、`wismo_app`をコピー＆ペーストします。  
６．新規プロジェクトでビルドし、動くかを確認します。  
７．ビルドによって生成された、デバッグファイル内にいる`exe`ファイルを実行します。  

### プログラムについて

**void simvrUpdateBackLog()**  
ここでは、WIZMOのバックログを取得し、コンソールに出力します。  

***

下記画像では、WIZMOシステムがNULLの場合(初期化されていない場合)、終了します。　　
![winapi02](resources/winapi/winapi02.png)

`char logbuffer[WIZMOSDK::Debug::WIZMOLOG_MAXCOUNT]`は、ログデータを保持するための格納するための配列です。  
 
下記画像のコード行では、WIZMOのバックログデータ数を`GetBackLogDataAvailable関数`で取得し、データ数が0以上の場合に`GetBackLogData関数`で文字列バッファを取得します。C++標準ライブラリのstring変数に置き換え`std::cout`でコンソールに出力します。  
  
![winapi03](resources/winapi/winapi03.png)

**int main**  
ここでは、主にデバイスの設定と挙動を行うためのプログラムになっております。  

***

はじめに、WIZMOシステムの初期化、スタートメッセージを表示します。  
一時停止でデバイスを完全に準備できるようにします。  

`g_pWIZMOSystem->SetOriginMode`は初期は`false`になっています。これを、`true`にすると、デバイスはその位置を原点と覚えます。`false`の場合、初期値を固定されることがないため、自由に動かせることができます。  

`g_pWIZMOSystem->SetAxisProcessingMode`は、初期は`true`になっています。これを、`false`にするとアクチェータごとに独立して処理を行います。 

**while文**では、各軸(RollやPitch)の値を入力し、`exit`が入力されると処理を終了しループを抜けます。  

下記画像は、入力を直接受け取り、デバイスにすぐ反映させるための処理です。これにより、入力された値がYAWの角度に設定されます。  
![winapi04](resources/winapi/winapi04.png)  

`g_pWIZMOSystem->SetOriginMode`メソッドは原点モードに設定します。原点モードは人の乗降時に使用し、`true`(有効化)することによって乗降し易い位置に停止します。この時、動作させるデータはすべて無視されます。 
`false`(無効化)にすることで、入力した値(RollやPitch)で、通常の挙動をさせることができます。  

`g_pWIZMOSystem->Write(&packet)`では、packet構造体変数で設定したデータ(RollやPitchなどの値)を送信します。  

`delete g_pWIZMOSystem`では、newで生成されたインスタンスをメモリから解放します。 

下記画像は、５秒間一時停止のち、コンソールに「WIZMO-SHUTDOWN」を表示させるための処理です。  
![winapi05](resources/winapi/winapi05.png)　　

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[こちら]("https://github.com/Wizapply/WIZMOTOOLS?tab=readme-ov-file#%E9%96%8B%E7%99%BA%E5%90%91%E3%81%91%E3%83%A9%E3%82%A4%E3%82%BB%E3%83%B3%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6")をご確認くださいませ。