---
name: "OrbitX2V"
genre: "video-gen"
url: "https://github.com/OrientLuna/OrbitX2V"
flags: ["unverified"]
risk_notes: "READMEはv0.9.0を説明。投稿のv0.8固有の保存可能なバッチ実行と統一計時ログの詳細は添付READMEでは確認できない。チェックポイントには個別の上流ライセンスが適用される。 GitHub APIでライセンスを確認できていません。"
repo: "OrientLuna/OrbitX2V"
stars: 2
forks: 0
open_issues: 0
size_kb: 39629
language: "Python"
created: "2026-11-29"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:03:45.014183+00:00"
---

# OrbitX2V

## 出来ること

- MiniMax-H3、LTX-2.5、HunyuanVideo 1.5、Wan2.2をCLI・TUI・ComfyUIから利用できると作者は説明している。LingBot-30BとMAGI-2-114BはComfyUIまたは段階的CLIワークフローに対応。v0.9.0ではDiT向け疎アテンションを追加。構図や動きの軌跡が変わる場合がある。

## 目的・背景

- 一般向けGPUで動画・音声動画生成モデルを動かすための実行基盤。READMEには10 GBの物理VRAMでの実行例と、条件別の作者測定結果が掲載されている。

## 依存関係

- NVIDIA CUDA、ComfyUI、モデル重み。ComfyUI経由では公式ComfyUI-OrbitX2Vプラグインを使用する。ソースコードはApache-2.0。重みの利用条件は各配布元に従う。

## 実行条件

- 推論にはCUDAが必要。必要VRAMはモデルとチェックポイント構成によって異なる。README記載の検証構成は10 GBから複数GPU構成まである。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い `pip install -U orbit-x2v`、`orbit-x2v probe --human` を実行する。`ORBIT_MODELS_DIR` と `ORBIT_COMFYUI_DIR` に各ディレクトリを設定し、`orbit-x2v job quick --model <重みファイルのパス> --prompt "A coastal commuter train crossing a sunlit steel viaduct above turquoise morning waves." --no-stay` で実行する。TUIは `orbit-x2v tui` で起動。

## 変更履歴

- 2026-12-22: 初回登録
