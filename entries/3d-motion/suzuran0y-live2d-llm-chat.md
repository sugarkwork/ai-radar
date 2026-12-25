---
name: "Live2D-LLM-Chat"
genre: "3d-motion"
url: "https://github.com/suzuran0y/Live2D-LLM-Chat"
repo: "suzuran0y/Live2D-LLM-Chat"
license: "Apache-2.0"
stars: 67
language: "JavaScript"
created: "2025-02-28"
updated: "2026-11-03"
forks: 9
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 6208
archived: false
flags: ["unverified"]
risk_notes: "README入力が途中で終わっているため、後半の設定手順・実行条件は確認できていない。README記載の機能・制限は独立実測ではなく、実用性や再現性は未確認。Windows x64プレビューは署名・一般公開前と投稿者が述べている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123657594027774396"]
fetched_at: "2026-12-25T11:01:21.887998+00:00"
---

# Live2D-LLM-Chat

## 出来ること

- Live2Dアバター、音声認識（SenseVoice）、ローカルLLM、音声合成（Windows音声または任意のCosyVoice3）を組み合わせたキャラクター対話を提供する。音声入力とテキストチャットに対応し、音声再生に連動するリップシンク、視線、まばたき、呼吸、物理演算をREADMEが説明している。会話はSQLiteに保存され、再起動後に復元する。クラウドモデル、会話の自動要約、グローバル録音ショートカット等は未実装とREADMEに記載。

## 目的・背景

- Live2Dキャラクターと音声認識・言語モデル・音声合成を統合し、ローカル環境でキャラクターとの音声またはテキスト対話を行うプロジェクト。

## 依存関係

- README記載の構成はElectron、WebGL/Cubism Core・Framework、SenseVoice/FunASR用の別Python環境、LM Studioまたはloopback互換のローカルChat Completionsエンドポイント、Windows音声または任意のCosyVoice3用Python CUDA環境、sql.js。各コンポーネントとモデルには個別のライセンスがある。

## 実行条件

- Windows x64プレビューにはデスクトップ実行環境が含まれ、テキストチャットとWindows音声にはNode・pnpm・Pythonの追加導入は不要。モデル応答には別途起動したローカルモデルサービスが必要。ソース開発はNode 22.12以上、pnpm 11.25.0、アバターSDK準備にPowerShell 7が必要。ASRはPython 3.11/3.12の別環境、CosyVoice3はPython 3.11と互換性のあるNVIDIA CUDA環境を使う。アバター素材、音声モデル、Python環境は基本アプリと別途用意する。その他のプラットフォームは検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows x64プレビューは展開して`Live2D-LLM-Chat.exe`を実行するか、README記載の`Install-Live2D.ps1`を実行する。応答を使うには別途ローカルモデルサービスを起動する。ソース開発ではリポジトリをcloneし、`pnpm install --frozen-lockfile`、`pnpm setup:desktop`を実行する。アバター描画用Cubism SDKはPowerShell 7で`tools/prepare-avatar-sdk.ps1`を実行して準備する。音声認識とCosyVoice3は個別のPython環境・モデル資産が必要。詳細条件はREADME記載の各手順を参照。

## 変更履歴

- 2026-12-25: 初回登録
