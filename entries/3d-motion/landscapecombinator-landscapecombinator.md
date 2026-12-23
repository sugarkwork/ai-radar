---
name: "Landscape Combinator"
genre: "3d-motion"
url: "https://github.com/LandscapeCombinator/LandscapeCombinator"
flags: ["unverified"]
risk_notes: "プラグイン全体のライセンスと利用料金はREADMEでは不明。外部地理データは提供元ごとのライセンス確認が必要。 GitHub APIでライセンスを確認できていません。"
repo: "LandscapeCombinator/LandscapeCombinator"
stars: 142
forks: 21
open_issues: 0
size_kb: 720415
language: "C++"
created: "2023-01-09"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122872424425529458"]
fetched_at: "2026-12-23T09:58:15.178354+00:00"
---

# Landscape Combinator

## 出来ること

- READMEによると、実世界の高さマップから地形を作成し、OSMの道路・河川をスプライン化できる。建物外形からの建物生成や森林などの植生生成にも対応する。異なる解像度の地形を相対配置・拡縮し、高さマップを調整して境界を滑らかにする機能もある。

## 目的・背景

- 実世界の地理データを平面上の位置と縮尺に合わせて配置し、複数の地形を組み合わせるためのプラグイン。

## 依存関係

- READMEは高さマップ変換にGDAL、スプラインと植生用データにOSMとOverpass API、屋根生成にStraightSkeletonを挙げている。外部データの利用条件は各提供元で確認する。

## 実行条件

- README記載の対象はUnreal Engine 5.8、WindowsおよびLinux。詳細な導入条件はREADMEからリンクされた公式ドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された概要は、実世界の高さマップから地形を作成し、必要に応じてOSMから道路・河川・建物・植生を生成する流れ。複数地形を使う場合は配置と縮尺を合わせ、ブレンド機能で高さマップの境界を調整する。具体的な操作手順は公式ドキュメントへのリンクが案内されている。

## 変更履歴

- 2026-12-23: 初回登録
