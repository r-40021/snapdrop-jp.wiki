[Snapdrop JP に戻る](https://share.frogapp.net)

# 使い方 / ディスカッション
* [Video Instructions](https://www.youtube.com/watch?v=4XN02GkcHUM) (謝辞: [TheiTeckHq](https://www.youtube.com/channel/UC_DUzWMb8gZZnAbISQjmAfQ))
* [idownloadblog](http://www.idownloadblog.com/2015/12/29/snapdrop/)
* [thenextweb](http://thenextweb.com/insider/2015/12/27/snapdrop-is-a-handy-web-based-replacement-for-apples-fiddly-airdrop-file-transfer-tool/)
* [winboard](http://www.winboard.org/artikel-ratgeber/6253-dateien-vom-desktop-pc-mit-anderen-plattformen-teilen-mit-snapdrop.html)
* [免費資源網路社群](https://free.com.tw/snapdrop/)
* [Hackernews](https://news.ycombinator.com/front?day=2020-12-24)
* [Reddit](https://www.reddit.com/r/Android/comments/et4qny/snapdrop_is_a_free_open_source_cross_platform/)
* [Producthunt](https://www.producthunt.com/posts/snapdrop)

# よくある質問
## PWAをインストールできない
Chromium 系ブラウザー (Chrome、Edge、Brave 等) を使用している場合は、アドレスバー右端の「インストール」ボタンをクリックすると簡単にインストールできます。(下図参照)

![PWA のインストール](https://user-images.githubusercontent.com/75155258/197235496-1c924610-3ef3-4e31-83e6-b9d007f9a93c.png)


## 通信相手のデバイスが画面に表示されるが、データの送受信ができない
ファイアウォールの設定をご確認ください。  
Linux の firewalld では、ゾーンを public や work ではなく home に変更すると動作することが確認されています。(もっといい設定がある場合は [Issue](https://github.com/r-40021/snapdrop-jp/issues) で教えていただけると幸いです。)

また、Firefox ではデータの送信はできても受信ができないことがあります。お手数をおかけしますが、Chromium 系のブラウザー (Chrome、Edge、Brave 等) をご使用ください。  

普段 Firefox を使っていて、Snapdrop JP を使うためだけにブラウザを切り替えるのが面倒という場合は、[PWA のインストール](#PWAをインストールできない)が役立つと思います。  
Snapdrop JP をアプリのようにホーム画面に配置したり、タスクバーやスタートメニューにピン留めしたりできるので便利です。

Linux の場合は、[ウェブサイトをアプリ化できるソフトウェア](https://gihyo.jp/admin/serial/01/ubuntu-recipe/0236)があるので、そちらを使うのも一つの方法です。  
Arch 系なら AUR から `yay -S webapp-manager` でインストールできます。

## 通信はサーバーを経由しますか？
WebRTC がブラウザでサポートされている場合は P2P が使われ、端末間のみでデータの送受信が行われます。サーバーは通信相手の情報を取得するためにのみ使用され、ファイル転送のときにはサーバーを経由しません。

## "デバイスの表示名"はどのように決められていますか？
「デバイスの表示名」は、全国の市区町村名の中からランダムに選ばれています。  
自分が住んでいる市区町村名が出たらラッキーかもしれません！

使用している市区町村の名称の一覧は[[こちら|"デバイスの表示名"に使用される市区町村名一覧]]からご覧いただけます。

## 送信したファイルはサーバーに保存されますか？
ファイルの送受信はサーバーを経由することなく行われるため、送信したファイルがサーバーに保存されることは一切ありません。そもそも、 Snapdrop JP にはデータベースがありません。

気になる方は[サーバーのプログラム](https://github.com/r-40021/snapdrop-jp/blob/main/app.js)をご覧ください。もっとも、サーバーを経由してファイルの送受信が行われていたとしても、WebRTC によって転送中のファイルは暗号化されるのでサーバーはそれを読み取ることができません。

## コンピューター間の通信は暗号化されますか？
はい。ファイルは WebRTC によって暗号化され、送信されます。

## Snapdrop JP を多機能化しないのはなぜですか？
Snapdrop JP はシンプルさを重視しています。機能を増やすと複雑で使いづらいアプリになる恐れがあるため、新機能案に関しては慎重に検討しています。

Snapdrop JP を特殊な状況にも対応できるようにするのではなく、"普通の使い方"を快適にできるようにしていきたいです。それが故に新機能のご提案をお断りすることがありますがご了承下さい。

※ [Insanely Simple: The Obsession that Drives Apple's Success](https://www.amazon.com/Insanely-Simple-Ken-Segall-audiobook/dp/B007Z9686O) や [Thinking, Fast and Slow](https://www.amazon.com/Thinking-Fast-Slow-Daniel-Kahneman/dp/0374533555) を読むと、シンプルさについてより学ぶことができます。

## Snapdrop JP を支援するにはどうしたらいいですか？
以下のような方法があります。

* [本家「Snapdrop」の運営費を支援する](https://www.paypal.com/donate/?hosted_button_id=FTP9DXUR7LA7Q)
* [バグ報告、フィードバック、提案](https://github.com/r-40021/snapdrop-jp/issues)
<br>問題によっては本家の方の修正が必要になることもありますが、よくわからない場合はとりあえず Snapdrop JP の Issue に報告してください。日本語での相談も大歓迎です。
<br>必要に応じて Snapdrop JP の開発者が本家の方に Issue を出します。
* [SNS で Snapdrop JP をシェアする](https://twitter.com/intent/tweet?text=https://snap-jp.herokuapp.com)
* バグを修正してプルリクエストを出す
* セキュリティの分析および提案を行う

# "非公式の"インスタンス
他の方が運営している、非公式インスタンスの一覧です。

- https://snapdrop.k26.ch/
- https://snapdrop.9pfs.repl.co/
- https://filedrop.codext.de/
- https://s.hoothin.com/
- https://www.wulingate.com/
- https://snapdrop.fairysoft.net/
- https://airtransferer.web.app/
- https://drop.wuyuan.dev/

免責事項：上記のインスタンスを運営する方と Snapdrop および Snapdrop JP の運営者は一切関係がありません。また、上記のインスタンスについてコードチェック等の検証は行っていません。利用は自己責任でお願い致します。

# サードパーティ製アプリ
サードパーティ製アプリの一例です。

この「Snapsrop JP」も同様にサードパーティ製アプリに含まれます。

1. [Snapdrop Desktop App](https://github.com/alextwothousand/snapdrop-desktop) Electron 製デスクトップアプリです。 (謝辞: [alextwothousand!](https://github.com/alextwothousand/)).

1. [Snapdrop Android App](https://github.com/fm-sys/snapdrop-android) 他のアプリで「共有」ボタンを押すだけで手軽に Snapdrop でファイルを共有できます。

1. [Snapdrop Flutter App](https://github.com/congnguyendinh0/snapdrop_flutter)

1. [Snapdrop iOS App](https://github.com/CDsigma/Snapdrop-iOS-App)

1. [Snapdrop Node App (with completely Node server)](https://github.com/Bellisario/node-snapdrop)

1. [SnapDrop VSCode Extension](https://github.com/Yash-Garg/snapdrop-vsc)

1. あなたも作ってみよう！
