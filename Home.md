Welcome to the mayfes2017 wiki!
# 検索
## テスト
* USBからデータを受け取る
* ```chmod +x sample_c```で実行ファイル化する
* ```./sample_c```
* **cv2がないと言われたら https://github.com/fujibo/mayfes2017/wiki#opencv** を見る
* result_chainer が検索の結果

## 本番？
* ```ln -s (mayfes2017のディレクトリ)/sample/retrival.py exec.py```として，現在のディレクトリにリンクを作成
* sample_cのchainer_retrival_selective.pyの部分をexec.pyと編集

# ライブラリなど
## Anaconda
* [このサイト](https://www.continuum.io/downloads)に従いPython3.6のものをインストールする
  * yes|noはyes, ENTERを求められればENTERを押す
* shellを一度閉じて再び開く
* pythonとしてanacondaの文字列が見られればinstall終了

## pickle
* pythonのオブジェクトを保存するためのライブラリ
  * オブジェクトといっても関数は無理っぽい？
* caffemodelの読み込みに時間がかかるため，そのパラメータの保存のために使用
  * caffemodelは層の構造とそのパラメータを全て保持しているが，pickleを使用した場合はパラメータをpickleで，層の構造を直接記述することで保持
* 参考サイト: http://blog.amedama.jp/entry/2015/12/05/132520

## OpenCV
* 画像を扱うためのライブラリ
* python3で使用するにはソースコードからビルドするか，anacondaをinstallしたときのcondaを使用してインストール
* condaを使用する場合は以下のどちらか
```bash
$ conda install -c menpo opencv3
$ conda install -c https://conda.binstar.org/menpo opencv3
```

## NumPy
* Anacondaでは標準で入っている，**行列計算用のライブラリ**
* 今回はコサイン類似度を計算するために主に使用する
* GPUを使用する場合はChainerを入力した時に入るCuPyを使用すると良い（完全に対応があるわけではない）．ただしGPUのメモリを超えるような計算はできないので注意

## Chainer
* chainerはcaffeと同様, ディープラーニングをするためのライブラリ
* python3を使用できるというのと, chainerのinstallがcaffeより容易というのがメリット
* cuda-8.0を[このサイト](http://qiita.com/yukoba/items/3692f1cb677b2383c983)に従いinstall(cuda-8.0の部分だけ実行してください)
  * cudaは学科PCのGPUを使用するためのライブラリ
* chainerをinstallする
```bash
$ pip install chainer
```
  * その他package不足でエラーが出た場合はそのパッケージをpipで同様の感じでinstallしてください
  * 今回したpython2.7のための環境構築は不要になりました. 今後良ければ別の機会に使ってください.
  * 質問はslackにてどうぞ
* 動作確認をするためにhttps://github.com/pfnet/chainer のレポジトリをダウンロードして以下を行う(学習してそうなら途中で止める)
```bash
$ cd ./chainer/examples/mnist/
# cpu版のテスト
$ ./train_mnist.py
# gpu版のテスト
$ ./train_mnist.py --gpu 0
```

## bottle
* install方法
```bash
$ pip install bottle
```
* 参考URL
  * http://myenigma.hatenablog.com/entry/2015/06/27/112553
  * https://bottlepy.org/docs/dev/

## lopq
* **Python2** のみに対応
* ```pip install lopq```としてinstall
* https://github.com/yahoo/lopq/tree/master/python のREADMEを読めばなんとなく分かるかも
* PQ(Product Quantization)の基礎は[このサイト](http://mglab.blogspot.jp/2011/11/product-quantization.html)がわかりやすいかも
* PQの詳細(ライブラリでの実装)は[ここ](https://github.com/yahoo/lopq)のREADME.mdを読むと良い

## ipdb
* ```pip install ipdb```
* プログラムを実行中にデバッグが可能
* 一からデバッグしたい場合はpdb(python debuggerの略と思われる)を使用すればよいが，途中から行いたいときはソースコード中に以下のコードを追加する．
```python
import ipdb; ipdb.set_trace()
```
* atomであればipdbと入力してタブ補完で使用可能
## JavaScript系
* [JQuery](http://jquery.com/), [d3.js](https://d3js.org/)

# Tips
## Ubuntu
### 複数のワークスペースを使用する方法
* 右上の電源ボタンをクリック->システム設定->外観->挙動->ワークスペースを有効にするにチェック
### ショートカットキー
* windows key長押でショートカットキーが表示される. 例えば以下のようなもの.
  * Ctrl + Alt + T -> terminal 起動
  * Ctrl + Alt + (左右上下) -> ワークスペースの切り替え
  * windows key + w でそのワークスペースでのウィンドウを概観する
  * windows key + s でワークスペースを選択できるようになる

## Githubの使い方
```bash
# 状態確認．こまめにするとよい．
$ git status
```
```bash
# ファイルの追加
$ git add (file name)
# ファイル全ての追加
$ git add .
```
```bash
# メッセージを添える
$ git commit -m "メッセージ"
# エディタでメッセージを添える
$ git commit
# その後エディタを保存する(文字なしは不可)
```
```bash
# githubに反映させる
$ git push origin master
```
```bash
# githubの変更を受け取る
$ git pull origin master
```
```bash
# ログの表示
$ git log
```
```bash
# ローカルでgitを使用したい時(git cloneで入れたフォルダは済状態)
$ git init
```

## 通信の仕組み
![communications](https://github.com/fujibo/mayfes2017/blob/wiki/communications.jpg)
