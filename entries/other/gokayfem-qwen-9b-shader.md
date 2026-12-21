---
name: "Qwen 9B Shader"
genre: "other"
url: "https://github.com/gokayfem/qwen-9b-shader"
repo: "gokayfem/qwen-9b-shader"
license: "MIT"
stars: 4
language: "HTML"
created: "2026-12-16"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2598
archived: false
flags: ["unverified"]
risk_notes: "コンパイル・描画の成功率や視覚評価はREADME記載の開発時チェックで、独立検証ではありません。視覚評価は主観的で、出力品質はサンプリング設定・バッチサイズ・ハードウェアにより変わるとREADMEに記載されています。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Machinedelusion/status/2134817879782518945"]
fetched_at: "2026-12-21T03:40:26.920395+00:00"
---

# Qwen 9B Shader

## 出来ること

- Qwen3.5-9B向けV23 LoRAアダプターで、英語の情景説明からアニメーションするWebGL2フラグメントシェーダーのGLSLを一度の生成で作成します。生成コードは確認・編集でき、付属viewerで実行できます。

## 目的・背景

- READMEによると、30件の風景プロンプトを各1回生成した開発時チェックでは29件がコンパイル・描画され、視覚評価は「近い」15件、「部分的」13件、「不一致」1件、コンパイル失敗1件でした。評価は主観的で、プロンプトは開発中の反復にも使われています。

## 依存関係

- README記載の生成環境はPython 3.12と、ネイティブBF16に対応するNVIDIA GPUです。参照環境は96GBのRTX PRO 6000。依存パッケージはリポジトリのrequirements.txtからインストールする手順ですが、個別の依存パッケージは添付READMEだけでは確認できません。

## 実行条件

- viewer.htmlはWebGL2対応ブラウザーでローカルに開け、Pythonやモデル重みなしでオフライン利用できます。モデル生成にはベースモデルとアダプターが必要です。モデルリポジトリで認証を求められる場合は、読み取り権限のあるアカウントでHugging Face認証を行うとREADMEにあります。

対応言語: READMEが入力例として明示する自然言語は英語。ほかの自然言語の対応範囲はREADMEから確認できません。（出典: https://github.com/gokayfem/qwen-9b-shader）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/gokayfem/qwen-9b-shader.git`、リポジトリへ移動し、`python3.12 -m venv .venv` と仮想環境の有効化、`python -m pip install -r requirements.txt` を実行します。続けて `python generate.py --verify-only` でアダプターファイルのSHA-256を確認し、`python generate.py "A wide view of a still lake in a deep mountain basin under northern lights, with the peaks reflected in the water." -o aurora.glsl` で生成します。viewer.htmlからOpen GLSLで出力ファイルを開き、コードを確認してからRunします。

## 変更履歴

- 2026-12-21: 初回登録
