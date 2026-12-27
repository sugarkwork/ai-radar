---
name: "PANNs: Large-Scale Pretrained Audio Neural Networks for Audio Pattern Recognition"
genre: "other"
url: "https://github.com/qiuqiangkong/audioset_tagging_cnn"
repo: "qiuqiangkong/audioset_tagging_cnn"
license: "MIT"
stars: 1806
language: "Python"
created: "2019-06-05"
updated: "2024-07-25"
forks: 318
open_issues: 62
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4052
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「笑い声・叫び声等を認識してクリップ候補を順位付けする」構成全体や、このリポジトリ単体でのクリップ抽出用途はREADMEから確認できない。README記載の音響イベント検出を知識記事として登録し、投稿者の構成説明とリポジトリで確認した機能を区別する。再現性・実用性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:11:19.108416+00:00"
---

# PANNs: Large-Scale Pretrained Audio Neural Networks for Audio Pattern Recognition

## 出来ること

- AudioSetで学習したPANNsを使い、音声録音の音響タグ推定と、フレーム単位の音響イベント検出を行う。READMEは学習済みモデルを使う推論例を掲載している。投稿文はPANNsについて笑い声、叫び声、銃声、サイレンの認識を挙げるが、このREADMEの引用範囲では個別クラスの検出性能やクリップ候補の順位付けまでは確認できない。

## 目的・背景

- リポジトリはPANNs論文のコードを公開し、AudioSet（README記載では5,000時間、527音響クラス）を使った音響パターン認識を扱う。音声タグ付け、音響イベント検出、および他の音響パターン認識タスクへの転移利用を説明している。

## 依存関係

- READMEではPython 3.7環境と、リポジトリのrequirements.txtを使った依存関係のインストールを案内している。

## 実行条件

- 学習済みモデルでの推論例はCUDAを有効にして実行する。READMEの学習例はTesla V100 32 GBでの学習を記載し、12 GB GPUでも動作すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 学習済みチェックポイントをZenodoから取得し、README例の音声ファイルを指定して `python3 pytorch/inference.py sound_event_detection --model_type=Cnn14_DecisionLevelMax --checkpoint_path=Cnn14_DecisionLevelMax_mAP=0.385.pth --audio_path=resources/R9_ZSCveAHg_7s.wav --cuda` を実行する。音声タグ付けはタスク名を `audio_tagging`、モデル種別を `Cnn14` とする別のREADME例がある。

## 変更履歴

- 2026-12-27: 初回登録
