---
name: "Figwright"
genre: "mcp-server"
url: "https://github.com/awdr74100/figwright"
flags: ["unverified"]
risk_notes: "元投稿の抜粋はopen-designとdesign-extractを紹介しており、Figwrightへの言及はない。対象は入力identityで指定されたリポジトリ。設計再現の品質や実際の動作は独立検証していない。"
repo: "awdr74100/figwright"
stars: 1816
forks: 113
open_issues: 4
size_kb: 36342
language: "TypeScript"
created: "2026-06-18"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 21
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/naka_1717/status/2133457172386152943"]
fetched_at: "2026-12-25T06:18:12.436061+00:00"
---

# Figwright

## 出来ること

- READMEによると、Figmaの選択範囲から既存のコンポーネントやデザイントークンを利用したコード生成を支援する。逆方向ではフレーム、テキスト、レイアウト、変数などを編集できる。147個のMCPツールを公開すると作者は説明している。

## 目的・背景

- MCPサーバーとFigmaプラグインをローカルのWebSocketリレーで接続し、コーディングエージェントからFigmaの設計情報を読み書きする。設計データは外部送信しないとREADMEは述べている。

## 依存関係

- MCPクライアント、Node.js 20.19以上または22.12以上、Figmaが必要。プラグインのインポートにはFigmaデスクトップ版を使用する。付属スキルを使う場合もMCPサーバーへの接続が必要。

## 実行条件

- READMEではFigma無料プランで利用可能としている。Node.js 18、21、22.0〜22.11は非対応。サーバーとプラグインは同じリリースのものに更新する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントの設定にコマンドnpx、引数［-y, @figwright/mcp@latest］を登録する。GitHubの最新リリースからプラグインZIPを取得して展開し、Figmaデスクトップ版のPlugins → Development → Import plugin from manifest…からmanifest.jsonを選ぶ。Figwrightを開き、Connected表示を確認し、エージェントからpingを実行する。

## 変更履歴

- 2026-12-25: 初回登録
