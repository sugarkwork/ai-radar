---
name: "The Ecom skill"
genre: "agent-framework"
url: "https://github.com/Jakeschincariol/ecom-skill"
flags: ["unverified"]
risk_notes: "PostHog連携にはOAuthサインインが必要。README冒頭の登録不要という説明は、PostHog連携には当てはまらない。成約率や売上の改善数値は架空データを使った説明例であり、実績ではない。"
repo: "Jakeschincariol/ecom-skill"
stars: 47
forks: 4
open_issues: 1
size_kb: 206
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yttySs/status/2135623779003097144"]
fetched_at: "2026-12-25T01:29:47.190919+00:00"
---

# The Ecom skill

## 出来ること

- 商品候補の採点、公開広告やストアの調査、仕入れ原価と粗利の比較、価格・ROAS計算、静的ストア制作、商品説明の検査、広告台本作成、顧客対応案の作成、配送管理、帳簿管理を支援する。PostHog連携ではファネルや実験結果を読み、改善案を提示する。

## 目的・背景

- EC運営の各作業を11個のClaude Skillsに分け、プロジェクト内のstore/に出力を保存して後続のスキルへ引き継ぐ構成。READMEでは公開情報と利用者自身のファイルを使い、発注・公開・送信・返金には利用者の承認を求めると説明している。

## 依存関係

- 付属ツールはPython標準ライブラリのみを使用し、pipでの追加インストールは不要とされる。PostHogを使う成長分析には公式MCPサーバーへの接続とOAuth認証が必要。

## 実行条件

- Python 3.8以上。Claude Codeのプラグインとして導入するか、スキルフォルダーを配置する。ClaudeのチャットにSKILL.mdを貼る方法ではPythonツールは使えない。設定はecom-books/config.example.jsonをstore/config.jsonにコピーし、利用者の数値に変更する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add Jakeschincariol/ecom-skill`、続いて `/plugin install ecom-skill@ecom-skill` を実行する。設定ファイルを用意し、`/ecom-skill:ecom-scout` から開始する。PostHogを使う場合は `claude mcp add --transport http posthog https://mcp.posthog.com/mcp -s user` で接続し、OAuthで認証する。

## 変更履歴

- 2026-12-25: 初回登録
