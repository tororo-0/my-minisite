## 使ったコマンド
```
mkdir git_kadai1                     # 課題用のフォルダを作る
git init                             # フォルダをGitで管理できるようにする
git add .                            # 変更をコミット対象に入れる（ファイル名指定でも可）
git commit -m "メッセージ"            # 変更を記録する
git switch -c feature/○○             # ブランチを作って移動する（header・footer・colorの3本で使用）
git switch main                      # mainブランチに戻る
git merge feature/○○                 # ブランチの変更をmainに取り込む（colorのときにコンフリクト発生→手で直して解消）
git tag -a v1.0 -m "最初の完成版"     # 完成版にv1.0の目印を付ける
history                              # 今までに打ったコマンドの履歴を表示する
git log --oneline --graph --all      # コミット履歴をグラフで表示する
```

## 学んだこと
今までなんとなく使っていたGitの使い方（コンフリクトが起こる原因、mergeやswitchの仕組み）が少しわかった。
これまではソース管理タブのボタンを押してコミットなどをしていたが、全部ターミナル上でできるのはとてもスマートで良いと感じた。