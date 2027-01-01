---
name: "R-DiT: Recursive Diffusion Transformers"
genre: "image-gen"
url: "https://github.com/cosmosjhj/R-DiT"
repo: "cosmosjhj/R-DiT"
license: "unknown"
stars: 5
language: "Python"
created: "2026-12-18"
updated: "2026-12-24"
forks: 0
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 10534
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、ライセンスは不明。READMEの結果はリポジトリ作者による報告で、独立した実測としては確認していない。1M updatesのself-guidance実験の元重みは利用できないとREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/OLDPANN/status/2138570967425446125"]
fetched_at: "2027-01-01T03:42:20.442985+00:00"
---

# R-DiT: Recursive Diffusion Transformers

## 出来ること

- 共有Transformerブロックを各denoising step内で複数回通し、隠れ状態を反復更新してから予測する画像生成手法。READMEでは、VA-VAEのadaptive scheduleが後半のdenoising stepに多くのpassを割り当てると説明されている。ImageNet 256×256の設定とtext-to-imageの比較例を掲載。

## 目的・背景

- 層数を増やす代わりに少数の共有ブロックを再利用し、推論時の反復計算を配分する方法を示す。READMEの結果表では、VA-VAE・80,000 optimizer updatesの設定で、7共有ブロックのR-DiTは186M parameters、24.5 inference TFLOPs、FID 2.55と報告されている。同じ表の28-block DiTは674M parameters、23.3 TFLOPs、FID 2.47。これらはREADMEに記載された作者側の結果。

## 依存関係

- READMEはImageNet向けにLinuxとPython 3.12を指定し、`requirements.txt`から依存関係をインストールする手順を示す。依存パッケージの個別一覧は、提供されたREADME本文では確認できない。

## 実行条件

- READMEのquick startはLinux、Python 3.12、仮想環境を前提とする。学習・評価にはImageNetを選択したautoencoderでencodeしたデータが必要と記載。text-to-imageの学習・sampling手順は`t2i` branchを参照する構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のImageNet向け導入・実行例：

```bash
git clone https://github.com/cosmosjhj/R-DiT.git
cd R-DiT
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

CONFIG=vavae L=7 R=4 DEPTH_MODE=adaptive bash launch.sh
CONFIG=vavae T=49 bash evaluate.sh
```

ImageNetのencode手順と評価依存関係はREADMEからリンクされたImageNet guideを参照する。

## 変更履歴

- 2027-01-01: 初回登録
