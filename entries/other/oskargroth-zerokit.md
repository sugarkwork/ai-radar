---
name: "ZeroKit"
genre: "other"
url: "https://github.com/OskarGroth/ZeroKit"
flags: ["unverified"]
risk_notes: "性能値、比較結果、テスト件数は作者の報告。独立測定は未確認。"
repo: "OskarGroth/ZeroKit"
stars: 145
forks: 3
open_issues: 0
size_kb: 15618
language: "Swift"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 59
commits_90d: 59
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134885655838695551"]
fetched_at: "2026-12-21T07:21:01.553810+00:00"
---

# ZeroKit

## 出来ること

- macOS/iOS向けのMetal描画UI部品を提供する。READMEによれば、単一のNSViewまたはUIViewへの描画、アクセシビリティの投影、ヒット領域の検査を扱う。Markdown、カレンダー、表計算、Liquid Glassなどのデモを収録する。作者はアイドル時0 Hz、100 MB Markdown、36,500件のカレンダーイベント、6場面の画像比較で平均誤差0.31/255と報告している。

## 目的・背景

- 既存アプリの必要な箇所にGPU描画を組み込み、部品単位で改変するための実験的な構成。作者はSwiftUI等の交換用フレームワークを意図していないと明記している。

## 依存関係

- READMEはZeroKitCoreを外部依存のないSwiftとMetalのコードとして説明する。プラットフォーム別にZeroKitMacまたはZeroKitIOSを組み合わせる。

## 実行条件

- 対象はmacOSとiOS。READMEはApple Silicon向けのXcode不要の試用アプリをv0.1.0 Releasesで案内している。個別部品の最低OS・開発環境の厳密な要件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存アプリに組み込む場合、Sources/ZeroKitCore/とSources/ZeroKitMac/またはSources/ZeroKitIOS/をコピーし、必要な箇所にMetalキャンバスを配置する。検査にはREADME記載の--agent-inspectやswift testを利用する。エージェント連携ではskills/zerokit/とScripts/zerokit-mcp.pyの設定が案内されている。

## 変更履歴

- 2026-12-22: 初回登録
