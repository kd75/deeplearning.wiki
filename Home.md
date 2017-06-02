## データセットの正規化
* 白色化　平均０、分散１になるように正規化すること
* Batch Normalization　正規化をミニバッチごとに行う。学習率を大きくしてもうまくいく。ドロップアウトしなくても汎用性が高い。

## 学習率
* 固定値（0.1とか、0.01とか）
* モメンタム
* Nesterovモメンタム
* Adagrad　モメンタムを使わず学習率を直接置き換える
* Adadelta　Adagradの問題解決版
* RMSprop
* Adam

## 学習回数（エポック数）
* Early Stopping