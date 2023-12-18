# Github操作方法
### 今いるブランチの確認
ブランチは，**追加する機能ごと**に作成していきます。  
作業に取り掛かる前に、`todo_app_dev`からブランチを切りましょう。  
以下のコマンドで、現在いるブランチを確認します。
```bash
git branch
-------------------------
* main
  todo_app_dev
```
`*`がついているブランチが、今いるブランチ
### ブランチの移動
`todo_app_dev`からブランチを切るので、  
`todo_app_dev`以外にいたら、`todo_app_dev`に移動
```bash
git checkout todo_app_dev
```

### ブランチ作成・移動
<img width="326" alt="image" src="https://github.com/Matsumae-lab-dev/teamA/assets/96244711/a575ca79-38f6-4436-b6e9-5a150532fb30"><br>
[ISSUEタブ](https://github.com/Matsumae-lab-dev/teamA/issues)から、自分が担当するISSUEの番号を確認します。  
`issue/番号`でブランチを切りましょう。
```bash
例: git branch issue/22
```
あとは、ブランチに移動して作業に取り掛かるだけです！  
```bash
git checkout ブランチ名
```


## 作業内容をGithubにアップロードする
作業が完了したら、以下のコマンドでGithubにアップロードします。
### アップロードするファイルを選ぶ
```bash
git add .
```
※「 . 」はすべてのファイルという意味
### コミットする(まだアップロードされてない)
```bash
例: git commit -m "入力フォームの作成"
```

### プッシュする(ここでアップロード)
```bash
git push origin ブランチ名
```