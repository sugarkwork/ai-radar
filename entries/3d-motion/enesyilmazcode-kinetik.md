---
name: "Kinetik"
genre: "3d-motion"
url: "https://github.com/EnesYilmazcode/Kinetik"
repo: "EnesYilmazcode/Kinetik"
license: "unknown"
stars: 10
language: "JavaScript"
created: "2026-03-28"
updated: "2026-10-21"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 44
size_kb: 156896
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できず、利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135148314404212959"]
fetched_at: "2026-12-22T01:37:08.106002+00:00"
---

# Kinetik

## 出来ること

- 公式READMEによると、文章からアニメーション付き3Dシーンを作り、オブジェクトやモーションを編集できます。Geminiがシーン配置用JSONとモーション用プロンプトを作り、KimodoがモーションをBVHに変換し、Three.jsがブラウザーで描画します。READMEにはモーションタイムライン、オブジェクト編集、地形、カメラ追従などの機能も記載されています。これらはREADMEの説明で、独立した動作評価ではありません。

## 目的・背景

- READMEは、モーションキャプチャやBlender、アニメーターを使わず、文章から3Dシーンを作成・編集するエディターとして説明しています。

## 依存関係

- README記載の構成はGemini 2.5 Flash、NVIDIA Kimodo、Modal、Three.jsです。モデル生成にはNanobanana（Gemini Flash Image）とfal.aiのTrellis v1を使う手順も記載されています。

## 実行条件

- READMEのローカル実行手順ではModal CLIのセットアップと、Hugging FaceトークンをModal secretとして登録することが必要です。KimodoのテキストエンコーダーLlama 3 8Bについて、Hugging Faceアカウントでmeta-llama/Meta-Llama-3-8B-Instructへのアクセス権が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install modal`、`modal setup`を実行し、`modal secret create kinetik-hf HF_TOKEN=<your token>`でトークンを登録します。任意で`modal run scripts/modal_app.py --prompt "a person waves hello"`を実行し、`modal deploy scripts/modal_app.py`でWebエンドポイントをデプロイします。フロントエンドのAPI先をデプロイ先に設定してから、`python -m http.server 8080`で配信します。

## 変更履歴

- 2026-12-22: 初回登録
