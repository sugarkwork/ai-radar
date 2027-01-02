---
name: "yaruo-aa-base"
genre: "coding-agent"
url: "https://github.com/7ucina/yaruo-aa-base"
repo: "7ucina/yaruo-aa-base"
license: "Apache-2.0"
stars: 39
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1353
archived: false
flags: ["unverified"]
risk_notes: "モデルの生成品質や掲載された学習・評価結果は独立検証していない。README末尾のライセンス記述は入力範囲に含まれておらず、コード以外の配布物の利用条件は確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:03:23.879991+00:00"
---

# yaruo-aa-base

## 出来ること

- Shift_JIS日本語AAを1文字ずつ生成する、63Mおよび195Mパラメータの言語モデル。READMEには、プロンプトや乱数seedを指定した複数サンプル生成、生成テキストのPNGレンダリング、ギャラリー生成が記載されている。

## 目的・背景

- READMEによると、文字ごとの字幅の違いでAAの横位置がずれる問題に対処するため、195MモデルはSaitamaarフォントの字幅を使って各文字の行とピクセル単位の横位置を追跡する。63Mモデルは文字ごとに1または2単位を割り当てる。

## 依存関係

- READMEのQuickstartではPython 3とrequirements.txtによる依存パッケージのインストールを案内。初回実行時にHugging Faceから語彙と選択したモデルの重みを取得する。学習時はデータセットも初回に取得・トークン化する。個別の依存パッケージ一覧は入力されたREADME範囲で確認できない。

## 実行条件

- サンプリングはCUDAが利用可能ならCUDA、そうでなければCPUにフォールバックするとREADMEに記載。初回の重み取得量は195Mが390 MB、63Mが126 MB。学習例として195MはH100 SXM5 80 GB、63MはA100 PCIe 80 GBを使用した時間・VRAM値が掲載されているが、他環境での動作条件は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`python3 -m pip install -r requirements.txt`を実行。例として `python3 sample.py --model 195m --prompt "2ch/モナー派生/クマー | クマー04（その他派生）" --n 4 --seed 8000 --max-tokens 1500 --render outputs/kuma.png` で4種類を生成する。READMEでは出力画像を `outputs/kuma_1.png` から `outputs/kuma_4.png` として案内している。

## 変更履歴

- 2027-01-02: 初回登録
