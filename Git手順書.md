〇ローカルリポジトリに移動する
　Ubuntsを開き、cd /mnt/c/Users/r4a1/Documetns/sotukenに移動する
　※PCによって多少違いがあるので、tabで補完する　

〇リモートリポジトリからpullする
　git pull origin main

〇ブランチを作成・移動する
　git checkout -b ブランチ名

〇ブランチを移動する
　git checkout ブランチ名
※自分のブランチで作業する

〇ブランチを確認する
　git branch

〇addする
　git add .

〇コミットする
　git commit -m 'メッセージ内容'

〇pushする
  git push origin 自分のブランチ

-------------------------------------------------------------------------------------

〇githubを開いて、アクセストークンを設定する
右上のアイコン　→　Developer settings　→　Personal acess tokens →　Token(classic)
→右上のgenerate token(classic)

Noteに適当な文字を入力し、repoに☑を入れ、アクセストーンを生成する
★★★この際に、アクセストークンをコピーして控えておく★★★

〇clone用のURLを生成する
https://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@github.com/TEKU3314/sotuken.git
※ghp_xxxxxxxxxxxxxxxxxxは先程控えたアクセストークン

〇クローンする
git　clone　https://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@github.com/TEKU3314/sotuken.git
　