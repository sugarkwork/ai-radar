---
name: "Openjutsu"
genre: "video-gen"
url: "https://github.com/D3voz/openjutsu"
flags: ["unverified"]
risk_notes: "提示されたREADMEはCOMFYUI_URLの説明途中で途切れているため、接続先設定を含む完全な導入・起動手順は確認できません。"
repo: "D3voz/openjutsu"
stars: 2942
forks: 498
open_issues: 54
size_kb: 69979
language: "TypeScript"
created: "2026-10-26"
updated: "2026-10-30"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 74
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GYLQ520/status/2120702434507100210"]
fetched_at: "2026-12-20T23:03:56.798021+00:00"
---

# Openjutsu

## 出来ること

- Next.jsの画面からComfyUIワークフローを使い、動画の人物を写真の人物に置き換えるほか、髪・服・物体の変更、物体の除去、背景変更を行う構成です。READMEによると、カメラ、カット、動き、音声は維持され、置換対象の領域を再生成します。これらはREADMEの機能説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは、動画の人物や物体を置き換えるGenjutsu風のオープンソースアプリとして説明しています。Next.jsのフロントエンドをComfyUIワークフローに接続し、重みをローカルGPUで実行する設計です。

## 依存関係

- ComfyUI 0.41.2以上、Node.js 22.6以上、comfy-api-proxy用のPythonが必要です。READMEはNVIDIA GPUも要件として挙げています。カスタムノードとしてSolarRenderer、ComfyUI-MiniMaxH3-Context-Loop 0.7.3以上、ComfyUI-Fantastic-MiniMaxH3-PromptBuilder、ComfyUI-KJNodes、comfyui_controlnet_aux、ComfyUI-VideoHelperSuite、comfyui-h3-oneclick-swapなどを列挙し、導入先をComfyUI/custom_nodesとして、導入後にComfyUIを再起動するよう記載しています。

## 実行条件

- READMEのテスト環境はNVIDIA RTX 4060 Ti 16 GBとシステムRAM 64 GBで、H3のint8モデルはRAMからストリーミングすると説明しています。必要なVRAM量はモデルのファイルサイズだけでは判断できず、画像・動画コンテキストや作業メモリも考慮するよう案内しています。選択したワークフローに対するノードとモデルファイルの存在確認機能がありますが、Python依存関係、モデルの完全性、利用可能VRAMは確認対象外です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された流れは、ComfyUIと必要なカスタムノードを用意し、ComfyUIを再起動した後、Openjutsuの画面で動画と人物写真を入力してGenerateを実行する、というものです。ビジュアル説明モデルはComfyUI/models/text_encodersに配置してRefresh modelsで読み込みます。README抜粋には完全な導入コマンドとCOMFYUI_URL設定の説明が含まれていません。

## 変更履歴

- 2026-12-20: 初回登録
