---
name: "L0p4Map"
genre: "other"
url: "https://github.com/HaxL0p4/L0p4Map"
repo: "HaxL0p4/L0p4Map"
license: "GPL-3.0"
stars: 1214
language: "Python"
created: "2026-03-30"
updated: "2026-07-26"
forks: 178
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37819
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく掲載で、独立した実機検証は未実施です。READMEはLinux、Windows、macOS対応としています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2130898554625659158"]
fetched_at: "2026-12-28T04:51:43.126202+00:00"
---

# L0p4Map

## 出来ること

- READMEによると、ARPとmDNSを受動監視する継続モニタリング、ARPスキャン、機器の分類、階層型ネットワークトポロジー表示、SNMPポーリング、nmap連携、パケット解析などを備えます。READMEは新しい機器の検出通知にも対応すると説明しています。

## 目的・背景

- ネットワーク管理者やセキュリティ研究者向けのネットワーク監視・可視化ツールとして説明されています。

## 依存関係

- Python 3.11以上、nmapが必要です。パケットキャプチャにはLinuxでNpcap/libpcap、WindowsではNpcap（WinPcap API互換モード）が必要とREADMEに記載されています。

## 実行条件

- README記載の対応OSはLinux、Windows 10/11、macOS（IntelおよびApple Silicon）です。ARPスキャンとパケットキャプチャにはLinux/macOSでroot権限、Windowsで管理者権限が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Python仮想環境を作成して有効化した後、`pip install -r requirements.txt`を実行します。nmapと必要なパケットキャプチャ環境を用意し、Linux/macOSでは`sudo ./L0p4Map.sh`、Windowsでは管理者権限の端末から`python L0p4Map.py`を起動します。詳細はREADMEを参照してください。

## 変更履歴

- 2026-12-28: 初回登録
