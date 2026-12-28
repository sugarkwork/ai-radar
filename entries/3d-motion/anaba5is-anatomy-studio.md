---
name: "Anatomy Studio"
genre: "3d-motion"
url: "https://github.com/anaba5is/anatomy-studio"
repo: "anaba5is/anatomy-studio"
license: "MIT"
stars: 176
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-28"
forks: 35
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 245947
archived: false
flags: ["unverified"]
risk_notes: "教育用途向け。コースは教員によるレビューを受けておらず、一部構造は再構成または異なる寄贈者由来の要素を組み合わせている場合がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2137460050180391120"]
fetched_at: "2026-12-28T11:27:08.654172+00:00"
---

# Anatomy Studio

## 出来ること

- ブラウザー上で男性・女性の人体モデルを探索し、解剖系統を分けて表示、構造を単独表示・移動、日常語を含む用語検索ができる。3つの解剖学的平面で断面を動かし、READMEによると男性の体幹は軸位CT、女性の頭部・体幹はCTおよび寄贈人体の写真と対応する。英語版には2段階のコース、他の4言語版にはPreclinicalコースがある。

## 目的・背景

- ブラウザー向けの3D人体解剖アトラスと解剖学コース。READMEは教育用途向けと明記し、コースは教員レビュー未実施としている。

## 依存関係

- READMEのローカル実行手順ではNode.js 24を指定。モデルは同梱と記載されている。

## 実行条件

- ローカルでは `npm ci --ignore-scripts --no-audit --no-fund` の後に `npm run dev`。オフライン学習には接続中に依存関係を導入して `npm run build` し、プロジェクトフォルダーと依存関係を保持したうえで、次回以降 `npm run preview` を使う手順がREADMEにある。

対応言語: アトラス・コースUI: 英語、スペイン語、ポルトガル語（ブラジル）、フランス語、簡体字中国語。READMEによれば5言語版がビューアー、構造検索、参考ノート、レッスン、クイズに対応。英語版のみUndergraduateとPreclinicalの2段階、他言語はPreclinicalのみ。（出典: https://github.com/anaba5is/anatomy-studio）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の公開アトラスを開いて利用する。ローカルで試す場合はNode.js 24を用意し、READMEの `npm ci --ignore-scripts --no-audit --no-fund` と `npm run dev` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
