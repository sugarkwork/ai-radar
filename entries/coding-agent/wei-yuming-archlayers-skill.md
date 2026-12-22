---
name: "ArchLayers"
genre: "coding-agent"
url: "https://github.com/wei-yuming/archlayers-skill"
repo: "wei-yuming/archlayers-skill"
stars: 62
forks: 21
open_issues: 0
size_kb: 5511
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134834502031839611"]
fetched_at: "2026-12-21T07:26:31.606733+00:00"
---

# ArchLayers

## 出来ること

- READMEによると、構造化JSONからアーキテクチャ図をローカル描画するAgent Skill。draw.io、SVG、2倍PNG、JSON、オフラインHTMLを出力する。レイヤー、サービス構成、能力マトリクス、業務プロセス、クラウドの5種類の作例がある。draw.ioの手動編集はJSONに自動反映されない。実用性・再現性は未確認（unverified）。

## 目的・背景

- 技術文書から編集可能な構成図を作る。文章の解釈はホストAgentが担当し、レンダラーが配置、文字幅計測、接続線の経路を処理する。専用の画像生成APIキーやホスト型図表サービスは不要とされる。入力には通常のAgentのデータ取り扱いが適用される。

## 依存関係

- Node.js 20以上とnpm。PNG出力にはChromeまたはChromiumが必要。中国語の描画には中国語フォントが必要。初回の依存関係インストールにはネット接続が必要。

## 実行条件

- CodexなどAgent Skills対応クライアントで利用。依存関係導入後はレンダラーがオフライン動作するとREADMEは説明する。PNGを除く場合はブラウザー不要で文字幅を推定する。密な図は分割や手動調整が必要な場合がある。

対応言語: Agentへのシステム説明入力は英語または中国語。（出典: https://github.com/wei-yuming/archlayers-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20以上とnpmを用意する。
2. `npx skills add wei-yuming/archlayers-skill --skill archlayers -a codex` を実行する。
3. 対象プロジェクトで新しいAgentセッションを開く。
4. `$archlayers` でMarkdownを指定し、出力先を指定する。

Agentなしの描画手順はREADMEに掲載されている。リポジトリをcloneし、`npm ci --prefix skills/archlayers --ignore-scripts --no-audit --no-fund` の後、`node skills/archlayers/scripts/render.mjs examples/en/cloud/input.json --out out/cloud` を実行する。手順の実行確認は行っていない。

## 変更履歴

- 2026-12-22: 初回登録
