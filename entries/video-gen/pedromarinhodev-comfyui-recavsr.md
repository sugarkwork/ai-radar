---
name: "ComfyUI-ReCaVSR"
genre: "video-gen"
url: "https://github.com/PedroMarinhoDev/ComfyUI-ReCaVSR"
repo: "PedroMarinhoDev/ComfyUI-ReCaVSR"
license: "GPL-3.0"
stars: 101
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 12
open_issues: 6
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 28775
archived: false
flags: ["unverified"]
risk_notes: "速度・VRAM・画質の数値はREADME作者が記載した特定のGPU、ソフトウェア構成、動画での測定結果であり、独立には検証していない。長さに対してメモリ使用量が増えないという説明もREADMEの記載。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/dextune/status/2120920808742912304"]
fetched_at: "2026-12-08T01:44:25.491666+00:00"
---

# ComfyUI-ReCaVSR

## 出来ること

- ComfyUI上でReCaVSRを使い、動画をブロック単位で4倍アップスケールする。READMEによると、生成したブロックを順次フレームにデコードし、動画出力へエンコードする。FlashDecoderとWan 2.2 VAEを選択できる。

## 目的・背景

- READMEでは、ReCaVSRをWan2.2 TI2V-5Bを基にしたワンステップのストリーミング動画超解像モデルとして説明している。入力動画をブロックごとに処理し、前ブロックの潜在表現と過去のキー・バリューのキャッシュを再利用する。各動画クリップを1ショットとして扱うため、シーン切り替え後に一時的なちらつきが出る場合があるという投稿者の説明がある。

## 依存関係

- READMEのQuick startでは、リポジトリを`ComfyUI/custom_nodes`へ配置し、`pip install -r ComfyUI-ReCaVSR/requirements.txt`を実行する手順が示されている。Tritonはattentionカーネル、OpenCVは参照実装のフレームリサイズ用で、READMEは両方にフォールバックがあると説明している。

## 実行条件

- README記載の要件はComfyUI v0.44以降。モデルファイルは`ComfyUI/models/recavsr`に配置する。VRAMや処理時間は解像度、設定、GPUなどに依存する。READMEのベンチマークはLinux、ComfyUI 0.44.0、PyTorch 2.14.1、CUDA 13.2などの構成で行われたとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI-Managerで「ReCaVSR video super-resolution」を検索してインストールするか、Comfy Registryから`comfy node install comfyui-recavsr`を実行する。手動の場合は`ComfyUI/custom_nodes`でリポジトリをcloneし、README記載のrequirementsをインストールしてComfyUIを再起動する。
2. `ComfyUI/models/recavsr`にtransformerと`prompt.safetensors`、`flashdecoder.safetensors`を配置する。READMEはbf16版またはint8 ConvRot版のtransformerを案内している。
3. ComfyUIのTemplatesから`ComfyUI-ReCaVSR → recavsr_video_4x`を開くか、`example_workflows/recavsr_video_4x.json`を読み込む。Load Videoで動画を指定し、キューに追加する。READMEのワークフローはLoad Video → ReCaVSR Upscale Video → Save Videoの構成。

## 変更履歴

- 2026-12-08: 初回登録
