---
name: "Lattice"
genre: "coding-agent"
url: "https://github.com/lattice-writer/lattice"
repo: "lattice-writer/lattice"
license: "Apache-2.0"
stars: 549
language: "Rust"
created: "2026-07-16"
updated: "2026-11-22"
forks: 50
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 203440
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOS 14以降を案内。Linuxは実験的対応で、Windowsの対応条件は添付READMEが途中で切れており確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119581488253464828"]
fetched_at: "2026-11-22T15:52:16.284000+00:00"
---

# Lattice

> 出典の確認日時: 2026-11-22 15:51 UTC ～ 2026-11-22 15:52 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- LaTeX原稿とPDFの並列表示、入力補完・診断、SyncTeX、TeX Liveによるビルド、原稿のビジュアル編集、テンプレート、arXiv向けZIP出力を備えるとREADMEに記載。選択範囲の校正・推敲、注釈からの改稿提案、文献管理や引用チェック、Overleafとの双方向同期、Markdown・ホワイトボード・HTML・表計算・スライドの編集にも対応すると説明されている。エージェントの変更は差分で確認・取り消しできるとREADMEに記載。

## 目的・背景

- 論文の原稿・PDF・参考文献・共著者コメント・エージェントを一つの作業環境にまとめることを目的とする。プロジェクトは通常のディスク上のフォルダーとして保持し、オフライン利用や他のエディター、Gitで扱えるとREADMEは説明している。

## 依存関係

- ビルドには利用者自身のMacTeXまたはTeX Liveを使う。TeXがない場合はBasicTeXのインストールを案内する。AgentはClaude Code、Codex、Cursor、OpenCode、DroidなどのエージェントCLI、または設定したOpenAI・Anthropic互換APIを利用する。Linux版のAgentにはbubblewrap、FUSE（fuse3）、bubblewrapを起動できる環境、Linux 6.12以降が必要とREADMEに記載。

## 実行条件

- macOS 14以降、Apple siliconまたはIntelのMacに対応するとREADMEに記載。Linuxは実験的で、Ubuntu 22.04以降やFedora 45など向けのx86_64 AppImageを案内している。Windowsの対応条件は添付READMEの範囲から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの最新リリースから.dmgを取得してApplicationsへ移す。Intel Macではファイル名が_x64.dmgで終わるものを選ぶ。Homebrewでは `brew install --cask lattice` とする方法も記載。起動後、フォルダーを開くかテンプレートから開始する。TeXが未導入ならBasicTeXを導入する案内に従う。

## 変更履歴

- 2026-12-05: 初回登録
