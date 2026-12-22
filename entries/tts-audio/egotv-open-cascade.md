---
name: "open-cascade"
genre: "tts-audio"
url: "https://github.com/egotv/open-cascade"
flags: ["unverified"]
risk_notes: "READMEの比較結果（31人の通話テスト、AI judge、応答時間、メモリ使用量）は著者による報告で、ここでは独立検証していない。既定のBreeze TTS 2音声は研究・非商用と記載されている。"
repo: "egotv/open-cascade"
stars: 162
forks: 15
open_issues: 0
size_kb: 1331
language: "Python"
created: "2026-12-01"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 67
commits_90d: 67
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135211217308586066"]
fetched_at: "2026-12-22T05:58:24.579269+00:00"
---

# open-cascade

## 出来ること

- LiveKitを使った音声対話パイプラインを構成し、音声認識、応答生成、音声合成を接続する。READMEはローカル実行と、音声・モデル・LiveKitのホスト型サービスへの切り替えを説明している。

## 目的・背景

- READMEではGPT-Liveのオープンソース代替として紹介されている。比較結果はREADME上の著者報告であり、独立した評価結果としては確認していない。

## 依存関係

- READMEに記載の構成要素はLiveKit、音声認識（Qwen3-ASR等）、応答生成モデル、音声合成（Breeze TTS 2またはFish Audio Drama 3等）。用途と実行環境によりローカルまたはホスト型サービスを選べる。

## 実行条件

- READMEによると、Apple Silicon MacやNVIDIA GPU搭載Linuxでは構成に応じてローカル実行できる。WindowsではWSL2（Ubuntu）を使う手順が示されている。小容量環境や非NVIDIA Linuxではモデルまたは音声サービスをホスト型にする構成が案内されている。必要メモリや選択されるモデル構成は機器別に異なる。

対応言語: READMEはQwen3-ASRについて52以上の言語に対応すると記載。応答生成・音声合成の対応言語は、このREADME抜粋からは特定できない。（出典: https://github.com/egotv/open-cascade）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は `git clone https://github.com/egotv/open-cascade && cd open-cascade && ./up.sh`。初回はライセンス通知への対応、依存ツールの導入、環境に応じたモデル選択とダウンロードが行われる。起動後、表示されたローカルURLを開いてプロンプトを入力し、Callを押す。

## 変更履歴

- 2026-12-22: 初回登録
