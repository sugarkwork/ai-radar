---
name: "Casual Exo2Ego"
genre: "video-gen"
url: "https://huggingface.co/MLShih/casual_exo2ego"
model: "MLShih/casual_exo2ego"
license: "other"
downloads: 0
likes: 21
created: "2026-12-02"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community Licenseには利用地域の制限があり、米国・EU・英国・韓国は適用地域から除外されています。SAM 3とSAM 3D Bodyの取得にはアクセス申請が必要で、SMPL-Xモデルには登録とライセンス同意が必要です。約113 GBはREADME記載の重み合計で、必要VRAM量を示す値ではありません。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131609926334329063"]
fetched_at: "2026-12-27T13:22:31Z"
---

# Casual Exo2Ego

## 出来ること

- 第三者視点の動画と選択した人物を入力し、その人物の一人称視点動画を生成するためのMiniMax H3用ego-view LoRAと推論パイプラインです。モデルカードは、元動画とシーン・身体・カメラ動作の一人称レンダーを生成のガイドに使うと説明しています。

## 目的・背景

- カジュアルな第三者視点映像から、撮影カメラが動く場合も含めて対象人物の視点映像を合成する研究プロジェクトです。性能向上の評価は論文の著者報告で、独立に再検証した結果ではありません。

## 収録ファイル

- Hugging Faceのモデルリポジトリはego-view LoRA（`weights/ego_adapter.safetensors`）を配布しています。作者の公式GitHubには推論コード、設定、デモ、例動画などがあります。README記載の重み合計は約113 GBで、SAM-Body4D関連、SMPL-X、Pi3X、MiniMax H3各重みを含みます。

## 実行条件

- 公式READMEはx86_64 Linux、Python 3.12、PyTorch 2.10.0、torchvision 0.25.0、CUDA 12.8を案内し、NVIDIA H200でテストしたと記載しています。CPU offloadはGPUメモリ使用量を抑える任意設定です。民生GPUでの必要VRAMや動作可否は明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、x86_64 Linux上でPython 3.12環境を作成し、指定版のPyTorch・torchvisionとrequirementsを導入して、必要な重みをREADME記載のパスに配置してから実行するものです。ローカルブラウザデモは`bash demo/launch.sh --port 7860`で起動し、人物を検出して対象人物を選びます。CLI例は`./run.sh run --video examples/videos/horsejump-high.mp4 --frames 39`です。

## 変更履歴

- 2026-12-27: 初回登録
