---
name: "Just Add Z"
genre: "3d-motion"
url: "https://github.com/lurkar/just-add-z"
repo: "lurkar/just-add-z"
license: "MIT"
stars: 289
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-10"
forks: 42
open_issues: 4
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 9299
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131753514305216598"]
fetched_at: "2026-12-27T08:39:36.068538+00:00"
---

# Just Add Z

## 出来ること

- READMEによると、Claude Codeから操作する3Dスタジオで、画像からのテクスチャ付きモデル作成、Mixamo形式のボーン付け、既存または文章指定のアニメーション、スキルエフェクト作成、GLB・FBX・USDZへの書き出しを行える。メッシュのワイヤーフレーム、UV、統計情報の表示機能も説明されている。これらはREADME記載の機能説明で、独立した実機検証結果ではない。

## 目的・背景

- 平面画像から3Dモデルを作成し、キャラクターのリギングやアニメーションを加えてゲームエンジン向けファイルにするためのClaude Codeプラグインとして説明されている。プロジェクトはAnthropicと提携・公認関係にないとREADMEに記載。

## 依存関係

- README記載の導入条件はClaude Code、Python 3、ChromeまたはMicrosoft Edge。ローカルAIエンジンを使う場合はNVIDIA GPUと追加のディスク容量が必要とされる。Tripoは任意の有料クラウドサービスとして記載されている。

## 実行条件

- READMEではWindows 10/11を案内し、macOS版はベータとして説明している。スタジオ自体はNVIDIA・AMD・IntelのGPUで動作するとされる一方、無料のローカルAIエンジンはWindowsとNVIDIA GPUが必要。ボーン生成にはGPUメモリ16 GB以上が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで ` /plugin install just-add-z --marketplace lurkar/just-add-z ` を実行してプラグインを追加し、新しいチャットで `/3d` を入力する。初回起動時にローカルAIエンジンや任意のTripo利用などを選ぶ手順がREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
