---
name: "Raw Claude Desktop Cache Evidence: Sift Science"
genre: "other"
url: "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
repo: "DavidBellamy/claude-sift-beacon-evidence"
license: "unknown"
stars: 240
language: "unknown"
created: "2026-12-31"
updated: "2026-12-31"
forks: 16
open_issues: 5
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述では、提示したキャッシュファイルから会話タイトルやアカウント識別子等が送信されたとされるが、記載された生ファイル自体はこの確認では読めていないため独立確認していない。記載された個別データや送信内容はREADME作者の報告として扱う。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138577630610047377"]
fetched_at: "2026-12-31T13:27:54.518626+00:00"
---

# Raw Claude Desktop Cache Evidence: Sift Science

## 出来ること

- READMEには、macOS版Claude DesktopのChromium Simple Cacheからキャッシュファイルを探し、SHA-256を照合し、文字列を抽出して通信先やレスポンス情報を確認する手順がある。

## 目的・背景

- Claude Desktopのローカルキャッシュに残る通信記録を調査するための資料。README作者は、例示したビーコンに会話タイトル等が含まれていたと報告している。

## 依存関係

- READMEの例では shasum、strings、grep、Python 3を使用。キャッシュ調査コマンドはmacOSのClaude Desktopキャッシュパスを対象にしている。

## 実行条件

- README記載の確認手順はmacOS上のClaude Desktopキャッシュを前提とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順に従い、まずSHA256SUMS.txtで対象ファイルのハッシュを照合し、次にstringsとgrepでドメイン名・HTTP応答・証明書に関する文字列を確認する。自分のキャッシュを調べる場合は、READMEのgrepコマンドで対象ファイルを探す。

## 変更履歴

- 2026-12-31: 初回登録
