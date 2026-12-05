---
name: "IndexTTS"
genre: "tts-audio"
url: "https://github.com/index-tts/index-tts"
repo: "index-tts/index-tts"
license: "unknown"
stars: 25236
language: "Python"
created: "2025-02-06"
updated: "2026-09-29"
forks: 2962
open_issues: 421
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 37656
archived: false
flags: ["unverified"]
risk_notes: "READMEはIndexTTS-2.5について中国語・英語・日本語・スペイン語・アラビア語対応と説明している。音質や速度の効果は作者の説明で、独立検証していない。WindowsではDeepSpeedの導入が難しい場合があり、CUDAエラー時はCUDA Toolkit 12.8以降が必要とREADMEに記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:32:00.562713+00:00"
---

# IndexTTS

> 出典の確認日時: 2026-11-22 14:31 UTC ～ 2026-11-22 14:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 参照音声1本から声を複製するゼロショット音声合成システム。READMEによるとIndexTTS-2.5は中国語、英語、日本語、スペイン語、アラビア語に対応し、感情、話速、発音を制御できる。発音制御には中国語Pinyin、英語CMU phonemes、日本語Kanaを使用する。

## 目的・背景

- 高い制御性と効率をうたう音声合成システム。READMEはIndexTTS-2.5について、IndexTTS-2より推論が高速と説明している。これは作者の説明で、独立した実測結果ではない。

## 依存関係

- READMEは依存環境の管理にuvを必須として案内し、uv sync --all-extrasでPythonと依存パッケージを導入する手順を示す。WebUIはwebui extra、DeepSpeedは任意のextraとしている。

## 実行条件

- READMEはLinux/WindowsでCUDAエラーが出る場合にCUDA Toolkit 12.8以降を確認するよう案内している。WindowsではDeepSpeedの導入が難しい場合がある。GPU検出にはuv run tools/gpu_check.pyを利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: IndexTTS-2.5の音声合成出力は日本語に対応。発音制御ではJapanese Kanaに対応するとREADMEに記載。（出典: https://github.com/index-tts/index-tts）

## 最短手順

- README記載の基本手順: リポジトリをcloneし、uvを導入してuv sync --all-extrasを実行。Hugging FaceまたはModelScopeからIndexTeam/IndexTTS-2.5のモデルをcheckpointsに取得後、uv run webui.pyを実行する。利用可能なオプションはuv run webui.py -hで確認できる。

## 変更履歴

- 2026-12-05: 初回登録
