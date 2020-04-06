# Git Demo
ここでは、本リポジトリのソースをベースにGitで遊んでいきます。

## Step0 ： 事前準備

```sh
# gitのバージョン確認
$ git --version
git version 2.25.0
# 作業用ディレクトリの準備
$ mkdir -p workspaces/git
```

## Step1 : ローカルリポジトリの作成

今回は練習として、[本リポジトリ](https://github.com/ytskmt14/git-demo)をcloneして作業を開始します。


```sh
# 作業用ディレクトリにいることを確認
$pwd
/path/your/dir/workspaces/git
# リモートリポジトリをクローンする
$ git clone https://github.com/ytskmt14/git-demo
# git-demoディレクトリに移動
$ cd git-demo
```

## Step2 : ソースの編集

編集内容は基本的に自由でどう編集していただいても構いません。
「自由に」が苦手な方は、下記手順通りに編集してみてください。

※ 今回は、複数人の方が本リポジトリを触ることを想定しているので、ブランチを切ってもらいます。（下記手順参照）

### 作業用ブランチの作成

```sh
# 現在のブランチを確認
$ git branch
* master
# 作業用ブランチの作成
$ git checkout -b features/your-name
# 例
# $ git checkout -b features/ytskmt14
# Switched to a new branch 'features/ytskmt14'
# 現在のブランチを確認
# $git branch
# * features/ytskmt14
#   master
```


