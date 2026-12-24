---
name: "pi-H3 1.5"
genre: "video-gen"
url: "https://huggingface.co/Lakonik/pi-H3"
model: "Lakonik/pi-H3"
license: "other"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community License Agreementの適用地域は米国、EU、英国、韓国を除く地域と記載されている。利用前に対象地域・利用条件を原文で確認すること。"
downloads: 341309
likes: 405
created: "2026-11-12"
updated: "2026-12-03"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/x_sanjin/status/2133728962148962593"]
fetched_at: "2026-12-25T00:00:00+09:00"
---

# pi-H3 1.5

## 出来ること

- MiniMax H3用の2ステップまたは4ステップの動画生成アダプター。作者の説明では、DWD版は最終ステップで動画フレームを直接予測し、動画VAEデコーダーを省略する。テキスト、先頭フレーム、末尾フレームで条件付けできる。

## 目的・背景

- 作者の説明では、pi-Flow v2の少ステップ蒸留とDWDを組み合わせ、MiniMax H3の生成ステップ数と動画デコード処理を減らす。1.5は1.0より画像から動画への一貫性とちらつきを改善したと作者が述べている。また、短い・形式の緩いプロンプトでは1.0より結果が悪くなる場合があるとして、MiniMax H3形式の詳細なプロンプトを推奨している。これらは作者の説明であり、独立測定ではない。

## 収録ファイル

- Hugging Face配布物には2・4ステップのDWDアダプターとVAEデコーダー使用版がある。ComfyUI用としてINT8 ConvRot版も掲載。ComfyUI用ノードと1.5ワークフローは作者の別リポジトリ ComfyUI-piFlow にある。

## 実行条件

- 作者のComfyUI-piFlow READMEはComfyUI 0.45.0以上を要求し、配布アダプターおよびベースのMiniMax H3モデルの各ライセンスが適用されると記載。モデルカードのDiffusers手順ではPyTorch、Diffusers、Transformers、Accelerateを使用し、CUDA例ではbfloat16を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは作者のComfyUI-piFlowリポジトリをComfyUI/custom_nodesへ導入し、同リポジトリのpi-H3 1.5ワークフローを使う。選択した2または4ステップに対応するアダプターを用意し、ベースのMiniMax H3モデルと組み合わせる。Diffusers利用時はモデルカード掲載のLakonLab導入手順に従い、2または4のNUM_STEPSに対応するアダプターを読み込む。

## 変更履歴

- 2026-12-24: 初回登録
