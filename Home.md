[Snapdrop JP に戻る](https://snap-jp.herokuapp.com/)

## 使い方 / ディスカッション
* [Video Instructions](https://www.youtube.com/watch?v=4XN02GkcHUM) (謝辞: [TheiTeckHq](https://www.youtube.com/channel/UC_DUzWMb8gZZnAbISQjmAfQ))
* [idownloadblog](http://www.idownloadblog.com/2015/12/29/snapdrop/)
* [thenextweb](http://thenextweb.com/insider/2015/12/27/snapdrop-is-a-handy-web-based-replacement-for-apples-fiddly-airdrop-file-transfer-tool/)
* [winboard](http://www.winboard.org/artikel-ratgeber/6253-dateien-vom-desktop-pc-mit-anderen-plattformen-teilen-mit-snapdrop.html)
* [免費資源網路社群](https://free.com.tw/snapdrop/)
* [Hackernews](https://news.ycombinator.com/front?day=2020-12-24)
* [Reddit](https://www.reddit.com/r/Android/comments/et4qny/snapdrop_is_a_free_open_source_cross_platform/)
* [Producthunt](https://www.producthunt.com/posts/snapdrop)

## よくある(かもしれない)質問
### PWAをインストールできない
Chromium 系ブラウザ(Chrome、Edge、Brave 等)を使っている場合は、[Snapdrop JP](https://snap-jp.herokuapp.com)を表示中に右上の「インストール」ボタンを押せば簡単にインストールできます。(下図参照)

![PWAのインストール](https://user-images.githubusercontent.com/75155258/182784306-eb843db4-00f2-4339-b0a6-4667c899ec31.png)


### どうやって接続しているのですか？P2Pでデバイス同士を直接つないでいるのですか、それとも第三者のサーバーを経由しているのですか？
WebRTC がブラウザでサポートされている場合は P2P が使われます。WebRTC はシグナリングサーバーを必要としますが、接続を確立するためにのみ使用され、ファイル転送には関与しません。

※シグナリングサーバー…通信相手の情報を得るためのサーバー

### "デバイスの表示名"はどのように決められているのですか？
「デバイスの表示名」は、全国の市町村名の中からランダムに選ばれています。

使用している市町村の名称の一覧は[[こちら|"デバイスの表示名"に使用される市町村名一覧]]からご覧いただけます。

### プライバシーは守られていますか？送信したファイルは第三者のサーバーに保存されるのですか？
送信したファイルがサーバーに保存されることは一切ありません。ファイルは送信者と受信者の間でのみやり取りされます。また、 Snapdrop JP はデータベースを持っていません。気になる方は[サーバー](https://github.com/r-40021/snapdrop-jp/blob/main/index.js)を見てみてください。仮に Snapdrop JP が転送されたファイルを見ることができたとしても、WebRTC によって転送中のファイルは暗号化されるので、サーバーはそれを読み取ることができません。

### セキュリティは守られていますか？コンピューター間の通信は暗号化されるのですか？
はい。ファイルは WebRTC によって暗号化され、送信されます。

### Snapdrop JP を多機能化しないのはなぜですか？
ユーザーインターフェースが非常にシンプルなことからもわかるように、Snapdrop JP はシンプルさを追求しています。機能を増やそうとすると新機能が他の機能に干渉し、複雑さが急激に増加する恐れがあります。そのため、機能に関しては慎重に選択しています。Snapdrop JP は、「ファイル転送機能」を突き詰めていきます。

Snapdrop JP を特殊な状況にも対応できるようにするのではなく、"普通の使い方"を快適にできるようにしていきます。シンプルにするために機能要求をお断りすることがありますが、そんなに落ち込む必要はありません。

シンプルさについてもっと学びたい場合は、[Insanely Simple: The Obsession that Drives Apple's Success](https://www.amazon.com/Insanely-Simple-Ken-Segall-audiobook/dp/B007Z9686O) や [Thinking, Fast and Slow](https://www.amazon.com/Thinking-Fast-Slow-Daniel-Kahneman/dp/0374533555) を読んでみてください。

### Snapdrop JP を支援するにはどうしたらいいですか？
以下のような方法があります。

* [本家「Snapdrop」の運営費を支援する](https://www.paypal.com/donate/?hosted_button_id=FTP9DXUR7LA7Q)
* [バグ報告、フィードバック、提案](https://github.com/r-40021/snapdrop-jp/issues)
<br>問題によっては本家の方の修正が必要になることもありますが、よくわからない場合は Snapdrop JP の Issue に報告してください。日本語での相談も大歓迎です。
<br>必要に応じて日本語版の開発者が本家の方に Issue を出します。
* [SNS で Snapdrop JP をシェアする](https://twitter.com/intent/tweet?text=https://snap-jp.herokuapp.com)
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
