# Dotfiles

[chezmoi](https://www.chezmoi.io/) で管理している。

## QuickStart

```
brew install chezmoi age mise
```

age 秘密鍵を `~/.config/chezmoi/key.txt` へ配置する。

```
chmod 600 ~/.config/chezmoi/key.txt
```

```
git clone git@github.com:TakeshiOnishi/dotfiles.git ~/dotfiles
chezmoi init --source ~/dotfiles
chezmoi apply
```

`init` 時にマシン種別（`personal` / `work`）を尋ねられる。

コミット前の検査（`.githooks/`）を有効にする。clone ごとに1回実行する。

```
cd ~/dotfiles
git config core.hooksPath .githooks
```

言語のバージョンは、マシンごとに mise で入れる。
バージョンは `~/.config/mise/config.toml` に書かれ、dotfiles では管理しない。

```
mise use -g node@22
```

git のユーザー名とメールアドレスは、`~/.gitconfig.local` に手で書く。

```
[user]
  name = <名前>
  email = <メールアドレス>
```

## apply 前のバックアップ

`chezmoi apply` の直前に、上書き・削除されるファイルを退避する。
手で編集したファイルを、apply で誤って消す事故への備え。

- 仕組み
  - `.chezmoi.toml.tmpl` の `[hooks.apply.pre]` から `.chezmoi-backup.sh` を呼ぶ
  - 設定は `chezmoi init` で作られるため、初めて使うマシンの最初の apply から効く
- 退避先
  - `~/.local/state/chezmoi-backups/<日時>/<ホームからの相対パス>`
  - 各世代の `status.txt` に、退避したファイルの `chezmoi status` の行を残す
- 保持
  - 30 日を過ぎた世代を、次の apply のときに消す
  - 期限に関係なく、最新 5 世代は残す
- 退避に失敗したときは、apply を止める

復元するときは、退避先から `cp` で戻す。

```
ls ~/.local/state/chezmoi-backups/
cp -p ~/.local/state/chezmoi-backups/<日時>/.zshrc ~/.zshrc
```

## 構成

| パス | 配置先 |
| --- | --- |
| `dot_*` | ホーム直下 |
| `dot_config/` | `~/.config/` |
| `dot_claude/` | `~/.claude/` |
| `.chezmoi*` | 配置しない。chezmoi 自身の設定 |

`exact_` の付いたディレクトリは、ソースにないファイルを apply のときに消す。
ホーム側に直接ファイルを置かない（例: `~/.config/nvim/lua/plugins`）。

## zsh の設定

`~/.zshrc` は起点だけにする。
`~/.zsh/rc/init.zsh` を読み込む1行以外は書かない。

- 設定は `~/.zsh/rc/` 配下に置く
  - `init.zsh` が `path` → `basic` → `prompt` → `alias` → `env` の順に読む
  - 各設定の直後に、`_personal`・`_work`・`_local` の追加分を読む
  - 例：`compinit` の後に要る補完は `basic_*.zsh` に置く
- インストーラが `~/.zshrc` に追記したら、`~/.zsh/rc/` へ移す
  - 例：Google Cloud SDK は `path_work.zsh` と `basic_work.zsh` に移した
    - インストール先のパスを公開しないよう、どちらも暗号化した
  - 移した後に `chezmoi apply ~/.zshrc` で追記を消す

## 管理しないもの

認証情報と、万が一露出して困るものは、このリポジトリに一切入れない。
暗号化していても入れない。

- 対象の例
  - API トークン・アクセスキー・パスワード
  - 秘密鍵・証明書の秘密部分
- 置き場所は `~/.zsh/rc/*_local.zsh` にする
  - `init.zsh` が、各設定の最後に読み込む
  - `.chezmoiignore` に入れてあり、chezmoi の管理対象にならない
  - マシンごとに手で作る

## 暗号化の目的

暗号化は、個人の思考フローを公開しないためだけに使う。
秘密情報を守る手段としては使わない。
漏れても問題ない設計にする。

- 対象は `encrypted_*` のファイル
- マシン種別（`personal` / `work`）ごとのファイルは、接尾辞で分ける
  - `*_personal.zsh`：`personal` のマシンだけに置く
  - `*_work.zsh`：`work` のマシンだけに置く
  - `*_local.zsh`：そのマシンだけに置き、chezmoi で管理しない

## 日常の操作

`<target>` はホーム側の配置先パスを指す（例: `~/.zshrc`）。
ソース側のパスを渡すと `not managed` になる。

```
chezmoi diff                   # 適用したら何が変わるかを見る
chezmoi apply                  # ソースの内容をホームへ反映する
chezmoi edit --apply <target>  # ソースを編集して即座に反映する
chezmoi merge <target>         # ホーム側の変更をソースへ取り込む
```

`chezmoi re-add` はテンプレートに効かない。
アプリが書き換えた設定を取り込むときは `chezmoi merge` を使う。
ただし `~/.claude/settings.json` は、次の節の手順で取り込む。

## Claude Code の settings.json

`~/.claude/settings.json` は、Claude Code 自身も書き換える。
そのため、ファイル全体ではなく、テンプレートに書いたキーだけを管理する。

- 管理するファイルは `dot_claude/modify_encrypted_settings.json`
  - apply のとき、現在の `~/.claude/settings.json` を読み、テンプレートのキーを差し込む
- キーごとに、次のどちらかで扱う
  - 値まで固定：apply のたびにテンプレートの値で上書きする
  - キーだけ固定：実ファイルにキーが無いときだけ、テンプレートの値を入れる
- `enabledPlugins` 配下だけを、キーだけ固定にしている
  - プラグインの有効・無効を Claude Code で切り替えても、apply で戻らない
- テンプレートに書いていないキーには触らない
- 実ファイルのキーの並びを保つ。差し込みには jq を使う
  - diff には、値が変わった行だけが出る
  - 実ファイルに無いキーは、末尾に足す
  - jq が入っていないと apply できない

値まで固定のキーを Claude Code で変えると、`chezmoi diff` に出る。
残したい値は、`chezmoi edit ~/.claude/settings.json` でテンプレートに書き写す。
書き写さずに apply すると、テンプレートの値に戻る。

## Orca の設定

Orca の設定は、保存先が2つに分かれている。

| 設定 | Orca の保存先 | 形式 | dotfiles での扱い |
| --- | --- | --- | --- |
| キー設定 | `~/.orca/keybindings.json` | JSON | そのまま管理する |
| 一般設定（テーマ・通知など） | `~/Library/Application Support/orca/profiles/<プロファイル>/profile-state.db` | SQLite | 写しを暗号化して残す |

一般設定は、Orca にエクスポート機能が無く、ファイルとしても配れない。
何を設定したか分かるように、設定値の写しを残す。

### 関係するファイル

| dotfiles の元ファイル | 配置先 | 中身 | 配置先を書き換えるもの |
| --- | --- | --- | --- |
| `dot_orca/keybindings.json` | `~/.orca/keybindings.json` | キー設定 | Orca の設定画面、`chezmoi apply` |
| `dot_orca/encrypted_settings-snapshot.json` | `~/.orca/settings-snapshot.json` | 一般設定の写し（暗号化） | `orca-settings-snapshot save`、`chezmoi apply` |
| `dot_local/bin/executable_orca-settings-snapshot` | `~/.local/bin/orca-settings-snapshot` | 写しを書き出し、検査するスクリプト | `chezmoi apply` |
| `.githooks/pre-commit` | 配置しない | コミット前に写しを検査する hook | ― |

`profile-state.db` は dotfiles で管理しない。スクリプトが読むだけにする。

### 写しの書き出し方

`orca-settings-snapshot` は、次の順で写しを作る。

1. `orca-profile-index.json` の `activeProfileId` から、使用中のプロファイルの `profile-state.db` を決める
2. DB を読み取り専用（`mode=ro`）で開く
   - Orca の起動中でも、DB を書き換えない
3. `profile_state_documents` テーブルから、`domain` が `settings` の行の `payload` を読む
   - `payload` は、一般設定を丸ごと入れた JSON
4. 許可リスト（スクリプトの `ALLOWED_KEYS`）にあるキーだけを残す
5. キーを名前順に並べ、2字下げの JSON にする
   - 並びを固定して、差分に変わった値だけが出るようにする

| コマンド | 動き | 書き込み先 |
| --- | --- | --- |
| `orca-settings-snapshot show` | 書き出した JSON を画面に出す | なし |
| `orca-settings-snapshot diff` | 写しと今の設定の差分を出す | なし |
| `orca-settings-snapshot save` | 検査してから、今の設定で写しを上書きする | `~/.orca/settings-snapshot.json` |
| `orca-settings-snapshot check [FILE]` | 写し（または FILE）を検査する | なし |

### 秘密を入れないための検査

写しは暗号化しているが、暗号化は秘密を守る手段として当てにしない。
鍵が漏れれば履歴ごと読め、apply したマシンには平文で置かれ、外部の検出ツールでも調べられないため。
そこで、平文のうちに3段で検査する。

| 段 | 場所 | 防ぐ場面 |
| --- | --- | --- |
| 許可リスト | 書き出すとき | Orca の更新で、秘密を保存する設定が増えたとき |
| 値の検査 | `save` の直前 | 許可したキーの値に、秘密が混ざったとき |
| コミット前の検査 | `git commit` のとき | スクリプトを通さずに、写しがコミットに入るとき |

- 許可リスト
  - スクリプトの `ALLOWED_KEYS` にあるキーだけを書き出す
  - 写しに入れないと決めたキーは `EXCLUDED_KEYS` に置く
    - アカウント・Cookie・テレメトリ・マシン名など
    - 自由入力のキー。起動引数・起動コマンド・環境変数・URL・プロンプト・Quick Commands など
  - 内部フラグ（`〜Migrated`・`〜Defaulted` など）は、名前の形で除く
  - どれにも当てはまらないキーは書き出さず、「未分類のキー」として名前だけを出す
    - 秘密が入らないと確かめたら `ALLOWED_KEYS` に、入れないなら `EXCLUDED_KEYS` に足す
- 値の検査
  - 書き出す文字列をすべて、秘密らしい形で調べる
    - GitHub・Slack・AWS・Google などのトークン、`sk-` の API キー
    - 秘密鍵・JWT・URL に埋め込んだ認証情報・認証ヘッダー
    - `token=`・`--api-key` のような代入や引数
    - 英字と数字が混ざった、区切りの無い 32 字以上の文字列
  - 見つけたら写しを保存せず、終了コード1で止まる
  - 出すのは値の場所と疑いの種類だけで、値そのものは出さない
- コミット前の検査
  - `.githooks/pre-commit` が、コミットに入る写しを復号して `check` をかける
    - 許可リストに無いキーがあっても止める
  - 復号できないときも止める
  - 有効にするには、clone ごとに `git config core.hooksPath .githooks` を1回実行する
  - `.githooks/` は先頭が `.` なので、chezmoi はホームに配置しない

### 更新の流れ

| きっかけ | 手順 |
| --- | --- |
| Orca でキー設定を変えた | `chezmoi merge ~/.orca/keybindings.json` で元ファイルに取り込む |
| Orca で一般設定を変えた | `orca-settings-snapshot save` の後、`chezmoi re-add ~/.orca/settings-snapshot.json` で取り込む |
| dotfiles でキー設定を変えた | `chezmoi apply` で Orca に反映する |
| 新しいマシンで合わせる | `chezmoi apply` の後、`orca-settings-snapshot diff` を見て、設定画面で手で合わせる |

- `save` が「未分類のキー」を出したら、許可リストに足すかを決める
- `save` が検出ありで止まったら、その値を Orca の設定から外してから、もう一度 `save` する
- `save` の後に `chezmoi diff` を実行すると、取り込む前に変わった値を確認できる
- `chezmoi re-add` は、暗号化した元ファイルにも使える。取り込むときに暗号化し直す
- 新しいマシンでは、`save` を先に実行しない
  - 写しが、まだ合わせていない今の設定で上書きされる
- 一般設定の写しを Orca に戻す手段はない。反映は設定画面から手で行う
