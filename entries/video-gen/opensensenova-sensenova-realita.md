---
name: "SenseNova-Realita"
genre: "video-gen"
url: "https://github.com/OpenSenseNova/SenseNova-Realita"
repo: "OpenSenseNova/SenseNova-Realita"
license: "Apache-2.0"
stars: 429
language: "Python"
created: "2026-12-02"
updated: "2026-12-11"
forks: 40
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 50074
archived: false
flags: ["unverified"]
risk_notes: "0.71秒ごとの切替や最長24時間の連続生成、リアルタイム性能はREADMEの説明・デモに基づく。独立した再現確認は未実施。リアルタイム性能の記載はRTX 5090複数GPUを用いたオフラインベンチマーク条件に限られる。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Machinedelusion/status/2132924403377938692"]
fetched_at: "2026-12-16T16:46:34.012237+00:00"
---

# SenseNova-Realita

## 出来ること

- 公式READMEでは、参照画像とグローバルプロンプトでキャラクター・場面を設定し、音声またはテキストを用いて音声と映像を連続チャンクで生成するデジタルヒューマンモデルとして説明されている。区間ごとのモーションプロンプトは17フレーム（24 fpsで約0.71秒）ごとに更新できるとされる。作者は、キャラクターを開始時に設定して最長24時間の連続生成が可能と説明している。これらの機能・時間はREADMEの説明とデモに基づき、独立実測ではない。

## 目的・背景

- 対話型アバターや長時間のキャラクター演技向けに、音声と映像をチャンク単位で同時生成するモデルとして公開されている。READMEはMiniMax-H3を基盤とし、グローバルプロンプトで人物・場面を維持しながら区間ごとのモーションプロンプトで動きを指定すると説明する。

## 依存関係

- READMEに記載された実行環境はPython 3.11.13、CUDA Toolkit 12.6、PyTorch 2.13.0。FlashAttention-3は既定で導入され、uvで環境を構築する。

## 実行条件

- README記載の要件はLinux、Python 3.11.13、CUDA Toolkit 12.6、PyTorch 2.13.0。READMEではCUDA_HOMEとPATH、LD_LIBRARY_PATHを設定し、uvでPythonを導入してuv syncを実行する手順を案内している。単体GPUでの実行条件は、README抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: リポジトリをcloneしてディレクトリへ移動し、CUDA 12.6の実際のインストール先をCUDA_HOMEに設定、PATHとLD_LIBRARY_PATHを更新する。uv 0.8.12以上を用意し、uv python install 3.11.13、uv syncを実行してからsource .venv/bin/activateで仮想環境を有効化する。READMEには依存APIの確認コマンドもある。

## 変更履歴

- 2026-12-16: 初回登録
