---
name: "SKÅPA"
genre: "3d-motion"
url: "https://github.com/nmattia/skapa"
flags: ["unverified"]
risk_notes: "添付READMEにライセンスの明記なし。投稿の技術構成とスライス設定はREADMEと一致するが、サポート材不要という設定の適用範囲は明記されていない。 GitHub APIでライセンスを確認できていません。"
repo: "nmattia/skapa"
stars: 427
forks: 26
open_issues: 15
size_kb: 324
language: "TypeScript"
created: "2024-03-20"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133518160846631104"]
fetched_at: "2026-12-25T04:57:31.863623+00:00"
---

# SKÅPA

## 出来ること

- IKEA SKÅDISペグボード向けの3Dモデルをカスタマイズしてダウンロードできる。作者は造形前にスライサーで処理する手順を案内している。

## 目的・背景

- SKÅDIS用のカスタム部品や箱を設計・生成するための個人プロジェクト。Three.jsで表示し、manifoldでモデルを生成する。

## 依存関係

- READMEではvanilla JavaScript、Three.js、Vite、manifoldを使用すると説明している。

## 実行条件

- Webアプリは https://skapa.build で利用できる。造形には3Dプリンターとスライサーを使用する。OSや必要なNode.jsのバージョンはREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://skapa.build を開く。
2. モデルを調整する。
3. ダウンロードしてスライサーで開く。
4. 作者の案内では積層ピッチ0.2 mm、サポート材なしでスライスする。
開発時は npm run dev、本番ビルドには npm run build を使用する。

## 変更履歴

- 2026-12-25: 初回登録
