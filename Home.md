Welcome to the mayfes2017 wiki!
# ライブラリなど
## Anaconda
* [このサイト](https://www.continuum.io/downloads)に従いPython3.6のものをインストールする
  * yes|noはyes, ENTERを求められればENTERを押す
* shellを一度閉じて再び開く
* pythonとしてanacondaの文字列が見られればinstall終了

## Chainer
* chainerはcaffeと同様, ディープラーニングをするためのライブラリ
* python3を使用できるというのと, chainerのinstallがcaffeより容易というのがメリット
* cuda-8.0を[このサイト](http://qiita.com/yukoba/items/3692f1cb677b2383c983)に従いinstall(cuda-8.0の部分だけ実行してください)
  * cudaは学科PCのGPUを使用するためのライブラリ
* chainerをinstallする
```bash
$ pip install chainer
```
  * opencvが必要な場合は```conda install -c mempo opencv3```でinstallしてください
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
* install
```bash
$ pip install bottle
```
* 参考URL
http://myenigma.hatenablog.com/entry/2015/06/27/112553
https://bottlepy.org/docs/dev/

## JavaScript系
* [JQuery](http://jquery.com/), [d3.js](https://d3js.org/)