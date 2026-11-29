# dotfiles

## AI エージェントのシークレット注入（1Password `op run`）

`.zsh/aliases.zsh` で `claude` / `agy` を関数として上書きし、1Password CLI の `op run` 経由で起動します。
起動時に1回だけ認証し、`gemini-decisions` スキル等が使う API キーを環境変数として渡します。

### セットアップ

1. 参照定義ファイルを作成（**リポジトリには含めない**。`op://` の参照 URI のみを書き、平文の値は書かない）

   ```sh
   umask 077
   cat > ~/.config/op/ai-agents.env <<'EOF'
   GEMINI_API_KEY=op://<Vault>/<Item>/<Field>
   EOF
   ```

2. `op run` 経由で起動したセッションで、`gemini-decisions` のキー参照先を環境変数に切り替える

   ```sh
   bash ~/.claude/skills/gemini-decisions/scripts/call-decisions.sh set-key --type env --var GEMINI_API_KEY
   ```

### 使い方

| コマンド | 動作 |
|---|---|
| `claude` / `agy` | `op run --env-file=~/.config/op/ai-agents.env --no-masking -- <cmd>` で起動 |
| `command claude` / `command agy` | `op run` を通さずに起動 |

`op` が無い、または `~/.config/op/ai-agents.env` が無い場合は通常どおり起動します。
