---
name: "Hermes64"
genre: "agent-framework"
url: "https://github.com/Qhantom-Labs/hermes64"
repo: "Qhantom-Labs/hermes64"
license: "MIT"
language: "Python"
created: "2026-11-08"
updated: "2026-11-13"
commit_cadence: "monthly"
archived: false
flags: ["unverified"]
risk_notes: "README記載のWindows・Linux実行はexperimental。実行記録は作者が添付しているが、作者本人によるプレイテストは未実施と明記されている。"
stars: 3
forks: 0
open_issues: 0
size_kb: 45022
commits_30d: 0
commits_90d: 14
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123265032553124275"]
fetched_at: "2026-12-24T18:29:37.535414+00:00"
---

# Hermes64

## 出来ること

- HermesエージェントからGodotを使い、1990年代後半の家庭用ゲーム機風の小規模な部屋型3Dアドベンチャーを作成・編集するプラグイン。部屋、オブジェクト、ストーリー、会話、ゲート、エンディングなどを扱い、ボットによるプレイテストやmacOS・Windows・Web向けのエクスポートにも対応するとREADMEは説明している。対応範囲には制限があり、ジャンプやプラットフォームアクション、乗り物、マルチプレイ、シームレスなオープンワールドなどは非対応。

## 目的・背景

- ゲーム内容を自然文で依頼し、エージェントが計画・構築・ボットテストを進めるHermes用プラグイン。READMEは、完成まで即時ではなく数分以上かかる場合があり、作成できなかった内容も報告する設計としている。

## 依存関係

- Hermes Agent（manifest上の最低要件は0.18.2）、Godot 4.6.2標準版、Python依存のnumpy 2系とPillow 11系が必要。Blenderは既定の静的ルーム作成では任意だが、一部キャラクター作成では必要。Linuxではbubblewrap 0.4以上が必要。

## 実行条件

- プラグイン導入後にHermesを再起動し、新しいチャットを開始する。Godotがない場合、README記載のセットアップ手順で取得計画を確認し、利用者が承認してから取得する。macOSは開発機での受け入れ実績あり。LinuxとWindowsはexperimentalとされ、READMEは実行記録を挙げる一方、作者本人のプレイテストは未実施と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermesが動作する環境で `hermes plugins install Qhantom-Labs/hermes64 --enable` を実行し、依存関係の準備を求められたら内容を確認して承認する。Hermesを再起動して新しいチャットを開き、例として「Make me a game about a wizard tower with a ghost and three crystal keys.」のように依頼する。Godotが不足している場合は、README記載のセットアップ手順で取得計画を確認し、取得を別途承認する。

## 変更履歴

- 2026-12-24: 初回登録
