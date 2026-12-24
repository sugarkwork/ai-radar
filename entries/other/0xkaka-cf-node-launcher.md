---
name: "cf-node-launcher"
genre: "other"
url: "https://github.com/0xkaka/cf-node-launcher"
repo: "0xkaka/cf-node-launcher"
license: "MIT"
stars: 91
language: "Python"
created: "2026-12-20"
updated: "2026-12-24"
forks: 22
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 392
archived: false
flags: ["unverified"]
risk_notes: "作者はCloudflareの専用アカウント利用を強く推奨している。READMEによると、公開ProxyIPは共有で随時入れ替わり、Cloudflare経由のサイトにのみ適用される。実機での動作や作者の性能・検出精度に関する主張は独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Chenfacai0/status/2135967958375559417"]
fetched_at: "2026-12-24T13:59:51.723608+00:00"
---

# cf-node-launcher

## 出来ること

- READMEでは、Cloudflare Pages EdgeTunnelのデプロイ、公開ProxyIPの取得と検証、Cloudflare優先入口のTCP・TLS測定、Clash・sing-box・小火箭など向けの設定出力を案内している。SOCKS5またはHTTP CONNECTの出站プロキシ設定と、Workers KVを使った再デプロイ不要の設定更新も説明されている。これらはREADMEに記載された機能であり、独立した動作検証の結果ではない。

## 目的・背景

- READMEはCloudflare Pages EdgeTunnelの一括デプロイとProxyIPの探索・検証を目的として掲げる。公開ProxyIPは共有の中継出口で、随時入れ替わり、Cloudflare経由のサイトにのみ適用されると説明している。

## 依存関係

- READMEによると、ローカル実行に必要なのはPython 3.9以上の標準ライブラリで、Node、Docker、pipによる追加インストールは不要。

## 実行条件

- READMEはmacOS・Linuxでstart.sh、Windowsでstart.batを使う方法を案内している。CLIでCloudflareへデプロイする例ではAPIトークンを環境変数に設定する。作者は専用のCloudflare無料アカウントの利用を推奨し、重要なサイトや資産を持つ主アカウントでの利用を避けるよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例では、まず `python3 cli.py hunt --region HK --only-residential` でProxyIPを探索し、次にCloudflare APIトークンを環境変数 `CF_API_TOKEN` に設定して `python3 cli.py deploy --auto-proxyip --region HK` を実行する。以後のProxyIP変更例は `python3 cli.py hot-update --project cfnode-xxxx --proxy-ip "<IP:ポート>"`。これらはREADME記載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-24: 初回登録
