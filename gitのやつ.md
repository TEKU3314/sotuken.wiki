●Git 環境の構築　および　Linuxコマンドの練習

〇git configでユーザー名とメールアドレスの設定
git config --global user.name "githubの登録名前"
git config --global user.email "githubの登録メールアドレス"

〇Ubuntsを開いて、ドキュメントに移動する
cd /mnt/c/Users/r4a1/Documents

〇githubを開いて、アクセストークンを設定する
右上のアイコン　→　Developer settings　→　Personal acess tokens →　Token(classic)
→右上のgenerate token(classic)

Noteに適当な文字を入力し、repoに☑を入れ、アクセストーンを生成する
★★★この際に、アクセストークンをコピーして控えておく★★★

〇clone用のURLを生成する
https://ghp_xxxxxxxxxxxxxxxxxxxxxxx@github.com/TEKU3314/sotuken.git
※ghp_xxxxxxxxxxxxxxxxxxは先程控えたアクセストークン

〇クローンする
git　clone　https://ghp_xxxxxxxxxxxxxxxxxxxxxxx@github.com/TEKU3314/sotuken.git

〇ディレクトリの移動
cd sotuken

〇ファイルの確認
ls -al

〇ブランチ（自分の開発環境）の作成　＋　移動
git checkout -b <自分の名前>
※branchの名前は大事なので、人から見てわかるようにする

〇ブランチの確認
git branch 

〇ファイルの作成
touch <ファイル名>
※ここでは、名前＋.txtを作成してほしい

〇pushする
　git add .
  git commit -m 'メッセージ'
　※メッセージ内容は『初コミット』で
　git push origin <ブランチ名>
