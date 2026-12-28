---
name: "evoeditor"
genre: "other"
url: "https://github.com/hiromimie/evoeditor"
repo: "hiromimie/evoeditor"
license: "Apache-2.0"
stars: 3
language: "Rust"
created: "2026-12-13"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9214
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はLSPなしで定義ジャンプ・参照検索が使えるとするが、READMEではこれらはLSP機能で、PCにインストールされた言語サーバーを使用すると説明している。 投稿は定義ジャンプと参照検索がLSPなしで使えると述べるが、READMEではこれらはLanguage servers (LSP)機能として記載され、PCにインストールされた言語サーバーを使用するとある。READMEが説明する対応言語数は12ではなく、構文ハイライト対象には複数の言語が列挙されている。投稿にあるISO-2022-JP等の個別機能はREADMEで確認できるが、投稿記載の最新バージョンv0.6.22、Apple Silicon以外の対応条件、Windows conhostの警告は添付READMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137197425056264358"]
fetched_at: "2026-12-28T02:40:37.000600+00:00"
---

# evoeditor

## 出来ること

- 公式READMEによると、日本語IME入力や幅広文字・結合文字の表示、UTF-8、UTF-16、Shift_JIS、EUC-JP、ISO-2022-JPなどの検出と編集に対応する。変更せず保存した場合は元と同じバイト列に戻り、書き戻せない文字を含むファイルは読み取り専用で開く。サイドバイサイドおよびインラインの差分表示、差分画面での直接編集、プロジェクト検索・置換、Git操作、ファイルごとのローカル履歴もREADMEに記載されている。定義ジャンプ、参照検索などのLSP機能はPCにインストールされた言語サーバーを使用する。

## 目的・背景

- READMEは「高品質な日本語編集」を重視するRust製テキストエディターと説明し、Windows Terminalで動くTUI版を無料・オープンソースとしている。GUI版evoeditor-proは有料製品として計画中と記載されている。

## 依存関係

- LSP機能を使う場合、対象言語の言語サーバーをPCにインストールする。Git機能はPCにインストールされたGit 2.30以降を利用する。

## 実行条件

- READMEにはWindows端末（Windows Terminal）、Linux x86_64端末、Apple silicon搭載Macの試行版で動作するとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEに記載された更新方法は、Helpメニューの「Check for updates」または `evoeditor --update`。更新版を置き換える前に署名と `SHA256SUMS` 内のハッシュを検証すると説明されている。

## 変更履歴

- 2026-12-28: 初回登録
