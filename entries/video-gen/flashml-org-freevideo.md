---
name: "FreeVideo"
genre: "video-gen"
url: "https://github.com/FlashML-org/FreeVideo"
repo: "FlashML-org/FreeVideo"
license: "Apache-2.0"
stars: 6138
language: "Python"
created: "2026-09-13"
updated: "2026-12-08"
forks: 871
open_issues: 1109
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 77240
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるWindows実行ファイルのサイズ（105.8MB）は添付READMEで確認できない。8GB VRAM・16GB RAMでの動作条件は、READMEではNVIDIA compute capability 8.0以上という条件付きで説明されている。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/superfang119/status/2130310500278006030"]
fetched_at: "2026-12-09T16:38:02.852114+00:00"
---

# FreeVideo

## 出来ること

- 公式READMEでは、MiniMax H3のローカル動画生成、テキスト・始終フレーム・画像・動画・音声を使った入力、コミュニティLoRA、ComfyUI内の創作ワークスペースとノード表示、二段階サンプリング、バッチ生成、生成履歴を説明している。作者の説明では、対応NVIDIA GPUでVRAM・システムメモリ・ディスクへの重み配置や計算精度を調整し、8GB VRAM・16GB RAMからの実行を可能にする。Apple silicon Macはプレビュー版。

## 目的・背景

- 手元のコンピューターでMiniMax H3をローカル推論し、ComfyUIから動画を生成・編集するためのツール。READMEはOpenVDNの8-step VDN-H3とVideo DeltaNetのhybrid attentionを基盤として挙げている。これらの性能説明は作者の記載で、独立した実測結果ではない。

## 依存関係

- ランチャーはComfyUI、実行環境、モデルをセットアップし、既存のComfyUIやモデルを再利用できるとREADMEに記載。既存ComfyUIにカスタムノードとして導入する方法もある。

## 実行条件

- READMEでは、NVIDIA GPUはcompute capability 8.0以上（例：RTX 30シリーズ以降）が対象。Apple silicon Macはプレビュー版。Windows、macOS、Linux向けランチャーが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows：公式READMEのリンクからFreeVideo.exeを入手して実行し、既存ComfyUIフォルダーを選ぶか新規インストールを選択。必要なら既存モデルフォルダーを追加し、「Install & launch」をクリックする。既存ComfyUIではcustom_nodesで公式リポジトリをcloneし、ComfyUIを再起動してWorkflow → Browse Templates → FreeVideo → FreeVideo-All-in-Oneを開き、Settingsでセットアップする。LinuxデスクトップはAppImageを実行してWindowsと同様に進める。Linux端末ではリポジトリをcloneしてsetup.shを実行する。

## 変更履歴

- 2026-12-09: 初回登録
