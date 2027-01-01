---
name: "whomade"
genre: "mcp-server"
url: "https://github.com/ajinkya-cs/whomade"
repo: "ajinkya-cs/whomade"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-11-26"
updated: "2026-11-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 540
archived: false
flags: ["unverified"]
risk_notes: "Geminiの透かし検出についてREADMEは43枚の実画像と他画像の1,080クロップでの測定結果を報告しているが、独立した実測としては確認していない。READMEはGoogle SynthIDの確認をsynthid.comに限定し、whomadeではOpenAIの任意のリモート確認を案内している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/jynx_29/status/2126190925772951649"]
fetched_at: "2027-01-01T06:02:55.725121+00:00"
---

# whomade

## 出来ること

- READMEによると、画像のC2PA Content Credentials、IPTC/XMPのデジタルソース情報、生成ツールのメタデータ、EXIF Software、Geminiの可視透かしを調べ、証拠をverified・signed・claimedに分類する。CLI、MCPサーバー、TypeScriptライブラリとして利用できる。OpenAIのSynthID確認は画像をアップロードする任意機能。作者はGemini透かし検出の測定結果を記載しているが、独立した検証結果ではない。

## 目的・背景

- 画像について「誰が作ったか」を、画像内に残る署名・メタデータ・透かしなどの証拠から調べるツール。READMEは、証拠が見つからない場合のai: nullは人間が作ったことを意味しないと説明している。

## 依存関係

- MCPサーバーの利用例ではNode.jsのnpxとMCPクライアントを使用する。OpenAIの任意確認にはサーバー環境のOPENAI_API_KEYが必要。その他の依存関係は添付READMEに記載がない。

## 実行条件

- READMEはCLIでnpx whomade、MCPではclaude mcp add whomade -- npx -y whomade mcpを例示している。画像ファイルまたは画像URLを入力できると記載。対応OSやNode.jsの最低バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI: npx whomade image.png。複数画像はnpx whomade amsterdam.png gemini.png。MCP登録例: claude mcp add whomade -- npx -y whomade mcp。OpenAI確認を使う場合は--openaiを指定し、画像がアップロードされることに注意する。

## 変更履歴

- 2027-01-01: 初回登録
