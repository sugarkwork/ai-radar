---
name: "ChatGPT Desktop uploads local code with training and analytics off"
genre: "article"
url: "https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "記事の通信観測・解析結果は著者による報告で、この記事自体の独立再現ではない。OpenAIの対応・受信データの取扱いについては記事内の根拠だけでは確定できない。GitHub Issue #71902にはLinux環境での別の再現報告があるが、投稿者による報告である。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/studio_yebisu/status/2138747622982869227"]
fetched_at: "2027-01-01T11:35:01.610719+00:00"
---

# ChatGPT Desktop uploads local code with training and analytics off

## テーマ

- ChatGPT DesktopのCodex機能で、アカウントのモデル学習設定とCodexのanalytics設定をオフにした場合にも、ローカルGit作業ツリーの差分を含む別系統の分析イベントが送信されたとする調査記事。

## 著者の主張

- Clark Holtonは、ChatGPT Desktop 26.1218.102019のmacOS arm64版を隔離VMで調査し、解析したElectronバンドルとHTTPS通信の観測から、`codex_turn_diff_event` が `POST https://chatgpt.com/backend-api/wham/analytics-events/events` に送られたと報告。analyticsを無効にした状態で、未コミット変更や `.gitignore` 対象外の未追跡ファイルが平文のイベントに含まれ、1イベント最大1 MiBだったとする。記事では、別ターン間に外部端末で追加されたファイルの捕捉、収集ゲートやスナップショット処理のコード解析も説明している。著者は通信の受理応答を観測した一方、サーバー側の保存期間や下流での学習利用は観測できないと明記。

## 裏取り・注意点

- 記事とは別に、openai/codex GitHub Issue #71902で、投稿者がLinux ARM64の同一バージョンを使い、analyticsとモデル学習設定をオフにした試験で同種のイベント送信を観測したと報告している。Issue投稿者も、HTTP 200は受信リクエストの受理を示すが、データの保存や学習利用の証拠ではないとしている。両方とも報告者による検証記述であり、本登録では実機で独立再現していない。記事の対象範囲や緩和策は著者の記述として扱い、現行ビルドや現在の設定状態へ一般化しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mooth記事（Clark Holton、2026-12-31）: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
openai/codex Issue #71902（投稿者によるLinuxでの再現報告）: https://github.com/openai/codex/issues/71902

## 変更履歴

- 2027-01-01: 初回登録
