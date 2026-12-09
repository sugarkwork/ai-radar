---
name: "Qwen4 Strata Studio"
genre: "model-serving"
url: "https://github.com/A-z-i-z-z/qwen4-strata-studio"
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値・動作・再現性は独立に確認していません。特に262K全体を埋めた状態でのデコード性能は未計測とREADMEに記載されています。"
repo: "A-z-i-z-z/qwen4-strata-studio"
stars: 5
forks: 0
open_issues: 0
size_kb: 1580
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:35:42.612562+00:00"
---

# Qwen4 Strata Studio

## 出来ること

- READMEは、RTX 4060 8 GB VRAM・32 GB RAM環境でQwen4-35B-A3BをStrata経由で実行する構成を説明しています。GSQ-RCO IQ3_XXSの専門家プールをシステムRAMに置き、Q8_0 EngramをNVMeから読み込み、MTP-Q4とCPUビジョン処理を組み合わせる構成です。作者は短いプロンプトで262Kコンテキストを割り当てた際の速度などを報告しています。

## 目的・背景

- READMEは、8 GB VRAM環境で大規模MoEモデルと長いコンテキストを動かすためのローカル作業環境として説明しています。ベンチマーク値はREADMEの作者による報告です。

## 依存関係

- READMEに記載された計測環境はWindows 11、NVIDIA RTX 4060 8 GB（CUDA 13.3、sm_89）、AMD Ryzen 5 5600X、32 GB DDR4 RAM、NVMe SSD、Strata PR #8211です。ビジョン処理にはstrata-vision.exeを使用したと記載されています。WebUIはNode.js製で外部npm依存なしと説明されています。

## 実行条件

- READMEの計測条件は、Windows 11、RTX 4060 8 GB VRAM、32 GB RAM、NVMe SSDです。262Kコンテキストのデコード速度として示す値は、コンテキスト窓を割り当てた状態で42〜49トークンの短いプロンプトと240トークンの生成を用いた計測です。READMEは、100K〜262Kのアクティブトークンまで埋めた状態のデコードは未計測としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの確認範囲にはQuick Startの見出しがありますが、具体的な導入・実行手順本文は含まれていません。README中で構成として明記されている設定例には、262Kプロファイルのk8v4 KVキャッシュと`--kv-resident 20480`、MTP-Q4の`--mtp-q4 all --spec 3`があります。

## 変更履歴

- 2026-12-09: 初回登録
