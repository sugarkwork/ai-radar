---
name: "Qwen 9B Shader"
genre: "coding-agent"
url: "https://huggingface.co/gokaygokay/qwen-9b-shader"
model: "gokaygokay/qwen-9b-shader"
license: "mit"
flags: ["unverified"]
risk_notes: "生成手順の参照環境はPython 3.12、ネイティブBF16対応のNVIDIA GPU、96 GB RTX PRO 6000。これより小さいGPUでの実行可否・必要メモリは確認できていない。ベースモデルの重みは別途ダウンロードが必要で、そのライセンスはApache 2.0。"
downloads: 74
likes: 6
created: "2026-12-16"
updated: "2026-12-16"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/LUMOSNET/status/2133182295670440408"]
fetched_at: "2026-12-25T23:32:52Z"
---

# Qwen 9B Shader

## 出来ること

- 英語でシーンを記述し、GLSL ES 3.00のアニメーション付きWebGL2フラグメントシェーダーを生成する。出力コードを確認・編集し、ローカルのviewerで実行できる。

## 目的・背景

- Qwen3.5-9BをベースにしたV23 LoRAアダプター。モデルカードとREADMEによると、GLSLを1回の生成で出力する構成。作者は開発チェックの結果として30件中29件がコンパイル・描画されたと報告しているが、プロンプトは開発反復で使用され、見た目の評価は主観的と明記されている。

## 収録ファイル

- Hugging FaceにLoRAアダプターを掲載。作者のGitHubリポジトリには推論スクリプト、requirements.txt、viewer.html、例のシェーダー設定などがある。viewer.htmlは保存してWebGL2対応ブラウザーで開け、モデル重みやPythonなしで同梱例を表示できる。

## 実行条件

- 生成手順はPython 3.12、ネイティブBF16対応のNVIDIA GPUを使用。作者の参照環境は96 GB RTX PRO 6000。ベースモデル重みは別途取得し、モデルリポジトリのアクセスに認証が必要な場合は読み取り権限のあるアカウントでログインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEの手順は、GitHubリポジトリをcloneし、Python 3.12の仮想環境を作成してrequirements.txtをインストール後、`python generate.py --verify-only`でアダプターのSHA-256を確認し、`python generate.py "シーンの英語プロンプト" -o output.glsl`で生成する。`viewer.html`を開き、Open GLSLから生成ファイルを選んでコードを確認してからRunする。高負荷ループはGPUを停止させる可能性があるため、実行前にコードを確認するようREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
