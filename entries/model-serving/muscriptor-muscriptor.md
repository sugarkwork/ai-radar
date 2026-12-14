---
name: "MuScriptor"
genre: "model-serving"
url: "https://github.com/muscriptor/muscriptor"
repo: "muscriptor/muscriptor"
license: "MIT"
stars: 2231
language: "Python"
created: "2026-07-02"
updated: "2026-11-29"
forks: 256
open_issues: 54
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 9
size_kb: 7106
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・精度に関する説明はプロジェクト側の記述。実用上の性能や再現性は独立に確認していない。モデル重みの利用にはCC BY-NC 4.0の条件が適用される。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/darwin_univ/status/2131694354456813628"]
fetched_at: "2026-12-14T02:41:25.753466+00:00"
---

# MuScriptor

## 出来ること

- 公式READMEによると、録音からMIDIおよび楽譜を生成する複数楽器対応の音楽採譜モデル。CLIではMIDIまたはMuseScore 4以降を別途導入してMusicXMLやPDFの楽譜を出力できる。READMEは「最も正確なオープンソース採譜モデル」と述べているが、これはプロジェクト側の主張。

## 目的・背景

- KyutaiとMireloが開発した音楽採譜モデル。公式READMEは、ホスト版の利用と、このリポジトリを使ったセルフホストを案内している。

## 依存関係

- ローカル利用はuvxで実行可能。WindowsでGPUを使う場合は`--torch-backend=cu128`、Intel Macでは`--python 3.12`の指定がREADMEに記載されている。楽譜出力にはMuseScore 4以降が別途必要。モデル重みは初回利用時に自動ダウンロードされる。

## 実行条件

- ローカル利用前にHugging Faceで対象モデルのCC BY-NC 4.0ライセンスを受諾し、`uvx hf auth login`またはHF_TOKENで認証する。README記載の起動例はLinux・Apple Siliconでは`uvx muscriptor serve`、WindowsのGPU利用では`uvx --torch-backend=cu128 muscriptor serve`、Intel Macでは`uvx --python 3.12 muscriptor serve`。Python/pip/uvでインストールする場合はPython 3.10〜3.12との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hugging Faceのsmall、medium、largeいずれかのモデルページでライセンスを受諾し、ローカル環境を認証する。2. ローカルUIは`uvx muscriptor serve`で起動する（Windows GPUやIntel Macでは上記の追加フラグを付ける）。3. CLIで採譜する場合は`uvx muscriptor transcribe path/to/audio_file.wav`を実行する。テンポ等を指定する例として、`muscriptor transcribe audio.wav --bpm 96 --beats-per-bar 3 --first-downbeat 1.2 --quantize --grid 4 --fill-gaps 0.25 --trim-leading-bars`がREADMEにある。楽譜出力は`muscriptor transcribe audio.wav --format sheets --output score/`。

## 変更履歴

- 2026-12-14: 初回登録
