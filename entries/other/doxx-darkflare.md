---
name: "DarkFlare"
genre: "other"
url: "https://github.com/doxx/darkflare"
repo: "doxx/darkflare"
license: "unknown"
stars: 1937
language: "Go"
created: "2024-11-20"
updated: "2026-02-09"
forks: 123
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 502111
archived: false
flags: ["unverified"]
risk_notes: "通信制限を回避できる範囲や秘匿性・実用性は独立確認されていない。READMEは通信の安全性がCloudflareの保護に依存するとし、独自の暗号化を推奨している。末尾のREADMEが途中で切れているため、表示範囲外の手順や条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2139114130992963618"]
fetched_at: "2027-01-02T10:16:51.311164+00:00"
---

# DarkFlare

## 出来ること

- READMEによると、クライアントがTCPデータをHTTPSリクエストに包んでCDN経由で送り、サーバー側で復元してローカルサービスへ転送する。SSHなどTCPを使う通信の中継例があり、クライアント側で転送先を指定できる。作者はCloudflare連携、SOCKS5・HTTP(S)プロキシ対応、stdin/stdoutモードなどを機能として挙げている。通信制限の回避や秘匿性の効果は作者の説明で、独立実測ではない。READMEはトンネル上の通信の安全性はCloudflareの保護に依存すると記載し、独自の暗号化を勧めている。

## 目的・背景

- TCP通信をHTTP(S)に包み、CDNを経由して中継するツール。READMEは、ファイアウォールやネットワーク制限のある環境での利用を目的として説明している。

## 依存関係

- READMEに記載された利用例では、クライアントとサーバーの実行バイナリ、CDNを使う場合はCloudflareのプロキシ設定が必要。SSH・OpenVPNなどの例ではそれぞれのサービスやクライアントを使う。

## 実行条件

- READMEはmacOS Apple Silicon・Intel、Linux x64、Windows x64向けクライアントバイナリ名を案内し、対応するサーバーバイナリにも触れている。Unix系では実行権限の付与を案内。Debian系・Red Hat系ではTLS接続に失敗する場合のCA証明書導入例がある。sshdのホスト鍵・証明書検証や、pppdのroot権限に関する設定上の注意も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHub ReleasesからOSに合うクライアント・サーバーバイナリを取得し、checksums.txtとの照合を推奨、Unix系では実行権限を付与する。クライアント例: `./darkflare-client -l 2222 -t https://cdn.miami.us.doxx.net:443 -d <my ssh server>:22`。利用者自身のサーバー設定方法はREADME末尾が欠けており、この入力資料からは確認できない。

## 変更履歴

- 2027-01-02: 初回登録
