---
name: "Sumatra PDF Plus"
genre: "other"
url: "https://github.com/dengxibo/sumatrapdf-plus"
repo: "dengxibo/sumatrapdf-plus"
license: "GPL-3.0"
stars: 1049
language: "C"
created: "2026-06-20"
updated: "2026-12-09"
forks: 51
open_issues: 42
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 359771
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・動作説明は配布者による記述で、独立した動作確認はしていない。OCRにはMicrosoft Visual C++ 2015–2022 Redistributable（x64）が必要とREADMEに記載。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/bkdgiffug/status/2121110810378350991"]
fetched_at: "2026-12-10T01:43:34.891899+00:00"
---

# Sumatra PDF Plus

## 出来ること

- READMEによると、SumatraPDFを基にしたWindows向け文書リーダー。PDF、EPUB、MOBI、Markdown、Word文書などの閲覧、ローカルOCR、PDFページの回転・裁切・並べ替え・抽出、注釈、辞書検索、読み上げに対応すると説明されている。PPTXはテキスト抽出で読む方式で、元のスライド表示やアニメーションとは異なる。

## 目的・背景

- READMEでは非公式コミュニティ拡張版とされ、公式SumatraPDFプロジェクトとは無関係と明記されている。中国語電子書籍の閲覧、スキャン文書のOCR、PDFページ整理、目次認識、注釈、読み上げを追加・強化する目的が説明されている。

## 依存関係

- READMEによるとOCRにはMicrosoft Visual C++ 2015–2022 Redistributable（x64）が必要。OCRモデルとonnxruntime.dllは同梱フォルダーのocrに配置すると記載。旧形式DOCの変換にはローカルのMicrosoft Wordが必要。

## 実行条件

- README記載の対象OSはWindows。完全なプログラムパッケージを入手して展開し、SumatraPDF-Plus.exeを起動する手順が示されている。単体EXEにはすべての任意リソースが含まれない。OCR用ランタイムがない場合はインストール後にアプリを再起動すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、GitHubのリリースページから完全なプログラムパッケージ（提供されている場合）を選び、展開してSumatraPDF-Plus.exeを実行する。OCRを使う場合はMicrosoft Visual C++ 2015–2022 Redistributable（x64）を用意し、必要に応じてOCRモデル等を含む同梱フォルダーを保つ。PDFページ編集はページ上で右クリックして「Manually Adjust Pages」を選択し、範囲や回転・裁切を設定して適用後、手動で保存する。

## 変更履歴

- 2026-12-10: 初回登録
