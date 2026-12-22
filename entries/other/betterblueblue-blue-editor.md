---
name: "Blue Editor"
genre: "other"
url: "https://github.com/betterblueblue/blue-editor"
repo: "betterblueblue/blue-editor"
license: "MIT"
stars: 307
language: "TypeScript"
created: "2026-10-11"
updated: "2026-12-22"
forks: 16
open_issues: 2
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 8622
archived: false
flags: ["unverified"]
risk_notes: "175 KB文書の読み込み時間、キー入力遅延、インストール容量の数値はリポジトリ作者側の記載で、独立した再現確認はありません。投稿が述べるv1.9.4の公開日は添付READMEから確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135025909346558351"]
fetched_at: "2026-12-22T06:06:03.897211+00:00"
---

# Blue Editor

## 出来ること

- ローカルMarkdownファイルを編集するデスクトップエディター。READMEによると、所見即所得の編集、KaTeX数式、9種類のMermaid図表、履歴スナップショット、375px幅のプレビュー、微信公众号・知乎・掘金向けコピー、PNG・DOCX・HTML・PDFへの出力に対応します。

## 目的・背景

- 作者はElectron + Vditorだった旧版からTauri 2 + Rust + ProseMirrorへ移行した理由として、インストール容量と長文書の応答性を挙げています。README記載の約111 MBから約3.4 MBへの容量変化、および175 KB文書の読み込み約5000 msから283〜435 msへの変化、単キー遅延約4 msは作者側の比較値です。測定条件の独立確認はありません。

## 依存関係

- READMEではTauri 2、Rust、ProseMirrorを使用し、WindowsではWebView2、macOSではWKWebViewを利用すると説明しています。

## 実行条件

- 配布対象はWindowsとmacOS。README記載の開発・ビルド環境はNode.js 22以降、Rustツールチェーン、Windows 10/11またはmacOS 11以降です。Windowsの簡素化された環境ではWebView2の追加が必要になる場合があるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSは `brew tap betterblueblue/tap` の後に `brew install --cask blue-editor`。Windowsは `scoop bucket add betterblueblue https://github.com/betterblueblue/scoop-bucket` の後に `scoop install betterblueblue/blue-editor`。READMEはGitHub Releasesからの手動取得手順も案内しています。

## 変更履歴

- 2026-12-22: 初回登録
