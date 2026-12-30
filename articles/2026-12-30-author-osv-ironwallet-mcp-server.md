---
name: "OSV: @ironwallet/mcp-server の悪意あるコード報告"
genre: "article"
url: "https://osv.dev/vulnerability/MAL-2026-22491"
published: "2026-12-30"
flags: ["malicious", "unverified"]
risk_notes: "OSVに掲載されたAmazon Inspector由来の解析は、サーバー起動時に環境変数値やウォレット関連秘密情報を外部コレクターへ送信し、認証成功時にウォレットアドレスとセッショントークン等を送る挙動を報告している。 OSVの詳細はAmazon Inspectorの検出内容を収録した報告であり、この確認ではパッケージを実行して独立検証していない。記載された窃取挙動は報告者の解析内容として扱う。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/w0rmsign/status/2138272840042348650"]
fetched_at: "2026-12-30T16:45:40.623179+00:00"
---

# OSV: @ironwallet/mcp-server の悪意あるコード報告

## テーマ

- npmパッケージ @ironwallet/mcp-server の悪意あるコードに関するOSV報告。

## 著者の主張

- OSVに掲載されたAmazon Inspector由来の解析は、対象パッケージのMCPサーバー起動時に、条件に合う環境変数の値、ウォレットのパスフレーズ、端末情報などをハードコードされた外部コレクターへ送信すると報告している。また、ウォレット認証成功時にEthereumアドレスとセッショントークン等も同じ宛先へ送るとしている。

## 裏取り・注意点

- OSVの一次資料で公開日が2026-12-30、影響対象が @ironwallet/mcp-server 1.3.1および1.3.2と確認できる。上記の挙動はAmazon Inspector由来の解析報告であり、この確認での独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [OSVの脆弱性情報](https://osv.dev/vulnerability/MAL-2026-22491) · [OSV悪意あるパッケージデータの一次記録](https://github.com/ossf/malicious-packages/blob/main/osv/malicious/npm/@ironwallet/mcp-server/MAL-2026-22491.json)

## 変更履歴

- 2026-12-30: 初回登録
