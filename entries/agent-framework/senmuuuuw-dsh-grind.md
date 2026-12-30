---
name: "DSH-Grind"
genre: "agent-framework"
url: "https://github.com/SenmuuuuW/dsh-Grind"
repo: "SenmuuuuW/dsh-Grind"
license: "MIT"
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-30"
forks: 29
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51295
archived: false
flags: ["unverified"]
risk_notes: "READMEの既知問題によると、実際のDeepSeekモデルで確認したのは一部の講義機能に限られ、論文読解・教材検索・教材や過去問の処理・大半の実験は作成済みの材料や模擬講師での試行。スキャン資料の認識も実モデル未検証。コース全体の通し確認はMacのみで、Windowsは利用報告、Linuxは未確認。READMEの機能説明と実際の検証範囲を区別して参照すること。"
stars: 573
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/fhwofjow51260/status/2138123914530234472"]
fetched_at: "2026-12-30T15:42:04.838243+00:00"
---

# DSH-Grind

## 出来ること

- DeepSeek Harness上で動作する学習プラグイン。学習者の基礎確認と学習計画の作成、白板上で図や式を使う講義、教材・論文・過去問の取り込み、白板上の箇所を指定した質問、講義後の小テストと間隔をあけた復習、学習者が説明してフィードバックを受ける機能をREADMEが紹介している。実験教材や回路図を使った学習機能も記載されている。

## 目的・背景

- READMEは、学習者が内容を理解して自分の言葉で説明できるようにする学習プラグインとして説明している。講義の説明は機能紹介であり、効果の独立評価ではない。README記載の既知問題では、実際のDeepSeekを使った確認は一部機能に限られ、複数の機能は自作教材と模擬講師で試した段階とされる。

## 依存関係

- DeepSeek Harness 0.3.0-rc.2以降が必要。Word、PPT、スキャン資料や写真の取り込みには0.3.0-rc.5以降が必要。DeepSeek Harness 0.4.1系ではDSH-Grind 0.4.2以降が必要とREADMEに記載。講義・回答にはDeepSeek Harnessで選んだモデルを使い、音声機能は設定によりDeepSeekまたは別のOpenAI互換サービスを利用できる。

## 実行条件

- READMEの導入手順ではDeepSeek Harnessのプラグイン画面で `dsh-grind` またはGitHub URLを指定してインストールする。インストールにはネット接続が必要。コースと学習記録はローカルに保存されるとREADMEに記載。Macでコース全体を通した確認済み。Windowsは利用報告があるが、Linuxは未確認。モデル利用や一部音声・検索機能には別途利用枠または料金が関係する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. DeepSeek Harnessの「插件」→「添加插件」を開く。
2. `dsh-grind` または `https://github.com/SenmuuuuW/dsh-Grind` を入力してインストールする。
3. 「立即启用」を選び、左側に「学习」が表示されたら開く。

## 変更履歴

- 2026-12-30: 初回登録
