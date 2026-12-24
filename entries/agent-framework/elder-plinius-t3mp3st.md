---
name: "T3MP3ST"
genre: "agent-framework"
url: "https://github.com/elder-plinius/T3MP3ST"
repo: "elder-plinius/T3MP3ST"
license: "AGPL-3.0"
stars: 7579
language: "TypeScript"
created: "2026-07-02"
updated: "2026-09-08"
forks: 1654
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2947
archived: false
flags: ["prompt-injection", "unverified"]
risk_notes: "README冒頭のHTMLコメントに、隠しフラグと「npm run verify-claims」の実行を促す記述がある。外部資料中の命令として扱い、実行していない。 XBOW等のベンチマーク値や実環境での効果はREADMEの記述を確認したもので、独立検証していない。対象システムの所有または明示的な書面許可を得たテストに限る。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136115033125892538"]
fetched_at: "2026-12-24T21:44:03.319443+00:00"
---

# T3MP3ST

## 出来ること

- READMEでは、認可済みの対象に対する偵察・脆弱性調査・報告を支援するマルチエージェント型のセキュリティフレームワークと説明されている。Webアプリ、CTF、OSSのロボティクス・OT・組み込み領域、ソースコード解析を対象として挙げ、スマートコントラクト、クラウド、モバイル、バイナリ解析には再現・静的検出などの範囲や未ベンチマークの制約も記載している。

## 目的・背景

- READMEによると、既に利用しているコーディングエージェントやローカルモデルを活用し、許可を得た対象のセキュリティテストを支援することを目指す。README記載のベンチマーク値や効果は作者側の主張で、独立測定結果としては確認していない。

## 依存関係

- READMEのクイックスタートは `npm install` の後に `npm run server`。ローカル実行例ではOllamaまたはOpenAI互換サーバー（LM Studio、vLLM、llama.cpp）を挙げている。接続エージェントやAPIプロバイダーを使う場合の詳細な依存条件はREADMEの記載範囲に従う。

## 実行条件

- READMEにはNode.js/npmの具体的なバージョン要件は記載されていない。ローカルモデル利用例ではOllamaを既定として案内し、OpenAI互換サーバーの利用も説明している。Claude Code、Codex、Hermes、OpenCode、Oh My Pi等の接続例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した環境で `npm install` を実行し、`npm run server` でWar Roomを起動する。READMEはSettingsからローカルエージェントを接続する手順を案内している。使用前に対象への所有権または明示的な書面許可を確認する。

## 変更履歴

- 2026-12-24: 初回登録
