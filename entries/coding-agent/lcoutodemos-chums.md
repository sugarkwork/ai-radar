---
name: "Chums"
genre: "coding-agent"
url: "https://github.com/lcoutodemos/chums"
repo: "lcoutodemos/chums"
license: "Apache-2.0"
stars: 327
language: "Swift"
created: "2026-10-13"
updated: "2026-10-13"
forks: 46
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 15804
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120367168013414429"]
fetched_at: "2026-12-01T11:47:37.715824+00:00"
---

# Chums

## 出来ること

- Apple WatchとiPhoneから、Mac上のClaude CodeまたはCodexを操作する。Watchでは音声で指示し、エージェントの状態やツール呼び出しを見たり、権限要求を承認・拒否したりできる。短い音声応答、スクリーンショット等の画像受信、複数エージェントの切り替えにも対応するとREADMEに記載。iPhoneアプリでは文字・音声入力、写真・ファイル送信、承認、エージェント設定の変更ができる。

## 目的・背景

- すでにMacで利用しているClaude CodeまたはCodexを、Apple WatchやiPhoneから使うためのアプリ。READMEでは、追加モデル・Chumsアカウント・Chumsサブスクリプションは不要と説明している。

## 依存関係

- README記載の構成では、Mac上で動くNode.jsのHub、WhisperKitによる音声認識、Kokoroによる音声応答、Claude CodeまたはCodexを利用する。通信経路にはTailscale Funnelを使う。

## 実行条件

- Apple silicon搭載MacとXcode 26、iOS 26のiPhone、watchOS 26のApple Watchが必要。Apple ID（無料アカウント可）、無料のTailscaleアカウント、Claude CodeまたはCodexも必要。ソースからアプリをビルドし、MacでHubを実行する。READMEの案内では初回セットアップは20〜30分に加え、Xcodeの準備やFunnelのDNS反映待ちに最大約30分かかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mac上でClaude CodeまたはCodexに、README記載の「Set up Chums for me: clone https://github.com/lcoutodemos/chums and follow its AGENTS.md.」を渡してセットアップを進める。サインイン、iPhoneの接続、Developer Modeの有効化など、利用者自身の操作が必要な段階で止まると説明されている。

## 変更履歴

- 2026-12-04: 初回登録
