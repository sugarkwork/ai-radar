---
name: "EverWorld-Omni"
genre: "video-gen"
url: "https://github.com/everworld-games/EverWorld-Omni"
repo: "everworld-games/EverWorld-Omni"
flags: ["unverified"]
risk_notes: "READMEの性能・ベンチマーク結果は作者の報告で、独立検証は確認できていない。重みの取得にはライセンスへの同意が必要と記載されているが、そのライセンス条件の詳細はこのREADME抜粋から確認できない。"
stars: 4
forks: 0
open_issues: 0
size_kb: 76739
language: "Python"
created: "2026-12-21"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 36
commits_90d: 36
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2135861256070267161"]
fetched_at: "2026-12-24T03:43:10.056437+00:00"
---

# EverWorld-Omni

## 出来ること

- READMEによると、33Bの単一モデルでテキスト、最初のフレーム、最初と最後のフレーム、複数の参照素材を入力し、映像と音声を生成する。作者は24 fpsの映像と32 kHzステレオ音声を一度の処理で出力すると説明している。

## 目的・背景

- READMEでは、元のMiniMax-H3が複数の生成器に分けていたタスクを、一つのモデルで扱うことを目的としている。作者はMultiRef-Compassの比較結果も掲載しているが、独立に確認された結果ではない。

## 依存関係

- READMEに記載された実行環境はPython 3.10以上、PyTorch 2.5以上。テキストエンコーダー、トークナイザー、プロセッサー、2つのVAEはMiniMax-H3から読み込むと説明されている。

## 実行条件

- Diffusers形式の50-step Base重みが公開されている。重みの取得にはライセンスへの同意が必要とREADMEに記載。Turbo重みは未公開とされている。READMEはサインインして直接ロードする方法と、一度ダウンロードしてオフラインで実行する方法を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の重み取得・検証例：
```bash
hf auth login
hf download EverWorld/EverWorld-Omni-1.0 --local-dir "$OMNI_BASE"
python scripts/verify_weights.py "$OMNI_BASE"
```
`--sha256`を付けると全シャードのチェックサムを検証すると説明されている。

## 変更履歴

- 2026-12-24: 初回登録
