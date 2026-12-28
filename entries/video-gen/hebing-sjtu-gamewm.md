---
name: "GameWM"
genre: "video-gen"
url: "https://github.com/hebing-sjtu/GameWM"
repo: "hebing-sjtu/GameWM"
license: "unknown"
stars: 30
language: "Python"
created: "2026-11-19"
updated: "2026-11-20"
forks: 3
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 30967
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のリポジトリライセンスはunknown。READMEにあるApache-2.0およびMiniMax H3 Community License（地域制限あり）は各モデルの記載であり、リポジトリ内コードのライセンスは確認できない。READMEだけでは具体的な実行環境・依存関係の全容も確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125326088205488283"]
fetched_at: "2026-12-28T07:45:28.868928+00:00"
---

# GameWM

## 出来ること

- ゲームエンジンがルール・状態・カメラ・レイアウト・相互作用の粗い動きを扱い、映像モデルが世界の見た目や相互作用の細部を生成する構成。READMEでは、エンジンが計算した対象・命中フレーム・ダメージを保ったまま、攻撃の視覚表現を変える例を説明している。

## 目的・背景

- 映像モデルをゲームエンジンの代替ではなく構成要素として使う設計。エンジンがproxy videoとevent logを供給し、インタラクション単位で切り出した学習ペアを使うとREADMEに記載されている。

## 依存関係

- GameWM-VMはSolarWMを基盤とする。基盤モデルは別途ダウンロードする必要がある。READMEには依存パッケージの完全な一覧はない。

## 実行条件

- READMEに具体的なOS、ハードウェア、バージョン要件の記載はない。モデル重みはHugging Faceのbinghe-sjtu/GameWMにまとめられ、BD系モデルが公開済み。因果ARモデルとDMD studentは未公開と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サブモジュールを含めて取得する: `git clone --recurse-submodules https://github.com/hebing-sjtu/GameWM.git`。READMEには重み取得例として `hf download binghe-sjtu/GameWM --include "GameWM-Wan2.2-5B/BD-Sheet/*" --local-dir GameWM-weights` も掲載されている。推論コマンドはモデルカードおよびGameWM-VM内を参照する。

## 変更履歴

- 2026-12-28: 初回登録
