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