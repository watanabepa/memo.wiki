### **GitHubアカウントにSSHキーを追加する方法**

GitHubアカウントにSSHキーを追加すると、HTTPSの代わりにSSHを使用してGitHubに安全に認証できるようになります。これにより、リポジトリをクローンしたり、プル／プッシュ操作を行ったりする際に、認証情報を毎回入力する必要がなくなります。以下が手順です：

---

### **ステップ1: SSHキーを生成する（まだ持っていない場合）**

1. ターミナルまたはコマンドプロンプトを開きます。
2. 新しいSSHキーを生成します：
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
   `your_email@example.com`を、GitHubアカウントに登録されているメールアドレスに置き換えてください。

   - システムが`ed25519`をサポートしていない場合は、代わりにRSAを使用してください：
     ```bash
     ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
     ```

3. プロンプトが表示されたら：
   - **ファイルの保存場所**: デフォルトの場所（例: `~/.ssh/id_ed25519`または`~/.ssh/id_rsa`）を使用する場合は、そのまま`Enter`を押します。
   - **パスフレーズ**: 追加のセキュリティのためにパスフレーズを入力することをお勧めします。パスフレーズを設定しない場合は、そのまま`Enter`を押します。

   例：
   ```
   Generating public/private ed25519 key pair.
   Enter file in which to save the key (/Users/yourname/.ssh/id_ed25519): 
   Enter passphrase (empty for no passphrase): 
   Enter same passphrase again: 
   Your identification has been saved in /Users/yourname/.ssh/id_ed25519
   Your public key has been saved in /Users/yourname/.ssh/id_ed25519.pub
   ```

4. キーを生成すると、秘密鍵が`~/.ssh/id_ed25519`（または`~/.ssh/id_rsa`）に保存され、公開鍵が`~/.ssh/id_ed25519.pub`（または`~/.ssh/id_rsa.pub`）に保存されます。

---

### **ステップ2: 公開鍵をコピーする**

SSHキーをGitHubに追加するには、公開鍵をコピーする必要があります。

1. 次のコマンドを実行して、公開鍵をクリップボードにコピーします：
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
   （RSAを使用した場合は、`id_ed25519.pub`を`id_rsa.pub`に置き換えてください。）

2. 出力された公開鍵は次のような形式になります：
   ```
   ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFRANDOMKEYEXAMPLEyour_email@example.com
   ```

3. この出力をすべてコピーします（`ssh-ed25519`または`ssh-rsa`の接頭辞を含む）。

---

### **ステップ3: 公開鍵をGitHubアカウントに追加する**

1. GitHubアカウントにログインします。
2. **設定**ページを開きます：
   - GitHubの右上にあるプロフィール画像をクリックします。
   - ドロップダウンメニューから**Settings（設定）**を選択します。
3. 左側のメニューから**Access → SSH and GPG keys**を選択します。
4. **New SSH key**（新しいSSHキー）をクリックします。
5. SSHキーを追加します：
   - **Title（タイトル）**: キーにわかりやすい名前を付けます（例: "My Laptop"や"Work Computer"など）。
   - **Key（キー）**: 先ほどコピーした公開鍵を貼り付けます。
6. **Add SSH key**（SSHキーを追加）をクリックします。
7. プロンプトが表示された場合は、GitHubのパスワードを入力して操作を完了します。

---

### **ステップ4: SSH接続をテストする**

1. ターミナルまたはコマンドプロンプトを開きます。
2. 次のコマンドを実行して、GitHubとの接続をテストします：
   ```bash
   ssh -T git@github.com
   ```
3. 設定が正しく行われている場合、次のようなメッセージが表示されます：
   ```
   Hi username! You've successfully authenticated, but GitHub does not provide shell access.
   ```
   このメッセージが表示されれば、SSHキーが正しく追加され、GitHubとの通信が可能になっています。

---

### **ステップ5: SSHを使用してリポジトリをクローンする**

SSHキーを設定した後は、HTTPSの代わりにSSH URLを使用してリポジトリをクローンできます：

1. リポジトリのSSH URLを取得します：
   - GitHubリポジトリのページに移動します。
   - 緑色の**Code**ボタンをクリックします。
   - **SSH**タブを選択し、SSH URL（例: `git@github.com:username/repository.git`）をコピーします。

2. 次のコマンドを使用してリポジトリをクローンします：
   ```bash
   git clone git@github.com:username/repository.git
   ```

---

### **トラブルシューティング**

#### **Permission Denied（アクセス拒否）エラー**
`Permission denied (publickey)`というエラーが表示された場合：
1. SSHキーがSSHエージェントに追加されているか確認します：
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```
2. 公開鍵がGitHubアカウントに正しく追加されているか確認します。
3. 正しいSSH URLを使用していることを確認してください。

#### **複数のSSHキーを使用している場合**
仕事用と個人用で複数のSSHキーを使用している場合、どのキーを使用するかを指定できます：
- SSH設定ファイル（`~/.ssh/config`）を編集または作成します：
  ```plaintext
  Host github.com
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_ed25519
  ```