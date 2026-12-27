---
name: "TINY 2.1"
genre: "other"
url: "https://github.com/WollyMonjac/Tiny-2.1"
repo: "WollyMonjac/Tiny-2.1"
stars: 640
forks: 91
open_issues: 5
size_kb: 1885
language: "Python"
created: "2026-11-15"
updated: "2026-11-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2124582102775869554"]
fetched_at: "2026-12-27T04:04:06.619401+00:00"
---

# TINY 2.1

## 出来ること

- READMEによると、DOS向けの質問応答Transformerを実行できます。学習用のfactsを追加し、質問・回答ペア生成、学習、評価、DOS用モデルファイルへのエクスポートを行う手順も掲載されています。モデルの性能や実機での動作は独立には確認していません。

## 目的・背景

- Turbo C 2.0で書かれた小型Transformerを、486DXまたはPentium搭載機のDOS環境で動かすプロジェクトです。READMEは、約3,500件の事実で学習し、学習範囲外では自信ありげに誤った内容を生成することがあると説明しています。

## 依存関係

- 学習キットにはPython 3、NumPy、PyTorchが必要とREADMEにあります。通常のCPUで学習可能との説明です。DOS版の再ビルドにはTurbo Cの`TCC -ml`コマンドを使う手順が記載されています。

## 実行条件

- README記載の条件は、プレーンなDOS、486DXまたはPentium、約540 KBの空きコンベンショナルメモリです。DOS版の起動には`TINY.EXE`と`TINY.BIN`を同じフォルダに置きます。これらの条件での実機動作は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DOSでは`dos`フォルダ内のファイルを対象機へコピーし、`TINY.EXE`と`TINY.BIN`を同じフォルダに置いて起動します。学習では`training`へ移動し、README記載の例に沿って`gen2.py`で生成例を確認、`train2.py train`で学習、`train2.py eval`で評価、`train2.py export`で`TINY.BIN`へ出力します。詳しいキー操作とfactsの形式はREADMEが案内する`dos/README.TXT`および`training/TRAINING.TXT`を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
