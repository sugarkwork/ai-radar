---
name: "drawio-skill"
genre: "coding-agent"
url: "https://github.com/Agents365-ai/drawio-skill"
repo: "Agents365-ai/drawio-skill"
license: "unknown"
stars: 11470
language: "Python"
created: "2026-03-03"
updated: "2026-12-24"
forks: 795
open_issues: 1
commits_30d: 30
commit_cadence: "daily"
commits_90d: 49
size_kb: 7784
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はAI/LLMロゴを321個と述べるが、READMEは311個と記載。本文ではREADME記載の311個に訂正。 投稿はAI/LLMロゴ321個と述べるが、確認したREADMEは311個としている。READMEのライセンスバッジはMITNC-1.0を示す一方、提供されたAPI測定値はunknown。ライセンス本文の条件はこの資料だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123097149244391746"]
fetched_at: "2026-12-24T09:16:11.280845+00:00"
---

# drawio-skill

## 出来ること

- 自然言語の指示から、編集可能な.drawio図を生成するとREADMEは説明している。UML、シーケンス、C4、アーキテクチャ、ネットワークトポロジーなど11種の図型プリセットを掲載。Python/JS-TS/Go/Rustのコードベース、Terraform、Kubernetes、docker-compose、SQL DDL、OpenAPIなどからの図生成、既存図の差分同期、ルール検査、依存関係クエリ、障害伝播シミュレーション、HTML・SVG・Mermaid等への出力も記載されている。投稿の「10,000超の公式図形」とAI/LLMロゴ321個のうち、READMEは「10,000+ official shapes + 311 AI/LLM logos」と記載。

## 目的・背景

- 図を手作業で作成・更新する手間を減らし、コードやインフラ構成などの実データから保守可能なアーキテクチャ図を作る目的を掲げている。同期時に手動調整した配置やスタイルを保持する機能もREADMEで説明されている。

## 依存関係

- READMEの導入案内ではdraw.ioデスクトップCLIをインストールし、Agent Skills CLI（npx skills）または手動でスキルを導入する。MCPサーバーは任意とされ、コアワークフローは標準ライブラリのみ・オフラインで動作するとREADMEに記載。

## 実行条件

- macOS、Windows、Linux向けのdraw.ioデスクトップCLI導入手順がREADMEにある。バージョン30以上を推奨し、Mermaidから.drawioへの変換とELKレイアウトは30以上で利用可能と説明されている。Linuxのヘッドレス実行ではxvfbのインストール案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. OSに応じてdraw.ioデスクトップCLIをインストールし、`drawio --version`（Windowsは`draw.io.exe --version`）で確認する。READMEはバージョン30以上を推奨。2. `npx skills add Agents365-ai/drawio-skill -g`でスキルを導入する。3. 対応エージェント上で作りたい図や入力ソースを自然言語で指定する。

## 変更履歴

- 2026-12-24: 初回登録
