---
name: "ComfyUI MiniMax H3 · pi-H3 Workflow"
genre: "video-gen"
url: "https://github.com/pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow"
repo: "pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow"
license: "unknown"
stars: 31
language: "unknown"
created: "2026-11-23"
updated: "2026-11-23"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1629
archived: false
flags: ["unverified"]
risk_notes: "RTX 3060 12GBでの生成時間や約30秒出力はREADME記載の投稿者報告で、独立検証されていません。WindowsでSpark-Attnがエラーになる可能性もREADME記載の注意です。リポジトリのライセンスはGitHub APIでunknown。モデル・カスタムノードのライセンスと利用条件はそれぞれの配布元で確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/PixelAigc/status/2124707656212582887"]
fetched_at: "2026-11-23T12:40:46.434063+00:00"
---

# ComfyUI MiniMax H3 · pi-H3 Workflow

> 出典の確認日時: 2026-11-23 12:39 UTC ～ 2026-11-23 12:40 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、MiniMax H3向けComfyUI FL2VAワークフローで、テキストプロンプトと任意の首帧・尾帧を条件に動画と同期音声を生成します。pi-H3 Adapterを使った2ステップまたは4ステップの設定を選べます。Sol Block Sparse Attentionによるサンプリング高速化とDWDによる動画デコード経路も用意されています。

## 目的・背景

- 首尾フレームで映像を制約しながら音声付き動画を生成するComfyUI用ワークフローとしてREADMEで紹介されています。RTX 3060 12GBでの処理時間や出力長に関する数値は投稿者の実測報告であり、独立検証結果ではありません。

## 依存関係

- ComfyUIと必須カスタムノードComfyUI-piFlowが必要です。READMEはさらに、MiniMax H3のベースモデル、pi-H3の2-stepまたは4-step Adapter、Qwen3VLテキストエンコーダー、動画VAE、音声VAEを指定のモデルフォルダーへ配置する手順を示しています。

## 実行条件

- READMEはWindows向けの注意を記載し、Spark-AttnノードはWindowsでエラーになる可能性があるため有効化しないよう案内しています。Sol Attentionが互換性の問題を起こす場合はDense Attentionへ切り替えられます。必要なVRAMや対応するComfyUIの具体的なバージョンはREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリの `pi-H3-DWD-3060-2.json` を取得してComfyUIへドラッグし、ワークフローを読み込みます。2. ComfyUI ManagerまたはREADME記載の方法でComfyUI-piFlowをインストールして再起動します。3. READMEの一覧に従いベースモデル、Adapter、テキストエンコーダー、動画・音声VAEを配置します。4. First frameとLast frameを設定し、steps、画角、解像度、秒数、プロンプトを指定して実行します。

## 変更履歴

- 2026-12-05: 初回登録
