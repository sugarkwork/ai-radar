---
name: "no-anthropic-headers"
genre: "other"
url: "https://github.com/Learnmore-smart/no-anthropic-headers"
flags: ["unverified"]
risk_notes: "設定の実環境での動作、検査結果の再現性、各プラットフォームでの実用性は独立に確認していない。READMEはMITNA-1.0でsource-availableと説明するが、リポジトリAPI上のライセンス値はunknown。 GitHub APIでライセンスを確認できていません。"
repo: "Learnmore-smart/no-anthropic-headers"
stars: 1
forks: 0
open_issues: 0
size_kb: 18
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:16:28.994772+00:00"
---

# no-anthropic-headers

## 出来ること

- READMEによると、9種類のホスティング／プロキシ環境向け設定でAnthropic系botのUser-AgentをHTTP 451で拒否し、TDM opt-out関連ヘッダーを付ける。サイトに対してUser-Agent拒否、robots.txt、tdmrep.json、応答ヘッダーを検査するNode.js CLIも掲載されている。これはREADMEの機能説明であり、実環境での動作確認結果ではない。

## 目的・背景

- READMEは、ホスティング基盤で拒否しないとアプリケーション層のミドルウェアに到達する前にクローラーを遮断できない場合があるとして、エッジ側の拒否設定と外部からの検査を目的に挙げている。User-Agentによる制御は認証ではなくシグナリング層であり、READMEはネットワーク層のIP範囲との併用を勧めている。

## 依存関係

- README記載の検査CLIはNode.jsで実行する。プラットフォーム別設定は対象環境ごとに異なり、READMEの表ではVercel、Netlify、Cloudflare Pages、Apache、Nginx、Caddy、Traefik、Fastly、CloudFrontを挙げている。

## 実行条件

- READMEのQuickstartはリポジトリをcloneし、対象プラットフォームに合う設定を配置した後、`node src/verify.js https://yoursite.example` を実行する手順。JSON出力とstrict判定の例は `node src/verify.js https://yoursite.example --json --strict`。配置方法の詳細はプラットフォーム別ファイルを参照する構成になっている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/Learnmore-smart/no-anthropic-headers` で取得する。2. READMEのPlatform configs表から環境に合う設定を選んで配置する。3. `node src/verify.js https://自サイトのホスト名` を実行する。READMEには `--json --strict` を付けた実行例もある。

## 変更履歴

- 2026-12-22: 初回登録
