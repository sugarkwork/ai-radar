---
name: "MAGI-2 RefMods for ComfyUI"
genre: "video-gen"
url: "https://github.com/Hearmeman24/MAGI-2-RefMods"
flags: ["unverified"]
risk_notes: "READMEは非常に実験的で、バグや保存済みファイル・ワークフローとの互換性を壊す変更があり得ると説明。Windows対応はREADMEで確認できない。コードはMITだが、READMEによるとMAGI-2とMagi2-ComfyUI-HmAIは非商用利用のみ。"
repo: "Hearmeman24/MAGI-2-RefMods"
stars: 31
forks: 2
open_issues: 0
size_kb: 33
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138035969517609046"]
fetched_at: "2026-12-31T13:03:58.912631+00:00"
---

# MAGI-2 RefMods for ComfyUI

## 出来ること

- キャラクター画像をRefModとして保存し、MAGI-2のクリップ制作時に名前で呼び出せるComfyUIノード。READMEでは最大8個のRefModを読み込み、個別にstrengthを設定できると説明している。RefModは学習済みLoRAではなく、画像を保存して使う仕組み。

## 目的・背景

- READMEによると、通常は参照画像をワークフローやクリップごとに再接続してMAGI-2に再エンコードさせる。RefModは画像をエンコード済みの状態でキャラクター単位のファイルに保存し、同じ画像と設定を再利用するためのもの。

## 依存関係

- READMEの導入手順では、先にMagi2-ComfyUI-HmAIとそのモデルをインストールする。

## 実行条件

- ComfyUIのcustom_nodesにリポジトリを配置してComfyUIを再起動する手順が記載されている。READMEは非常に実験的と明記している。対応OSの記載は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIフォルダで `git clone https://github.com/Hearmeman24/MAGI-2-RefMods custom_nodes/MAGI-2-RefMods` を実行し、ComfyUIを再起動する。`example_workflows` の作成用ワークフローでRefModを保存し、利用用ワークフローで呼び出す。

## 変更履歴

- 2026-12-31: 初回登録
