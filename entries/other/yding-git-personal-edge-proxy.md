---
name: "personal-edge-proxy"
genre: "other"
url: "https://github.com/yding-git/personal-edge-proxy"
repo: "yding-git/personal-edge-proxy"
license: "MIT"
stars: 1301
language: "unknown"
created: "2026-08-24"
updated: "2026-09-11"
forks: 146
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 147
archived: false
flags: ["unverified"]
risk_notes: "README上の「現機監査・実際の利用」は作者の報告で、独立した動作検証ではない。サービスの地域可用性やIP評価、アカウントの安全性は保証されず、実用性は利用環境に依存する。VPS事業者と対象サービスの規約を確認すること。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Manorgw/status/2132044857925652653"]
fetched_at: "2026-12-27T01:31:33.508649+00:00"
---

# personal-edge-proxy

## 出来ること

- Hysteria2を日常用の入口として、Xrayのルーティングで通常通信をVPS直結、指定したOpenAI・ChatGPT・Codex・Gemini等の通信をCloudflare WARP、必要に応じてClaude・Anthropicの通信を固定SOCKS5へ振り分ける構成例を提供する。REALITYやCloudflare Tunnelは入口の冗長化として説明されている。サーバー設定例、v2rayN向け例、VPS選定・WARP・固定SOCKS5の解説を含む。

## 目的・背景

- 個人の遠隔アクセス、ネットワーク技術の学習、開発テスト向けのプロキシ構成を示す。READMEは、AIサービスで地域可用性、データセンターIPの評価、出口変更、追加認証などが利用上の要因になりうるとして、AI通信の出口をVPS直結と分離する設計を提案している。特定サービスの受け入れやアカウント安全性を保証するものではない。

## 依存関係

- READMEに記載された作者の監査環境は、サーバーがUbuntu 24.04 LTS、Xray 26.3.27、WARPのwarp-svc Local Proxy（SOCKS5 127.0.0.1:40000）、任意の固定上流SOCKS5。Windowsクライアントはv2rayN 7.24.2で、Hysteria2時にsing-box 1.13.14、REALITY設定にXray core、TUN + Ruleモード。これらは作者が記載した環境であり、独立検証結果ではない。

## 実行条件

- READMEの基礎条件は1 vCPU、1 GB RAM、Ubuntu 24.04 LTSまたはDebian 12以降、公衆IPv4、TCPおよびUDP。作者は、実際の適合性は回線品質、パケット損失、混雑時間帯、UDP到達性、VPS事業者の個人プロキシ/VPN利用条件に左右されるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `docs/vps-selection.md`を参考にVPSと回線・UDPを選定する。2. 人が初回SSHログインし、SSH公開鍵を設定して鍵ログインを確認する。3. まずHysteria2を導入してクライアント接続を検証する。4. 必要ならWARP Local Proxyを設定して指定AI通信を振り分ける。5. Claude/Anthropicに固定出口が必要な場合は固定SOCKS5を追加する。6. UDPに問題がある場合にREALITYを追加し、必要ならCloudflare Tunnelも検討する。READMEは、秘密鍵や認証情報を公開リポジトリに置かないよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
