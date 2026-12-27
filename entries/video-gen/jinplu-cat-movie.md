---
name: "CaT-Movie"
genre: "video-gen"
url: "https://github.com/JinPLu/CaT-Movie"
repo: "JinPLu/CaT-Movie"
license: "Apache-2.0"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードをApache-2.0、モデル・データ・キャッシュ・ベンチマーク素材をCC BY-NC-SA 4.0（非商用研究向け）としています。実際の利用では対象ごとの条件を確認してください。投稿の「計画したカットの97.4%を実行」という数値は、提供されたREADME本文の範囲では確認できません。"
stars: 6
forks: 0
open_issues: 0
size_kb: 199390
created: "2026-11-17"
updated: "2026-11-27"
commits_30d: 3
commits_90d: 19
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124450316158423222"]
fetched_at: "2026-12-27T00:00:34.173097+00:00"
---

# CaT-Movie

## 出来ること

- ストーリーやショット指定から、登場する人物・物体・場所の登録、ショットごとのカメラ・状態計画、生成用プロンプトを含むストーリーボードを作成し、ウィンドウ単位で動画を生成する構成です。READMEは、再登場する要素に応じて過去の参照フレームを選び、ショットごとのクロスアテンションと参照ルーティング付きの疎な自己注意を使うと説明しています。

## 目的・背景

- READMEでは、ショットごとの生成はカットを守りやすい一方で要素を忘れ、複数ショットをまとめた生成ではウィンドウ境界で一貫性が崩れやすいという課題に対し、計画・フレーム参照・レンダリングを同じストーリーボードに結びつける設計を説明しています。これらはREADMEに記載された設計と主張であり、独立した実機検証ではありません。

## 依存関係

- READMEに明記された主要モデルは、Global Storyboard PlannerのQwen3.8-27BとLocal Window RendererのWan2.2-TI2V-5Bです。コードの完全な依存パッケージ一覧は、提供されたREADME本文から確認できません。

## 実行条件

- READMEはレンダラーについて704p、24 fpsと記載し、テスト時の生成上限を7秒と説明しています。必要なGPU、メモリ、OS、具体的なセットアップ条件は提供されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には、インストールから生成までの実行コマンドを確認できる手順はありません。README記載の構成は、ストーリーまたはショット指定をストーリーボード計画に変換し、計画に基づく参照フレームを選択して、Wan2.2-TI2V-5Bでウィンドウ単位にレンダリングするものです。

## 変更履歴

- 2026-12-27: 初回登録
