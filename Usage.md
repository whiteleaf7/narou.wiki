# Usage

各コマンドの usage を全て記載します。基本的に `narou <command>` でヘルプが表示されますが、一部引数を省略した場合の動作が定義されている場合がありますので、確実にヘルプを表示するには `narou <command> --help` もしくは `narou <command> -h` を使用して下さい。

## narou
```plain
Narou.rb ― 小説家になろうダウンローダ＆縦書用整形スクリプト

 Usage: narou <command> [arguments...] [options...]

 コマンドの簡単な説明:
   download     指定した小説をダウンロードします
   update       小説を更新します
   list         現在管理している小説の一覧を表示します
   convert      小説を変換します。管理小説以外にテキストファイルも変換可能
   diff         アップデートされた小説の変更点を表示します
   setting      各コマンドの設定を変更します
   alias        小説のIDに紐付けた別名を作成します
   inspect      小説状態の調査状況ログを表示します
   send         変換したEPUB/MOBIを電子書籍端末に送信します
   folder       小説の保存フォルダを開きます
   browser      小説の掲載ページをブラウザで開きます
   remove       小説を削除します
   freeze       小説の凍結設定を行います
   help         このヘルプを表示します
   version      バージョンを表示します
   init         AozoraEpub3 の再設定を行います

  各コマンドの詳細は narou <command> -h/--help を参照してください。
  各コマンドは先頭の一文字か二文字でも指定できます。
  (e.g. `narou d n4259s', `narou fr musyoku')
```

## narou download
```plain
Usage: narou download <target> [<target2> ...] [options]

  ・ダウンロードしたい小説のNコードもしくはURLを指定して下さい。
  ・一度に複数の小説を指定する場合は空白で区切って下さい。
  ・ダウンロード終了後に変換処理を行います。ダウンロードのみする場合は-nオプションを指定して下さい。
  ・すでにダウンロード済みの小説の場合は何もしません。
  ・ダウンロード済みの小説を再度ダウンロードする場合、IDや小説名を指定出来ますが、-fオプションを付けて下さい。

  Example:
    narou download n9669bk
    narou download http://ncode.syosetu.com/n9669bk/
    narou download n9669bk http://ncode.syosetu.com/n4259s/
    narou download 0 1 -f
    narou download n9669bk -n

  Options:
    -f, --force          ダウンロード済みでも強制ダウンロードして上書きする
    -n, --no-convert     変換をせずダウンロードのみ実行する
```

## narou update
```plain
Usage: narou update [<target> <target2> ...] [option]

  ・管理対象の小説を更新します。
    更新したい小説のNコード、URL、タイトル、IDもしくは別名を指定して下さい。
    IDは narou list を参照して下さい。
  ・対象を指定しなかった場合、すべての小説の更新をチェックします。
  ・一度に複数の小説を指定する場合は空白で区切って下さい。

  Example:
    narou update               # 全て更新
    narou update 0 1 2 4
    narou update n9669bk 異世界迷宮で奴隷ハーレムを
    narou update http://ncode.syosetu.com/n9669bk/

  Options:
    -n, --no-convert     変換をせずアップデートのみ実行する
```
