Welcome to the mayfes2017 wiki!
## Chainerのインストール
* python3を使用できるというのと, chainerのinstallが容易というのがメリット
* cuda-8.0を[このサイト](http://qiita.com/yukoba/items/3692f1cb677b2383c983)に従いinstall(cuda-8.0の部分だけ実行してください)
  * cudaは学科PCのGPUを使用するためのライブラリ
* chainerをinstallする
```bash
$ pip install chainer
```
  * package不足でエラーが出た場合はそのパッケージをpipで同様の感じでinstallしてください
  * 今回したpython2.7のための環境構築は不要になりました. 今後良ければ別の機会に使ってください.
  * 質問はslackにてどうぞ
* 動作確認をするためにhttps://github.com/pfnet/chainer のレポジトリをダウンロードして以下を行う
```bash
$ cd ./chainer/examples/mnist/
# cpu版のテスト
$ ./train_mnist.py
# gpu版のテスト
$ ./train_mnist.py --gpu 0
```

## bottleのインストール
```bash
$ pip install bottle
```