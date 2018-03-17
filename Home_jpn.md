# k2hdkcとはなんですか？ [![To English](jp.png "Home")](Home)
k2hdkc（**k2h**ash based **d**istributed **k**vs **c**luster）は、Yahoo! JAPANオリジナルのNoSQL（key value store）ライブラリk2hashをベースとしたオープンソースの分散KVS（Key Value Store）です。

# 背景
Yahoo! JAPANではさまざまな分散KVS製品を使っていますが、`k2hdkc`は、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)をベースに、高速、高可用性、拡張性、低メンテナンスコストなどを目的として開発されました。`k2hdkc`という分散KVSを作ることで、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) の性能と[`chmpx`](https://github.com/yahoojapan/chmpx/wiki) のスケーラビリティと冗長性を維持しつつ、運用コストをさげることにも成功しました。[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) と[`chmpx`](https://github.com/yahoojapan/chmpx/wiki) は、2016年にすでにオープンソース化されている製品です。
* [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)  
大量のキーやデータを扱える、高速かつオリジナルな機能を持ったkvsライブラリ
* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  
ネットワークをまたぐプロセス間におけるバイナリ通信を行うための通信ミドルウエア

# 概要
`k2hdkc`クラスタは、複数のサーバーノードで構成されています。`k2hdkc`へアクセスするクライアントプログラムからは`k2hdkc`ライブラリのAPIを利用するだけでアクセスできる構成となっています（図1を参照）。

![Figure.1](Home_jpn_fig1.png "Overview")
*図1. 概要*

サーバーノードは、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)データ、[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)（サーバーノード）、`k2hdkc`プログラムで構成されています。

* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) （サーバーノード）  
`k2hdkc`プログラムおよび[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)への操作は[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)プロセスを通した通信コマンドで実現されています。
* `k2hdkc`  
`k2hdkc`プログラムが、[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)（サーバーノード）からの通信コマンドを処理し、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ファイルを管理し、操作します。
* [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)  
[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ファイルにはデータが保存されます。

クライアントは、2つのコンポーネントで構成されます。
* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  
[`chmpx`](https://github.com/yahoojapan/chmpx/wiki) プロセスは、クラスタのサーバーノードの障害があった場合でも、耐久性のある通信を提供します。
* `k2hdkc`ライブラリを利用したクライアントプロセス  
[`chmpx`](https://github.com/yahoojapan/chmpx/wiki) を通して通信コマンドで`k2hdkc`クラスタの操作を行います。
