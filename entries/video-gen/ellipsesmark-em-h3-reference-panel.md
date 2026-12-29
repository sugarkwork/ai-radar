---
name: "EM H3 Reference Panel"
genre: "video-gen"
url: "https://github.com/EllipsesMark/EM-H3-Reference-Panel"
repo: "EllipsesMark/EM-H3-Reference-Panel"
license: "unknown"
stars: 1
language: "JavaScript"
created: "2026-11-25"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 19
size_kb: 23737
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2125723022615253088"]
fetched_at: "2026-12-29T03:56:23.238435+00:00"
---

# EM H3 Reference Panel

## 出来ること

- ComfyUI上でMiniMax H3用の参照画像、RefMod、Mix、I2Vの各モードを使い、参照入力の選択、プロンプト準備、H3 conditioningの組み立てを行う。LLMローダーはローカルGGUFモデルと任意のvision projector、またはOpenAI互換チャット補完サーバーへのHTTP接続を選択できる。ノード単体では拡散モデルの読み込みや動画生成は行わない。

## 目的・背景

- MiniMax H3向けの参照ガイド付きプロンプト準備とI2Vワークフローを、ComfyUIのカスタムノードとしてまとめたリポジトリ。READMEによると、旧式のComfyUI-H3-Subject-Hot-Swapフォルダーは使わず、統合パックを導入する。

## 依存関係

- ComfyUIのMiniMax H3対応、互換性のあるH3 CLIP入力が必要。RefModプレビュー、画像・動画参照、Mix、I2VにはH3 video VAEが必要で、音声参照またはvoice RefModにはH3 audio VAEが必要。GGUFでDescribe/Draftを使う場合は、ComfyUIと同じPython環境のllama-cpp-python、互換GGUFモデルが必要。画像理解には対応するvision mmproj GGUFも必要。HTTPバックエンドではOpenAI互換chat-completionsサーバーを利用できる。

## 実行条件

- リポジトリをComfyUI/custom_nodes/ComfyUI-EM-H3-Reference-Panelに配置するか、ComfyUI ManagerからURLで導入し、ComfyUIを完全に再起動してブラウザーを再読み込みする。Pythonパッケージを入れる場合はComfyUIを起動するPython環境を使う。READMEにはrequirements.txtはなく、PyTorch、NumPy、Pillowなど通常のノード実行依存関係はComfyUIが提供するとある。モデル本体は同梱されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. EM H3 Reference Panelノードを追加する。2. H3モデルのCLIP出力をclip入力へ、H3 video VAEをvaeへ接続する。音声を使うモードではaudio VAEをaudio_vaeへ接続する。3. DescribeまたはDraftを使う場合はLLM (GGUF) - Loaderを追加し、llm出力をパネルのllm入力へ接続する。4. タブを選び、入力とプロンプトを設定してワークフローをキューに入れる。出力のpositiveとlatentは後段のH3サンプリングワークフローへ接続する。

## 変更履歴

- 2026-12-29: 初回登録
