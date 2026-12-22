---
name: "ID-V2V"
genre: "video-gen"
url: "https://github.com/Eyeline-Labs/ID-V2V"
repo: "Eyeline-Labs/ID-V2V"
license: "Apache-2.0"
stars: 349
language: "Python"
created: "2026-07-14"
updated: "2026-09-15"
forks: 36
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 201554
archived: false
flags: ["unverified"]
risk_notes: "READMEはID-V2Vをresearch exploration、demonstration and inspiration purposes onlyと説明している。記載された環境・手順での実用性および再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tetumemo/status/2134265016178364856"]
fetched_at: "2026-12-21T21:15:09.308215+00:00"
---

# ID-V2V

## 出来ること

- 公式READMEによると、入力動画、スタイル付き先頭フレーム、任意の追加キーフレーム、テキストプロンプトを使って、シーン・照明・スタイルをキーフレームに沿わせた動画を生成する。READMEは人物の同一性や表情、視線、身体の動きを保つことを目的・機能として説明しているが、これはREADMEの記述であり、独立実測ではない。生成は720p。

## 目的・背景

- 「撮影後にスタイルを変更する」映像制作の研究探索として公開され、READMEではデモと着想のための用途に限定している。

## 依存関係

- README記載: Python 3.10、torch 2.6+cu118、transformers 5.9、xfuser、flash-attn 2.7。前処理にSAM3とffmpegを使用し、既定モデル用チェックポイントとしてID-V2V、SAM3、Wan2.1のT5・VAE・tokenizer・CLIPを取得する。SAM3はHugging Faceで認証が必要。

## 実行条件

- READMEでは8×A100-80GBでテストしたと記載。単一GPUではCPU offloadを使う実行方法も記載されているが、実行時間や必要メモリの独立確認はない。

対応言語: テキストプロンプトを入力する仕様は記載されているが、対応する自然言語の一覧や制限はREADME抜粋で確認できない。（出典: https://github.com/Eyeline-Labs/ID-V2V）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/Eyeline-Labs/ID-V2V && cd ID-V2V`、`uv sync && source .venv/bin/activate`。Hugging FaceでSAM3のread権限を持つトークンを用いて`hf auth login`し、`bash scripts/download_checkpoints.sh`を実行する。サンプルディレクトリに`source.mp4`、`stylized_first_frame.png`、`prompt.txt`を置き、必要なら`keyframes/<N>.png`を追加。まず`SAMPLE_DIR=... SAM_PROMPT=person bash scripts/preprocess.sh`で前処理し、続けて`SAMPLE_DIR=... bash scripts/infer.sh`で生成する。README記載のチェックポイント取得量は約96 GB。

## 変更履歴

- 2026-12-22: 初回登録
