---
name: "Poly Haven Assets Add-on"
genre: "link-asset"
url: "https://github.com/Poly-Haven/polyhavenassets"
flags: ["unverified"]
risk_notes: "READMEではアドオンの入手はSuperhiveでの購入またはPatreon支援者向けとされている。Poly Havenのアセット自体は無料と説明されている。料金・提供条件はREADME記載の内容で、別途確認していない。"
repo: "Poly-Haven/polyhavenassets"
stars: 600
forks: 53
open_issues: 23
size_kb: 1032
language: "Python"
created: "2022-06-22"
updated: "2026-12-01"
archived: false
license: "GPL-3.0"
commits_30d: 74
commits_90d: 78
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134985232948330581"]
fetched_at: "2026-12-22T00:34:51.395678+00:00"
---

# Poly Haven Assets Add-on

## 出来ること

- READMEによると、Poly HavenのアセットをBlenderのAsset Browserにカテゴリ別に表示し、解像度変更、テクスチャ設定、HDRI調整、まとめてダウンロード・削除できる。機能説明はREADMEの記載であり、こちらで実機動作は確認していない。

## 目的・背景

- Poly HavenのアセットをBlender内で利用・管理するためのアドオン。READMEは、アドオン販売やPatreon支援が新しいアセット制作を支えていると説明している。

## 依存関係

- READMEにはBlenderのアドオンとして導入し、BlenderのAsset BrowserとAsset Libraryを使う手順が記載されている。Blenderの対応バージョンや追加依存関係はREADME本文に明記されていない。

## 実行条件

- アドオンのZIPをBlenderのUser Preferencesから解凍せずにインストールして有効化する。利用にはREADME記載の入手経路（Superhiveでの購入またはPatreon支援）が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のSuperhiveまたはPatreonの案内からZIPを入手する。
2. BlenderのUser PreferencesからZIPを解凍せずにインストールし、アドオンを有効化する。
3. Preferencesで`Poly Haven`というAsset Libraryを追加する。
4. Asset Browserを開いてPoly Havenライブラリを選び、ヘッダーの`Fetch Assets`を押す。
5. ダウンロード後、アセットをシーンへドラッグ＆ドロップする。

この手順は公式READMEの記載に基づく。実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
