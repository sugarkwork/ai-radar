---
name: "DeepSeek-V4.1-Flash-1214-ds4m1"
genre: "coding-agent"
url: "https://huggingface.co/ivp5/DeepSeek-V4.1-Flash-1214-ds4m1"
model: "ivp5/DeepSeek-V4.1-Flash-1214-ds4m1"
license: "mit"
downloads: 973
likes: 3
created: "2026-12-27"
updated: "2026-12-31"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138438306761253052"]
fetched_at: "2026-12-31T21:03:33+00:00"
---

# DeepSeek-V4.1-Flash-1214-ds4m1

## 出来ること

- DeepSeek V4.1 Flash 1214向けのモデルファイル一式。配布者はM1 Max・64GBメモリで動作する構成として公開し、専用エンジン ivp5/ds4-m1 のエージェント、サーバー、コマンドラインから使う手順を案内している。モデルカードによると、これらのファイルは専用エンジン向けで、他のプログラムでは読み込めない。

## 目的・背景

- 専門家重みを2.02 bits/weight、Engramテーブルを4bitで保持し、SSDから読み込む構成。配布者は速度、文脈長、品質評価を報告している。数値は配布者による測定・評価であり、独立再現を示すものではない。

## 収録ファイル

- モデルカード記載では、FIRwide専門家ファイル（136.9GB、2.02 bits/weight）、engram_iq4nl.bin（110.6GB、4bit）、DeepSeek-V4.1-Flash-1214.core（2.5GB）、dense/（4.8GB）、draft/およびDSpark core（4.8GB）、taught/（約0.1GB）、steer/、vision/（1.0GB）などを含む。サイズはモデルカード記載値。

## 実行条件

- 対応する公式READMEはM1 Max・64GBメモリ、macOS 27、空き容量270GB、Apple command line toolsを要件としている。セットアップはリポジトリをcloneして make deepseek-setup を実行する手順で、約260GBをダウンロードすると記載。モデルカードのライセンス表示はMITで、DeepSeekのクレジットを求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の手順は git clone https://github.com/ivp5/ds4-m1.git、cd ds4-m1、make deepseek-setup。セットアップ後、プロジェクトのディレクトリから ~/ds4-m1/m1max/ds4-agent --ctx 200000 でエージェントを起動できる。サーバーは ~/ds4-m1/m1max/ds4-server --port 8000 --ctx 200000。

## 変更履歴

- 2026-12-31: 初回登録
