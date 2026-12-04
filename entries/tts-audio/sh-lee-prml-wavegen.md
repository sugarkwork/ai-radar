---
name: "WaveGen"
genre: "tts-audio"
url: "https://github.com/sh-lee-prml/WaveGen"
repo: "sh-lee-prml/WaveGen"
license: "unknown"
stars: 86
language: "Python"
created: "2026-10-07"
updated: "2026-11-12"
forks: 4
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 1296
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。READMEの確認できた範囲にもライセンス条件の記載がないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Machinedelusion/status/2120640964641608146"]
fetched_at: "2026-12-04T08:31:15.657343+00:00"
---

# WaveGen

## 出来ること

- テキストから音声を生成するTTSモデル。READMEは、WaveGenを波形生成まで一貫して行うモデルとして紹介し、WaveGen V-Specを推奨モデル、WaveGen-Flashを4ステップ推論モデルとして案内している。公開チェックポイントはSafetensors形式。README掲載のSeed-TTS評価値はEmiliaデータセットで学習したモデル間の比較結果であり、独立した実機検証ではない。

## 目的・背景

- WaveGenは、内部でスペクトルの軌跡を学習しながら波形を生成するエンドツーエンドTTSモデルとして公開されている。READMEはNeurIPS 2026採択と記載している。

## 依存関係

- Python環境ではPyTorchとtorchaudioを環境に合わせて導入し、音声前処理にFFmpegが必要。評価用依存関係は任意。チェックポイント、設定YAML、語彙ファイルはHugging Faceから取得する手順が示されている。

## 実行条件

- README記載のPython実行環境はPython 3.10以上。推奨のWaveGen V-Specは1400k EMAチェックポイントを使用し、参照音声・参照テキスト・生成テキストを指定してCLIから推論する例がある。Windows向けの別アプリWaveGen StudioはC++とONNX Runtime CUDAを使い、Python不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Python 3.10以上の環境でPyTorch・torchaudioとFFmpegを用意して `pip install -e .` を実行する。Hugging FaceからWaveGen V-Specのチェックポイント、YAML、語彙ファイルを取得して `ckpts/WaveGen_VSpec/` に置き、READMEの `wavegen_infer-cli` 例にならって `--ref_audio`、`--ref_text`、`--gen_text` を指定する。

## 変更履歴

- 2026-12-04: 初回登録
