---
name: "Hy4.1-flash Engram tables: BF16 to FP8 変換スクリプト"
genre: "other"
url: "https://github.com/imraf/Hy4.1-Engrams-Quantization"
repo: "imraf/Hy4.1-Engrams-Quantization"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6
archived: false
flags: ["unverified"]
risk_notes: "vLLMで正しく回答するとの記述はREADME作者の報告であり、独立検証ではない。元のBF16テーブルとの出力品質比較は未計測。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136403588406493522"]
fetched_at: "2026-12-25T20:33:50.844099+00:00"
---

# Hy4.1-flash Engram tables: BF16 to FP8 変換スクリプト

## 出来ること

- Hy4.1-flash-INT4の4つのEngram埋め込みテーブルをBF16からFP8（float8_e4m3fn）に変換する。READMEでは、テーブル容量が118 GiBから60 GiBになるとしている。

## 目的・背景

- READMEによると、変換後のテーブルはvLLMがpinned host memoryに保持する場合、128 GBのホストRAMに収まるサイズになる。

## 依存関係

- README記載のインストール対象はtorchとsafetensors。uvを使って仮想環境を作成し、パッケージを導入する。

## 実行条件

- CUDA GPU 1基（VRAM約4 GiB）と空きRAM約46 GiBが必要。READMEでは全体の実行時間を約5分としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv venv && uv pip install torch safetensors` を実行し、続けて `uv run python quantize_engram_fp8.py SOURCE_DIR OUTPUT_DIR` を実行する。SOURCE_DIRは読み取り専用で、OUTPUT_DIRは事前に存在していてはならない。出力先には書き換えた4つのshard、`engram_fp8_embedding`をtrueにした`config.json`、SOURCE_DIR内のその他のファイルへの絶対シンボリックリンクが作成される。

## 変更履歴

- 2026-12-25: 初回登録
