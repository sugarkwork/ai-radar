---
name: "Bridge Anything"
genre: "coding-agent"
url: "https://github.com/duozokker/bridge-anything"
repo: "duozokker/bridge-anything"
license: "MIT"
stars: 546
language: "unknown"
created: "2026-11-20"
updated: "2026-11-20"
forks: 36
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 262
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・効果は独立検証されていない。実際の対象ソフトでの再現性や結果は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124827890927734997"]
fetched_at: "2026-12-27T12:16:56.683154+00:00"
---

# Bridge Anything

## 出来ること

- READMEによると、このスキルはコーディングエージェントに、APIのないソフトウェアのデータ位置・構造・読み書き方法を調べさせ、REST・MCP・CLIで利用できるブリッジを構築させる。各段階に進行前の確認を設け、データ対応付けの根拠を記録する。

## 目的・背景

- READMEは、診療所向けソフト、販売店システム、会計ソフト、旧式ERPなど、APIがないか利用条件が限られるソフトウェア内のデータを、許可された範囲で自作アプリやエージェントから利用する目的を説明している。

## 依存関係

- README記載のセットアップは `npx rea-agents setup` と `npx skills add artesiana/bridge-anything`。REAを調査ツールとして使う。

## 実行条件

- READMEはClaude Code、Codex、Cursorなどのコーディングエージェントを例示し、セットアップ後にエージェントを再起動するよう案内している。対象は利用ライセンスまたは書面許可のあるインストールで、稼働中の本番環境ではなくコピーを解析するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 解析の権限とベンダー提供手段を確認する。2. REAでインストール環境やデータの保存先を調べる。3. テーブル、キー、削除・更新情報、書き込み経路を調査し、画面表示や操作前後の差分と照合する。4. ベンダーAPI、インターフェースファイル、読み取り専用DBユーザー、UI自動化の順にアクセス手段を選ぶ。書き込みはソフト自身が使う経路に限定する。5. 契約とソース層、REST・MCP・CLIアダプターを作り、匿名化スナップショットでテストする。6. 型付きクライアントまたはMCPサーバー経由でアプリを接続する。READMEは進行記録として `BRIDGE.md`、未解決事項として `UNKNOWNS.md`、個人データの扱いとして `DATA-PROTECTION.md` を挙げる。

## 変更履歴

- 2026-12-27: 初回登録
