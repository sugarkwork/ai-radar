---
name: "MAGI-2-ComfyUI"
genre: "video-gen"
url: "https://github.com/alisson-anjos/MAGI-2-ComfyUI"
repo: "alisson-anjos/MAGI-2-ComfyUI"
license: "unknown"
stars: 15
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 1092
archived: false
flags: ["unverified"]
risk_notes: "READMEにある速度・VRAM使用量・画質などの数値はリポジトリ作者の報告で、独立した実測としては確認していない。READMEでは32 GB以下のPC向けと説明する一方、作例に76.38 GiB VRAM使用の記載もあり、条件によって必要VRAMが異なる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/toyxyz3/status/2137659435141169188"]
fetched_at: "2026-12-29T00:52:59.147777+00:00"
---

# MAGI-2-ComfyUI

## 出来ること

- MAGI-2の動画・音声生成をComfyUIのカスタムノードから実行する構成をREADMEで案内。モデル読み込み、テキストエンコード、画像・動画・音声の参照入力、サンプリング、動画・音声デコードのノードを含む。

## 目的・背景

- READMEでは、MAGI-2とQwen3.5-27BテキストエンコーダーをW4A8量子化し、LatentFlowと組み合わせてコンシューマーPCで動かすことを目的として説明している。

## 依存関係

- READMEに記載された構成要素はComfyUI、MAGI-2、量子化エンジンLatentFlow。機能によってはTriton、comfy_kitchen、SageAttention、Wan2.2_VAE、EAR_VAEなどの利用記載がある。

## 実行条件

- READMEは8–12 GB、16 GB、24 GB、32 GBのGPU向けプリセットを記載し、LinuxとWindowsでのモデル読み込みを説明している。モデル重みはREADME記載のHugging Face配布先から別途用意する構成。個別機能の依存パッケージや全機能の必要VRAMはREADME記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のノードを使い、モデルをロードし、Text EncodeまたはPrompt Formatterでプロンプトを準備する。必要ならReference MediaとEncode Referencesで参照素材を接続し、SamplerからDecode Video & Audioへつないで動画出力する。READMEはComfyUIの標準モデルフォルダーへの配置にも触れている。

## 変更履歴

- 2026-12-29: 初回登録
