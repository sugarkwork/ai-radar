---
name: "ProxyPin WLOC 响应重写脚本"
genre: "other"
url: "https://github.com/FFF686868/proxypin-wloc-spoofer"
repo: "FFF686868/proxypin-wloc-spoofer"
license: "MIT"
stars: 549
language: "JavaScript"
created: "2026-06-20"
updated: "2026-07-14"
forks: 89
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2004
archived: false
flags: ["unverified"]
risk_notes: "投稿は勤怠等での利用を述べるが、READMEはサービスの欺瞞や本番環境での位置偽装を禁止している。スクリプトの実用性・再現性は独立に確認していない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ruyi3699/status/2121000584778232177"]
fetched_at: "2026-12-08T16:40:22.762028+00:00"
---

# ProxyPin WLOC 响应重写脚本

## 出来ること

- READMEによると、ProxyPinでAppleのWLOC応答を捕捉し、元のバイナリ応答内の経緯度フィールドを書き換えるJavaScriptスクリプト。gzip応答に対応し、デバッグ情報をレスポンスヘッダーに出力する。GPSハードウェアの読み取り値を直接変更するものではなく、GPS信号が強い場合はiOSが実際のGPSを優先する可能性がある。

## 目的・背景

- READMEは、許可を得たiOS端末のテスト、QAでの位置シナリオ再現、ローカルプロキシ環境でのセキュリティ研究を用途として挙げる。AppleのCVE、リモート脆弱性、iOS権限回避ではないと説明し、サービスの欺瞞や本番環境での位置偽装、無許可の端末・ネットワークでの使用を禁止している。

## 依存関係

- READMEに記載された前提は、スクリプト機能を備えたProxyPin、iOSテスト端末、端末へのProxyPin CA証明書のインストールと信頼設定、ProxyPinのHTTPSキャプチャ有効化。独立アプリ、プロキシサーバー、iOS構成プロファイルではない。

## 実行条件

- READMEでは、ProxyPinのローカルスクリプトとして使用するよう案内し、リモートURLスクリプトは推奨していない。対象は `gs-loc-cn.apple.com/clls/wloc` と `gs-loc.apple.com/clls/wloc`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：ProxyPinのスクリプト管理画面で `proxypin-scripts.json` をインポートし、スクリプトが有効でHTTPSキャプチャが有効になっていること、テスト端末がProxyPin CAを信頼していることを確認する。プロキシ経由で端末から `https://www.baidu.com/` を開き、Leafletマップで場所を選んで `Save` を押した後、iOSのシステム位置取得を発生させる。手動設定では `proxypin_wloc_compat_v2.js` の全内容をローカルスクリプトに貼り、README記載のURLにマッチさせる。

## 変更履歴

- 2026-12-08: 初回登録
