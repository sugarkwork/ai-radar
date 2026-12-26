---
name: "ComfyUI-SYSTMS-Pose"
genre: "3d-motion"
url: "https://github.com/systms-ai/ComfyUI-SYSTMS-Pose"
repo: "systms-ai/ComfyUI-SYSTMS-Pose"
stars: 278
forks: 25
open_issues: 2
size_kb: 21687
language: "Python"
created: "2026-12-07"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2132632069268492623"]
fetched_at: "2026-12-26T11:58:25.623230+00:00"
---

# ComfyUI-SYSTMS-Pose

## 出来ること

- 作者のREADMEによると、Sapiens2 `raw_308` 顔ポーズを使い、表情ポーズの補間・合成、顔のコントロール、音声に合わせたリップシンク、顔の動き、カメラモーションを作るComfyUIカスタムノードです。Wan 2.2 Fun VACE、LTX 2.5、MiniMax H3などのポーズ条件付き動画モデルに使う想定と説明されています。機能・対応例はREADME上の作者説明です。

## 目的・背景

- 顔の表情や音声リップシンク、カメラ動作をSapiens2ポーズ系列として組み立て、動画生成ワークフローへ渡すためのノード群です。READMEには、Sapiens2のドット列を単独で書き出して独自パイプラインで使う用途も記載されています。

## 依存関係

- README記載の基本要件は、ComfyUIのV3 / Nodes 2.0対応ビルド、`kijai/ComfyUI-Sapiens2`、Sapiens2 Poseチェックポイントです。Voice Lipsyncの`wav2vec2_ipa_onnx`エンジンには`onnxruntime`と`huggingface-hub`が必要とされ、初回実行時にモデルを自動取得すると説明されています。Gemini連携によるLLM補助は任意です。

## 実行条件

- READMEはComfyUIの`custom_nodes`へGit cloneし、`pip install -r requirements.txt`を実行してComfyUIを再起動する手順を示しています。チェックポイントは`ComfyUI/models/sapiens2/`に配置します。README記載のローカル音声処理はCPU実行で、`acoustic_formant`は追加ダウンロードなしとされています。実機での動作はこの確認では検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI Managerで`SYSTMS-POSE`を検索してInstallするか、README記載の手動手順でリポジトリを`ComfyUI/custom_nodes`へcloneします。
2. `pip install -r requirements.txt`を実行し、Sapiens2 Poseチェックポイントを`ComfyUI/models/sapiens2/`へ配置します。
3. ComfyUIを再起動し、`SYSTMS-POSE/`配下のノードを使います。

## 変更履歴

- 2026-12-26: 初回登録
