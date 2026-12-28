---
name: "vPaste"
genre: "other"
url: "https://github.com/Loxonl/vPaste-desktop"
repo: "Loxonl/vPaste-desktop"
stars: 303
forks: 14
open_issues: 5
size_kb: 27568
language: "Rust"
created: "2026-07-02"
updated: "2026-12-26"
archived: false
license: "GPL-3.0"
commits_30d: 94
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2131002232850252122"]
fetched_at: "2026-12-28T01:31:19.196293+00:00"
---

# vPaste

## 出来ること

- テキスト、画像、リンク、色、ファイルなどのクリップボード履歴をカード形式で記録し、検索・プレビュー・貼り付けできる。画像は端末内OCRによる文字認識と検索に対応。お気に入り、タグ、カスタムタブで整理でき、貼り付けキューを使うと複数のコピー内容を順番に貼り付けられる。WindowsはAlt+V、macOSはOption+Vで履歴パネルを開く。これらは公式READMEに記載された機能で、個別環境での動作を独立検証したものではない。

## 目的・背景

- クリップボード履歴を検索可能なカードとして扱い、必要な内容をすぐプレビューして貼り付けるためのデスクトップアプリ。READMEでは履歴は端末内に保存され、アカウントは不要と説明されている。

## 依存関係

- WindowsではWebView2が必要。WinUI 3のパネルはWindows 10 1809以降とx64 Windows App Runtime 2.6.5以降が必要で、条件を満たさない場合はWebViewへの自動フォールバックが記載されている。

## 実行条件

- README記載の対応環境はWindows 10 1709以降またはWindows 11、macOS 11以降。macOSでは自動貼り付けにアクセシビリティ権限の許可が必要と案内される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースから利用環境に合うインストーラーまたは配布ファイルを入手して起動し、初回ガイドを完了する。通常どおり内容をコピーし、WindowsではAlt+V、macOSではOption+Vで履歴を開いてカードを選び、Enterで貼り付ける。

## 変更履歴

- 2026-12-28: 初回登録
