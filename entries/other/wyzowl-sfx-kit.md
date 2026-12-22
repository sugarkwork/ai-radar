---
name: "SFX Kit"
genre: "other"
url: "https://github.com/wyzowl/sfx-kit"
repo: "wyzowl/sfx-kit"
stars: 695
forks: 88
open_issues: 0
size_kb: 54051
language: "unknown"
created: "2026-10-19"
updated: "2026-10-20"
archived: false
license: "CC0-1.0"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134421815418352049"]
fetched_at: "2026-12-21T16:16:15.084871+00:00"
---

# SFX Kit

## 出来ること

- READMEによると、320種類のオリジナル効果音を収録。効果音はすべてWAV、48 kHz、24-bitで、合計67 MB。カテゴリ別に閲覧でき、各音声には用途、避ける用途、タグ、長さ、同期点、音量などの情報が付属します。

## 目的・背景

- 動画、アニメーション、インターフェース制作で、人やAIツールが効果音を選び、タイミングを合わせ、ミックスしやすくすることを目的としています。READMEでは、音声はコードで合成し、録音・サンプル・他の音声ライブラリは使っていないと説明しています。Claudeを使ってWyzowlが制作し、公開前に各音声を聴いて承認したという説明もあります。

## 依存関係

- READMEには、外部ライブラリやソフトウェアの依存条件は記載されていません。

## 実行条件

- README記載の音声形式はWAV、48 kHz、24-bitです。利用に必要なOS、再生・編集ソフト、コード実行環境の条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIツールやエージェントで使う場合は、READMEの案内に従いGUIDE.mdで画面上の場面に合う音を探す考え方と配置方法を確認し、catalogue.mdで候補を選びます。コードで扱う場合はsounds.jsonを読みます。音声のuse_for、avoid_for、tags、fits_secondsを使って候補を選び、同期点sync.atを場面の時刻から引いた位置に音声を開始します。音量は各音声のunder_voiceover_dbを参照します。

## 変更履歴

- 2026-12-22: 初回登録
