---
name: "Open Skydive"
genre: "agent-framework"
url: "https://github.com/Valen-Team/open-skydive"
flags: ["unverified"]
risk_notes: "macOS版は未公証、Windows版は未署名とREADMEに記載。クラウド音声や画像認識を利用する際は外部送信される情報に注意。"
repo: "Valen-Team/open-skydive"
stars: 538
forks: 131
open_issues: 9
size_kb: 109063
language: "JavaScript"
created: "2026-12-15"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:02:29.387813+00:00"
---

# Open Skydive

## 出来ること

- READMEによると、音声やテキストで画面操作を指示し、青いポインターで操作対象を確認できる。承認モードを選択でき、Escで中断できる。

## 目的・背景

- 実際のデスクトップを操作する際に、利用者が対象を確認し、必要に応じて操作を引き取れるようにする。

## 依存関係

- ローカル音声認識には同梱のSherpa-ONNX Zipformerを使用する。追加のWhisper BaseとSilero VADは任意。Linuxのデスクトップ操作にはlibX11とlibXtstが必要。テキスト入力には音声パック不要。

## 実行条件

- v0.6.3の配布対象はmacOS Apple silicon、Windows x64、Linux x64（X11）。macOSの操作にはアクセシビリティと画面収録の権限が必要。オフライン練習やローカルコマンドはAPIキーなしで利用できるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownloadからOSに合うv0.6.3インストーラーを取得して起動する。オフライン練習を開き、画面または領域を選ぶ。承認モードを選択し、テキストで操作を指示する。青いポインターを確認し、必要ならEscで中断する。

## 変更履歴

- 2026-12-22: 初回登録
