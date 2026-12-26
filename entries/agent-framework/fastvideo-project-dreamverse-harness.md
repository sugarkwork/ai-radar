---
name: "DreamVerse Harness"
genre: "agent-framework"
url: "https://github.com/fastvideo-project/dreamverse-harness"
repo: "fastvideo-project/dreamverse-harness"
license: "MIT"
stars: 133
language: "TypeScript"
created: "2026-09-24"
updated: "2026-12-24"
forks: 17
open_issues: 18
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 100
size_kb: 329364
archived: false
flags: ["unverified"]
risk_notes: "READMEではresearch previewとされ、breaking changesの可能性が明記されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2123983992823112042"]
fetched_at: "2026-12-26T08:30:18.762887+00:00"
---

# DreamVerse Harness

## 出来ること

- READMEの説明では、チャットで映画を説明すると、エージェントがストーリーの分解、キャラクターや場所の参照設定、各ショットのレンダリング、タイムライン編集を支援します。動画・画像・音声モデルはprovider pluginとして接続する構成です。

## 目的・背景

- 単一クリップの生成から映画制作の工程へ広げることを目的として、ローカルまたはGPU環境のFastVideoサーバーを使うAI映像制作環境として説明されています。これらの機能・効果はREADMEの記述に基づき、独立した実機検証ではありません。

## 依存関係

- README記載の前提はNode.js ^22.19.0または>=24.0.0、pnpm 11.7.0、ffmpeg、ffprobe、映像生成用FastVideoサーバー、エージェント用OpenAI互換チャットエンドポイントです。

## 実行条件

- READMEのFastH3 8-Step例ではGPUサーバーを使い、4基のNVIDIA GPU、または各80 GB超のメモリを持つ2基のGPU構成が案内されています。別途、単一GPU向けFastH3 OmniRef設定やApple Silicon向け設定例も挙げられています。エージェントにはOpenAI互換エンドポイントを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、(1) FastVideoをインストールしてFastH3サーバーを起動、(2) DreamVerse Harnessをcloneしてpnpm installとpnpm run build、(3) video-harness profileを作成してFastVideo providerを設定、(4) エージェントのendpoint・API key・ffmpeg・プロジェクト保存先を環境変数に設定、(5) scripts/video-harness/launch.sh webを実行、です。

## 変更履歴

- 2026-12-26: 初回登録
