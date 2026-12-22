---
name: "JevChat-Windows"
genre: "other"
url: "https://github.com/jev-chat/jev-chat-windows"
repo: "jev-chat/jev-chat-windows"
license: "unknown"
stars: 925
language: "Python"
created: "2026-09-21"
updated: "2026-09-28"
forks: 209
open_issues: 34
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 29
size_kb: 1871
archived: false
flags: ["unverified"]
risk_notes: "機能・手順・対応アプリ・実行条件は公式READMEの記載に基づくもので、実用性と再現性は未確認。READMEにある処理速度やOCR精度などの実測値も独立検証していない。ライセンスは取得済み情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135367434991272407"]
fetched_at: "2026-12-22T17:27:55.452082+00:00"
---

# JevChat-Windows

## 出来ること

- 公式READMEによると、Windowsのチャットウィンドウをキャプチャし、ローカルOCRで会話を読み取ってJevに意図や感情を判断させ、言語モデルで返信候補を3件作成・並べ替えます。候補を入力欄へ入れられますが、送信は利用者が手動で行う設計と説明されています。READMEが挙げる対応アプリは微信とKakaoTalkです。

## 目的・背景

- 作者は、チャットウィンドウに添える返信補助として説明しています。READMEによると、画面キャプチャとオフラインOCRで会話を取得し、判断・候補作成に外部APIを使います。

## 依存関係

- READMEのモデル設定では、判断用にOpenRouterまたはTypeSafeのAPIキー、返信候補作成用にDeepSeekなど選択した事業者のAPIキーが必要です。ソース実行ではPythonと複数のSDK・OCR関連パッケージを使うとされています。

## 実行条件

- README記載の配布版の条件はWindows 10 1903以降またはWindows 11、起動中のチャットウィンドウ、判断用と候補作成用の2つのAPIキーです。配布版はZIPを展開してexeを起動する手順です。ソース実行時のPython対応範囲は3.10〜3.12と記載されています。

対応言語: UI言語として簡体字中国語と韓国語を選択可能。OCRについてREADMEは微信で中英モデル、KakaoTalkでWindowsのシステム言語パックを使うと説明。モデルが処理する会話文の対応言語はREADMEから確定できない。（出典: https://github.com/jev-chat/jev-chat-windows）
日本語対応: UIの選択言語は簡体字中国語と韓国語と記載。日本語UIおよび日本語会話のOCR・モデル処理対応はREADMEでは確認できない。（出典: https://github.com/jev-chat/jev-chat-windows）

## 最短手順

- READMEの案内に従い、公式GitHub Releasesから最新版のZIPを取得して固定ディレクトリに展開し、`jev-chat-windows.exe`を起動します。初回設定画面で判断用と候補作成用のAPIキーを設定し、関係性を選んで保存します。チャットウィンドウを開き、表示された候補を確認して必要なら編集したうえで、利用者自身が送信します。

## 変更履歴

- 2026-12-22: 初回登録
