---
name: "BrainToken"
genre: "other"
url: "https://github.com/BAAI-Brain-Inspired-Group/braintoken"
repo: "BAAI-Brain-Inspired-Group/braintoken"
license: "Apache-2.0"
stars: 29
language: "Python"
created: "2026-12-19"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 12379
archived: false
flags: ["unverified"]
risk_notes: "READMEによると体系的評価は進行中で、完全な結果はBrainMU 1.0 Technical Reportで公開予定。README内の予備評価やデモの効果は独立実測ではない。例示録音はコード・モデル重みと別のライセンスおよび帰属条件が適用される。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/happy20250912/status/2136458352704000153"]
fetched_at: "2026-12-25T17:04:43.173913+00:00"
---

# BrainToken

## 出来ること

- 人間・サル・マウスの神経活動および行動・生理記録を、時空間位置を保った離散トークンに符号化し、トークンから各モダリティの信号を復元する。README記載の対象はEEG、iEEG、MEG、fNIRS、fMRI、スパイク、カルシウム記録、行動・生理データ。

## 目的・背景

- 異なる種や記録モダリティの信号を共通のトークン表現にすることを目的とする。READMEでは、観測パッチをモダリティ別の畳み込みで埋め込み、空間・時間座標を使う24層Transformerで符号化し、8個の各4096エントリのコードブックで量子化すると説明している。復元時は24層Transformerとモダリティ別出力層を使う。

## 依存関係

- Python 3.10以上、PyTorch 2.4以上。READMEのQuickstartでは examples 追加依存関係をインストールする。

## 実行条件

- READMEのQuickstartはCPUまたはCUDAで実行可能。初回実行時に人間用モデルをダウンロードする。コードとモデル重みはApache 2.0ライセンス。例示録音には別のライセンスと帰属条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の例: `git clone https://github.com/BAAI-Brain-Inspired-Group/braintoken.git`、`cd braintoken`、`python -m pip install -e ".[examples]"`、`python examples/roundtrip.py human --output outputs/eeg.npz`。READMEによると、この例は64チャネルEEG試行を符号化してアーカイブへ保存し、読み直して波形を復元する。

## 変更履歴

- 2026-12-25: 初回登録
