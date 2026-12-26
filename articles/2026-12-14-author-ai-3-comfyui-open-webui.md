---
name: "ローカルAIをデスクトップのアイコン3つから使う構成例：ComfyUI・Open WebUI・音声ツール"
genre: "article"
url: "https://make-profit.net/2026/12/14/genai-lab-197-local-ai-daily-use-three-desktop-icons-comfyui-e-5-workflows-open-webui-0-14-0-ollama-14-models-gradio-audio-tools-kokoro-chatterbox-cohere-transcribe-resident-workers-vram-release-butto/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "起動時間、音声処理時間、VRAM使用量、認識結果は記事著者の環境での報告であり、独立した再現確認はない。記事記載の構成・設定が他の環境で同じように動作するかは未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132239514706104395"]
fetched_at: "2026-12-26T21:51:00.197311+00:00"
---

# ローカルAIをデスクトップのアイコン3つから使う構成例：ComfyUI・Open WebUI・音声ツール

## テーマ

- Windowsのデスクトップに3つの起動用ショートカットを置き、画像・動画生成、ローカルLLM、音声合成・文字起こしをブラウザから使う個人構成例。

## 著者の主張

- 著者は、ComfyUIの5つのワークフロー、Open WebUIからのOllamaモデル切替、Gradio画面からのKokoro・Chatterbox・Cohere Transcribe利用を紹介。音声ツールは依存ライブラリの版衝突を避けるため各モデルを別の仮想環境で常駐ワーカーとして動かし、画面からJSONで呼び出す構成としている。起動時間や処理時間、VRAM解放量は著者の環境での測定報告。

## 裏取り・注意点

- 記事本文に構成と設定の具体例があり、記事自体を手順の一次資料として採用。Open WebUIの公式ガイドはOllama接続とモデル管理の手順を案内し、ComfyUI公式ドキュメントはテンプレートを実行・編集可能なワークフロー例として説明している。これらの公式資料は記事にある個別の起動スクリプト、音声ワーカー構成、処理時間やVRAM値を確認するものではない。記事の測定値は著者報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・掲載日: https://make-profit.net/2026/12/14/genai-lab-197-local-ai-daily-use-three-desktop-icons-comfyui-e-5-workflows-open-webui-0-14-0-ollama-14-models-gradio-audio-tools-kokoro-chatterbox-cohere-transcribe-resident-workers-vram-release-butto/
Open WebUI公式Ollamaガイド: https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-ollama/
ComfyUI公式ワークフロードキュメント: https://docs.comfy.org/basic-concepts/workflow

## 変更履歴

- 2026-12-26: 初回登録
