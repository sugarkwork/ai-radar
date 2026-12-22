---
name: "Krea 2 Efficient Edit"
genre: "image-gen"
url: "https://github.com/BenDLH/comfyui-krea2-efficient-edit"
flags: ["unverified"]
risk_notes: "README記載の速度比較は作者による報告で、独立した実測ではありません。実用性と再現性は未確認です。記載されたテスト条件はKrea 2 Turbo/Rawの一部設定に限られ、その他のサンプラーや設定は未テストです。"
repo: "BenDLH/comfyui-krea2-efficient-edit"
stars: 23
forks: 3
open_issues: 0
size_kb: 32
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2135059471848415727"]
fetched_at: "2026-12-22T00:09:47.670230+00:00"
---

# Krea 2 Efficient Edit

## 出来ること

- ComfyUIでKrea 2 Identity Editを使う際、画像全体で初期ステップを実行し、モデルの予測と元画像の差から編集領域を検出して、その領域のクロップ上で残りのステップを実行するノードです。作者の説明では、クロップを元画像へ貼り戻し、編集領域外は元画像のまま保つ設計です。領域が検出されない場合や、領域が設定した上限を超える場合は全体処理へ戻ります。

## 目的・背景

- 作者は、局所編集で処理する領域を絞り、画像全体で残りのステップを実行する方法と比べて処理時間を短縮する目的を説明しています。README記載の速度比較では、Krea 2 Turbo fp8、RTX 4090などの条件下で複数例の所要時間が示されています。これらは作者の測定報告であり、独立検証済みの性能値ではありません。

## 依存関係

- READMEによると、先にcomfyui-krea2edit（1.2.5以上）とそのモデルをインストールする必要があります。追加のPython依存関係はないと記載されています。

## 実行条件

- ComfyUIのcustom_nodesへのGit clone、またはComfyUI-Managerから導入する手順が示されています。READMEにはKrea 2 TurboおよびKrea 2 Rawでテストした設定と、その他のサンプラー・設定は未テストであることが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. comfyui-krea2edit（1.2.5以上）とそのモデルをインストールします。2. `ComfyUI/custom_nodes`で `git clone https://github.com/BenDLH/comfyui-krea2-efficient-edit` を実行するか、ComfyUI-Managerから導入します。3. `example_workflows/krea2_efficient_edit.json` を開き、README記載のとおり、LoRA適用済みモデル、`Krea2EditGroundedEncode`の両出力、VAE、スケーリング済み画像を `Krea 2 Efficient Edit` ノードへ接続します。

## 変更履歴

- 2026-12-22: 初回登録
