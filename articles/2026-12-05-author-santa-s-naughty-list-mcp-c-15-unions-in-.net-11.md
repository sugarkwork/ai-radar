---
name: "Santa's Naughty List MCP: C# 15 Unions in .NET 11"
genre: "article"
url: "https://consultwithgriff.com/santas-naughty-list-mcp-csharp-15-unions"
published: "2026-12-05"
flags: ["unverified"]
risk_notes: "記事中の手順・ビルド例の実用性および再現性は独立に確認していない。記事で紹介されたデモや効果は著者の説明として扱う。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/1kevgriff/status/2129954140415783355"]
fetched_at: "2027-01-02T09:59:19.637007+00:00"
---

# Santa's Naughty List MCP: C# 15 Unions in .NET 11

## テーマ

- 著者が.NET 11とC# 15のunionを使ったMCPサーバーの例を示し、判別結果の全ケースをswitchで処理する方法を解説する。

## 著者の主張

- 記事には、ModelContextProtocolとMicrosoft.Extensions.HostingのNuGet参照、stdioサーバーの登録、ツール属性の例が掲載されている。著者は、unionにケースを追加して既存のswitchが未対応のままだとCS8509が出ると説明し、この警告をWarningsAsErrorsでビルドエラーにする設定例を示す。また、stdioでは標準出力がプロトコルに使われるためログを標準エラーへ送るよう説明している。これらは記事内の説明・例であり、独立した動作確認結果ではない。

## 裏取り・注意点

- 記事本文に具体的なコードと設定手順があり、記事自体を手順の出典として採用。著者はClaude Codeでのデモや他のMCP対応エージェントでも利用できる旨を述べているが、この記事に記載された説明として扱う。コードの実行、対応クライアントの互換性、実用性および再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [著者の記事](https://consultwithgriff.com/santas-naughty-list-mcp-csharp-15-unions)

## 変更履歴

- 2027-01-02: 初回登録
