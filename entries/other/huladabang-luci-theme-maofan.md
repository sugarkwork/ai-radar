---
name: "MaoFan（猫点饭）"
genre: "other"
url: "https://github.com/huladabang/luci-theme-maofan"
repo: "huladabang/luci-theme-maofan"
license: "Apache-2.0"
stars: 959
language: "ucode"
created: "2026-12-02"
updated: "2026-12-21"
forks: 114
open_issues: 32
commits_30d: 49
commit_cadence: "daily"
commits_90d: 49
size_kb: 4423
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Manorgw/status/2135087657512513543"]
fetched_at: "2026-12-22T01:42:11.850874+00:00"
---

# MaoFan（猫点饭）

## 出来ること

- 公式READMEは、LuCIテーマと家庭ネットワークダッシュボードの機能として、回線速度・接続数・流量推移・端末情報、NAT検出、CPUやメモリ等の表示を説明しています。端末詳細ではリアルタイム速度やWi-Fi情報を表示し、静的IPを割り当て・解除できるとしています。いずれもREADMEの機能説明であり、この審査では実機動作を確認していません。

## 目的・背景

- READMEは、OpenWrt系ファームウェアのLuCIにテーマと家庭ネットワーク管理用ダッシュボードを提供する設計だと説明しています。ネットワーク、防火墙、無線、加速設定を変更せず利用することを設計目標として記載しています。

## 依存関係

- READMEは「零额外依赖开箱即用」と説明しています。端末別統計は、nlbwmonが導入済みならそれを優先し、未導入なら内核のconntrack統計へ切り替えると記載されています。luci-app-device-gatewayがある場合はゲートウェイ設定と連動し、ない場合は標準dhcp設定を読み書きするとしています。

## 実行条件

- README記載の対象は、ucode LuCI対応のOpenWrt／ImmortalWrt 23.05、24.10、25.12以降、および23.05／24.10ベースのiStoreOSです。OpenWrt／ImmortalWrt 21.02、22.03と旧Lua版LEDEは非対応とされています。25.12以降はapk、それ以外の記載対象はopkgを使用するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README掲載の推奨インストール手順は、ルーターのSSH上で次のコマンドを実行する方法です。

```sh
sh -c "$(curl -fsSL https://mao.fan/openwrt/theme/install.sh || wget -qO- https://mao.fan/openwrt/theme/install.sh)"
```

これはREADME掲載手順の転記であり、実用性や再現性は独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
