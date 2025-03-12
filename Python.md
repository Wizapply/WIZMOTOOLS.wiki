# Pythonで開発
## Pythonを用いて開発する
1. [Windowsの場合] Python3.8以降をインストールします。 URLをクリックし、Pythonのダウンロードページを開きます。 https://www.python.org/downloads/  
![py01](resources/python/py01.png)
2. **Downloads**タブ**Windows**をクリックします。  
![py02](resources/python/py02.png)
3. **Python Releases for Windows** ページのStable Releases一覧からインストールするPythonのバージョンを開き、**Download Windows installer (64-bit)** をクリックして、インストーラをダウンロードします。  
![py03](resources/python/py03.png)
4. インストーラを実行して、Pythonをインストールします。**Add Python.exe to PATH** のチェックも行い、PATHを通しておきます。  
![py04](resources/python/py04.png)
5. PCを再起動後、コマンドプロンプトを開き、**python -V** と入力して、インストールしたパイソンのバージョンが表示されているか確認します。  
![py05](resources/python/py05.png)
6. `build_python/`フォルダに`PublicKey.txt`を配置し、`wizmoTest.py`をダブルクリックして開きます。  <span style="color: red; ">(筐体が稼働しますので、周囲の安全に気を付けてください) </span>  
※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[**こちら**](Home#simvr%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご確認ください。
7. 通電初回時のみ、認証に成功するとにキャリブレーション動作が自動的に実行されます。
8. コマンドラインに、**Successfuly authenticated thw WIZMO**と表示されていれば、動作確認は完了です。
![py07](resources/python/py07.png)
