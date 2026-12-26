---
name: "Kerno"
genre: "other"
url: "https://github.com/jessegyger/kerno"
repo: "jessegyger/kerno"
license: "unknown"
stars: 46
language: "TypeScript"
created: "2026-12-01"
updated: "2026-12-26"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 153027
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADMEは「3D-Printing-Native CAD」節の途中までで、投稿にあるApache-2.0ライセンスとライブMCPサーバーはこの資料範囲で確認できない。READMEはApache-2.0バッジを示すが、ライセンス本文は未提供。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136809728693178610"]
fetched_at: "2026-12-26T18:43:11.012987+00:00"
---

# Kerno

## 出来ること

- READMEによると、Kernoはブラウザーで動くパラメトリック3D CADです。拘束付き2Dスケッチ、押し出し・回転・ロフト・スイープ、フィレット・面取り、シェル、ねじ、パターン、ミラー、ブーリアン結合などを備えると説明されています。3Dプリント向け機能として、切削クリアランス設定、プリンター／フィラメントのプロファイル、オーバーハング確認、複数ベッドの3MF出力がREADMEに記載されています。

## 目的・背景

- READMEは、Fusion 360利用者が慣れた操作感で正確なB-Rep部品をブラウザー上で設計する目的を掲げています。プロジェクトは開発中で、複数ドキュメントのアセンブリと2D製図は未実装と記載されています。

## 依存関係

- READMEが挙げる構成要素はKernos（NVIDIA SMLib WebAssembly）、PlaneGCS、Rapier3D、Three.jsです。各機能の実行時依存やバージョンは、提供されたREADME範囲では確認できません。

## 実行条件

- READMEによるとブラウザーで利用でき、サイト上ではインストール・アカウントなしで試せるとされています。設計データはブラウザー内にローカル保存されるとの説明があります。セルフホストはリポジトリをcloneする方法が示されています。対応ブラウザーや最低要件は提供されたREADME範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、mycad.spaceを開いて試すか、リポジトリをcloneしてセルフホストすることです。操作例として、Sキーでツール検索、Lで線、Rで矩形、Cで円、E/Qで押し出し／Press-Pull、Fでフィレットを呼び出せると説明されています。

## 変更履歴

- 2026-12-26: 初回登録
