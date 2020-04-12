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
$git branch
* features/ytskmt14
  master
```

### ソースの編集

git-demoディレクトリ配下は、下記のような構造になっているかと思います。

```sh
$ pwd
~/workspaces/git/git-demo
$ tree
.
└── test.txt
```

`test.txt`ファイルを開いて編集しましょう。

**編集前**
```
This is a test text.
```

**編集後**
```
This is a test text.

Sample text for git tutorial.
```

### ステージングに追加(add)

編集したファイルをローカルリポジトリに追加する前に、ステージングというところに追加してあげる必要があります。

（ローカルリポジトリにコミットしたいファイルを抽出するステップです。）

```sh
# ステージングに追加します
$ git add ./test.txt
# 今回の場合、ディレクトリ配下にはtest.txtしかないので、
# 全てステージングに追加する下記のコマンドでも大丈夫です。
# $ git add .
```

### ローカルリポジトリへのコミット（commit）
先ほどaddしたソースをローカルリポジトリへコミットします。

```sh
# フォーマット
# $ git commit -m "コミットメッセージ"
$ git commit -m "modify test.txt"
[features/ytskmt14 46c9668] modify test.txt
 1 file changed, 3 insertions(+), 1 deletion(-)
# コミットログも確認できます。
# $ git log
# commit 46c9668836c542ef3d930fb8c5ab721859a42507 (HEAD -> features/ytskmt14)
# Author: yuta sakamoto <sorigeeeen@gmail.com>
# Date:   Sun Apr 12 17:43:00 2020 +0900
# 
#     modify test.txt
```

### リモートリポジトリへのプッシュ（push）
```sh
# フォーマット
# $ git push -u origin [pushしたいブランチ名]
$ git push -u origin features/ytskmt14
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 287 bytes | 287.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
remote: 
remote: Create a pull request for 'features/ytskmt14' on GitHub by visiting:
remote:      https://github.com/ytskmt14/git-demo/pull/new/features/ytskmt14
remote: 
To https://github.com/ytskmt14/git-demo.git
 * [new branch]      features/ytskmt14 -> features/ytskmt14
Branch 'features/ytskmt14' set up to track remote branch 'features/ytskmt14' from 'origin'.
```


[githubのリポジトリ](https://github.com/ytskmt14/git-demo/branches)に追加されているので、確認してみましょう！