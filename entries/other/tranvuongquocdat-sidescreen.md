---
name: "Side Screen"
genre: "other"
url: "https://github.com/tranvuongquocdat/SideScreen"
flags: ["unverified"]
risk_notes: "遅延や画質などの性能はREADME上の作者の説明であり、独立した実機検証は未確認。利用環境での動作と再現性も未確認。"
repo: "tranvuongquocdat/SideScreen"
stars: 1363
forks: 200
open_issues: 60
size_kb: 53820
language: "Swift"
created: "2025-12-14"
updated: "2026-12-11"
archived: false
license: "GPL-3.0"
commits_30d: 9
commits_90d: 34
commit_cadence: "weekly"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/bkdgiffug/status/2121284455134531864"]
fetched_at: "2026-12-11T22:21:42.995290+00:00"
---

# Side Screen

## 出来ること

- 公式READMEによると、AndroidタブレットをmacOSの仮想拡張ディスプレイとして利用でき、USB-CまたはWiFiで接続できる。タブレットのタッチ入力にも対応すると説明されている。

## 目的・背景

- READMEは、SidecarがiPad向けであることを背景に、AndroidタブレットをMacのセカンドディスプレイとして使う目的を説明している。

## 依存関係

- USB接続ではMac側にadb、Android端末にUSB-CとUSBデバッグが必要。READMEはMacでのadb導入方法としてHomebrew経由のandroid-platform-toolsを案内している。無線接続では両端末が同じWiFiネットワーク上にあり、Android端末にカメラとGoogle Play Servicesが必要。

## 実行条件

- README記載の要件は、MacがmacOS 13以降（Apple SiliconまたはIntel）、Android端末がAndroid 8.0（API 26）以降でH.265ハードウェアデコーダーを備えること。無線接続は5 GHz推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- USB: タブレットをUSB-CでMacに接続し、MacでSide Screenを起動。タブレット側でアプリのUSBタブを開いてConnectをタップする。無線: MacアプリのWirelessタブを開き、タブレット側でWirelessタブからScan QR Codeを選んでMacのQRコードを読み取る。READMEによると、ペアリング後は次回起動時に自動再接続する。

## 変更履歴

- 2026-12-11: 初回登録
