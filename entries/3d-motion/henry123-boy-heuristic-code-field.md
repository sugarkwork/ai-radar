---
name: "Heuristic Code Field"
genre: "3d-motion"
url: "https://github.com/henry123-boy/heuristic-code-field"
flags: ["unverified"]
risk_notes: "PSNR値や比較結果はREADMEに記載された作者側の評価で、独立した再測定は未確認。学習にはCUDAが必要と記載されているが、具体的な対応GPUや環境別の再現性はREADMEから確認できない。"
repo: "henry123-boy/heuristic-code-field"
stars: 24
forks: 0
open_issues: 0
size_kb: 22195
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138575894663082227"]
fetched_at: "2026-12-31T12:50:41.332602+00:00"
---

# Heuristic Code Field

## 出来ること

- 各world.pyが、問い合わせ点に対する表面値とRGBを返す短いNumPyプログラムとして3Dシーンを表現する。共通のBlenderレンダラーでプレビューでき、公開済みフィールドの再生はCPUで可能とREADMEに記載。新しいシーンのフィッティング、表現の比較、バイト数とPSNRの評価手順も掲載されている。

## 目的・背景

- 小さなファイルサイズ予算でシーン表現を比較し、フィールドの構成や評価結果を公開するリポジトリ。READMEにはDrums、Chair、Legoの例と、検証・テスト画像での評価方法が記載されている。

## 依存関係

- プレビュー手順はPython 3.11、requirements.txt、およびBlenderを使用する。点問い合わせはNumPyのみで実行できる手順が示されている。新しいシーンの学習にはCUDAが必要とREADMEに記載。

## 実行条件

- READMEのプレビュー手順はLinux向け。DebianまたはUbuntuの最小構成ではBlender実行に追加のシステムライブラリが必要になる場合があるとして、ライブラリの導入例を掲載。公開済みフィールドの再生にはデータセットや学習チェックポイントは不要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/henry123-boy/heuristic-code-field.git`、`cd heuristic-code-field`、`python3.11 -m venv .venv`、`. .venv/bin/activate`、`python -m pip install -r requirements.txt`、`python render.py D5`。出力先は`out/D5/13.png`。Legoの例は`python render.py 10kB`。

## 変更履歴

- 2026-12-31: 初回登録
