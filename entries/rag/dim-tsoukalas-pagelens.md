---
name: "PageLens"
genre: "rag"
url: "https://github.com/dim-tsoukalas/pagelens"
repo: "dim-tsoukalas/pagelens"
stars: 0
forks: 0
open_issues: 0
size_kb: 543
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137386500585292129"]
fetched_at: "2026-12-28T06:07:19.568925+00:00"
---

# PageLens

## 出来ること

- NotebookLMの番号付き引用をクリックすると、引用を支える文章と対応するPDFページを表示し、該当箇所を黄色でハイライトする。arXivのオープンアクセスPDFを自動取得するほか、ローカルフォルダを一度選択して、手元にあるIEEE・Elsevier・Springer等のPDFを照合できるとREADMEは説明している。AIの文中の数値・単位を引用箇所と照合し、文字通り見つかったかを表示する。DOI、arXiv ID、Elsevier PIIからCrossref・OpenAlexのメタデータを取得し、BibTeXコピー、OA PDF、論文ページを開く操作を提供する。PDFが利用できない場合は、反復・交互のランニングヘッダーを使ってページを推定し、ヘッダーがなければ推定を見送る。

## 目的・背景

- NotebookLMの回答に付いた引用を、元PDFのページや該当箇所までたどり、出典確認をしやすくするChrome拡張。READMEは数値の照合について、数値と単位が引用文中に文字通り存在するかを比較すると説明している。この照合表示だけでは、数値の解釈や主張の妥当性までは確認できない。

## 依存関係

- Chrome Manifest V3拡張。READMEに記載された最小ホスト権限の対象は api.crossref.org、api.openalex.org、export.arxiv.org、arxiv.org。PDF表示にはApache-2.0のPDF.jsを使用する。

## 実行条件

- Chromeで `chrome://extensions` を開いてDeveloper modeを有効にし、Load unpackedから `manifest.json` を含むディレクトリを選択する。導入後、NotebookLMのタブを再読み込みして引用番号をクリックする。READMEは `notebooklm.google.com` と `notebook.google.com` を対象として挙げている。ローカルPDFフォルダ利用にはChrome File System Access APIを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Chromeで `chrome://extensions` を開き、Developer modeを有効にする。
2. Load unpackedを選び、`manifest.json` があるPageLensディレクトリを指定する。
3. NotebookLMのタブを再読み込みし、引用番号をクリックする。
4. 手元のPDFも照合する場合は、表示されるLink PDF FolderからPDFを含むローカルフォルダを選ぶ。

## 変更履歴

- 2026-12-28: 初回登録
