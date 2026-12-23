---
name: "DragAV"
genre: "video-gen"
url: "https://github.com/guangzhaoli/DragAV"
repo: "guangzhaoli/DragAV"
stars: 7
forks: 0
open_issues: 0
size_kb: 13359
language: "Python"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2135498867114139940"]
fetched_at: "2026-12-23T11:02:45.857506+00:00"
---

# DragAV

## 出来ること

- 作者の説明では、画像とキャプションを起点に点の軌跡で物体やカメラの動きを制御し、映像とステレオ音声を生成する。参照音声は不要。同じ軌跡を別の画像とプロンプトに再利用できる。出力仕様は124フレーム、704×384、24 fps、32 kHzステレオ音声のMP4。実用性・再現性は未確認。

## 目的・背景

- MiniMax-H3を基盤とするアダプターで、動きの軌跡を映像と音のタイミングの制御に使う。作者はゴルフの打撃音や複数の気球の軌跡を例示している。READMEによればプレビューには異なるサンプリングシードが使われている。

## 依存関係

- MiniMax-H3、DragAVアダプター、VideoX-Fun、Diffusersを使用。VideoX-Funは968f0e2192ba4c7a12868bf36d73260d135424caに固定する手順が記載されている。コードのApache-2.0ライセンスはモデル重み、第三者依存物、作例素材を対象に含まない。

## 実行条件

- README指定はLinux、Python 3.12、uv。作者はBF16対応NVIDIA GPUと80 GB以上のVRAMを推奨している。CPUでの入力確認には重み不要。WindowsやmacOSでの実行条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された手順。コマンドは未実行。

```bash
git clone https://github.com/guangzhaoli/DragAV.git
cd DragAV
git clone https://github.com/aigc-apps/VideoX-Fun.git
git -C VideoX-Fun checkout 968f0e2192ba4c7a12868bf36d73260d135424ca
uv sync
```
MiniMax-H3の完全なFL2VAフォルダーをmodel_index.jsonごとweights/MiniMax-H3/に配置する。続いてアダプターを取得し、チェックサムを確認する。

```bash
uv run hf download guangzhaoli/DragAV config.json DragAV.safetensors SHA256SUMS --local-dir weights/DragAV
(cd weights/DragAV && sha256sum -c SHA256SUMS)
```
入力確認と単一デモの推論は以下。出力先はresults/demo/。

```bash
uv run python infer.py --demo --check-inputs
bash infer_demo.sh --id snd_basketball
```
全11デモは `bash infer_demo.sh`。

## 変更履歴

- 2026-12-23: 初回登録
