Home
====

Narou.rb 説明書
--------------
- [概要](#summary)
- [操作画面](#screencapture)
- [作った人](#author)
- [必須ツール](#require_tools)
- [インストール](#how_to_install)
- [注意](#attention)
- [使い方](#how_to_use)
- [アップデート](#how_to_update)
- [サポート](#support)
- [動作環境](#platform)
- [添付のDMincho.ttfについて](#about_dmincho_font)
- [更新履歴](#changelog)

<a name="summary"/>概要 - Summary
---------------------------------
このアプリは[小説家になろう](http://syosetu.com/)、[小説を読もう！](http://yomou.syosetu.com/)で公開されている小説の管理、及び電子書籍データへの
変換を支援します。縦書き用に特化されており、横書き用に特化されたWEB小説を違和感なく縦書きで読むことが出来るようになります。
また、校正機能もありますので、小説としての一般的な整形ルールに矯正します。（例：感嘆符のあとにはスペースが必ずくる）

[ノクターンノベルズ](http://noc.syosetu.com/)及び[ムーンライトノベルズ](http://mnlt.syosetu.com/)にも対応しています。

**NEW!!**
[ハーメルン](http://syosetu.org/)、[Arcadia](http://www.mai-net.net/)（理想郷）、[暁](http://www.akatsuki-novels.com/)にも対応しました！

全てコンソールで操作するCUIアプリケーションです。

簡単にまとめると以下の様なことが出来ます。

1. 小説家になろうから小説をダウンロード
2. ダウンロードした小説の更新管理(新規投稿、改稿された既存話をダウンロード)
3. 縦書きで読みやすい様にがっつり変換（校正、整形）
4. AozoraEpub3、kindlegenによるEPUB/MOBI出力
5. 接続されている端末に送信

１～５はすべて自動化されていて、利用者がほとんど操作をしなくても良いように設計されています。（各コマンドを使うことにより、ダウンロードのみ、変換のみ、送信のみ、なども可能です）

上で説明していない機能もまだあります。（更新された小説のどこが変更されたかを目視するdiffなど）

[縦書き化に際してやっていることのリストを作成しました](http://whiteleaf.hatenablog.com/entry/2013/03/09/Narou.rb%E3%81%AE%E7%B8%A6%E6%9B%B8%E5%8C%96%E3%81%A7%E3%82%84%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E3%81%93%E3%81%A8)。結構色々やってます！

<a name="screencapture"/>操作画面 - ScreenCapture
-------------------------------------------
![ScreenCapture](https://raw.github.com/wiki/whiteleaf7/narou/images/narou_cap.gif)

<a name="author"/>作った人 - Author
----------------------------------
* whiteleaf
* Twitter: https://twitter.com/sasalove7
* Blog: http://whiteleaf.hatenablog.com/
* GitHub: https://github.com/whiteleaf7/narou

<a name="require_tools"/>必須ツール - Require tools
---------------------------------------------------
* Ruby 2.1.0以上
	* Windows: [RubyInstaller](http://rubyinstaller.org/) (32bit版推奨)
	* Mac: rbenvやrvmで最新を入れることを推奨
	* Linux: ソースからビルドするなり
* [AozoraEpub3 1.1.0系(b29以上)](http://www18.atwiki.jp/hmdev/pages/21.html)
* Java7以上（AozoraEpub3で必須）
* [kindlegen 2.8以降](http://www.amazon.com/gp/feature.html?ie=UTF8&docId=1000765211) (Kindleを使うなら)

<a name="how_to_install"/>インストール - How to install
-------------------------------------------------------
### わかってる人向け：
```
gem install narou
```
でインストール出来ます。`narou` とタイプしてヘルプを参照して下さい。

> Mac、Linuxでは `sudo gem install narou` としてインストールして下さい。rbenv等でインストールした場合は sudo は不要です。

*****

### 初心者向け：
必須ツールのインストールを含めて説明します。すでに導入済みの場合は読み飛ばして下さい。

ただし、AozoraEpub3 に関してだけは Narou.rb 用に別途新規インストールすることをオススメします。
それはこのアプリケーションが AozoraEpub3 用の構成ファイルを書き換えるからです。

> * Windowsユーザを対象に説明します。他のOSの場合は適宜読み替えて下さい。
> * 4番のkindlegenのインストールはKindleを使わない方は必要ありません。

1. [Java7](https://www.java.com/ja/download/manual_java7.jsp) をインストール。（入ってなければ）
2. Ruby をインストールします。
	- [RubyInstaller](http://rubyinstaller.org/)からインストールするのが簡単です。（RubyInstaller以外は動作確認はしていません）
	- Download → RubyInstallers の欄にある **Ruby 2.1.5** （x64がついてないほう）をダウンロードし、インストールします。
		- 途中で「環境変数PATHにパスを通す」というチェックボックスが出てくるのでチェックして下さい。
3. [AozoraEpub3](http://www18.atwiki.jp/hmdev/pages/21.html) をインストールします。
	- **AozoraEpub3-1.1.0bXX** をダウロード・解凍し、任意のフォルダにコピーします。
	- インストールしたフォルダを覚えておきましょう。4.及び6.で必要になります。
4. [kindlegen](http://www.amazon.com/gp/feature.html?ie=UTF8&docId=1000765211) をインストールします。
	- *I agree to terms of use* にチェックを入れ、 **KindleGen v2.x for Windows (XP, Vista, 7)** をダウンロードし、解凍します。
	- kindlegen.exe を **AozoraEpub3 をインストールしたフォルダにコピー** します。
5. Narou.rb をインストールします。コンソールを立ち上げ（Winキー+R→cmd と入力すれば立ち上がります）、
	```
	gem install narou
	```
	
	と入力します。

	もし
	> Gem::RemoteFetcher::FetchError: SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed

	と表示されてインストール出来ない場合、[こちら](http://qiita.com/shimoju/items/394818b4989b94680aaf)の対処方法を実践するか、もしくは
	```
	gem sources --add http://s3.amazonaws.com/production.s3.rubygems.org/
	```
	と入力してから、再度 `gem install narou` を実行して下さい。
6. 小説を管理するために好きな場所にフォルダを作成し、そのフォルダを初期化します。
	ここでは例えとして **C:\MyNovel** を管理用フォルダとして作成することで話を進めます。5.で立ち上げたコンソールで、
	```plain
	cd c:/
	mkdir MyNovel
	cd MyNovel
	narou init
	```
	
	と順番に入力します。`narou init`を入力したら、AozoraEpub3 のフォルダの入力を求められますので、
2.でインストールしたフォルダを入力して下さい(コンソールにエクスプローラからフォルダをドラッグで入力出来ます）。
	
	以下に narou init からのコンソールの表示例を記述します。
	```plain
	c:\MyNovel>narou init
	.narou/ を作成しました
	小説データ/ を作成しました
	------------------------------
	AozoraEpub3の設定を行います
		                          !!!WARNING!!!
	AozoraEpub3の構成ファイルを書き換えます。narouコマンド用に別途新規インストールし
	ておくことをオススメします
	
	AozoraEpub3のあるフォルダを入力して下さい
	(未入力でスキップ):
	>C:\Application\AozoraEpub3
	
	(次のファイルを書き換えました)
	～～ 以下略 ～～
	```

これで **C:\MyNovel** フォルダの中でNarou.rbの各種コマンドが使用できるようになります。

<a name="attention"/>注意 - Attention
-----------------------------------
**AozoraEpub3をアップデートした時の注意**

`narou init` をしたフォルダで、再度 `narou init` コマンドを実行し、AozoraEpub3 の設定を反映させて下さい。
特に AozoraEpub3 をアップデートした時は、設定ファイル等が初期化されてしまいますので、Narou.rbの設定を反映させるためにもこの作業が必要です。

**（narou init コマンドでデータが初期化されるということはありません）**

**Ruby本体をアップデートした時の注意**

Narou.rb は Ruby 本体の RubyGems というもので管理されています。Ruby 本体をアップデートした場合、RubyGems の状態もまっさらになりますので、 `gem install narou` を再度実行し新しく Narou.rb を入れなおして下さい。小説データは別のところで管理していますので、Ruby や Narou.rb のバージョンに関係なく扱うことが出来ます。

<a name="how_to_use"/>[[使い方]] - How to use
---------------------------------------

### [[基本的な使い方]]

### [[応用的な使い方]]

### [[小説をカスタマイズする]]

### [[テキストファイルを変換する]]

### [[各コマンドUsage一覧]]

<a name="how_to_update"/>アップデート - How to update
-----------------------------------------------------

Narou.rb 本体をアップデートするには、

```
gem update narou
```

とコンソールで実行して下さい。Narou.rb のバージョンは

```
narou version
```

で表示出来ます。

<a name="support"/>サポート - Support
-------------------------------------
https://twitter.com/sasalove7 , http://whiteleaf.hatenablog.com/

上記のツイッター及びブログで今後要望等を取り扱いたいと思います。

<a name="platform"/>動作環境 - Platform
---------------------------------------

### OS別動作状況

|OS名           |Rubyバージョン|動作|備考                                            |
|---------------|--------------|:--:|------------------------------------------------|
|Windows7       |Ruby 2.1.5    | ◎ |速いので推奨                                    |
|Windows7       |Ruby 1.9.2    | × |1.9.2以前は対応していません                   |
|Mac OS X       |Ruby 2.2.0    | ◎ |2.0に比べてかなり速いので入れられればオススメ    |
|Mac OS X       |Ruby 2.0.0    | ◎ |                                         |
|Linux          |Ruby 2.0.0    | ◎ |Ubuntu12で確認                                |
|Cygwin         |Ruby 1.9.3    | ◎ |動きます                      |
|Windows7       |JRuby 1.7.13  | ○ |Narou.rb v.1.6.0から対応。環境変数JAVA_OPTSに-Dfile.encoding=UTF8を設定する必要あり |
|Mac OS X       |JRuby 1.7.13  | ○ |Narou.rb v.1.6.0から対応      |

> ◎：動作確認済み、○：動くが一部怪しいところがあるかも、△：多分動くかも、×：動きません

ここに載っているのは一部です。載っていなくても動く可能性はあります。

### 端末の自動認識での対応リスト

send コマンドの対応端末。<br />
**出力したEPUBを手動でコピーする分には全く関係ありません。**

|電子書籍端末名      |対応状況|備考                                                          |
|--------------------|:------:|--------------------------------------------------------------|
|Kindle Paperwhite   |   ◎   |表示の確認も動作確認も済  |
|Kindle Voyage   |   ◎   |表示の確認も動作確認も済。この端末を元にチューニングしています|
|Kindle Fire         |   ×   |MTP接続に対応していないため、動きません                                    |
|Kobo シリーズ       |   ○   |情報を元に設定してありますが、動作未確認です。多分動きます    |
|Sony Reader シリーズ|   ○   |情報を元に設定、動作未確認                                          |
|他各種端末/アプリ   |   ？   |USBにつながるタイプならまだ望みはあります                     |

Kindle 以外については端末を所有していないため動作未確認ですが、動いてるようです。
Kindle 以外の環境の対応については、以下の情報があれば対応可能です。
- USB接続した場合のボリュームラベル(Windowsの場合。LinuxやMacOSXならマウントしたフォルダ名)
- 書籍データを保存するフォルダ名
- 対応電子書籍データの種類(.epubかどうか等)
- その他端末を認識するために必要そうな情報があれば

<a name="about_dmincho_font"/>添付のDMincho.ttfについて - About DMincho font
---------------------------------------------------------------------------
WEB小説でよく見かける「あ゛」のような表現を、縦書きでも再現するための濁点つきフォントです。

[青キン明朝フォント](http://a2k.aill.org/)をカスタマイズして使用しています。

オリジナルはIPA明朝フォントであり、ライセンスはIPAフォントライセンスv1.0の元に「派生プログラム」として
再配布されています。

ライセンスに基づく一般公開は以下のURLになります。また、
オリジナルなIPA明朝フォントに戻す場合、下記からDL出来るアーカイブに同梱の ipam.otf で上書きして下さい。

http://ux.getuploader.com/whiteleaf/download/23/ipam.rar

<a name="changelog"/>更新履歴 - ChangeLog
-----------------------------------------

[ChangeLog](https://github.com/whiteleaf7/narou/blob/master/ChangeLog.md) 参照

----

<small>「小説家になろう」は株式会社ヒナプロジェクトの登録商標です</small>