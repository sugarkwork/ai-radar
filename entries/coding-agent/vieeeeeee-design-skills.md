---
name: "Vieeeeeee/design-skills"
genre: "coding-agent"
url: "https://github.com/Vieeeeeee/design-skills"
repo: "Vieeeeeee/design-skills"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-27"
updated: "2026-12-29"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 32916
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOSでテスト済み、Linuxは未テスト、WindowsはWSL推奨とされています。作例や機能の効果はREADME上の作者説明で、独立した実用・再現性確認はありません。scripts/drawはコマンド実行とファイル書き込みを自動で行うとREADMEに記載されています。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2138847684165620025"]
fetched_at: "2027-01-02T02:24:49.224639+00:00"
---

# Vieeeeeee/design-skills

## 出来ること

- 作者の説明では、lettering-logoは単語を字体・字標・図文ロゴ・字体アニメーションにし、poster-designは短い文をポスターにします。READMEに示された手順では、参考画像を3枚探し、各画像から要素を学んで短いタスク書にまとめ、新しいClaude Opus 5.6に制作を依頼します。lettering-logoの出力例はベクターSVG、poster-designは3000×4000の画像とHTMLソースとされています。これらはREADME記載の説明・作例で、独立した再現確認はありません。

## 目的・背景

- READMEは、仕上がりには参考画像とタスク書が重要だと説明しています。両SkillはPinterest MCPで参考画像の検索・閲覧・原画像取得を行う構成です。

## 依存関係

- README記載の共通要件は、ログイン済みでOpus 5.6を利用できるClaude Code、Google Chrome、uv、zsh、Node.js 20.18以上、Pinterest MCPです。poster-designのみ生画像ツール（CLIまたはMCP）が必要で、lettering-logoのアニメーション制作のみffmpegが必要です。三枚の参考画像を利用者が用意する場合、Pinterest MCPは省略可能とされています。

## 実行条件

- READMEではmacOSでテスト済み、Linuxは未テスト、WindowsはWSL推奨です。利用には自身のClaudeアカウントと生画像ツールの利用枠を使うと説明されています。Skill内のscripts/drawは、Claude Codeにコマンド実行とファイル書き込みを逐一確認せず自動実行させるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pinterest MCPを用意する。READMEの例ではNode.js 20.18以上で `npx -y @sunkimkk/pinterest-mcp </dev/null` を実行して初回起動を事前に行い、Claude Codeには `claude mcp add pinterest --scope user -- npx -y @sunkimkk/pinterest-mcp`、Codexには `codex mcp add pinterest -- npx -y @sunkimkk/pinterest-mcp` で追加します。
2. `npx skills add Vieeeeeee/design-skills -g` でSkillを導入します。個別導入では `--skill poster-design` または `--skill lettering-logo` を付けます。
3. 新しい会話で参考画像検索を試し、lettering-logoまたはposter-designに制作したい内容を伝えます。

## 変更履歴

- 2027-01-02: 初回登録
