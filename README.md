# handson-gitflow



## 2つ目の認証鍵を作成していた場合のgithub接続の切り替え手順について

## 【手順1】新しいSSHキー（2つ目）を作成する
既存の鍵（id_ed25519）を上書きしないよう、-f オプションで新しいファイル名を指定して作成します。

```
Bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_sub -C "your_email@example.com"
※すべてエンター連打で進めてOKです。
```

## 【手順2】GitHubに新しい「公開鍵」を登録する
新しく作った公開鍵（.pub）の中身を表示し、コピーしてGitHub（syo-createアカウント）の [Settings] ＞ [SSH and GPG keys] に登録します。

Bash
cat ~/.ssh/id_ed25519_sub.pub
## 【手順3】SSHの接続設定ファイル（config）を作成・編集する
PCに「この新しい鍵をどう使うか」を教えるため、設定ファイルを開きます。

~/.ssh/config
をvsコードなどのエディタで開いてください。  
以下の内容を貼り付けて保存します（Ctrl+O ➔ Enter ➔ Ctrl+X）。

```
Host github.com-handson
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_handson
```

## 【手順4】configファイルの権限（パーミッション）を修正する
設定ファイルを安全なものとして正しく認識させるため、権限を自分専用（600）に変更します。

```
Bash
chmod 600 ~/.ssh/config
```

## 【手順5】SSHの接続テストを行う
Gitコマンドを打つ前に、まずはSSH単体で正しくGitHubと通信できるかテストします。

```
Bash
ssh -T git@github.com-handson
※最初だけ yes/no を聞かれるので yes と入力します。Hi (ユーザ名)! と返ってくれば大成功です。
```

## 【手順6】Gitの接続先URL（リモートURL）を書き換える
Gitリポジトリのフォルダ（handson）に移動した状態で、接続先をconfigで設定した github.com-handson に書き換えます。
※リポジトリ名は自身のリポジトリになるように切り替えてください。

Bash
git remote set-url origin git@github.com-handson:syo-create/handson-gitflow.git
正しく書き換わったか確認するコマンド：

```
Bash
git remote -v
```

## 【手順7】Push
最後に、ローカルの main ブランチをリモートに追跡（-u）設定付きでプッシュします。

```
Bash
git push -u origin main
```

## 　ブランチのプロテクション

ブランチ保護ルールを追加する
Branches 画面の「Branch protection rules」セクションで 「Add branch ruleset」または「Add rule」 をクリック
Branch name pattern に main と入力
② 設定すべき項目（2つ）

```
項目	設定値	講義でのねらい
Require a pull request before merging	✅ ON	mainへの直接コミットをPR経由に強制
└ Require approvals	✅ ON（Number of approvals: 1）	承認1件なしではマージ不可
Block force pushes	✅ ON（デフォルトONのことが多い）	念のため確認
```

## 付録：GitHub ブランチ保護ルール（Rulesets）一覧

リポジトリの `Settings → Branches` で設定できるルールの意味まとめです。

### 🔒 操作制限系

| ルール | 意味 | 使う場面 |
|---|---|---|
| **Restrict creations** | バイパス権限を持つ人以外は、対象ブランチを**新規作成できない** | mainという名前のブランチを勝手に作られたくないとき |
| **Restrict updates** | バイパス権限を持つ人以外は、対象ブランチを**更新（push）できない** | mainへの直接pushを完全に禁止したいとき |
| **Restrict deletions** | バイパス権限を持つ人以外は、対象ブランチを**削除できない** | mainを誰かに消されないようにするとき |
| **Block force pushes** | `git push --force` による**強制上書きを禁止**する | 履歴の書き換えによる事故防止。**ほぼ必須の設定** |

### 📋 PRレビュー系

| ルール | 意味 | 使う場面 |
|---|---|---|
| **Require a pull request before merging** | mainへの変更は必ず**PRを経由**しなければならない | **第1回で使う。第1のガードレール** |
| └ **Required approvals** | PRに**承認が指定件数以上**ないとマージできない（通常は1に設定） | **第1回で使う。第2のガードレール** |
| └ **Dismiss stale pull request approvals when new commits are pushed** | 承認後に新たなコミットが積まれた場合、**以前の承認を無効化**する | 承認後に変更が加わった場合も再レビューを必須にしたいとき |
| └ **Require review from specific teams** | 特定のチームのメンバーによる承認を**必須**にする | チーム単位でレビュー担当を決めているとき |
| └ **Require review from Code Owners** | 変更されたファイルの**コードオーナー**（CODEOWNERS ファイルで指定）からの承認を必須にする | ファイルごとに責任者を設定して承認を義務付けたいとき |
| └ **Require approval of the most recent reviewable push** | **最後にpushした本人以外**が承認しないとマージできない | 自分で変更して自分で承認するのを防ぎたいとき |
| └ **Require conversation resolution before merging** | PRのコメント（会話）が**すべてResolved（解決済み）**になるまでマージ不可 | レビューコメントの対応漏れを防ぎたいとき |
| └ **Allowed merge methods** | マージ時に許可する方法（**merge commit / squash / rebase**）を選択する | コミット履歴の残し方を統一したいとき |

### ✅ 自動チェック系

| ルール | 意味 | 使う場面 |
|---|---|---|
| **Require status checks to pass** | CI（自動テスト・ビルド）が**グリーンにならないとマージ不可** | **第2回で設定する内容**。今日はまだ不要 |
| **Require deployments to succeed** | 指定した**デプロイ環境への展開が成功**しないとpushできない | ステージング環境への展開をマージ条件にしたいとき |
| **Require linear history** | マージコミットを禁止し、**squashかrebaseのみ**許可する | コミット履歴を1本の直線に保ちたいとき |
| **Require signed commits** | GPGなどで**署名されたコミットのみ**受け付ける | なりすましを防ぎたいセキュリティ要件が厳しい環境向け |

### 🔍 コード品質系

| ルール | 意味 | 使う場面 |
|---|---|---|
| **Require code scanning results** | **脆弱性スキャン**（CodeQLなど）の結果が出るまでマージ不可 | セキュリティチェックをCI必須にしたいとき |
| **Require code quality results** | **コード品質分析**の結果が一定水準を満たさないとマージ不可 | SonarQubeなどの品質ゲートをマージ条件にしたいとき |

### 🤖 AI系

| ルール | 意味 | 使う場面 |
|---|---|---|
| **Automatically request Copilot code review** | PR作成時に**Copilotが自動でレビュー**をリクエストする | **第4回で扱う内容**。Copilotによる自動レビューの入口 |