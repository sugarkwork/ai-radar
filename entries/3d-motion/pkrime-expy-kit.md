---
name: "Expy Kit"
genre: "3d-motion"
url: "https://github.com/pKrime/Expy-Kit"
flags: ["unverified"]
risk_notes: "READMEでは対応するBlenderのバージョンと追加依存関係が確認できません。ライセンスも確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "pKrime/Expy-Kit"
stars: 453
forks: 42
open_issues: 22
size_kb: 544
language: "Python"
created: "2021-01-27"
updated: "2025-12-17"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135425131769979262"]
fetched_at: "2026-12-22T23:05:07.643959+00:00"
---

# Expy Kit

## 出来ること

- Blenderのポーズモードのメニューから、Rigifyアーマチュアのゲームエンジン向け階層への変換、メタリグ抽出、Unreal Engineから再インポートした骨の.L/.R命名の復元、Rigify/UnrealキャラクターのMixamo向け骨名変換を行えます。ほかに、子ボーンの接続、制約の有効化・無効化・削除、別アーマチュアへのボーン制約、アクションの開始・終了に基づく再生範囲設定などの項目があります。これらはREADMEに記載された機能で、実機での動作は未確認です。

## 目的・背景

- 異なる種類のキャラクターリグ間の切り替えや、RigifyのリグをゲームエンジンやMixamoで扱うための変換を支援するBlenderアドオンです。

## 依存関係

- READMEに追加依存関係の記載はありません。

## 実行条件

- Blenderのアドオンとしてインストールして有効化し、ポーズモードで右クリックして表示されるポーズメニューから操作します。READMEには対応Blenderバージョンの記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubリポジトリの「Code」から「Download Zip」を選び、Blenderのアドオン設定でインストールして有効化します。READMEには、代替手順としてリポジトリをBlenderの`Scripts/addons`パスにgit cloneする方法も記載されています。有効化後はポーズモードで右クリックし、ポーズメニューのBinding、Conversion、Animation項目を使用します。

## 変更履歴

- 2026-12-22: 初回登録
