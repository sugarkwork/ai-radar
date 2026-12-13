---
name: "Continuo"
genre: "video-gen"
url: "https://github.com/realartsbro/continuo"
repo: "realartsbro/continuo"
license: "MIT"
stars: 39
language: "JavaScript"
created: "2026-11-09"
updated: "2026-12-10"
forks: 7
open_issues: 2
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 23
size_kb: 57025
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121453100183523426"]
fetched_at: "2026-12-13T13:33:10.516116+00:00"
---

# Continuo

## 出来ること

- Hermes内で脚本、カット編集、音声分析、映像の書き出しを行う映画制作プラグイン。READMEによると、編集結果はMP4またはProRes形式のMOVに書き出せ、字幕やFCPXML、OpenTimelineIOなどの編集用形式も出力できる。ComfyUIを設定すると画像や動画などの生成機能も使える。

## 目的・背景

- READMEは「A film studio inside Hermes」と説明し、利用者とHermesが同じプロジェクト上で脚本やカットを扱う設計を掲げている。Hermesによる編集内容は画面で確認でき、脚本やカットの変更を取り消せるとしている。

## 依存関係

- Hermes Agent 0.22.7以上とデスクトップアプリが必要。カット編集、書き出し、音声機能にはffmpegが必要。画像・動画などの生成にはComfyUIを使い、生成にはGPUを使用するとREADMEに記載。

## 実行条件

- README記載の対象環境はWindows 11およびApple Silicon搭載macOS。Linuxは動作するようコードを書いているが未テスト。生成を使わずサンプル映像を編集・書き出す場合はモデル不要で、ffmpegのみ必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `hermes plugins install https://github.com/realartsbro/continuo` を実行し、続けて `hermes plugins enable film-suite` を実行する。Hermesを再起動し、Capabilities > PluginsでContinuoを有効にしてサイドバーから開く。READMEによると、Hermes 1.0ではセキュリティスキャン後に停止した場合、インストールコマンド末尾に `--force` を付けて再実行する。

## 変更履歴

- 2026-12-13: 初回登録
