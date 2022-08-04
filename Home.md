## 使い方 / ディスカッション
* [Video Instructions](https://www.youtube.com/watch?v=4XN02GkcHUM) (謝辞: [TheiTeckHq](https://www.youtube.com/channel/UC_DUzWMb8gZZnAbISQjmAfQ))
* [idownloadblog](http://www.idownloadblog.com/2015/12/29/snapdrop/)
* [thenextweb](http://thenextweb.com/insider/2015/12/27/snapdrop-is-a-handy-web-based-replacement-for-apples-fiddly-airdrop-file-transfer-tool/)
* [winboard](http://www.winboard.org/artikel-ratgeber/6253-dateien-vom-desktop-pc-mit-anderen-plattformen-teilen-mit-snapdrop.html)
* [免費資源網路社群](https://free.com.tw/snapdrop/)
* [Hackernews](https://news.ycombinator.com/front?day=2020-12-24)
* [Reddit](https://www.reddit.com/r/Android/comments/et4qny/snapdrop_is_a_free_open_source_cross_platform/)
* [Producthunt](https://www.producthunt.com/posts/snapdrop)

## よくある質問
### PWAをインストールできないのですが？
もしChromium系ブラウザ(Chrome、Edge、Brave 等)を使っている場合は、[Snapdrop JP](https://snap-jp.herokuapp.com)を表示中に右上の「インストール」ボタンを押せば簡単にインストールできます。(下図参照)

![PWAのインストール](https://user-images.githubusercontent.com/75155258/182784306-eb843db4-00f2-4339-b0a6-4667c899ec31.png)


### どうやって接続しているのですか？P2Pでデバイス同士を直接つないでいるのですか、それとも第三者のサーバーを経由しているのですか？
WebRTC がブラウザでサポートされている場合はP2Pが使われます。WebRTCはシグナリングサーバーを必要としますが、接続を確立するためにのみ使用され、ファイル転送には関与しません。

※シグナリングサーバー…通信相手の情報を得るためのサーバー

### プライバシーはどうなんですか？送信したファイルは第三者のサーバーに保存されるのですか？
送信したファイルがサーバーに保存されることは一切ありません。ファイルは二者間でのみ送信されます。また、 Snapdrop JP はデータベースを持っていません。気になる方は[サーバー](https://github.com/r-40021/snapdrop-jp/blob/main/index.js)を見てみてください。仮に Snapdrop JP が転送されたファイルを見ることができたとしても、WebRTC によって転送中のファイルは暗号化されるので、サーバーはそれを読み取ることができません。

### セキュリティはどうなんですか？コンピューター間の通信は暗号化されているのですか？
はい。ファイルは WebRTC によって暗号化され、送信されます。

### Snapdrop JP を多機能化しないのはなぜですか？
Snapdrop JP はシンプルさを追求しています。そのため、ユーザーインターフェースは非常にシンプルです。ある機能が他の機能に干渉する恐れがあるため、機能を増やせば複雑さが二次関数的に増加します。そのため、機能に関しては慎重に選択しています。Snapdrop JP は、「ファイル転送」を突き詰めていきます。
特殊な状況にも対応できるようにするのではなく、"普通の使い方"を快適にできるようにしています。シンプルにするために機能要求をお断りすることがありますが、そんなに落ち込む必要はありません。

もし、シンプルさについてもっと学びたい場合は、[Insanely Simple: The Obsession that Drives Apple's Success](https://www.amazon.com/Insanely-Simple-Ken-Segall-audiobook/dp/B007Z9686O) や [Thinking, Fast and Slow](https://www.amazon.com/Thinking-Fast-Slow-Daniel-Kahneman/dp/0374533555) を読んでみてください。

### Snapdrop JPは素晴らしいので、ぜひ支援したいです！
* [本家「Snapdrop」の運営費を支援する](https://www.paypal.com/donate/?hosted_button_id=FTP9DXUR7LA7Q)
* [バグ報告、フィードバック、提案](https://github.com/r-40021/snapdrop-jp/issues)
<br>問題によっては本家の方の修正が必要になることもありますが、よくわからない場合は Snapdrop JP の Issue に報告してください。日本語での相談も大歓迎です。
<br>必要に応じて日本語版の開発者が本家の方に Issue を出します。
* SNS で Snapdrop JP をシェアする
* バグを修正してプルリクエストを出す
* セキュリティの分析および提案を行う



## サードパーティ製アプリ
いくつかのサードパーティ製アプリの一覧です。

この「Snapsrop JP」も同様にサードパーティ製アプリに含まれます。

1. [Snapdrop Desktop App](https://github.com/alextwothousand/snapdrop-desktop) Electron 製アプリです。 (謝辞: [alextwothousand!](https://github.com/alextwothousand/)).

1. [Snapdrop Android App](https://github.com/fm-sys/snapdrop-android) 他のアプリで「共有」ボタンを押せば、ワンタップで Snapdrop を開いてファイルを送信できます。

1. [Snapdrop Flutter App](https://github.com/congnguyendinh0/snapdrop_flutter)

1. [Snapdrop iOS App](https://github.com/CDsigma/Snapdrop-iOS-App)

1. [Snapdrop Node App (with completely Node server)](https://github.com/Bellisario/node-snapdrop)

1. [SnapDrop VSCode Extension](https://github.com/Yash-Garg/snapdrop-vsc)

1. 自由に作ってみてください！
