---
name: "MapNG"
genre: "other"
url: "https://github.com/nikkiluzader/mapng"
repo: "nikkiluzader/mapng"
license: "MIT"
stars: 133
language: "JavaScript"
created: "2025-11-25"
updated: "2026-12-20"
forks: 28
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 533681
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能説明は作者の説明であり、独立した実機検証ではない。地形の精度は標高データとOpenStreetMapの網羅状況に依存し、測量用途向けではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125477081517805633"]
fetched_at: "2026-12-28T14:47:56.631488+00:00"
---

# MapNG

## 出来ること

- 実在の場所を選び、標高データから地形を生成して2D・3Dプレビューで確認し、BeamNG.drive向けのレベルZIPとして出力できる。READMEによると、建物、道路、歩道、橋、地域に応じた樹木、AI交通を含むレベルを作成でき、GeoTIFF・GeoJSONの出力にも対応する。ブラウザー版はアカウント不要、デスクトップ版はWindowsとLinux向け。地形の結果は標高データとOpenStreetMapの網羅状況に左右され、測量精度の再現を目的としていない。

## 目的・背景

- 現実の地形・地物をドライビングゲームBeamNG.driveで走行できるレベルに変換するツール。

## 依存関係

- READMEにはVue 3、Three.js r162以降、Tailwind CSS 3系、Cloudflare Workersの記載がある。ブラウザー版・デスクトップ版のユーザー側依存関係の全容は、提供されたREADME抜粋から確認できない。

## 実行条件

- ブラウザー上でアカウントなしに利用可能とREADMEに記載。デスクトップ版はWindows向けインストーラーまたはポータブルZIP、Linux向けx86_64 AppImageを配布。デスクトップ版では生成・書き出しを別プロセスで実行すると説明されている。BeamNG.drive向けレベルZIPはバージョン0.40対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、場所を選択し、標高ソースを選び、地形を生成して2D・3Dプレビューで確認し、レベルZIPを書き出す。標高ソースには既定の無料ソース、AWS Terrain Tiles、米国USGS 1 m、ポーランドNMT EVRF2007、GPXZ（独自APIキーが必要）、フラット地形、LAZ/LAS・GeoTIFF・ASC・GML/XMLのアップロードが挙げられている。

## 変更履歴

- 2026-12-28: 初回登録
