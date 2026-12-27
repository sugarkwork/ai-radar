---
name: "Drexpactor"
genre: "coding-agent"
url: "https://github.com/nace-ai/drexpactor"
flags: ["unverified"]
risk_notes: "README記載の評価値・費用・処理時間は作者の評価報告で、独立した再測定は未確認。新規アカウントの $5 クレジットに関する条件も、提示されたREADME範囲では詳細不明。"
repo: "nace-ai/drexpactor"
stars: 52
forks: 2
open_issues: 1
size_kb: 23736
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 86
commits_90d: 86
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137035770028236807"]
fetched_at: "2026-12-27T17:04:55.259305+00:00"
---

# Drexpactor

## 出来ること

- READMEによると、Drexpactorはコーディングエージェントの会話履歴を、必要な部分は原文のまま保持し、要旨で足りる部分は短縮、不要なツール呼び出しは除去して設定したサイズに収める。削除・短縮した履歴はディスク上のアーカイブに残り、エージェントが `recall` で質問すると関連箇所を取得する。pi、OpenCode、Hermes Agent、mini-swe-agent、OpenHands Software Agent SDKに対応するとREADMEに記載。

## 目的・背景

- 作者は、一般的なコンテキスト要約では省かれた情報が失われる問題に対し、各履歴部分を保持・要旨化・除去に分け、必要になればアーカイブから呼び戻す方式を説明している。README掲載の比較評価や性能値は作者の報告であり、独立検証済みの結果ではない。

## 依存関係

- READMEの導入手順では、Drex APIキーを `DREX_API_KEY` 環境変数に設定する。mini-swe-agent向けは `uv` を使った導入例、piとOpenCode向けは各エージェントのプラグイン導入例がある。各環境の全依存関係は提示されたREADME範囲では特定できない。

## 実行条件

- READMEには、Drex APIキーの取得にNaceコンソールへのサインインとAPIキー作成が必要とある。Hermesでは `uvx drexpactor install hermes` を実行する手順が記載されている。新規アカウントに $5 クレジットが付くとの記載もあるが、適用条件や継続性はREADME範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. NaceコンソールでAPIキーを作成し、エージェント起動シェルで `DREX_API_KEY` に設定する。
2. 対象エージェントに合わせて導入する。例: piは `pi install npm:@nace-ai/drexpactor`、Hermes Agentは `uvx drexpactor install hermes`、OpenCodeは `opencode plugin add @nace-ai/drexpactor`。
3. 通常どおり作業し、コンテキストが埋まった際の圧縮と、必要な履歴の `recall` を利用する。

## 変更履歴

- 2026-12-27: 初回登録
