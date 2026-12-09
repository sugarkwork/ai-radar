---
name: "Qwen4-35B-A3B 在 Mac 上的推理配方与实测"
genre: "model-serving"
url: "https://github.com/Anionex/qwen4-mac-recipes"
repo: "Anionex/qwen4-mac-recipes"
license: "Apache-2.0"
stars: 46
language: "Metal"
created: "2026-12-04"
updated: "2026-12-07"
forks: 6
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 7146
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値や機能はリポジトリ作者の報告で、独立した実機検証は未確認。利用者の環境での実用性・再現性も未確認。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:38:16.595779+00:00"
---

# Qwen4-35B-A3B 在 Mac 上的推理配方与实测

## 出来ること

- READMEによると、AppleシリコンMacでQwen4-35B-A3Bを実行し、テキストと画像を扱うローカルAPIを構成できます。既定構成はIncoAI Splash 1.7.7とINT8 KVです。性能値や対応機能はREADMEに記載された作者の報告です。

## 目的・背景

- AppleシリコンMacでのQwen4-35B-A3B推論向けに、重みの取得、エンジン構築、ローカルAPI起動の手順と、作者による測定結果をまとめたリポジトリです。

## 依存関係

- README記載の手順ではPython 3.11または3.12、macOS 26.4以降、Apple C++ツールチェーン、Metal Toolchainを使用します。

## 実行条件

- READMEではAppleシリコンMacを対象とし、主重みは約34.2 GiB、分割数は11と説明しています。必要なストレージやメモリ量は選択する構成により異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートでPython仮想環境を作成し、`python -m pip install -r requirements-mac.txt`を実行します。README記載のModelScopeまたはHugging Faceのコマンドで主重みとDFlash2草稿を取得し、`python build_splash.py`でSplashを構築します。その後、READMEの「启动本地 API」にある起動手順に従います。

## 変更履歴

- 2026-12-09: 初回登録
