---
name: "MoPlan"
genre: "video-gen"
url: "https://github.com/yangruoliu/MoPlan"
flags: ["unverified"]
risk_notes: "README記載の手順と機能は確認済みですが、この環境では実行・再現性を確認していません。動きの誤りを防ぐ効果も独立検証していません。"
repo: "yangruoliu/MoPlan"
stars: 23
forks: 0
open_issues: 1
size_kb: 15159
language: "Python"
created: "2026-12-03"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2130469225504350581"]
fetched_at: "2026-12-28T22:24:35.457954+00:00"
---

# MoPlan

## 出来ること

- 最初のフレーム画像とテキストプロンプトを入力し、MoPlanのモーションプランナーで物体の動きを計画した後、Wan2.2-I2V-A14Bをベースにした生成器で動画を生成します。READMEでは、動画に加えてフレーム配列とJSONサイドカーも出力すると説明されています。

## 目的・背景

- READMEによると、生成をモーション計画と動画生成の2段階に分けます。投稿者は、プロンプトで動かさない指定をした物体まで動くようなモーションの誤りを減らす目的を述べています。この効果は投稿者の説明であり、独立検証済みではありません。

## 依存関係

- READMEの導入手順では、SAM 2とco-trackerの固定コミット版、Wan2.2、MoPlan、SAM 2.1、CoTracker3の重みを用意します。推論のみの場合は、重みの取得対象をwan、moplan、sam2に絞る手順が示されています。

## 実行条件

- READMEが示すテスト済みの導入経路はLinux x86_64、CUDA 12.4、推論用80 GB GPUです。conda lockファイル、requirements.txt、第三者依存関係のインストール、重みの取得、setup/env.shの設定と環境チェックを行います。environment.yml経由の手順は未テストとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、導入と環境設定後に次を実行します。

```bash
python generate.py --image /path/to/first_frame.png \
    --prompt "A white box and a blue and white box fall at the same time." \
    --sample-id ps030-pd --output out/two_boxes.mp4
```

出力先にはMP4動画、NPY形式のフレーム配列、JSONサイドカーが作成されます。

## 変更履歴

- 2026-12-28: 初回登録
