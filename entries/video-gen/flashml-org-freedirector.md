---
name: "FreeDirector"
genre: "video-gen"
url: "https://github.com/FlashML-org/FreeDirector"
repo: "FlashML-org/FreeDirector"
license: "Apache-2.0"
stars: 79
language: "Python"
created: "2027-01-01"
updated: "2027-01-02"
forks: 4
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 3666
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく。実機での動作、編集品質、必要資源の実用性は独立確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Chenfeng_X/status/2139034072332533941"]
fetched_at: "2027-01-02T07:00:08.434353+00:00"
---

# FreeDirector

## 出来ること

- FreeVideo上のプラグイン、またはLinux向けスタンドアロン環境で動画を編集するシステム。対象領域の削除、移動、反転、複製、置換、スタイル変更を行う機能がREADMEに記載されている。

## 目的・背景

- FreeVideoとlatent trajectory controlを基盤に、動画内の対象を編集し、編集箇所以外やカメラの動きを保つことを目指すとREADMEは説明している。編集結果の維持や検証能力はREADME上の説明であり、独立実測ではない。

## 依存関係

- FreeVideoプラグイン利用にはFreeVideo 0.9.2以降が必要。スタンドアロン利用ではREADMEに記載されたPython、CUDAまたはROCm環境とモデル重みが必要。

## 実行条件

- プラグインはWindowsまたはLinux。スタンドアロンはLinux x86-64、Python 3.12、CUDA 13.0（ドライバー580以上）またはAMD ROCm 7.2、モデル重み用に約150 GBの空き容量が必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- FreeVideo利用: FreeVideo 0.9.2以降を導入し、Pluginsから `https://github.com/FlashML-org/FreeDirector` をインストール。CanvasのWorkflowsで「Edit video」を選び、動画と変更内容を指定してGenerateを実行する。スタンドアロン利用: リポジトリをcloneし、README記載の `uv sync --python 3.12 --extra cuda`、仮想環境の有効化、`freedirector setup`、`freedirector doctor` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
