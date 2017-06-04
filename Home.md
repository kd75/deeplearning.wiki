# 用語集

#### パーセプトロン
#### ニューラルネットワーク
#### ディープラーニング（深層学習）
#### 強化学習
#### 重み
#### バイアス
#### 活性化関数
#### 損失関数（誤差関数）
#### 勾配降下法
#### バッチ学習
#### 確率的勾配降下法(SGD)
#### ミニバッチ
#### エポック
#### 学習係数
#### 過学習（過適合）
訓練データにおける誤差（訓練誤差）が最小になるように適合しすぎて、テストデータにおける誤差（テスト誤差≒汎化誤差）が収束しない状態
#### 正則化
学習時に更新する重みの自由度に制約を設けること
#### ドロップアウト
学習の際に、ランダムにニューロンを除外する。テスト・予測の際にはドロップアウトさせず、ドロップアウト確率を重みWに掛けて使う。
#### データセットの正規化（標準化）
学習の妨げとなる訓練データの偏りをなくすために行われる前処理
#### 学習曲線
#### 誤差逆伝播法
#### 勾配消失問題
#### 事前学習

## 活性化関数
* 恒等関数（恒等写像）
* ステップ関数
* シグモイド関数（ロジスティック関数）
* tanh
* ReLU
* ソフトマックス
* Leaky ReLU (LReLU)
* Parametric ReLU (PReLU)
* Randomized ReLU (RReLU)
* Exponential Liner Units (ELU)

## 損失関数（誤差関数）
* 二乗誤差
* 交差エントロピー

## 重みの初期化
* 平均０、分散１となる乱数
* LeCun
* Glorot
* He
* Auto Encoder
* Fine Tuning (転移学習)

## 学習率
* 固定値（0.1とか、0.01とか）
* モメンタム
* Nesterovモメンタム
* Adagrad　モメンタムを使わず学習率を直接置き換える
* Adadelta　Adagradの問題解決版
* RMSprop
* Adam

## 学習回数（エポック数）
* Early Stopping（早期終了）

## 正則化
* 重み減衰
* 重み上限

## データセットの正規化
* 白色化　平均０、分散１になるように正規化すること
* Batch Normalization　正規化をミニバッチごとに行う。学習率を大きくしてもうまくいく。ドロップアウトしなくても汎用性が高い。

## CNN (Convolutional neural networks)
* 畳み込み
* プーリング

## R-CNN (Regions with CNN)
一般物体検出アルゴリズム

## RNN (Recurrent neural networks)
* Backpropagation Through Time
* LSTM
    * LSTMブロック
    * CEC
    * 入力ゲート
    * 出力ゲート
    * 忘却ゲート
    * 覗き穴結合
* GRU
    * リセットゲート
    * 更新ゲート
* BiRNN (Bidirectional RNN)　過去から未来、未来から過去の２方向の時系列の依存関係を考慮するRNN
* RNN Encoder-Decoder
    * Sequence-to-Sequenceモデル　入力だけでなく、出力も時系列データとして得られる。入出力が文章である自然言語処理によく用いられる。たとえば、翻訳や質問への回答など。

## 自然言語処理
* one-hotエンコーディング
* パディング

## 自動生成
* GAN
* VAE

## ライブラリ
* Tensorflow
* Theano
* Caffe
* Chainer
* Torch
* Keras
* Numpy
* Scipy
* Matplolib