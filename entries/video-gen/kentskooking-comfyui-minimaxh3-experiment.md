---
name: "MiniMax H3 Experiments"
genre: "video-gen"
url: "https://github.com/Kentskooking/ComfyUI-MiniMaxH3-Experiment"
repo: "Kentskooking/ComfyUI-MiniMaxH3-Experiment"
license: "MIT"
stars: 138
language: "Python"
created: "2026-11-01"
updated: "2026-12-27"
forks: 16
open_issues: 1
commits_30d: 61
commit_cadence: "daily"
commits_90d: 92
size_kb: 2191
archived: false
flags: ["unverified"]
risk_notes: "README上の説明に基づく登録で、実機での動作は未確認です。ネイティブのMiniMax H3対応が必要で、モデルは同梱されません。Gemini自動プロンプト機能は任意で、Gemini利用時はAPIキーが必要です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2130475218800152700"]
fetched_at: "2026-12-28T21:10:51.501611+00:00"
---

# MiniMax H3 Experiments

## 出来ること

- ComfyUI用の実験ノード集。READMEはmasked conditioning、latent blending、マスクプレビュー、アニメーション付き参照画像ミキシングを挙げています。8画像の連続フローループ、複数動画フロー、Anim2D motion、AnimateDiff V2、同心円キャンバスの各ワークフロー例があります。

## 目的・背景

- READMEでは、MiniMax H3を使うComfyUI向けの実験として紹介されています。

## 依存関係

- ネイティブのMiniMax H3対応が必要です。必要に応じてComfyUIのPython環境にrequirements.txtをインストールします。READMEによると、Multi-Image FlowとAnimateDiff V2はこのパックだけで利用でき、KJNodesのライブプレビューとSageAttentionは任意です。古いcanvas/blend例はVideoHelperSuite、KJNodes、Essentialsを必要とします。モデルは同梱されません。Gemini自動プロンプトは任意で、Comfy経由またはGoogle AI Studio経由でGeminiに接続します。

## 実行条件

- READMEに記載された導入手順は、リポジトリをComfyUI/custom_nodesへクローンし、必要ならComfyUIのPython環境にrequirements.txtをインストールして、ComfyUIを再起動しブラウザーを更新することです。Gemini自動プロンプトを使う場合はAPIキーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってリポジトリをComfyUI/custom_nodesへクローンし、必要に応じてrequirements.txtをインストールしてComfyUIを再起動します。最初の例としてREADMEは8-image continuous flow loopを案内しています。Gemini自動プロンプトを使わない場合は該当ノードをbypassにして手動プロンプトを使います。

## 変更履歴

- 2026-12-28: 初回登録
