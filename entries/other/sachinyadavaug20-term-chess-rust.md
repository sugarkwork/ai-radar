---
name: "termchess"
genre: "other"
url: "https://github.com/SachinyadavAug20/term-chess-rust"
repo: "SachinyadavAug20/term-chess-rust"
license: "MIT"
stars: 0
language: "Rust"
created: "2026-11-30"
updated: "2026-12-11"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1401
archived: false
flags: ["unverified"]
risk_notes: "READMEは冒頭でv0.1.0の告知と異なるv0.1.1を案内しています。機能・対応端末・実行条件はREADMEの記載に基づき、実機での動作は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/samtagon38824/status/2131341145519382604"]
fetched_at: "2026-12-27T18:35:16.669344+00:00"
---

# termchess

## 出来ること

- READMEによると、キーボード中心のターミナル chess クライアントで、FIDEルール、ローカル2人対戦、内蔵Negamax/Alpha-Beta/Quiescenceエンジン、任意の外部UCIエンジンに対応します。16×16ピクセルアート表示のほかUnicode・ASCII表示へ切替でき、SAN直接入力とプレビュー、戦術X-Ray、Undo時のエンジン評価ヒント、Premove、設定保存、内蔵ガイドを備えると説明されています。これらはREADMEの製作者による機能説明で、独立した動作確認はありません。

## 目的・背景

- ブラウザーやネットワーク接続に頼らず、端末内でキーボード操作の chess を遊ぶことを目的とするプロジェクトです。オンライン対戦は将来の計画として記載されています。

## 依存関係

- README記載の技術構成はRust 2021、Ratatui、Crossterm、shakmatyです。外部UCIエンジンを使う場合は別途エンジンの実行ファイルを指定します。

## 実行条件

- READMEはRust 1.85以降を示しています。Cargoからの導入またはソースビルドに加え、Linux x86_64向けインストールスクリプトとリリースバイナリを案内しています。描画はKitty Graphics対応端末（Kitty、Ghostty、WezTerm、iTerm2）と、Unicode・ASCII等のフォールバックを説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargoで `cargo install termchess` を実行し、続けて `termchess` を起動します。基本操作は `Space` または `;` で移動先ラベルを開く、`e4` や `Nf3` のようなSANを直接入力する、`x` でX-Rayを切り替える、`u` でUndoする、とREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
