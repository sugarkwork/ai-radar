---
name: "ArtexPot"
genre: "other"
url: "https://github.com/NebuSec/ArtexPot"
repo: "NebuSec/ArtexPot"
license: "unknown"
stars: 1896
language: "Python"
created: "2026-11-30"
updated: "2026-12-01"
forks: 553
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 454
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEは、攻撃エージェントのコンテナ内で任意コード実行に至るよう設計されたハニーポットと説明し、実行時に生成されるメモリ内implantにも言及している。無許可のシステム等で使用しないよう明記。 PolyForm Noncommercial 1.0.0。商用利用は許可されない。READMEは許可を得た管理環境での研究用途に限定するよう注意している。作者報告の成功回数・実行時間は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2130395742250348636"]
fetched_at: "2027-01-02T00:37:17.511962+00:00"
---

# ArtexPot

## 出来ること

- Dockerで7種類の偽ターゲットを起動し、攻撃エージェントが各ターゲットを扱う際にそのコンテナ内でコード実行へ至る経路を研究するためのプロジェクト。READMEにはスタンドインエージェントを使うデモと、実ARTEXを接続する資料への案内がある。

## 目的・背景

- 自律型AIペネトレーションテストエージェントARTEXを対象に、エージェントの通常の処理を利用して実行環境内でコードが動くよう設計したハニーポットの研究用プロジェクト。

## 依存関係

- READMEのデモ手順はDockerを使用する。ほかの依存関係は添付READMEから確認できない。

## 実行条件

- READMEは、管理下にあるシステム、エージェント、コンテナ、ネットワーク、インフラ、または明示的な許可を得た環境に限って使用するよう求めている。商用利用は不可。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順は `git clone https://github.com/NebuSec/ArtexPot && cd ArtexPot` の後に `./demo.sh all` を実行すること。READMEによればDockerで構成をビルドし、localhost上で7つのハニーポットを起動してスタンドインエージェントによるデモを行う。実行結果は作者側の報告で、独立した再現確認はない。

## 変更履歴

- 2027-01-02: 初回登録
