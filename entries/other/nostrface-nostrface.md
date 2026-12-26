---
name: "NostrFace"
genre: "other"
url: "https://github.com/nostrface/nostrface"
repo: "nostrface/nostrface"
license: "MIT"
stars: 66
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-26"
forks: 14
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23230
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・規模に関する記述はプロジェクト側の説明で、独立検証は未確認。投稿のモデル数・容量などの数値はREADMEの記載と異なるため採用していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2132590855018123701"]
fetched_at: "2026-12-26T13:52:33.941647+00:00"
---

# NostrFace

## 出来ること

- Nostr上でAIモデル、データセット、静的Spacesを発見・検証し、BitTorrentを中心にP2P配布するためのレイヤーを提供するとREADMEは説明している。Schnorr署名付きマニフェストやファイル単位のSHA-256検証を掲げ、TypeScript版CLIのほかRust版・Go版CLIにも言及している。

## 目的・背景

- プロジェクトは、単一のホスティング事業者に依存しないオープンウェイトモデル等の発見・配布・保全を目的として掲げている。検閲耐性やゲートキーパー不在はプロジェクトの説明であり、継続的な可用性を独立に確認したものではない。

## 依存関係

- READMEのソースビルド手順では pnpm workspace を使用する。既定のBitTorrentエンジン webtorrent は node-datachannel と utp-native の2つのN-APIネイティブアドオンを読み込むと記載されている。

## 実行条件

- READMEはmacOS、Linux、Windows向けのネイティブCLI導入方法を案内し、ソースビルドには pnpm install、pnpm -r rebuild、pnpm -r build を示している。Node.jsバンドルを選ぶ場合はNode.jsが必要とされる。

対応言語: READMEはUIの対応言語をen、fr、es、pt-BR、zh、jaと記載。（出典: https://github.com/nostrface/nostrface）
日本語対応: READMEによればUIは日本語(ja)を含む6言語に対応。CLIの入出力言語対応を示す記載ではない。（出典: https://github.com/nostrface/nostrface）

## 最短手順

- macOS/Linux/Git Bashでは `curl -fsSL https://nostrface.co/install.sh | sh` でCLIを導入し、例として `nf pull Qwen/Qwen3-8B-GGUF --seed` で取得とシードを行う。READMEにはWindows PowerShell向けの導入例もある。

## 変更履歴

- 2026-12-26: 初回登録
