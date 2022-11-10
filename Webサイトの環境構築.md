〇condaプロントを開き、『conda activate "自分の仮想環境"』で、自分が作成した仮想環境に入る

　※自分が作成した仮想環境を覚えていない場合、『conda info -e 』で仮想環境の確認をする

〇https://www.enterprisedb.com/downloads/postgres-postgresql-downloadsにアクセスし、
　Windows x86-64の最新版のpostgresqlをインストールする

〇postgresqlのインストーラを開き、インストールする
　※パスワードは、sotukenにする

〇condaプロント内で、postgresqlをインストールする
  conda install postgresql

〇インストールしたpostgresqlのバージョンを確認する
  psql --version
 
〇pipコマンドをインストールする
　conda install pip

〇ドライバをインストールする
　pip install psycopg2-binary

〇PostgreSQLにログインする
　psql -U postgres
  ※パスワードは『sotuken』

〇データベースの作成
  create database aichan;

〇データベースが生成されたか確認する
  \l

〇PostgreSQLからログアウトする
　\q

〇djangoをインストールする
  pip install django

〇インストールしたパッケージを確認する
　conda list

postgresql、ドライバ、djnagoがインストールできたことを確認できた場合、ミッション完了！

※パッケージの依存性が原因でインストールできない場合は、仮想環境を作り直す

〇GitHubからmainブランチをpullする
 git pull origin main

〇condaプロントで、sotuken/aichanまで移動し、python manage.py runserverでローカルサーバを動かす

〇ブラウザでhttp://127.0.0.1:8000にアクセスし、index.htmlが表示されるか確認する