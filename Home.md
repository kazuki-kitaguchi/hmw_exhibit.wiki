# Wiki
## アプリの仕様
編集中
## 開発中のナレッジ
###  .gitignoreへファイル設定を追加したが、プッシュ後に反映されていない場合に実施するコマンド
git rm -r --cached .

git add .

git commit -m ".gitignore へ追加したが反映されていない為、再コミット"

git push origin (branch)
