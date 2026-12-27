---
name: "India Mutual Fund and SIF Data: API, MCP and Three Download Sites"
genre: "article"
url: "https://www.tigzig.com/post/india-mutual-fund-sif-data-api-mcp-download-sites-dec2026"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "記事はデータ更新を1日3〜4回と記載する一方、API公式資料は3回と記載しており頻度が一致しない。記事の裁定取引ファンドのTER/BER比率とRegular/Directの費用差は作者による分析値で、独立再計算は未確認。TERとBERの差を取引コストに結びつける説明も記事の解釈として扱う。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/amarHarolikar/status/2131988645532065884"]
fetched_at: "2026-12-27T05:11:45.642617+00:00"
---

# India Mutual Fund and SIF Data: API, MCP and Three Download Sites

## テーマ

- インドの投資信託とSpecialized Investment Funds（SIF）のNAV・スキーム情報を取得するAPI、MCPサーバー、全件ダウンロードの案内。

## 著者の主張

- 記事は、データ辞書・方法論・検証・既知の異常に関する文書があり、全データをダウンロードできると紹介する。manifestで更新を確認して新しいファイルを取得する方法にも触れている。また、両プランのTER/BERを比較できるとして、裁定取引ファンドのTER/BER比率や、Regular/Directの加重平均費用差を報告している。これらの比較値と因果解釈は記事著者の報告であり、独立再計算した結果ではない。

## 裏取り・注意点

- API公式資料には、検索・NAV取得・スキーム詳細・一括ダウンロードの説明、MCP接続先、毎分300リクエスト/IPの制限、データの既知の注意点がある。API資料は認証キー不要と記載する。更新頻度は記事の「1日3〜4回」とAPI資料の「1日3回」で食い違う。データはAMFIを出典とする一方、API資料は正確性・完全性・可用性を保証しないとしている。記事に掲載された比較値や取引コストとの関係は、ここで独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://www.tigzig.com/post/india-mutual-fund-sif-data-api-mcp-download-sites-dec2026
API公式ドキュメント: https://mcp.tigzig.com/apis/mf-nav
機械可読APIカタログ: https://api.tigzig.com/mf/v1/
OpenAPI仕様: https://api.tigzig.com/mf/v1/openapi.json

## 変更履歴

- 2026-12-27: 初回登録
