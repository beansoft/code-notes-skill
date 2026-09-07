# インストールガイド

**日本語** · [English](./INSTALL.md) · [简体中文](./INSTALL.zh-CN.md) · [繁體中文](./INSTALL.zh-TW.md) · [한국어](./INSTALL.ko.md)

エンドツーエンドのセットアップ: JetBrains プラグイン → MCP server → Claude Code ブリッジ → skill 配置 → 検証。

所要時間の目安: IDE が既に 2025.x なら **5〜10 分**。

---

## 前提条件

| 要件                        | 最低バージョン        | 備考                                                                    |
|-----------------------------|-----------------------|-------------------------------------------------------------------------|
| JetBrains IDE               | 2025.2（build 252+）  | IntelliJ IDEA、PyCharm、WebStorm、GoLand、Rider などすべて対応          |
| JetBrains MCP Server プラグイン | 2025.x にバンドル済み | 古いビルドでは Marketplace からインストール可能                         |
| Claude Code                 | 最近のリリースなら可  | `claude --version` で確認                                               |
| OS                          | macOS、Linux、Windows | MCP ブリッジはクロスプラットフォーム                                    |

---

## 1. Code Notes プラグインのインストール

方法は 2 つ。

### 方法 A —— JetBrains Marketplace から（推奨）

1. JetBrains IDE を開く。
2. `Settings` → `Plugins` → `Marketplace` タブ。
3. **Code Notes** を検索（プラグイン ID `com.github.beansoft.iscratch`、過去は "Notes / Code Scratch" の名前で掲載）。
4. **Install** をクリックし、**Restart IDE**。

### 方法 B —— ローカル ZIP から

1. プラグインリポジトリから最新リリースの ZIP を取得: <https://plugins.jetbrains.com/plugin/17501-code-notes-symbol-notes-markdown-symbol-preview/versions>。
2. `Settings` → `Plugins` → 歯車アイコン → **Install Plugin from Disk...**。
3. ダウンロードした ZIP を選択。
4. IDE を再起動。

### インストールの確認

- **Notes** ツールウィンドウを開く（デフォルトは IDE 下部、または `View` → `Tool Windows` → `Code Notes`）。
- タイトル `hello`、本文 `world` の使い捨てノートを作成。
- IDE 再起動後もノートが残っていれば、プラグインは正常に動作している。

---

## 2. JetBrains MCP Server プラグインの有効化

Code Notes の MCP ツールは IDE 全体の MCP server 内で動作します。

1. `Settings` → `Plugins` → **MCP Server** を検索（ベンダー: JetBrains）。
2. **Bundled** と表示され無効化されていなければ完了。手順 3 へ。
3. 見つからない場合（IDE が 2025.x より古い）: Marketplace からインストールして再起動。
4. server の稼働を確認: `Settings` → `Tools` → **MCP Server**。ステータスが **Running** で、ポートが表示されているはず（デフォルトは自動選択）。

> **IDE ウィンドウが複数ある場合?** MCP server は project 単位でバインドします。Claude Code は以下のブリッジに登録された IDE ウィンドウと通信します。

---

## 3. JetBrains MCP ブリッジを Claude Code に追加

Claude Code には JetBrains server と対話できる MCP クライアントが必要です。公式ブリッジは `@jetbrains/mcp-proxy`。

### 一度だけのインストール

server を Claude Code の MCP 設定に追加します。等価な 2 つの方法:

**CLI:**

```bash
claude mcp add jetbrains -- npx -y @jetbrains/mcp-proxy
```

**手動編集** `~/.claude.json`（または project スコープの `.mcp.json`）:

```json
{
  "mcpServers": {
    "jetbrains": {
      "command": "npx",
      "args": ["-y", "@jetbrains/mcp-proxy"]
    }
  }
}
```

### ブリッジの確認

Claude Code を起動して実行:

```
/mcp
```

`jetbrains` が **connected** として表示されるはず。次に Code Notes ツールが公開されているか確認:

```
/mcp jetbrains
```

期待されるツール（他のツールに混じって）:

- `mcp__jetbrains__search_code_notes_title`
- `mcp__jetbrains__create_code_note`
- `mcp__jetbrains__update_code_note_content`

いずれかが欠けている場合は [TROUBLESHOOTING → ツール未登録](./docs/TROUBLESHOOTING.md#tool-name-not-registered) へ。

---

## 4. skill のインストール

skill フォルダを Claude Code の skills ディレクトリに配置します。スコープは 2 種類:

### ユーザースコープ（すべてのプロジェクトで利用可能）

```bash
mkdir -p ~/.claude/skills
cp -R skills/code-notes ~/.claude/skills/code-notes
```

### プロジェクトスコープ（1 つのリポジトリ内のみ）

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -R skills/code-notes /path/to/your/project/.claude/skills/code-notes
```

ファイルが配置されたか確認:

```bash
ls ~/.claude/skills/code-notes/SKILL.md
```

Claude Code を再起動（または `/skills` を実行して `code-notes` が一覧に出るか確認）。

---

## 5. スモークテスト

Claude Code が起動し、IDE が開いている状態で:

```
list my recent notes about "hello"
```

期待動作: Claude が `mcp__jetbrains__search_code_notes_title(q="hello", ...)` を呼び出し、手順 1 の使い捨てノートを表示。

次に:

```
save this as a note titled "install-check": Code Notes MCP wired up on 2026-07-26
```

期待動作: Claude が `mcp__jetbrains__create_code_note(...)` を呼び出し、新しく割り当てられた UUID を返す。
**Notes** ツールウィンドウを開くと、ノートがすぐに表示されるはず。

両方成功すれば: **インストール完了。**

---

## アップグレード

- **プラグイン:** `Settings` → `Plugins` → `Installed` → Update から更新、または *Install from Disk* で新しい ZIP を投入。
- **MCP ブリッジ:** `npx` が起動ごとに最新の `@jetbrains/mcp-proxy` を取得。バージョンを固定したい場合以外、ピン留めは不要。
- **Skill:** このリポジトリを `git pull` し、`skills/code-notes/SKILL.md` をインストール済みの場所に上書きコピー。skill はステートレスなので上書きは安全。

---

## アンインストール

- Skill: `rm -rf ~/.claude/skills/code-notes`
- MCP ブリッジ: `claude mcp remove jetbrains`
- プラグイン: `Settings` → `Plugins` → `Installed` → Code Notes をアンインストール。

上記のいずれの操作でも、プラグイン内部に保存されたノートは**削除されません**。データを削除するには、IDE のツールウィンドウを使う（SQLite バックエンド）か、`<gitRepoPath>/notes/` の Git 作業ツリーを削除する（Git/Markdown バックエンド）。

---

## 次のステップ

- [SKILL.md](./skills/code-notes/SKILL.md) に目を通す —— 各表現に対して Claude が何をするかの正典。
- [FEATURES.md](./docs/FEATURES.md) でプラグインの全機能を確認。
- 詰まったら → [TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)。
