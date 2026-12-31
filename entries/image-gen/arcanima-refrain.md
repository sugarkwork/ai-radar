---
name: "Refrain"
genre: "image-gen"
url: "https://github.com/ArcAnima/Refrain"
repo: "ArcAnima/Refrain"
license: "unknown"
stars: 7
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 5329
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できていません。対応GPUや必要VRAMの具体的な条件もREADMEの確認範囲では不明です。README記載のベンチマーク値は著者による報告で、独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/sep_is_heim/status/2138548988324524543"]
fetched_at: "2026-12-31T11:35:16.210358+00:00"
---

# Refrain

## 出来ること

- SnapRefによる最大8枚の参照画像を使ったキャラクター・画風の指定を案内するComfyUI向けプロジェクトです。READMEにはStudioワークフロー、参照画像の役割や強度の設定、複数キャラクターと共有スタイルの設定、パス数比較用ワークフローが記載されています。

## 目的・背景

- READMEはRefrainを「Variable-Depth Looped DiT with Native Reference Conditioning」と説明し、参照画像によるキャラクターと画風のガイドを用途として掲げています。性能や生成結果に関するベンチマーク記述はREADME作者の報告です。

## 依存関係

- READMEの導入手順ではComfyUI、Refrainのモデルチェックポイント1種、Qwen3 0.6B text encoder、Qwen Image VAEを用意します。text encoderとVAEはAnima由来の指定ファイルです。

## 実行条件

- READMEは対応GPUでのBF16からFP8への切り替え例を示していますが、対応GPUの型番や必要VRAMは確認範囲に記載がありません。独立した実機検証は行われていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、GitHubのCode → Download ZIPで取得して展開し、同梱ComfyUIフォルダーの内容をComfyUIのディレクトリへコピー、モデルファイルを指定フォルダーに配置、ComfyUIを再起動してワークフローライブラリから「Refrain → Studio」を開く、というものです。モデルはBF16またはFP8のチェックポイントを1つ選び、text encoderとVAEも配置します。

## 変更履歴

- 2026-12-31: 初回登録
