---
name: "Chrome DevTools MCP を入れずに、CDP に websocket で直接つなぐ Python を Claude Code に書かせる"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-12-09-chrome-devtools-mcp-nashi-cdp-python.html"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "記事の実測・動作報告は著者によるもので、独立した再現確認はありません。著者の記載ではChrome 137とwebsocket-client 1.8.0を1台で確認しており、他のChrome版・OS・ブラウザや実機スマートフォンでの動作は未確認です。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xb_bittensor/status/2132248158348656676"]
fetched_at: "2026-12-27T00:12:06.421505+00:00"
---

# Chrome DevTools MCP を入れずに、CDP に websocket で直接つなぐ Python を Claude Code に書かせる

## テーマ

- Chrome DevTools MCPを導入せず、Pythonのwebsocket-clientでChrome DevTools Protocol（CDP）へ直接WebSocket接続する手順を紹介する記事。Chromeの起動と接続、CDPコマンド送信、スマホ幅のエミュレーション、ページ全体のスクリーンショット取得を扱っています。

## 著者の主張

- 著者は、Chromeを--remote-debugging-port=0で起動し、DevToolsActivePortからポートを取得して/jsonのpageタブのwebSocketDebuggerUrlへ接続する例を掲載しています。websocket.create_connectionにはsuppress_origin=Trueを指定し、CDPのid・method・paramsを送るcmd関数とRuntime.evaluateを使うjs関数を示しています。スマホ幅はEmulation.setDeviceMetricsOverrideで指定し、ページ全体の撮影にはPage.captureScreenshotとcaptureBeyondViewportを使う手順です。著者はChrome 137とwebsocket-client 1.8.0で通し試験などを行い、--window-sizeだけではページ側の幅が390にならず、setDeviceMetricsOverrideで幅390を設定できたと報告しています。これらは記事に掲載された手順と著者の報告です。

## 裏取り・注意点

- 記事自体が著者本人による具体的な技術手順の一次資料です。記事はCDP接続、viewport設定、撮影のコード例を掲載しています。著者の確認範囲はChrome 137とwebsocket-client 1.8.0を使った1台での試験と明記され、他のOS・ブラウザ・Chrome版および実機スマートフォンでの動作は確認していないとしています。Chrome DevTools MCPとの比較も行っていません。実測値や通し試験結果は著者の報告として扱い、独立実測済みとは扱いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 小嶋篤（株式会社エクスブリッジ）「Chrome DevTools MCP を入れずに、CDP に websocket で直接つなぐ Python を Claude Code に書かせる｜スマホ幅は window-size では出ない（実測）」 https://exbridge.jp/vibeblog/2026-12-09-chrome-devtools-mcp-nashi-cdp-python.html

## 変更履歴

- 2026-12-27: 初回登録
