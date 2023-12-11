# Linux GCCで開発
## GCCを用いて開発する
1. ターミナル（端末）を開きます。
2. make及びgcc、cmakeをインストールします。
3. `cd */build_c++/build/build_cmake`で移動します。
4. `cmake CMakeList.txt`を入力してMakeFileを作成します。
5. `make`を入力して実行ファイルを生成します。
6. ビルドによって生成された`*/build_c++/bin/x64/Main（sudo ./Main）`を実行します。動かない場合は、Linuxの管理者権限やシリアルポート(/dev/ttyACM*)の権限を確認してください。