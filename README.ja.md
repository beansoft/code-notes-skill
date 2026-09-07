# Code Notes Skill for Claude Code

**日本語** · [English](./README.md) · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [한국어](./README.ko.md)

> Claude Code から JetBrains の **Code Notes** を直接操作 —— チャットを離れずにノートを検索・作成・更新。

このリポジトリは、JetBrains MCP ブリッジ経由でノート操作を [Code Notes (Code Scratch)](https://plugins.jetbrains.com/plugin/13931-json-formatter) IntelliJ プラグインへルーティングする [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) を提供します。

インストールすると、Claude Code は次のようなプロンプトを理解します:

- *「手順を英語と日本語で Code Notes に保存して」*
- *「現在のファイルを説明して Code Notes に保存して」*
- *「このスニペットを `oauth refresh quirk` という名前のノートとして保存して」*
- *「JGit push retry についてのノートを探して」*
- *「デプロイチェックリストを更新 —— 新しいスモークテスト手順を追記して」*
- *「TODO 追加: staging API key をローテーションする」*

……そして、それぞれを実行中の IDE に対する正しい MCP ツール呼び出しへ変換します。

---

## スクリーンショット


![Notes guide](./screenshots/notes-guide.gif)

---

## この skill が存在する理由

Code Notes プラグインはすでに JetBrains MCP server 上に `NotesMcp` ツールセットを公開しています。`mcp__jetbrains__search_code_notes_title` のような生のツール名は機能しますが、次の課題があります:

- Claude は `Grep` / `Glob` / ファイルシステム読み取りではなく、**いつ**これらを使うべきかを知る必要がある。
- トリガー表現が英語・中国語にまたがり、TODO と通常ノート、ピン留めノートと markdown も区別が必要。
- 結果の構造（`NoteLeafData`）には表に出すべきフィールド（`id`、`code`、`url:line`、`deleted`）と隠すべきフィールドがある。
- 書き込みツールにはガードレールが必要（複数ヒット検索の曖昧性解消、ゴミ箱を黙って触らない、update の上書きセマンティクス）。

この skill はそうしたコンテキストをパッケージ化し、Claude が最初から正しくルーティングできるようにします。

---

## クイックスタート

1. JetBrains IDE（2025.x 以降）に **Code Notes** プラグインをインストール。[INSTALL.ja.md](./INSTALL.ja.md#1-code-notes-プラグインのインストール) を参照。
2. **JetBrains MCP Server** プラグインが有効になっていることを確認（2025.x にバンドル済み）。[INSTALL.ja.md](./INSTALL.ja.md#2-jetbrains-mcp-server-プラグインの有効化) を参照。
3. Claude Code で JetBrains MCP ブリッジを設定。[INSTALL.ja.md](./INSTALL.ja.md#3-jetbrains-mcp-ブリッジを-claude-code-に追加) を参照。
4. `skills/code-notes/SKILL.md` を Claude Code の skills ディレクトリに配置。[INSTALL.ja.md](./INSTALL.ja.md#4-skill-のインストール) を参照。
5. Claude Code を再起動し、*「vditor に関する最近のノートを一覧して」* と尋ねる。

詳細な手順 → **[INSTALL.ja.md](./INSTALL.ja.md)**。

---

## リポジトリ構成

```
code-notes-skill/
├── README.md                      # 英語版
├── README.zh-CN.md                # 簡体中国語版
├── README.zh-TW.md                # 繁体中国語版
├── README.ja.md                   # このファイル
├── README.ko.md                   # 韓国語版
├── INSTALL.md                     # 英語版インストールガイド
├── INSTALL.zh-CN.md               # 簡体中国語版インストールガイド
├── INSTALL.zh-TW.md               # 繁体中国語版インストールガイド
├── INSTALL.ja.md                  # 日本語版インストールガイド
├── INSTALL.ko.md                  # 韓国語版インストールガイド
├── LICENSE                        # Apache-2.0
├── skills/
│   └── code-notes/
│       └── SKILL.md               # skill 本体（~/.claude/skills/ に配置）
├── docs/
│   ├── FEATURES.md                # 機能の詳細ツアー
│   ├── ARCHITECTURE.md            # skill → MCP ブリッジ → プラグイン の連携
│   ├── TROUBLESHOOTING.md         # よくある障害と対処
│   └── ROADMAP.md                 # 予定しているツールとアップグレード
└── screenshots/                   # ドキュメントで使う画像
```

---

## ツール一覧

プラグインは `mcp__jetbrains__` 名前空間に 3 つのツールを登録します:

| ツール | 用途 |
|------|------|
| `search_code_notes_title` | ノートのタイトル+本文に対する大文字小文字を区別しない部分一致検索 |
| `create_code_note` | ノートを作成。`title`、`body`、`parent_id`、`type`、`todo`、`done` に対応 |
| `update_code_note_content` | UUID 指定で既存ノートの本文を上書き |

完全なパラメータリファレンスとパターンは [`skills/code-notes/SKILL.md`](./skills/code-notes/SKILL.md) 内にあります。

---

## バイリンガルトリガー

skill は翻訳なしで英語と中国語の両方の表現を認識します。例:

| ユーザー入力 | Skill の動作 |
|-----------|-----------|
| *"find my note on JGit push retry"* | `search_code_notes_title(q="JGit push retry")` |
| *"记一下: 周报模板 ..."* | `create_code_note(body="周报模板 ...")` |
| *"add a TODO: rotate the staging API key"* | `create_code_note(todo=True, ...)` |
| *"加待办：轮换 staging API key"* | `create_code_note(todo=True, ...)` |
| *"更新我那条关于 OAuth 的笔记 ..."* | `search_code_notes_title` → 確認 → `update_code_note_content` |

完全なトリガーマップは [`SKILL.md`](./skills/code-notes/SKILL.md#trigger-map-english) にあります。

---

## ライセンス

Apache License 2.0 —— [LICENSE](./LICENSE) を参照。

skill 自体はドキュメント成果物であり、プラグインのソースコードは同梱していません。プラグインのソースは [beansoft/CodeScratch](https://github.com/beansoft/CodeScratch) にあります。
