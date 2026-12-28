---
name: "astra-hand — GPT-6.3-Astraによる3D手モデル比較・CPUレンダラー"
genre: "3d-motion"
url: "https://github.com/petergpt/astra-hand"
repo: "petergpt/astra-hand"
license: "MIT"
stars: 30
language: "C++"
created: "2026-12-27"
updated: "2026-12-27"
forks: 5
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3644
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137489988455411747"]
fetched_at: "2026-12-28T19:09:31.368102+00:00"
---

# astra-hand — GPT-6.3-Astraによる3D手モデル比較・CPUレンダラー

## 出来ること

- 手の3Dモデル6版が、それぞれ同じ8種類の動作を行う比較を提供する。READMEには、手の選択・動作・フレーム番号を指定して画像を描画する例がある。

## 目的・背景

- 手の制作・改良にかける計算量や費用換算額による見た目と動きの違いを比較する実験。READMEによると、表示額は累計API相当額を10ドル単位に丸めたもので、実験自体はCodexサブスクリプションで実行された。

## 依存関係

- README記載では外部アセットとPythonパッケージは不要。

## 実行条件

- README記載ではmacOSまたはLinux、Python 3.9以降、C++20コンパイラが必要。CPUでレンダリングする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python3 hand.py render 6 snap 10 --width 1920` を実行すると、README記載では `renders/v06/03/010.png` に画像を書き出す。引数は手の版（1〜6）、動作、フレーム番号を指定する。各動作は24 fpsで4秒。

## 変更履歴

- 2026-12-28: 初回登録
