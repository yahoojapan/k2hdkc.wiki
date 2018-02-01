# Tools [![To Japanese](en.png "Tools_jpn")](Tools_jpn)
`k2hdkclinetool` is a client tool on a client node which provides all kinds of operations to data on the `k2hdkc` cluster.
`k2hdkclinetool` is just like the `k2hlinetool` in [`k2hash`](https://github.com/yahoojapan/k2hash/wiki).

## How to debug
`k2hdkclinetool` is a useful tools, but many other tools and settings should be used to debug and understand the components behavior because the `k2hdkc` cluster and the `k2hdkc` client consist of several components as [`k2hash`](https://github.com/yahoojapan/k2hash/wiki), [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) and `k2hdkc`.

| tools/settings | component | description |
|-|-|-|
| [`k2hdkclinetool`](https://github.com/yahoojapan/k2hdkc/wiki/k2hdkclinetool) | `k2hdkc` | all kinds of operations to data on the `k2hdkc` cluster. |
| [`chmpxstatus`](https://github.com/yahoojapan/chmpx/wiki/Tools) | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) | getting the cluster information from [`chmpx`](https://github.com/yahoojapan/chmpx/wiki). |
|CHMDBGMODE and CHMDBGFILE environment variables| [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) | [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) log level. Sending signal USR1 is another way to change the log level. See [Environments](https://github.com/yahoojapan/k2hdkc/wiki/Environments) in more details.|
| [`k2hlinetool`](https://github.com/yahoojapan/k2hash/wiki/Tools) | [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)	| all kinds of operation to the [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) file. `k2hdkc` server processes handle the [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) data files. You can view them with `k2hlinetool`.|
|K2HDBGMODE and K2HDBGFILE environment variables|	[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) | [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) log level. Sending signal USR1 is another way to change the log level. See [Environments](https://github.com/yahoojapan/k2hdkc/wiki/Environments) in more details.|
