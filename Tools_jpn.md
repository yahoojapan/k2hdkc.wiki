# ツール類 [![To Japanese](jp.png "Tools")](Tools)

`k2hdkc` にて提供するツールには、以下のものがあります。

`k2hdkclinetool`
* `k2hdkc`クライアントノード上で動作する`k2hdkc`クライアントプログラムです。
* `k2hdkc`クラスタの持つデータへの更新、削除、移動など全てのテスト、操作ができます。
* `k2hlinetool`の`k2hdkc`版であり同様の機能を提供します。

## デバッグ方法
`k2hdkc`クラスタ、`k2hdkc`クライアントライブラリは、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki),[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)を含む構成であるため、`k2hdkclinetool`だけではデバッグできないケースがあります。

`k2hdkc`クラスタ、`k2hdkc`クライアントライブラリの動作確認、デバッグを行う場合には以下のツール、設定などを利用するようにしてください。

| tools/settings | component | description |
|-|-|-|
| [`k2hdkclinetool`](https://github.com/yahoojapan/k2hdkc/wiki/k2hdkclinetool_jpn) | `k2hdkc` | テストクライアントノードツールであり、`k2hdkc`クライアントノードからの`k2hdkc`クラスタのデータへの操作などをテストできます。 |
| [`chmpxstatus`](https://github.com/yahoojapan/chmpx/wiki/Tools) | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)が提供するツールであり、[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)で構成されたクラスタの情報を取得・表示などできます。 |
|CHMDBGMODE と CHMDBGFILE 環境変数 | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)プロセス、ライブラリの動作ログを出力するための環境変数です。これらの値を設定することで、[`chmpx`](https://github.com/yahoojapan/chmpx/wiki)の動作確認、ログメッセージを確認できます。 <br />シグナルUSR1を使いCHMDBGMODEのレベル変更もできます。[環境変数](https://github.com/yahoojapan/k2hdkc/wiki/Environments_jpn)を参照してください。|
|[`k2hlinetool`](https://github.com/yahoojapan/k2hash/wiki/Tools) | [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)	| ローカル[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ファイルのテストを行うことができるツールです。このツールを使い、`k2hdkc`クラスタのサーバーノードの保持するデータ（[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ファイル）の状態を確認したり、データ変更・参照などできます。|
|K2HDBGMODE と K2HDBGFILE 環境変数|	[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) | [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ライブラリの動作ログを出力するための環境変数です。これらの値を設定することで、[`k2hash`](https://github.com/yahoojapan/k2hash/wiki)ライブラリを通した操作の動作確認、ログメッセージを確認できます。<br />シグナルUSR1を使いK2HDBGMODEのレベル変更できます。[環境変数](https://github.com/yahoojapan/k2hdkc/wiki/Environments_jpn)を参照してください。|
