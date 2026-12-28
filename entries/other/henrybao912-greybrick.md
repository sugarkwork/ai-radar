---
name: "Greybrick"
genre: "other"
url: "https://github.com/HenryBao912/greybrick"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は同品質でASTCの約半分のメモリと述べる一方、READMEはv3cについて同じlevel-0 PSNRでASTCが中央値2.65倍のメモリを要したと記載。比較条件の違いか、投稿の要約の不正確さかは資料から確定できない。 元投稿はASTC比で「同じ品質なら約半分のメモリ」と説明していますが、READMEのv3c評価では、30個の新規マテリアルで同じlevel-0 PSNRを得る際、ASTC側がv3cの中央値2.65倍のメモリを要したと記載されています。評価条件の異なる数値か、投稿の要約が不正確かはREADMEだけでは確定できません。README自身も、テスト対象が限定的で、デコード後のtexel cacheを含めると少数マテリアルではメモリ削減がないと説明しています。"
repo: "HenryBao912/greybrick"
stars: 88
forks: 10
open_issues: 0
size_kb: 167717
language: "Python"
created: "2026-12-03"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130693970892362069"]
fetched_at: "2026-12-28T09:45:27.813459+00:00"
---

# Greybrick

## 出来ること

- PBRマテリアルのcolor、normal、roughness、AOを低ビットのグリッドと小さなニューラルネットワークで符号化・復元するcodecをPyTorchで学習します。READMEによると、ASTC、RTXNTC、Basis Universal、AVIFとの比較、MetalシェーダーでのラップトップおよびiPhone上の実行、Unityでの実行を扱います。インタラクティブ概要とUnityデモへの案内もあります。

## 目的・背景

- 作者は大規模なテクスチャを使うUnreal環境を制作した経験から、NVIDIAのneural texture compressionを小規模に再構築し、コストと適用限界を調べる目的で開発したと説明しています。READMEでは出荷用SDKではなく、個人による研究プロトタイプとしています。

## 依存関係

- README本文で確認できる範囲では、学習にPyTorchを使います。その他の依存関係はこの資料から確認できません。

## 実行条件

- READMEはMetalシェーダーでラップトップとiPhone、Unityでの実行に言及しています。評価にはRTX 4090なども登場しますが、README本文だけでは一般的な実行環境の要件や対応OSの一覧は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは再現手順を`docs/reproduce.md`に案内しています。この資料には手順の本文が含まれていないため、具体的なコマンドや設定は記載できません。

## 変更履歴

- 2026-12-28: 初回登録
