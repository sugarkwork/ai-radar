---
name: "dots.tts"
genre: "tts-audio"
url: "https://github.com/studio-dots-ai/dots.tts"
flags: ["unverified"]
risk_notes: "性能値は作者の報告。日本語の合成対応とOS別の動作条件は添付範囲では不明。"
repo: "studio-dots-ai/dots.tts"
stars: 1461
forks: 151
open_issues: 39
size_kb: 840
language: "Python"
created: "2026-06-04"
updated: "2026-10-30"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/BangDropID/status/2134634931544551896"]
fetched_at: "2026-12-20T22:04:49.788683+00:00"
---

# dots.tts

## 出来ること

- テキストからの音声合成、参照音声を使った音声クローニング。READMEは推論・ファインチューニングコードとSGLang Omni連携を案内している。

## 目的・背景

- 作者によると、意味エンコーダー、LLM、自己回帰フローマッチング音響ヘッド、48 kHz AudioVAEを組み合わせた2Bパラメータの連続表現TTS。Seed-TTS-Evalの結果と推論遅延はREADME掲載の作者報告。

## 依存関係

- Python 3.10–3.12の新規Conda環境を推奨。ソース導入時はconstraints/recommended.txtで推奨バージョンを固定できる。学習・lint用にはfull extrasを用意。

## 実行条件

- 参照音声によるクローニングにはWAVを指定する。継続クローニングでは参照音声の正確な書き起こしも指定する。参照なしのランダム音声生成は単一話者にファインチューニングしたチェックポイントでのみ意味があるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Conda環境を作成・有効化し、pip install dots.ttsで導入する。dots.tts CLIに--model-name-or-path dots-studio/dots.tts-soar、--text、--prompt-audio、--prompt-text、--outputを指定する。参照音声と書き起こしには実ファイルに対応する値を使う。

## 変更履歴

- 2026-12-20: 初回登録
