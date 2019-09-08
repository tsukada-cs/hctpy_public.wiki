## Step.1 サーバー上でJupyter Notebookを起動
サーバー上で以下のコマンドを実行
```
$ jupyter notebook
```
このとき、`Jupyter Notebook requires JavaScript.`で始まる画面が出た場合は、`q`を入力し、`y`で閉じる。  
画面に書き出されるURLをtokenも含めてコピーする。

## Step.2 サーバーのローカルホストにアクセス可能な状態にする
別ターミナルを開き、以下のコマンドを実行
```
$ ssh -L 8888:localhost:8888 {username}@{remotehost}
```


## Step.3 ローカルからブラウザでノートブックにアクセス
さらに別ブラウザを開き、コピーしたURLをopenコマンドで開く
```
$ open http://localhost:8888/?token=f0d3dda028ba8db152302aaec9735a9af4aa2ff1f6d5fe85
```
ブラウザが立ち上がり、Jupyter Notebookの画面が表示されていれば成功。