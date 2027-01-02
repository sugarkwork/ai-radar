---
name: "GPT Image Clean"
genre: "coding-agent"
url: "https://github.com/criel2019/gpt-image-clean"
repo: "criel2019/gpt-image-clean"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 17440
archived: false
flags: ["unverified"]
risk_notes: "Flattenはエージェント環境で組み込み画像編集ツールが利用可能な場合に限られます。効果はREADMEと掲載例に基づく説明で、独立した実機検証はありません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130210774731608502"]
fetched_at: "2027-01-02T01:45:47.915886+00:00"
---

# GPT Image Clean

## 出来ること

- Pythonのローカルラスター処理で、エッジや局所構造に沿ったノイズ低減・平滑化と、細線の任意復元を行います。生成処理ではなく、背景除去もしません。別工程の生成的Flattenは環境の細部を単純化するために使えますが、細部の描き直しや構図・スタイルの変化が起こり得ます。

## 目的・背景

- AI生成イラストの表面ノイズを整理するためのフィルターです。Flattenを先に使う構成もありますが、READMEではFlattenの生成的変更とCleanのラスター処理を区別しています。

## 依存関係

- Python 3、numpy、numba、opencv-contrib-python（cv2.ximgprocを含む）が必要です。

## 実行条件

- ローカルフィルターは依存パッケージが利用可能なPython環境で実行します。初回実行ではNumbaのコンパイルがあります。Flattenにはエージェント環境で組み込み画像編集ツールが利用可能である必要があり、このリポジトリ自体はツールを追加しません。READMEはこのワークフローに別個のAPIキーは不要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのスキルをCodexで使う場合は `skills/gpt-image-clean` を `~/.codex/skills/gpt-image-clean` にコピーし、新しいセッションを開始します。ローカルフィルターは `python gpt_image_clean.py input.png clean.png`。パラメーター例は `python gpt_image_clean.py input.png clean.png --length 22 --range 20 --lines 1.0` です。

## 変更履歴

- 2027-01-02: 初回登録
