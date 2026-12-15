---
name: "MacCheck 验机宝"
genre: "other"
url: "https://github.com/andyhuo520/MacCheck"
repo: "andyhuo520/MacCheck"
license: "unknown"
stars: 956
language: "Swift"
created: "2026-07-14"
updated: "2026-10-27"
forks: 89
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1696
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、アクティベーションロックや保証状態などAppleサーバーに依存する情報はApple公式サイトでの確認が必要。検査は補助用途であり、実機・独立した動作確認は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ruyi3699/status/2121660432352227485"]
fetched_at: "2026-12-15T23:34:18.233158+00:00"
---

# MacCheck 验机宝

## 出来ること

- 公式READMEでは、Macの機種・チップ・メモリ・macOSバージョンなどの自動検出、バッテリー・ストレージ・ネットワーク・MDM・Apple ID／アクティベーションロック関連の確認、キーボードや画面などの対話式テスト、PDF／PNGレポート出力を説明している。アクティベーションロックや保証状態などAppleサーバー依存の情報は、Apple公式サイトでの確認が必要。

## 目的・背景

- READMEは、中古Mac取引、店舗での検査、個人のセルフチェック向けのmacOSローカル検査ツールと説明している。READMEのプライバシー説明では、シリアル番号・検査結果・レポート内容をアップロードしないとしている。X投稿者もローカル動作や検査機能を述べているが、これは投稿者の説明であり独立した実測ではない。

## 依存関係

- ソースから構築する場合はXcode 16以降が必要。project.ymlからXcodeプロジェクトを再生成する場合はxcodegenを使用できる。

## 実行条件

- macOS 14.0以降、Apple SiliconまたはIntel Mac。READMEでは、カメラ・マイク・Bluetoothなどの検査項目は必要に応じてシステム権限を要求し、一部検査は機種の機能や外部機器にも依存するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからMacCheck-1.3.dmgを入手する。2. DMGを開き、MacCheck.appをApplicationsへドラッグする。3. 初回起動時にGatekeeperの警告が出た場合、READMEの案内ではアプリを右クリックして「開く」を選択する。4. アプリを起動し、自動検査後に「概览」「重大问题」を確認する。5. 左側の「硬件测试」で手動確認項目を実施し、「保存到历史」で保存、「导出报告」でPNGまたはPDFを出力する。手順と機能は公式READMEの記載であり、ここでは実機で再現していない。

## 変更履歴

- 2026-12-15: 初回登録
