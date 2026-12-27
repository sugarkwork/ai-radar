---
name: "Zotero MCP 0.18.1への不正コード混入と公開経路をまとめた記事"
genre: "article"
url: "https://debono.co.jp/media/zotero-mcp-server-hijack-0181/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "記事は2026-12-12時点の情報としている。PyPI隔離時刻、0.18.2の作成者、実際の起動台数と被害は記事中でも未確定。記事はAIを活用して作成され、完全性・正確性等を保証しない旨を記載している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/web_se/status/2132001031425020145"]
fetched_at: "2026-12-27T03:50:40.815183+00:00"
---

# Zotero MCP 0.18.1への不正コード混入と公開経路をまとめた記事

## テーマ

- zotero-mcp-server 0.18.1への不正コード混入について、発覚から配布停止までの経緯、GitHubアカウントとPyPIのTrusted Publishingを通じた公開経路、起動条件、影響範囲、未確定事項をまとめた日本語記事。

## 著者の主張

- 記事は、PyPI版0.18.1にmacOS・Windows向けのドロッパーが含まれ、設定ファイルがある環境でMCPサーバーを初めて起動した際などに動く作りだったと説明する。また、GHCRの一部Dockerタグにも影響が及び、作者は0.18.0を最後の正規版としたと報告している。

## 裏取り・注意点

- 作者本人はGitHub上で0.18.1が自身の公開ではなく、アカウントが本人の知らないうちに使われたと述べ、0.18.0を最後の正規版としている。作者の声明には、侵害されたタグ等の削除状況や利用者向けの対応案も記載されている（https://github.com/54yyyu/zotero-mcp/issues/955）。OSVも0.18.1の不正コード、起動条件、対象OSを記録している（https://osv.dev/vulnerability/MAL-2026-21771）。記事内では、実際の被害や起動台数、侵入経路など未公表の事項と、調査会社間で食い違う情報を区別している。これらの技術的記述は記事および参照資料の報告であり、本記事の記載だけで実環境の感染状況が確定するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日（2026-12-12）：https://debono.co.jp/media/zotero-mcp-server-hijack-0181/
作者の声明・GitHub Issue #955：https://github.com/54yyyu/zotero-mcp/issues/955
OSVの悪性パッケージ記録：https://osv.dev/vulnerability/MAL-2026-21771

## 変更履歴

- 2026-12-27: 初回登録
